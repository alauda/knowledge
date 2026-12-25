---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
  - Alauda DevOps
ProductsVersion: []
---

# Pods reference an imagePullSecret that neither the Deployment nor its ServiceAccount declares on ACP

## Issue

A Deployment update fails, for example when a Tekton pipeline task updates a Deployment in a workload cluster. The error names an image pull Secret (for example `<agent>-image-secret`) that the workload never asked for:

- The Deployment's Pod template has no `imagePullSecrets` entry with that name.
- The Pods use the `default` ServiceAccount (or another one), and its `imagePullSecrets` list does not contain that name either.
- The Pods created from the Deployment do carry the name in `spec.imagePullSecrets`.
- Deleting the Secret does not help. New Pods keep referencing it, and now the Secret is missing as well.
- Pods in other namespaces, created from similar manifests, do not reference the Secret.

When the referenced Secret does not exist, kubelet also reports the `FailedToRetrieveImagePullSecret` warning event on the Pod (`Unable to retrieve some image pull secrets (<secret>); attempting to pull the image may not succeed.`).

## Root Cause

### Cause 1: a namespace label enables a mutating webhook that injects the pull Secret

A Pod's final spec is not only what the Deployment template and the ServiceAccount give it. Mutating admission webhooks can change the Pod when the API server creates it. Many third-party agents (APM, tracing, security) install a mutating webhook whose `namespaceSelector` matches a namespace label, typically of the form `<agent>-injection: enabled`. For every Pod created in a labeled namespace, the webhook adds the agent's own pieces, and this can include an `imagePullSecrets` entry for the registry that holds the agent image.

Because the change happens at Pod admission:

- the Deployment YAML and its annotations show nothing,
- the ServiceAccount shows nothing,
- deleting the Secret does not remove the reference, because the webhook adds the name again to every new Pod, including the Pods of the rolling update the pipeline starts,
- only namespaces that carry the label are affected.

When the label is removed from the namespace, the webhook no longer selects the namespace. Pods created after that no longer get the Secret, and the Deployment update succeeds.

### Cause 2: Mesh sidecar injection keeps a deleted registry Secret in the Pod template

Mesh sidecar injection can add `global-registry-auth` to a Pod's `imagePullSecrets`. After an ACP upgrade removes that Secret, the ServiceMesh configuration can continue to request it. The kubelet then emits repeated `FailedToRetrieveImagePullSecret` warnings even though the application image is already present and the application continues to run. This cause applies when the affected Pods have an `istio-proxy` sidecar and the reference comes from the Mesh configuration, rather than from the Deployment or ServiceAccount.

## Resolution

### Cause 1: a namespace label enables a mutating webhook that injects the pull Secret

1. Confirm the cause with the Diagnostic Steps: only the Pod carries the Secret name, and the namespace has an injection label that a mutating webhook selects.

2. Remove the injection label from the namespace.

   > **Warning:** Only when the Diagnostic Steps show that this label selects the webhook that adds the Secret. Impact: the agent is no longer injected into Pods created in this namespace from now on, so the monitoring or tracing that agent provides stops for those Pods as they are replaced. Pods that are already running are not changed. Rollback: put the label back with `kubectl label namespace <namespace> <label-key>=<label-value>`. New Pods then get the agent and the Secret reference again.

   ```bash
   kubectl get namespace <namespace> --show-labels
   kubectl label namespace <namespace> <label-key>-
   ```

   `<label-key>` is the injection label found in the Diagnostic Steps, for example `<agent>-injection`. The trailing `-` removes the label.

3. Run the pipeline again, or restart the Deployment so that new Pods are created without the injection:

   ```bash
   kubectl -n <namespace> rollout restart deploy/<deploy>
   kubectl -n <namespace> rollout status deploy/<deploy>
   ```

4. Check that the new Pods no longer reference the Secret:

   ```bash
   kubectl -n <namespace> get pod -l <workload-selector> \
     -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.spec.imagePullSecrets}{"\n"}{end}'
   ```

   Expected: the Secret name no longer appears, or only the Secrets that the Deployment or its ServiceAccount declare appear.

If the agent has to stay enabled in this namespace, do not remove the label. Ask the owner of the agent to provide the pull Secret it injects in that namespace, with valid credentials for the registry that holds the agent image.

### Cause 2: Mesh sidecar injection keeps a deleted registry Secret in the Pod template

1. Confirm the cause with the Diagnostic Steps: the Pod has an `istio-proxy` container, references `global-registry-auth`, the Secret is absent from the workload namespace, and the ServiceMesh overlay still contains `spec.values.global.imagePullSecrets`.
2. Back up the ServiceMesh resource and edit the ServiceMesh resource that represents the affected business cluster. In its existing `IstioOperator` overlay `patches`, add an entry containing only the path below; do not add `value: []`:

   > **Warning:** Editing the ServiceMesh resource changes sidecar injection for the represented business cluster. Do this only when the Diagnostic Steps confirm that the missing `global-registry-auth` reference is injected by this overlay. Save the backup before editing. Rollback: restore the backed-up ServiceMesh resource.

   ```bash
   kubectl get servicemesh -A
   kubectl get servicemesh <service-mesh-name> -n <namespace> -o yaml > /tmp/<service-mesh-name>.before.yaml
   kubectl edit servicemesh <service-mesh-name> -n <namespace>
   ```

   Add this patch under the existing `IstioOperator` overlay:

   ```yaml
   - path: spec.values.global.imagePullSecrets
   ```

3. Confirm that the generated `IstioOperator` no longer contains `spec.values.global.imagePullSecrets` and still contains the intended `imagePullPolicy`, if configured:

   ```bash
   kubectl get istiooperator -n <istio-system-namespace> -o yaml | grep -A5 imagePullSecrets
   kubectl get istiooperator -n <istio-system-namespace> -o yaml | grep -A2 imagePullPolicy
   ```

4. Restart each affected workload so that new Pods are created without the stale reference:

   > **Warning:** Restarting a Deployment replaces its Pods and can interrupt a single-replica application. Do this only after the ServiceMesh configuration no longer injects the reference. Rollback: restore the workload from its exported manifest and undo the ServiceMesh change.

   ```bash
   kubectl -n <namespace> get deploy <deployment-name> -o yaml > /tmp/<deployment-name>.before.yaml
   kubectl -n <namespace> rollout restart deployment <deployment-name>
   kubectl -n <namespace> rollout status deployment <deployment-name>
   ```

   Restarting only an existing sidecar Pod does not remove the event if the Deployment continues to create Pods with the stale reference.

## Diagnostic Steps

1. Compare the three places a pull Secret can come from:

   ```bash
   kubectl -n <namespace> get deploy <deploy> -o jsonpath='{.spec.template.spec.serviceAccountName}{" "}{.spec.template.spec.imagePullSecrets}{"\n"}'
   kubectl -n <namespace> get sa <service-account> -o jsonpath='{.imagePullSecrets}{"\n"}'
   kubectl -n <namespace> get pod <pod-name> -o jsonpath='{.spec.imagePullSecrets}{"\n"}'
   ```

   An empty `serviceAccountName` means the `default` ServiceAccount. Expected for this cause: the Secret name appears only in the Pod output.

   Look-alikes:
   - The name is in the Deployment template: the manifest itself references it, for example after YAML was copied from another environment. Fix the template.
   - The name is in the ServiceAccount: Kubernetes copied it from the ServiceAccount when the Pod was created. Fix the ServiceAccount.
   - The name is `global-registry-auth`: continue with step 5 to distinguish Mesh injection from a registry authentication problem.

2. Compare the labels of the affected namespace with a namespace whose Pods are not affected:

   ```bash
   kubectl get namespace <namespace> --show-labels
   kubectl get namespace <healthy-namespace> --show-labels
   ```

   Expected for this cause: the affected namespace has an extra label such as `<agent>-injection: enabled`.

3. List the mutating webhooks and the namespace labels they select:

   ```bash
   kubectl get mutatingwebhookconfiguration \
     -o custom-columns='NAME:.metadata.name,SELECTOR:.webhooks[*].namespaceSelector'
   ```

   Expected: one webhook's `namespaceSelector` matches the label found in step 2. That webhook adds the Secret.

4. Check that no Pod outside the labeled namespaces references the Secret:

   ```bash
   kubectl get pod -A -o jsonpath='{range .items[*]}{.metadata.namespace}{"/"}{.metadata.name}{" "}{.spec.imagePullSecrets[*].name}{"\n"}{end}' | grep '<secret-name>'
   ```

   Expected: only Pods in namespaces that carry the injection label are listed.

5. For `global-registry-auth`, check the Mesh sidecar and the ServiceMesh-generated operator configuration:

   ```bash
   kubectl -n <namespace> get secret global-registry-auth
   kubectl -n <namespace> get pod <pod-name> -o jsonpath='{.spec.imagePullSecrets[*].name}{"\n"}{.spec.containers[*].name}{"\n"}'
   kubectl get servicemesh -A
   kubectl get istiooperator -n <istio-system-namespace> -o yaml | grep -A5 imagePullSecrets
   ```

   Expected for Cause 2: the Secret lookup returns `NotFound`, the Pod lists `global-registry-auth` and `istio-proxy`, and the generated IstioOperator still lists the stale image pull Secret. If the Deployment or ServiceAccount declares the name, use the corresponding cause instead.
