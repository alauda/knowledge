---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 3.x
  - 4.x
---

# Node time not synchronised on ACP nodes

## Issue

Typical symptoms and questions:

- Time differs between Pods, or jumps backwards, so queries return wrong data.
- The kubelet certificate on a compute node is reported as expired.
- An inspection reports node time out of sync, for example nodes of the global cluster 133 seconds apart, or unsynchronised nodes in workload clusters.
- The IaaS platform will resynchronise all VMs against a new NTP server and the guest OS time will change. Does that affect ACP?
- All nodes were synchronised to one node's clock because no NTP server existed, that clock is minutes off the real time, and now every node has to move to a correct NTP server. What happens to etcd, certificates and logs when the time changes?
- `chronyc` shows the right time on the server, but the platform and the containers are 8 hours behind.
- Can the time inside a container be changed, for example moved forward or backward for a test?
- Can the time zone of AlaudaOS nodes be changed after deployment, and how?

Containers use the host kernel clock, so Pod time is node time. Certificates, tokens, log timestamps, monitoring samples, etcd and cluster status synchronisation all depend on the node clocks being correct and consistent with each other.

## Root Cause

### Cause 1: chronyd points at NTP servers the nodes cannot reach

Signature: time differs between Pods on different nodes and may jump backwards. The IaaS platform time is correct, but container time is wrong. `chronyc sources` on the nodes shows the configured servers as unreachable (`^?`).

The `chronyd` configuration points to time servers that the nodes cannot reach, or the host clock service never completes synchronisation, so the node clocks drift independently.

### Cause 2: A certificate looks expired because the node clock is wrong

Signature: the kubelet certificate on a node is reported as expired (or not yet valid), while the certificate files were not changed. `date` on the node prints a time far from the real time, for example months behind.

Certificate validity is checked against the local clock. A node whose clock is wrong sees valid certificates as expired or not yet valid.

### Cause 3: Clock drift between nodes or clusters

Signature: a routine inspection reports node time out of sync, for example a 133-second difference between global cluster nodes, or unsynchronised nodes in workload clusters.

Where node time synchronisation is provided by the IaaS layer, the drift has to be corrected there. ACP requires:

- The hosts of the global cluster and of the workload clusters must stay time-synchronised **with each other**. If host times diverge between clusters, the platform's synchronisation of cluster status is affected.
- If host time differs from the real local time, the display of log and monitoring data is affected.

### Cause 4: Container time is 8 hours behind the server

Signature: `chronyc` on the server is synchronised and `date` on the host shows the correct China Standard Time (CST, UTC+8), but the time inside containers, and in the platform, is 8 hours behind.

The clock is the same; only the time zone differs. The containers display UTC (00:00 UTC is 08:00 CST). This is expected behaviour, not a clock synchronisation fault.

### Cause 5: The time inside a container cannot differ from the node

Containers share the host's kernel clock, so container time always follows node time. A container time that differs from the host time is not supported.

### Cause 6: The node time zone of AlaudaOS can be changed after deployment

The site can change the node time zone as needed; no product change is required. The impact of changing the OS time zone after deployment on host processes that use local time is hard to predict, so setting the time zone at initial deployment is preferable.

### Cause 7: All nodes follow one node's wrong clock and must move to a correct NTP source

Signature: with no NTP server available, every node of the global and workload clusters was synchronised to one node (for example a global cluster master) whose own clock is wrong. The nodes agree with each other, but all of them are off the real time by the same amount (for example 7 minutes fast). A correct NTP server is now available.

Switching all nodes to the correct server with a normal chrony configuration steps the clocks by the whole offset at once. A time jump on the control plane risks etcd failures (etcd warns when peers differ by more than 1 second, and in severe cases members restart), and it affects certificate and token checks and log timelines. Slewing avoids the jump: chrony only speeds up or slows down the clock slightly until it reaches the correct time, so time stays monotonic, never moves backwards, and all nodes stay consistent with each other while they converge.

## Resolution

### Cause 1: chronyd points at NTP servers the nodes cannot reach

1. Point `chronyd` on every node at NTP servers it can reach, and add `iburst` so it syncs quickly after start. The file is `/etc/chrony.conf` on CentOS, Kylin and openEuler, where the unit is `chronyd`, and `/etc/chrony/chrony.conf` on Ubuntu, where the unit is `chrony`.

   ```text
   server <ntp-server-1> iburst
   server <ntp-server-2> iburst
   ```

2. Restart the service and check the sources.

   > **Warning:** If a node's clock is far off and the configuration contains a `makestep` line, chrony steps the clock once it syncs. Time jumps confuse applications, etcd and certificate checks while they happen. Precondition: the NTP servers are reachable over UDP/123 from every node, and the node offset is small. If the offset is large (seconds or more) on control-plane nodes, follow Cause 7 instead. Rollback: restore the previous configuration file and restart the service.

   ```bash
   systemctl restart chronyd      # Ubuntu: systemctl restart chrony
   chronyc sources -v
   chronyc tracking
   ```

3. Keep the configuration the same on all nodes. Applications that saw a backward jump may need a restart.

### Cause 2: A certificate looks expired because the node clock is wrong

1. Correct the node clock first (Cause 1, Cause 3 or Cause 7), then check the certificate again against the corrected time:

   ```bash
   date
   openssl x509 -noout -dates -in /var/lib/kubelet/pki/kubelet-client-current.pem
   ```

2. Restart the kubelet so it reconnects with a valid time.

   > **Warning:** Restarting the kubelet pauses status updates and probes on the node for a few seconds; running containers are not stopped. Precondition: the node clock has been corrected and `openssl` shows the certificate valid for the current time. No rollback is needed.

   ```bash
   systemctl restart kubelet
   ```

### Cause 3: Clock drift between nodes or clusters

1. Ask the IaaS team to synchronise the node clocks when the IaaS layer provides time.
2. For a planned NTP change on the IaaS side (management plane and VMs moved to a new NTP source), the time change does not cause a problem for ACP **provided** the global cluster hosts and the workload cluster hosts stay synchronised with each other. Plan the change so that the hosts of all clusters move to the new time together. If the new source is more than a few seconds away from the current node time, converge by slewing rather than stepping (Cause 7).
3. After the change, compare the clocks across nodes and clusters (*Diagnostic Steps*, step 2).

### Cause 4: Container time is 8 hours behind the server

There is no platform setting that changes the time zone containers display. For self-built images, set the time zone in the Dockerfile so containers based on the image default to the local zone. For example, on an image that contains the time zone database (`tzdata`):

```dockerfile
ENV TZ=Asia/Shanghai
RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone
```

Check it in a running container:

```bash
kubectl exec -n <namespace> <pod-name> -- date
kubectl exec -n <namespace> <pod-name> -- date -u
```

The two outputs differ by the zone offset; the underlying clock is the node clock.

### Cause 5: The time inside a container cannot differ from the node

To change the time a container sees, the node clock itself must change (Cause 1, 3 or 7), which affects every Pod on the node.

### Cause 6: The node time zone of AlaudaOS can be changed after deployment

On a systemd-based OS, use `timedatectl` (see also `Setting_a_non_UTC_timezone_on_ACP_nodes.md`).

> **Warning:** Changing the time zone changes the local time that host logs, cron jobs and any host process using local time see; the clock itself (UTC) does not move. Precondition: agree a maintenance window, and change all nodes of the global and workload clusters the same way. Rollback: set the previous zone with the same command.

```bash
timedatectl
timedatectl list-timezones | grep -i johannesburg
timedatectl set-timezone Africa/Johannesburg
timedatectl
```

### Cause 7: All nodes follow one node's wrong clock and must move to a correct NTP source

Do not step the time. Switch to the new server in slew mode so the clocks converge gradually.

1. Measure the current offset of every node against the new server (*Diagnostic Steps*, steps 1 and 2) and confirm UDP/123 reachability from every node.
2. On every node, back up the chrony configuration, point it at the new server, and remove or comment out any `makestep` line, so chrony never steps the clock. Optionally set `maxslewrate` to cap how fast the clock is corrected.

   ```bash
   cp -a /etc/chrony.conf /etc/chrony.conf.bak      # Ubuntu: /etc/chrony/chrony.conf
   grep -n -E '^(server|pool|makestep|maxslewrate)' /etc/chrony.conf
   ```

   ```text
   server <new-ntp-server> iburst
   # makestep 1.0 3
   maxslewrate 500
   ```

   > **Warning:** Restarting chrony with a `makestep` line still present steps the clock by the full offset. Precondition: `makestep` is removed on the node, and the change is applied to all nodes of the global and workload clusters in the same window, so they keep moving together. Rollback: restore the backup file and restart the service; the clock stays where it has slewed to.

   ```bash
   systemctl restart chronyd      # Ubuntu: systemctl restart chrony
   chronyc tracking | grep -E 'Reference ID|System time|Leap status'
   ```

3. Expect a long convergence. The time needed is the offset divided by the slew rate: at 500 ppm (0.5 ms per second), a 7-minute offset takes about 10 days. During this period the nodes stay ahead of (or behind) the real time, and the offset shrinks steadily. `chronyc tracking` shows `System time` decreasing and `slow of NTP time` or `fast of NTP time` accordingly.
4. While it converges, compare the clocks across nodes and clusters (*Diagnostic Steps*, step 2) and check etcd for `clock difference against peer` warnings (see `etcd_rafthttp_reports_clock_difference_against_peer_is_too_high.md`).

## Diagnostic Steps

1. Compare the clock on each node with a reference, and check its sync state:

   ```bash
   date '+%F %T.%N'; chronyc tracking | grep -E 'Reference ID|System time|Leap status'
   chronyc sources -v
   timedatectl
   ```

   A synchronised node shows `Leap status : Normal` and a selected source marked `^*`. `^?` means the source is unreachable (Cause 1).

2. Compare the clocks of several nodes at once, from a host that can reach them over SSH:

   ```bash
   for n in <node-1> <node-2> <node-3>; do echo "$n $(ssh $n date +%s.%N)"; done
   date +%s.%N
   ```

   Run it for the nodes of the global cluster and of each workload cluster. Differences of more than a second or two between nodes or clusters need attention. All nodes agreeing with each other but differing from the real time by the same amount is Cause 7.

3. For a certificate that looks expired (Cause 2), compare its validity with the node clock and with the real time:

   ```bash
   date -u
   openssl x509 -noout -subject -dates -in /var/lib/kubelet/pki/kubelet-client-current.pem
   ```

4. For a fixed offset between host and container (Cause 4), compare the zone, not only the clock:

   ```bash
   date; date -u; timedatectl | grep 'Time zone'
   kubectl exec -n <namespace> <pod-name> -- sh -c 'date; date -u; echo "TZ=$TZ"; ls -l /etc/localtime'
   ```

   The same UTC time in both places, with different local times, is a time-zone difference and not drift.

## Related Information

- `Configuring_chrony_NTP_on_Cluster_Nodes.md`
- `Configuring_chrony_to_use_a_custom_NTP_server_on_ACP_nodes.md`
- `etcd_rafthttp_reports_clock_difference_against_peer_is_too_high.md`
- `Setting_a_non_UTC_timezone_on_ACP_nodes.md`
