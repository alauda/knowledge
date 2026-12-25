---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# nevermore DaemonSet is not scheduled on nodes with unlisted taints on ACP

## Issue

The `nevermore` DaemonSet has no Pod on some nodes. Those nodes have taints, and the DaemonSet's tolerations include only the platform's default taints: `master`, `control-plane`, `cpaas-system`, and `infra` with effect `NoSchedule`.

## Root Cause

### Cause 1: a node taint is not listed in nevermore's tolerations

A DaemonSet Pod can be scheduled onto a tainted node only when its Pod specification tolerates every taint that blocks scheduling. The default `nevermore` tolerations cover these `NoSchedule` taints:

```yaml
tolerations:
  - effect: NoSchedule
    key: node-role.kubernetes.io/master
    operator: Exists
  - effect: NoSchedule
    key: node-role.kubernetes.io/control-plane
    operator: Exists
  - effect: NoSchedule
    key: node-role.kubernetes.io/cpaas-system
    operator: Exists
  - effect: NoSchedule
    key: node-role.kubernetes.io/infra
    operator: Exists
```

A different taint key or effect is not tolerated by that default list, so the scheduler leaves `nevermore` absent from the node.

## Resolution

### Cause 1: a node taint is not listed in nevermore's tolerations

1. Identify a node without a `nevermore` Pod and list its taints:

   ```bash
   kubectl get nodes
   kubectl get node <node-name> -o jsonpath='{.spec.taints}'
   kubectl -n cpaas-system get pods -l app.kubernetes.io/name=nevermore -o wide
   ```

2. Inspect the tolerations currently used by the DaemonSet:

   ```bash
   kubectl -n cpaas-system get ds nevermore \
     -o jsonpath='{.spec.template.spec.tolerations}'
   kubectl -n cpaas-system describe pod <nevermore-pod> | grep -A8 -E 'Events|Tolerations'
   ```

3. Add one toleration matching each additional taint to the `nevermore` DaemonSet. For a taint with key `<taint-key>` and effect `NoSchedule`, the entry is:

   ```yaml
   tolerations:
     - key: <taint-key>
       operator: Exists
       effect: NoSchedule
   ```

   If the taint has another effect, use that effect in the toleration. Keep the existing platform tolerations and add the new entries; do not replace the whole list.

   > **Warning:** Editing the DaemonSet rolls `nevermore` Pods as the template changes, temporarily pausing log collection on nodes being updated. Precondition: the node's taint and the missing matching toleration are confirmed. Rollback: remove only the added toleration and wait for the DaemonSet to roll back.

   ```bash
   kubectl -n cpaas-system edit ds nevermore
   ```

4. Confirm that a `nevermore` Pod is scheduled on the node and becomes Ready:

   ```bash
   kubectl -n cpaas-system get pods -l app.kubernetes.io/name=nevermore -o wide
   kubectl -n cpaas-system get ds nevermore
   ```

   The DaemonSet's `DESIRED`, `CURRENT`, and `READY` counts should include the previously excluded node.

## Diagnostic Steps

1. Compare nodes with `nevermore` Pods to all nodes:

   ```bash
   kubectl get nodes -o wide
   kubectl -n cpaas-system get pods -l app.kubernetes.io/name=nevermore -o wide
   ```

   A node listed by `kubectl get nodes` but absent from the DaemonSet's Pod list is a candidate for a scheduling restriction.

2. Check the scheduler event for a Pod that cannot be placed:

   ```bash
   kubectl -n cpaas-system get events --sort-by=.lastTimestamp | grep -i nevermore | tail -20
   ```

   A message such as `had untolerated taint` identifies this cause. `Insufficient cpu`, node affinity, or an image-pull error requires a different investigation.

3. Compare the node taints and the DaemonSet tolerations. Every taint that has an effect of `NoSchedule` or `NoExecute` must have a matching toleration before the Pod can be scheduled or retained on that node.
