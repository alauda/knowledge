---
kind:
  - Troubleshooting
products:
  - Alauda Application Services
  - Alauda Container Platform
ProductsVersion:
  - "3.18"
  - "4.0"
  - "4.1"
  - "4.2"
  - "4.3"
---

# Data Services instance with LoadBalancer access fails with service not ready on ACP

## Issue

A Redis instance (Sentinel or cluster mode), or a Kafka instance in the same cluster, is created from Data Services with the access type `LoadBalancer`, for example `集群外 — LoadBalancer` (external, LoadBalancer). Initialization never finishes:

- Creation reports `service not ready`, and the instance stays in Processing.
- The instance's LoadBalancer Service shows `<pending>` as its external address.
- The Service events may show `Warning AllocationFailed ... metallb-controller Failed to allocate IP for "<namespace>/<instance>-0-0": no available IPs`.
- A later delete of the same instance often does not complete.

The create page warns that the cluster must have an available external address pool, which assigns the IP automatically. Both causes below are a missing or empty address pool.

Related articles: `Data_Services_engine_missing_not_enabled_in_the_namespace_or_instance_creation_denied_on_ACP.md` (engine missing or not enabled, creation denied), `Data_Services_instance_stays_Processing_with_no_StatefulSet_Pending_Pods_or_Pods_without_an_IP_on_ACP.md` (no StatefulSet, Pods `Pending`, Pods without an IP).

## Root Cause

### Cause 1: LoadBalancer was selected and MetalLB is not installed

The access type is `LoadBalancer`, but the cluster has no MetalLB and no external address pool. No controller can give the Service an address, so instance initialization fails in both Redis cluster mode and Redis Sentinel mode, and the instance often cannot be deleted while it still waits for that address.

### Cause 2: MetalLB is installed but its address pool has no free address

MetalLB is installed, but its `IPAddressPool` has no free address left, so `metallb-controller` raises `AllocationFailed ... no available IPs`. One instance can need several addresses. In Redis cluster mode the Service named in the event is per shard Pod, so a small pool (for example 5 assignable addresses) runs out quickly. Redis Sentinel, Redis cluster and Kafka creation fail the same way.

## Resolution

### Cause 1: LoadBalancer was selected and MetalLB is not installed

1. Confirm MetalLB is absent before changing the instance:

   ```bash
   kubectl api-resources | grep -i metallb
   kubectl get pods -A | grep -i metallb
   ```

   No address-pool CRD and no MetalLB Pods confirm this cause.

2. Change the access type of the instance from `LoadBalancer` to `NodePort`, or drop external exposure and use in-cluster access. The field is `expose.type`. Locate it first, then edit that field instead of guessing a nested path:

   ```bash
   kubectl get redis <name> -n <namespace> -o yaml | grep -n -A3 expose
   kubectl edit redis <name> -n <namespace>
   ```

   Set the value to `NodePort`. In-cluster clients use the Service DNS name instead of an external address.

3. If the instance still does not initialize, delete it and create it again with `NodePort` or in-cluster access. Changing `expose.type` first is what lets the delete complete.

   > **Warning:** Deleting the instance removes it and its data. Precondition: only for an instance that never finished initializing with `LoadBalancer` access and that no client uses. Rollback: save the YAML first so the instance can be recreated with the same name and settings.

   ```bash
   kubectl get redis <name> -n <namespace> -o yaml > redis-<name>.yaml
   kubectl delete redis <name> -n <namespace>
   ```

4. Do not select `LoadBalancer` again unless an external address pool exists. To provide one, deploy MetalLB as described in `Alauda_LoadBalancer_with_MetalLB.md`.

### Cause 2: MetalLB is installed but its address pool has no free address

1. Confirm the event and count the addresses already handed out:

   ```bash
   kubectl get events -n <namespace> --field-selector reason=AllocationFailed
   kubectl get svc -n <namespace> -o wide | grep LoadBalancer
   kubectl get ipaddresspools.metallb.io -A -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,ADDRESSES:.spec.addresses
   kubectl get svc -A -o jsonpath='{range .items[?(@.spec.type=="LoadBalancer")]}{.metadata.namespace}/{.metadata.name}{"\t"}{.status.loadBalancer.ingress[*].ip}{"\n"}{end}'
   ```

   Compare the addresses in `spec.addresses` of the pool with the LoadBalancer Services that already hold one. When they are equal, the pool is exhausted.

2. Enlarge the pool from the platform external address pool page, or add a range to the `IPAddressPool` object. Use the namespace the third command printed (MetalLB objects are usually in `metallb-system`).

   > **Warning:** An address range added to the pool is handed out to any LoadBalancer Service that asks for one. If the range is already used by hosts or by another pool, two endpoints answer on the same IP. Precondition: the network owner has reserved the new range for this cluster, and it is routed (or L2-advertised) the same way as the existing range. Rollback: remove the added range, but only while no Service has taken an address from it; Services that already hold one keep it until they are deleted.

   ```bash
   kubectl edit ipaddresspool <pool-name> -n <metallb-namespace>
   ```

   ```yaml
   spec:
     addresses:
       - 192.0.2.10-192.0.2.14
       - 192.0.2.40-192.0.2.59
   ```

   The second line stands for the added range; keep every existing line.

3. MetalLB assigns addresses to the Services that are still `<pending>`, and instance creation continues. Before you create more instances with `LoadBalancer` access, check that the pool has room for every Service each instance creates.

## Diagnostic Steps

1. Read the Services and their events for the instance:

   ```bash
   kubectl get svc -n <namespace> -o wide
   kubectl get events -n <namespace> --sort-by=.lastTimestamp | grep -i -E 'AllocationFailed|LoadBalancer'
   ```

   Expected: one or more LoadBalancer Services with `EXTERNAL-IP` `<pending>`.

2. Check whether MetalLB exists at all:

   ```bash
   kubectl api-resources | grep -i ipaddresspool
   ```

   No output is Cause 1. Output plus an `AllocationFailed` event with `no available IPs` is Cause 2.

3. Print the access type and the pause flag of the Redis instance together. A paused instance is a different failure and is not covered here.

   ```bash
   kubectl get redis <name> -n <namespace> -o jsonpath='expose={.spec.expose} pause={.spec.pause}{"\n"}'
   ```

4. If the Services have addresses but the instance still stays in Processing, the problem is not the address pool. Check StatefulSets and Pod events as described in the related article on stuck instances.
