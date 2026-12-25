---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Some Pod replicas have no container monitoring data because cAdvisor series lack container labels on ACP

## Issue

On Alauda Container Platform, container monitoring data is missing for some replicas of a workload. Among several replicas of the same workload, one has monitoring data and the others have none. The monitoring target is `UP` with no scrape errors.

In the monitoring query UI, the affected Pod's series have far fewer labels than a normal replica: only pod-level labels such as `cpu="total"`, `endpoint`, `host_ip`, `instance`, `job`, `namespace`, `node`, `node_name`, `pod`, `pod_name`, and `service`. The `container`, `container_name`, and `image` labels are absent, so queries and charts that select or group by container return no data for those replicas.

## Root Cause

### Cause 1: the kubelet cAdvisor endpoint on the node exports the Pod series without container labels

Container CPU and memory metrics for Pods come from the kubelet's cAdvisor endpoint, `/metrics/cadvisor`. On the node hosting an affected Pod, the endpoint returns the Pod's series with an empty container label (`container=""`) and without `container_name` or `image`, leaving only the pod-level label set. A normal replica on a node whose cAdvisor endpoint includes the container labels has its usual container series. The reason the node's cAdvisor endpoint omits the container labels was not confirmed. Restarting the affected Pod, or restarting the kubelet on its node, restored the container labels and the monitoring data.

## Resolution

### Cause 1: the kubelet cAdvisor endpoint on the node exports the Pod series without container labels

1. Confirm the signature in Diagnostic Steps first. If the cAdvisor endpoint on the Pod's node already contains the `container`, `container_name`, and `image` labels, this cause does not apply.

2. Restart the affected Pod so that its controller recreates it, then check whether its monitoring data returns.

   > **Warning:** Restarting the Pod interrupts that replica until the new Pod is `Ready`; a workload with a single replica is unavailable during the restart. Precondition: the Pod's cAdvisor series on its node are confirmed to lack the container labels and the Pod is managed by a controller (Deployment, StatefulSet, or DaemonSet) that recreates it. Rollback: none needed; the controller recreates the Pod.

   ```bash
   kubectl -n <namespace> delete pod <pod>
   kubectl -n <namespace> get pod -o wide | grep <workload-name>
   ```

   Wait until the new Pod is `Running` and `Ready`, then repeat Diagnostic Steps 1 and 2. If the container labels and monitoring data return, no further action is needed.

3. If restarting the Pod does not restore the data, or several Pods on the same node are affected, restart the kubelet on that node.

   > **Warning:** Restarting kubelet briefly interrupts node-level Pod management and metrics collection on the node; running containers are not stopped by the restart itself, and Pods that must start or restart on the node wait until kubelet is back. Precondition: only after the Pod restart did not restore the container labels, and the node's `/metrics/cadvisor` output is confirmed to lack them. Rollback: none needed; `systemctl` starts kubelet again, and the command below shows its status.

   On the affected node:

   ```bash
   systemctl restart kubelet
   systemctl status kubelet --no-pager
   ```

   Then repeat Diagnostic Steps 1 and 2. The affected Pod's series should now include the container labels and the monitoring data should return.

## Diagnostic Steps

1. Find the node of the Pod with missing monitoring data and compare it with a healthy replica:

   ```bash
   kubectl -n <namespace> get pod -o wide | grep <workload-name>
   ```

2. Check the labels on the container CPU series of the affected Pod and of a normal replica in the monitoring query UI:

   ```text
   container_cpu_usage_seconds_total{namespace="<namespace>",pod="<affected-pod>"}
   container_cpu_usage_seconds_total{namespace="<namespace>",pod="<normal-replica-pod>"}
   ```

   Expected for this cause: the affected Pod's series have only the pod-level labels (`cpu="total"`, `endpoint`, `host_ip`, `instance`, `job`, `namespace`, `node`, `node_name`, `pod`, `pod_name`, `service`) and no `container`, `container_name`, or `image`; the normal replica has series with those container labels.

3. Read the kubelet cAdvisor output on the node hosting the affected Pod:

   ```bash
   kubectl get --raw "/api/v1/nodes/<node-name>/proxy/metrics/cadvisor" | grep '<affected-pod>'
   ```

   Expected for this cause: the lines show `container=""` and no `container_name` or `image`. Run the same command on the node of a normal replica to compare: there the labels are populated.

4. Check the monitoring targets page for the affected node's kubelet target. Expected for this cause: the target is `UP` with a recent scrape and no error, which distinguishes this problem from a failed scrape.
