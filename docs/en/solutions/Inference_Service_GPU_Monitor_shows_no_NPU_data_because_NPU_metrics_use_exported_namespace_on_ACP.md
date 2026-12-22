---
kind:
  - Troubleshooting
products:
  - Alauda AI
ProductsVersion: []
---

# Inference Service GPU Monitor shows no NPU data because the NPU metrics use exported_namespace on ACP

## Issue

On Alauda AI, the Inference Service GPU Monitor page shows no NPU data, although NPU metrics for the same Pods are present in monitoring and the platform itself displays them. Querying the monitoring dashboard shows the difference:

- `container_npu_used_memory{exported_namespace="<namespace>",pod_name=~"<service>-(predictor|explainer|transformer)-.+"}` returns series.
- `container_npu_used_memory{namespace="<namespace>",pod_name=~"<service>-(predictor|explainer|transformer)-.+"}` returns no data.

The NPU query of the GPU Monitor dashboard selects on `namespace="$namespace"`.

## Root Cause

### Cause 1: Prometheus stores the scraped NPU metric's namespace label as exported_namespace

The NPU metrics are scraped through the `ServiceMonitor` that targets the NPU Exporter. When a scraped metric already carries a `namespace` label and the `ServiceMonitor` does not set `honorLabels: true`, Prometheus keeps the target's own `namespace` label and renames the scraped one to `exported_namespace`. The NPU series are therefore stored with `exported_namespace="<namespace>"` and without a matching `namespace` label, so the GPU Monitor query `namespace="$namespace"` matches no series and the NPU panels stay empty.

Adding `honorLabels: true` to the `ServiceMonitor` that scrapes the NPU Exporter keeps the scraped namespace label. No change to the Dashboard is required. The issue is also resolved in operator version `v26.9.0-1`.

## Resolution

### Cause 1: Prometheus stores the scraped NPU metric's namespace label as exported_namespace

1. Confirm the signature in Diagnostic Steps 1 and 2 first. If both queries return no data, this cause does not apply: check that the NPU Exporter is running and that NPU metrics are being collected.

2. Add `honorLabels: true` to the `ServiceMonitor` that scrapes the NPU Exporter.

   Find the object and confirm that it is the one scraping the NPU Exporter:

   ```bash
   kubectl get servicemonitor -A -o yaml | grep -n -i -E 'npu|exporter'
   ```

   Save it and edit it:

   > **Warning:** `honorLabels: true` keeps every label scraped from the NPU Exporter and lets a scraped label win over a conflicting target label. Set it only on the `ServiceMonitor` confirmed to scrape the NPU Exporter, after confirming that the NPU series carry `exported_namespace` and the GPU Monitor shows no NPU data. Rollback: `kubectl apply -f /tmp/npu-exporter-servicemonitor.before.yaml`.

   ```bash
   kubectl -n <servicemonitor-namespace> get servicemonitor <npu-exporter-servicemonitor> -o yaml > /tmp/npu-exporter-servicemonitor.before.yaml
   kubectl -n <servicemonitor-namespace> edit servicemonitor <npu-exporter-servicemonitor>
   ```

   Under the endpoint that scrapes the NPU Exporter, add `honorLabels: true`:

   ```yaml
   spec:
     endpoints:
       - port: <npu-exporter-port>
         honorLabels: true
   ```

   Wait for the next scrape, then run both queries from Diagnostic Steps 1 again. The query using `namespace="<namespace>"` should now return series and the GPU Monitor should show NPU data.

3. Alternatively, upgrade the operator that manages Inference Service to `v26.9.0-1`, where the issue is fixed. No Dashboard change is required.

   > **Warning:** Upgrading the operator restarts the components it manages, and the Inference Service monitoring and workloads it reconciles can be briefly unavailable. Precondition: only when the platform can run operator version `v26.9.0-1`, and the `ServiceMonitor` change in step 2 is not preferred. Rollback: follow the platform's operator rollback procedure for the previous operator version, and record the current version before starting.

## Diagnostic Steps

1. In the monitoring query UI of the cluster, run both queries for the affected Inference Service:

   ```text
   container_npu_used_memory{exported_namespace="<namespace>",pod_name=~"<service>-(predictor|explainer|transformer)-.+"}
   container_npu_used_memory{namespace="<namespace>",pod_name=~"<service>-(predictor|explainer|transformer)-.+"}
   ```

   Expected for this cause: the query with `exported_namespace` returns series, and the query with `namespace` returns no data. If both return data or both return nothing, this cause does not apply.

2. Check the NPU query of the GPU Monitor dashboard. Expected for this cause: it selects NPU metrics with `namespace="$namespace"`.

3. Check the `ServiceMonitor` that scrapes the NPU Exporter:

   ```bash
   kubectl get servicemonitor -A -o yaml | grep -n -i -E 'npu|honorLabels'
   ```

   Expected for this cause: the NPU Exporter endpoint has no `honorLabels: true`.
