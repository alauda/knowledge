---
kind:
  - Troubleshooting
products:
  - Alauda DevOps
ProductsVersion:
  - "4.3"
---

# katanomi restarts or crash-loops: cache sync timeout, PipelineRun backlog, OOMKilled proxy, or webhook PEM error on ACP

## Issue

A katanomi component is unhealthy, and DevOps functions that depend on it fail with it:

- katanomi restarts often with `failed to wait for secret caches to sync: timed out waiting for cache to be synced`; pipelines stop triggering automatically and then fail when run manually. Scaling katanomi out makes it worse.
- `katanomi-controller` crash-loops with `failed to list *v1beta1.PipelineRun ... Client.Timeout`, and creating Pods fails afterwards.
- `katanomi-proxy` is in `CrashLoopBackOff` with `Reason: OOMKilled` and `Exit Code: 137`.
- Creating a pipeline reports that graphical rendering failed (`图形化渲染失败`), or a Tekton CI pipeline cannot start with `Pipeline <namespace>/<run> can't be Run; it contains Tasks that don't exist: Couldn't retrieve Task "resolver type cluster\nname = katanomi-git-clone\n": error requesting remote resource: resolution took longer than global timeout of 1m0s`, while `katanomi-controller` keeps restarting.
- After etcd was rolled back, integrating Harbor fails and `katanomi-controller` exits with `controller setup error` and `unable to parse bytes as PEM block`.

The katanomi instance is a `Katanomi` object (`operators.katanomi.dev/v1alpha1`, for example `katanomi-sample` or `katanomi-global`); its chart values are overridden under `spec.helmValues`. Find the Pods with `kubectl get pods -A | grep katanomi` and the instance with `kubectl get katanomi -A`. `katanomi-controller` uses a 10-second timeout on its calls to kube-apiserver.

Related articles: [DevOps selectors, task sources, Harbor integration, or statistics fail while katanomi Pods are Running on ACP](DevOps_selectors_task_sources_Harbor_integration_or_statistics_fail_while_katanomi_Pods_are_Running_on_ACP.md) covers failures while the katanomi Pods stay healthy.

## Root Cause

### Cause 1: katanomi exits after an informer cache sync timeout

katanomi logs reconcile errors such as `"failed to reconcile build"` and `"update status failed"` with `client rate limiter Wait returned an error: context canceled`, then `Stopping and waiting for caches`, and finally the fatal `error to start func ... failed to wait for secret caches to sync: timed out waiting for cache to be synced`, after which the process exits. The REST client timeout is too short for the API responses on that cluster. Setting `spec.helmValues.global.restConfig.timeout: 1m` on the katanomi instance stops the restarts. More replicas do not help.

### Cause 2: `katanomi-controller` crash-loops because listing PipelineRuns takes longer than 10 seconds

The controller events show `Back-off restarting failed container manager` with a large count, and its log repeats:

```text
failed to list *v1beta1.PipelineRun: unexpected error when reading response body. Please retry. Original error: net/http: request canceled (Client.Timeout or context cancellation while reading body)
Get "https://<apiserver>:443/apis/tekton.dev/v1beta1/pipelineruns?limit=500&resourceVersion=0&timeout=10s": net/http: request canceled (Client.Timeout exceeded while awaiting headers)
```

followed by `failed to wait for secret caches to sync` and `Shutdown signal received`. Thousands of historical PipelineRuns (for example about 3300, most `Failed` and up to about 200 days old) have accumulated, so `kubectl get pipelineruns` takes longer than the controller's 10-second limit (for example 12 seconds). The controller treats the API as unavailable, drops the connection, and restarts. Cleaning up old run records restores service; without retention, the backlog builds up again.

### Cause 3: `katanomi-proxy` is OOMKilled at a 100Mi memory limit

`katanomi-proxy` restarts hundreds of times (`State: Waiting`, `Reason: CrashLoopBackOff`). Each start lasts a few seconds before the kernel kills the `proxy` container for exceeding its `100Mi` limit (requests `50m` CPU and `50Mi`, limits `100m` CPU and `100Mi`). The container never becomes ready. The limit is rendered from the `Katanomi` resource, so it has to be raised there.

### Cause 4: `katanomi-controller` restart loop on an Alauda DevOps v3 release older than v3.20.35

Older Alauda DevOps v3 (katanomi) releases contain a defect that makes `katanomi-controller` restart continuously; one form is a controller that watches `ClusterTask` unconditionally. Two symptoms follow:

- On the global cluster, creating a pipeline reports that graphical rendering failed. `katanomi-controller` replicas in `cpaas-system` have hundreds of restarts, and the controller log (logger `controller.archive-deliveries`) repeats `"msg":"error to get cluster"` and `"multi-cluster client get error"` with `client rate limiter Wait returned an error: context canceled`.
- On a workload cluster that runs an older katanomi (for example `3.20.34`) than the global cluster (`v3.20.35`), Tekton's cluster resolver cannot return katanomi Tasks within the `1m0s` global timeout, although `kubectl get task -n katanomi-system` lists the Task and the PipelineRun's `taskRef` (`resolver: cluster`, `kind: task`, `namespace: katanomi-system`) matches it.

Upgrading Alauda DevOps v3 to v3.20.35 or later, with the same version on workload clusters as on the global cluster, stops the restarts.

### Cause 5: `katanomi-controller` setup fails after an etcd rollback because a courier webhook has a broken CA bundle

`katanomi-controller` fails in the setup of `taskinstaller-notificationtemplate` while importing `/var/run/ko/notificationtemplates/builds.build.deleted.template.yaml`, logs a `fatal` `controller setup error`, and exits:

```text
failed calling webhook "ait.notification.template.mutating.alauda.io": could not get REST client: unable to load root certificates: unable to parse bytes as PEM block
```

The webhook named in the error belongs to the courier component, not to katanomi. The etcd rollback left courier's webhook configuration with a CA bundle that does not parse, so kube-apiserver cannot build a client for that webhook, and every write it intercepts fails. Regenerating katanomi's own `katanomi-webhook-serving-cert` Secret does not help. Deleting courier's faulty webhook configuration and letting it be regenerated restores `katanomi-controller` and the Harbor integration.

## Resolution

### Cause 1: katanomi exits after an informer cache sync timeout

1. Confirm the exit reason in the previous container's log:

   ```bash
   kubectl -n <katanomi-namespace> logs <katanomi-pod> --previous | grep -Ei 'timeout|cache|sync'
   kubectl get katanomi -A
   ```

2. Set the global REST client timeout of the instance to `1m` under `spec.helmValues` (from OperatorHub: `katanomi-operator` > the instance > **Update Instance**, or with `kubectl edit`). Merge the key into the existing `spec.helmValues`; do not replace other keys.

   ```yaml
   spec:
     helmValues:
       global:
         restConfig:
           timeout: 1m
   ```

   > **Warning:** Editing the katanomi instance makes the operator roll katanomi; DevOps functions pause until the Pods are Ready. Precondition: the restarts follow a cache sync timeout. Save the instance first. Rollback: `kubectl apply -f /tmp/katanomi-instance.yaml`.

   ```bash
   kubectl -n <namespace> get katanomi <name> -o yaml > /tmp/katanomi-instance.yaml
   kubectl -n <namespace> edit katanomi <name>
   ```

3. The restart count stops increasing. If a pipeline still fails afterwards, read its own error; for example, a `401 Unauthorized` while exporting the build cache to Harbor is a wrong password in the pipeline's Harbor credential, which is fixed in that credential.

### Cause 2: `katanomi-controller` crash-loops because listing PipelineRuns takes longer than 10 seconds

1. Measure the list time and count the runs:

   ```bash
   time kubectl get pipelineruns -A > /dev/null
   kubectl get pipelineruns -A --no-headers | wc -l
   kubectl get pipelineruns -n <namespace> --sort-by=.metadata.creationTimestamp | head -20
   ```

   A list time above 10 seconds and thousands of PipelineRuns confirm this cause.

2. Delete old, finished runs that are no longer needed.

   > **Warning:** Deleting a PipelineRun deletes its TaskRuns and Pods; its logs and results are gone from the cluster, and this cannot be undone. Precondition: `kubectl get pipelineruns` takes longer than 10 seconds and `katanomi-controller` is crash-looping. Export any runs that must be kept (`kubectl get pipelinerun <name> -n <ns> -o yaml`) and confirm log retention elsewhere. Delete only finished runs.

   ```bash
   kubectl get pipelineruns -n <namespace> --sort-by=.metadata.creationTimestamp \
     -o jsonpath='{range .items[?(@.status.completionTime)]}{.metadata.name}{"\n"}{end}' | head -n <count> > /tmp/old-runs.txt
   xargs -r kubectl delete pipelinerun -n <namespace> < /tmp/old-runs.txt
   time kubectl get pipelineruns -A > /dev/null
   ```

   Repeat per namespace until the list returns well under 10 seconds.

3. `katanomi-controller` stays Running. Keep the run count down afterwards with the retention settings of the pipelines.

### Cause 3: `katanomi-proxy` is OOMKilled at a 100Mi memory limit

1. Confirm the OOM and the current limit:

   ```bash
   kubectl get pods -A | grep katanomi-proxy
   kubectl -n <namespace> describe pod <katanomi-proxy-pod> | grep -E -A3 'Last State|Limits|Requests'
   ```

2. Raise the proxy resources in the `Katanomi` resource so that the operator renders the new value; a change made only on the Deployment can be reverted. Merge into the existing `spec.helmValues`:

   ```yaml
   spec:
     helmValues:
       proxy:
         resources:
           limits:
             cpu: "4"
             memory: 8Gi
   ```

   > **Warning:** Changing the `Katanomi` resource rolls the components it renders. Precondition: `katanomi-proxy` was last terminated with `OOMKilled` at its current limit. Save the YAML first with `kubectl get katanomi <name> -n <namespace> -o yaml > /tmp/katanomi.yaml`. Rollback: apply the saved YAML.

   ```bash
   kubectl edit katanomi <name> -n <namespace>
   ```

3. `katanomi-proxy` becomes Ready and its restart count stays stable. Another `OOMKilled` means the new limit is still too low.

### Cause 4: `katanomi-controller` restart loop on an Alauda DevOps v3 release older than v3.20.35

1. Read the katanomi version on the global cluster and on the cluster that runs the pipeline, and the controller restart count:

   ```bash
   kubectl get csv -A | grep -i katanomi
   kubectl get pods -A -o wide | grep katanomi-controller
   ```

2. Upgrade Alauda DevOps v3 on that cluster to v3.20.35 or later, to the same version as the global cluster: upload the operator package built for the cluster's CPU architecture, then upgrade from **Administrator** > **Marketplace** > **OperatorHub**.

   > **Warning:** The upgrade rolls every katanomi component on that cluster; DevOps pages, integrations, triggers, and new pipeline runs are unavailable until the new Pods are Ready. Precondition: `katanomi-controller` is in a restart loop and the version is older than v3.20.35. Upgrade in a maintenance window. If `katanomi-operator` goes into `CrashLoopBackOff` right after the upgrade, check that the uploaded package matches the node architecture; upload the correct package and upgrade again.

3. The CSV is `Succeeded` at the new version, the controller restart count stays flat, graphical rendering works, and pipelines start without the resolver timeout. Pipeline templates can need adaptation to the new release afterwards; a release run that fails with `error: resource request in progress` while templates are being adapted is a separate task.

### Cause 5: `katanomi-controller` setup fails after an etcd rollback because a courier webhook has a broken CA bundle

1. Find the webhook configuration that contains `ait.notification.template.mutating.alauda.io` and check its CA bundle:

   ```bash
   kubectl -n cpaas-system logs deploy/katanomi-controller --tail=200 | grep -E 'controller setup error|PEM'
   kubectl get mutatingwebhookconfigurations -o jsonpath='{range .items[*]}{.metadata.name}{": "}{range .webhooks[*]}{.name}{" "}{end}{"\n"}{end}' | grep ait.notification.template
   kubectl get mutatingwebhookconfiguration <webhook-config> \
     -o jsonpath='{.webhooks[?(@.name=="ait.notification.template.mutating.alauda.io")].clientConfig.caBundle}' \
     | base64 -d | openssl x509 -noout -subject -enddate
   ```

   An `openssl` error such as `unable to load certificate`, or an empty `caBundle`, confirms the faulty object.

2. Save it, then delete it so that courier regenerates it.

   > **Warning:** While the webhook configuration is absent, writes that courier's webhook normally mutates are not mutated. Precondition: `katanomi-controller` fails with `unable to parse bytes as PEM block` for this webhook, and the `openssl` check fails. Rollback: `kubectl apply -f /tmp/courier-webhook.yaml`; this restores the faulty object, so use it only if no new one is generated.

   ```bash
   kubectl get mutatingwebhookconfiguration <webhook-config> -o yaml > /tmp/courier-webhook.yaml
   kubectl delete mutatingwebhookconfiguration <webhook-config>
   kubectl get mutatingwebhookconfigurations | grep <webhook-config>
   ```

   If `kubectl get validatingwebhookconfigurations` also lists a courier configuration whose CA bundle fails the same check, treat it the same way.

3. Once the configuration is back, restart `katanomi-controller` if it is still in back-off, and retry the Harbor integration. The controller stays Running and the integration completes. If no new webhook configuration appears, collect the courier Pod logs for technical support.

## Diagnostic Steps

```bash
kubectl get pods -A | grep katanomi
kubectl get pods -A | grep katanomi | awk '$5 > 5'
kubectl get events -A --sort-by=.lastTimestamp | grep -i katanomi | tail -20
```

| What you see | Cause |
| --- | --- |
| Restarts after `client rate limiter Wait returned an error: context canceled` and `timed out waiting for cache to be synced` | Cause 1 |
| `pipelineruns?limit=500&resourceVersion=0&timeout=10s` timeouts, and `kubectl get pipelineruns` takes more than 10 seconds | Cause 2 |
| `katanomi-proxy` `OOMKilled` at `100Mi` | Cause 3 |
| `katanomi-controller` keeps restarting on a release older than v3.20.35, graphical rendering fails, or `resolution took longer than global timeout of 1m0s` | Cause 4 |
| `controller setup error` with `unable to parse bytes as PEM block` for `ait.notification.template.mutating.alauda.io` after an etcd rollback | Cause 5 |

katanomi restarts together with `clock difference against peer` in the etcd log are control-plane clock skew; see [Pipeline fails with 401, tls internal error, or API timeouts from clock skew, a shared credential, or the network on ACP](Pipeline_fails_with_401_tls_internal_error_or_API_timeouts_from_clock_skew_a_shared_credential_or_the_network_on_ACP.md). A continuous-build HTTP 500 with `katanomi-controller` in `ImagePullBackOff` is covered in [Pipeline task Pod does not start: connector-csi OOMKilled, controller image pull, Connector placeholder, or PodSecurity](Pipeline_task_Pod_does_not_start_connector-csi_OOMKilled_controller_image_pull_Connector_placeholder_or_PodSecurity.md).
