---
kind:
  - Troubleshooting
products:
  - Alauda Application Services
  - Alauda Container Platform
ProductsVersion:
  - "3.18"
  - "4.0"
  - "4.1"
  - "4.2"
  - "4.3"
---

# Data Services instance stays Processing with no StatefulSet, Pending Pods or Pods without an IP on ACP

## Issue

A Redis, RocketMQ or OpenSearch instance was created, from Data Services or as a custom resource through OperatorHub, and the instance object exists, but it never becomes Ready:

- The instance stays in Processing and no StatefulSet is created for it.
- An `OpenSearchCluster` shows `PHASE` `RUNNING` with `HEALTH` and `NODES` empty, `status.componentsStatus: []`, and no OpenSearch Pods in the namespace. The operator log repeats `Waiting for secret 'securityconfig-secret' that contains the securityconfig to be created`.
- A Pod is scheduled but never receives an IP.
- A Pod stays `Pending` with `FailedScheduling: 0/10 nodes are available: 2 node(s) did not have enough free storage, 8 Insufficient cpu ... preemption: 0/10 nodes are available: 2 Preemption is not helpful for scheduling, 8 No preemption victims found for incoming pod.`
- A Redis replica and its PVC were deleted by hand, and the replica "cannot recover": its Pod stays `Pending` because the PVC is never created.

Pods that fail in `ImagePullBackOff` or `ErrImagePull`, or that start and then restart, are a different problem.

Related articles: `Data_Services_engine_missing_not_enabled_in_the_namespace_or_instance_creation_denied_on_ACP.md` (engine missing or not enabled, creation denied), `Data_Services_instance_with_LoadBalancer_access_fails_with_service_not_ready_on_ACP.md` (`service not ready` with `LoadBalancer` access).

## Root Cause

### Cause 1: Persistent Pods are scheduled onto nodes excluded from the underlay bridge

Redis is created in a project that is managed by an underlay subnet, so its Pods take the underlay network. The StorageClass (TopoLVM) pins the data Pods to the TopoLVM nodes. Those nodes are in the underlay bridge exclusion list, so the Pods land where no bridge exists and never receive an IP.

### Cause 2: The PVC is never created because the StorageClass is not allocated to the project

On ACP, a StorageClass is usable only by the projects it is allocated to. When the StatefulSet tries to create a PVC with a StorageClass that is not allocated to the instance's project, the `pvc-validator.cpaas.io` admission webhook refuses the claim, and the Pod stays `Pending`. This typically shows up when a Redis shard replica and its PVC were deleted by hand: the StatefulSet recreates the claim with a StorageClass (for example an NFS class) that was never authorized for that namespace.

### Cause 3: FailedScheduling with Insufficient cpu

The CPU request of the instance is larger than the free allocatable CPU on every node that also has storage capacity, so the scheduler finds no node.

### Cause 4: Redis `save` set to `"-"` in the non-persistent template

A Redis cluster instance created from the non-persistent parameter template never gets a StatefulSet. In that template the `save` parameter defaults to empty. When it is changed to `"-"`, Redis cannot start.

### Cause 5: OpenSearchCluster references a security config Secret that does not exist

The `OpenSearchCluster` sets `security.config.securityConfigSecret.name` (and usually `adminCredentialsSecret.name`), for example `securityconfig-secret` and `admin-credentials-secret`, but those Secrets were not created in the namespace. The OpenSearch operator does not generate them. It waits for the Secret indefinitely and never creates the StatefulSet, while the instance still reports `RUNNING`.

### Cause 6: a hard topology spread constraint permits only one Redis Pod per node

A Redis cluster can require two Redis Pods on the same node when their persistent volumes are local to the same nodes. If the Redis Pod template has `topologySpreadConstraints` with `maxSkew: 1`, `topologyKey: kubernetes.io/hostname`, and `whenUnsatisfiable: DoNotSchedule`, the scheduler strictly prevents a second matching Redis Pod from being placed on a node that already has one. When the local volumes leave no other eligible node, the remaining Redis Pods stay `Pending`.

## Resolution

### Cause 1: Persistent Pods are scheduled onto nodes excluded from the underlay bridge

Use one of these recoveries. Prefer the first when the instance must keep its data on TopoLVM.

1. Create a project and a namespace that are not in the underlay subnet scope. Create the persistent Redis there, keep the TopoLVM StorageClass, and select the overlay network.
2. If persistence is not required, create a non-persistent Redis in the original project so it can be scheduled onto nodes that already have the underlay bridge. Do not bind that instance to the TopoLVM nodes that the bridge excludes.

Do not add the TopoLVM nodes to the underlay bridge as part of this recovery unless the network owner has planned that bridge. The fix is to separate the network scope from the storage nodes, not to reconfigure the bridge.

### Cause 2: The PVC is never created because the StorageClass is not allocated to the project

1. Find the StatefulSet that owns the `Pending` Pod, read its events, and check which projects the StorageClass is allocated to:

   ```bash
   kubectl get sts -n <namespace>
   kubectl describe sts <shard-sts> -n <namespace> | grep -A10 Events
   kubectl get pvc -n <namespace>
   kubectl get ns <namespace> --show-labels | tr ',' '\n' | grep project.cpaas.io
   kubectl get sc <storage-class> --show-labels
   ```

2. Allocate the StorageClass to the project from the platform StorageClass management page. The equivalent label on the StorageClass is `project.cpaas.io/<project-name>: "true"`. `project.cpaas.io/ALL_ALL: "true"` allocates it to every project, so prefer the single project unless the class is meant to be shared.

   ```bash
   kubectl label sc <storage-class> project.cpaas.io/<project-name>=true
   ```

3. The StatefulSet retries the claim. Confirm the PVC becomes `Bound` and the replica Pod starts and rejoins its shard. A replica whose PVC was deleted starts empty and resynchronizes from its primary. The PVC delete itself cannot be undone. To roll back the allocation, remove the label with `kubectl label sc <storage-class> project.cpaas.io/<project-name>-`.

### Cause 3: FailedScheduling with Insufficient cpu

1. Compare the Pod request with the free allocatable CPU on the nodes:

   ```bash
   kubectl describe pod -n <namespace> <pending-pod> | grep -A3 -E 'Requests|Events'
   kubectl describe nodes | grep -A8 'Allocated resources'
   ```

2. Reduce the CPU request of the instance (and the limit, if needed so that the request stays at or below it) with the instance Update action in Data Services, to a value that fits the CPU left on the nodes. The operator recreates the Pod with the new request.
3. If every node reports `did not have enough free storage`, free capacity in the storage pool or add a node first; a smaller CPU request does not change storage fit.

### Cause 4: Redis `save` set to `"-"` in the non-persistent template

1. Read the parameter on the instance:

   ```bash
   kubectl get redis <name> -n <namespace> -o yaml | grep -n -B2 -A2 -w save
   kubectl get sts -n <namespace> | grep <name>
   ```

2. If the instance was created from the non-persistent template and `save` is `"-"`, redeploy it with `save` left at the template default (empty).

   > **Warning:** Redeploying deletes the instance and creates it again. Precondition: no StatefulSet was ever created for this instance and no client depends on it, so there is no data to lose; a non-persistent instance keeps nothing across a delete anyway. The delete cannot be undone; keep the instance YAML so you can recreate it with the same name and settings.

   ```bash
   kubectl get redis <name> -n <namespace> -o yaml > redis-<name>.yaml
   kubectl delete redis <name> -n <namespace>
   ```

3. Create the instance again from Data Services with the non-persistent template and do not change `save`.

### Cause 5: OpenSearchCluster references a security config Secret that does not exist

1. Confirm the Secrets named in the spec are missing:

   ```bash
   kubectl get opensearchcluster <name> -n <namespace> -o yaml | grep -n -A12 'security:'
   kubectl get secret -n <namespace> <securityconfig-secret> <admin-credentials-secret>
   ```

2. Choose one fix:
   - **Keep a custom admin password:** create both Secrets as described in `ecosystem/opensearch/How_to_update_opensearch_admin_password.md`. The `hash` in `internal_users.yml` must match the password in the admin credentials Secret. The operator continues as soon as the Secret exists.
   - **Use the operator's default security configuration:** edit the `OpenSearchCluster` and remove the whole `security.config` block (`adminCredentialsSecret`, `adminSecret`, `securityConfigSecret`, `updateJob`). Keep `security.tls`.

   > **Warning:** Without `security.config`, the cluster starts with the default `admin` credentials described in `ecosystem/opensearch/OpenSearch_Installation_Guide.md`. Precondition: a new instance whose StatefulSet was never created, so there is no data. Change the admin password before the instance is used. Rollback: create the two Secrets and add the block back.

   ```bash
   kubectl edit opensearchcluster <name> -n <namespace>
   kubectl get sts -n <namespace> | grep <name>
   ```

3. If the StatefulSet is created but the OpenSearch Pods then fail with `IndexNotFoundException: no such index [.opendistro_security]`, the security plugin index has not been initialized yet. Delete the security configuration Job so the operator recreates it and runs the initialization again.

   > **Warning:** Deleting the Job only removes the initialization run; the operator creates it again. Precondition: the Pods log `no such index [.opendistro_security]`. No rollback is needed.

   ```bash
   kubectl get job -n <namespace> | grep -i securityconfig
   kubectl delete job <securityconfig-job> -n <namespace>
   kubectl get pods -n <namespace> -w
   ```

### Cause 6: a hard topology spread constraint permits only one Redis Pod per node

1. Confirm the Redis Pod is unschedulable because the hard spread constraint conflicts with the local-volume placement:

   ```bash
   kubectl describe pod -n <namespace> <pending-pod> | grep -A8 -E 'Events|topology|FailedScheduling'
   kubectl get pod -n <namespace> -l <redis-label-selector> -o wide
   kubectl get pvc -n <namespace> -o wide
   ```

   The cause is confirmed when the Pod has a `FailedScheduling` event, the Redis Pod template contains `maxSkew: 1`, `topologyKey: kubernetes.io/hostname`, and `whenUnsatisfiable: DoNotSchedule`, and local-volume placement requires a node that already hosts a Redis Pod.

2. Change the Redis instance's `topologySpreadConstraints.whenUnsatisfiable` from `DoNotSchedule` to `ScheduleAnyway`, preserving the existing selector and topology key. Use the instance's supported configuration surface so the operator keeps the change. This keeps the spread preference but permits co-location when no distinct node is available.

   > **Warning:** Relaxing the constraint permits Redis Pods to share a node, which reduces node-level separation. Do this only when the signature in step 1 is confirmed and the cluster-mode topology requires co-location. Save the current instance configuration first. Rollback: restore `whenUnsatisfiable: DoNotSchedule` through the same configuration surface after enough eligible nodes or storage are available.

3. Watch the Redis Pods until the previously pending replicas are scheduled and the instance returns to its normal ready state:

   ```bash
   kubectl get pods -n <namespace> -l <redis-label-selector> -o wide -w
   ```

Create OpenSearch instances from YAML: the OperatorHub form renders complex specs poorly (see the Known Limitations of the installation guide).

## Diagnostic Steps

1. List the instance objects, Pods and recent events:

   ```bash
   kubectl get redis -A
   kubectl get opensearchclusters.opensearch.opster.io -A
   kubectl get sts,pods -n <namespace> -o wide
   kubectl get events -n <namespace> --sort-by=.lastTimestamp
   ```

2. No StatefulSet at all:
   - Redis with `save` set to `"-"` is Cause 4.
   - `OpenSearchCluster` with empty `componentsStatus`: read the operator log. `Waiting for secret ... securityconfig` is Cause 5.

     ```bash
     kubectl get pods -A | grep opensearch-operator
     kubectl logs -n <operator-namespace> deploy/opensearch-operator-controller-manager -c manager --tail=200 | grep -i -E 'Waiting for secret|Reconciling'
     ```

3. Pod `Pending`: read the scheduler event first. `FailedScheduling` with `Insufficient cpu` is Cause 3. No `FailedScheduling` event, a missing PVC and a refused claim in the StatefulSet events is Cause 2.

4. Pod scheduled but without an IP: record the node, the StorageClass, and whether the namespace is bound to an underlay subnet.

   ```bash
   kubectl get pod -n <namespace> -o wide
   kubectl get subnet -A
   kubectl describe pod -n <namespace> <pod-name>
   ```

   A Pod with no IP on a TopoLVM node, in a namespace covered by an underlay subnet, is Cause 1.

5. A Redis Pod with `FailedScheduling`, `topologySpreadConstraints.whenUnsatisfiable: DoNotSchedule`, and no eligible node for its local PVCs is Cause 6. Changing to `ScheduleAnyway` is the matching recovery; a generic CPU, PVC, or network fix does not address this constraint.
