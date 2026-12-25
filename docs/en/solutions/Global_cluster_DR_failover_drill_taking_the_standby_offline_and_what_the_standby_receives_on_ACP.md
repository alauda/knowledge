---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.0.x
  - 4.2.x
---

# Global cluster DR: failover drill, taking the standby offline, and what the standby receives on ACP

## Issue

A platform with a primary and a standby global cluster on Alauda Container Platform needs to run a disaster-recovery drill or a real failover, needs to take the standby out of the pair, or needs to know which changes reach the standby. Typical questions:

- There is no drill plan. The standby global cluster should take over when the primary is broken; the primary is reached through the platform domain and the standby through its VIP. What has to be done on failover, and how is reverse synchronization prevented after the primary recovers?
- The standby global cluster is to be taken offline before an upgrade (for example on the path 4.0.12 to 4.2.6) and relocated later. Is uninstalling the etcd synchronization plugin enough?
- If the platform `admin` password is changed on the primary global cluster, does the standby receive the change?
- On 4.2.2, do registry center settings and added alert metrics have to be configured again on the standby?
- DevOps pipelines are in use, with credentials in the `cpaas-system-global-credentials` namespace. Are they covered by global DR?

Global DR synchronizes the etcd data of the primary global cluster to the standby global cluster. The platform is built on CRDs, and apart from log and monitoring data, its data is stored in etcd. Storage outside etcd, such as a registry or chartmuseum deployed on the global cluster, is not covered, and neither are logs, monitoring data, audit records, or events. The product documentation topic "Global Cluster Disaster Recovery" describes the topology and the full disaster recovery process.

## Root Cause

### Cause 1: a failover needs manual steps on the VIP layer and on the standby

The standby does not take over by itself. The **Alauda Container Platform etcd Synchronizer** plugin runs on the standby global cluster and reads etcd data from the primary through port `2379`. A failover therefore consists of: verifying that the standby is consistent with the primary, uninstalling the etcd Synchronizer, removing the `2379` forwarding from both VIPs (so that no synchronization starts in either direction when Pods restart after the primary recovers), switching the platform domain to the standby VIP, and restarting the components on the new primary that cache state: Elasticsearch log storage, VictoriaMetrics monitoring, and `cluster-transformer`.

Uninstalling the etcd Synchronizer while the standby is missing data that the primary holds can make owner references resolve incorrectly, and workload-cluster node `Machine` objects may be deleted (on Alauda OS clusters this destroys the backing virtual machine). The consistency check is therefore part of the procedure, not optional.

### Cause 2: taking the standby global cluster offline means uninstalling the etcd Synchronizer, then shutting the standby down

To remove the standby from the pair before an upgrade, uninstall the etcd Synchronizer plugin and then shut down the standby global cluster. The same consistency precondition as in Cause 1 applies to the uninstall.

### Cause 3: a platform admin password change on the primary reaches the standby

Platform account data such as the `admin` password is stored in etcd, and DR synchronizes the global cluster's etcd data to the standby, so a password change made on the primary is carried over.

### Cause 4: on 4.2.2, registry center settings and alert metrics are configured on the primary only

On ACP 4.2.2, registry center configuration and alert metric changes made on the primary global cluster do not need to be repeated on the standby. Changes that are not synchronized (installed plugins, feature gates, platform component YAML edits, OperatorHub installs) are listed in Cause 4 of [etcd-sync check reports localMissedKeys or localSurplusKeys, or what a primary/standby global pair replicates on ACP](./etcd-sync_check_reports_localMissedKeys_or_localSurplusKeys_or_what_a_primary_standby_global_pair_replicates_on_ACP.md).

### Cause 5: global DR does not cover DevOps pipelines or cpaas-system-global-credentials

The platform-level DR capability covers the global cluster. It does not cover DevOps pipelines or the credentials in the `cpaas-system-global-credentials` namespace, and there is no DevOps-specific DR procedure.

## Resolution

### Cause 1: a failover needs manual steps on the VIP layer and on the standby

Follow "Disaster Recovery Process" in the product documentation topic "Global Cluster Disaster Recovery" for your platform version. The outline:

1. Before a drill, take an etcd backup on both global clusters and save the VIP and load balancer configuration you are about to change.
2. Verify data consistency of the standby with the sync check (see the etcd-sync article linked in Cause 4). On both clusters, confirm that no `Machine` is in a non-running state:

   ```bash
   kubectl get machines.platform.tkestack.io
   ```

   If the check reports missing or surplus keys, or a `Machine` is not running, stop and resolve that first.

3. Uninstall **Alauda Container Platform etcd Synchronizer** from the standby global cluster: open the standby Web Console through its VIP, **Administrator** > **Marketplace** > **Cluster Plugins**, select the `global` cluster, and uninstall the plugin.

   > **Warning:** Uninstalling the etcd Synchronizer stops synchronization, and uninstalling it while the standby is inconsistent can delete workload-cluster `Machine` objects. Precondition: step 2 found no missing or surplus keys and no non-running `Machine`. Rollback: install and configure the plugin again as in the product documentation.

4. Remove the `2379` forwarding from both VIPs. For a self-managed Nginx in front of the clusters:

   ```bash
   sudo cp -a /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bak-$(date +%Y%m%d%H%M)
   sudo grep -n '2379' /etc/nginx/nginx.conf
   ```

   > **Warning:** Removing the `2379` forwarding cuts the etcd path through that VIP. Precondition: a planned failover or drill, both etcd backups exist, and the change is made on both the primary-side and the standby-side VIP. Rollback: restore the saved `nginx.conf` (or the saved load balancer listener) and reload.

   Delete the `2379` `server`/`upstream` lines that `grep` found, on both sides, then check and reload:

   ```bash
   sudo nginx -t && sudo nginx -s reload
   nc -vz -w 3 <global-vip> 2379   # should now fail on each VIP
   ```

   For a hardware or cloud load balancer, remove the `2379` listener or pool member from both VIPs.

5. Switch the platform domain DNS to the standby VIP, and verify resolution from inside the cluster:

   ```bash
   kubectl exec -it -n cpaas-system deployments/sentry -- nslookup <platform-domain>
   ```

6. On the new primary (the former standby), restart the installed components that cache state:

   > **Warning:** These restarts interrupt log queries, monitoring queries, alert evaluation, and the functions served by `cluster-transformer` until the Pods are Ready. Precondition: after the domain switch, on the cluster that is taking over. Rollback: none needed; the controllers recreate the Pods.

   ```bash
   kubectl delete po -n cpaas-system -l service_name=cpaas-elasticsearch
   kubectl delete po -n cpaas-system -l 'service_name in (alertmanager,vmselect,vminsert)'
   kubectl delete po -n cpaas-system -l service_name=cluster-transformer
   ```

   If workload clusters send monitoring data to the primary, also restart `warlock` in each workload cluster (`kubectl delete po -n cpaas-system -l service_name=warlock`).

7. Clear the browser cache and confirm that the platform page is served by the former standby.

### Cause 2: taking the standby global cluster offline means uninstalling the etcd Synchronizer, then shutting the standby down

1. Verify consistency and the `Machine` objects as in Cause 1, step 2.
2. Uninstall **Alauda Container Platform etcd Synchronizer** from the standby global cluster as in Cause 1, step 3 (same Warning). The product documentation topic "Upgrade Global Clusters in a DR Environment" uses the same uninstall before upgrading.
3. Confirm that the synchronization Pods are gone:

   ```bash
   kubectl get pods -A | grep -E 'etcd-sync|etcd-mirror'
   ```

4. Shut down the standby global cluster nodes.

   > **Warning:** After shutdown the platform has no standby global cluster until DR is set up again. Precondition: the platform domain resolves to the primary VIP and the etcd Synchronizer is uninstalled. Rollback: start the standby nodes and configure DR again following the product documentation.

### Cause 3: a platform admin password change on the primary reaches the standby

Change the password on the primary only. To confirm, log in to the standby global cluster through its VIP with the new password.

### Cause 4: on 4.2.2, registry center settings and alert metrics are configured on the primary only

Configure registry center settings and alert metrics on the primary global cluster. Repeat on the standby only the changes the etcd-sync article lists as not synchronized.

### Cause 5: global DR does not cover DevOps pipelines or cpaas-system-global-credentials

Plan backup and recovery of DevOps pipelines and of the credentials in `cpaas-system-global-credentials` separately; global DR does not carry them.

## Diagnostic Steps

1. Identify which global cluster is serving and where the platform domain resolves:

   ```bash
   nslookup <platform-domain>
   kubectl get nodes -o wide
   ```

2. Check the synchronization components before and after a drill:

   ```bash
   kubectl get pods -A | grep -E 'etcd-sync|etcd-mirror'
   ```

3. After failover, check the components restarted in Cause 1:

   ```bash
   kubectl get pods -n cpaas-system | grep -iE 'elasticsearch|alertmanager|vmselect|vminsert|cluster-transformer'
   ```

4. Match the question:
   - Drill or failover steps, `2379` forwarding, reverse synchronization: Cause 1.
   - Taking the standby offline, for example before an upgrade: Cause 2.
   - Accounts or passwords changed on the primary: Cause 3.
   - Registry center settings or alert metrics on 4.2.2: Cause 4.
   - DevOps pipelines and `cpaas-system-global-credentials`: Cause 5.
