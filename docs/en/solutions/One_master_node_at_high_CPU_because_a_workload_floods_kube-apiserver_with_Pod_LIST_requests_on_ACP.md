---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# One master node at high CPU because a workload floods kube-apiserver with Pod LIST requests on ACP

## Issue

In a cluster with three master nodes of the same size (for example 8 cores and 16 GB each), one master runs at a much higher CPU usage than the other two (for example about 83–85% against 10–20%), for hours. The kube-apiserver logs and audit log of that master show a large number of Pod `LIST` requests.

## Root Cause

### Cause 1: a client sends a continuous stream of Pod LIST requests to one kube-apiserver

A business workload repeatedly lists Pods through the Kubernetes API, for example a Flink deployment that keeps requesting the Pods of its namespace. Each `LIST` of Pods makes kube-apiserver read, filter and serialize the whole set, so a steady rate of such requests (for example about 10 requests per second for about two hours) costs significant CPU.

The load is not spread over the three masters. Almost all of the requests from that client reach the same kube-apiserver instance (for example about 95% of the Pod `LIST` requests for the namespace on one master, and about 99% of those from the single Flink client), so only that master's CPU rises. When the client stops, that master's CPU returns to the level of the others.

## Resolution

### Cause 1: a client sends a continuous stream of Pod LIST requests to one kube-apiserver

1. Identify the client from the kube-apiserver audit log of the busy master (Diagnostic Steps 2): the namespace, `user.username` (often `system:serviceaccount:<namespace>:<name>`), `userAgent` and source IP of the dominant `list` requests.

2. Inform the owner of that workload, and stop or scale down the workload that sends the requests.

   > **Warning:** Stopping or scaling down the workload interrupts the service it provides. Precondition: only when the audit log shows that this workload is the source of the dominant Pod `list` requests on the busy master. Record the replica count first (`kubectl get deploy,sts -n <namespace>`); rollback is to scale it back to that count.

   ```bash
   kubectl -n <namespace> get deploy,sts
   kubectl -n <namespace> scale deploy/<name> --replicas=0
   ```

   If the workload is managed by an operator, stop it through that operator instead; a direct scale is reverted by the operator.

3. Watch the CPU of the busy master return to the level of the others (`kubectl top nodes`, or the node CPU chart in monitoring).

4. Before starting the workload again, have its owner reduce the request rate, for example by fixing the configuration that makes it poll the Pod list, so the load does not return.

## Diagnostic Steps

1. Confirm that the CPU difference is kube-apiserver on one master:

   ```bash
   kubectl top nodes
   kubectl -n kube-system top pod -l component=kube-apiserver
   ```

   Expected: one master and its `kube-apiserver` Pod far above the others.

2. On the busy master, find the audit log path from the kube-apiserver flags and count `list` requests on Pods by namespace, user and user agent:

   ```bash
   grep -E 'audit-log-path' /etc/kubernetes/manifests/kube-apiserver.yaml
   jq -r 'select(.verb=="list" and .objectRef.resource=="pods")
     | [.objectRef.namespace, .user.username, .userAgent, (.sourceIPs[0] // "")] | @tsv' <audit-log-path> \
     | sort | uniq -c | sort -rn | head -20
   ```

   Expected for this article: one namespace and one client account for most of the Pod `list` requests. Rotated audit files cover earlier periods; include them when the CPU rise started before the current file.

3. Compare the same count on the other masters. Expected: the same client sends far fewer requests there, which explains why only one master is busy.

4. Find the time window of the stream on the busy master:

   ```bash
   jq -r 'select(.verb=="list" and .objectRef.resource=="pods" and .objectRef.namespace=="<namespace>") | .requestReceivedTimestamp' <audit-log-path> \
     | sort | sed -n '1p;$p'
   ```

   Expected: the first and last timestamps match the period of high CPU on that master.

5. After the workload is stopped, repeat step 1. Expected: the master's CPU falls to the level of the others.
