---
kind:
  - Troubleshooting
products:
  - Alauda Service Mesh
ProductsVersion:
  - 3.18.x
---

# Service Mesh upgrade stays Deploying with no new istiod revision because a leftover IstioUpdatePlan blocks it on ACP

## Issue

After the platform is upgraded to ACP 3.18 (for example from 3.14), the service mesh is upgraded with it, but the mesh stays in the **Deploying** state in the console and never returns to **Running**.

An upgrade of the mesh to a new Istio version first brings up a new control-plane revision (a new `istiod-<new-revision>` Deployment, for example `istiod-1-22`) next to the old one, and only then moves the data plane. In this failure the new revision never appears:

- `istio-system` still has only the old control plane, for example `istiod-1-18` and `istio-operator-118`. No `istiod-1-22` or `istio-operator-122` Deployment exists.
- The `istio-operator` log only reconciles the existing control plane and gateways. It prints lines such as `✓ Istiod installed`, `✓ Egress gateways installed`, and `The following objects differ between generated manifest and cache` followed by server-side apply updates of a gateway's Deployment, HorizontalPodAutoscaler, Role, RoleBinding and ServiceAccount. These lines are normal reconcile output and are not the error.
- The `ServiceMesh` resource shows `phase: Deployed` but `state: Provisioning` and `synthesisPhase: Provisioning`. Its status lists the old Istio version as active (for example `1.18.2+<build>`) and the new one as available (for example `1.22.4+<build>`), with `istioUpgradable: false` and `upgradable: false`.

## Root Cause

### Cause 1: an existing IstioUpdatePlan keeps the control-plane upgrade from starting

An `IstioUpdatePlan` object (`istioupdateplans.asm.alauda.io`) in `cpaas-system` describes the Istio version change of the mesh: its spec records the current version (`version.current`, the old Istio build) and the target (`upgradeTo`, the new Istio build). When such a plan is already present for the old-to-new upgrade, the control-plane upgrade does not proceed: no IstioOperator and no `istiod` Deployment are created for the new revision, so the mesh stays in `Provisioning` and the console keeps showing **Deploying**.

Removing that plan (after backing it up) lets the upgrade continue: the new `istio-operator-<new-revision>`, `istiod-<new-revision>` and ingress gateway Pods are created and the mesh becomes **Running**. The exact reason the existing plan blocks the upgrade is not documented; no product change is needed to recover.

The data plane (sidecars, ingress and egress gateways) is not moved by this step. It still runs on the old revision until it is rolled out as described in the Service Mesh upgrade documentation.

## Resolution

### Cause 1: an existing IstioUpdatePlan keeps the control-plane upgrade from starting

1. Confirm the signature with the Diagnostic Steps: only the old `istiod` revision exists, the `ServiceMesh` is in `Provisioning`, and an `IstioUpdatePlan` from the old to the new Istio version exists in `cpaas-system`.

2. Back up the plan:

   ```bash
   kubectl get istioupdateplans.asm.alauda.io -n cpaas-system
   kubectl get istioupdateplans.asm.alauda.io -n cpaas-system <plan-name> -o yaml > <plan-name>.yaml
   ```

3. Delete the plan.

   > **Warning:** Impact: removes the pending Istio upgrade plan object of the mesh. Precondition: only when the signature in step 1 is confirmed (old `istiod` only, `ServiceMesh` `state: Provisioning`, and this plan has the old version as `current` and the new version as `upgradeTo`), and the backup from step 2 exists. Rollback: remove `metadata.resourceVersion`, `metadata.uid` and `metadata.creationTimestamp` from the backup and run `kubectl create -f <plan-name>.yaml`.

   ```bash
   kubectl delete istioupdateplans.asm.alauda.io -n cpaas-system <plan-name>
   ```

4. Watch the control plane of the new revision come up, and check the mesh status:

   ```bash
   kubectl -n istio-system get pods -w | grep -E 'istio-operator|istiod|ingressgateway'
   kubectl get servicemesh -A -o yaml | grep -E 'state:|synthesisPhase:|istioUpgradable:|upgradable:'
   ```

   Expected: `istio-operator-<new-revision>` (for example `istio-operator-122`), `istiod-<new-revision>` (for example `istiod-1-22`) and `istio-ingressgateway` Pods reach `Running`, and the mesh shows **Running** in the console.

5. Upgrade the Istio data plane as described in the Service Mesh upgrade documentation. The rollout command is run through `asm-controller`:

   > **Warning:** Impact: the rollout restarts workloads that carry a sidecar, and the ingress and egress gateways, so that they move to the new revision; connections through each restarted Pod drop while it is replaced. Precondition: only after the new `istiod-<new-revision>` is `Running` (step 4). Run it in a maintenance window. Rollback: the command has no undo; follow the rollback guidance of the Service Mesh upgrade documentation.

   ```bash
   kubectl -n cpaas-system exec -it deploy/asm-controller -- /app/asm-controller bfg rollout
   ```

   The command asks for confirmation. Add `--no-prompt` to skip the prompt.

## Diagnostic Steps

1. List the control-plane Deployments:

   ```bash
   kubectl -n istio-system get deploy | grep -E 'istiod|istio-operator'
   ```

   Only the old revision (for example `istiod-1-18` and `istio-operator-118`) during an upgrade to a newer Istio matches this article. If `istiod-<new-revision>` already exists, the control plane has moved and the problem is elsewhere.

2. Read the mesh status:

   ```bash
   kubectl get servicemesh -A -o yaml | grep -E 'phase:|state:|synthesisPhase:|version:|istioUpgradable:|upgradable:'
   ```

   Expected for this cause: `phase: Deployed`, `state: Provisioning`, `synthesisPhase: Provisioning`, the old Istio version active, the new one available, and `istioUpgradable: false`.

3. List the IstioOperator objects and their revisions:

   ```bash
   kubectl get istiooperator -A -o custom-columns='NS:.metadata.namespace,NAME:.metadata.name,REV:.spec.revision'
   ```

   Only the old revision (for example `1-18`) and the gateway operators confirm that no new control plane was requested.

4. Read the upgrade plan:

   ```bash
   kubectl get istioupdateplans.asm.alauda.io -n cpaas-system -o yaml | grep -E 'name:|current:|upgradeTo:'
   ```

   A plan whose `current` is the old Istio build and whose `upgradeTo` is the new one confirms Cause 1.

5. Rule out look-alikes. If the mesh upgrade reports `bundles outdated` or another operator catalog error, the problem is in the operator catalog, not in the upgrade plan; see Cause 5 of [ACP upgrade stuck on an operator, OLM catalog, or operator-managed component](ACP_upgrade_stuck_on_an_operator_OLM_catalog_or_operator-managed_component.md).
