---
kind:
  - Troubleshooting
products:
  - Alauda Service Mesh
ProductsVersion: []
---

# istio-cni-node Pods raise Unhealthy events Readiness probe failed with statuscode 503 while they stay Ready

## Issue

The platform alert history or the events of namespace `istio-cni` show `Unhealthy` warnings for `istio-cni-node-<suffix>` Pods from time to time, on different nodes:

```text
Warning  Unhealthy  pod/istio-cni-node-<suffix>  Readiness probe failed: HTTP probe failed with statuscode: 503
```

When the Pods are checked, they are `Running`, `READY` is `1/1`, and the restart count does not grow. Business Pods keep running and new Pods still get their network. The events are not timeouts: there is no `context deadline exceeded` or `Client.Timeout exceeded` in them.

## Root Cause

### Cause 1: ServiceAccount token rotation briefly sets the istio-cni readiness to false

`istio-cni-node` is a DaemonSet in namespace `istio-cni`. Its agent uses a projected ServiceAccount token, which the kubelet rotates periodically (about every 48 minutes). The agent watches the token file with fsnotify. When the file changes, it runs its reinstall flow:

1. It sets its readiness flag to false, so `/readyz` returns HTTP `503`.
2. It copies the CNI plugin binaries again and rewrites the kubeconfig that the plugin uses.
3. It sets the readiness flag back to true.

The NotReady window is very short (a median of about 50 ms). The readinessProbe runs every 10 seconds, so now and then a probe lands inside the window and kubelet records a single `Readiness probe failed: HTTP probe failed with statuscode: 503` event. The health endpoint answered; it only reported not ready at that moment.

One failed probe is far below the probe `failureThreshold` of `3`, so the Pod's Ready condition never flips. The `istio-cni-node` DaemonSet has no Service behind it, and the CNI plugin binary runs on the node independently of the agent Pod, so Pod networking is not affected. This is by-design behavior of istio-cni that is known upstream and not fixed yet; the events are alert noise with no business impact.

## Resolution

### Cause 1: ServiceAccount token rotation briefly sets the istio-cni readiness to false

1. Confirm the signature with the Diagnostic Steps: single `statuscode: 503` failures, `READY` stays `1/1`, the restart count does not increase. If any of those does not hold, this article does not apply.

2. No change is required. The events can be treated as noise.

3. Optionally, to make the events rarer, increase the readinessProbe `periodSeconds` of the istio-cni container from `10` to `30`. A longer interval lowers the chance that a probe hits the short NotReady window; it does not remove the window.

   > **Warning:** Changing the Pod template of the DaemonSet restarts every `istio-cni-node` Pod, node by node. Pods that are created on a node while its `istio-cni-node` Pod restarts can be delayed. Do it only when the signature above is confirmed, preferably in a maintenance window, and save the DaemonSet first. To roll back, set `periodSeconds` back to `10` (or apply the saved copy after removing `metadata.resourceVersion`), which restarts the Pods again.

   ```bash
   kubectl -n istio-cni get ds istio-cni-node -o yaml > istio-cni-node-ds.backup.yaml
   kubectl -n istio-cni get ds istio-cni-node \
     -o jsonpath='{range .spec.template.spec.containers[*]}{.name}{" "}{.readinessProbe}{"\n"}{end}'
   kubectl -n istio-cni edit ds istio-cni-node
   kubectl -n istio-cni rollout status ds istio-cni-node
   ```

   In the editor, change only `readinessProbe.periodSeconds` of the istio-cni container.

4. Check the probe again after the change and after a Service Mesh upgrade:

   ```bash
   kubectl -n istio-cni get ds istio-cni-node \
     -o jsonpath='{range .spec.template.spec.containers[*]}{.name}{" "}{.readinessProbe.periodSeconds}{"\n"}{end}'
   ```

   The DaemonSet is generated from the mesh's `IstioCNI` resource. If the value is back at `10`, the operator has reconciled the DaemonSet, and the edit has to be applied again.

## Diagnostic Steps

1. List the events and read the message. Each event should be a single readiness failure with status code `503`:

   ```bash
   kubectl -n istio-cni get events --field-selector reason=Unhealthy \
     -o custom-columns='LAST:.lastTimestamp,COUNT:.count,POD:.involvedObject.name,MSG:.message'
   ```

   Expected for this cause: `Readiness probe failed: HTTP probe failed with statuscode: 503`. A message with `context deadline exceeded` or `Client.Timeout exceeded` is a real probe timeout, which is not this cause; check the node and the agent log.

2. Confirm that the Pods stay Ready and do not restart:

   ```bash
   kubectl -n istio-cni get pods -o wide
   kubectl -n istio-cni get pod <istio-cni-node-pod> \
     -o jsonpath='{.status.containerStatuses[*].ready}{" "}{.status.containerStatuses[*].restartCount}{"\n"}'
   ```

   Expected: `true` and a restart count that does not change between checks.

3. Read the probe definition. Expected: an HTTP probe on `/readyz`, `periodSeconds: 10`, `failureThreshold: 3`:

   ```bash
   kubectl -n istio-cni get ds istio-cni-node \
     -o jsonpath='{range .spec.template.spec.containers[*]}{.name}{" "}{.readinessProbe}{"\n"}{end}'
   ```

4. Correlate an event with the agent log of the same Pod. Lines about the token or kubeconfig being rewritten and readiness being set false and then true, at the time of the event, match this cause:

   ```bash
   kubectl -n istio-cni logs <istio-cni-node-pod> --since=2h | grep -i -E 'token|kubeconfig|ready'
   ```

| What you see | Conclusion |
| --- | --- |
| Single `statuscode: 503` events, `READY` stays `1/1`, no restarts | Cause 1: alert noise from token rotation |
| `context deadline exceeded` or `Client.Timeout exceeded` in the probe event | Real probe timeout; not this cause |
| `READY` drops to `0/1`, or the restart count grows | Real istio-cni fault; check the agent log and the node |
