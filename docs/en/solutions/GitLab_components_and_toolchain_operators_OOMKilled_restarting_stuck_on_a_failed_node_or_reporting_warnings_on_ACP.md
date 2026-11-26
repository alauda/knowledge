---
kind:
  - Troubleshooting
products:
  - Alauda DevOps
ProductsVersion:
  - "4.1"
  - "4.2"
  - "4.3"
---

# GitLab components and toolchain operators OOMKilled, restarting, stuck on a failed node, or reporting warnings on ACP

## Issue

A GitLab instance that has been working shows unstable components:

- `<instance>-sidekiq-all-in-1-v1` memory keeps growing until the Pod restarts, with the default 1.5G limit, although the repositories are small.
- GitLab webservice has repeated `OOMKilled` events.
- The Redis container of GitLab is full of zombie `timeout` processes; killing them restarts Redis and they come back. Or, after the toolchain GitLab was deployed, the number of system threads on the node keeps growing.
- GitLab containers restart often, and one node of the MinIO object storage behind GitLab is at about 90% disk usage.
- webservice and sidekiq keep raising `FailedToRetrieveImagePullSecret: Unable to retrieve some image pull secrets (<instance>-shared-secrets-imagecfg-xxxxx, ...); attempting to pull the image may not succeed.`, while the Pods start normally.
- Toolchain operators on the `global` cluster keep restarting and show `OOMKilled`; or a redeployed GitLab instance stays in environment preparation (`环境准备`) while the gitlab-ce-operator Pod is in `CrashLoopBackOff`.
- `<instance>-gitaly-0` stays on a node that has a problem (for example LVM and `/etc/fstab` errors) and does not move to another node.

Sizing of each GitLab component is set in the `GitlabOfficial` resource under `spec.helmValues.gitlab.<component>.resources`. Make sizing changes there, so that they survive reconciliation of the instance.

## Root Cause

### Cause 1: Sidekiq is OOMKilled at a 1.5 GiB limit

Sidekiq retains memory and does not fully release it through garbage collection. About 1 GiB of steady usage is normal even for a small instance (for example about 20 projects of ordinary source and YAML files). A 1.5 GiB limit is too close to that working set, so the container is OOM-killed instead of exiting and restarting cleanly.

### Cause 2: webservice is OOMKilled repeatedly

The webservice container exceeds its memory limit. The underlying trigger has not been established; raising the resources stops the OOM events.

### Cause 3: the Redis health check leaves zombie `timeout` processes

The Redis health-check script in the ConfigMap `<instance>-redis-health` wraps its check in `timeout -s 9 $1 \`. Each probe leaves a defunct `timeout` process behind, and the thread count of the node keeps growing. Killing the processes by hand restarts the Redis container, and the probes create new ones. This applies to GitLab deployments that ship their own Redis component with that ConfigMap.

### Cause 4: one MinIO node is about 90% full

GitLab stores objects in MinIO running on three nodes of the cluster. When one node's storage reaches about 90% usage, the GitLab containers restart frequently. That node needs more capacity.

### Cause 5: `FailedToRetrieveImagePullSecret` for `*-imagecfg-*` Secrets that do not exist

The webservice and sidekiq Pod spec lists automatically generated `*-imagecfg-*` credentials in `imagePullSecrets`, next to the real ones such as `global-registry-auth`. Several of the generated ones do not exist, and they are not the credentials used to pull the images. The warning has no functional impact.

### Cause 6: the memory limit in the operator CSV is too low

Toolchain operator Pods are rendered by Operator Lifecycle Manager from their ClusterServiceVersion (CSV), and the memory `limit` comes from the CSV. When it is too low for the load, the operator is OOM-killed. A change made only on the operator Deployment is put back by OLM from the CSV.

The same cause blocks a GitLab instance: the gitlab-ce-operator Pod in namespace `gitlab-ce-operator` (ReplicaSet `gitlab-ce-operator-controller-manager-<hash>`) keeps restarting, its `manager` container is `Waiting` with `CrashLoopBackOff` and Last State `Terminated` with `OOMKilled` and exit code `137`, with limits `cpu: 1`, `memory: 1Gi`. Because the operator cannot stay up, a redeployed instance stays in environment preparation. The limit is set in the CSV of the operator (for example `gitlab-ce-operator.v17.8.4`).

### Cause 7: a StatefulSet Pod does not leave a failed node by itself

Gitaly runs as a StatefulSet. A StatefulSet Pod is not moved to another node automatically when its node has problems: the controller does not create a replacement while the old Pod object still exists, so the Pod stays bound to that node until it is deleted. If Gitaly uses node-local storage (`hostPath`, a local volume, or TopoLVM), the volume is tied to the node and the Pod can only run there even after it is deleted.

## Resolution

### Cause 1: Sidekiq is OOMKilled at a 1.5 GiB limit

Raise the Sidekiq memory limit to 2 GiB in the `GitlabOfficial` resource. With that headroom the Pod exits normally and garbage collection runs more completely.

> **Warning:** Changing component resources rolls the Sidekiq Pods; background jobs pause while the new Pod starts and resume from the queue. Precondition: the node has 2 GiB free for the new limit. Rollback: set the previous value again.

```yaml
spec:
  helmValues:
    gitlab:
      sidekiq:
        resources:
          limits:
            memory: 2Gi
```

```bash
kubectl -n <gitlab-namespace> edit gitlabofficial <instance>
```

### Cause 2: webservice is OOMKilled repeatedly

Raise the webservice resources in the `GitlabOfficial` resource, for example:

> **Warning:** Changing the webservice resources rolls the webservice Pods; with a single replica the UI and Git over HTTP are unavailable until the new Pod is Ready. Precondition: the nodes can schedule the new requests (3 GiB memory and 1 CPU per replica). Rollback: restore the previous values.

```yaml
spec:
  helmValues:
    gitlab:
      webservice:
        resources:
          requests:
            cpu: "1"
            memory: 3Gi
          limits:
            cpu: "2"
            memory: 4Gi
```

Keep watching memory afterwards; if the OOM events return at the new limit, collect the webservice log around the event for further analysis.

### Cause 3: the Redis health check leaves zombie `timeout` processes

1. Find and back up the ConfigMap, then edit it:

   ```bash
   kubectl get cm -A | grep redis-health
   kubectl -n <gitlab-namespace> get cm <instance>-redis-health -o yaml > redis-health-before.yaml
   kubectl -n <gitlab-namespace> edit cm <instance>-redis-health
   ```

   In the editor, delete the `timeout -s 9 $1 \` part of the health-check script, and add the annotation `skip-sync: "true"` under `metadata.annotations`, so that the change is not synchronized back to the original content.

2. Restart the Redis Pod.

   > **Warning:** Restarting Redis interrupts GitLab's cache and Sidekiq queues, data that Redis holds only in memory can be lost, and GitLab can return errors until Redis is back. Precondition: the ConfigMap edit is saved and defunct `timeout` processes are confirmed in the Redis container. Rollback: remove the `skip-sync` annotation, restore the original script from `redis-health-before.yaml`, and restart the Pod again.

   ```bash
   kubectl -n <gitlab-namespace> delete pod <redis-pod>
   ```

3. Check with Diagnostic Step 3 that no new defunct processes appear, and watch the node thread count and GitLab functions.

### Cause 4: one MinIO node is about 90% full

Add capacity on the host of that node, in one of two ways:

- Attach a new disk and add it as a device to TopoLVM, so that the volume group on that node gains capacity.
- Grow the existing disk on the hypervisor or storage side, then extend the LVM physical volume so that the volume group sees the new size.

> **Warning:** Resizing a physical volume changes the disk layout on the node. Precondition: the MinIO data on this node is backed up, the disk was really grown at the hypervisor or storage layer, and `<disk>` is the device of the TopoLVM volume group. Treat this as irreversible.

```bash
lsblk
pvs
pvresize /dev/<disk>
vgs
```

When the MinIO PVC itself is full, expand it after the volume group has space. This works only if the StorageClass has `allowVolumeExpansion: true`:

```bash
kubectl -n <minio-namespace> patch pvc <minio-pvc> -p '{"spec":{"resources":{"requests":{"storage":"<new-size>"}}}}'
```

### Cause 5: `FailedToRetrieveImagePullSecret` for `*-imagecfg-*` Secrets that do not exist

No action is needed. The Pods pull their images through the credentials that exist.

### Cause 6: the memory limit in the operator CSV is too low

1. For every operator Pod that ends `OOMKilled`, find its CSV and back it up:

   ```bash
   kubectl get csv -A | grep -iE 'gitlab|nexus|sonar|harbor|argocd|devops'
   kubectl -n <operator-namespace> get csv <csv-name> -o yaml > <csv-name>-before.yaml
   ```

2. Raise `resources.limits.memory` of the container under `spec.install.spec.deployments[].spec.template.spec.containers[]`. OLM rolls the operator Deployment with the new value. Size it from the usage in Diagnostic Step 6; for the gitlab-ce-operator, raise the `manager` limit above `1Gi`.

   > **Warning:** Saving the CSV restarts the operator Pod; reconciliation of the instances it manages pauses until it is Ready, while the instances keep running. Precondition: `OOMKilled` on the operator container. Rollback: set the previous limit again. An operator upgrade replaces the CSV and its values.

   ```bash
   kubectl -n <operator-namespace> edit csv <csv-name>
   ```

   ```yaml
   spec:
     install:
       spec:
         deployments:
           - name: <operator-deployment>
             spec:
               template:
                 spec:
                   containers:
                     - name: <operator-container>
                       resources:
                         limits:
                           memory: <new-limit>
   ```

3. When the gitlab-ce-operator stays Running, check the GitLab instance again; if it still stays in environment preparation, redeploy the Redis Sentinel used by GitLab and check again. For the Argo CD operator, see [Configure Argo CD Operator container resources via its CSV on ACP](Configure_Argo_CD_Operator_container_resources_via_its_CSV_on_ACP.md).

### Cause 7: a StatefulSet Pod does not leave a failed node by itself

Check the volume first (Diagnostic Step 7). With node-local storage the new Pod returns to the same node, and the node must be repaired instead. Otherwise force-delete the Pod so that the StatefulSet recreates it on another node.

> **Warning:** A force delete removes the Pod object without waiting for kubelet to confirm that the container stopped. If the node still runs the old Gitaly container and the volume is shared, two Gitaly processes can write to the same repository storage; Git operations fail until the new Pod is Ready. Precondition: the node is confirmed down or the container on it is confirmed stopped, and the Gitaly volume can be attached on another node. A force delete cannot be undone.

```bash
kubectl -n <gitlab-namespace> delete pod <instance>-gitaly-0 --force --grace-period=0
kubectl -n <gitlab-namespace> get pod <instance>-gitaly-0 -o wide -w
```

## Diagnostic Steps

1. Identify which container restarts and why:

   ```bash
   kubectl -n <gitlab-namespace> get pods
   kubectl -n <gitlab-namespace> describe pod <pod> | grep -A5 'Last State'
   kubectl -n <gitlab-namespace> get events --sort-by=.lastTimestamp | tail -30
   ```

   `Reason: OOMKilled` on sidekiq is Cause 1; on webservice, Cause 2.

2. Compare current usage with the configured limits:

   ```bash
   kubectl -n <gitlab-namespace> top pod
   kubectl -n <gitlab-namespace> get gitlabofficial <instance> -o jsonpath='{.spec.helmValues.gitlab.sidekiq.resources}{"\n"}{.spec.helmValues.gitlab.webservice.resources}{"\n"}'
   ```

3. Count defunct processes in the Redis container, and confirm the script still has the wrapper:

   ```bash
   kubectl -n <gitlab-namespace> exec <redis-pod> -- sh -c 'ps -ef | grep -c "[d]efunct"'
   kubectl -n <gitlab-namespace> get cm <instance>-redis-health -o yaml | grep -n 'timeout -s 9'
   ps -eLf | wc -l    # on the node that runs Redis, repeated over time
   ```

4. Check MinIO node usage:

   ```bash
   kubectl -n <minio-namespace> get pods -o wide
   kubectl -n <minio-namespace> exec <minio-pod> -- df -h
   ```

   On the node, `vgs` shows the free space of the TopoLVM volume group.

5. For `FailedToRetrieveImagePullSecret`, list the Pod pull secrets and confirm the Pod is Running:

   ```bash
   kubectl -n <gitlab-namespace> get pod <webservice-pod> -o jsonpath='{.spec.imagePullSecrets[*].name}{"\n"}'
   ```

   Missing names that match `*-imagecfg-*` on a Running Pod are Cause 5.

6. For restarting operators, find the OOM-killed containers and their owners:

   ```bash
   kubectl get pods -A -o custom-columns=NS:.metadata.namespace,POD:.metadata.name,REASON:.status.containerStatuses[*].lastState.terminated.reason | grep OOMKilled
   kubectl -n <operator-namespace> top pod
   kubectl -n <operator-namespace> get deploy <operator-deployment> -o jsonpath='{.metadata.ownerReferences[*].kind}/{.metadata.ownerReferences[*].name}{"\n"}'
   kubectl -n gitlab-ce-operator describe pod <gitlab-ce-operator-controller-manager-pod> | grep -A8 -E 'Last State'
   ```

   An owner of kind `ClusterServiceVersion` means the limit is set in that CSV (Cause 6).

7. For a Gitaly Pod that stays on one node, check the owner, the node, and whether the volume is tied to the node:

   ```bash
   kubectl -n <gitlab-namespace> get pod <instance>-gitaly-0 -o wide
   kubectl -n <gitlab-namespace> get pvc | grep gitaly
   kubectl get pv <gitaly-pv> -o jsonpath='{.spec.nodeAffinity}{"\n"}{.spec.hostPath}{"\n"}'
   ```

   A node in `NotReady` is Cause 7; a `nodeAffinity` or `hostPath` on the PV means the Pod can only run on that node.

8. If the Pods are Running (or sidekiq restarts) and GitLab API requests return `500` while reading repository files fails with `Remote I/O error` after maintenance on NFS storage, the volumes are the problem; see Cause 8 in [GitLab web UI returns HTTP 500 or CI job logs fail to write back on ACP](GitLab_web_UI_returns_HTTP_500_or_CI_job_logs_fail_to_write_back_on_ACP.md).
