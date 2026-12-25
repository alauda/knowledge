---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Real-time alerts show cpaas-system as the namespace while the alert policy lists the workload namespace on ACP

## Issue

A platform alert policy monitors a workload, for example a Deployment in namespace `<workload-namespace>`. The namespace column shows different values on the two alert pages:

- On the alert policy list, the policy shows the namespace of the monitored workload, `<workload-namespace>`.
- On the **Real-time Alerts** page, the firing alert from the same policy and resource shows `cpaas-system` as its namespace.

It looks as if the policy watches the wrong namespace, or as if the real-time alert is attributed to the wrong service.

## Root Cause

The two pages show different fields. Neither value is wrong.

An alert policy is stored as a `PrometheusRule`. Its rules carry several namespace-related labels, which the alert CLI documentation describes:

- `alert_namespace`: the namespace where the alert rule (the `PrometheusRule`) is located.
- `alert_project`: the project of the alert rule.
- `alert_involved_object_namespace`: the namespace of the object the rule monitors.

The namespace on the **Real-time Alerts** page comes from where the alert rule is located (`alert_namespace` / `alert_project`). A platform alert policy can be stored in `cpaas-system` even when it monitors a workload in another namespace, so the real-time alert shows `cpaas-system`. The namespace column on the alert policy list shows the namespace of the monitored resource, so it shows `<workload-namespace>`.

## Resolution

1. No change is required. The policy targets the right workload. Do not move or edit the policy to make the real-time alert show the workload namespace.

2. To identify the affected workload from a real-time alert or from a notification, read the resource name and the involved-object labels of the alert rather than the namespace column. In a notification template, use `{{ .labels.alert_involved_object_namespace }}` and `{{ .labels.alert_involved_object_name }}`.

## Diagnostic Steps

1. Find where the policy is stored:

   ```bash
   kubectl get alertrule,prometheusrule -A | grep -i <policy-name>
   ```

   Expected output for this behavior: the `PrometheusRule` of the policy is in `cpaas-system`, for example:

   ```text
   cpaas-system   prometheusrule.monitoring.coreos.com/<policy-name>   136d
   ```

2. Compare the namespace labels and annotation of the rule:

   ```bash
   kubectl -n cpaas-system get prometheusrule <policy-name> -o yaml \
     | grep -E 'alert_namespace|alert_project|alert_involved_object_namespace|alert.cpaas.io/namespace'
   ```

   Expected output for this behavior: `alert_namespace` and `alert_project` are `cpaas-system` (matching the **Real-time Alerts** page), while `alert_involved_object_namespace` names the workload namespace (matching the alert policy list).

3. If `alert_involved_object_namespace` does not name the namespace of the workload you meant to monitor, the policy really targets another resource. That is a policy configuration error, not this display difference; edit the resource selection of the policy.
