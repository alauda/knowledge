---
kind:
  - Troubleshooting
products:
  - Alauda Application Services
ProductsVersion: []
---

# MySQL PXC instance stays down with FULL_PXC_CLUSTER_CRASH after a node network failure on ACP

## Issue

Every database served by a MySQL PXC instance fails at the same time. The trigger is a node-level fault that takes down all PXC members, for example the Pod network failing on a node (`kube-ovn-cni` in `CrashLoopBackOff`). After the network is repaired and the member Pods are running again, the instance is still abnormal, and the `pxc` container log of the members contains:

```text
FULL_PXC_CLUSTER_CRASH
You have the situation of a full PXC cluster crash. In order to restore your PXC cluster, please check the log from all pods/nodes to find the node with the most recent data (the one with the highest sequence number (seqno))
```

The same log names the member with the highest sequence number (seqno) and prints a recovery command of this form:

```text
kubectl exec <instance>-pxc-<n> -c pxc -- sh -c 'kill -s USR1 1'
```

A member Pod may also fail to start for a reason on its node, for example because the container runtime directory on that node is full. That has to be fixed before the cluster can be recovered.

## Root Cause

### Cause 1: every PXC member stopped, and no member is allowed to bootstrap on its own

PXC is a Galera cluster. When all members stop at the same time, none of them knows whether it holds the most recent data, so none of them may form a new cluster by itself: each member recovers its last committed position (seqno) at start, reports it, and waits. The cluster stays down until one member, the one with the highest seqno, is told to bootstrap. The command that the log prints sends `USR1` to PID 1 of that member's `pxc` container; that member then bootstraps the cluster, and the other members join it and take the data from it.

The fault that stopped every member (here, a node network failure) is separate and must be fixed first. Recovering the network does not by itself bring the PXC cluster back.

## Resolution

### Cause 1: every PXC member stopped, and no member is allowed to bootstrap on its own

1. Fix the node fault first. The member Pods must be scheduled and their `pxc` containers running before the seqno can be compared. If a member Pod cannot start because its node is out of disk space (for example the container runtime directory is full), free space on that node first and let the Pod start.

   ```bash
   kubectl get pods -n <namespace> -o wide | grep <instance>-pxc
   kubectl describe pod -n <namespace> <instance>-pxc-<n> | sed -n '/Events:/,$p'
   ```

2. Confirm the signature and find the seed. Read the `pxc` log of every member and note the member the log names as having the highest seqno, and the recovery command it prints:

   ```bash
   for p in $(kubectl get pods -n <namespace> -o name | grep '<instance>-pxc-'); do
     echo "== $p"
     kubectl logs -n <namespace> "$p" -c pxc --tail=300 | grep -E 'FULL_PXC_CLUSTER_CRASH|seqno|kill -s USR1'
   done
   ```

   The seed is the member with the highest numeric seqno. That is the member the log names, and the member whose recovery command is printed.

3. Run the recovery command on the seed only, exactly as the log prints it, with the namespace added.

   > **Warning:** Bootstrapping decides which copy of the data survives. Transactions that exist only on a member with a lower seqno are absent from the recovered cluster. Precondition: only when `FULL_PXC_CLUSTER_CRASH` is in the `pxc` log and you have compared the seqno of every member whose container is running. Run it on exactly one Pod, the one with the highest seqno; never signal two members. Snapshot the member PVCs first if the storage supports it. Rollback: once the cluster has formed, only a restore from backup or snapshot brings back a different copy.

   ```bash
   kubectl exec -n <namespace> <instance>-pxc-<seed> -c pxc -- sh -c 'kill -s USR1 1'
   ```

4. Watch the seed become Ready and the other members join:

   ```bash
   kubectl get pods -n <namespace> -w | grep '<instance>-'
   ```

   All `pxc` Pods reach full readiness and applications can connect again.

## Diagnostic Steps

1. Check that the members are running but the cluster is not formed:

   ```bash
   kubectl get pods -n <namespace> | grep <instance>-pxc
   kubectl logs -n <namespace> <instance>-pxc-0 -c pxc --tail=300 | grep -E 'FULL_PXC_CLUSTER_CRASH|highest sequence number'
   ```

   Expected for this cause: the `FULL_PXC_CLUSTER_CRASH` message, the name of the member with the highest seqno, and the `kill -s USR1 1` command.

2. Tell it apart from look-alikes:

   - No `FULL_PXC_CLUSTER_CRASH` in any member log, and the Pods are not running: fix scheduling, the node network or the node disk first, then read the logs again.
   - A member Pod stays `Pending` or `ContainerCreating`, and its events name a full disk or a network plugin error: the node fault, not the PXC state.
   - The node network plugin is failing (`kube-ovn-cni` restarting, probes on port `10665` refused): see [kube-ovn-cni fails on one node after a NIC rename, clock skew or hostname change on ACP](kube-ovn-cni_fails_on_one_node_after_a_NIC_rename_clock_skew_or_hostname_change_on_ACP.md).
