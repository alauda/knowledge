---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.1"
  - "4.2"
---

# Pod shows Running 0/1, probe failures do not restart the container, or a Pod failing readiness gets traffic on ACP

## Issue

The workload page and the container disagree with what is expected from the health checks:

- The container has started and you can `exec` into it, but the page says the container has not started. The Pod shows `Running 0/1` and the Deployment stays Processing (`处理中`).
- The events show hundreds of `Unhealthy: Liveness probe failed: ... context deadline exceeded (Client.Timeout exceeded while awaiting headers)`, but the container was never restarted, and the time of each failure is not visible.
- The readiness check fails, yet the Pod stays `1/1` and keeps receiving traffic.
- Can the platform restart a container when its TCP port stops answering?
- Why can the console not configure a `startupProbe`?

In these cases the probes behave as Kubernetes defines them, or the console form lacks a field. Use `kubectl describe pod` and the probe fields in the Pod spec as the referee.

Related article: containers that are restarted because of `OOMKilled` or a liveness timeout under memory pressure are covered in [Application pod restart from OOMKilled and liveness probe timeout on ACP](Application_pod_restart_from_OOMKilled_and_liveness_probe_timeout_on_ACP.md).

## Root Cause

kubelet runs each probe every `periodSeconds` and gives each attempt `timeoutSeconds` to answer. Only `failureThreshold` failures in a row change the result: for a liveness probe the container is restarted, and for a readiness probe the Pod is marked not Ready and removed from the Service endpoints. One success resets the count. Successful probes produce no events, and repeated `Unhealthy` events are folded into one event with a count.

### Cause 1: the Pod is Running 0/1 and the Deployment stays Processing while the container runs

`Running 0/1` means the Pod is running but its container has not passed the readiness probe, so the Pod condition `Ready` is `False`. The console shows a Deployment as Processing while any container of its Pods is not ready. A readiness probe fails when its port or path cannot be reached, when the container is up but the business process has not opened its listening port yet, or when the probe timing does not fit the application. Correcting the readiness probe settings makes the Pod Ready and lets the service handle requests.

### Cause 2: liveness probe failures are reported many times, but the container is not restarted

For example, `Unhealthy: Liveness probe failed: Get "http://<pod-ip>:8080/actuator/health": context deadline exceeded (Client.Timeout exceeded while awaiting headers)` is reported 363 times over 18 hours. The probe is `httpGet` on `/actuator/health` port `8080` with `failureThreshold: 5`, `periodSeconds: 10`, `successThreshold: 1`, `timeoutSeconds: 3`, and `initialDelaySeconds: 120`. The failures are intermittent 3-second timeouts that never reach 5 in a row; the successes in between reset the counter. This is expected behavior for that configuration. The event count does not show whether any failures were consecutive; the timestamp of each failure is in the kubelet log of the node that runs the Pod.

### Cause 3: readiness probe failures while the Pod stays 1/1 and keeps receiving traffic

On 4.1.5 a Pod probes `/actuator/health` on port `18080` over HTTP for readiness and liveness. Readiness fails with `context deadline exceeded (Client.Timeout exceeded while awaiting headers)` five times within 12 minutes, but never three times in a row, so the Pod is never marked not Ready and stays in the Service endpoints. A failed `kubectl exec` into the container shows that the main process is intermittently unresponsive and cannot create a child process. A Java `OutOfMemoryError` reported at the same time happens inside a Java thread; it is not an out-of-memory kill of the container's main process, so it does not restart the container. Why the process became unresponsive is a question for the application.

### Cause 4: a TCP liveness check can restart the container when its port stops answering

A liveness health check with protocol `TCP` on the service port makes kubelet restart the container when the port does not accept connections for `failureThreshold` consecutive checks. The console supports it.

### Cause 5: the console form has no startupProbe field

The workload form has liveness and readiness health checks but no `startupProbe` field. The ACP console has no UI for adding a `startupProbe`, and none is planned; it is added in YAML.

## Resolution

### Cause 1: the Pod is Running 0/1 and the Deployment stays Processing while the container runs

1. Read the conditions, the readiness probe, and the events:

   ```bash
   kubectl get pod -n <namespace> <pod> -o jsonpath='{range .status.conditions[*]}{.type}={.status}{"\n"}{end}'
   kubectl get pod -n <namespace> <pod> -o jsonpath='{.spec.containers[*].readinessProbe}{"\n"}'
   kubectl describe pod -n <namespace> <pod> | sed -n '/Events/,$p'
   ```

   `Ready=False` with `Readiness probe failed` events is this cause.

2. Test the probe target from inside the container, using the port and path from the probe:

   ```bash
   kubectl exec -n <namespace> <pod> -c <container> -- sh -c 'wget -q -O- -T 3 http://127.0.0.1:<port><path> || curl -s -m 3 http://127.0.0.1:<port><path>'
   ```

   If nothing answers, the process has not opened the port the probe uses: fix the probe port or path, or give the process time to start (`initialDelaySeconds`). If it answers, compare the response time with `timeoutSeconds` and correct the timing fields.

3. Change the probe in the console (workload **Update**, container, **Health Check**) or in YAML.

   > **Warning:** Changing a probe in the workload rolls all its Pods. Precondition: only when `Ready=False` is caused by the readiness probe, not by a crashing container. Export the workload first (`kubectl get deploy -n <namespace> <name> -o yaml`); applying the export is the rollback.

4. The Pod shows `Running 1/1`, and the Deployment leaves Processing.

### Cause 2: liveness probe failures are reported many times, but the container is not restarted

1. Read the probe and the restart count:

   ```bash
   kubectl get pod -n <namespace> <pod> -o jsonpath='{.spec.containers[*].livenessProbe}{"\n"}{.status.containerStatuses[*].restartCount}{"\n"}'
   ```

2. Get the time of every failure from kubelet on the node that runs the Pod:

   ```bash
   kubectl get pod -n <namespace> <pod> -o jsonpath='{.spec.nodeName}{"\n"}'
   # on that node
   journalctl -u kubelet --since "24 hours ago" | grep -F '<pod>' | grep -i 'probe failed'
   ```

   Fewer than `failureThreshold` failures between two successes means no restart is due. If the endpoint is slow rather than down, investigate the application's response time on that path.

3. To confirm the restart behavior, `failureThreshold` can be lowered temporarily.

   > **Warning:** Setting `failureThreshold: 1` restarts the container on the first failed probe, which with intermittent timeouts can mean frequent restarts and service interruptions. Use it only as a test, only when restarts are acceptable, and restore the original value afterwards from an export of the workload.

### Cause 3: readiness probe failures while the Pod stays 1/1 and keeps receiving traffic

1. Read the probe, the endpoints, and the failure times:

   ```bash
   kubectl get pod -n <namespace> <pod> -o jsonpath='{.spec.containers[*].readinessProbe}{"\n"}'
   kubectl get endpointslices -n <namespace> -l kubernetes.io/service-name=<service> -o wide
   kubectl describe pod -n <namespace> <pod> | grep -A2 -E 'Unhealthy|Readiness'
   ```

   Compare the event times with `periodSeconds` × `failureThreshold`. Failures spread over minutes do not take the Pod out of the endpoints.

2. Collect the business logs for the same window, and note whether `kubectl exec` into the container fails, which points at an unresponsive main process. A Java `OutOfMemoryError` inside a thread does not restart the container by itself.

3. Restart the Pod once it is confirmed unresponsive.

   > **Warning:** Deleting the Pod interrupts the requests it is serving; a Deployment with one replica is unavailable until the new Pod is Ready. Precondition: only when the Pod is confirmed unresponsive and the business logs for the window have been saved. Rollback: the Pod is recreated from the same spec; the deleted Pod's logs are not recoverable afterwards.

   ```bash
   kubectl logs -n <namespace> <pod> -c <container> > "$HOME/<pod>-before-restart.log"
   kubectl delete pod -n <namespace> <pod>
   ```

### Cause 4: a TCP liveness check can restart the container when its port stops answering

Configure it on the workload's update page, in the container's **Health Check** section (add or edit the liveness check, then **Update**), or in YAML:

```yaml
livenessProbe:
  tcpSocket:
    port: 8081
  initialDelaySeconds: 10
  periodSeconds: 60
  timeoutSeconds: 5
  successThreshold: 1
  failureThreshold: 5
```

With these values a dead port is detected after up to 5 × 60 seconds. Choose `periodSeconds` and `failureThreshold` for the detection time you need. Adding the probe rolls the Pods once.

### Cause 5: the console form has no startupProbe field

Switch the workload to YAML mode and add the probe to the container:

```yaml
startupProbe:
  httpGet:
    path: <path>
    port: <port>
  periodSeconds: 10
  failureThreshold: 30
```

kubelet holds off liveness and readiness checks until the startup probe succeeds, so this allows up to `failureThreshold` × `periodSeconds` (here 300 seconds) for startup. Saving the YAML rolls the Pods.

## Diagnostic Steps

```bash
kubectl get pod -n <namespace> <pod> -o wide
kubectl describe pod -n <namespace> <pod> | sed -n '/Conditions/,$p'
kubectl get pod -n <namespace> <pod> -o yaml | grep -A12 -E 'livenessProbe|readinessProbe|startupProbe'
```

```text
Running 0/1, Ready=False, Readiness probe failed, Deployment Processing -> Cause 1
many Liveness probe failed events, restartCount unchanged              -> Cause 2
readiness failures, Pod 1/1, still in endpoints, exec fails            -> Cause 3
how to restart on a dead TCP port                                      -> Cause 4
no startupProbe field in the form                                      -> Cause 5
```

When many Pods across namespaces fail their probes at the same time, check the nodes first (`kubectl get nodes`, `kubectl describe node <node-name>`, `kubectl top node`): a node-level problem affects every Pod on it, and changing individual probe settings does not help.
