---
kind:
  - Troubleshooting
products:
  - Alauda DevOps
  - Alauda Container Platform
ProductsVersion:
  - 4.0.11
---

# Jenkins pipeline stays queued because the namespace or project quota is used up or Jenkins is OOMKilled on ACP

## Issue

A DevOps Jenkins pipeline is triggered and its run stays in `排队中` (Queued) and never moves on to `执行中` (Running). Every new run of the pipeline queues the same way, which blocks releases.

Two conditions on the cluster where Jenkins builds run keep the run queued. They can occur together; when both are present, fix both:

- The `ResourceQuota` of the namespace that receives the build is used up, and it cannot be raised because the project quota on that cluster is fully allocated (Cause 1).
- The Jenkins container is `OOMKilled` because its memory limit is too small (Cause 2).

## Root Cause

### Cause 1: the namespace quota is used up and the project quota is fully allocated

Jenkins runs each build in an agent Pod that it creates on the cluster. When a new Pod would push the namespace's usage above a `hard` value of its `ResourceQuota` (for example `limits.cpu` or `limits.memory`), the API server rejects the Pod with an `exceeded quota` error. No agent starts, so the run stays queued. For example, the namespace quota was close to its limits: `limits.cpu` `115300m` of `122` and `limits.memory` `236472Mi` of `244Gi`.

The namespace quota cannot simply be raised. On ACP the sum of the `ResourceQuota` of all namespaces of a project on a cluster must stay within the project quota on that cluster (`ProjectQuota`), and a namespace quota change that would exceed it is rejected. The project view shows this as an allocation rate of 100% for CPU and memory. Allocation is not usage: the actual usage of the project can be low (for example about 1.5% of the CPU) while nothing more can be allocated.

### Cause 2: the Jenkins container is OOMKilled

The Jenkins container runs out of memory under its limit and is killed (`OOMKilled`). For example, the container had `cpu: 3900m` and `memory: 3994Mi`. While Jenkins is killed and restarting, it does not start queued builds, so runs stay queued.

## Resolution

### Cause 1: the namespace quota is used up and the project quota is fully allocated

1. Read the quota of the namespace that receives the build, and the quota events:

   ```bash
   kubectl describe resourcequota -n <namespace>
   kubectl get events -n <namespace> --field-selector type=Warning | grep -i quota
   ```

   `Used` close to `Hard` for `limits.cpu`, `limits.memory`, `requests.cpu` or `requests.memory`, or an `exceeded quota` event, confirms the quota.

2. If the namespace quota cannot be raised because the project quota is fully allocated, raise the project quota for that cluster first: in **Project Management**, open the project and update its quota on that cluster. Alternatively, lower the quota of other namespaces of the project that do not use it. Keep some headroom (the product documentation suggests 10% to 30%), and check that the nodes of the cluster have the capacity behind the new values.

3. Raise the namespace quota: in **Project Management**, open **Namespaces**, select the namespace, choose **Actions > Update Quota**, raise CPU and memory, and click **Update**.

   > **Warning:** A higher quota lets this namespace take more of the cluster's capacity, which other namespaces then cannot use. Precondition: the namespace quota is used up or the quota events show `exceeded quota`. Note the current values first. Rollback: set the project and namespace quotas back to the noted values; Pods that are already running are not evicted.

For example, the project quota on the cluster was raised from CPU `202` / memory `404Gi` to CPU `224` / memory `424Gi`, and then the namespace quota from CPU `122` / memory `244Gi` to CPU `142` / memory `264Gi`.

### Cause 2: the Jenkins container is OOMKilled

1. Confirm the OOM kill and read the current resources:

   ```bash
   kubectl get pod -A | grep -i jenkins
   kubectl -n <jenkins-namespace> describe pod <jenkins-pod> | grep -E -A3 'Last State|Limits'
   ```

   `Reason: OOMKilled` (exit code `137`) in `Last State` confirms this cause.

2. Raise the resources of the Jenkins instance. For example, they were raised from `3900m` / `3994Mi` to 8 CPU / 8 GiB. Make the change on the Jenkins instance that deployed it (the toolchain instance in the console, or its `jenkins.operator.devops.alauda.io` resource). A change made directly on the Jenkins Pod or Deployment is overwritten by the Jenkins operator.

   > **Warning:** Changing the Jenkins resources restarts Jenkins. Builds that are running stop, and Jenkins is unavailable until the new Pod is Ready. Precondition: the Jenkins container's last state is `OOMKilled`. Note the current values first. Rollback: set the noted values again.

3. Wait until the Jenkins Pod is `Running` and Ready, then run the pipeline again. The run moves from `排队中` to `执行中` and finishes.

## Diagnostic Steps

1. Check whether Jenkins itself is healthy:

   ```bash
   kubectl get pod -A | grep -i jenkins
   kubectl -n <jenkins-namespace> describe pod <jenkins-pod> | grep -E 'Restart Count|Reason'
   ```

   A rising restart count with `OOMKilled` is Cause 2.

2. Check the quotas and the quota events on the cluster where the builds run:

   ```bash
   kubectl describe resourcequota -A
   kubectl get events -A --field-selector type=Warning | grep -iE 'quota|FailedCreate'
   kubectl get projectquotas.auth.alauda.io
   ```

   A namespace quota with `Used` close to `Hard`, or an `exceeded quota` event, is Cause 1. If a namespace quota update is rejected because it exceeds the project quota, or the project view shows 100% allocation, raise the project quota first.

3. Warning events with reason `DisabledCopiedCSVs` (`CSV copying disabled for <namespace>/<csv>`) are the normal result of the OLM default `disableCopiedCSVs: true` and are not related to the queued pipeline. See [Controlling Copied CSVs on ACP with the OLMConfig disableCopiedCSVs feature](Controlling_Copied_CSVs_on_ACP_with_the_OLMConfig_disableCopiedCSVs_feature.md).

4. After both causes are fixed, run the pipeline again. A run that moves to `执行中` and finishes confirms the fix.
