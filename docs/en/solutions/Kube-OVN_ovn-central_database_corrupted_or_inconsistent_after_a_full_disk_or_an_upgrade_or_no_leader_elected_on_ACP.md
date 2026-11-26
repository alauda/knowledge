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

# Kube-OVN ovn-central database corrupted or inconsistent after a full disk or an upgrade, or no leader elected, on ACP

Related articles: [Kube-OVN ovn-central does not recover after a master is replaced, reinstalled or rebuilt on ACP](Kube-OVN_ovn-central_does_not_recover_after_a_master_is_replaced_reinstalled_or_rebuilt_on_ACP.md), [Kube-OVN ovn-central restarts or readiness flaps, controller CPU, kube-ovn-monitor port 10661 and full disks on ACP](Kube-OVN_ovn-central_restarts_or_readiness_flaps_controller_CPU_kube-ovn-monitor_port_10661_and_full_disks_on_ACP.md).

## Issue

The OVN northbound (NB) or southbound (SB) database that `ovn-central` keeps in `/etc/origin/ovn` on the masters is damaged:

- After a host's storage filled up, `ovn-central` on that node does not start, and its log says `ovsdb error: error reading record <n> from OVN_Northbound log: record <n> advances commit index to <x+1> but last log index is <x>`.
- After an upgrade, `kube-ovn-pinger` is stuck in `Init:0/1` on two of three nodes, and `kubectl ko sb status` on one member reports `status: ovsdb error: inconsistent data`.
- Updating Pods fails, many Pods sit in `ContainerCreating` with `FailedCreatePodSandbox ... request ip return 500 configure nic failed ... network not ready after 200 ping`, all three `ovn-central` Pods are `0/1`, and the `ovn-central` Deployment is found at `0` replicas.

## Root Cause

### Cause 1: one member's NB and SB files are corrupted after its disk filled up

When the host runs out of storage, the RAFT log of each database on that node can end with a commit index one entry beyond the last entry written. After the disk is cleaned, that node's `ovn-central` still fails:

```text
ovsdb-server: ovsdb error: error reading record 18882 from OVN_Northbound log: record 18882 advances commit index to 2788021 but last log index is 2788020
ovsdb error: error reading record 6066 from OVN_Southbound log: record 6066 advances commit index to 2675999 but last log index is 2675998
fatal_signal|WARN|terminating with signal 14 (Alarm clock)
ovn-northd is not running
```

Connections to `unix:/var/run/ovn/ovnnb_db.sock` and `unix:/var/run/ovn/ovnsb_db.sock` are refused. Older Kube-OVN versions (for example `v1.6.2`) are fragile here. The other two members keep running and can serve as the source for rebuilding the damaged one.

### Cause 2: the SB database of one member is inconsistent after an upgrade

After an upgrade, the CNI log for the stuck Pods repeats `configure nic eth0 for pod <pod>/kube-system failed: ovs interface <id>_h is not ready after 30s`, `rollback ovs port success`, `rollback veth success` and `Outgoing response POST /api/v1/add with 500 status code`, and `ovn-controller` logs `Invalid Geneve tunnel metadata on bridge br-int while processing arp,...`. All three `ovn-central` Pods are `1/1 Running` on the expected image, but `kubectl ko sb status` on the SB leader reports `status: ovsdb error: inconsistent data`. Restarting the `ovn-central` Pod on that node moves SB leadership to another member (the term goes up by one), and both `kubectl ko sb status` and `kubectl ko nb status` then report `status: ok`. Why the database became inconsistent was not determined.

### Cause 3: no leader can be elected because the SB database is corrupted, and the automatic recovery left ovn-central at 0 replicas

All three `ovn-central` Pods are `0/1 Running`, the `ovn-nb`, `ovn-northd` and `ovn-sb` endpoints are empty, and the `ovn-northd` log repeats `clustered database server is not cluster leader; trying another server` and `connection attempt timed out`, while the northd lock keeps switching between `lock acquired. This ovn-northd instance is now active.` and `lock lost. This ovn-northd instance is now on standby.`. Two faults can be stacked:

- The `kube-apiserver` loopback certificate has expired on some masters. Their `kube-apiserver` containers have been up for more than a year, and that certificate is valid for one year by default; restarting the containers renews it.
- The SB database file is corrupted. A monitor component runs an automatic database recovery when it detects an `ovn-central` failure: it scales `ovn-central` to `0`, performs the recovery, and scales it back to `3`. When that recovery fails, the replicas are never restored.

## Resolution

### Cause 1: one member's NB and SB files are corrupted after its disk filled up

Only when one member logs `advances commit index to ... but last log index is ...` and the other members are healthy. Free the disk, move the damaged node's database files away, and delete that node's `ovn-central` Pod; the new Pod rejoins the cluster and copies the data from the healthy members.

> **Warning:** Do this on the damaged node only. Moving the files on a healthy member, or on two members at once, can lose the RAFT majority and stop the OVN database. Keep the moved files until the member is back in sync; roll back by moving them back and deleting the Pod again.

```bash
kubectl -n kube-system get pod -l app=ovn-central -o wide
kubectl -n kube-system logs <failing-ovn-central-pod> -c ovn-central --tail=100 | grep -E 'advances commit index|error reading record'
kubectl ko nb status
kubectl ko sb status
df -h /
# on the damaged node only:
mv /etc/origin/ovn/ovnnb_db.db /tmp/
mv /etc/origin/ovn/ovnsb_db.db /tmp/
kubectl -n kube-system delete pod <ovn-central-pod-on-damaged-node>
```

### Cause 2: the SB database of one member is inconsistent after an upgrade

Only when one member reports `ovsdb error: inconsistent data` and the others report `status: ok`. Restart the `ovn-central` Pod on that node and check again.

> **Warning:** Restarting one `ovn-central` member briefly reduces database redundancy and, if it is the leader, triggers an election. Restart one member at a time and wait for it to rejoin.

```bash
kubectl get pod -n kube-system -l app=ovn-central -o yaml | grep -w image:
kubectl ko nb status
kubectl ko sb status
kubectl -n kube-system exec <ovn-central-pod> -- ovs-appctl -t /var/run/ovn/ovnsb_db.ctl cluster/status OVN_Southbound
kubectl -n kube-system delete pod <ovn-central-pod-with-errors>
kubectl ko sb status
```

### Cause 3: no leader can be elected because the SB database is corrupted, and the automatic recovery left ovn-central at 0 replicas

1. Check the API server containers on the masters. A container that has been up for more than a year carries an expired loopback certificate. On a Docker-runtime master:

   > **Warning:** Removing the `kube-apiserver` container restarts the API server on that master; kubelet recreates it from the static Pod manifest. Do one master at a time and wait until it answers before the next. There is nothing to roll back.

   ```bash
   docker ps | grep k8s_kube-apiserver_
   docker ps | grep k8s_kube-apiserver_ | awk '{print $1}' | xargs docker rm -f
   curl -k -s -o /dev/null -w '%{http_code}\n' https://127.0.0.1:6443/healthz
   ```

2. Find the monitor workload that runs the automatic recovery and record its replica count, then confirm the election signature:

   ```bash
   kubectl -n kube-system get deploy | grep -E 'ovn-central|monitor'
   kubectl -n kube-system get deploy ovn-central -o jsonpath='{.spec.replicas}{"\n"}'
   kubectl -n kube-system logs deploy/ovn-central --tail=100 | grep -E 'not cluster leader|lock (acquired|lost)'
   ```

3. Move the SB database aside on every master and bring `ovn-central` back.

   > **Warning:** Moving the SB database aside on every master discards the southbound data; `ovn-northd` rebuilds it from the NB database, each node's `ovn-controller` registers its chassis again, and Pod networking is disrupted until that finishes. Only when no leader can be elected, the NB database is intact, and the corruption is in the SB file. Do not move the NB database. Stop the monitor first, or its automatic recovery fights the manual one. Keep the moved files; moving them back with `ovn-central` at `0` returns the corrupted state.

   ```bash
   kubectl -n kube-system scale deploy <monitor-deployment> --replicas=0
   kubectl -n kube-system scale deploy ovn-central --replicas=0
   # on each master:
   ls -l /etc/origin/ovn/
   mv /etc/origin/ovn/ovnsb_db.db /root/ovnsb_db.db.bak
   # from a master:
   kubectl -n kube-system scale deploy ovn-central --replicas=3
   kubectl -n kube-system get pod -l app=ovn-central -o wide -w
   kubectl ko sb status
   kubectl -n kube-system scale deploy <monitor-deployment> --replicas=1
   ```

   Use the SB file name that `ls` shows if it differs. Stop the watch once all three Pods are Ready.

4. Confirm Pod networking through the join addresses:

   ```bash
   kubectl get ips | grep -w join | awk '{print $1}'
   ping -c 3 <join-ip>
   ```

## Diagnostic Steps

```bash
kubectl -n kube-system get pod -l app=ovn-central -o wide
kubectl -n kube-system get deploy ovn-central
kubectl -n kube-system get endpoints ovn-nb ovn-sb ovn-northd
kubectl -n kube-system get pod -l ovn-nb-leader=true -o wide
kubectl -n kube-system get pod -l ovn-sb-leader=true -o wide
kubectl -n kube-system logs <ovn-central-pod> --tail=200
kubectl ko nb status
kubectl ko sb status
```

`kubectl ko nb status` and `kubectl ko sb status` print each member's RAFT role, term and status.

- One member failing after a full disk with `advances commit index to ... but last log index is ...`, two members healthy: Cause 1.
- `status: ovsdb error: inconsistent data` on one member right after an upgrade, with `ovs interface ... is not ready after 30s` in the CNI log: Cause 2.
- Empty `ovn-nb`, `ovn-sb` and `ovn-northd` endpoints, `not cluster leader; trying another server` in the northd log, and `ovn-central` at `0` replicas: Cause 3.
- A member list that still names a reinstalled master, or OVN that does not start after the masters were rebuilt: see the replacement article in the Related articles.
- `failed to connect to "ssl:<ip>:6641" (Connection refused)` only in the startup lines, with all members Ready afterwards and one leader per database: normal startup, not database damage.
