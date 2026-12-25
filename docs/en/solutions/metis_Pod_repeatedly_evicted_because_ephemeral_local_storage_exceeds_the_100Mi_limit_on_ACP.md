---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# metis Pod repeatedly evicted because ephemeral local storage exceeds the 100Mi limit on ACP

## Issue

The platform component `metis` (Deployment `metis` in `cpaas-system`) raises alerts again and again, often at night. Some `metis` Pods are in `Error` status, and the Pod events show:

```text
Evicted: Pod ephemeral local storage usage exceeds the total limit of containers 100Mi.
Killing: Stopping container metis
```

The Deployment creates a replacement Pod that starts normally, so the visible problem is the recurring eviction, the leftover `Error` Pods, and the alerts they raise. By the time someone looks, the failed Pods may already have been deleted, so the exit code is no longer available.

While investigating, the `metis` log also shows lines such as:

```text
"msg"="failed read certificate" "error"="open /webhook/serving-certs/tls.crt: no such file or directory" "cert"="/webhook/serving-certs/tls.crt" "key"="/webhook/serving-certs/tls.key" "logger"="controller-runtime.certwatcher"
```

That message is not related to the eviction; see Diagnostic Steps.

## Root Cause

### Cause 1: the ephemeral-storage limit of the metis container is too small

The `metis` container is shipped with an `ephemeral-storage` limit of `100Mi`. When the data `metis` writes to its writable layer and logs grows beyond that limit, the kubelet evicts the Pod with `Pod ephemeral local storage usage exceeds the total limit of containers 100Mi.`, and the Deployment starts a new Pod, which fills up again later. Raising CPU or memory does not change this; only the `ephemeral-storage` limit does.

This is a known product defect, fixed in ACP 4.2.5. On earlier versions, raise the `ephemeral-storage` limit of `metis` to `1Gi` as a workaround.

## Resolution

### Cause 1: the ephemeral-storage limit of the metis container is too small

1. Confirm the current limit and save the Deployment:

   ```bash
   kubectl -n cpaas-system get deploy metis \
     -o jsonpath='{range .spec.template.spec.containers[*]}{.name}{"\t"}{.resources}{"\n"}{end}'
   kubectl -n cpaas-system get deploy metis -o yaml > /tmp/metis.deploy.before.yaml
   ```

   Expected for this issue: `ephemeral-storage` `100Mi` under `limits` of the `metis` container.

2. Raise the `ephemeral-storage` limit of the `metis` container to `1Gi`.

   > **Warning:** Editing the Deployment rolls the `metis` Pods. The `metis` webhook and controllers are briefly served by fewer replicas until the new Pods are Ready. Precondition: the eviction message names the `100Mi` container limit, not `The node was low on resource: ephemeral-storage`, and the Deployment was saved in step 1. Rollback: `kubectl apply -f /tmp/metis.deploy.before.yaml`.

   ```bash
   kubectl -n cpaas-system edit deploy metis
   ```

   Under `spec.template.spec.containers[name=metis].resources.limits`, set:

   ```yaml
   ephemeral-storage: 1Gi
   ```

   Leave `requests.ephemeral-storage` as it is, as long as it is not larger than the new limit.

3. Wait for the rollout and confirm the new Pods carry the new limit:

   ```bash
   kubectl -n cpaas-system rollout status deploy/metis
   kubectl -n cpaas-system get pod -o wide | grep metis
   kubectl -n cpaas-system get pod <metis-pod> -o jsonpath='{.spec.containers[?(@.name=="metis")].resources.limits}{"\n"}'
   ```

4. Remove the leftover evicted Pods so that they stop raising alerts. They are not cleaned up automatically.

   > **Warning:** Deleting a Pod removes its status and its last logs. Precondition: the Pod you delete is in `Failed`/`Error` with reason `Evicted`, and the `metis` Deployment shows its replicas Ready. Rollback: none needed; the running replicas are not touched.

   ```bash
   kubectl -n cpaas-system get pod --field-selector=status.phase=Failed | grep metis
   kubectl -n cpaas-system delete pod <evicted-metis-pod>
   ```

5. The permanent fix is ACP 4.2.5 or later. A platform upgrade re-renders the `metis` Deployment; after the upgrade, check the limit again with step 1.

## Diagnostic Steps

1. Read the eviction reason. The `100Mi` container limit in the message identifies this issue:

   ```bash
   kubectl -n cpaas-system get events --sort-by=.lastTimestamp | grep -i metis | tail -n 20
   kubectl -n cpaas-system describe pod <metis-pod> | sed -n '/^Status:/,/^IP:/p;/Limits:/,/Requests:/p;/Events:/,$p'
   ```

   - `Pod ephemeral local storage usage exceeds the total limit of containers 100Mi.`: this issue.
   - `The node was low on resource: ephemeral-storage`: the node's filesystem is full; free space on the node (`df -h /var/lib/kubelet`) instead of raising the limit.

2. Check the free space on the node that hosted the evicted Pod, to rule out a full node:

   ```bash
   kubectl -n cpaas-system get pod <metis-pod> -o jsonpath='{.spec.nodeName}{"\n"}'
   df -h /var/lib/kubelet    # on that node
   ```

3. Ignore the certificate message when it appears on its own. `open /webhook/serving-certs/tls.crt: no such file or directory` from `controller-runtime.certwatcher` in the `metis` log is expected: for security, `metis` deletes the certificate files from the filesystem after loading them into its cache, so a later read of the file fails. It does not affect normal operation and is not the cause of the eviction or the restarts.

4. After the change, watch for a few days. No new `Evicted` event with the `100Mi` message should appear, and the `metis` Pods should stay `Running`.
