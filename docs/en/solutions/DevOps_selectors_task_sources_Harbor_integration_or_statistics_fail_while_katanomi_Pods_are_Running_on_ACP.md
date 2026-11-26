---
kind:
  - Troubleshooting
products:
  - Alauda DevOps
ProductsVersion:
  - "4.3"
---

# DevOps selectors, task sources, Harbor integration, or statistics fail while katanomi Pods are Running on ACP

## Issue

DevOps pages that read from katanomi stop working, while `kubectl get pods -A | grep katanomi` shows the katanomi Pods `Running`:

- After a successful Harbor integration, the integration shows an alert that the liveness request to `katanomi-plugin` timed out (`dial tcp <service-ip>:80: i/o timeout`), and images cannot be selected when assigning a project.
- The image version dropdown does not open when a container image is updated, or the image list does not load in the image selection dialog.
- A CI build cannot find the `build-image-buildkit` task source, although another environment has it.
- Every step of a pipeline in the graphical editor reports `找不到此任务的源，请重新选择任务。` (cannot find the source of this task, please reselect the task), the task selection panel shows `无数据` (no data), and the browser receives `401` responses even for `admin`.
- Pipeline overview and statistics fail with `502 Bad Gateway` on `/devops/api/v1/observability/pipelines/<project>/days`, and with `400` and `no available clusters were acquired` on `/katanomi/statistics/v1alpha1/project/<project>/buildruns`.
- During an inspection, the kube-apiserver logs show the katanomi webhook rejecting create and update requests.

katanomi Pods run in `cpaas-system` on the global cluster (for example `katanomi-api` and `katanomi-plugin`) and on the clusters that run pipelines. Find them with `kubectl get pods -A | grep katanomi`. When the katanomi Pods themselves restart or crash-loop, see [katanomi restarts or crash-loops: cache sync timeout, PipelineRun backlog, OOMKilled proxy, or webhook PEM error on ACP](katanomi_restarts_or_crash-loops_cache_sync_timeout_PipelineRun_backlog_OOMKilled_proxy_or_webhook_PEM_error_on_ACP.md).

## Root Cause

### Cause 1: katanomi serves stale state until its components are restarted

Different symptoms share the same recovery: the Harbor integration timeout to `katanomi-plugin`, the image version dropdown that does not open, the missing `build-image-buildkit` source, and the task source errors with `401` for `admin`. In each, restarting the katanomi components (on the cluster that runs the pipeline, or on the global cluster for an integration) restored the function. katanomi components that have been running for a very long time (for example about a year) without a restart are typical. A deeper cause has not been established.

A build that fails with `tasks.tekton.dev "build-image-buildkit" not found`, on a cluster where `kubectl get clustertask -A` returns `No resources found`, is not this cause: that pipeline still references a removed ClusterTask; see [PipelineRun stuck after referencing a removed ClusterTask kind: migrate to a Tekton cluster resolver](PipelineRun_stuck_after_referencing_a_removed_ClusterTask_kind_migrate_to_a_Tekton_cluster_resolver.md).

For other Harbor integration failures, see [Harbor toolchain integration fails: images not selectable, katanomi-plugin timeout, or push asks for credentials](Harbor_toolchain_integration_fails_images_not_selectable_katanomi-plugin_timeout_or_push_asks_for_credentials.md).

### Cause 2: `no available clusters were acquired` because the business cluster's control plane is abnormal

The statistics API returns `400` with `"status": "Failure"` and a message of the form `no available clusters were acquired, project <project>, eliminated map[...]`. The eliminated map lists the project's business cluster with its namespaces. katanomi excludes a cluster it cannot use, so no cluster serves the project and the overview and statistics calls fail. A control-plane (master) node of that business cluster is abnormal. Restarting `katanomi-api`, `devops-api`, or `courier` does not help.

### Cause 3: the katanomi webhook rejects `version-scheme` and `ClusterStage` writes with empty fields

The kube-apiserver logs errors from the katanomi webhook: it rejects writes to a `version-scheme` whose `spec.lifecycle` is an empty array `[]`, and to a `ClusterStage` whose `spec.description` is an empty string `""`. These rejections generally do not affect usage.

## Resolution

### Cause 1: katanomi serves stale state until its components are restarted

1. List the katanomi Pods on the cluster that runs the pipeline (and on the global cluster for integration timeouts), with their ages and restart counts:

   ```bash
   kubectl get pods -A -o wide | grep katanomi
   kubectl get deploy -A | grep katanomi
   ```

2. Save the current logs, then restart the katanomi Deployments.

   > **Warning:** Restarting katanomi interrupts DevOps pages, integrations, triggers, and new pipeline runs on that cluster until the Pods are Ready; running TaskRun Pods keep running. Precondition: the symptom is one of those in Cause 1 and the katanomi Pods are Running. Rollback: none needed; a restart changes no spec.

   ```bash
   for d in $(kubectl -n <katanomi-namespace> get deploy -o name | grep katanomi); do
     kubectl -n <katanomi-namespace> logs "$d" --tail=200 > "/tmp/$(basename "$d").log"
     kubectl -n <katanomi-namespace> rollout restart "$d"
   done
   kubectl -n <katanomi-namespace> get pods | grep katanomi
   ```

   For the image list in the image selection dialog, restarting `katanomi-api` is enough; clear the browser cache afterwards and select the image again.

3. The dropdown, task source, or `build-image-buildkit` source is available again, and the Harbor integration no longer shows the `katanomi-plugin` timeout. If the same failure returns soon, keep the saved logs for technical support.

### Cause 2: `no available clusters were acquired` because the business cluster's control plane is abnormal

1. Capture the failing request and its response in the browser developer tools, and note the cluster in the eliminated map.
2. On that business cluster, check the control plane:

   ```bash
   kubectl get nodes -l node-role.kubernetes.io/control-plane=
   kubectl -n kube-system get pods -l component=etcd -o wide
   kubectl -n kube-system get pods -l component=kube-apiserver -o wide
   ```

   A control-plane node that is `NotReady`, or an unhealthy etcd or kube-apiserver Pod, confirms this cause.

3. Restore or replace the failed control-plane node following the cluster's control-plane procedure. The statistics call returns data instead of `no available clusters were acquired` once the cluster is usable again.

### Cause 3: the katanomi webhook rejects `version-scheme` and `ClusterStage` writes with empty fields

Confirm that katanomi is healthy and that pipelines work:

```bash
kubectl get pods -A | grep katanomi
kubectl api-resources | grep -i katanomi
```

If the katanomi Pods are Running and pipelines run, no action is needed. If pipeline functions fail at the same time, follow the failing symptom in the other causes instead of changing these objects.

## Diagnostic Steps

```bash
kubectl get pods -A | grep katanomi
kubectl get events -A --sort-by=.lastTimestamp | grep -i katanomi | tail -20
```

| What you see | Cause |
| --- | --- |
| katanomi Pods Running; a selector, task source, image list, or Harbor integration fails | Cause 1 |
| `no available clusters were acquired` in a statistics response | Cause 2 |
| Webhook rejections in kube-apiserver logs during an inspection, katanomi healthy | Cause 3 |
| katanomi Pods restart, crash-loop, or are `OOMKilled` | [katanomi restarts or crash-loops](katanomi_restarts_or_crash-loops_cache_sync_timeout_PipelineRun_backlog_OOMKilled_proxy_or_webhook_PEM_error_on_ACP.md) |

katanomi restarts together with `clock difference against peer` in the etcd log are control-plane clock skew; see [Pipeline fails with 401, tls internal error, or API timeouts from clock skew, a shared credential, or the network on ACP](Pipeline_fails_with_401_tls_internal_error_or_API_timeouts_from_clock_skew_a_shared_credential_or_the_network_on_ACP.md).

Related articles: [katanomi restarts or crash-loops: cache sync timeout, PipelineRun backlog, OOMKilled proxy, or webhook PEM error on ACP](katanomi_restarts_or_crash-loops_cache_sync_timeout_PipelineRun_backlog_OOMKilled_proxy_or_webhook_PEM_error_on_ACP.md) covers the katanomi Pods that are themselves unhealthy.
