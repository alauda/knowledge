---
kind:
  - Troubleshooting
products:
  - Alauda Application Services
ProductsVersion: []
---

# RabbitMQ Pods OOMKilled while the management console shows memory below the high watermark

## Issue

The server Pods of a RabbitMQ instance restart repeatedly. `kubectl describe pod` shows the previous container state as `Terminated` with `Reason: OOMKilled` and a growing `Restart Count`. The RabbitMQ management console still shows node memory well below the memory high watermark, and the node's own memory looks normal (`free -h` shows plenty of available memory).

Other signs that often come with it:

- The RabbitMQ log of each restarted node ends with `erl_child_setup closed` and `Crash dump ... Killed`.
- Pod memory dashboards show some server Pods near 100% of their memory limit, while another server Pod that also restarted shows no spike.
- After a node goes down, the other nodes log `home node ... is down` errors for classic queues, clients re-create channels at a high rate, and connections pile up on the remaining nodes.

## Root Cause

### Cause 1: a short memory burst exceeds the container memory limit, and the watermark does not stop it

The Pod is killed by the container's cgroup memory limit (for example `memory: 4Gi`), not by the host OOM killer. That is why node memory looks normal.

The memory high watermark (`vm_memory_high_watermark`) does not protect the container limit against this kind of growth:

- When the watermark alarm fires, RabbitMQ only blocks AMQP publishers. It does not throttle HTTP Management API requests (port 15672), and it does not limit a single Erlang process that allocates a lot of memory at once.
- With the `allocated` memory calculation strategy and a check once per second, a burst of one to two GB per second reaches the container limit before the alarm can take effect.

Several things make the cause hard to see:

- The burst lasts only a few seconds, so it can fall between two Prometheus scrapes. A Pod that was OOMKilled can show no spike on the dashboard.
- The management console shows the state after the restart, when memory is low again. The node logs still show the memory alarms raised before the kill.

One trigger of such a burst is a heavy request to the HTTP Management API on port 15672, sent while the node carries almost no AMQP load. Such requests include a very large HTTP POST body (for example publishing a large message through the management API) or a management query that serializes a large amount of state. When a load balancer or client retries the same request on another node, that node is killed next, and the whole cluster can restart in a chain.

Non-mirrored classic queues make the restarts worse. When the home node of a queue is down, operations on that queue fail with `home node ... is down` and clients reconnect to the surviving nodes.

## Resolution

### Cause 1: a short memory burst exceeds the container memory limit, and the watermark does not stop it

1. Find and stop the source of the heavy Management API requests. Collect the access logs of the entry that exposes port 15672 (Ingress, load balancer, or proxy) around the OOM times: HTTP method, URI, request body size, client address and status code. Find out which account sends them, and whether a person or a script sends them. Stop or rate-limit those requests. Do not publish or fetch large messages through the management API, and collect metrics from the Prometheus port 15692 instead of polling the management API.

2. Raise the container memory limit of the RabbitMQ instance, for example from `4Gi` to `8Gi` or more, by editing the resources of the instance:

   > **Warning:** Changing the resources restarts the RabbitMQ server Pods one by one. Clients reconnect, and messages in non-mirrored classic queues are unavailable while their node restarts. Precondition: only when the restarts are confirmed as `OOMKilled` and the nodes have free memory for the higher limit. Rollback: set the previous `resources` values again.

   ```bash
   kubectl get rabbitmqcluster -n <namespace> <instance-name> -o yaml > /tmp/<instance-name>.bak.yaml
   kubectl edit rabbitmqcluster -n <namespace> <instance-name>
   ```

   ```yaml
   spec:
     resources:
       limits:
         memory: 8Gi
       requests:
         memory: 8Gi
   ```

3. Make the memory alarm fire well below the container limit, and let RabbitMQ measure memory the way the cgroup does. Add the settings to `spec.rabbitmq.additionalConfig` of the instance, and keep any lines that are already there. The values below are an example for a `4Gi` limit; scale them to your limit:

   > **Warning:** Changing `additionalConfig` restarts the RabbitMQ server Pods one by one, with the same impact as step 2. A watermark that is too low blocks publishers early. Precondition: only after the restarts are confirmed as container `OOMKilled`. Rollback: `kubectl apply -f /tmp/<instance-name>.bak.yaml`.

   ```yaml
   spec:
     rabbitmq:
       additionalConfig: |
         vm_memory_calculation_strategy = rss
         total_memory_available_override_value = 3GiB
         vm_memory_high_watermark.absolute = 2.5GiB
   ```

4. Turn off debug logging in production if it is on (`log.console.level = info` in the same `additionalConfig`).

5. Find clients that open many short-lived connections and reconnect in a loop, and fix them on the client side. This reduces the reconnection storm after a node restart. A per-vhost connection limit caps it:

   ```bash
   kubectl exec -n <namespace> <server-pod> -c rabbitmq -- rabbitmqctl set_vhost_limits -p <vhost> '{"max-connections": <limit>}'
   ```

6. Plan an upgrade away from RabbitMQ releases that are end of life, such as 3.8.x.

## Diagnostic Steps

1. Confirm that the container was OOMKilled, and read its limit:

   ```bash
   kubectl get pods -n <namespace> -o wide | grep server
   kubectl describe pod -n <namespace> <server-pod> | grep -E -A6 'Last State|Limits'
   ```

   Expected for this cause: `Last State: Terminated`, `Reason: OOMKilled`, a growing `Restart Count`, and the memory limit of the instance.

2. Make sure the host did not run out of memory. On the node that ran the Pod:

   ```bash
   free -h
   dmesg -T | grep -iE 'oom|killed process' | tail -n 30
   ```

   Enough available memory in `free -h`, with kernel OOM lines that point to the RabbitMQ container's memory cgroup, means a container-limit OOM and not host memory pressure.

3. Read the log from before the restart, and look for memory alarms and the crash:

   ```bash
   kubectl logs -n <namespace> <server-pod> -c rabbitmq --previous | grep -iE 'memory resource limit alarm|erl_child_setup closed|Crash dump|Killed' | tail -n 20
   ```

   Memory alarms followed by `erl_child_setup closed` and `Crash dump ... Killed` confirm that memory grew past the watermark and then past the container limit. A console view captured after the restart does not show this.

4. Line up the OOM times with the requests to port 15672 in the RabbitMQ log and in the access log of the 15672 entry. A management API request from the same account a few seconds before each OOM, while the node has only a few AMQP connections, points to the trigger in Cause 1.

5. Check the queue backlog and memory of the affected vhosts:

   ```bash
   kubectl exec -n <namespace> <server-pod> -c rabbitmq -- rabbitmqctl list_queues -p <vhost> name messages messages_ready messages_unacknowledged memory message_bytes --formatter=pretty_table
   ```

   A large backlog or very large queue memory is a different memory problem from a short burst, and needs consumers or queue limits rather than the steps above.
