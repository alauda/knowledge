---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Editing a platform-managed workload fails because vsentry.kb.io reports a ResourcePatch conflict on ACP

## Issue

A change to a platform-managed workload is rejected every time it is submitted. For example, raising the CPU or memory requests and limits of the `calico-node` DaemonSet in `kube-system`, from the console or with `kubectl edit`, fails with:

```text
error: daemonsets.apps "calico-node" could not be patched: admission webhook "vsentry.kb.io" denied the request: Operation cannot be fulfilled on resourcepatches.operator.alauda.io "rp-<id>": the object has been modified; please apply your changes to the latest version and try again
You can run `kubectl replace -f /tmp/kubectl-edit-<n>.yaml` to try this update again.
```

From the console the same message comes back in an HTTP `500` response to the `PATCH` of the workload (`"status": "Failure"`, `"code": 500`). The workload keeps its old values. Retrying, or running the suggested `kubectl replace`, gives the same error with the same ResourcePatch name.

This is not the normal message for an edit of a platform-managed resource. A normal edit returns `admission webhook "vsentry.kb.io" denied the request: The operation is denied, but ResourcePatch <name> is created. Please wait sentry to apply the ResourcePatch.`, and the change is then applied by `sentry`; that behavior is described in "CoreDNS Host Alias records do not take effect because a ResourcePatch removes data hosts from cpaas-coredns on ACP".

## Root Cause

### Cause 1: the ResourcePatch left by an earlier edit of the workload is faulty

Platform components rendered from a chart are protected by the `sentry` validating webhook `vsentry.kb.io`. A direct change to such an object is not written to the object itself; it is recorded in a ResourcePatch (`rpch`, `resourcepatches.operator.alauda.io`) whose `spec.target` names the object and whose `spec.release` names the owning release (for `calico-node`, release `cpaas-system/cpaas-calico`). `sentry` then applies the ResourcePatch on top of the chart.

A later edit of the same workload is recorded in the ResourcePatch that already targets it, so its `spec.jsonPatch` accumulates the operations of all earlier edits (for example an added `kubectl.kubernetes.io/restartedAt` annotation, an added `serviceAccount` or `affinity`, or a `remove` of an environment variable by index such as `/spec/template/spec/containers/0/env/14`).

When the ResourcePatch created by an earlier edit of the workload is faulty, the webhook cannot record the new edit in it: the write to the ResourcePatch fails with `the object has been modified`, so the edit is denied. The ResourcePatch itself can still show `status.phase: Active`. Submitting the edit again does not help. Deleting the faulty ResourcePatch, putting the workload back on its default configuration and then making the change again lets the change through.

## Resolution

### Cause 1: the ResourcePatch left by an earlier edit of the workload is faulty

Run the commands on the cluster where the workload runs. If `kubectl get rpch -A` shows a namespace for the ResourcePatch, add `-n <namespace>` to the `rpch` commands.

1. Read the ResourcePatch named in the error and confirm it targets the workload you edited:

   ```bash
   kubectl get rpch <rp-name> -o yaml
   ```

   `spec.target` must show the workload (for example `kind: DaemonSet`, `name: calico-node`, `namespace: kube-system`). Write down every operation in `spec.jsonPatch`: these are the earlier customizations of the workload. Find out from whoever made them which ones are still needed.

2. Back up the ResourcePatch and the workload:

   ```bash
   mkdir -p "$HOME/rpch-backup"
   kubectl get rpch <rp-name> -o yaml > "$HOME/rpch-backup/<rp-name>.yaml"
   kubectl -n <namespace> get <kind> <workload> -o yaml > "$HOME/rpch-backup/<workload>.before.yaml"
   ```

3. Delete the ResourcePatch.

   > **Warning:** Deleting the ResourcePatch drops every customization recorded in its `spec.jsonPatch` from the workload, not only the failed edit. For a workload such as `calico-node`, the Pods are updated when the workload returns to its default configuration, which briefly affects the node network component on each node as its Pod is replaced. Precondition: only when the denial names this ResourcePatch, its `spec.target` is the workload you edited, the same error repeats on every attempt, and the backups from step 2 are written. Do it in a maintenance window for node-level components. Rollback: remove `metadata.resourceVersion`, `metadata.uid` and `metadata.creationTimestamp` from the backup and run `kubectl apply -f "$HOME/rpch-backup/<rp-name>.yaml"`.

   ```bash
   kubectl delete rpch <rp-name>
   kubectl get rpch <rp-name>
   ```

   The second command must return `NotFound`.

4. Make sure the workload is back on its default configuration before you change it again. Compare it with the operations you wrote down in step 1; none of them should still be present:

   ```bash
   kubectl -n <namespace> get <kind> <workload> -o yaml > "$HOME/rpch-backup/<workload>.after.yaml"
   diff "$HOME/rpch-backup/<workload>.before.yaml" "$HOME/rpch-backup/<workload>.after.yaml"
   ```

5. Make the intended change again, one change at a time, from the console or with `kubectl edit`:

   ```bash
   kubectl -n <namespace> edit <kind> <workload>
   ```

   The reply `The operation is denied, but ResourcePatch <name> is created. Please wait sentry to apply the ResourcePatch.` is expected; do not submit the change a second time. Check that the new values are on the workload:

   ```bash
   kubectl -n <namespace> get <kind> <workload> \
     -o jsonpath='{range .spec.template.spec.containers[*]}{.name}{"\t"}{.resources}{"\n"}{end}'
   kubectl get rpch -A | grep <workload>
   ```

6. Re-apply, in the same way, any earlier customization from step 1 that is still needed. An index-based `remove` (such as `/spec/template/spec/containers/0/env/14`) points at a position, not a name; check which entry is at that position in the current workload before you remove it again.

## Diagnostic Steps

1. Read the full denial. The name after `resourcepatches.operator.alauda.io` is the ResourcePatch to inspect, and the text after it tells the cases apart:

   - `the object has been modified; please apply your changes to the latest version and try again`, the same on every attempt: this article.
   - `The operation is denied, but ResourcePatch <name> is created`: the normal path; wait for `sentry` to apply the change.

2. List the ResourcePatches with their targets and phase, and find the one for the workload:

   ```bash
   kubectl get rpch -A -o custom-columns='NAME:.metadata.name,KIND:.spec.target.kind,NAMESPACE:.spec.target.namespace,TARGET:.spec.target.name,RELEASE:.spec.release,PHASE:.status.phase'
   ```

   Expected for this cause: one row whose `TARGET` is the workload you edited and whose name matches the error.

3. Confirm the webhook that denies the edit is the `sentry` one:

   ```bash
   kubectl get validatingwebhookconfiguration sentry -o yaml | grep -n -A3 'vsentry.kb.io'
   ```

4. Check the `sentry` log for that ResourcePatch:

   ```bash
   kubectl -n cpaas-system logs deploy/sentry --tail=300 | grep <rp-name>
   ```

   ResourcePatches in `Failed` with `invalid index referenced` errors repeating in the log, or one `sentry` Pod at its CPU limit, are a different problem; see "sentry at full CPU or a redeployed component fails because of Failed or leftover ResourcePatches on ACP".

5. After the fix, the edit returns the normal `ResourcePatch <name> is created` message or succeeds, and the values from step 5 of the Resolution show on the workload.
