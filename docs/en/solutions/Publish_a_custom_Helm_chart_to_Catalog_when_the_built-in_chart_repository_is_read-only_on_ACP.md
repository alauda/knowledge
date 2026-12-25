---
kind:
  - HowTo
products:
  - Alauda Container Platform
ProductsVersion:
  - "3.14"
  - "3.18"
  - "4.2"
---

# Publish a custom Helm chart to Catalog when the built-in chart repository is read-only on ACP

## Issue

An upload to the platform's built-in chart repository is rejected because that repository is read-only, or middleware that has no built-in deployment method needs its Helm chart published to Catalog so it can be deployed and managed there. The questions that come with it:

- How do I upload a Helm package to Catalog, and which `violet push` parameters do I use?
- Can a Helm chart repository be created inside the platform?
- A built-in chart's deployment form has no field for the image repository or the image. How do I change them?
- Is there a procedure for listing self-developed Helm charts or Operators in the app store?

| Situation | Cause |
| --- | --- |
| Upload rejected by the built-in chart repository (`public-charts`) | Cause 1 |
| Which document and which `violet push` parameters publish a chart (ACP 3.14, 3.18) | Cause 2 |
| Whether a Helm chart repository can be created in the platform (ACP 4.2) | Cause 3 |
| A built-in chart's form does not show the image repository or image | Cause 4 |
| How to list self-developed charts or Operators | Cause 5 |

Related articles: [helm push to Harbor fails with a Helm client older than 3.8, and which Helm version ACP renders charts with](helm_push_to_Harbor_fails_with_a_Helm_client_older_than_3.8_and_which_Helm_version_ACP_renders_charts_with.md); [Helm chart template upload fails, or the template directory cannot be selected, in Catalog on ACP](Helm_chart_template_upload_fails_or_the_template_directory_cannot_be_selected_in_Catalog_on_ACP.md).

## Root Cause

### Cause 1: the built-in chart repository is read-only

The platform's default chart repository (`public-charts`, listed with type OCI Chart and read-only permission) is read-only by design and is not meant to hold business charts. The console's upload action needs a repository on which the user has Manage permission. Business charts go to a separate, writable chart repository that a platform administrator creates and assigns to projects. The Harbor deployed on the platform can serve as that chart repository; on Harbor v4, or on Harbor 2.6.4 brought in by an ACP 4.0.5 upgrade, it must be added with the OCI Chart type.

### Cause 2: publishing a chart is documented per release

Publishing a Helm package to Catalog is a usage question, not a fault.

- ACP 3.18: Platform Management → App Store Management → App Onboarding → violet tool usage. The chart folder is packaged as a `.tgz` and onboarded with `violet push`. Charts onboarded that way cannot be pushed to a chosen chart repository; they go to `public-charts`.
- ACP 3.14: App Store Management → Template Repository, page "Manage templates in a Chart repository". The chart file is uploaded into a Chart-type repository on which the user has Manage permission, which is the writable repository of Cause 1.

### Cause 3: a Helm chart repository can be created in Catalog

Catalog is built on Helm and provides chart distribution and management with a UI beyond the Helm CLI, and a chart repository can be created there. On ACP 4.2 the procedure is the help page "Using Helm charts" under Developer → Build Applications: prepare the chart, package it, obtain an API token, create the chart repository, upload the chart, and upload the images it references.

### Cause 4: a template application is a standard Helm chart

A template application package is a standard Helm chart. The platform chart repository is a quick-deploy entry: it renders the chart as a visual form and runs a one-click install to deploy a native application. The platform ships the standard version of its built-in charts, and some of them do not put the image repository address or the image on the form. Such a field is changed by pulling the chart and editing it; version updates and tuning of a business chart are the application owner's responsibility.

### Cause 5: charts and Operators are listed through different paths

- Helm charts: integrate a chart repository with the platform, upload the chart, and deploy it from Catalog.
- Operators: the platform supports third-party Operators. Publish the Operator with `violet` to OperatorHub; after the Operator is deployed from OperatorHub, its instances can be created from Catalog.

No formal listing standard exists beyond these two paths.

## Resolution

### Cause 1

1. Check the repositories the platform has, and confirm the upload target is the read-only built-in one:

   ```bash
   kubectl get chartrepo -n cpaas-system -o custom-columns=NAME:.metadata.name,TYPE:.spec.type,URL:.spec.url,PHASE:.status.phase
   ```

2. A platform administrator creates a writable chart repository of type Chart or OCI Chart (in the chart repository management of the platform) and assigns it to the projects. It then appears in the list above.

3. Upload the `.tgz` to that repository from Catalog → Helm Charts → Add Template; for an OCI Chart repository also set the template directory. If the uploaded chart is then not listed, see [Catalog does not list a Helm chart that is already in Harbor, or a newly uploaded chart version, on ACP](Catalog_does_not_list_a_Helm_chart_that_is_already_in_Harbor_or_a_newly_uploaded_chart_version_on_ACP.md).

### Cause 2

On ACP 3.18, package the chart and onboard it with `violet push`:

```bash
helm package ./<chart-dir>
violet push <chart>-<version>.tgz \
  --platform-address "https://<acp-domain>" \
  --platform-username "<platform_admin_user>" \
  --platform-password "<platform_password>"
```

| Parameter | Required | Meaning |
| --- | --- | --- |
| `args[0]` | yes | Package file path, or a directory to push every package in it |
| `--platform-address` | yes | Platform access address |
| `--platform-username` | yes | A local user with the platform administrator role |
| `--platform-password` | yes | That user's password |
| `--skip-push` | no | Create the onboarding resources without pushing images |
| `--force` | no | Overwrite images that already exist on the platform |
| `--debug` | no | Debug output |

The chart lands in `public-charts`. If a pushed version does not show in the version drop-down, see the Catalog listing article linked in Cause 1.

On ACP 3.14, upload through the console:

1. Click **App Store Management > Template Repository**.
2. Click the repository name. It must be a Chart-type repository on which you have **Manage** permission.
3. Click **Add Template**.
4. Click **Upload Template** and select a local chart file (`.tar.gz` or `.tgz`).
5. Click **Confirm**.

An upload can take a few minutes; the template card then shows the chart's name. A failed upload is either an invalid file (missing content or incorrect format) or an unknown error.

### Cause 3

Follow "Using Helm charts" (Developer → Build Applications) in the help of your release:

1. Prepare the chart.
2. Package it:

   ```bash
   helm package ./<chart-dir>
   ```

3. Obtain an API token (user profile → Add API Token).
4. Create the chart repository.
5. Upload the chart.
6. Upload the images the chart references.

The repository created this way is the writable repository of Cause 1.

### Cause 4

Treat the package as an ordinary Helm chart owned by the application team. To change an image repository or image that the form does not show, pull the chart, edit it, and publish the modified package to the writable repository of Cause 1. The built-in charts stay the standard packages the platform ships.

```bash
helm show chart <chart.tgz>
helm show values <chart.tgz>
```

`helm show values` lists the keys the package already exposes; image settings that are not among them are changed in the chart's templates or values before repackaging with `helm package`.

### Cause 5

- Helm charts: create or integrate a writable chart repository (Cause 1 and Cause 3), upload the chart, and deploy it from Catalog. On releases that document `violet push` for charts, Cause 2 has the parameters.
- Operators: push the Operator package with `violet push`, using the platform address and a platform administrator account as in the Cause 2 table, deploy the Operator from OperatorHub, then create its instances from Catalog.

```bash
violet push <operator-package> \
  --platform-address "https://<acp-domain>" \
  --platform-username "<platform_admin_user>" \
  --platform-password "<platform_password>"
```

## Diagnostic Steps

1. List the chart repositories and their types; note which one the upload targeted:

   ```bash
   kubectl get chartrepo -n cpaas-system -o custom-columns=NAME:.metadata.name,TYPE:.spec.type,URL:.spec.url,PHASE:.status.phase,REASON:.status.reason
   ```

   An upload aimed at `public-charts` from the console is Cause 1. No writable repository in the list means one has to be created first (Cause 1 or Cause 3).

2. Confirm the package is a valid chart before uploading:

   ```bash
   helm show chart <chart.tgz>
   ```

   An error here means the file is invalid, which is also what a failed console upload reports.

3. A chart that uploaded successfully and then does not appear in the version drop-down is a repository synchronization problem, not a read-only repository; see the Catalog listing article linked in Cause 1. A chart hidden only in the namespaces of an ARM cluster is covered there too.
