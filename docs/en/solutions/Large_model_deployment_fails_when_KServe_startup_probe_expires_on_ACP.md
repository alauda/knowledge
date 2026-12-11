---
kind:
  - Troubleshooting
products:
  - Alauda AI
ProductsVersion:
  - 4.3.2
---

# Large model deployment fails when the KServe startup probe expires on ACP

## Issue

A large model deployment fails even though model initialization is still in progress. The container events report that the startup probe failed and the container is killed and restarted. This occurs when the model takes about 30 minutes to load but the startup probe permits only 10 minutes:

```text
Unhealthy: Startup probe failed
Killing: Container kserve-container failed startup probe, will be restarted
```

## Root Cause

KServe's default startup probe in this deployment uses `failureThreshold: 60` and `periodSeconds: 10`, which gives the model about 10 minutes to become healthy. A large model that needs longer to load is killed before its server finishes starting.

## Resolution

1. Confirm that the model is still loading and that the restart is caused by the startup probe, not by an application error:

   ```bash
   kubectl describe pod -n <namespace> <inference-pod>
   kubectl logs -n <namespace> <inference-pod> --previous
   ```

   The events should show the startup probe failure and container restart. The logs can show model-server startup followed by application startup after a longer interval.

2. Edit the InferenceService or inference workload template and increase the startup probe failure threshold. Add the probe to the model container, using the model server's health endpoint:

   ```yaml
   startupProbe:
     exec:
       command:
         - sh
         - -c
         - |
           curl -s -o /dev/null -w "%{http_code}" http://127.0.0.1:8080/health | grep -q "200"
     failureThreshold: 240
     periodSeconds: 10
     successThreshold: 1
     timeoutSeconds: 180
   ```

   The values above allow up to 40 minutes before the container is restarted. Apply the change through the inference service configuration used by the deployment.

   > **Warning:** A longer startup probe delays detection and restart of a genuinely unhealthy model container. Change it only when the events confirm that model loading exceeds the existing startup window. Roll back by restoring the previous startup probe values after confirming that the model loads within the original window.

3. Watch the Pod until the probe succeeds and confirm that the model service remains ready:

   ```bash
   kubectl get pod -n <namespace> <inference-pod> -w
   kubectl describe pod -n <namespace> <inference-pod>
   ```

## Diagnostic Steps

1. Inspect the Pod events. `Startup probe failed` followed by `Killing: Container kserve-container failed startup probe` confirms that the startup probe, rather than scheduling, stopped the container.

2. Inspect the previous container logs:

   ```bash
   kubectl logs -n <namespace> <inference-pod> --previous
   ```

   Logs showing the model server starting and eventually reporting application startup indicate that the model needs a longer startup window.

3. Read the current probe configuration and calculate its initial window as `failureThreshold × periodSeconds`. A configuration of `60` and `10s` permits 600 seconds, or 10 minutes, before failure. If the model needs approximately 30 minutes, increase the threshold as described above.
