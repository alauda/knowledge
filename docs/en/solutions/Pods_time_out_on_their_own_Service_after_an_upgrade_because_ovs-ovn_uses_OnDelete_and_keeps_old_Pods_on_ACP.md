---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Pods time out on their own Service after an upgrade because ovs-ovn uses OnDelete and keeps old Pods on ACP

## Issue

After a platform upgrade on a Kube-OVN cluster, Pods can no longer reach the Service that fronts them. A request from a Pod to its own Service (the Service whose Endpoints include that Pod) times out:

```bash
kubectl -n <namespace> exec <pod> -- sh -c 'nc -vz -w 3 <service-cluster-ip> <service-port>'
```

At the same time:

- other Pods reach the same Service normally;
- the affected Pod reaches other Services normally;
- the affected Pod reaches its own Pod IP and target port normally;
- the Service selector and Endpoints are correct, and no NetworkPolicy covers the port.

Several Pods can be affected at the same time, for example all Pods of one namespace.

## Root Cause

### Cause 1: the ovs-ovn DaemonSet update strategy is OnDelete, so the upgrade left old ovs-ovn Pods running

The `ovs-ovn` DaemonSet in `kube-system` runs the `openvswitch` container on every node, which holds the node's OVS database, `ovn-controller` and `ovs-vswitchd`, and so carries the node's Service forwarding.

When the update strategy of this DaemonSet has been changed to `OnDelete`, a platform upgrade updates the image in the DaemonSet template but does not recreate the existing `ovs-ovn` Pods. Kubernetes replaces a Pod of an `OnDelete` DaemonSet only when that Pod is deleted. Some nodes therefore keep running the old `ovs-ovn` image while other nodes run the new one. This version mismatch in `ovs-ovn` across the cluster breaks Service forwarding for a Pod that reaches its own Service, while other traffic still works.

## Resolution

### Cause 1: the ovs-ovn DaemonSet update strategy is OnDelete, so the upgrade left old ovs-ovn Pods running

1. Read the update strategy and the image in the DaemonSet template:

   ```bash
   kubectl -n kube-system get ds ovs-ovn \
     -o jsonpath='{.spec.updateStrategy.type}{"\n"}{.spec.template.spec.containers[?(@.name=="openvswitch")].image}{"\n"}'
   ```

2. List the image that each `ovs-ovn` Pod actually runs, and find the Pods whose image differs from the template:

   ```bash
   kubectl -n kube-system get pods -l app=ovs \
     -o custom-columns=POD:.metadata.name,NODE:.spec.nodeName,IMAGE:.spec.containers[0].image,REVISION:.metadata.labels.controller-revision-hash
   ```

3. Recreate the outdated `ovs-ovn` Pods, one node at a time, so that the DaemonSet starts them from the current template.

   > **Warning:** Deleting an `ovs-ovn` Pod restarts OVS and `ovn-controller` on that node, and Pod network traffic on the node is interrupted until the new Pod is `Running` and ready. Do this only for Pods confirmed in step 2 to run an image that differs from the template, one node at a time, and preferably in a maintenance window. There is no way back to the old Pod; if the new Pod does not become ready, stop, keep the other nodes untouched, and investigate that node before continuing.

   ```bash
   kubectl -n kube-system delete pod <ovs-ovn-pod>
   kubectl -n kube-system get pods -l app=ovs -o wide -w
   ```

   Wait until the new Pod on that node is `1/1 Running` and its image matches the template before moving to the next node.

4. Repeat the test from the affected Pod. A request to its own Service now succeeds:

   ```bash
   kubectl -n <namespace> exec <pod> -- sh -c 'nc -vz -w 3 <service-cluster-ip> <service-port>'
   ```

5. Prevent a repeat. With `OnDelete` in place, every platform upgrade leaves the `ovs-ovn` Pods on the old image until they are deleted. Either restore the update strategy that the DaemonSet had before it was changed to `OnDelete`, or add steps 2 and 3 to every upgrade.

   > **Warning:** If the strategy is changed to `RollingUpdate` while outdated Pods remain, the DaemonSet starts replacing them immediately, with the same per-node interruption as step 3. Change it only after step 3 is complete. To roll back, set the strategy to `OnDelete` again.

   ```bash
   kubectl -n kube-system get ds ovs-ovn -o jsonpath='{.spec.updateStrategy}{"\n"}'
   ```

## Diagnostic Steps

1. Separate the forwarding path from the application. From the affected Pod, test its own Pod IP and the Service; from another Pod, test the same Service:

   ```bash
   kubectl -n <namespace> exec <pod> -- sh -c 'nc -vz -w 3 <own-pod-ip> <target-port>'
   kubectl -n <namespace> exec <pod> -- sh -c 'nc -vz -w 3 <service-cluster-ip> <service-port>'
   kubectl -n <namespace> exec <other-pod> -- sh -c 'nc -vz -w 3 <service-cluster-ip> <service-port>'
   ```

   Expected for this cause: the Pod IP succeeds, the Service times out from the Pod itself, and the Service succeeds from the other Pod. If the Pod IP also fails, the application does not listen on the Pod interface; that is a different problem.

2. Rule out selector, Endpoints and policy problems:

   ```bash
   kubectl -n <namespace> get svc,endpoints <service> -o wide
   kubectl -n <namespace> get networkpolicy
   ```

   Expected for this cause: the Endpoints list the affected Pod with the right target port, and no policy restricts that port.

3. Check whether the `ovs-ovn` DaemonSet is fully updated:

   ```bash
   kubectl -n kube-system get ds ovs-ovn
   ```

   Expected for this cause: `UP-TO-DATE` is lower than `DESIRED`, and the update strategy read in Resolution step 1 is `OnDelete`. With `UP-TO-DATE` equal to `DESIRED` and all `ovs-ovn` Pods on the template image, this cause does not apply.
