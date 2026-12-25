---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "3.18"
  - "4.0"
  - "4.2"
  - "4.3"
---

# Kube-OVN ovn-central does not recover after a master is replaced, reinstalled or rebuilt on ACP

Related articles: [Kube-OVN ovn-central database corrupted or inconsistent after a full disk or an upgrade, or no leader elected, on ACP](Kube-OVN_ovn-central_database_corrupted_or_inconsistent_after_a_full_disk_or_an_upgrade_or_no_leader_elected_on_ACP.md), [Kube-OVN ovn-central restarts or readiness flaps, controller CPU, kube-ovn-monitor port 10661 and full disks on ACP](Kube-OVN_ovn-central_restarts_or_readiness_flaps_controller_CPU_kube-ovn-monitor_port_10661_and_full_disks_on_ACP.md).

## Issue

After a master (control-plane) node was replaced, reinstalled or rebuilt, OVN does not come back:

- `ovn-central` stays abnormal and does not heal, and many Pods go down.
- `ovn-central` events show `Readiness probe failed: ovn-northd is not running`, `Liveness probe failed: ovn-northd is not running` and `Back-off restarting failed container ovn-central`.
- New Pods fail with `request ip return 500 no address allocated to pod <namespace>/<pod> provider ovn, please see kube-ovn-controller logs to find errors`.
- After a master was replaced with a new address, `ovn-central` on the replacement master stays `0/1 CrashLoopBackOff`, its container log reports `ERROR! host ip <new-master-ip> not in env NODE_IPS <master-ip-1>,<master-ip-2>,<master-ip-3>`, and only two `ovn-central` members run, so the OVN NB and SB databases form a two-member cluster.

`ovn-central` is a Deployment in `kube-system`, normally three replicas on the masters (node selector `kube-ovn/role=master`). It keeps the OVN northbound (NB) and southbound (SB) databases on the host, usually as `ovnnb_db.db` and `ovnsb_db.db` in `/etc/origin/ovn`, and its `NODE_IPS` environment variable lists its members. Choose the cause by what changed and how many members are damaged; cleaning one member while two are healthy is a different, safer procedure (see the corruption article in the Related articles).

## Root Cause

### Cause 1: the OVN member list still names the removed master

After a master is reinstalled (for example an immutable-OS master) or replaced, `ovn-central`, `ovs-ovn` and `kube-ovn-controller` still carry the removed machine's address in their environment (`NODE_IPS`, `OVN_DB_IPS` or a similar variable), and the OVN NB and SB Raft clusters still list the removed master as a member. The remaining members do not form one cluster and `ovn-central` splits. When the replacement master has a new address, its `ovn-central` Pod cannot start: its host address is not in `NODE_IPS`, and the two surviving members continue as a two-member database cluster. The same stale list shows up as `request ip return 500 no address allocated to pod ... provider ovn` after a control node was replaced, with the OVN database address list still showing the old node's IP. A platform reconciler (`sentry`) restores the old member list if it is not stopped while the environment is edited. Where the platform generates a component from a platform resource, the corrected environment persists only after that resource is updated as well; otherwise the next reconcile restores the old values.

### Cause 2: ovn-central cannot heal itself after a master node replacement

After a master node replacement, `ovn-central` stays abnormal and does not recover. Why it does not heal was not determined. It recovers when one node's clustered NB and SB databases are converted to standalone databases, the old database files are moved away on every `ovn-central` node, and `ovn-central` is started again from the standalone copy.

### Cause 3: OVN does not start after the masters of the global cluster were rebuilt

After the global masters were rebuilt, the `ovn-central` Pods report `ovn-northd is not running` probe failures and the container log shows:

```text
ovn-northd is not running
ovnnb_db is not running
ovnsb_db is not running
fatal_signal|WARN|terminating with signal 14 (Alarm clock)
Waiting for OVN_Northbound to come up
Waiting for OVN_Southbound to come up
```

`ovsdb-nb` connects to `unix:/var/run/ovn/ovnnb_db.sock` and terminates with signal 14, and `ovsdb-sb` does the same. After the rebuild, the existing database under `/etc/origin/ovn` is no longer usable, and the OVN database has to be reset.

## Resolution

### Cause 1: the OVN member list still names the removed master

1. Find the reconciler and the variables that still name the removed address:

   ```bash
   kubectl get deploy,sts -A | grep -i sentry
   kubectl -n kube-system set env deploy/ovn-central --list
   kubectl -n kube-system set env ds/ovs-ovn --list
   kubectl -n kube-system set env deploy/kube-ovn-controller --list
   kubectl -n kube-system get deploy ovn-central -o jsonpath='{range .spec.template.spec.volumes[*]}{.name}{"\t"}{.hostPath.path}{"\n"}{end}'
   kubectl get nodes -o wide
   ```

2. Scale the reconciler to zero, then edit only the retired address out of the variable that lists it, in all three workloads. The variable name differs between builds; change the one whose value still lists the old node.

3. If two `ovn-central` members are healthy, the replacement master is up, and only the Raft member list and the environment still name the retired master, remove that member from both databases, correct the environment, and restart `ovn-central`. The database files do not need to be deleted.

   > **Warning:** `cluster/kick` removes that server from the OVN Raft cluster immediately, and editing the environment or restarting `ovn-central` rolls the Pods and can move the leader. After the master change, restarting `ovn-central` also makes the OVN DaemonSet update and the CNI Pods restart, which briefly interrupts network traffic; run this step in a maintenance window. Precondition: `cluster/status` of both databases lists the retired master by its server id, the other two members report `cluster member` with one leader, the retired master's server id is identified, and a maintenance window is available. Kick only the retired master's id; removing a live member can lose the OVN quorum. Rollback: copy the database files aside first and restore the copies on every member if a quorum cannot be formed, then start `ovn-central` again.

   ```bash
   kubectl -n kube-system get pod -l app=ovn-central -o wide
   # on every surviving master, in the hostPath printed above (often /etc/origin/ovn):
   cp -a ovnnb_db.db ovnnb_db.db.bak && cp -a ovnsb_db.db ovnsb_db.db.bak
   kubectl -n kube-system exec <ovn-central-pod> -- ovs-appctl -t /var/run/ovn/ovnnb_db.ctl cluster/status OVN_Northbound
   kubectl -n kube-system exec <ovn-central-pod> -- ovs-appctl -t /var/run/ovn/ovnnb_db.ctl cluster/kick OVN_Northbound <old-master-server-id>
   kubectl -n kube-system exec <ovn-central-pod> -- ovs-appctl -t /var/run/ovn/ovnsb_db.ctl cluster/status OVN_Southbound
   kubectl -n kube-system exec <ovn-central-pod> -- ovs-appctl -t /var/run/ovn/ovnsb_db.ctl cluster/kick OVN_Southbound <old-master-server-id>
   ```

   Update the environment in every workload whose variable still lists the retired address (for example `NODE_IPS` in `deploy/ovn-central`, `ds/ovs-ovn` and `deploy/kube-ovn-controller`). Where the platform generates a component from a platform resource, update that resource as well.

   ```bash
   kubectl -n kube-system set env deploy/ovn-central NODE_IPS=<master-ip-1>,<master-ip-2>,<master-ip-3>
   kubectl -n kube-system set env ds/ovs-ovn --list | grep -i -E 'NODE_IPS|OVN_DB_IPS'
   kubectl -n kube-system set env deploy/kube-ovn-controller --list | grep -i -E 'NODE_IPS|OVN_DB_IPS'
   ```

   Restart `ovn-central` and check that both databases list only the current masters. During startup the `ovn-central` Pods can stay in `waitready` for a short time while the OVN DaemonSet updates and the CNI Pods restart; this is expected:

   ```bash
   # a short waitready state is expected while the OVN DaemonSet and CNI Pods restart
   kubectl -n kube-system rollout restart deployment/ovn-central
   kubectl -n kube-system rollout status deployment/ovn-central
   kubectl -n kube-system get pod -l app=ovn-central -o wide
   kubectl -n kube-system exec <ovn-central-pod> -- ovs-appctl -t /var/run/ovn/ovnnb_db.ctl cluster/status OVN_Northbound
   kubectl -n kube-system exec <ovn-central-pod> -- ovs-appctl -t /var/run/ovn/ovnsb_db.ctl cluster/status OVN_Southbound
   ```

4. If the members still do not form one cluster, rebuild the database from the remaining members.

   > **Warning:** Scaling `ovn-central` and `kube-ovn-controller` to zero stops IP allocation and the OVN databases. Existing flows can keep passing, but new Pods and NetworkPolicy changes do not work until they are scaled back. Deleting the database files is irreversible without the copies taken first. Precondition: the removed node's address is identified, you have console access to every surviving master, and a maintenance window. Roll back by restoring `ovnnb_db.db.bak` and `ovnsb_db.db.bak` and scaling up again. A running reconciler overwrites the environment edits.

   ```bash
   kubectl -n kube-system get deploy ovn-central kube-ovn-controller -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.spec.replicas}{"\n"}{end}'
   kubectl -n kube-system scale deploy/ovn-central --replicas=0
   kubectl -n kube-system scale deploy/kube-ovn-controller --replicas=0
   # on each surviving master, in the hostPath printed above (often /etc/origin/ovn):
   cp -a ovnnb_db.db ovnnb_db.db.bak && cp -a ovnsb_db.db ovnsb_db.db.bak
   rm -f ovnnb_db.db ovnsb_db.db
   kubectl -n kube-system scale deploy/ovn-central --replicas=<previous-replicas>
   kubectl -n kube-system scale deploy/kube-ovn-controller --replicas=<previous-replicas>
   ```

5. Start the reconciler again only after the centrals are Ready and agree on one leader:

   ```bash
   kubectl ko nb status
   kubectl ko sb status
   ```

### Cause 2: ovn-central cannot heal itself after a master node replacement

Only when `ovn-central` stays broken after a replacement and cleaning a single damaged member is not possible.

> **Warning:** This replaces the OVN database cluster with one node's copy; changes that exist only on other members are lost, and while `ovn-central` is at zero no Pod gets an address. Use a maintenance window with console access to every `ovn-central` node. Keep every moved file: rollback is putting the original `ovnnb_db.db` and `ovnsb_db.db` back on every node and scaling up again.

1. Record the replica count, the image and the nodes, then scale `ovn-central` to zero.
2. Pick as operating node the node whose IP is first in `NODE_IPS`.
3. On that node, start a container from the `ovn-central` image with `/etc/origin/ovn` mounted and convert the databases. If the database on that node is corrupted, copy the file from a healthy node first.
4. On every `ovn-central` node, move the old database files out of `/etc/origin/ovn`.
5. On the operating node, put the standalone files in place under the original names and scale `ovn-central` back up.

```bash
kubectl -n kube-system get pod -l app=ovn-central -o wide
kubectl -n kube-system get deploy ovn-central -o jsonpath='{.spec.replicas} {.spec.template.spec.containers[0].image}{"\n"}'
kubectl -n kube-system set env deploy/ovn-central --list | grep NODE_IPS
kubectl -n kube-system scale deployment ovn-central --replicas=0
# on the operating node (docker run or nerdctl run, whichever the node has):
docker run -it --rm -v /etc/origin/ovn:/etc/ovn <ovn-central-image> bash
cd /etc/ovn
ovsdb-tool cluster-to-standalone ovnnb_db_standalone.db ovnnb_db.db
ovsdb-tool cluster-to-standalone ovnsb_db_standalone.db ovnsb_db.db
exit
# on every ovn-central node:
mv /etc/origin/ovn/ovnnb_db.db /tmp/
mv /etc/origin/ovn/ovnsb_db.db /tmp/
# on the operating node only:
mv /etc/origin/ovn/ovnnb_db_standalone.db /etc/origin/ovn/ovnnb_db.db
mv /etc/origin/ovn/ovnsb_db_standalone.db /etc/origin/ovn/ovnsb_db.db
kubectl -n kube-system scale deployment ovn-central --replicas=<previous-replicas>
```

Convert and move only the database (NB or SB) that is broken if the other is healthy.

### Cause 3: OVN does not start after the masters of the global cluster were rebuilt

Only after a master rebuild, with `ovn-northd is not running` probe failures and `terminating with signal 14 (Alarm clock)` for both `ovsdb-nb` and `ovsdb-sb`. Reset the OVN database and restart `ovn-controller` on the nodes.

> **Warning:** Deleting the database files removes all OVN NB and SB state. `kube-ovn-controller` rebuilds logical switches and ports from the Kubernetes resources, and Pod networking across the cluster is disrupted until that finishes and every node's `ovn-controller` has resynchronized. The delete is irreversible except from the backup. Do not use it when only one member is corrupted and the others are healthy.

```bash
kubectl -n kube-system scale deployment ovn-central --replicas=0
# on every ovn-central node:
mkdir -p /root/ovn-db-backup && cp -a /etc/origin/ovn/. /root/ovn-db-backup/
rm -f /etc/origin/ovn/ovnnb_db.db /etc/origin/ovn/ovnsb_db.db
kubectl -n kube-system scale deployment ovn-central --replicas=<previous-replicas>
kubectl -n kube-system rollout restart ds/ovs-ovn
kubectl -n kube-system rollout status ds/ovs-ovn
```

## Diagnostic Steps

Count the healthy members and read the member list first; the repair depends on it.

```bash
kubectl -n kube-system get pod -l app=ovn-central -o wide
kubectl -n kube-system get pod -l ovn-nb-leader=true -o wide
kubectl -n kube-system get pod -l ovn-sb-leader=true -o wide
kubectl -n kube-system describe pod <ovn-central-pod> | grep -E 'Readiness|Liveness'
kubectl -n kube-system logs <ovn-central-pod> --tail=200
kubectl ko nb status
kubectl ko sb status
kubectl -n kube-system exec <ovn-central-pod> -- ovs-appctl -t /var/run/ovn/ovnnb_db.ctl cluster/status OVN_Northbound
kubectl -n kube-system exec <ovn-central-pod> -- ovs-appctl -t /var/run/ovn/ovnsb_db.ctl cluster/status OVN_Southbound
kubectl -n kube-system set env deploy/ovn-central --list | grep -i -E 'NODE_IPS|OVN_DB_IPS'
kubectl get nodes -o wide
```

- An address in `NODE_IPS` or `OVN_DB_IPS` that no current master has, after a reinstall or replacement, or `no address allocated to pod` with the old IP still listed: Cause 1.
- `ERROR! host ip <address> not in env NODE_IPS ...` on the `ovn-central` Pod of a replacement master, or `cluster/status` still listing a removed master while the other two members are healthy: Cause 1.
- The member list is correct, and the members still cannot form a cluster after a replacement: Cause 2.
- Rebuilt global masters, both `ovsdb-nb` and `ovsdb-sb` ending with signal 14: Cause 3.
- One member failing with `advances commit index ... but last log index is ...` while two are healthy, `ovsdb error: inconsistent data` after an upgrade, or empty `ovn-nb`/`ovn-sb`/`ovn-northd` endpoints with `ovn-central` at zero replicas: see the corruption article in the Related articles.
