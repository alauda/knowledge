---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.2"
  - "4.3"
  - "4.4"
---

# Image drop-down is missing or empty when updating a workload image from Harbor on ACP

## Issue

On the Deployment page, **Update Image** offers no image or tag drop-down, so the version cannot be picked from a list and has to be typed by hand. After a self-hosted Harbor is configured, images cannot be associated with the workload, and there is no list to roll the image back to an earlier tag. The workload itself runs; image pulls are not failing.

The same area is reported as:

- "When updating the image version, the version cannot be selected and can only be entered manually." The **Update Image Version** dialog shows an **Image Version** field such as `latest - x86` with no list.
- "The image list keeps spinning", "images do not load when creating an application", or the **Select Image** dialog (`选择镜像`) shows `无数据` ("No data").
- "The Harbor tag drop-down never loads, so we paste the tag by hand."
- CI reports the image push as successful, but Harbor does not show the new tag as its own row.
- "Where do the options of the image drop-down come from?"

| Signature | Cause |
| --- | --- |
| Drop-down empty for one image; that repository has only one tag | Cause 1 |
| No Harbor integration or image drop-down at all on 4.2.x, or on 4.3.x without the DevOps module | Cause 2 |
| CI says the push succeeded; the tag appears only after the Harbor repository entry is expanded | Cause 3 |
| No error; the question is where the image drop-down options come from | Cause 4 |
| Select Image lists nothing; no platform-managed Harbor is deployed or assigned to the project, and the Harbor in use was deployed outside the platform | Cause 5 |
| The tag drop-down of an integrated Harbor keeps loading; the browser shows `500 Internal Server Error` on `.../integrations/harbor-<id>/projects/<project>/repositories` | Cause 6 |
| 4.2.5: the **Update Image Version** dialog of the Deployment detail page shows the current version with no list to choose from | Cause 7 |

## Root Cause

### Cause 1: the repository has a single tag

When an image has exactly one tag in Harbor, the image update logic shows no drop-down option for it. This is product behavior, not a fault in Harbor or in the integration.

### Cause 2: the version and module configuration do not include Harbor integration

DevOps and its toolchain were removed from the platform in 4.2.x. After the upgrade to 4.2.x, Harbor and its integration approach changed, and the earlier image repository drop-down is no longer provided. On 4.3.1 without the DevOps module enabled, Harbor integration and image drop-down selection are not supported. Harbor integration and image drop-down selection are available on 4.4 after the connector core and the Harbor connector are installed. This is a design change between versions, not an operational fault. When the DevOps components are deployed on 4.2.5, the drop-down is still available on the Deployment update page (Cause 7).

### Cause 3: extra tags are stacked on one image and show only when the entry is expanded

The push did not fail and the image is in Harbor. When the image layers did not change between builds, the new tags are attached to the same image (the same digest), and Harbor shows the additional tags only inside the expanded entry of that image, not as rows of their own.

### Cause 4: drop-down options come from the Harbor integration bound to the project

The Container Platform image drop-down lists images from a Harbor that is integrated in the toolchain and assigned (bound) to the platform project. If Harbor is not integrated, or is not assigned to the project, the page has no image list from that Harbor.

### Cause 5: no platform-managed Harbor is assigned to the project, so Select has nothing to list

The Select Image window offers two methods. **Select** (`选择`) lists images from a platform Harbor that has been deployed and assigned to the project. **Input** (`输入`) takes a full image address in the form `<registry-address>/<repository>:<tag>`, for example `index.docker.io/library/ubuntu:latest`; without a tag it defaults to `latest`. When the DevOps module is not enabled, no platform Harbor is deployed, and the Harbor in use was deployed separately outside platform management, the Select list has no registry to load from. A Harbor that the platform does not manage does not appear in it.

### Cause 6: the repositories request returns 500 from the integration API

When the image tag of a native application is updated, the tag drop-down for an image from a platform-deployed, project-integrated Harbor keeps loading. Pasting the tag by hand works. The browser developer tools show the request returning `500 Internal Server Error`, with the response header `Via: alb`:

```text
GET /integrations/v1alpha1/namespaces/<namespace>/integrations/harbor-<id>/projects/<project>/repositories?itemsPerPage=100&page=1
```

The request is served by `katanomi-api`, which calls `katanomi-plugin`. The Harbor Pods are `Running` without frequent restarts, so Harbor is not the component returning the error. The `katanomi-api` log for the failing request shows `received request`, a passed RBAC check (`allowed:true`), `list repositories`, and about 10 seconds later `<== returned a response` with `"statusCode":500`. The likely reason is that requests from `katanomi-api` to the `katanomi-plugin` Service fail intermittently because of a container network problem; this has not been confirmed. Restarting `katanomi-api` and clearing the browser cache makes the tag drop-down work.

### Cause 7: on 4.2.5 the Update Image Version dialog no longer lists versions

On the Deployment detail page, the edit icon next to a container image opens the **Update Image Version** dialog. Its **Image Version** field shows the current tag and architecture (for example `latest - x86`), and another version can only be typed. On 4.2.5, the DevOps version shipped with the platform changed how it integrates with the image registry, and version selection was removed from this dialog. Selection is still available on another path: when the Deployment is updated, **Select Image** with the **Select** method lists the integration project, the image repository, and the version in drop-downs, provided the DevOps components are deployed.

## Resolution

### Cause 1

No repair is needed. Push a second tag to the repository if a selectable list is wanted, or set the image reference directly:

```bash
kubectl set image deploy/<deploy> -n <namespace> <container>=<harbor-host>:<port>/<project>/<repository>:<tag>
kubectl rollout status deploy/<deploy> -n <namespace>
```

### Cause 2

1. On 4.2.x, and on 4.3.x without the DevOps module, the drop-down cannot be restored by configuration. Check first whether the DevOps components are deployed (Cause 7, step 1); if they are, use the Deployment update path of Cause 7.

2. The supported path to Harbor integration with image drop-down selection is 4.4 with the connector core and the Harbor connector installed. Plan that upgrade with the platform team.

3. Until then, change the image with the full reference (Cause 1), or roll back to an earlier image. Kubernetes keeps earlier ReplicaSets, so an earlier revision can be restored:

   ```bash
   kubectl rollout history deploy/<deploy> -n <namespace>
   kubectl rollout history deploy/<deploy> -n <namespace> --revision=<revision>
   ```

   > **Warning:** Impact: `rollout undo` replaces the running Pods with the Pod template of the chosen revision, including any non-image fields that differed in that revision. Precondition: the `--revision` output above shows the intended image and no unwanted change. Rollback: run `rollout undo` again to the revision that was current before.

   ```bash
   kubectl rollout undo deploy/<deploy> -n <namespace> --to-revision=<revision>
   kubectl get deploy <deploy> -n <namespace> -o jsonpath='{.spec.template.spec.containers[*].image}{"\n"}'
   ```

Workloads keep pulling from Harbor with their image pull secrets; only the selection UI is affected.

### Cause 3

Open the repository in Harbor and expand the image entry; the tags that CI pushed are listed there. No registry repair is required. To check from the command line, read the tag list:

```bash
curl -sS -u <username>:<password> https://<harbor-host>:<port>/v2/<project>/<repository>/tags/list
```

Use `http://` for an HTTP Harbor. A tag that is in this JSON but missing from the collapsed row is this cause. A build whose layers differ is shown as a separate image.

### Cause 4

Integrate Harbor in the toolchain and assign it to the platform project. The Container Platform drop-down then lists images from that Harbor. Whether this integration is available depends on the version and modules in Cause 2.

### Cause 5

1. In the Select Image window, choose **Input** and enter the full image address, including the tag:

   ```text
   <harbor-host>:<port>/<project>/<repository>:<tag>
   ```

   Always give the tag. An address without a tag becomes `latest`, and the pull fails if the repository has no `latest` tag.

2. If the Harbor project is private, set the image pull secret (`镜像凭据`, "image credential") in the container group settings of the application. The Secret must exist in the application's namespace; creating it is covered in [Harbor image pull returns 401 because of the pull Secret, the project account, or node credentials](Harbor_image_pull_returns_401_because_of_the_pull_Secret_the_project_account_or_node_credentials.md).

   ```bash
   kubectl get secret -n <namespace> --field-selector type=kubernetes.io/dockerconfigjson
   ```

3. To get a selectable list instead, the Harbor must be one the platform deploys and assigns to the project (Cause 4), which depends on the version and modules in Cause 2.

### Cause 6

1. Confirm that the `500` comes from `katanomi-api` for this request, not from Harbor:

   ```bash
   kubectl get pods -A | grep -i harbor
   kubectl get deploy -A | grep -i katanomi
   kubectl logs -n <katanomi-namespace> deploy/<katanomi-api-deploy> --since=30m | grep -E 'list repositories|statusCode":500'
   ```

   Expected for this cause: Harbor Pods `Running`, and `list repositories` followed about 10 seconds later by a response with `"statusCode":500`.

2. Restart `katanomi-api`.

   > **Warning:** Impact: integration API calls from the UI (image and tag lists, integration pages) fail until the new Pod is Ready. Precondition: only when the signature of step 1 is confirmed; record the Deployment name and replica count. Rollback: none needed; the Deployment recreates the Pod. If the `500` returns, collect the `katanomi-api` and `katanomi-plugin` logs for the same timestamp and check Pod-to-Service connectivity in the cluster instead of restarting again.

   ```bash
   kubectl rollout restart deploy/<katanomi-api-deploy> -n <katanomi-namespace>
   kubectl rollout status deploy/<katanomi-api-deploy> -n <katanomi-namespace>
   ```

3. Clear the browser cache, reload the page, and open the tag drop-down again. Until the list loads, pasting the full tag, or `kubectl set image` as in Cause 1, still updates the workload.

### Cause 7

1. On the `global` cluster, check whether the DevOps components are deployed:

   ```bash
   kubectl get pod -A | grep katamain
   ```

2. When they are, select the version through the Deployment update page instead of the detail-page dialog:
   1. Open the Deployment and choose to update it.
   2. In the container section, click **Select Image** and choose the **Select** method.
   3. Pick the integration project (shown as `<project> (<harbor-integration>)`), the image repository, and the version (for example `v1 - x86`) from the drop-downs.
   4. Save the Deployment.

3. If no `katamain` Pods exist, the drop-down depends on the version and modules in Cause 2 and on the project assignment in Cause 4 and Cause 5.

## Diagnostic Steps

1. Record the ACP version and whether the DevOps components are deployed. On 4.2.x, or 4.3.x without DevOps, and no `katamain` Pods, select Cause 2.

   ```bash
   kubectl get pod -A | grep katamain
   kubectl get pods -A | grep -i katanomi
   ```

2. List the tags of the repository with the credential the project uses. A single tag selects Cause 1; tags present in the JSON but hidden in the collapsed Harbor row select Cause 3.

   ```bash
   curl -sS -u <username>:<password> https://<harbor-host>:<port>/v2/<project>/<repository>/tags/list
   ```

3. Check whether the Harbor in use is platform-managed and assigned to the project. Not assigned selects Cause 4; deployed outside the platform with no platform Harbor at all selects Cause 5.

4. Open the browser developer tools on the failing dialog before restarting anything. A `repositories` request that returns `500` after about 10 seconds, with `Via: alb` in the response headers, selects Cause 6.

5. On 4.2.5, a missing list only in the **Update Image Version** dialog of the Deployment detail page, while **Select Image** with **Select** on the Deployment update page lists versions, is Cause 7.

6. A Deployment YAML change that does not take effect is a different problem and is not covered here.

A tag drop-down that fails intermittently with a `500` whose body says `Client.Timeout or context cancellation while reading body` is described in [Image tag cannot be selected in Update Image Version because the integration repositories request returns 500](Image_tag_cannot_be_selected_in_Update_Image_Version_because_the_integration_repositories_request_returns_500.md).
