---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.4.1
---

# HAMi 2.9 scheduler fails to pull its image until customImage matches the cluster kube-scheduler on ACP

## Issue

Deploying Alauda Build of HAMi 2.9 on Alauda Container Platform fails: the `hami-scheduler` Pod cannot pull the kube-scheduler image it is configured to use. The image named in the pull error differs from the image run by the cluster's `kube-scheduler` Pod. The HAMi `ModuleInfo` resource has no `customImage` configured under `spec.config.scheduler.kubeScheduler`.

## Root Cause

### Cause 1: customImage is empty, so HAMi uses a kube-scheduler image that differs from the cluster's image

HAMi's scheduler runs a kube-scheduler component whose image can be set by `spec.config.scheduler.kubeScheduler.customImage` in the HAMi `ModuleInfo` resource. When `customImage` is empty, HAMi uses its default image. On this cluster that image is not the image used by the cluster's own `kube-scheduler` Pod and cannot be pulled, so the HAMi deployment does not start. Setting `customImage` to the full image reference of the cluster's `kube-scheduler` Pod lets HAMi start successfully.

## Resolution

### Cause 1: customImage is empty, so HAMi uses a kube-scheduler image that differs from the cluster's image

1. Confirm the image of the cluster's `kube-scheduler` Pod and the image named by the failing `hami-scheduler` Pod:

   ```bash
   kubectl -n kube-system get pods -o wide | grep kube-scheduler
   kubectl -n kube-system get pod <kube-scheduler-pod> -o jsonpath='{.spec.containers[*].image}{"\n"}'
   kubectl get pods -A | grep -i hami-scheduler
   kubectl -n kube-system describe pod <hami-scheduler-pod> | grep -i -E 'image|pull'
   ```

   Expected for this cause: the pull error names an image that is not the image printed for the `kube-scheduler` Pod. Copy the complete image reference (registry, repository and tag) from the second command.

2. On the global cluster, find and back up the HAMi `ModuleInfo` resource:

   ```bash
   kubectl get moduleinfo -A | grep -i hami
   kubectl get moduleinfo <hami-moduleinfo> -o yaml > /tmp/hami-moduleinfo.before.yaml
   ```

3. Edit the HAMi `ModuleInfo` resource and set `customImage` to the complete image reference copied in step 1:

   > **Warning:** Changing the HAMi `ModuleInfo` applies a new configuration to the HAMi plugin and restarts its scheduler; accelerator Pods cannot be scheduled until the HAMi components are ready. Precondition: the `hami-scheduler` Pod is failing to pull an image that differs from the cluster `kube-scheduler` image, and the value is copied from the running `kube-scheduler` Pod. Rollback: `kubectl apply -f /tmp/hami-moduleinfo.before.yaml`.

   ```bash
   kubectl edit moduleinfo <hami-moduleinfo>
   ```

   ```yaml
   spec:
     config:
       scheduler:
         kubeScheduler:
           customImage: <full image reference of the cluster kube-scheduler Pod>
   ```

4. Confirm that HAMi starts:

   ```bash
   kubectl get pods -A | grep -i hami
   ```

   Expected: the `hami-scheduler` Pod and the other HAMi Pods are `Running`.

## Diagnostic Steps

1. Read the `hami-scheduler` Pod events and compare the image in the pull error with the image of the cluster's `kube-scheduler` Pod:

   ```bash
   kubectl get pods -A -o wide | grep -E 'hami-scheduler|kube-scheduler'
   kubectl -n kube-system describe pod <hami-scheduler-pod> | grep -i -E 'image|pull|Failed|BackOff'
   kubectl -n kube-system get pod <kube-scheduler-pod> -o jsonpath='{.spec.containers[*].image}{"\n"}'
   ```

   Expected for this cause: `hami-scheduler` reports `ErrImagePull` or `ImagePullBackOff` for an image that differs from the `kube-scheduler` Pod image.

2. Read the HAMi `ModuleInfo` value:

   ```bash
   kubectl get moduleinfo <hami-moduleinfo> -o yaml | grep -n -A4 -i customImage
   ```

   Expected for this cause: `customImage` under `spec.config.scheduler.kubeScheduler` is empty or not set.

3. If the failing image is already the same as the cluster `kube-scheduler` image, or the Pod starts but crashes instead of failing to pull, this cause does not apply.
