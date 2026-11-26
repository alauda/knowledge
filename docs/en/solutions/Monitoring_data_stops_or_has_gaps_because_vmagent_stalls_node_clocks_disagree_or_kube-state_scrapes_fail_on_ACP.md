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

# Monitoring data stops or has gaps because vmagent stalls, node clocks disagree, or kube-state scrapes fail on ACP

## Issue

Monitoring charts have breaks, show delayed data, or show nothing at all, and raw metrics are affected as well as platform metrics. Common reports:

- One business cluster in agent-only mode has no data in the platform or in vmui, while other clusters with the same layout are fine. Restarting `vmagent` brings the data back for a while.
- On a large cluster, dashboards are empty or late, and `vmagent`, `vminsert`, and `vmstorage` log write errors and timeouts.
- VictoriaMetrics components became abnormal after someone changed the host clock, or Pods show no monitoring data and the node clocks disagree.
- A cross-date (time-shifted) test environment shows no monitoring at all.
- kube-state metrics such as `kube_pod_container_resource_limits` have a gap of about one minute at a time on one cluster.

With VictoriaMetrics, `vmagent` (`vmagent-agent` in `cpaas-system`, port `8429`) sends everything it scrapes to `vminsert` over remote write, so a stuck `vmagent` queue empties every chart for that cluster.

Related articles: when only platform recorded metrics such as `node_cpu_utilization` have gaps while raw metrics are continuous, see [Platform recorded metrics such as node_cpu_utilization have gaps or no data while raw metrics are continuous on ACP](Platform_recorded_metrics_such_as_node_cpu_utilization_have_gaps_or_no_data_while_raw_metrics_are_continuous_on_ACP.md). A single node with chart gaps and a slow kubelet scrape is covered in [Pod CPU and memory charts show gaps on one node because the kubelet cAdvisor scrape nears its timeout on ACP](Pod_CPU_and_memory_charts_show_gaps_on_one_node_because_the_kubelet_cAdvisor_scrape_nears_its_timeout_on_ACP.md).

## Root Cause

### Cause 1: the vmagent remote-write queue is full, or vmagent hangs

The platform and vmui show no data for one agent-only business cluster. `vmselect`, `vmstorage`, and `vminsert` log no errors. The `vmagent` log simply stops at the time the data stops: it is neither scraping nor logging (the last line can be an ordinary one such as `kubernetes_sd_configs: added targets: 1, removed targets: 0; total targets: 182`). Restarting it restores data until the next stall. The `vmagent` metrics on port `8429` show the remote-write queue full.

On a large cluster (for example about 117 nodes and 8000 Pods) the same shortage shows up as write errors on every hop, leaving dashboards empty or late:

```text
# vmagent (through OAuth2 Proxy)
app/vmagent/remotewrite/client.go:504 unexpected status code received after sending a block with size 131146 bytes to "1:secret-url" during retry #1: 502; response body=...502 Bad Gateway...
# vminsert
cannot send 26003392 bytes with 62774 rows ... cannot write data in 3 seconds: ... write: connection timed out; closing the connection to storageNode and re-routing this data to healthy storage nodes
cannot read error message: cannot read 8 bytes with data size: cannot read data in 60 seconds: ... i/o timeout; read only 0 bytes
# vmstorage
lib/vminsertapi/server.go:139 cannot process vminsert conn from ...: cannot execute "writeRows_v1": ... read: connection reset by peer; ... write: broken pipe
```

`vminsert` can also reject an oversized series, for example `label value length=34649 exceeds -maxLabelValueLen=4096` for `subnet_ipam_info`.

Two look-alikes: a "restart `vmagent` and data returns for a while" pattern where `vmstorage` last terminated `OOMKilled` is a `vmstorage` memory problem (Cause 2 of [Monitoring components OOMKilled or near their limits: vmagent, vmstorage, kube-state, Prometheus, vm-operator on ACP](Monitoring_components_OOMKilled_or_near_their_limits_vmagent_vmstorage_kube-state_Prometheus_vm-operator_on_ACP.md)). A `vmagent` `502` on remote write can also come from the load of a fast-growing `certificate_expires_time` series; count that series before choosing between the two.

### Cause 2: VictoriaMetrics components are abnormal after the host clock was changed

After the host time was modified (for example on ACP 4.2.2), the VictoriaMetrics components became abnormal. In a related form, Pods show no monitoring data because the clock of their node is behind, so their samples lag behind the query window.

### Cause 3: vmstorage drops samples with a timestamp in the future

In a cross-date test environment the monitoring cannot be displayed. `vmstorage` repeats warnings from `VictoriaMetrics/lib/storage/storage.go`:

```text
warn occurred during rows addition: cannot insert row with too big timestamp <sample-ms> exceeding the current time; maximum allowed timestamp is <limit-ms>
```

The rejected rows cover many metrics (`go_gc_duration_seconds`, `certificate_expires_time`, `node_cpu_seconds_total`, `events_sent`). The master nodes and the compute nodes have different host times, so samples from the nodes that are ahead carry future timestamps. VictoriaMetrics by default does not accept samples with timestamps more than 2 days beyond its current time, so they are dropped.

### Cause 4: kube-state scrapes fail with server closed idle connection

A kube-state series (`job="kube-state"`, endpoint `kube-state-metrics`) has no data for about one minute, and `up{service="kube-prometheus-exporter-kube-state"}` drops to 0 for one minute and returns to 1, with no change to monitoring. The Prometheus log repeats, for `scrape_pool=serviceMonitor/cpaas-system/kube-prometheus-exporter-kube-state/0`:

```text
msg="Scrape failed" err="Get \"http://<target>:8080/metrics\": http: server closed idle connection"
```

The exporter Pod is Running with 0 restarts. `scrape_duration_seconds{job="kube-state"}` is usually low with intermittent spikes up to about 17 seconds. Every metric from that exporter is missing for a failed scrape. Two contributors apply: the network between the Prometheus node and the exporter, and a Prometheus deployed at the small-scale profile on a cluster whose Pod count exceeds that scale, with high resource consumption.

## Resolution

### Cause 1: the vmagent remote-write queue is full, or vmagent hangs

1. Read the `vmagent` log time and its queue metrics:

   ```bash
   kubectl -n cpaas-system get pod -o wide | grep vmagent
   kubectl -n cpaas-system logs <vmagent-pod> --tail=50
   curl -s http://<vmagent-pod-ip>:8429/metrics | grep -E 'remotewrite_pending|persistentqueue_bytes_pending|remotewrite_queues'
   ```

   A log that stopped at the time the data stopped, with the pending queue growing, matches this cause.

2. Add `remoteWrite.queues=16` to the `vmagent` arguments.

   > **Warning:** More remote-write queues send more parallel requests to `vminsert` and use more `vmagent` memory, and editing VMAgent `agent` restarts `vmagent`. Precondition: only when the `vmagent` queue is full or `vminsert`/`vmstorage` log write timeouts. Save the object first. Rollback: `kubectl apply -f /tmp/vmagent-agent.yaml`.

   ```bash
   kubectl -n cpaas-system get vmagent agent -o yaml > /tmp/vmagent-agent.yaml
   kubectl -n cpaas-system edit vmagent agent
   ```

   ```yaml
   spec:
     extraArgs:
       remoteWrite.queues: "16"
   ```

3. On a large cluster with write timeouts on every hop, the recovery combined three changes: `remoteWrite.queues=32`, `vmagent` reduced to 1 replica, and `vmalert` and `vminsert` raised to 1 CPU / 2G. If a plugin reconcile restores these values, set them in the monitoring plugin configuration instead.

### Cause 2: VictoriaMetrics components are abnormal after the host clock was changed

1. Compare the time on every node and find the abnormal Pods:

   ```bash
   date --rfc-3339=seconds
   kubectl get pod -A | grep -iv running
   kubectl -n cpaas-system get pod | grep vm
   ```

2. Correct the clocks, preferably through the site's time service.

   > **Warning:** Changing a host clock affects certificates, leases, and every time series written from that node; a jump backwards can make new samples look older than stored ones. Precondition: only when the VictoriaMetrics fault started right after a manual time change, or the nodes disagree on time. Rollback: set the clock back through the same time service.

3. Restart the abnormal VictoriaMetrics Pod so that it starts with the corrected time.

   > **Warning:** Deleting the Pod interrupts that component until its replacement is Ready. Precondition: the clocks have been corrected. Rollback: the controller recreates the Pod.

   ```bash
   kubectl -n cpaas-system delete pod <vm-pod>
   ```

4. For Pods that lag because one node's clock is behind, resynchronize that node with the time service and compare again with `date` on every node.

### Cause 3: vmstorage drops samples with a timestamp in the future

1. Confirm the warning and compare the node clocks:

   ```bash
   kubectl logs -n cpaas-system vmstorage-cluster-0 --tail=100 | grep -F 'too big timestamp'
   for n in $(kubectl get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="InternalIP")].address}'); do echo "$n $(ssh $n date -u +%s)"; done
   ```

   Nodes whose epoch seconds differ, with the warning in `vmstorage`, are this cause.

2. Bring the master and compute nodes to the same time. In a cross-date environment that moves time on purpose, every node that produces samples must move together with the nodes that run `vmstorage`, or samples from the nodes that are ahead are dropped.

   > **Warning:** Changing node clocks affects certificates, leases, scheduled jobs, and every series already written; moving `vmstorage` nodes backwards makes new samples older than stored ones. Precondition: only when `vmstorage` logs `too big timestamp` and the nodes disagree on time; agree the target time with the environment owner. Rollback: set the clocks back through the same time service.

### Cause 4: kube-state scrapes fail with server closed idle connection

1. Confirm the gap and the log line:

   ```promql
   up{service="kube-prometheus-exporter-kube-state"}
   scrape_duration_seconds{job="kube-state"}
   ```

   ```bash
   kubectl logs -n cpaas-system <prometheus-pod> -c prometheus --since=24h | grep -F 'server closed idle connection'
   kubectl get pod -A --no-headers | wc -l
   ```

2. Compare the Pod count with the scale the Prometheus plugin was deployed for. If the cluster has outgrown it, add resources to Prometheus and to `exporter-kube-state` through the monitoring plugin configuration, as in Causes 3 and 4 of [Monitoring components OOMKilled or near their limits: vmagent, vmstorage, kube-state, Prometheus, vm-operator on ACP](Monitoring_components_OOMKilled_or_near_their_limits_vmagent_vmstorage_kube-state_Prometheus_vm-operator_on_ACP.md), whose warnings cover the restarts. Then keep watching `up` for further drops.

3. Check the network path between the Prometheus node and the exporter node as well.

## Diagnostic Steps

1. Query a raw metric and its recorded metric over the same window. Both broken points to scraping or writing (this article); raw continuous and recorded broken is the related article on recorded metrics.

2. Check the monitoring Pods and their last termination reason:

   ```bash
   kubectl -n cpaas-system get pod -o wide | grep -E 'vmagent|vminsert|vmstorage|vmselect|prometheus|kube-state'
   kubectl -n cpaas-system describe pod <pod> | grep -E 'Reason|Exit Code'
   ```

   `OOMKilled` on any of them is the OOM article linked under Cause 1, not this one.

3. Match the signature:

   | What you see | Cause |
   |---|---|
   | One agent-only cluster without data, `vmagent` log stopped, remote-write queue full on `8429` | 1 |
   | `vmagent` 502 on remote write, `vminsert`/`vmstorage` write timeouts on a large cluster | 1 |
   | VictoriaMetrics fault right after a host clock change, or Pods lagging on a node whose clock is behind | 2 |
   | `too big timestamp` in `vmstorage`, nodes disagree on time | 3 |
   | One-minute gaps on kube-state series, `server closed idle connection` in Prometheus | 4 |

4. Every page empty with healthy components and a wrong clock on the computer running the browser is Cause 4 of [Monitoring dashboard panels are blank or drop to zero while the backend has data on ACP](Monitoring_dashboard_panels_are_blank_or_drop_to_zero_while_the_backend_has_data_on_ACP.md).
