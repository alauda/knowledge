---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "3.18"
  - "4.0"
  - "4.1"
  - "4.2"
  - "4.3"
---

# OperatorHub shows no selectable version: ArtifactVersion not offered, present false, or repository mismatch on ACP

## Issue

The operator package is on the platform, but on one cluster OperatorHub does not offer it:

- After a cross-cluster sync from `global`, operator cards (for example Redis and PostgreSQL) disappear from the target cluster's OperatorHub.
- On a region cluster, many installed operators are no longer on the OperatorHub page while `global` shows them; the browser developer tools show `icon?resourceVersion=...` requests answering `404`, and the `全部` (All) filter lists only community entries in the `未上架` (not listed) state.
- The operator page has no version to choose: Envoy Gateway after a cross-cluster sync, DevOps v3 after installation, `redis-operator` when installing from App Market Management → OperatorHub.
- The operator was uploaded to a business cluster, `artifact` exists, and the platform UI does not show the operator. On 4.1.2, distributed storage cannot be deployed (clicking install does nothing), and `kubectl get artifactversion -A | grep storage` shows `operatorhub-acp-storage-operator.v4.1.4` as `Deleted` / `Success`.
- A new operator version was pushed with `violet` and does not appear, and `kubectl get packagemanifest` still shows only the old `currentCSV`.
- A cluster plugin fails because its operator's PackageManifest is missing, for example `PackageManifest "cpaas-logging/clickhouse-operator" not exists.`

In all of these the package reached the cluster (`artifact` exists). A CSV appears only after the operator is subscribed and installed, so a missing CSV right after a push is not itself a failure.

The OLM components run in `cpaas-system`. `olm-registry-platform`, `olm-registry-system`, and `olm-registry-custom` serve the `platform`, `system`, and `custom` CatalogSources over gRPC, and `packageserver` serves the `packagemanifests` index that the web UI shows as OperatorHub. If `packageserver` has no data for a package, the card disappears even when `artifact` and `artifactversion` look healthy.

Related articles:

- "violet push succeeds but the plugin is not published: Artifact, ModuleConfig, or chart missing on ACP" covers a push that never produced `artifact` / `artifactversion`.
- "violet push fails to parse a package, or a new operator version is skipped or missing on ACP" covers `artifactversion ... already exist, skip it` and ArtifactVersions in `Failed`.
- "No Kafka in Data Services, or Alauda Build of Kafka 2 unpublished or failing to deploy on ACP" covers the Kafka 2.x operator that stays not listed because its artifact lacks the `operatorhub-` prefix.
- "Plugin install or uninstall stuck, or Marketplace and OperatorHub empty: sentry OOMKilled or cluster-transformer errors" covers an empty OperatorHub on `global` with the `install-operators` resync error.

## Root Cause

### Cause 1: artifact exists but no version is offered, availableArtifactVersion stays 0

`kubectl get artifact` shows the package with `status.synced: true` and `availableArtifactVersion: 0`, or the `artifact` exists with no matching `artifactversion`, and the install page offers no version. The Artifact `repository` matches the bundle that was pushed.

- Envoy Gateway: the Artifact `envoy-gateway-operator` (`type: bundle`, repository `acp/envoyproxy/envoy-gateway-operator-bundle`) has `synced: true` and `availableArtifactVersion: 0`. `kubectl get artifactversion -A` lists `envoy-gateway-operator.v1.5.0-build.<build>` as `Present` / `Success` but with empty NAME and VERSION columns, while every other ArtifactVersion has both filled; the version information was never generated from it. This is a known issue, fixed in 4.1.4, 4.2.0, and later.
- DevOps v3: after installation, `artifact` exists for every operator, while `operatorhub-jenkins-operator`, `operatorhub-tektoncd-operator`, `operatorhub-gitlab-ce-operator`, `operatorhub-harbor-ce-operator`, `operatorhub-sonarqube-ce-operator`, and `operatorhub-nexus-ce-operator` have no `artifactversion`.
- `redis-operator`: no version can be selected on the install page.

In each case the catalog components did not generate the version from the bundle; restarting them (and, where that is not enough, synchronizing the package again) makes the versions selectable.

### Cause 2: ArtifactVersion has present: false

`artifact` and `artifactversion` both exist for the operator, restarting the OLM catalog Pods does not help, and the ArtifactVersion YAML shows `spec.present: false` with `status.phase: Deleted` and `reason: Success`, even though its label `cpaas.io/present` still says `"true"`. The platform does not show an operator whose ArtifactVersion is not marked present.

On ACP 4.1.2 this is a known bug: after a package is uploaded, its status is recorded incorrectly, so an uploaded operator shows `Deleted`. For example, `operatorhub-acp-storage-operator.v4.1.4` (owner Artifact `operatorhub-acp-storage-operator`) then blocks the distributed storage deployment.

### Cause 3: availableArtifactVersion stays 0 because the artifact repository does not match the pushed bundle

A new version was pushed, the Artifact shows `availableArtifactVersion: 0` with `synced: true`, and `spec.repository` of the Artifact is not the repository that the new bundle was pushed to, so no ArtifactVersion matches:

- OpenTelemetry: the bundle was renamed from `otel-operator-bundle` to `opentelemetry-operator-bundle`. The Artifact `operatorhub-opentelemetry-operator` still has `repository: asm/otel-operator-bundle` (annotation `static-version: v4.0.6`), while the new bundle `v4.0.15` is stored under `asm/opentelemetry-operator-bundle`. An older `violet` does not update the repository value of an existing Artifact. Deleting the ArtifactVersion and pushing again with the same `violet` does not help.
- connectors-operator: after the `v1.14` push, `kubectl get packagemanifest -n cpaas-system connectors-operator -o yaml` shows catalog `platform` with `currentCSV: connectors-operator.v1.12.0` only, and the `repository` of `operatorhub-connectors-operator` is not `alauda-connectors/connectors-operator-bundle`.

### Cause 4: DevOps Tool Operator is not an OperatorHub entry

The DevOps Tool Operator package can exist without a CSV and is not displayed as a selectable package in OperatorHub. A successful package push therefore does not imply that a CSV or an OperatorHub card will be created for this package. The package and its managed instance are upgraded from the Operator page instead.

## Resolution

### Cause 1: artifact exists but no version is offered, availableArtifactVersion stays 0

1. Read the Artifact and its ArtifactVersions on the affected cluster:

   ```bash
   kubectl get artifact -A | grep -i <package>
   kubectl -n cpaas-system get artifact <artifact-name> -o yaml | grep -n -E 'availableArtifactVersion|synced|repository'
   kubectl get artifactversion -A | grep -i <package>
   ```

   `availableArtifactVersion: 0`, or no ArtifactVersion at all, with a `repository` that matches the pushed bundle, is this cause. A `repository` that differs is Cause 3.

2. Restart the catalog components.

   > **Warning:** Restarting `olm-registry-platform` (and `olm-operator`) makes the `platform` catalog unavailable and pauses CSV processing until the new Pods are Ready; installs in that window wait. Only when the Artifact exists and either reports `availableArtifactVersion: 0` or has no ArtifactVersion, and no version can be selected. Rollback: none needed; the Deployments recreate the Pods.

   ```bash
   kubectl -n cpaas-system rollout restart deploy/olm-registry-platform
   kubectl -n cpaas-system rollout status deploy/olm-registry-platform
   kubectl -n cpaas-system rollout restart deploy/olm-operator
   kubectl -n cpaas-system rollout status deploy/olm-operator
   kubectl -n cpaas-system get artifact <artifact-name> -o jsonpath='{.status.availableArtifactVersion}{"\n"}'
   ```

3. If the version is still not selectable, synchronize the package again from a cluster where it works (Published Packages → the package → cross-cluster sync → the version and this cluster). For the Envoy Gateway defect, upgrading to 4.1.4, 4.2.0, or later is the permanent fix.

### Cause 2: ArtifactVersion has present: false

1. Read and save the ArtifactVersion:

   ```bash
   kubectl get artifactversion -A | grep -i <package>
   kubectl -n <namespace> get artifactversion <artifactversion-name> -o yaml | grep -n -E 'present|phase'
   kubectl -n <namespace> get artifactversion <artifactversion-name> -o yaml > "$HOME/<artifactversion-name>.before.yaml"
   ```

2. Set `spec.present` to `true`.

   > **Warning:** Marking the ArtifactVersion present makes the platform offer that operator version for installation; if the bundle it points to is not really in the registry, installs of it fail. Only when `artifact` and `artifactversion` exist for an operator that you pushed to this cluster, the UI does not show it, and the ArtifactVersion shows `spec.present: false` with `phase: Deleted`. Rollback: `kubectl apply -f "$HOME/<artifactversion-name>.before.yaml"`, or set the field back to `false`.

   ```bash
   kubectl -n <namespace> patch artifactversion <artifactversion-name> --type=merge -p '{"spec":{"present":true}}'
   ```

   The operator then appears in the platform UI.

3. On ACP 4.1.2, where the known status bug can leave several uploaded ArtifactVersions with `spec.present: false`, list them, review the list, back them up, and patch them together. The same Warning applies to every object in the list; a version that was deleted on purpose comes back as offered.

   ```bash
   kubectl get artifactversion -n cpaas-system -o go-template --template='{{range .items}}{{if eq .spec.present false}}{{.metadata.name}}{{"\n"}}{{end}}{{end}}'
   kubectl get artifactversion -n cpaas-system -o yaml > "$HOME/artifactversion-present.before.yaml"
   kubectl get artifactversion -n cpaas-system -o go-template \
     --template='{{range .items}}{{if eq .spec.present false}}{{.metadata.name}}{{"\n"}}{{end}}{{end}}' \
     | xargs -r -I{} kubectl patch artifactversion {} -n cpaas-system --type=merge -p '{"spec":{"present":true}}'
   ```

### Cause 3: availableArtifactVersion stays 0 because the artifact repository does not match the pushed bundle

1. Compare the Artifact repository with what the push stored (the bundle image path in the `violet push` output):

   ```bash
   kubectl -n cpaas-system get artifact <artifact-name> -o yaml | grep -n -E 'repository|availableArtifactVersion|synced|static-version'
   kubectl -n cpaas-system get artifactversion | grep <package>
   violet version
   ```

2. Push again with the `violet` that matches the platform (newer than the one used), which updates the repository value:

   ```bash
   violet push <operator-package>.tgz --platform-address <platform-access-address> --platform-username <platform-admin-name> --platform-password '<platform-admin-password>' --clusters <cluster-name>
   ```

3. If the repository is still wrong, correct it by hand, remove the stale ArtifactVersion of the new version, and push again.

   > **Warning:** The Artifact `repository` decides where OLM looks for this operator's bundles; a wrong value hides every version of the operator. Deleting the ArtifactVersion removes that version until the push recreates it. Only when `availableArtifactVersion` is `0` for a version you pushed and `spec.repository` does not match the bundle repository of that push. Export both objects first. Rollback: `kubectl apply -f` the exports.

   ```bash
   kubectl -n cpaas-system get artifact <artifact-name> -o yaml > "$HOME/<artifact-name>.before.yaml"
   kubectl -n cpaas-system get artifactversion <artifact-name>.<version> -o yaml > "$HOME/<artifact-name>.<version>.before.yaml"
   kubectl -n cpaas-system patch artifact <artifact-name> --type=merge -p '{"spec":{"repository":"<bundle-repository>"}}'
   kubectl -n cpaas-system delete artifactversion <artifact-name>.<version>
   ```

   If the patch is rejected because `repository` is not under `spec` in your version, edit the field where the export shows it (`kubectl -n cpaas-system edit artifact <artifact-name>`). For connectors-operator the value is `alauda-connectors/connectors-operator-bundle`; after the push, `v1.14.0` appears next to the older versions on channel `alpha`.

4. Check the result:

   ```bash
   kubectl -n cpaas-system get artifactversion | grep <package>
   kubectl get packagemanifest -n cpaas-system <package> -o jsonpath='{range .status.channels[*]}{.name}{" -> "}{.currentCSV}{"\n"}{end}'
   ```

### Cause 4: DevOps Tool Operator is not an OperatorHub entry

1. Do not use the absence of a CSV or an OperatorHub card as the failure test for the DevOps Tool Operator. Confirm that the package exists, then open its Operator page.
2. Select **Upgrade** on the Operator page. The managed instance is upgraded together with the Operator.
3. Verify the managed instance after the upgrade. A future ACP major-version migration is a separate procedure; do not infer it from the absence of an OperatorHub entry.

## Diagnostic Steps

```bash
kubectl -n cpaas-system get pods | grep -E 'packageserver|olm-registry|olm-operator|catalog-operator'
kubectl get artifact,artifactversion -A | grep -i <package>
kubectl get packagemanifest -A | grep -i <package>
kubectl -n cpaas-system logs <packageserver-pod> --tail=300
```

- An Artifact with `availableArtifactVersion: 0`, an ArtifactVersion with empty NAME and VERSION columns, or an Artifact with no ArtifactVersion, and a `repository` that matches the pushed bundle: Cause 1.
- An ArtifactVersion with `spec.present: false` and `phase: Deleted`: Cause 2.
- `availableArtifactVersion: 0` with an Artifact `repository` that differs from the pushed bundle repository: Cause 3.
- A Kafka 2.x operator that stays not listed after upload, with an artifact named `kafka-operator-2x` without the `operatorhub-` prefix: see "No Kafka in Data Services, or Alauda Build of Kafka 2 unpublished or failing to deploy on ACP".
- `violet` printed `artifactversion ... already exist, skip it`, or the ArtifactVersion is `Failed` with a bundle pull error: see "violet push fails to parse a package, or a new operator version is skipped or missing on ACP".
- The DevOps Tool Operator package exists, has no CSV, and is absent from OperatorHub: Cause 4; upgrade it from the Operator page.
