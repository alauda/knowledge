---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Pod CPU and memory charts show gaps on one node because the kubelet cAdvisor scrape nears its timeout on ACP

## Issue

A workload runs several Pods. The CPU and memory monitoring charts of some Pods are continuous, while the charts of the other Pods of the same workload keep breaking into short segments with frequent gaps. Typical observations:

- Every Pod whose charts have gaps runs on the same node. Pods of the same workload on other nodes have continuous charts.
- On the monitoring targets page, the kubelet target of that node (port `10250`, path `/metrics/cadvisor`) is still `UP`. Its last scrape is much older than on the other nodes, for example about 28 seconds ago against 4 to 6 seconds ago elsewhere.
- Applications on that node respond slowly at the same time, and the gaps go away by themselves once the business load drops, for example in the evening.

## Root Cause

Container CPU and memory metrics for Pods come from the cAdvisor endpoint built into the kubelet, `https://<node-ip>:10250/metrics/cadvisor`. The monitoring agent scrapes this endpoint on every node, and the scrape has a timeout of 30 seconds.

When business workloads saturate the CPU of one node, so that individual cores run at 100%, the kubelet on that node gets too little CPU time. Producing the cAdvisor metrics then takes close to the 30-second timeout. A scrape that does not finish in time adds no samples for that interval. Every container on the node loses those points, so the charts of all Pods on that node show gaps, while Pods on other nodes are unaffected. Between failed scrapes the target is still reported as `UP`, so the targets page does not show it as down.

This is not a fault in the monitoring components. Node memory and disk usage can stay flat while it happens. The deciding factor is CPU saturation on that one node.

## Resolution

1. Confirm the signature in the Diagnostic Steps first: gaps only for Pods on one node, a scrape duration or last-scrape age close to 30 seconds for that node's `/metrics/cadvisor` target, and cores on that node running at full usage at the times of the gaps.

2. Stop new Pods from being scheduled onto the node:

   ```bash
   kubectl cordon <node-name>
   ```

   To undo, run `kubectl uncordon <node-name>`.

3. Agree with the application owners which business Pods on the node can be moved, then delete them one at a time so that their controllers recreate them on other nodes:

   > **Warning:** Deleting a Pod restarts it. A workload with a single replica is unavailable until the new Pod is `Ready`. Do this only for Pods managed by a controller (Deployment, StatefulSet), only when the other nodes have enough free CPU and memory for them, and only after the CPU-saturation signature on this node is confirmed. Rollback: the deleted Pods cannot be restored as they were; their controllers recreate them. Run `kubectl uncordon <node-name>` to let the scheduler place Pods on the node again.

   ```bash
   kubectl get pods -A -o wide --field-selector spec.nodeName=<node-name>
   kubectl delete pod <pod-name> -n <namespace>
   kubectl get pod -n <namespace> -o wide | grep <workload-name>
   ```

   Wait until each recreated Pod is `Running` and `Ready` on another node before you move the next one.

4. Watch the node CPU and the scrape duration of the node's `/metrics/cadvisor` target (Diagnostic Steps 2 and 3). Once the cores are no longer saturated and the scrape duration is well below 30 seconds, the charts are continuous again. New samples fill in from then on; the gaps already recorded stay in the history.

5. When the node stays under control, run `kubectl uncordon <node-name>`. To keep heavy Pods from piling up on one node again, give the business workloads CPU requests that match their real usage, so that the scheduler spreads them across nodes.

## Diagnostic Steps

1. Check where the Pods with gaps run:

   ```bash
   kubectl get pods -n <namespace> -o wide | grep <workload-name>
   ```

   Expected for this cause: every Pod with gaps shows the same value in the `NODE` column, and the Pods with continuous charts are on other nodes.

2. Compare the cAdvisor scrape duration of that node with the other nodes. In the query UI of the cluster's monitoring (Prometheus or VictoriaMetrics), run:

   ```text
   max_over_time(scrape_duration_seconds{instance=~"<node-ip>:10250"}[1h])
   max_over_time(scrape_duration_seconds{instance=~"<other-node-ip>:10250"}[1h])
   min_over_time(up{instance=~"<node-ip>:10250"}[1h])
   ```

   Expected for this cause: the affected node reaches values close to 30 seconds, the other nodes stay at a few seconds, and `up` for the affected node drops to `0` at times. The targets page shows the same thing as an old "last scrape" time on the affected node's `/metrics/cadvisor` target, while its state is `UP`.

3. Check the CPU of the node at the times of the gaps. On the node dashboard, look at per-core CPU utilization, or on the node run:

   ```bash
   top        # press 1 to show every core
   top -b -n 1 -p "$(pidof kubelet)"
   ```

   Expected for this cause: individual cores run at or near 100%, mostly from business container processes, while memory and disk utilization stay flat.

4. Match the timing. The gaps should line up with the busy periods of the applications on that node and disappear when their load drops.

5. Rule out look-alikes:
   - Gaps for Pods on every node, or for every metric including node metrics: the problem is in the monitoring components, not in one kubelet. Check the monitoring Pods for `OOMKilled` or restarts first.
   - A node that goes `NotReady` with high load: that is a node health problem; investigate the node before the charts.
