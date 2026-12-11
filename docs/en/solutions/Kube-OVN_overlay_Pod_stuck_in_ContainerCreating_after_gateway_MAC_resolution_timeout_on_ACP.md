---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Kube-OVN overlay Pod stays in ContainerCreating after a gateway MAC resolution timeout on ACP

## Issue

A Pod on a Kube-OVN overlay network may first report `Readiness probe failed: HTTP probe failed with statuscode: 503`. After the Pod is restarted, it can remain in `ContainerCreating`, and Pod sandbox creation fails with an error similar to:

```text
FailedCreatePodSandbox ... request ip return 500 ... is not ready for interface eth0 after 200 checks: resolve MAC address of <gateway> timeout: read packet ...: i/o timeout
```

The failure can affect Pod creation on one node while other nodes continue to create Pods normally.

## Root Cause

### Cause 1: kube-ovn-cni cannot resolve the overlay gateway MAC on the affected node

The `kube-ovn-cni` Pod on the affected node timed out while resolving the overlay gateway MAC. The gateway had no entry in the node's neighbor table. The lower-level reason for the missing neighbor entry was not established. Restarting `kube-ovn-cni` and `ovs-ovn` on the hosting node restored networking and allowed the affected Pod to start normally.

## Resolution

### Cause 1: kube-ovn-cni cannot resolve the overlay gateway MAC on the affected node

1. Confirm the failure signature before restarting anything:

   ```bash
   kubectl -n kube-system logs <kube-ovn-cni-pod> --tail=200 | grep -E '<gateway>|resolve MAC|i/o timeout'
   ip neigh show <gateway>
   ```

   Continue only when the CNI log contains the gateway MAC resolution timeout and the gateway has no neighbor entry on the affected node.

2. Save the component logs and restart `kube-ovn-cni` and `ovs-ovn` on the hosting node.

   > **Warning:** Deleting `kube-ovn-cni` and `ovs-ovn` interrupts Pod sandbox creation and networking on the affected node until both replacement Pods are Ready. Use this only when the gateway-MAC timeout signature is confirmed, one node at a time, preferably in a maintenance window. Save the logs first; the DaemonSets recreate the Pods, so there is no configuration rollback.

   ```bash
   kubectl -n kube-system logs <kube-ovn-cni-pod> --tail=500 > /root/kube-ovn-cni.before-restart.log
   kubectl -n kube-system logs <ovs-ovn-pod> --tail=500 > /root/ovs-ovn.before-restart.log
   kubectl -n kube-system delete pod <kube-ovn-cni-pod> <ovs-ovn-pod>
   kubectl -n kube-system get pod -o wide | grep -E 'kube-ovn-cni|ovs-ovn'
   ```

3. Wait for both replacement Pods to become Ready, then retry creating the affected workload. If the timeout remains, do not repeatedly restart the networking Pods; continue with node, gateway, and Kube-OVN diagnostics.

## Diagnostic Steps

1. Identify the node hosting the stuck Pod and inspect its CNI Pod:

   ```bash
   kubectl get pod -A -o wide | grep ContainerCreating
   kubectl -n kube-system get pod -o wide -l app=kube-ovn-cni
   ```

   The stuck Pod and the CNI Pod on the same node identify the node to inspect.

2. Check the CNI error and the neighbor table on that node:

   ```bash
   kubectl -n kube-system logs <kube-ovn-cni-pod> --tail=200 | grep -E 'resolve MAC|i/o timeout|<gateway>'
   ip neigh show <gateway>
   ```

   `resolve MAC address ... timeout` or `read packet ... i/o timeout`, together with no neighbor entry for `<gateway>`, matches this cause. A different error requires a different Kube-OVN troubleshooting path.

3. Confirm the subnet and gateway configuration:

   ```bash
   kubectl get subnet -o custom-columns=NAME:.metadata.name,CIDR:.spec.cidrBlock,GW:.spec.gateway,TYPE:.spec.gatewayType,VLAN:.spec.vlan,PROVIDER:.spec.provider
   ```

   Use this output to verify which subnet owns `<gateway>` and whether the affected Pod uses an overlay network.
