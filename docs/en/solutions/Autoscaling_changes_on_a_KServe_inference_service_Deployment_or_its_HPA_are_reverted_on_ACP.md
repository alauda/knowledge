---
kind:
  - Troubleshooting
products:
  - Alauda AI
ProductsVersion:
  - 4.3.x
---

# Autoscaling changes on a KServe inference service Deployment or its HPA are reverted on ACP

## Issue

Horizontal autoscaling configured for a workload does not take effect. On the workload's autoscaling settings in the console, the instance range, the trigger metric (for example a memory utilization target added next to the existing `CPU 利用率`, CPU utilization, target) or the scale-up and scale-down steps are changed and saved, and after a while the old values are back. Editing the HorizontalPodAutoscaler with `kubectl edit` has the same result.

The Deployment is an inference service published from Alauda AI: its name ends in `-predictor` and its model container is `kserve-container`. The saved settings often show **maximum 1, minimum 1** instances, so the service never scales at all.

## Root Cause

### Cause 1: the HPA is a child resource of the InferenceService and KServe reconciles it

An inference service is a KServe `InferenceService`. KServe creates the predictor Deployment and its HPA while it reconciles the `InferenceService`. The HPA carries an owner reference to it:

```yaml
ownerReferences:
- apiVersion: serving.kserve.io/v1beta1
  kind: InferenceService
  name: <isvc-name>
  controller: true
  blockOwnerDeletion: true
```

Because the `InferenceService` is the controller of the HPA, the KServe controller writes the HPA back to what the `InferenceService` defines. Any direct change to the HPA spec (minimum and maximum replicas, metrics, behavior), whether made through the workload's autoscaling page or with `kubectl`, is overwritten on the next reconcile. With minimum and maximum both `1`, the HPA can never change the replica count.

Scaling of an inference service therefore has to be configured on the `InferenceService`, and the method depends on its deployment mode:

- **Knative** mode (KServe serverless): scaling is configured with fields and annotations of the `InferenceService` and the Knative `config-autoscaler` ConfigMap.
- **Standard** mode, the default in Alauda AI: those Knative settings have no effect; autoscaling is set up with KEDA.

## Resolution

### Cause 1: the HPA is a child resource of the InferenceService and KServe reconciles it

1. Stop editing the predictor Deployment's autoscaling settings and the HPA; the changes are reverted.

2. Read the deployment mode of the inference service:

   ```bash
   kubectl get inferenceservice <isvc-name> -n <namespace> \
     -o jsonpath='{.metadata.annotations.serving\.kserve\.io/deploymentMode}{"\n"}'
   ```

3. Save the current definition before changing it:

   ```bash
   kubectl get inferenceservice <isvc-name> -n <namespace> -o yaml > "$HOME/<isvc-name>.isvc.yaml"
   ```

4. Configure scaling on the `InferenceService` according to the mode.

   > **Warning:** Changing the `InferenceService` makes KServe reconcile the predictor, which can replace the predictor Pods and reload the model, so requests can fail until the new Pods are ready. Make the change in a maintenance window. Rollback: `kubectl apply -f "$HOME/<isvc-name>.isvc.yaml"`.

   - Output `Knative`: follow **Configure Scaling for Inference Services** in the Alauda AI documentation. For example, `spec.predictor.minReplicas` sets the minimum (`0` allows scale to zero), and `spec.predictor.scaleMetric` with `spec.predictor.scaleTarget` sets the scaling metric (`concurrency` or `rps`) and its target:

     ```yaml
     apiVersion: serving.kserve.io/v1beta1
     kind: InferenceService
     metadata:
       name: <isvc-name>
       namespace: <namespace>
     spec:
       predictor:
         minReplicas: 1
         scaleMetric: concurrency
         scaleTarget: 200
     ```

   - Output `Standard` or empty: follow **Set Up Autoscaling for Inference Services with KEDA**. It requires the KEDA Operator plugin and Prometheus, and scales a vLLM inference service on workload metrics instead of CPU or memory.

   To run a service in Knative mode instead, the Knative Operator must be installed with a `KnativeServing` instance (see **Install Alauda AI**), and the service must be deployed in Knative mode.

5. Check that the settings stay in place after a few minutes (Diagnostic Steps, step 3).

## Diagnostic Steps

1. Confirm that the HPA belongs to an `InferenceService`:

   ```bash
   kubectl get hpa -n <namespace>
   kubectl get hpa <hpa-name> -n <namespace> \
     -o jsonpath='{range .metadata.ownerReferences[*]}{.apiVersion}{" "}{.kind}{" "}{.name}{" controller="}{.controller}{"\n"}{end}'
   ```

   Expected for this cause: `serving.kserve.io/v1beta1 InferenceService <isvc-name> controller=true`. An HPA without this owner reference is not managed by KServe, and this article does not apply.

2. Read the replica range and the events of the HPA:

   ```bash
   kubectl describe hpa <hpa-name> -n <namespace>
   ```

   `Min replicas: 1` and `Max replicas: 1` explain why the replica count never changes.

3. After a change, read the values again a few minutes later. Values that return to the old ones after an edit of the HPA or the Deployment page confirm the reconcile; values set on the `InferenceService` should stay.

4. If the HPA is not owned by an `InferenceService` and the replica count still does not follow the metric, the cause is different, for example a utilization computed against requests rather than limits, or another controller owning the replica count of the workload.
