---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.0"
  - "4.0.5"
  - "4.1"
  - "4.3"
---

# Chart template upload fails with chartrepos.app.alauda.io undefined not found or 405 Not Allowed on ACP

## Issue

Uploading a Helm chart template on the platform fails with one of these errors:

- `chartrepos.app.alauda.io "undefined" not found`
- HTTP `405 Not Allowed` (`MethodNotAllowed`, the response comes from nginx), while the phase of the chart repository is failed.

The chart package itself installs: a one-off `helm install` of the same `.tgz` can succeed.

| Signature | Cause |
| --- | --- |
| `chartrepos.app.alauda.io "undefined" not found` | Cause 1 |
| `405 Not Allowed` / `MethodNotAllowed` from nginx, and the ChartRepo `status.phase` is failed | Cause 2 |

Related articles: [Chart repository sync fails and template applications cannot be updated after Harbor drops ChartMuseum on ACP](Chart_repository_sync_fails_and_template_applications_cannot_be_updated_after_Harbor_drops_ChartMuseum_on_ACP.md).

## Root Cause

### Cause 1: no usable chart repository was selected for the upload

The upload request is addressed to a chart repository by name (`POST /catalog/v1/chartrepos/cpaas-system/<chartrepo>/charts`). When the platform has no usable chart repository for the upload, the name it builds is the string `undefined`, and the API answers that no ChartRepo of that name exists. The chart package is not the defect.

### Cause 2: the chart repository integration does not match an OCI chart endpoint

The Harbor chart repository integration stored on the ChartRepo (for example a ChartMuseum-type integration against a Harbor that serves charts only as OCI) does not match the endpoint, so nginx rejects the upload request with `405` / `MethodNotAllowed`, and `status.phase` of the ChartRepo is failed. Adding the repository again with the OCI chart integration type unblocks the upload.

## Resolution

### Cause 1

1. List the chart repositories the platform has:

   ```bash
   kubectl get chartrepo -n cpaas-system -o custom-columns=NAME:.metadata.name,TYPE:.spec.type,URL:.spec.url,PHASE:.status.phase,REASON:.status.reason
   ```

2. If none is usable, create one:
   1. Create the chart repository (project) in Harbor.
   2. Add it on the platform as a chart repository of type Chart or OCI Chart, with its URL, and wait until `status.phase` reaches a synced state.
   3. Assign it to the project that uploads.

3. Upload the package through Catalog with that repository selected. Through the API, `<chartrepo>` is the object name from step 1:

   ```bash
   curl -k --request POST \
     --url "https://<acp-domain>/catalog/v1/chartrepos/cpaas-system/<chartrepo>/charts" \
     --header "Authorization: Bearer <api-token>" \
     --data-binary @"<chart>-<version>.tgz"
   ```

When the chart does not need to appear as a platform application, installing the `.tgz` with `helm install` on a host is an alternative; such a release is not shown as a platform application, see [Helm chart deployment from Catalog fails or creates the wrong objects on ACP](Helm_chart_deployment_from_Catalog_fails_or_creates_the_wrong_objects_on_ACP.md) (Cause 6).

### Cause 2

1. Save the failed repository and confirm its type and phase:

   ```bash
   kubectl get chartrepo -n cpaas-system <name> -o yaml > chartrepo-failed.yaml
   kubectl get chartrepo -n cpaas-system <name> -o jsonpath='type={.spec.type} url={.spec.url} phase={.status.phase} reason={.status.reason}{"\n"}'
   ```

2. Delete the failed repository.

   > **Warning:** Deleting the ChartRepo drops that integration, including the Secret reference in `spec.secret`, and Catalog stops listing the repository. Precondition: only when `status.phase` is failed, the upload error is `405` / `MethodNotAllowed`, Harbor serves the charts as OCI, and `chartrepo-failed.yaml` is saved. Rollback: `kubectl apply -f chartrepo-failed.yaml`. The delete does not remove charts from Harbor.

   ```bash
   kubectl delete chartrepo -n cpaas-system <name>
   ```

3. Add the repository again with the OCI chart integration type, the Harbor OCI address, and the credential Secret (`spec.type` and `spec.url` are both required). Wait until `status.phase` leaves the failed state, then upload the `.tgz` again.

## Diagnostic Steps

1. Capture the exact upload error from the UI or from the browser developer tools (the response of the `.../chartrepos/cpaas-system/<chartrepo>/charts` request).

2. The literal name `undefined` in the error or in the request path selects Cause 1: no repository name was selected. Compare it with the names from `kubectl get chartrepo -n cpaas-system`.

3. A `405` from nginx, together with a failed `status.phase` on the target ChartRepo, selects Cause 2:

   ```bash
   kubectl get chartrepo -n cpaas-system <name> -o jsonpath='{.status.phase}{"\n"}{.status.reason}{"\n"}'
   ```

4. If the upload dialog cannot select a template directory, or the OCI Chart repository address includes a Harbor project path, see [Helm chart template upload fails, or the template directory cannot be selected, in Catalog on ACP](Helm_chart_template_upload_fails_or_the_template_directory_cannot_be_selected_in_Catalog_on_ACP.md).
