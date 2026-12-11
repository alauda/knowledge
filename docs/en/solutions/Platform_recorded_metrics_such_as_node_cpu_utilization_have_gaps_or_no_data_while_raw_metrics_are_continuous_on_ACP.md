---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "3.12"
  - "3.18"
  - "4.2"
  - "4.3"
---

# Platform recorded metrics such as node_cpu_utilization have gaps or no data while raw metrics are continuous on ACP

## Issue

Monitoring charts have breaks or show no data, but only for platform metrics:

- Native metrics such as `node_cpu_seconds_total` are continuous, while platform metrics such as `node_cpu_utilization`, `cluster_cpu_utilization`, `node_cpu_irate5m`, or `container_cpu_usage_seconds_total_irate5m` have gaps or return nothing.
- Pod resource usage shows no data in the console while the raw series exist in Prometheus, and prometheus-adapter logs `unable to fetch cpu metrics`.
- Cluster panels show `加载失败，请刷新` ("failed to load, please refresh") and node pages show CPU and memory as `0.00` with `数据加载失败` ("data failed to load").

Platform metrics such as `node_cpu_utilization` and `cpaas_advanced_*` are recording rules. With Prometheus they are evaluated from a `PrometheusRule`; with VictoriaMetrics, `vmalert` evaluates them and reads its inputs through `vmselect`. When the rule is missing, or `vmalert` or `vmselect` cannot finish the evaluation, the recorded series has holes while the raw series is intact.

Related articles: when raw metrics have gaps as well, or a whole cluster stops showing data, see [Monitoring data stops or has gaps because vmagent stalls, node clocks disagree, or kube-state scrapes fail on ACP](Monitoring_data_stops_or_has_gaps_because_vmagent_stalls_node_clocks_disagree_or_kube-state_scrapes_fail_on_ACP.md).

## Root Cause

### Cause 1: vmselect query timeouts make record-rule evaluations fail

`vmalert` has not restarted and shows nothing abnormal. Native metrics are continuous while recorded metrics have gaps, and `vmselect` logs query timeouts continuously, so record-rule evaluations fail. The default `-search.maxQueryDuration` and `-search.maxQueueDuration` of 20s are too short for the evaluation load. If the slow queries are dominated by `certificate_expires_time`, the timeouts come from the growth of that series instead, and it has to be dealt with first.

### Cause 2: vmalert is OOMKilled

The monitoring charts break, `vmalert` restarts continuously, and the termination reason is `OOMKilled`: its memory limit is too low. This is most likely when many business clusters write to the `global` VictoriaMetrics. The same fault is described as Cause 3 of [Monitoring faults: a second Prometheus, missing vmagent-agent, vmalert OOMKilled, or Prometheus stuck in Init on ACP](Monitoring_faults_a_second_Prometheus_missing_vmagent-agent_vmalert_OOMKilled_or_Prometheus_stuck_in_Init_on_ACP.md).

### Cause 3: the recording rules were never generated because the monitor AppRelease was not created

During the monitoring installation some nodes evicted containers because of low disk space, and the `exporter-node` component failed (many `kube-prometheus-exporter-node-*` Pods `Evicted`). The Prometheus AppRelease therefore never became ready, the monitor AppRelease was never created, and the PrometheusRule that carries the platform recording rules was never generated. Even on healthy nodes the console shows no monitoring data, while Prometheus returns data for native metrics (for example `kube_node_status_capacity{resource="cpu"}` from `job="kube-state"`) and nothing for recorded metrics, and the `apollo` logs are clean.

In the browser developer tools the `metrics?indicators=node.pod.cpu.utilization|...` requests return `400` while `pods?fieldSelector=spec.nodeName=...` returns `200`. `kubectl get ars -A` lists only the `prometheus` AppRelease, whose events repeat `Warning ChartHealth ... sentry failed to wait chart kube-prometheus-<version> state, err: client rate lim... deadline`.

### Cause 4: platform recording-rule PrometheusRules are missing after a Prometheus reinstall that did not take effect

Pod utilization and usage have no data even for long ranges, every Pod looks normal, and prometheus-adapter logs `unable to fetch cpu metrics`. The adapter's CPU expression returns nothing in the Prometheus UI and returns data once `irate5m` is removed from it. The cluster has no `cpaas-platform-builtin-recording` PrometheusRules, which other clusters have. Updating the monitor AppRelease (`Synced` / `Ready`) does not restore them, and no ResourcePatch is involved.

Prometheus had been uninstalled and reinstalled, yet the backend Pods are much older than the reinstall, a `remove-prometheus-resources-*` Pod from before the reinstall sits `Completed`, and the old data is still there: the reinstall did not take effect cleanly.

### Cause 5: VictoriaMetrics is too small to produce the recorded data

`node_cpu_utilization`, `cluster_cpu_utilization`, and the intermediate `node_cpu_irate5m` return nothing, while `rate(node_cpu_seconds_total[2m])`, `count_over_time(node_cpu_seconds_total{mode="idle"}[2m])`, and `time() - timestamp(node_cpu_seconds_total{mode="idle"})` all return current results. Requests, limits, and memory metrics are fine. Restarting `vmagent` and raising its queues does not help. `node_cpu_utilization` returns no match, or a single unlabeled series with the constant value 0, which is the `or on() vector(0)` fallback of the rule. The VictoriaMetrics resources are too small to produce the recorded data; changing the VictoriaMetrics scale to large brought `node_cpu_utilization` back.

In `cpaas-builtin-recording-rules`, group `cpaas-platform-node-rules` records `rate(node_cpu_seconds_total[2m])` as `node_cpu_irate5m` and defines `node_cpu_utilization` as `(1 - (avg by(vmcluster,instance,node_name,host_ip,node,ip) (node_cpu_irate5m{mode="idle"})) >= 0) or on() vector(0)`; group `cpaas-platform-cluster-rules` defines `cluster_cpu_utilization` as `avg by(vmcluster) (node_cpu_utilization)`. An empty `node_cpu_irate5m` is the break point.

### Cause 6: a ratio expression has no samples when its counter has no events

A JVM garbage-collection panel calculates an average duration by dividing the rate of a duration-sum counter by the rate of a duration-count counter. When the application has had no garbage-collection events in the query window, the denominator is zero and the ratio has no usable sample. The raw `jvm_gc_duration_count` series can be continuous, while the panel expression shows gaps. This is an expression problem, not a scrape gap, when other metrics remain continuous.

## Resolution

### Cause 1: vmselect query timeouts make record-rule evaluations fail

1. Compare a raw metric and the recorded metric built from it over the same window, then read `vmselect`:

   ```promql
   node_cpu_seconds_total{mode="idle"}
   node_cpu_utilization
   ```

   ```bash
   kubectl -n cpaas-system logs <vmselect-pod> -c vmselect --tail=300 | grep -Ei 'timeout|maxQueryDuration|maxQueueDuration'
   ```

2. Raise both durations in the `vmselect` section of the VMCluster object. After that the gaps stop.

   > **Warning:** Longer query and queue durations let slow queries hold `vmselect` memory and CPU for longer, and the VMCluster edit restarts the `vmselect` replicas. Precondition: only when recorded metrics have gaps, native metrics are continuous, `vmselect` logs query timeouts, and the slow queries are not `certificate_expires_time`. Save the object first. Rollback: `kubectl apply -f /tmp/vmcluster-cluster.yaml`.

   ```bash
   kubectl -n cpaas-system get vmcluster cluster -o yaml > /tmp/vmcluster-cluster.yaml
   kubectl -n cpaas-system edit vmcluster cluster
   ```

   ```yaml
   spec:
     vmselect:
       extraArgs:
         search.maxQueryDuration: <longer-than-20s>
         search.maxQueueDuration: <longer-than-20s>
   ```

3. An alternative is to add `vmselect` replicas through `spec.vmselect.replicaCount` (for example 6) while watching `vmstorage`, which cannot absorb an unlimited number of replicas. If a plugin reconcile restores these fields, set them in the monitoring plugin values instead.

### Cause 2: vmalert is OOMKilled

1. Confirm the termination reason:

   ```bash
   kubectl -n cpaas-system get pod | grep vmalert
   kubectl -n cpaas-system describe pod <vmalert-pod> | grep -E 'Reason|Exit Code|OOMKilled'
   ```

2. Raise the memory limit of the `vmalert` container.

   > **Warning:** Editing VMAlert `alert` restarts `vmalert`; alert and record-rule evaluation pause until it is Ready. Precondition: only when the last termination of the `vmalert` Pod is `OOMKilled`. Save the object first. Rollback: `kubectl apply -f /tmp/vmalert-alert.yaml`.

   ```bash
   kubectl -n cpaas-system get vmalert alert -o yaml > /tmp/vmalert-alert.yaml
   kubectl -n cpaas-system edit vmalert alert
   ```

3. `vmalert` runs without restarts afterwards. If a plugin reconcile or upgrade restores the old limit, set the limit in the VictoriaMetrics plugin configuration (custom scale) instead.

### Cause 3: the recording rules were never generated because the monitor AppRelease was not created

1. Check the AppReleases, the node exporter, and the rules:

   ```bash
   kubectl -n cpaas-system get ars
   kubectl -n cpaas-system get pod -o wide | grep exporter-node
   kubectl get prometheusrule -n cpaas-system
   ```

2. Fix the `exporter-node` failure first (here, disk pressure and evictions on the nodes).

3. Confirm that the Prometheus AppRelease becomes ready and that the monitor AppRelease exists. Repairing the monitor AppRelease brings the recording rules and the console data back. If the AppRelease still does not appear after `exporter-node` is healthy, check `sentry` and the plugin state as in [Monitoring plugin uninstall or Prometheus to VictoriaMetrics switch leaves ModuleInfo, AppRelease, or Pods on ACP](Monitoring_plugin_uninstall_or_Prometheus_to_VictoriaMetrics_switch_leaves_ModuleInfo_AppRelease_or_Pods_on_ACP.md).

### Cause 4: platform recording-rule PrometheusRules are missing after a Prometheus reinstall that did not take effect

1. Compare with a healthy cluster:

   ```bash
   kubectl get prometheusrule -A | grep -i -E 'builtin|recording'
   kubectl -n cpaas-system get pod -o wide | grep -i prome
   ```

   Pods much older than the reinstall, with history still in place, match this cause.

2. Uninstall Prometheus, restore the `monitoring` data directory on the nodes, and install Prometheus again. Monitoring recovers after the clean reinstall. Agree the target state of that directory with the cluster owner before touching it.

   > **Warning:** Uninstalling Prometheus stops scraping, alerting, and the adapter for that cluster until it is installed again, and changing the monitoring directory on the node can discard local history. Precondition: only when the platform recording-rule PrometheusRules are missing, updating the monitor AppRelease did not restore them, and the Prometheus Pods are older than the reinstall. Copy the node directory before changing it. Rollback: put the copied directory back and install Prometheus again.

### Cause 5: VictoriaMetrics is too small to produce the recorded data

1. Confirm that the rule exists and read `vmalert`:

   ```bash
   kubectl get prometheusrule -n cpaas-system cpaas-builtin-recording-rules -o yaml | grep -n -B2 -A6 node_cpu_irate5m
   kubectl -n cpaas-system logs <vmalert-pod> --tail=200
   ```

2. When the three raw checks in Root Cause return current data and the recorded series stay empty after a `vmagent` restart, change the VictoriaMetrics scale to large in the monitoring plugin.

   > **Warning:** Changing the VictoriaMetrics scale rolls the VM components with larger requests and limits; queries and scraping pause per component, and nodes without that capacity leave Pods Pending. Precondition: only when raw CPU samples are current and the recording output is empty after a `vmagent` restart. Rollback: set the previous scale in the same plugin form.

3. Query `node_cpu_irate5m` and `node_cpu_utilization` again; both return per-node series.

### Cause 6: a ratio expression has no samples when its counter has no events

1. Query the raw counters and the original ratio over the same window. Use the label set that identifies one JVM series, for example `k8s_pod_name`, `jvm_gc_name`, and `jvm_gc_action`:

   ```promql
   sum by (k8s_pod_name, jvm_gc_name, jvm_gc_action) (rate(jvm_gc_duration_count{k8s_namespace_name="<namespace>", vmcluster="<vmcluster>"}[2m]))
   ```

2. Make the ratio explicit for both states: calculate it only when the count rate is positive, and return zero when the count rate is exactly zero. Keep the `and`/`or` matching labels identical on both sides:

   ```promql
   (
     sum by (k8s_pod_name, jvm_gc_name, jvm_gc_action) (
       rate(jvm_gc_duration_sum{k8s_namespace_name="<namespace>", vmcluster="<vmcluster>"}[2m])
     )
     /
     sum by (k8s_pod_name, jvm_gc_name, jvm_gc_action) (
       rate(jvm_gc_duration_count{k8s_namespace_name="<namespace>", vmcluster="<vmcluster>"}[2m])
     )
   )
   and on (k8s_pod_name, jvm_gc_name, jvm_gc_action)
   (
     sum by (k8s_pod_name, jvm_gc_name, jvm_gc_action) (
       rate(jvm_gc_duration_count{k8s_namespace_name="<namespace>", vmcluster="<vmcluster>"}[2m])
     ) > 0
   )
   or on (k8s_pod_name, jvm_gc_name, jvm_gc_action)
   (
     sum by (k8s_pod_name, jvm_gc_name, jvm_gc_action) (
       rate(jvm_gc_duration_count{k8s_namespace_name="<namespace>", vmcluster="<vmcluster>"}[2m])
     ) == 0
   )
   ```

3. Reload the panel and test both an interval with GC events and an interval without them. The latter should show `0` rather than a gap.

## Diagnostic Steps

1. Query a raw metric and its recorded metric over the same window. Raw continuous and recorded broken is this article. Both broken points to scraping or writing: see the related article in the Issue section, or the OOM cases in [Monitoring components OOMKilled or near their limits: vmagent, vmstorage, kube-state, Prometheus, vm-operator on ACP](Monitoring_components_OOMKilled_or_near_their_limits_vmagent_vmstorage_kube-state_Prometheus_vm-operator_on_ACP.md).

2. Read `vmselect` for query timeouts (Cause 1) and `vmalert` for `OOMKilled` (Cause 2):

   ```bash
   kubectl -n cpaas-system logs <vmselect-pod> -c vmselect --tail=300 | grep -Ei 'timeout'
   kubectl -n cpaas-system describe pod <vmalert-pod> | grep -E 'Reason|Exit Code'
   ```

3. Check that the recording rules exist at all:

   ```bash
   kubectl get prometheusrule -A | grep -Ei 'builtin|recording'
   kubectl -n cpaas-system get ars
   ```

   | What you see | Cause |
   |---|---|
   | `vmselect` logs query timeouts, `vmalert` healthy | 1 |
   | `vmalert` last terminated `OOMKilled` | 2 |
   | Recording rules missing, `exporter-node` failed, no monitor AppRelease | 3 |
   | Recording rules missing after a reinstall, Prometheus Pods older than the reinstall | 4 |
   | Rules present, raw data current, recorded data empty after a `vmagent` restart | 5 |
   | Raw JVM counters are continuous, but a sum-of-rates ratio has gaps when the count rate is zero | 6 |

4. Every page empty with healthy components and a wrong clock on the computer running the browser is covered in [Monitoring dashboard panels are blank or drop to zero while the backend has data on ACP](Monitoring_dashboard_panels_are_blank_or_drop_to_zero_while_the_backend_has_data_on_ACP.md).
