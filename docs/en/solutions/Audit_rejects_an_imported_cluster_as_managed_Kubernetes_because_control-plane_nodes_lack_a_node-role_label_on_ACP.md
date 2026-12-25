---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Audit rejects an imported cluster as a managed Kubernetes cluster because its control-plane nodes lack a node-role label on ACP

## Issue

A self-managed Kubernetes cluster that was imported into Alauda Container Platform is prepared for audit collection as described in the product documentation for standard Kubernetes clusters: an API server audit policy is placed on the control-plane nodes, the audit flags and the audit directory mount are added to the `kube-apiserver` static Pod manifest, and the audit log file is written there. On the cluster's audit page, the platform instead reports:

```text
托管版 Kubernetes 集群不支持获取审计数据
```

(managed Kubernetes cluster does not support obtaining audit data), and no audit data for the cluster is shown.

The cluster is not a cloud provider managed Kubernetes service. Its control plane is deployed and administered by the cluster owner (for example a cluster deployed from binaries), and on the `global` cluster the cluster resource reports `Imported` as its provision type.

## Root Cause

### Cause 1: control-plane nodes without a control-plane node-role label make the platform classify the cluster as cloud-managed

When a cluster is imported, the platform decides whether it is a managed Kubernetes cluster from the labels of its nodes. On the `global` cluster, `cluster-transformer` counts a node as a control-plane node only when the node carries the label `node-role.kubernetes.io/control-plane` or `node-role.kubernetes.io/master` with an empty value. When the count is `0`, the platform writes the annotation `cpaas.io/nodes-mode: cloud-managed` on the `clusters.clusterregistry.k8s.io` object of the cluster in `cpaas-system` (the annotation `cpaas.io/control-plane-nodes-number` is `"0"`).

The audit page refuses audit collection for a cluster whose `cpaas.io/nodes-mode` annotation is `cloud-managed`, and shows the managed-cluster message.

A control plane deployed from binaries can have master nodes that carry no `node-role.kubernetes.io/control-plane` or `node-role.kubernetes.io/master` label, or only custom labels. Such nodes work normally and the cluster imports and runs, but the platform counts zero control-plane nodes and classifies the cluster as `cloud-managed`.

## Resolution

### Cause 1: control-plane nodes without a control-plane node-role label make the platform classify the cluster as cloud-managed

1. On the `global` cluster, confirm the classification of the imported cluster:

   ```bash
   kubectl -n cpaas-system get clusterviews.cluster.alauda.io <cluster-name> -o jsonpath='{.status.provisionType}{"\n"}'
   kubectl -n cpaas-system get clusters.clusterregistry.k8s.io <cluster-name> -o yaml | grep -E 'nodes-mode|control-plane'
   ```

   Expected when this cause applies: the provision type is `Imported`, and the labels and annotations include `cpaas.io/nodes-mode: cloud-managed` and `cpaas.io/control-plane-nodes-number: "0"`.

2. On the imported cluster, check the node-role labels of its control-plane nodes:

   ```bash
   kubectl get nodes --show-labels | grep -E 'node-role|control-plane'
   ```

   Expected when this cause applies: no node carries `node-role.kubernetes.io/control-plane` or `node-role.kubernetes.io/master`.

3. Add the control-plane node-role label, with an empty value, to every control-plane node of the cluster:

   > **Warning:** The label changes how the Kubernetes cluster and the platform classify the node. Apply it only to the nodes that actually run the control plane of a self-managed cluster, and only when the checks in steps 1 and 2 match this cause. Rollback: remove the label from the node with `kubectl label node <control-plane-node> node-role.kubernetes.io/control-plane-`.

   ```bash
   kubectl label node <control-plane-node-1> node-role.kubernetes.io/control-plane=""
   kubectl label node <control-plane-node-2> node-role.kubernetes.io/control-plane=""
   kubectl label node <control-plane-node-3> node-role.kubernetes.io/control-plane=""
   ```

   Run the command once per control-plane node.

4. Wait for the platform to recalculate the cluster, then check the annotations again as in step 1. Once `cpaas.io/nodes-mode` no longer reports `cloud-managed` and the control-plane node count is no longer `0`, open the audit page of the cluster: audit collection is allowed and the audit data of the cluster is shown.

## Diagnostic Steps

1. Read the cluster type and the node mode annotation on the `global` cluster, and the node-role labels on the imported cluster:

   ```bash
   kubectl -n cpaas-system get clusterviews.cluster.alauda.io <cluster-name> -o jsonpath='{.status.provisionType}{"\n"}'
   kubectl -n cpaas-system get clusters.clusterregistry.k8s.io <cluster-name> -o jsonpath='{.metadata.annotations.cpaas\.io/nodes-mode}{"\n"}'
   kubectl get nodes --show-labels | grep -E 'node-role.kubernetes.io/(control-plane|master)'
   ```

   ```text
   provisionType Imported, nodes-mode cloud-managed, no control-plane or master node-role label on any node  -> Cause 1
   the cluster was really created by a cloud provider managed Kubernetes service  -> expected message; audit data is not collected for such clusters
   nodes already carry the label with an empty value, nodes-mode is not cloud-managed, no audit data        -> not this cause; check the audit configuration on the cluster
   ```

2. If the node-role label exists, check that its value is empty. `cluster-transformer` counts a control-plane node only when the label value is an empty string. Remove a non-empty value with `kubectl label node <control-plane-node> node-role.kubernetes.io/control-plane=""`.

3. If the audit log file on the control-plane nodes is missing or stays empty, the audit configuration of the cluster itself is incomplete; follow the product documentation for configuring audit collection on imported standard Kubernetes clusters first.

4. The message is also expected for a cluster created by a cloud provider managed Kubernetes service, where the control-plane nodes are not administered by the platform user. Such clusters are not covered by this article.
