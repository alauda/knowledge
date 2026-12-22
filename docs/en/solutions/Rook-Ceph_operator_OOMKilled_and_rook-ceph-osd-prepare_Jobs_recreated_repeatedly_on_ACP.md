---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "3.14.1"
---

# rook-ceph-osd-prepare Jobs are recreated repeatedly and rook-ceph-operator is OOMKilled on a large ACP cluster

## Issue

On a large Alauda Container Platform cluster (for example about 126 nodes) with Rook-Ceph distributed storage, after a node is taken out `rook-ceph-osd-prepare-*` Jobs keep being created and restarting and the storage does not settle. The `rook-ceph-operator` Pod in the `rook-ceph` namespace keeps restarting and is killed with `OOMKilled`; its container memory limit is `1g`. The operator log shows repeated reconcile work for the nodes of the cluster.

## Root Cause

### Cause 1: the Rook operator memory limit is too small for the node event rate of a large cluster

The operator memory limit is `1g`. In rook v1.13.7 the operator's Node watch performs two direct API GET requests synchronously for every Node event and is subject to the client-go default client-side rate limit of 5 QPS. That allows about 150 Node events per minute to be processed; when Node updates exceed that rate, the informer work queue and the Go heap grow until the container is killed with `OOMKilled`.

The repeated reconcile and the `rook-ceph-osd-prepare` Job recreation are a consequence of the restart loop, not the root cause. After each operator restart the in-memory `nodesCheckedForReconcile` set is empty, so the node watcher scans the non-OSD nodes of the cluster again and triggers reconcile, deleting and recreating the `rook-ceph-osd-prepare` Job. The Job churn stops only when the operator stops being OOM-killed.

## Resolution

### Cause 1: the Rook operator memory limit is too small for the node event rate of a large cluster

1. Confirm the signature: the operator Pod restarts, its last state is `OOMKilled`, and the memory limit on the live Deployment is low:

   ```bash
   kubectl -n rook-ceph get pods -o wide | grep rook-ceph-operator
   kubectl -n rook-ceph describe pod <rook-ceph-operator-pod> | grep -A6 -E 'Last State|OOMKilled|Limits'
   kubectl -n rook-ceph get deploy rook-ceph-operator -o jsonpath='{.spec.template.spec.containers[0].resources}{"\n"}'
   kubectl -n rook-ceph get jobs,pods | grep osd-prepare
   ```

   Optionally turn on the operator debug log to see the repeated reconcile:

   ```bash
   kubectl -n rook-ceph get cm rook-ceph-operator-config -o yaml > /tmp/rook-operator-config-before.yaml
   kubectl -n rook-ceph patch cm rook-ceph-operator-config --type merge -p '{"data":{"ROOK_LOG_LEVEL":"DEBUG"}}'
   ```

   Set `ROOK_LOG_LEVEL` back from `/tmp/rook-operator-config-before.yaml` or to its previous value after collecting the logs.

2. Check whether a Subscription in `rook-ceph` carries an operator resource limit, and raise the operator memory limit in the CSV:

   The operator is installed by OLM from the `rook-operator` Subscription in `rook-ceph`. The operator Deployment `rook-ceph-operator` is owned by the CSV of that Subscription. If the Subscription itself configures the operator's limit, that configuration keeps the CSV and the Deployment out of sync, so a change made only in the CSV does not reach the Deployment. Remove the operator limit entry from the Subscription so the CSV value can sync.

   Save both objects before editing:

   ```bash
   kubectl -n rook-ceph get subscription rook-operator -o yaml > /tmp/rook-operator-subscription-before.yaml
   kubectl -n rook-ceph get csv | grep rook-ceph
   ```

   Check the Subscription for an operator limit entry:

   ```bash
   grep -n -A8 -i 'resources\|limits\|memory' /tmp/rook-operator-subscription-before.yaml
   ```

   If it contains the operator memory limit, remove that limit entry from the Subscription and save:

   ```bash
   kubectl -n rook-ceph edit subscription rook-operator
   ```

   Then raise `resources.limits.memory` of the operator container in the CSV:

   ```bash
   kubectl -n rook-ceph edit csv <rook-ceph-csv>
   ```

   Set the operator container's memory limit above `1g`. A limit of `6g` delays the OOM restart to about 3 hours and does not materially affect function, so it is only a mitigation for the restart loop.

   > **Warning:** Editing the CSV rolls the operator Pod. Impact: `rook-ceph-operator` restarts, and prepare and reconcile actions pause until the new Pod is Ready; the running Ceph daemons (mon, mgr, MDS, OSD) are not restarted by this change. Precondition: the OOMKilled operator and the low memory limit are confirmed, and the objects are saved to `/tmp` as above. Rollback: restore the previous resources and re-apply `/tmp/rook-operator-subscription-before.yaml`.

   Confirm that the Deployment picked up the new limit and the new operator Pod is Running:

   ```bash
   kubectl -n rook-ceph get deploy rook-ceph-operator -o jsonpath='{.spec.template.spec.containers[0].resources}{"\n"}'
   kubectl -n rook-ceph rollout status deploy/rook-ceph-operator
   ```

3. The root fix for the Node watch behavior in rook v1.13.7 is a platform upgrade to 4.0.13. Plan the upgrade with the platform upgrade procedure.

   > **Warning:** An ACP upgrade rolls the platform components and workloads it manages. Precondition: a change window and a tested upgrade path; the memory limit change above is only a mitigation and does not stop the operator from being OOM-killed eventually. Rollback: the upgrade's own rollback procedure.

## Diagnostic Steps

```bash
kubectl -n rook-ceph get pods -o wide | grep -E 'rook-ceph-operator|osd-prepare'
kubectl -n rook-ceph describe pod <rook-ceph-operator-pod> | grep -A6 -E 'Last State|OOMKilled|Limits'
kubectl -n rook-ceph get deploy rook-ceph-operator -o jsonpath='{.spec.template.spec.containers[0].resources}{"\n"}'
kubectl -n rook-ceph get subscriptions.operators.coreos.com rook-operator -o yaml | grep -n -A8 -i 'resources\|limits\|memory'
kubectl -n rook-ceph logs deploy/rook-ceph-operator --tail=100 | grep -iE 'reconcil|node|prepare'
```

- The operator Pod has restarts with `Last State: Terminated`, `Reason: OOMKilled`, and its memory limit is `1g` or another value below what the node event rate needs: Cause 1. Raise the limit (and clear a Subscription limit override) or upgrade to 4.0.13.
- `rook-ceph-osd-prepare` Jobs are recreated while the operator is OOM-restarting: consequence of Cause 1, not a separate disk or OSD problem.
- If the operator Pod is not restarting and has no OOM kill, this cause does not apply; check the `rook-ceph-osd-prepare` Pod logs and events for a disk or device problem instead.
