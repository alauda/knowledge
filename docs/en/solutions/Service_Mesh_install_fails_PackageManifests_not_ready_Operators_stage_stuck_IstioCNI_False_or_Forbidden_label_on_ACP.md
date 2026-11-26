---
kind:
  - Troubleshooting
products:
  - Alauda Service Mesh
ProductsVersion:
  - "4.0"
  - "4.1"
  - "4.2"
  - "4.3"
---

# Service Mesh install fails: PackageManifests not ready, Operators stage stuck, IstioCNI False, or Forbidden label on ACP

## Issue

Creating a service mesh, or deploying its Istio gateway, fails before the data plane is usable:

- The create is denied with `admission webhook "mservicemesh.alauda.io" denied the request: olm PackageManifests not ready`.
- A gateway deploy records `module asm ApprovePlanError` with the same `olm PackageManifests not ready` text and stays in deploying. An upgrade reports `bundles outdated`.
- The mesh deployment sits on the **Operators** stage and never finishes.
- On Service Mesh v2 the `IstioCNI` object stays `False`, with `ReconcileError`, `no matches for kind "NetworkAttachmentDefinition" in version "k8s.cni.cncf.io/v1"`, and `istio-cni-node DaemonSet not found`.
- Publishing the v1 operator looks wrong because OperatorHub has no `asm-operator` card.
- A deploy step that labels the namespace, `kubectl label namespace istio-system istio-discovery=enabled`, fails with `Error from server (Forbidden)` from `default-namespace.auth.cpaas.io`.
- An ASM v1 deploy fails because the OTel component keeps exiting while it loads its configuration.

The OLM Deployments of the platform catalog (`catalog-operator`, `packageserver`, `olm-operator`, `olm-registry-system`) run in `cpaas-system`. Run `Istio` and `IstioCNI` commands on the business cluster that receives the mesh. A mesh **upgrade** that stays Deploying with no new `istiod` revision is covered in [Service Mesh upgrade stays Deploying with no new istiod revision because a leftover IstioUpdatePlan blocks it on ACP](Service_Mesh_upgrade_stays_Deploying_with_no_new_istiod_revision_because_a_leftover_IstioUpdatePlan_blocks_it_on_ACP.md).

## Root Cause

### Cause 1: OLM has not produced a usable PackageManifest view

The mesh admission webhook, or the gateway module, checks the OLM `PackageManifest` objects of the mesh operators and fails with `olm PackageManifests not ready` when OLM does not serve a usable view of them. Restarting `catalog-operator`, `packageserver`, `olm-operator`, and `olm-registry-system` on the cluster that reported the error refreshes that view and unblocks the deploy. An ASM upgrade that reports only `bundles outdated` recovers with the same restart. A restart does not publish a package that was never uploaded; if the mesh operators are missing from the manifest list, see Cause 2.

### Cause 2: operator packages that the mesh needs are not published

The deployment stays on the **Operators** stage because operator packages that the mesh deploy installs are not published on the platform, for example the Flagger operator and the Alauda Build of Jaeger operator. All required mesh plugin packages have to be present before deployment. The same `olm PackageManifests not ready` denial also appears when the Service Mesh v1 operator package itself was never uploaded to the cluster that receives the mesh (for example `asm-operator.alpha.amd64.v4.2.3.tgz` on 4.2.3), including a workload cluster where OpenTelemetry had been installed by hand.

### Cause 3: `servicemesh-operator` did not coordinate the Istio CNI install

`IstioCNI` (`sailoperator.io/v1`, name `default`) stays `False`. Its conditions include `type: Reconciled`, `reason: ReconcileError`, `status: "False"`, with a message that Helm chart `cni` failed while building objects (`no matches for kind "NetworkAttachmentDefinition" in version "k8s.cni.cncf.io/v1"`, `ensure CRDs are installed first`), and a second condition `istio-cni-node DaemonSet not found` (`reason: DaemonSetNotReady`). This happens on Mesh v2 (for example 4.3.2, including arm clusters, with `spec.namespace: istio-cni`, `spec.version: v1.28.6`, `spec.values.cni.cniConfDir: /etc/cni/multus/net.d`).

Although the message names the Multus `NetworkAttachmentDefinition` CRD, when that CRD and the Multus Pods are present, the failure is `servicemesh-operator` not coordinating the CNI install. Restarting the operator Pod and recreating `IstioCNI` clears `ReconcileError`. When the CRD or Multus is really missing, they have to be installed first; restarting the operator does not create them.

### Cause 4: no `asm-operator` card in OperatorHub is expected

On 4.3.0, publishing the Service Mesh v1 operator creates package information at the package publishing location, and OperatorHub shows no card named `asm-operator`. There is no card to wait for. A running `asm-operator` Pod in `istio-system` on a ServiceMesh install is a workload, not that card.

### Cause 5: labeling an empty leftover `istio-system` namespace is denied

The mesh deploy runs `kubectl label namespace istio-system istio-discovery=enabled`, and the update is intercepted by the platform permission check `default-namespace.auth.cpaas.io` with `Error from server (Forbidden)`: the user has no permission to update namespace `istio-system`. The namespace is an empty leftover (`kubectl get all -n istio-system` returns `No resources found in istio-system namespace`). Deleting that empty namespace from the platform web console and running the deploy again resolves it.

### Cause 6: the ASM v1 OTel component exits on leftover OpenTelemetry v2 CRDs

ASM v1 installs its own OTel component. When CRDs of another OpenTelemetry Operator are left on the cluster, typically those of the Alauda Build of OpenTelemetry v2 that is used with Mesh v2 (`instrumentations.opentelemetry.io`, `opentelemetrycollectors.opentelemetry.io`, `opampbridges.opentelemetry.io`, `targetallocators.opentelemetry.io`), the component finds a configuration that does not match its version and exits while loading it. Deleting the leftover OpenTelemetry v2 CRDs lets the ASM v1 deploy finish.

## Resolution

### Cause 1: OLM has not produced a usable PackageManifest view

1. Confirm the mesh operator packages exist, so that a restart is the right step (otherwise go to Cause 2):

   ```bash
   kubectl get packagemanifest -n cpaas-system | grep -Ei 'flagger|jaeger|asm|istio|servicemesh'
   ```

2. Restart OLM on the cluster that reported the error (global for an admission denial of the ServiceMesh create; the business cluster when its gateway module reports `ApprovePlanError`).

   > **Warning:** Operator installs and catalog resolution pause until the four Deployments are Ready again; in-flight InstallPlans wait. Precondition: the error is `olm PackageManifests not ready` or `module asm ApprovePlanError`, or the upgrade text is `bundles outdated`. Rollback: none needed; no Deployment spec is edited. If the error remains after the new Pods are Ready, check Cause 2 instead of restarting again.

   ```bash
   kubectl -n cpaas-system rollout restart deployment/catalog-operator deployment/packageserver deployment/olm-operator deployment/olm-registry-system
   kubectl -n cpaas-system rollout status deployment/catalog-operator
   kubectl -n cpaas-system rollout status deployment/olm-operator
   kubectl -n cpaas-system rollout status deployment/packageserver
   ```

3. Retry the gateway deploy or the mesh upgrade. If `bundles outdated` remains, collect the `catalog-operator` log before another restart.

### Cause 2: operator packages that the mesh needs are not published

1. List what is published:

   ```bash
   kubectl get packagemanifest -n cpaas-system | grep -Ei 'flagger|jaeger|asm|istio|servicemesh'
   kubectl get csv -A | grep -Ei 'flagger|jaeger|asm|istio|servicemesh'
   ```

2. Publish the missing operator packages (for example the Flagger operator, the Alauda Build of Jaeger operator, or the Service Mesh v1 operator package of the platform version) to the cluster that receives the mesh, using the same package publishing path as for other operators.
3. When they show up as `PackageManifest` objects, start the mesh deployment again from the platform web console. It leaves the **Operators** stage. If it then fails with `olm PackageManifests not ready` although the manifests exist, use Cause 1.

### Cause 3: `servicemesh-operator` did not coordinate the Istio CNI install

1. Check the NAD CRD, Multus, and the `IstioCNI` conditions:

   ```bash
   kubectl get crd networkattachmentdefinitions.k8s.cni.cncf.io
   kubectl get pods -A | grep -Ei 'multus|istio-cni|servicemesh-operator'
   kubectl get istiocni default -o jsonpath='{range .status.conditions[*]}{.type}{" "}{.status}{" "}{.reason}{"\n"}{end}'
   ```

   If the CRD or the Multus Pods are missing, install Multus first; the steps below do not create them.

2. Restart the operator Pod.

   > **Warning:** Mesh reconciliation stops until the new `servicemesh-operator` Pod is Ready; new `Istio` and `IstioCNI` changes wait. Precondition: `IstioCNI` is `False` with `ReconcileError`, and the CRD and Multus Pods are present. Rollback: none needed; the Deployment recreates the Pod from the same template.

   ```bash
   kubectl delete pod -n <operator-namespace> <servicemesh-operator-pod>
   kubectl get istiocni default -o yaml
   ```

3. If `Reconciled` is still `False` after the new operator Pod is Ready, recreate `IstioCNI` from a backup.

   > **Warning:** Deleting `IstioCNI` drops the mesh CNI reconcile and can remove `istio-cni-node`, so new Pods may not get the mesh network setup until the object is applied again. Precondition: the operator Pod was restarted and `IstioCNI` is still `False`; this is the v2 `sailoperator.io/v1` resource. Take the backup first and use a maintenance window. Rollback: `kubectl apply -f /tmp/istiocni-default.bak.yaml`.

   ```bash
   kubectl get istiocni default -o yaml > /tmp/istiocni-default.bak.yaml
   kubectl delete istiocni default
   kubectl apply -f /tmp/istiocni-default.bak.yaml
   ```

   Remove `metadata.resourceVersion`, `metadata.uid`, and `status` from the backup before applying it if the API rejects it.

4. `Reconciled` becomes `True` and `istio-cni-node` appears. Istio CNI is optional for ASM v1; an ASM v1 install with no `istio-cni-node` DaemonSet is not a failure by itself.

### Cause 4: no `asm-operator` card in OperatorHub is expected

Confirm the package information exists, then stop:

```bash
kubectl get artifact,artifactversion -A | grep -i asm
kubectl get packagemanifest -A | grep -i asm
```

The missing OperatorHub card is not a failed publish.

### Cause 5: labeling an empty leftover `istio-system` namespace is denied

1. Confirm the denial names `default-namespace.auth.cpaas.io` and `istio-system`, and check that the namespace really holds nothing. `kubectl get all` does not list every kind:

   ```bash
   kubectl get all -n istio-system
   kubectl get secret,configmap,serviceaccount -n istio-system
   kubectl get istio,istiorevision,istiocni -A
   ```

2. Delete the empty namespace from the platform web console, then continue the mesh deployment.

   > **Warning:** Deleting `istio-system` removes every object in it; if a mesh control plane still lives there, injection and the mesh stop. Precondition: the lists above show nothing the mesh still uses, and no `Istio` resource targets this namespace. Rollback: none for objects that were inside; an empty namespace is created again by the deploy.

3. If the label is denied again, capture the full denial and the identity in use (`kubectl auth whoami`) before changing any permission.

### Cause 6: the ASM v1 OTel component exits on leftover OpenTelemetry v2 CRDs

1. Confirm the OTel log stops at configuration load, and list OpenTelemetry CRDs and operators:

   ```bash
   kubectl get pods -A | grep -i -E 'otel|opentelemetry'
   kubectl logs -n <otel-namespace> <otel-pod> --previous --tail=100
   kubectl get crd | grep opentelemetry.io
   kubectl get csv -A | grep -i opentelemetry
   kubectl get opentelemetrycollector,instrumentation -A
   ```

2. If an OpenTelemetry v2 operator CSV is still installed, uninstall that operator first; otherwise it installs the CRDs again. Back up each v2 CRD and its custom resources:

   ```bash
   kubectl get crd <crd-name> -o yaml > /tmp/<crd-name>.bak.yaml
   kubectl get <crd-name> -A -o yaml > /tmp/<crd-name>-objects.bak.yaml
   ```

3. Delete the leftover v2 CRDs.

   > **Warning:** Deleting a CRD deletes every custom resource of that kind on the whole cluster, for example all `OpenTelemetryCollector` or `Instrumentation` objects. Precondition: the ASM v1 OTel component exits at configuration load, the CRDs come from the OpenTelemetry v2 operator and not from ASM v1, nothing on the cluster still uses OpenTelemetry v2, and both backups exist. Rollback: `kubectl apply -f /tmp/<crd-name>.bak.yaml`, then `kubectl apply -f /tmp/<crd-name>-objects.bak.yaml`.

   ```bash
   kubectl delete crd <crd-name>
   ```

4. Run the ASM v1 deployment again. Its own OTel component is installed and stays Running.

## Diagnostic Steps

1. Read the OLM, mesh, and CNI state:

   ```bash
   kubectl get packagemanifest -n cpaas-system
   kubectl -n cpaas-system get deploy | grep -E 'catalog-operator|packageserver|olm-operator|olm-registry'
   kubectl get csv -A
   kubectl get subscription,installplan -A
   kubectl get istio,istiocni -A
   kubectl api-resources | grep -Ei 'istio|servicemesh'
   kubectl -n cpaas-system logs deploy/catalog-operator --tail=200
   ```

   Mesh v2 uses `istio` and `istiocni` (`sailoperator.io/v1`); the ServiceMesh install path uses `servicemesh` (`asm.alauda.io/v1alpha1`). A missing CRD makes that one `get` fail.

2. Match the text:

   | What you see | Cause |
   | --- | --- |
   | `olm PackageManifests not ready`, `module asm ApprovePlanError`, or `bundles outdated`, mesh packages present | Cause 1 |
   | Deploy stuck on **Operators**, or the denial while a required operator package is missing from `PackageManifest` | Cause 2 |
   | `IstioCNI` `ReconcileError` with `NetworkAttachmentDefinition` or `istio-cni-node DaemonSet not found`, CRD and Multus present | Cause 3 |
   | No `asm-operator` card in OperatorHub, package information exists | Cause 4 |
   | `Error from server (Forbidden)` from `default-namespace.auth.cpaas.io` labeling an empty `istio-system` | Cause 5 |
   | ASM v1 OTel Pod exits at configuration load, OpenTelemetry v2 CRDs present | Cause 6 |
