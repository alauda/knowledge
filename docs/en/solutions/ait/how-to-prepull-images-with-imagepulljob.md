---
products:
   - Alauda Container Platform
kind:
   - How To
ProductsVersion:
   - 4.x
id: KB261200017
---

# How to Pre-pull Images to Nodes with ImagePullJob

## Overview

An `ImagePullJob` pulls a set of images to selected nodes in advance. Application Pods then start without waiting for image pulls, and a release does not flood the image registry with pulls from many nodes at once.

```
ImagePullJob ──▶ BroadcastJob ──one per target node──▶ pre-pull Pod
     ▲                                │
     └──────────── status ◀───────────┘
```

On each target node, one pre-pull Pod pulls all images in `spec.image` and exits immediately. When the Pod succeeds, the images are on that node.

Use cases:

- Pull the images of a new version to the nodes before an upgrade or a release.
- Pull the new version of an application to the nodes where that application runs (`podSelector`). `podSelector` matches only Pods in the namespace of the job.
- Pull images to newly added nodes. This works only for nodes that join while the job is running. Nodes that join after the job finishes are not covered, so an `ImagePullJob` cannot keep pre-pulling images to every new node.

## Prerequisites \{#prerequisites}

### sentry Is Installed

sentry is the platform component that runs `ImagePullJob` and `BroadcastJob`. Check that its CRDs exist:

```bash
kubectl get crd imagepulljobs.operator.alauda.io broadcastjobs.operator.alauda.io
```

Continue when both CRDs are listed. If the command prints `NotFound`, sentry is not installed correctly in this cluster; contact technical support.

### The Namespace Allows `hostNetwork`

The pre-pull Pods always use `hostNetwork: true`. A namespace that enforces the Pod Security Admission `baseline` or `restricted` level rejects them. Check the level of the namespace:

```bash
kubectl get ns <ns> -o jsonpath='{.metadata.labels.pod-security\.kubernetes\.io/enforce}{"\n"}'
```

- `privileged`: continue.
- Empty: the default level of the cluster applies, which is `privileged` unless an administrator changed it. Continue.
- `baseline` or `restricted`: create the job in another namespace, such as `cpaas-system`.

### Pull Credentials

Skip this step when containerd on the nodes already has the registry credentials, or when the registry allows anonymous pulls. Otherwise, create a Secret in the **same namespace** as the job:

```bash
kubectl -n <ns> create secret docker-registry <pull-secret-name> \
  --docker-server=<registry-address> \
  --docker-username=<username> \
  --docker-password=<password>
kubectl -n <ns> get secret <pull-secret-name> -o jsonpath='{.type}{"\n"}'
```

Continue when the second command prints `kubernetes.io/dockerconfigjson`.

## ImagePullJob Template

```yaml
apiVersion: operator.alauda.io/v1alpha1
kind: ImagePullJob
metadata:
  name: warmup-app-v2
  namespace: cpaas-system
spec:
  # ---------- Required ----------
  image:                         # The key is image (singular); the value is a list
    - registry.example.com/app/foo:v2
    - registry.example.com/app/bar:v2

  completionPolicy:
    type: Always                 # Must be set to Always explicitly
    # Recommended, not required:
    activeDeadlineSeconds: 1800  # Overall timeout, in seconds. Without it, a node that cannot pull keeps the job running
    ttlSecondsAfterFinished: 86400 # The job, its Pods, and its results are deleted this many seconds after it finishes

  # ---------- Optional ----------
  # pullSecrets:                 # Secrets in the same namespace as the job
  #   - <pull-secret-name>

  parallelism: "20%"             # Maximum number of nodes that pull at the same time: an integer or a percentage

  nodeSelector:
    # names: [node-1, node-2]    # When names is set, the label conditions below are ignored
    matchLabels:
      node-role.kubernetes.io/worker: ""
    matchExpressions:
      - key: kubernetes.io/arch
        operator: In
        values: ["amd64"]

  # podSelector:                 # Use either podSelector or nodeSelector; when both are set, only podSelector applies.
  #                              # Matches only Pods in the same namespace as the job
  #   matchLabels:
  #     app: foo

  tolerations:
    - operator: Exists           # Tolerate all taints: includes master nodes and cordoned nodes
```

If the application runs in another namespace, either create the job in that namespace, provided that it [allows `hostNetwork`](#prerequisites), or select the nodes with `nodeSelector`.

## Procedure

### Create the Job

```bash
kubectl apply -f warmup-app-v2.yaml
```

### Watch the Progress \{#watch_progress}

```bash
# Summary: TOTAL / ACTIVE / SUCCEED / FAILED / AGE / PHASE
kubectl -n cpaas-system get imagepulljob warmup-app-v2 -w

# The pre-pull Pods on each node
BCJ=$(kubectl -n cpaas-system get broadcastjob -l imagepulljob-name=warmup-app-v2 -o jsonpath='{.items[0].metadata.name}')
kubectl -n cpaas-system get pod -l broadcastjob-name=$BCJ -o wide
```

| `PHASE` | Meaning | Next step |
|---|---|---|
| `running` | In progress | Keep watching. If `SUCCEED` stops increasing, see [Find the Failed Nodes](#failed_nodes). |
| `completed` | The Pods on all target nodes have finished | If `FAILED` is `0`, all nodes succeeded. Otherwise, see [Find the Failed Nodes](#failed_nodes). |
| `failed` | `activeDeadlineSeconds` was exceeded, or the BroadcastJob is gone | See [Find the Failed Nodes](#failed_nodes) and [Troubleshooting](#troubleshooting). |

### Find the Failed Nodes \{#failed_nodes}

```bash
# The failed nodes
kubectl -n cpaas-system get imagepulljob warmup-app-v2 -o jsonpath='{.status.failedNodes}{"\n"}'

# Which image failed on a node: see the Events and the state of each image-N container
BCJ=$(kubectl -n cpaas-system get broadcastjob -l imagepulljob-name=warmup-app-v2 -o jsonpath='{.items[0].metadata.name}')
POD=$(kubectl -n cpaas-system get pod -l broadcastjob-name=$BCJ --field-selector spec.nodeName=<node> -o jsonpath='{.items[0].metadata.name}')
kubectl -n cpaas-system describe pod $POD
```

`status` reports results per node only. For the result of each image, check the Pod.

Check the Pods of nodes that cannot pull while the job is `running`. When `activeDeadlineSeconds` expires, the Pods that have not finished are deleted, and only the node names remain in `failedNodes`.

To confirm that an image is present, log in to the target node, for example over SSH, and run as root:

```bash
crictl images | grep <image-name>
```

### Stop and Clean Up

```bash
kubectl -n cpaas-system delete imagepulljob warmup-app-v2
```

The BroadcastJob and the pre-pull Pods are deleted with it. With `ttlSecondsAfterFinished` set, the job is cleaned up automatically after it finishes.

### Run Again \{#run_again}

Changes to the spec of a created job do not take effect. To change the images, the nodes, or the parallelism, or to retry the failed nodes, delete the job and create it again.

1. Record the `failedNodes` if you want to retry only those nodes; see [Find the Failed Nodes](#failed_nodes).
2. Copy `warmup-app-v2.yaml` to `warmup-app-v2-retry.yaml`, and edit the copy. To retry only the failed nodes, list them in `nodeSelector.names` and remove `podSelector`, because `podSelector` takes precedence.
3. Delete the old job and create the new one. If `ttlSecondsAfterFinished` has already removed the old job, `--ignore-not-found` skips the deletion.

```bash
kubectl -n cpaas-system delete imagepulljob warmup-app-v2 --ignore-not-found
kubectl apply -f warmup-app-v2-retry.yaml
```

## Parallelism and Multiple Images

### Parallelism

- `parallelism` limits the number of **nodes** that pull at the same time.
- There is no bandwidth or registry-level rate limit. When the registry is under pressure, lower `parallelism` or create the jobs in batches.
- **A node that cannot pull keeps its slot.** With `parallelism: 5`, five nodes that cannot pull stall the whole job until `activeDeadlineSeconds` expires. Always set a timeout when you limit parallelism.
- Recommended values: `10%` to `20%` for large clusters; a small fixed number, such as `5` to `10`, when the registry is slow.
- Each running `ImagePullJob` applies its own `parallelism`. Keep the total across jobs under control yourself.

### Multiple Images

| Case | Recommendation |
|---|---|
| A few images from one reliable registry | Put them in one `ImagePullJob`. |
| Many images, or you need the result of each image | Split them into several `ImagePullJob`s, one per image or per small group, so that one failed image does not mark the pre-pull Pod of the whole node as failed. |
| Images from several registries that require authentication | List all Secrets in `pullSecrets`. |

## Troubleshooting \{#troubleshooting}

| Symptom | Possible cause | Action |
|---|---|---|
| `spec.image` is set, but the Pods have no image containers | The key is written as `images` | Change it to `image`, then delete and recreate the job. |
| `TOTAL` is `0` and the phase stays `running` | No node matches: the selector matches nothing, a taint is not tolerated, or the node is cordoned; or `podSelector` matches no Pod in the job's namespace | Check the selector, add `tolerations`, and make sure that `podSelector` targets Pods in the same namespace as the job. |
| `TOTAL` is lower than expected, for example the master nodes are missing | Their taints are not tolerated | Add `tolerations: [{operator: Exists}]`. |
| The job stays `running` | Some nodes are in `ImagePullBackOff` or `ErrImagePull`, and `activeDeadlineSeconds` is not set | Set a timeout and recreate the job. Run `describe pod` to find the cause: wrong image address or tag, failed authentication, or no network access. |
| `ACTIVE` stays equal to the parallelism, and `SUCCEED` does not increase | Pods that cannot pull hold all the slots | As above. To change the parallelism, delete and recreate the job; see [Run Again](#run_again). |
| Pod creation fails, and the Events say `violates PodSecurity` | The namespace enforces the PSA `baseline` or `restricted` level | Use a namespace that allows `hostNetwork`; see [Prerequisites](#prerequisites). |
| Authentication fails (`unauthorized` or `401`) | The `pullSecrets` are in another namespace, have the wrong type, or hold wrong credentials | `kubectl -n <ns> get secret <name> -o jsonpath='{.type}'` must print `kubernetes.io/dockerconfigjson`. |
| The phase is `failed`, and the BroadcastJob no longer exists | `completionPolicy.type` is not `Always` | Set `type: Always`, then recreate the job. |
| The phase is `completed`, but `FAILED` is greater than `0` | The Pods failed on some nodes | Find them as described in [Find the Failed Nodes](#failed_nodes), and retry them as described in [Run Again](#run_again). |
| A change to the spec has no effect | Changes to the spec after creation do not take effect | Delete and recreate the job; see [Run Again](#run_again). |

To check the sentry logs, first find the namespace of sentry, and use it as `<sentry-ns>`:

```bash
kubectl get deploy -A | grep -w sentry
kubectl -n <sentry-ns> logs deploy/sentry | grep -Ei 'imagepulljob|broadcastjob'
```
