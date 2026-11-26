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

# Kube-OVN ovn-central restarts or readiness flaps, controller CPU, kube-ovn-monitor port 10661 and full disks on ACP

Related articles: [Kube-OVN ovn-central does not recover after a master is replaced, reinstalled or rebuilt on ACP](Kube-OVN_ovn-central_does_not_recover_after_a_master_is_replaced_reinstalled_or_rebuilt_on_ACP.md), [Kube-OVN ovn-central database corrupted or inconsistent after a full disk or an upgrade, or no leader elected, on ACP](Kube-OVN_ovn-central_database_corrupted_or_inconsistent_after_a_full_disk_or_an_upgrade_or_no_leader_elected_on_ACP.md).

## Issue

The Kube-OVN control plane components in `kube-system` (`ovn-central`, `kube-ovn-controller`, `kube-ovn-monitor`, `kube-ovn-pinger`) raise one of these:

- One `ovn-central` Pod fails its readiness probe and restarts once; or the probe reports `northd not running` while the `ovn-northd` endpoint is `<none>`.
- `ovn-central` restarts every few days, and its previous log repeats `no available northd leader, try to release the lock`.
- `kube-ovn-controller` CPU stays high after an upgrade, and a restart does not cool it.
- A security scan reports that `kube-ovn-monitor` exposes TCP `10661` and a pprof handler; or `kube-ovn-monitor` memory is high and its log is full of `http: TLS handshake error` lines on `10661`; or only one of its three replicas becomes ready during an upgrade.
- CoreDNS logs timeouts for `kube-ovn.io`, or the security team sees every node sending ICMP to a public address.
- An OVN component cannot be scheduled because `/cpaas` is full, or `ovn-central` does not start and new Pods fail with `request ip return 500 no address allocated to pod` while `/` on its node is full.

## Root Cause

### Cause 1: a single ovn-central readiness failure after a leader change

One `ovn-central` Pod restarts a single time. Its previous log shows a new OVN northbound leader, after which `ovn-northd`, `ovnnb_db` and `ovnsb_db` exit on purpose. The other replicas have no restart and there is no OOM. This is a normal leader change, not a broken database.

An occasional probe failure with `northd not running`, seen on a dual-stack cluster while `ovn-nb` (port `6641`) and `ovn-sb` (port `6642`) have endpoints and `ovn-northd` shows `<none>`, was judged an OVN functional problem with dual stack: the connection to `ovn-northd` was abnormal. Restarting `ovn-central` does not affect the container network. No permanent fix exists; silencing that alert is acceptable.

### Cause 2: kube-ovn-controller CPU stays high because of NetworkPolicy volume

After an upgrade (seen on ACP 3.18.2), `kube-ovn-controller` CPU stays high and a restart does not help. Its log is dominated by NetworkPolicy translation; a large rule set saturates a small CPU limit. Usage settled later; `1` CPU and `2Gi` memory were used as the sizing check meanwhile.

### Cause 3: kube-ovn-monitor serves pprof on 10661, its memory limit is low, or it runs more than one replica

`kube-ovn-monitor` publishes port `10661`. When the process has no HTTP mux of its own, the Go default mux still serves pprof on it. Starting it with `--enable-metrics=false` closes the port. Builds from 3.12.4 contain the fix, so check the running image before treating the flag as a permanent workaround.

The `http: TLS handshake error` lines on `10661` (`EOF`, `first record does not look like a TLS handshake`, `client offered only unsupported versions`, `no cipher suite supported by both client and server`, `unsupported SSLv2 handshake received`, `bad record MAC`) come from clients probing the port and have no impact. High memory is a separate matter: with a limit of `200m`, memory sat at 40 to 50% of the limit with frequent spikes to 80 to 90% and a rising trend, so the limit was too low.

With Kube-OVN `1.12.35`, a single `kube-ovn-monitor` replica is the expected setup. If an upgrade proceeds only after scaling to one, no other change is needed.

### Cause 4: kube-ovn-pinger probes the public name kube-ovn.io and a public address

`kube-ovn.io` is the public Kube-OVN site. `kube-ovn-pinger` uses it as the default external DNS probe (`--external-dns`), and it pings the address in `--external-address` every few seconds to check external reachability. The NB/SB databases and the data plane do not need either. A CoreDNS timeout for `kube-ovn.io` means the upstream resolver timed out or the probe target is unwanted; ICMP from every node to a public address can be this probe. The pinger only writes logs and metrics, so changing these arguments costs only that visibility.

### Cause 5: /cpaas is full, so the OVN workload cannot be scheduled

An OVN component rebuild fails scheduling because `/cpaas` has no free space. Files under `/cpaas/audit/diskqueue/` filled it. Removing them let the Pod schedule and run.

### Cause 6: the ovn-central node's root filesystem is full of etcd backups

Pods fail sandbox creation with `request ip return 500 no address allocated to pod` and `ovn-central` does not start. On the node that should run it, `/` is 100% used; on a 14Gi root filesystem, historical etcd backups took 8Gi. This is disk exhaustion on the central node, not an empty subnet.

### Cause 7: ovn-central restarts with no available northd leader, try to release the lock

An `ovn-central` Pod that has run for months shows a few restarts. Its previous log repeats `no available northd leader, try to release the lock` followed by `stealLock err signal: alarm clock`, every few days. The startup lines show `ovsdb-client: failed to connect to "tcp:[...]:6641" (Connection refused)` and the same for `6642` until the local databases start. The NB database is a three-member RAFT cluster; upstream OVN has a split-brain bug, and when Kube-OVN detects more than one leader it restarts `ovn-central` on purpose to end that state. These occasional restarts are protective, have essentially no network impact, and need no remediation.

## Resolution

### Cause 1: a single ovn-central readiness failure after a leader change

Do not scale the Deployment, delete the database or fail over the cluster for one voluntary restart. Confirm the new leader is stable and the restarted Pod is Ready, then clear the alert. If restarts continue or more than one member is unready, use the database articles in the Related articles.

```bash
kubectl -n kube-system get pods -l app=ovn-central -o wide
kubectl -n kube-system logs <restarted-ovn-central-pod> --previous --tail=200
```

For the dual-stack `northd not running` signature, confirm the endpoints, restart the `ovn-central` Pod on the node that holds the NB leader, and silence the alert if it recurs.

> **Warning:** Restarting the NB leader triggers a leader election; database writes pause briefly, and the container network keeps forwarding. Restart one member only.

```bash
kubectl -n kube-system get endpoints ovn-nb ovn-sb ovn-northd
kubectl -n kube-system get pod -l ovn-nb-leader=true -o wide
kubectl -n kube-system delete pod <ovn-central-pod-on-nb-leader-node>
```

### Cause 2: kube-ovn-controller CPU stays high because of NetworkPolicy volume

> **Warning:** Changing resources rolls `kube-ovn-controller`; address allocation and policy translation pause until the new Pod is Ready. Save the previous values to roll back. Do not delete NetworkPolicy objects as a first step; that opens traffic the policies were holding.

```bash
kubectl get networkpolicy -A --no-headers | wc -l
kubectl -n kube-system top pod -l app=kube-ovn-controller
kubectl -n kube-system get deploy kube-ovn-controller -o yaml > /root/kube-ovn-controller.before.yaml
kubectl -n kube-system get deploy kube-ovn-controller -o jsonpath='{.spec.template.spec.containers[*].name}{"\n"}'
kubectl -n kube-system set resources deploy/kube-ovn-controller -c=<controller-container> --requests=cpu=1,memory=2Gi --limits=cpu=1,memory=2Gi
```

If usage stays high with the larger limit, reduce the number of NetworkPolicy rules in a planned change.

### Cause 3: kube-ovn-monitor serves pprof on 10661, its memory limit is low, or it runs more than one replica

On a build older than the fix, append `--enable-metrics=false` to the monitor container arguments.

> **Warning:** The flag also turns off the monitor's metrics endpoint; anything that scrapes `10661` goes empty. The Deployment rolls. Remove the flag to roll back, or move to a build with the fix and drop it.

```bash
kubectl -n kube-system get deploy kube-ovn-monitor -o jsonpath='{range .spec.template.spec.containers[*]}{.name}{" "}{.image}{" "}{.args}{"\n"}{end}'
kubectl -n kube-system edit deploy kube-ovn-monitor
```

After the new Pod is Ready, `ss -lnt | grep 10661` on its node shows no listener.

For memory, compare several days of usage with the limit and raise the limit if usage keeps climbing. For the upgrade with Kube-OVN `1.12.35`, run one replica.

> **Warning:** Both changes roll `kube-ovn-monitor`, and its metrics pause until the new Pod is Ready. Restore the saved limit or replica count to roll back.

```bash
kubectl -n kube-system set resources deploy/kube-ovn-monitor -c=<monitor-container> --limits=memory=<larger-limit>
kubectl -n kube-system scale deploy/kube-ovn-monitor --replicas=1
```

### Cause 4: kube-ovn-pinger probes the public name kube-ovn.io and a public address

If CoreDNS cannot reach its upstream at all, fix that first; changing the probe would hide the outage. Otherwise set `--external-dns` to an internal name your resolvers answer, and set `--external-address=` to empty to stop the ICMP probe.

> **Warning:** Editing the DaemonSet rolls `kube-ovn-pinger` on every node; application Pods are not restarted. Save the DaemonSet and set the arguments back (`kube-ovn.io` is the default DNS target) to roll back.

```bash
kubectl -n kube-system get ds kube-ovn-pinger -o yaml > /root/kube-ovn-pinger.before.yaml
kubectl -n kube-system get ds kube-ovn-pinger -o yaml | grep -n -E -- '--external-(dns|address)'
kubectl -n kube-system edit ds kube-ovn-pinger
```

### Cause 5: /cpaas is full, so the OVN workload cannot be scheduled

Only when the OVN Pod is pending, `/cpaas` is full and `du` shows `/cpaas/audit/diskqueue` as the consumer.

> **Warning:** This permanently deletes the queued audit data in that directory; there is no rollback. It does not touch the OVN database. Do not extend the delete to `/cpaas` itself or to any OVN directory.

```bash
df -h /cpaas
du -sh /cpaas/audit/diskqueue
rm -rf /cpaas/audit/diskqueue/*
kubectl -n kube-system get pods -o wide | grep -E 'ovn-central|Pending'
```

See also [cpaas filled by Elasticsearch audit indices or leftover Elasticsearch data on ACP](cpaas_filled_by_Elasticsearch_audit_indices_or_leftover_Elasticsearch_data_on_ACP.md).

### Cause 6: the ovn-central node's root filesystem is full of etcd backups

Only when `ovn-central` is down, `/` on its node is full, and the large files are historical etcd backups, not the live etcd member data. Delete the old backups, shorten backup retention to 30 days, and restart kubelet.

> **Warning:** Deleting the live etcd data directory destroys the cluster; identify the backup files with `du` first and leave the running member directory alone. Deleted backups cannot be recovered. Restarting kubelet can mark the node not ready briefly while running containers, including etcd, keep running; do one master at a time with console access.

```bash
df -h /
du -xh --max-depth=3 / 2>/dev/null | sort -h | tail -20
# delete only the historical etcd backup files identified above, then shorten retention to 30 days
systemctl restart kubelet
kubectl -n kube-system get pods -l app=ovn-central
```

Then confirm that new Pods get addresses.

### Cause 7: ovn-central restarts with no available northd leader, try to release the lock

No remediation. Confirm that the previous log shows the lock messages, that restarts are days apart, and that each database has one leader again. Frequent restarts within a short period are not this cause.

```bash
kubectl -n kube-system logs <ovn-central-pod> -p | grep -E 'northd leader|stealLock'
kubectl -n kube-system get pod -l ovn-nb-leader=true -o wide
kubectl -n kube-system get pod -l ovn-sb-leader=true -o wide
```

## Diagnostic Steps

```bash
kubectl -n kube-system get pods -l app=ovn-central -o wide
kubectl -n kube-system get endpoints ovn-nb ovn-sb ovn-northd
kubectl -n kube-system get deploy kube-ovn-controller kube-ovn-monitor ovn-central
kubectl -n kube-system describe pod <ovn-central-pod> | grep -E 'Readiness|Liveness|Restart'
```

- One restart, a log line naming the new NB leader, quiet peers: Cause 1.
- High controller CPU with a large NetworkPolicy count: Cause 2.
- A pending OVN Pod and a full `/cpaas`: Cause 5. `no address allocated` with a full `/` on the `ovn-central` node: Cause 6.
- `no available northd leader` in the previous log, days apart: Cause 7.
- `failed to connect to "ssl:<ip>:6641" (Connection refused)` in the startup lines of `ovn-central` is expected while the local databases start. If all three Pods are then `1/1 Running`, the `ovn-nb-leader=true` and `ovn-sb-leader=true` labels are each held by one Pod and the endpoints are populated, the control plane is healthy; look for the fault in the data plane (for example Pods that cannot reach the `kubernetes` Service across nodes) instead of resetting the database.
- More than one unready member, a member list with a reinstalled master, or database read errors: see the database articles in the Related articles.

```bash
kubectl -n kube-system logs deploy/kube-ovn-controller --tail=200 | grep -i -E 'networkpolicy|acl' | head
kubectl -n kube-system logs ds/kube-ovn-pinger --tail=50 | grep -i kube-ovn.io || true
```
