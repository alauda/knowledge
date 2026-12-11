---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# HAMi-WebUI shows no monitoring data with HAMi 2.9, or HAMi GPU resources are missing from quota fields on ACP

## Issue

On a newly built GPU cluster, the platform-provided HAMi plugins are installed: `Alauda Build of HAMi`, `Alauda Build of HAMi-WebUI` and the DCGM exporter. HAMi scheduling works, and GPU workloads start. Then:

- HAMi-WebUI shows no monitoring data. Only the started tasks are listed; the GPU usage charts stay empty. The cluster plugin page shows `Alauda Build of HAMi` `v2.9.0` and `Alauda Build of HAMi-WebUI` `v1.5.0`, both installed, and `v1.5.0` is the only HAMi-WebUI version offered on the platform.
- In addition, or on its own: when a project or namespace quota is edited, the HAMi GPU resources cannot be selected among the extended resources, although the GPU nodes report them.

## Root Cause

### Cause 1: HAMi-WebUI 1.5.0 does not match HAMi 2.9

HAMi and HAMi-WebUI are released as separate cluster plugins, and each HAMi version needs a matching HAMi-WebUI version. The HAMi-WebUI installation documentation for HAMi 2.9 requires `Alauda Build of HAMi-WebUI` `v1.10.3`. With `v1.5.0` installed next to HAMi `v2.9.0`, the WebUI lists tasks but shows no monitoring data.

`v1.10.3` is not offered on the platform until its package has been uploaded. A platform that only has the `v1.5.0` package can only install `v1.5.0`.

### Cause 2: the HAMi resources have no quota metadata registered

A node reporting an extended resource (for example `nvidia.com/gpualloc`) and the ACP quota page offering it are two different things. The quota page shows an accelerator resource as a selectable quota field only after its metadata is registered with a `CustomResourceLimitation` ConfigMap in the `kube-public` namespace, one ConfigMap per extended resource name. If those ConfigMaps are missing, the GPU resources are absent from the quota fields even though HAMi is installed and the nodes report them.

### Cause 3: HAMi 2.8.3 and HAMi-WebUI 1.10.2 are incompatible

HAMi and HAMi-WebUI must use compatible versions. With HAMi `2.8.3` and HAMi-WebUI `1.10.2`, HAMi allocation monitoring can appear normal while the HAMi-WebUI does not display GPU compute or memory utilization data. The confirmed alternatives are to upgrade HAMi to `2.9` or later, or to use HAMi-WebUI `1.10.0` with HAMi `2.8.3`.

## Resolution

### Cause 1: HAMi-WebUI 1.5.0 does not match HAMi 2.9

1. Download the `Alauda Build of HAMi-WebUI` `v1.10.3` cluster plugin package for the cluster's CPU architecture from the Alauda marketplace (Customer Portal or AC).

2. Copy the package to a host that can reach the platform, for example a control-plane node of the cluster, and upload it with `violet`. A cluster plugin does not need `--clusters`; the parameter is ignored for this package type.

   ```bash
   violet push <hami-webui-v1.10.3-package>.tgz \
     --platform-address "https://<platform-address>" \
     --platform-username "<platform_user>" \
     --platform-password "<platform_password>"
   ```

   After the upload, **Administrator** > **Marketplace** > **Cluster Plugins** offers `v1.10.3` for `Alauda Build of HAMi-WebUI`. If the upload succeeds but the version does not appear, see [violet push succeeds but the plugin is not published: Artifact, ModuleConfig, or chart missing on ACP](violet_push_succeeds_but_the_plugin_is_not_published_Artifact_ModuleConfig_or_chart_missing_on_ACP.md).

3. Replace HAMi-WebUI `v1.5.0` with `v1.10.3` on the GPU cluster: uninstall `Alauda Build of HAMi-WebUI` from **Cluster Plugins**, then install it again and choose `v1.10.3`.

   > **Warning:** While HAMi-WebUI is uninstalled, the WebUI is unavailable; GPU scheduling by HAMi is not affected. Write down the values of the current plugin form (for example the monitoring address and the access settings) before uninstalling, and enter them again in the `v1.10.3` form. Only uninstall after `v1.10.3` is listed in **Cluster Plugins**. To roll back, install `v1.5.0` again from the same page.

4. Open HAMi-WebUI again and check the GPU charts. If they stay empty with `v1.10.3`, check the monitoring address and credentials configured in the plugin form.

### Cause 2: the HAMi resources have no quota metadata registered

Create one `CustomResourceLimitation` ConfigMap in `kube-public` for each HAMi resource name that should appear in the quota fields. The required rules are:

- `metadata.name` has the form `cf-crl-<groupName>-<name>`.
- Label `features.cpaas.io/type: CustomResourceLimitation`.
- Label `features.cpaas.io/group` and `data.group` carry the same group name.
- Label `features.cpaas.io/enabled: "true"`.
- `data.key` is the exact extended resource name, for example `nvidia.com/gpualloc`.

Optional fields control how the field is shown and applied: `labelEn` / `labelZh`, `descriptionEn` / `descriptionZh`, `limits` (`required` or `optional`), `requests` (`disabled` or `fromLimits`), `resourceUnit`, `relatedResources`, `excludeResources` and `ignoreNodeCheck`.

Example for the HAMi NVIDIA GPU count:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: cf-crl-hami-nvidia-gpualloc
  namespace: kube-public
  labels:
    features.cpaas.io/enabled: "true"
    features.cpaas.io/group: hami-nvidia
    features.cpaas.io/type: CustomResourceLimitation
data:
  dataType: integer
  defaultValue: "1"
  descriptionEn: Declare how many physical GPUs needs
  descriptionZh: 申请的物理 gpu 个数
  group: hami-nvidia
  groupI18n: '{"zh": "HAMi NVIDIA", "en": "HAMi NVIDIA"}'
  key: nvidia.com/gpualloc
  labelEn: gpu number
  labelZh: gpu 个数
  limits: optional
  requests: disabled
  resourceUnit: "count"
  relatedResources: "nvidia.com/gpucores,nvidia.com/gpumem"
  excludeResources: "nvidia.com/mps-core,nvidia.com/mps-memory,tencent.com/vcuda-core,tencent.com/vcuda-memory"
  runtimeClassName: ""
```

Create the matching ConfigMaps for `nvidia.com/gpucores` and `nvidia.com/gpumem` the same way; the complete set, including the HAMi device configuration ConfigMap, is in the Accelerator Quota page of the ACP documentation (hardware accelerator, resource quota).

```bash
kubectl apply -f <cf-crl-hami-configmaps>.yaml
```

Then open the project or namespace quota page again; the HAMi resources are offered as quota fields. To undo, delete the ConfigMaps you created.

### Cause 3: HAMi 2.8.3 and HAMi-WebUI 1.10.2 are incompatible

1. If HAMi-WebUI `1.10.0` is available in the cluster plugin marketplace, replace HAMi-WebUI `1.10.2` with `1.10.0` while keeping HAMi `2.8.3`. Alternatively, upgrade HAMi to `2.9` or later according to the HAMi installation documentation.

   > **Warning:** Replacing or upgrading HAMi-WebUI temporarily makes its monitoring page unavailable. Upgrading HAMi requires a rolling update and can affect running GPU workloads while its Pods are updated. Perform the change in a test environment first; only continue in production after confirming the impact. To roll back, restore the previous plugin version using the cluster plugin management page.

2. Open HAMi-WebUI after the plugin update and confirm that GPU compute and memory utilization data is displayed.

## Diagnostic Steps

1. Read the installed versions on **Administrator** > **Marketplace** > **Cluster Plugins** for the GPU cluster. `Alauda Build of HAMi` `v2.9.x` with `Alauda Build of HAMi-WebUI` `v1.5.0` is Cause 1. HAMi `2.8.3` with HAMi-WebUI `1.10.2` is Cause 3.

2. Confirm that HAMi itself works, so the empty charts are not a scheduling problem. The GPU nodes report the HAMi resources:

   ```bash
   kubectl get node <gpu-node> -o jsonpath='{.status.allocatable}{"\n"}'
   ```

   Expected: entries such as `nvidia.com/gpualloc`, `nvidia.com/gpucores` and `nvidia.com/gpumem`.

3. For missing quota fields, list the registered metadata:

   ```bash
   kubectl get cm -n kube-public -l features.cpaas.io/type=CustomResourceLimitation
   ```

   No `cf-crl-*` ConfigMap for the resource names reported in step 2 is Cause 2. If the ConfigMaps exist, compare each `data.key` with the exact resource name on the node.
