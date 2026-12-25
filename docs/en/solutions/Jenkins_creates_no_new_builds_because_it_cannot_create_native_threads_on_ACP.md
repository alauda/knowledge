---
kind:
  - Troubleshooting
products:
  - Alauda DevOps
ProductsVersion: []
---

# Jenkins creates no new builds after a pipeline trigger because it cannot create native threads on ACP

## Issue

After a pipeline is triggered from CI/CD, no new build task appears in Jenkins. The Jenkins Pod stays `Running`, but its container log repeats:

```text
Failed to start thread - pthread_create failed (EAGAIN) for attributes: stacksize: 1024k
SEVERE hudson.model.AsyncPeriodicWork#doRun: prometheus_async_worker thread failed with error
java.lang.OutOfMemoryError: unable to create native thread: possibly out of memory or process/resource limits reached
```

Other Jenkins background tasks report the same failure, for example the `Kubernetes watch connection detect task`. Because Jenkins cannot create the threads new work needs, the build request from CI/CD never gets a task in Jenkins.

## Root Cause

### Cause 1: the Jenkins container cannot create new native threads

The Jenkins JVM creates a native thread for its background tasks and for each build. When thread creation fails with `pthread_create failed (EAGAIN)` and `java.lang.OutOfMemoryError: unable to create native thread: possibly out of memory or process/resource limits reached`, Jenkins keeps running but cannot start new work, so a pipeline triggered from CI/CD does not appear as a new task in Jenkins. The error message names the two exhausted resources: memory or a process/thread limit. This is not the `OOMKilled` case in which the container is killed and restarted, and not a pipeline blocked by namespace quota. Scaling up the Jenkins environment stops the errors and new tasks are created again.

## Resolution

### Cause 1: the Jenkins container cannot create new native threads

1. Confirm the thread-creation failure in the Jenkins Pod log and read the current resources:

   ```bash
   kubectl get pod -A | grep -i jenkins
   kubectl -n <jenkins-namespace> logs <jenkins-pod> --tail=300 | grep -E 'pthread_create failed|unable to create native thread'
   kubectl -n <jenkins-namespace> describe pod <jenkins-pod> | grep -E -A3 'Limits|Requests|Last State'
   ```

   Expected: the log shows `Failed to start thread - pthread_create failed (EAGAIN)` and `java.lang.OutOfMemoryError: unable to create native thread`, and `Last State` does not show `OOMKilled`.

2. Raise the resources of the Jenkins instance (scale up). Make the change on the Jenkins instance in the toolchain, or on its `jenkins.operator.devops.alauda.io` resource. A change made directly on the Jenkins Pod or Deployment is overwritten by the Jenkins operator.

   > **Warning:** Changing the Jenkins resources restarts Jenkins. Builds that are running stop, and Jenkins is unavailable until the new Pod is Ready. Precondition: the Jenkins log shows `pthread_create failed (EAGAIN)` or `unable to create native thread`, and the container was not `OOMKilled`. Record the current CPU and memory values first. Rollback: set the recorded values again.

   ```bash
   kubectl get jenkins.operator.devops.alauda.io -A
   ```

3. Wait until the Jenkins Pod is `Running` and Ready, then trigger the pipeline again. A new build task appears in Jenkins and starts.

## Diagnostic Steps

```bash
kubectl get pod -A | grep -i jenkins
kubectl -n <jenkins-namespace> logs <jenkins-pod> --tail=300 | grep -E 'pthread_create failed|unable to create native thread|Kubernetes watch connection detect task'
kubectl -n <jenkins-namespace> describe pod <jenkins-pod> | grep -E 'Restart Count|Reason|Limits|Requests'
```

- `pthread_create failed (EAGAIN)` and `java.lang.OutOfMemoryError: unable to create native thread` in the Jenkins log while the Pod stays `Running`: Cause 1.
- The pipeline run stays `排队中` (Queued) because Jenkins is `OOMKilled` or the namespace or project quota is used up: see [Jenkins pipeline stays queued because the namespace or project quota is used up or Jenkins is OOMKilled on ACP](Jenkins_pipeline_stays_queued_because_the_namespace_or_project_quota_is_used_up_or_Jenkins_is_OOMKilled_on_ACP.md).
- Clicking execute produces no execution record, or Jenkins shows `Plugin cannot get mapped Jenkins resource by name`: see [Jenkins pipelines hang or show Plugin cannot get mapped Jenkins resource by name or context canceled on ACP](Jenkins_pipelines_hang_or_show_Plugin_cannot_get_mapped_Jenkins_resource_by_name_or_context_canceled_on_ACP.md).
