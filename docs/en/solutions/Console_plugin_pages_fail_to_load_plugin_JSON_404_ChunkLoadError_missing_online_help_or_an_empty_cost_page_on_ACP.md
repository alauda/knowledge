---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.0"
  - "4.1"
  - "4.2"
  - "4.3"
---

# Console plugin pages fail to load: plugin JSON 404, ChunkLoadError, missing online help, or an empty cost page on ACP

## Issue

A console page that is delivered by a plugin does not open:

- After the standby `global` cluster was upgraded, none of the submenus under **Platform Management** > **Marketplace** respond, and opening their URLs directly fails too.
- A plugin page, such as the Data Services inspection task page, does not open and the browser console shows `ChunkLoadError: Loading chunk ... failed`.
- In the Data Services view, none of the middleware instances (Redis, Kafka, PostgreSQL) can be opened. Clicking an instance sends no API request, the problem persists in a private window, and the browser console shows `ChunkLoadError`, `ReferenceError: Cannot access '...' before initialization`, and plugin version warnings.
- After an upgrade to ACP 4.0, the online help documentation cannot be opened.
- After the cost management (billing and metering) plugin was installed, the platform cost page shows no data and its request returns `401 Unauthorized`.

The console shell loads each product page from plugins that are published per cluster. The first check is the browser developer tools (F12, **Network** and **Console**): which plugin file (`plugin_*.json`, `remoteEntry.mjs`, a `__federation_expose_*` chunk) fails, with which status, and which version warnings are printed. Then compare the module and plugin versions on the cluster with the platform version.

## Root Cause

### Cause 1: Marketplace submenus do nothing on the standby global cluster because modules were not upgraded

After the standby `global` cluster was upgraded (for example to 4.2.6), no submenu under **Platform Management** > **Marketplace** opens. `minfo` and `ars` in `cpaas-system` show no abnormal status. On the cluster plugin catalog page, the developer tools show several plugin JSON requests returning `404`, for example `plugin_acp-storage-operator-minio.json`, `plugin_acp-storage-operator-topolvm.json`, `plugin_log-api-service-v1.json`, and `plugin_web-cli-service.json`, while other plugin JSON requests return `200`.

`kubectl get minfo` shows every module `Running`, so status alone does not reveal it. The versions do: `marketplace-central`, `platform-registry`, and `sentry` are still on their pre-upgrade versions while `marketplace` is on the new one, and `mplugin` contains no newer versions for them. The upgrade could not move those modules because their packages were not present on the platform.

### Cause 2: ChunkLoadError because browser cache entries of same-named plugins from different clusters conflict

The page does not open and the browser console shows:

```text
ERROR ChunkLoadError: Loading chunk 2286 failed.
(missing: .../rds-operator/4.1.3/service/__federation_expose_Routes.<hash>.js)
    at __webpack_require__.f.j (remoteEntry.mjs:6532:28)
    at ./Routes (remoteEntry.mjs:4872:30)
```

The frontend uses module federation to load each cluster's remote plugins. Plugins with the same name on different clusters share the same browser cache, and the frontend manages its cache fields itself so that each cluster's own chunk files are loaded. In some cases those fields conflict, the plugin's chunk file is missed, and `ChunkLoadError` is raised. It happens rarely and intermittently, and a cleared cache fixes it.

### Cause 3: online help does not open after an upgrade to 4.0 because the product documentation plugin is missing

ACP 4.0 serves the online help from the product documentation (`产品文档`) cluster plugin. When that plugin is not deployed, the online help cannot be opened. Its package is listed under **Marketplace Management** > **Upload Packages** > **Cluster Plugins** when you search for `产品文档`.

### Cause 4: the cost page is empty and costs/total returns 401 because of the browser cache

With the billing server on the `global` cluster and ClickHouse on a business cluster, the cost page is empty and `/platform/cost.alauda.io/v1beta1/costs/total?kind=project&step=month&...` returns `401 Unauthorized`. The backend is healthy: ClickHouse works (platform logs on the business cluster display normally), the `slark` logs have no errors, and the ClickHouse Secret used by the billing plugin is correct. The 401 comes from stale data in the browser cache; in a different browser the cost page shows data.

### Cause 5: Data Services plugins or operators are newer than the platform supports

On a platform at ACP 4.3.2, the middleware instance pages in the Data Services view do not open. A private window does not help, so this is not Cause 2. The browser console shows that the plugin code does not match the console shell:

```text
ERROR ChunkLoadError: Loading chunk 9844 failed. (missing: .../frontend-plugins/operator/redis-operator/5.0.1/service/9844.<hash>.js)
ERROR ReferenceError: Cannot access 'As' before initialization
[ Federation Runtime ] Warn Version 1.4.39 from meepo of shared singleton module @alauda-fe/common does not satisfy the requirement of redis which needs 1.4.31
Extension "aiops-base~service" (cluster: global) host version mismatch: required >=4.3.0, current host version 4.1.0
```

The cluster plugin `Alauda Container Platform Data Services Essentials` was at `v4.4.0`, and `redis-operator.v5.0.1` was installed, both newer than the platform supports. Their frontend plugins cannot be loaded by the console of that platform version. Requests that return 404 for `custom-navconfig-dataservices` or for an i18n file such as `/console-i18n/en/meepo.json` appear in the same window but are not what blocks the instance pages.

## Resolution

### Cause 1: Marketplace submenus do nothing on the standby global cluster because modules were not upgraded

1. On the standby `global` cluster, compare installed module versions with the versions of the upgrade target, and check whether `mplugin` holds the newer versions:

   ```bash
   kubectl get minfo | grep -E 'market|platform-registry|sentry'
   kubectl get mplugin | grep -E 'marketplace-central|platform-registry|sentry'
   kubectl get minfo <marketplace-central-minfo> -o jsonpath='{.status.phase}{" "}{.status.version}{" "}{.status.latestVersion}{"\n"}'
   ```

   A module still on its pre-upgrade version, with no newer version in `mplugin`, is missing its package.

2. Push the packages of those modules again to the standby `global` platform with `violet`, using the package files of the target release.

   > **Warning:** Pushing a package publishes its module versions to the platform, where the upgrade can use them, and the affected platform components can change version. Precondition: only for the modules that `minfo` shows still on the old version after the upgrade, with packages of the exact target release, during the upgrade window. Rollback: treat the push as part of the upgrade; undoing it means restoring the pre-upgrade backup.

   ```bash
   violet push <package>.tgz \
     --platform-address "<standby-platform-address>" \
     --platform-username "<username>" \
     --platform-password "<password>"
   ```

   Add the options the release's installation document gives for that package type.

3. `kubectl get minfo` shows the target versions, the plugin JSON requests return 200, and the Marketplace submenus open.

### Cause 2: ChunkLoadError because browser cache entries of same-named plugins from different clusters conflict

Clear the browser cache for the platform site, then reload the page. In Chromium-based browsers, keep the developer tools open, right-click the reload button, and choose **Empty Cache and Hard Reload**, or delete the cached files for the platform address in the browser settings. No platform object changes. If the same chunk keeps failing after a cleared cache or in a private window, continue with Cause 5.

### Cause 3: online help does not open after an upgrade to 4.0 because the product documentation plugin is missing

1. In **Marketplace Management** > **Upload Packages** > **Cluster Plugins**, search for `产品文档` to confirm the package is uploaded. If it is not listed, upload it from the 4.0 release packages first.
2. Install the product documentation cluster plugin from the cluster plugins page, then open the online help again.

### Cause 4: the cost page is empty and costs/total returns 401 because of the browser cache

Open the cost page in another browser or a private window. If it shows data there, clear the cached data for the platform address in the original browser, sign in again, and reload. Check the backend only when the page is also empty in a clean browser:

```bash
kubectl get pods -A | grep -i slark
kubectl logs -n <namespace> <slark-pod> --tail=200 | grep -i -E 'error|401'
```

### Cause 5: Data Services plugins or operators are newer than the platform supports

1. Compare the installed plugin and operator versions with the platform version:

   ```bash
   kubectl get minfo | grep -i -E 'data|redis|kafka|postgres'
   kubectl get csv -A | grep -i -E 'redis|kafka|postgres'
   ```

   On the plugin and operator detail pages, check the compatible platform versions they list.

2. Replace every Data Services plugin and operator that is newer than the platform with the version released for the platform version: `Alauda Container Platform Data Services Essentials` in **Marketplace** > **Cluster Plugins**, and the middleware operators (for example `redis-operator`, `strimzi-kafka-operator`, `postgres-operator`) in **Marketplace** > **OperatorHub**. On ACP 4.3.2 this means Data Services Essentials 4.3 and the matching operator versions.

   > **Warning:** Changing the version of an operator or of Data Services Essentials restarts their controllers, and middleware instances are not reconciled until the new version is running. Precondition: only when the installed version is newer than the platform supports, and the browser console shows the host version or shared module mismatch above. Rollback: install the previous version again from the same page.

3. Reload the console. The middleware instance pages open.

## Diagnostic Steps

1. Open the developer tools on the failing page, **Network** and **Console** tabs, and reload. Note failing `plugin_*.json`, `remoteEntry.mjs`, or chunk requests, their status codes, and any `host version mismatch` or `Federation Runtime` warnings.

2. Repeat in a private window. A page that works there is Cause 2 or Cause 4.

3. On the cluster that serves the page, compare module versions:

   ```bash
   kubectl get minfo
   kubectl get mplugin
   kubectl get ars -A | grep -viE 'Ready|Succeeded|Running' || true
   ```

4. Match the signature:

   ```text
   standby global after upgrade, Marketplace submenus dead, plugin_*.json 404, minfo versions old -> Cause 1
   ChunkLoadError, works after Empty Cache and Hard Reload                                       -> Cause 2
   online help does not open after 4.0, product documentation plugin not installed               -> Cause 3
   cost page empty, costs/total 401, works in another browser                                    -> Cause 4
   ChunkLoadError in a private window too, host version mismatch, plugin newer than the platform  -> Cause 5
   ```

5. A whole menu bar that never loads, or a Data Services navigation without middleware entries, is covered in [Console menu bar or Data Services navigation does not load because of a workload cluster ALB or a credential on ACP](Console_menu_bar_or_Data_Services_navigation_does_not_load_because_of_a_workload_cluster_ALB_or_a_credential_on_ACP.md). Menus missing because of a feature gate or product entry are in [Console menu or feature is missing because a feature gate, plugin, or product entry is off on ACP](Console_menu_or_feature_is_missing_because_a_feature_gate_plugin_or_product_entry_is_off_on_ACP.md).
