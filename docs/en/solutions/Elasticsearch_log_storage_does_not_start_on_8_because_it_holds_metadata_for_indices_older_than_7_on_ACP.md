---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.0.x
  - 4.1.x
  - 4.2.6
---

# Elasticsearch log storage does not start on 8 because it holds metadata for indices older than 7 on ACP

## Issue

During or after a platform upgrade that moves the platform log storage (`cpaas-elasticsearch` in `cpaas-system`) from Elasticsearch 7 to Elasticsearch 8, the Elasticsearch Pods do not start and the log storage component stays abnormal.

The first error seen can be misleading. The Pod events or the status of an auxiliary container may show:

```text
runc create failed: unable to start container process: exec: "sysctl": executable file not found in $PATH: unknown
```

That message does not explain the failure. The log of the main Elasticsearch container shows the real error:

```text
java.lang.IllegalStateException: Cannot start this node because it holds metadata for indices of version [7.17.28] is incompatible. Revert this node to version [7.17.28], and delete any indices with versions earlier than [7.0.0] before upgrading to version [8.19].
```

## Root Cause

### Cause 1: indices created by Elasticsearch 6.x are still present when the cluster moves to 8

Elasticsearch can read indices created by the previous major version only. An index created by 6.x can be opened by 7.x, but not by 8.x. When the log storage still holds indices created by 6.x (typically on a platform that was installed on an older release and upgraded several times), the 8.x process finds their metadata on the data path written by 7.17.28 and refuses to start.

This is a known upgrade issue of the log storage. The workaround is to keep the log storage on Elasticsearch 7 until every index older than 7.0.0 has been reindexed or removed, and only then move to 8.

## Resolution

### Cause 1: indices created by Elasticsearch 6.x are still present when the cluster moves to 8

1. Confirm the error in the main container log (Diagnostic Steps 1 and 2). The error text names version `7.17.28` as the version the data was written with; this means the data path is still in 7.x format and the log storage can be returned to 7.

2. On the `global` cluster, find and back up the log center ModuleInfo of the cluster that runs Elasticsearch:

   ```bash
   kubectl get minfo | grep logcenter | grep <cluster-name>
   kubectl get minfo <logcenter-minfo> -o yaml > /tmp/minfo-logcenter.bak.yaml
   ```

3. Keep Elasticsearch on v7. The steps depend on the platform version.

   > **Warning:** Impact: the log storage is redeployed on Elasticsearch 7 and does not move to 8 in this upgrade. Precondition: only when the main container logs `Cannot start this node because it holds metadata for indices of version [7.x] ... delete any indices with versions earlier than [7.0.0]`. Take the backup from step 2 first. Rollback: remove the keys added below with `kubectl edit minfo <logcenter-minfo>` (and, on 4.1.x, delete the ConfigMap created below).

   **ACP 4.0.x**: edit the ModuleInfo on the `global` cluster:

   ```bash
   kubectl edit minfo <logcenter-minfo>
   ```

   Add the following under `spec`, merged with any `valuesOverride` that already exists:

   ```yaml
   spec:
     valuesOverride:
       ait/chart-alauda-log-center:
         elasticsearch:
           v8Enabled: false
           v8Ready: false
   ```

   **ACP 4.1.x**: first, on a control-plane node of the cluster where Elasticsearch is deployed, create the upgrade ConfigMap:

   ```bash
   kubectl -n cpaas-system create configmap elasticsearch-upgrade-cm --from-literal=upgradeVersion=v7
   ```

   Then, on a control-plane node of the `global` cluster, edit the ModuleInfo:

   ```bash
   kubectl edit minfo <logcenter-minfo>
   ```

   and add under `spec`, merged with any existing `valuesOverride`:

   ```yaml
   spec:
     valuesOverride:
       ait/chart-alauda-log-center:
         elasticsearch:
           v8Enabled: false
   ```

4. Wait until the Elasticsearch Pods are recreated on the 7.x image and are `Running`:

   ```bash
   kubectl -n cpaas-system get pods -o wide | grep cpaas-elasticsearch
   kubectl -n cpaas-system get sts cpaas-elasticsearch -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
   ```

5. On 7.x, set the connection variables and list the indices that were created by 6.x (Diagnostic Step 3), and wait until all indices are `green`. Reindex the 6.x indices whose data must be kept onto new indices, and delete the ones that are outside the log retention.

   > **Warning:** Deleting an index removes its logs permanently. Precondition: the index was created by 6.x (`index.version.created` starting with `6`), it is outside the retention you keep or its data has been reindexed, and it is not a system index such as `.security-*`. Rollback: none without a snapshot.

   ```bash
   curl -s -u "$ES_USER:$ES_PASS" -X DELETE "http://$ES_SVC:9200/<old-index-1>,<old-index-2>"
   ```

6. Move to Elasticsearch 8 only after no index created before 7.0.0 remains. Re-run Diagnostic Step 3 first; it must return nothing for the log indices.

## Diagnostic Steps

1. Find the failing Pod and read the main container, not the auxiliary containers:

   ```bash
   kubectl -n cpaas-system get pods | grep cpaas-elasticsearch
   kubectl -n cpaas-system get pod <es-pod> -o jsonpath='{range .spec.initContainers[*]}{.name}{" (init)\n"}{end}{range .spec.containers[*]}{.name}{"\n"}{end}'
   kubectl -n cpaas-system logs <es-pod> -c cpaas-elasticsearch --tail=100
   kubectl -n cpaas-system logs <es-pod> -c cpaas-elasticsearch --previous --tail=100
   ```

   `Cannot start this node because it holds metadata for indices of version [7.17.28] ... delete any indices with versions earlier than [7.0.0] before upgrading to version [8.19]` confirms Cause 1. An `exec: "sysctl": executable file not found in $PATH` line belongs to another container and is not the cause.

2. Check which image the StatefulSet runs:

   ```bash
   kubectl -n cpaas-system get sts cpaas-elasticsearch -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
   ```

   An 8.x image together with the error above matches this article. If instead a 7.x process logs `cannot downgrade a node from version [8.x]` or reports the data path as not compatible with 7.x, the data has already been written by 8 and must not be returned to 7; do not apply step 3.

3. When Elasticsearch is running on 7.x, list the version each index was created with:

   ```bash
   ES_SVC=$(kubectl -n cpaas-system get svc cpaas-elasticsearch -o jsonpath='{.spec.clusterIP}')
   ES_USER=$(kubectl -n cpaas-system get secret elasticsearch-basic-auth -o jsonpath='{.data.username}' | base64 -d)
   ES_PASS=$(kubectl -n cpaas-system get secret elasticsearch-basic-auth -o jsonpath='{.data.password}' | base64 -d)
   curl -s -u "$ES_USER:$ES_PASS" "http://$ES_SVC:9200/_all/_settings/index.version.created" \
     | jq -r 'to_entries[] | "\(.key) \(.value.settings.index.version.created)"' | awk '$2 ~ /^6/'
   curl -s -u "$ES_USER:$ES_PASS" "http://$ES_SVC:9200/_cluster/health?filter_path=status"
   ```

   Every line printed by the first query is an index created by 6.x that blocks the move to 8. The second query must return `green` before the move.

4. If the remaining metadata is a system feature migration, inspect the aliases and migration status before choosing whether to retain or remove any index:

   ```http
   GET _cat/aliases/.security*?v
   GET /_migration/system_features
   ```

   When the migration status identifies pending system-feature metadata, run the migration request supported by the Elasticsearch version:

   ```http
   POST /_migration/system_features
   ```

   In the confirmed upgrade path, this request changed the reported Elasticsearch version to `7.17.28`. Check the version and the remaining 6.x indices again before proceeding to Elasticsearch 8. If 6.x indices remain, reindex or delete them according to step 5; do not delete `.security-*` indices.
