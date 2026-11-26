---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.0"
  - "4.0.5"
  - "4.1"
  - "4.2"
  - "4.3"
---

# Chart repository sync fails and template applications cannot be updated after Harbor drops ChartMuseum on ACP

## Issue

After a Harbor or platform upgrade, chart synchronization fails and the chart plugin looks missing:

- The chart repository page shows the Harbor repository with type `Chart`, an address ending in `/chartrepo/<project>`, status `同步失败` ("sync failed"), and no last sync time.
- Template applications that were deployed from an App Store chart repository can no longer be associated with their charts, and their parameters cannot be updated.
- A new chart version is in the repository, but the native application update page offers no version to select.
- After the chart repository was moved to OCI by a hand-built migration, a newly uploaded version shows up as a separate chart instead of as a new version of the existing chart.

This follows upgrades that change the Harbor generation, for example ACP 3.16 to 4.0.5 (Harbor 2.6.4), ACP 4.1 to 4.3 (Harbor v3 to v4), or Harbor 2.6 to 2.12. Harbor still has the chart data.

Platform objects involved: chart repositories are `chartrepos.app.alauda.io` (`app.alauda.io/v1beta1`) in `cpaas-system`; OCI chart metadata is `artifacts.app.alauda.io` and `artifactversions.app.alauda.io` (`app.alauda.io/v1alpha1`); native template applications are `app.k8s.io/v1beta1` Application objects, whose chart is tracked by the annotations `app.cpaas.io/chart.source` (`<chartrepo>/<chart>`) and `app.cpaas.io/chart.version`.

Related articles: [Chart template upload fails with chartrepos.app.alauda.io undefined not found or 405 Not Allowed on ACP](Chart_template_upload_fails_with_chartrepos.app.alauda.io_undefined_not_found_or_405_Not_Allowed_on_ACP.md); [Catalog does not list a Helm chart that is already in Harbor, or a newly uploaded chart version, on ACP](Catalog_does_not_list_a_Helm_chart_that_is_already_in_Harbor_or_a_newly_uploaded_chart_version_on_ACP.md).

## Root Cause

### Cause 1: the chart repository is still the ChartMuseum (`Chart`) type

A chart repository of type `Chart` reads Harbor's ChartMuseum API (`/chartrepo/<project>`). Harbor 2.6.4, which the ACP 4.0.5 upgrade brings in, deprecates ChartMuseum; upstream Harbor removed it in v2.8, so neither Harbor v4 nor Harbor 2.12 supports chartmuseum-type chart templates. The platform therefore cannot sync templates from the old repository type, and the chart plugin looks missing. Charts in the newer Harbor are OCI artifacts and reach the platform only through a chart repository of type OCI Chart.

Adding the OCI Chart repository does not import the charts that are already in Harbor, and ACP 4.2 does not synchronize OCI charts automatically: the templates appear after their `.tgz` packages are uploaded through Catalog.

### Cause 2: `app.cpaas.io/chart.source` of the application still names the old chart or repository

After a platform upgrade the chart naming convention changed, or the charts moved to a new OCI repository (whose templates can also carry a directory, for example `library/<chart>`). The new package is in the repository, but the existing template application still points at the previous chart or repository name in `metadata.annotations["app.cpaas.io/chart.source"]`, so its update page has nothing to select, and an update tries to fetch the chart from a repository that no longer syncs.

### Cause 3: versions of one chart are recognized as two charts after a hand-built OCI migration

When the repository was migrated from ChartMuseum to OCI by generating the `Artifact` and `ArtifactVersion` objects by hand, the generated names do not follow the naming rules the platform applies when it creates those objects itself on upload. A version uploaded through the platform is registered under the platform's name, while the older versions stay under the hand-built name, and the two names are treated as two charts. The chart package is not the defect.

## Resolution

### Cause 1

This path deletes no object and needs no controller restart.

1. Confirm that the failing repository is the old type:

   ```bash
   kubectl get chartrepo -n cpaas-system -o custom-columns=NAME:.metadata.name,TYPE:.spec.type,URL:.spec.url,PHASE:.status.phase,REASON:.status.reason
   ```

   Type `Chart`, a URL with `/chartrepo/<project>`, and a failed phase confirm this cause.

2. Integrate the Harbor repository on the platform again as a chart repository of type OCI Chart, with the Harbor address and credential, and assign it to the projects that used the old one. Do not use the `Chart`-type repository to add templates any more.

3. Sync the templates manually: for each chart that must appear, open Catalog → Helm Charts → Add Template, select the OCI Chart repository, set the template directory, and upload the `.tgz`. Each uploaded chart is then listed and can be used by template applications.

4. Check that the applications deployed from the old repository can be updated. If an application's `app.cpaas.io/chart.source` still names the old repository or the old chart name, continue with Cause 2.

An upload can show success in Harbor before the template appears in Catalog; check again before restarting any component.

### Cause 2

1. Read the current source of the application and the name the chart has in the OCI repository now:

   ```bash
   kubectl get application -n <namespace> <application> \
     -o jsonpath='{.metadata.annotations.app\.cpaas\.io/chart\.source}{"\n"}'
   kubectl get chartrepo -n cpaas-system -o custom-columns=NAME:.metadata.name,TYPE:.spec.type,URL:.spec.url,PHASE:.status.phase
   kubectl get artifact -n cpaas-system | grep <chart>
   ```

2. Change only the source so it matches the repository and chart name Catalog shows now. Leave `app.cpaas.io/chart.version` unless that version string also changed.

   > **Warning:** A wrong `app.cpaas.io/chart.source` makes the next update of the application load a different chart. Precondition: only when Catalog shows the chart under the new name and the application still carries the old name; save the value printed in step 1. Impact: none on the running workload until the next update. Rollback: annotate the saved value back. Do not delete the application.

   ```bash
   kubectl annotate application -n <namespace> <application> \
     app.cpaas.io/chart.source='<chartrepo>/<chart-name>' --overwrite
   ```

3. If the installation is driven by a `HelmRequest` whose `spec.source` is set, `spec.chart` and `spec.version` are ignored; update `spec.source.oci.repo` to the OCI repository instead of only editing `spec.chart`. If `spec.source` is empty, `spec.chart` is the name that must match.

   ```bash
   kubectl get helmrequest -n <namespace> <name> -o jsonpath='chart={.spec.chart} source={.spec.source}{"\n"}'
   ```

4. Open the application update page; it lists chart versions and shows the chart's default values.

### Cause 3

1. Confirm the split: one `Artifact` under the hand-built name holds the old versions, and one created by the upload holds the new version.

   ```bash
   kubectl get artifact -n cpaas-system --show-labels | grep <chart>
   kubectl get artifactversion -n cpaas-system --show-labels | grep <chart>
   kubectl get application -A -o jsonpath='{range .items[*]}{.metadata.namespace}{"/"}{.metadata.name}{"\t"}{.metadata.annotations.app\.cpaas\.io/chart\.source}{"\n"}{end}' | grep <chart>
   ```

2. Choose one of two workarounds, then verify the version list on the application update page:

   - Keep the hand-built naming. For every new chart version, create the `ArtifactVersion` by hand under the existing hand-built `Artifact`: labels that satisfy that Artifact's `spec.artifactVersionSelector`, `spec.present: true`, and `spec.tag` set to the new chart version. Applications keep their current `app.cpaas.io/chart.source`. Every later version needs the same manual step.
   - Move to the platform naming. Upload the old chart versions through Catalog so the platform creates their objects under its own name, then repoint each Application that tracks the chart to that name.

   > **Warning:** Repointing `app.cpaas.io/chart.source` makes the next update of that application load the chart under the new name. Precondition: only for a chart that shows this split, and only after the versions the application needs are listed under the new name; save the current value printed in step 1. Rollback: annotate the saved value back.

   ```bash
   kubectl annotate application -n <namespace> <application> \
     app.cpaas.io/chart.source='<chartrepo>/<chart-name-generated-by-platform>' --overwrite
   ```

## Diagnostic Steps

```bash
kubectl get chartrepo -n cpaas-system -o custom-columns=NAME:.metadata.name,TYPE:.spec.type,URL:.spec.url,PHASE:.status.phase,REASON:.status.reason
kubectl get artifact,artifactversion -n cpaas-system
kubectl get application -n <namespace> <application> -o jsonpath='{.metadata.annotations.app\.cpaas\.io/chart\.source}{"\n"}'
```

| What you see | Cause |
| --- | --- |
| Repository type `Chart`, URL with `/chartrepo/<project>`, status `同步失败` ("sync failed"), after an upgrade to Harbor 2.6.4, Harbor v4, or Harbor 2.12 | Cause 1 |
| Deployed template applications cannot be associated with their chart or updated after that upgrade | Cause 1 first, then Cause 2 |
| New version is in the repository; the update page cannot select it; `app.cpaas.io/chart.source` names the old chart or repository | Cause 2 |
| After a hand-built OCI migration, a newly uploaded version appears as a separate chart | Cause 3 |
| OCI repository `Synced`, charts in Harbor, nothing listed in Catalog | The listing article linked under Issue |
| Upload fails with `chartrepos.app.alauda.io "undefined" not found` or HTTP `405` | The upload article linked under Issue |
