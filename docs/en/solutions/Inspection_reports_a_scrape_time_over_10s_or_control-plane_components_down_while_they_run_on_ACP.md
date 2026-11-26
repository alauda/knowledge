---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.1"
  - "4.2"
  - "4.3"
---

# Inspection reports a scrape time over 10s or control-plane components down while they run on ACP

## Issue

The platform inspection reports one of the following, although the named component is running:

- An inspection warning says that over the past 5 minutes the average time to scrape a target exceeded the 10.00s threshold: `过去5分钟内监控组件采集<namespace>/<target>样本的平均时间为<n>s，超过预警阈值(10.00s)` ("over the past 5 minutes the monitoring component took an average of `<n>`s to scrape samples of `<namespace>/<target>`, above the warning threshold (10.00s)"). The target can be a database exporter (for example a MySQL-PXC instance), a plugin such as `operators/katanomi-plugin`, or `cpaas-system/cluster-enhancer-apiserver` on the `global` cluster.
- The inspection and the monitoring pages report `kube-apiserver`, `kube-controller-manager`, `kube-scheduler`, or the kubelet on control-plane nodes as faulty (`故障`, "faulty") with `组件运行状态异常。` ("component running status abnormal") or `kubelet运行状态异常。`, while `kubectl` shows the static Pods `Running`. The Grafana **Kubernetes Cluster Status** dashboard can show `Control Plane Status` as `DOWN`, and later the monitoring pages can have no data at all.

The inspection does not look at whether a Pod is `Running`. It reads the monitoring data: scrape duration for the scrape-time item, and the collected component metrics for the component-status items. A collection problem therefore shows up as a component problem.

Related articles: a real-time alert that the availability of a Metrics Service is not 1 is covered in [Metrics Service availability alert is not 1 while the target Pod looks healthy on ACP](Metrics_Service_availability_alert_is_not_1_while_the_target_Pod_looks_healthy_on_ACP.md). Inspection rows that fail because `courier` times out or because node-exporter is slower than its scrape timeout are covered in [Inspection reports the monitoring component abnormal or a slow collection time while monitoring works on ACP](Inspection_reports_the_monitoring_component_abnormal_or_a_slow_collection_time_while_monitoring_works_on_ACP.md).

## Root Cause

### Cause 1: a database exporter takes longer than 10s to answer

The inspection reports a high average scrape time (for example about 41s) for one exporter, such as the MySQL exporter of a PXC instance on port `9104`. The target is `UP`, but each scrape takes tens of seconds, and a `curl` to the exporter metrics endpoint is consistently slow, while a comparable instance in the same namespace answers quickly. The exporter container is not near its limits.

The exporter runs queries against the database on every scrape. When the database has a very large number of tables, those queries return a lot of data and do not finish within a short scrape interval.

### Cause 2: the two Prometheus replicas return different data for the target

The inspection reports a high average scrape time for a target (for example 22.51s for `operators/katanomi-plugin`), but the target is healthy: its status and resources are normal and restarting it does not clear the warning. A repeated plugin log line such as `"msg":"check alive failed, unexpected response code","statusCode":200` is not the cause.

Prometheus runs two replicas. Querying the same target on `prometheus-0` and on the second replica returns inconsistent data, because one replica is in an abnormal state.

### Cause 3: cluster-enhancer-apiserver keeps adding metric series

On the `global` cluster the inspection reports that scraping `cpaas-system/cluster-enhancer-apiserver` takes more than 10s, while every other job stays at or below about 1s. `cluster-enhancer-apiserver` keeps adding metric series and does not clean up historical ones until it is restarted, so each scrape returns more data than the last. This is the same growth described in Cause 4 of [Metrics Service availability alert is not 1 while the target Pod looks healthy on ACP](Metrics_Service_availability_alert_is_not_1_while_the_target_Pod_looks_healthy_on_ACP.md), which ACP 4.2.5 optimizes.

### Cause 4: vmagent cannot collect the control-plane metrics

The control-plane components are reported faulty because the metrics that the inspection reads are not collected. While collection is interrupted, the inspection has no data for those components and reports their running status as abnormal. Once collection works again, the inspection result returns to normal without any change to the control-plane components. Two ways collection breaks:

- `vmagent` restarts continuously and `kubectl describe` shows a container terminated with `OOMKilled` (exit code 137) because its memory limit is too small.
- `vmagent` runs, but its scrapes of the control plane are rejected with HTTP 403. The `vmagent` log repeats errors for the `cadvisor`, `kubelet`, `kube-scheduler`, `kube-controller-manager`, `apiserver`, and similar jobs:

  ```text
  Forbidden (user=system:serviceaccount:cpaas-system:vm-sa, verb=get, resource=nodes, subresource=metrics)
  forbidden: User "system:serviceaccount:cpaas-system:vm-sa" cannot get path "/metrics"
  ```

  The service account `cpaas-system/vm-sa` is bound only to a ClusterRole that grants `list` and `watch` (for example `victoriametrics-exporter-kube-state`), so `get` on `nodes/metrics` and on the non-resource path `/metrics` is denied. This can show up after the `vmagent` limit was raised in the cluster plugin page and the plugin then stayed in deploying.

A restart of `kube-scheduler` or `kube-controller-manager` days earlier, with old log lines such as `connection refused` to port 6443 or a short `leases forbidden` window, does not explain a status that is still red now.

## Resolution

### Cause 1: a database exporter takes longer than 10s to answer

1. Time the exporter and compare it with a healthy instance of the same exporter:

   ```bash
   time curl -s -o /dev/null http://<exporter-pod-ip>:<port>/metrics
   ```

2. When only this instance is consistently slow, raise `interval` and `scrapeTimeout` under `serviceMonitor` in the MySQL-PXC instance YAML, for example from `180s` to `360s` or `720s`:

   > **Warning:** Changing the monitoring settings of a PXC instance may restart the MySQL Pods. Precondition: only when this exporter is consistently slow while a comparable instance is fast; agree a maintenance window with the database owner. Rollback: set the previous values back in the instance YAML.

   ```yaml
   serviceMonitor:
     interval: 360s
     scrapeTimeout: 360s
   ```

3. Re-run the inspection after a few scrape intervals.

### Cause 2: the two Prometheus replicas return different data for the target

1. Query the target metric on each replica, through the Prometheus UI at `https://<platform-domain>/clusters/<cluster-name>/prometheus-0` and the equivalent path of the second replica, and compare the results.

2. Restart the replica that returns wrong data.

   > **Warning:** Deleting the Prometheus Pod stops that replica's scraping and queries until it is Ready again; the other replica keeps serving. Precondition: only when the two replicas return inconsistent data for the target and the target itself is healthy. Rollback: the StatefulSet recreates the Pod.

   ```bash
   kubectl -n cpaas-system get pod | grep prometheus
   kubectl -n cpaas-system delete pod <abnormal-prometheus-pod>
   ```

3. Monitoring returns to normal and the inspection warning clears after the replica is Ready.

### Cause 3: cluster-enhancer-apiserver keeps adding metric series

1. Confirm which job the inspection item measures, then run the rule's query (the same applies to Causes 1 and 2):

   ```bash
   kubectl get cm -n cpaas-system indicators-standard-cluster -o yaml | grep -A5 cluster.monitor.scrape.latency
   ```

   ```promql
   avg by (namespace, job) (avg_over_time(scrape_duration_seconds{}[5m]))
   ```

2. Restart `cluster-enhancer-apiserver`.

   > **Warning:** The restart rolls the `cluster-enhancer-apiserver` Pods; its metrics endpoint and the data it serves (such as certificate expiry metrics) are briefly unavailable. Precondition: the slow job is `cluster-enhancer-apiserver` and the other jobs stay near 1s. Rollback: the new Pods reaching Ready.

   ```bash
   kubectl -n cpaas-system rollout restart deployment/cluster-enhancer-apiserver
   kubectl -n cpaas-system rollout status deployment/cluster-enhancer-apiserver
   ```

3. The scrape time drops (for example from about 14.8s to about 7.6s) and the warning clears. The series build up again over time; repeat the restart when the scrape time climbs, until the cluster runs a version where the growth is optimized.

### Cause 4: vmagent cannot collect the control-plane metrics

1. Check whether `vmagent` is being killed:

   ```bash
   kubectl -n cpaas-system get pod | grep vmagent
   kubectl -n cpaas-system describe pod <vmagent-pod> | grep -E 'Container|Reason|Exit Code|Limits' -A2
   ```

   For `OOMKilled`, raise the `vmagent` memory limit through the monitoring cluster plugin configuration as in Cause 1 of [Monitoring components OOMKilled or near their limits: vmagent, vmstorage, kube-state, Prometheus, vm-operator on ACP](Monitoring_components_OOMKilled_or_near_their_limits_vmagent_vmstorage_kube-state_Prometheus_vm-operator_on_ACP.md).

2. Check whether the scrapes are rejected, and what `vm-sa` is allowed to do:

   ```bash
   kubectl -n cpaas-system logs <vmagent-pod> --tail=200 | grep -i -E 'forbidden|cannot (list|get|watch)'
   kubectl -n cpaas-system get ars
   kubectl get clusterrolebinding -o wide | grep vm-sa
   kubectl auth can-i get nodes/metrics --as=system:serviceaccount:cpaas-system:vm-sa
   kubectl auth can-i get /metrics --as=system:serviceaccount:cpaas-system:vm-sa
   ```

3. When the log shows HTTP 403 for `vm-sa` and `kubectl auth can-i` prints `no`, grant the permissions that the `forbidden` lines name. A ClusterRole that covers the two scopes in the log lines above:

   > **Warning:** A ClusterRole and ClusterRoleBinding grant cluster-wide permissions to the bound service account. Precondition: only for the resources and verbs that the `forbidden` log lines name, bound to the service account that logs them. Rollback: `kubectl delete clusterrolebinding vm-sa-metrics-reader` and `kubectl delete clusterrole vm-sa-metrics-reader`.

   ```yaml
   apiVersion: rbac.authorization.k8s.io/v1
   kind: ClusterRole
   metadata:
     name: vm-sa-metrics-reader
   rules:
     - apiGroups: [""]
       resources: ["nodes/metrics"]
       verbs: ["get"]
     - nonResourceURLs: ["/metrics"]
       verbs: ["get"]
   ```

   ```bash
   kubectl apply -f vm-sa-metrics-reader.yaml
   kubectl create clusterrolebinding vm-sa-metrics-reader --clusterrole=vm-sa-metrics-reader --serviceaccount=cpaas-system:vm-sa
   ```

   Read the `vmagent` log again and add only what any remaining `forbidden` line names.

4. When the `vmagent` log is free of errors, monitoring data returns and the next inspection shows the control-plane components as healthy.

## Diagnostic Steps

1. Confirm that the control-plane components themselves are healthy on each reported cluster:

   ```bash
   kubectl -n kube-system get pods -o wide | grep -E 'kube-apiserver|kube-scheduler|kube-controller-manager'
   kubectl get modulehealth,modulehealthrecord -A
   ```

   Expected for this article: the static Pods are `Running` and Ready with no recent restarts, while the inspection results still mark them abnormal.

2. Compare the scrape time of every job:

   ```promql
   avg by (namespace, job) (avg_over_time(scrape_duration_seconds{}[5m]))
   ```

   ```bash
   kubectl -n cpaas-system get pod | grep -E 'vmagent|cluster-enhancer-apiserver|prometheus'
   ```

3. Match the signature:

   | What you see | Cause |
   |---|---|
   | One exporter is consistently slow to `curl` while a comparable instance answers quickly | 1 |
   | The target is healthy, restarting it does not help, and the two Prometheus replicas return different data | 2 |
   | The slow job is `cluster-enhancer-apiserver` and every other job stays near 1s | 3 |
   | Control-plane components reported faulty while running, with `vmagent` `OOMKilled` or HTTP 403 for `system:serviceaccount:cpaas-system:vm-sa` in its log | 4 |
