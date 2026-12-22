---
kind:
  - Troubleshooting
products:
  - Alauda Application Services
  - Alauda Container Platform
ProductsVersion: []
---

# MySQL-MGR external access through NodePort or MetalLB LoadBalancer on ACP

## Issue

A MySQL-MGR instance in Data Services has to be reached from outside the cluster. The MySQL-MGR create page and the instance **Access Management** tab offer only internal cluster access and external access through NodePort; the **External Access** option is implemented as NodePort. There is no LoadBalancer or MetalLB choice on the MySQL-MGR page, unlike the Redis instance page, which offers `集群外 — LoadBalancer` (external, LoadBalancer).

The questions are which external access methods MySQL-MGR supports, and how to expose the read-write and read-only endpoints with a MetalLB address when the console does not offer it.

## Root Cause

### Cause 1: The MySQL-MGR console implements external access as NodePort only

Alauda Data Services Relational Database E1 supports two external access methods for MySQL-MGR:

- **NodePort**, which the console configures. On the create page external access is NodePort, with an optional specified host port; clients connect through a node IP and the NodePort.
- **MetalLB (LoadBalancer)**, which is not implemented in the MySQL-MGR console. The router Service type is a field in the MySQL custom resource (`spec.mgr.router.svcRW.type` for the read-write Service and `spec.mgr.router.svcRO.type` for the read-only Service), so MetalLB has to be configured by editing that field in the CR.

MetalLB external access requires that MetalLB is deployed in the cluster and that an external address pool has an available IP. The MySQL-MGR page does not configure it.

### Cause 2: The router Service gets no external address because MetalLB is missing or its pool has no free IP

When the router Service type is `LoadBalancer`, Kubernetes asks the load-balancer implementation for an address. Without MetalLB installed, or when the `IPAddressPool` has no free address left, the Service stays with `EXTERNAL-IP` `<pending>` and clients cannot reach the instance. The `mysqld` members stay healthy; only the external endpoint is missing.

## Resolution

### Cause 1: The MySQL-MGR console implements external access as NodePort only

1. Read the current router Service types and the Services:

   ```bash
   kubectl -n <namespace> get mysql <instance> -o jsonpath='{.spec.mgr.router.svcRW.type}{" "}{.spec.mgr.router.svcRO.type}{"\n"}'
   kubectl -n <namespace> get svc | grep -E '<instance>-(read-write|read-only)'
   ```

2. For NodePort external access, use **Access Management** on the instance page and select external access through NodePort. The CR fields for this are:

   ```yaml
   spec:
     mgr:
       router:
         svcRW:
           type: NodePort
         svcRO:
           type: NodePort
   ```

   Read the NodePort of the read-write Service and connect with the node IP and that port:

   ```bash
   kubectl -n <namespace> get svc <instance>-read-write -o jsonpath='{.spec.ports[0].nodePort}{"\n"}'
   ```

3. For MetalLB external access, first confirm the prerequisites in Cause 2. Then set the router Service types on the MySQL CR:

   > **Warning:** Changing the router Service type changes the external entry point of the database. Clients that use the old NodePort address must switch to the new LoadBalancer address, and connections through the changed Service can be interrupted while it is updated. Precondition: MetalLB is deployed with a free address in its pool, and the instance is Running. Rollback: set `svcRW.type` and `svcRO.type` back to the previous value and apply the CR again.

   ```bash
   kubectl -n <namespace> edit mysql <instance>
   ```

   ```yaml
   spec:
     mgr:
       router:
         svcRW:
           type: LoadBalancer
         svcRO:
           type: LoadBalancer
   ```

   Set only `svcRW` if only the read-write endpoint has to be external, and only `svcRO` if only the read-only endpoint does.

4. Confirm that the router Services received an address, then connect with the address and port shown by the Service:

   ```bash
   kubectl -n <namespace> get svc <instance>-read-write <instance>-read-only -o wide
   ```

   `EXTERNAL-IP` is the MetalLB address. A `<pending>` value is Cause 2.

### Cause 2: The router Service gets no external address because MetalLB is missing or its pool has no free IP

1. Confirm whether MetalLB is installed and whether its pool has a free address:

   ```bash
   kubectl api-resources | grep -i ipaddresspool
   kubectl get ipaddresspools.metallb.io -A -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,ADDRESSES:.spec.addresses
   kubectl get svc -A -o jsonpath='{range .items[?(@.spec.type=="LoadBalancer")]}{.metadata.namespace}/{.metadata.name}{"\t"}{.status.loadBalancer.ingress[*].ip}{"\n"}{end}'
   ```

2. If no address-pool CRD exists, deploy MetalLB, or add an external address pool on the platform's **External IP Address Pool** page. If a pool exists, compare its `spec.addresses` with the LoadBalancer Services that already hold addresses; enlarge the pool when no address is left.

   MetalLB installation, pool configuration and the `AllocationFailed ... no available IPs` event are covered in [Data Services instance with LoadBalancer access fails with service not ready on ACP](./Data_Services_instance_with_LoadBalancer_access_fails_with_service_not_ready_on_ACP.md).

3. After MetalLB has a free address, the router Service receives `EXTERNAL-IP` on the next reconcile. If it stays `<pending>`, check the Service events:

   ```bash
   kubectl -n <namespace> describe svc <instance>-read-write | sed -n '/Events:/,$p'
   ```

## Diagnostic Steps

1. Read what the MySQL CR declares for the router Services and what the Services actually are:

   ```bash
   kubectl -n <namespace> get mysql <instance> -o jsonpath='svcRW={.spec.mgr.router.svcRW.type} svcRO={.spec.mgr.router.svcRO.type}{"\n"}'
   kubectl -n <namespace> get svc | grep -E '<instance>-(read-write|read-only)'
   ```

   Expected: `svcRW=NodePort svcRO=NodePort` with Service type `NodePort` is the console-configured external access. `svcRW=LoadBalancer` with `EXTERNAL-IP` filled is MetalLB working. `svcRW=LoadBalancer` with `EXTERNAL-IP` `<pending>` is Cause 2.

2. When the type is still `ClusterIP`, the instance has internal access only; use Resolution Cause 1 step 2 for NodePort or step 3 for MetalLB.

3. Confirm MetalLB and the address pool:

   ```bash
   kubectl get pods -A | grep -i metallb
   kubectl get ipaddresspools.metallb.io -A
   ```

   No MetalLB Pods or no address-pool CRD means MetalLB is not installed. An address pool whose addresses are all taken by existing LoadBalancer Services means the pool is exhausted. Both are Cause 2.

4. Read the MySQL-MGR Services and their ports before connecting:

   ```bash
   kubectl -n <namespace> get svc <instance>-read-write <instance>-read-only -o wide
   ```

   NodePort access uses the node IP and the `PORT(S)` value after the colon; LoadBalancer access uses `EXTERNAL-IP` and the Service port.
