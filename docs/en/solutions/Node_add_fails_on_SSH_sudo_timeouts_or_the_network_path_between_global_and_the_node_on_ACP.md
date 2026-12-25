---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "3.8"
  - "4.1"
  - "4.2"
  - "4.3"
---

# Node add fails on SSH, sudo, timeouts, or the network path between global and the node on ACP

## Issue

Adding a node (to a new cluster during creation, or to an existing cluster) fails in the availability check or never finishes, although the network is open and SSH from a master works by hand. Typical reports: the user name and password are correct but node authentication fails; adding nodes always times out; every attempt fails with a different error; the node stays in waiting with no error; port 22 becomes unreachable after the add starts. Typical text:

- `sudo: a terminal is required to read the password` / `sudo: a password is required`.
- `ssh: handshake failed: ssh: unable to authenticate, attempted methods [none password], no supported methods remain`.
- `无法链接：请检查（IP 及端口/用户名/密码或密钥）是否正确` (cannot connect: check whether the IP and port, user name, password, or key are correct).
- In the node's sshd log: `User root from <source> not allowed because not listed in AllowUsers`, followed by `Failed password for invalid user root from <source>`.
- `VIP:6443` / `VIP:11443` not connected, or the add times out with no error.
- `Connection reset by <global-node-ip> port <port> [preauth]` in the node's sshd log while the add runs.

The global cluster drives the add over SSH from the `cluster-api-provider-alauda-apiservice` Pod in `cpaas-system`, and the node then has to reach global. Anything in between that blocks, resets, or slows those connections shows up here, and so does an sshd on the node that refuses the login. A manual SSH login between nodes does not prove that the platform's login works: the platform logs in non-interactively, from its own source address, with the method entered in the form.

Related articles: "Adding a node to an ACP cluster fails on UseDNS or UsePAM, the node does not boot after init.sh, or a cloned node fails at yum" covers the `UseDNS` and `UsePAM` check items; "Node add availability check and preflight failures on ACP" covers checks that fail on the host itself.

## Root Cause

### Cause 1: sudo: a terminal is required to read the password / ssh: handshake failed

The user name and password are correct, but the check fails running `whoami` with `sudo: a terminal is required to read the password` and `sudo: a password is required`, and the `ncat` install step fails with `ssh: handshake failed: ssh: unable to authenticate, attempted methods [none password], no supported methods remain`. The checker runs commands over a non-interactive SSH session: sudo prompts for a password it cannot type, and sshd does not accept the password method the checker offers.

The same handshake error appears together with `无法链接：请检查（IP 及端口/用户名/密码或密钥）是否正确` (cannot connect: check the IP and port, user name, password, or key) when the node's sshd configuration has not been changed as the deployment requires. During a global installation the installer's Add Node dialog can show `exec cmd "whoami" error: ssh: handshake failed: ...` for the user login check and the `ncat` install, plus a warning that `UseDNS` is not set to `no`; correcting `sshd_config` on the node clears it.

### Cause 2: AllowUsers in sshd_config does not include the platform's source address

The node's `/etc/ssh/sshd_config` limits SSH logins to listed sources with `AllowUsers` (`user@address` patterns), and the address that the platform's connections come from is not in the list. sshd rejects the platform's login before it checks the password, and logs:

```text
User root from <source> not allowed because not listed in AllowUsers
error: Could not get shadow information for NOUSER
Failed password for invalid user root from <source> port <port> ssh2
Connection closed by invalid user root <source> port <port> [preauth]
```

The `Failed password` line makes it look like a wrong password, but the password is never checked. Logins from other sources that are on the list, such as another node of the cluster, keep working, which is why a manual test succeeds. The source to allow is the global cluster's address towards the node; during a global installation it is the network of the bootstrap (`minialauda`) cluster on the installer node.

### Cause 3: the add times out, or the VIP:6443 / VIP:11443 port check fails although the path is open

On ACP 4.3.1, some nodes join and others time out. The node-add timeout is hard-coded in the component and cannot be extended. The check can also report `VIP:11443` and `VIP:6443` not connected while the firewall and the VIP forwarding are correct.

Slow links produce the same result:

- During creation, adding control-plane nodes fails with an API error although the registry and ports are reachable, because the bandwidth is restricted and the node health check times out.
- From the new node, ping to the registry takes about 200 ms; from the provider Pod's network namespace to the node, about 190–220 ms.
- A cluster on a different segment from global has less than the 100 Mbps bandwidth required; an `iperf3` test from a global master to a workload node measures about 22 Mbit/s on average with many retransmits.
- A cluster about 140 ms from global fails with `ValidateMachines check time out`; almost every item passes, but the `ncat` install alone takes about 90 seconds, and adding a control-plane node fails.

### Cause 4: port 22 is blocked or reset by a firewall between global and the node

Manual SSH from a global node to the new node works, but once the add starts, port 22 becomes unreachable or the connections are reset:

- A firewall with SSH brute-force detection, for example a rule named `SSH服务器暴力破解攻击` (SSH server brute-force attack) with `防高频暴破设置` (high-frequency brute-force protection) that blacklists a source after `30` attempts within `1` minute. The many SSH connections the check opens from the global masters look like an attack. The node's sshd log has many `Connection reset by <global-node-ip> port <port> [preauth]` lines, and `systemctl status sshd` shows `sshd: /usr/sbin/sshd -D [listener] 0 of 200-500 startups`. Raising `MaxStartups` on the node does not help, and it happens again when the next nodes are added.
- A firewall feature between two network segments that treats the platform's SSH traffic as untrusted (an RPS feature). Global reaches the node on 22, and `telnet <node> 22` from the provider container's network namespace shows the SSH banner, yet every attempt is torn down: the TCP handshake completes, the client sends its banner `SSH-2.0-Go`, and a reset (`Flags [R.]`) follows.
- Port 22 from global to the nodes is not open at all (ACP 4.2), while `resolv.conf` and the sshd settings are correct.

### Cause 5: the add stays waiting, or fails with a different error on every attempt

The node stays in `waiting` with no error, or each attempt fails with a different message. The network policies that cluster deployment needs are not all open: SSH from global to the new nodes and access from the new nodes to global are partly blocked.

## Resolution

### Cause 1: sudo: a terminal is required to read the password / ssh: handshake failed

1. Check sudo and the password method as the user entered in the form:

   ```bash
   # on the target host, as the user entered in the form
   sudo -n true && echo "sudo OK without a prompt"
   sudo sshd -T | grep -i -E '^(passwordauthentication|kbdinteractiveauthentication|usepam|usedns) '
   # from a global master
   ssh -o PreferredAuthentications=password -o PubkeyAuthentication=no <user>@<node> whoami
   ```

2. If `sudo -n true` fails, sudo still prompts; give that user non-interactive sudo (for example a `NOPASSWD` sudoers rule) as your security policy allows.
3. If the password login is refused, sshd does not offer `password`. Correct `sshd_config` (including the `UseDNS` and `UsePAM` items the check warns about), validate it, and restart sshd.

   > **Warning:** A broken `sshd_config` can stop sshd from accepting new logins after the restart. Keep your current session open, run `sshd -t` before the restart, and test a new login before you close the old one. Rollback: restore the backup and restart sshd.

   ```bash
   sudo cp /etc/ssh/sshd_config /root/sshd_config.bak
   sudo vi /etc/ssh/sshd_config
   sudo sshd -t && sudo systemctl restart sshd
   ```

4. Run the availability check again.

### Cause 2: AllowUsers in sshd_config does not include the platform's source address

1. Find the rejected source in the sshd log of the node, and the restriction that rejects it:

   ```bash
   sudo grep -h -i 'not allowed because' /var/log/secure /var/log/auth.log 2>/dev/null | tail -n 5
   sudo sshd -T | grep -i -E '^(allowusers|allowgroups|denyusers|denygroups) '
   sudo grep -n -E '^\s*(AllowUsers|AllowGroups|DenyUsers|DenyGroups|Match)' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/*.conf 2>/dev/null
   # during a global installation, on the installer node: the bootstrap network range
   sudo nerdctl network inspect kind | grep -i subnet
   ```

2. Add the source that the log shows to the existing `AllowUsers` line, keeping every entry the site already allows. `AllowUsers` accepts CIDR notation in the host part, for example `AllowUsers root@192.0.2.0/24 root@<platform-source-cidr>`.

   > **Warning:** Only when the sshd log shows the platform's login `not allowed because not listed in AllowUsers`. A wrong `AllowUsers` line can lock every user out of SSH, including you, and widening it relaxes the site's access control, so agree the range with the security owner. Keep the current session open, validate with `sshd -t`, and test a new login before closing it. Rollback: restore `/root/sshd_config.bak` and restart sshd.

   ```bash
   sudo cp /etc/ssh/sshd_config /root/sshd_config.bak
   sudo vi /etc/ssh/sshd_config   # extend the existing AllowUsers line with the platform's source
   sudo sshd -t && sudo systemctl restart sshd
   ```

3. Run the availability check and add the node again. Once the platform's source is allowed, node authentication succeeds and the node is added.

### Cause 3: the add times out, or the VIP:6443 / VIP:11443 port check fails although the path is open

1. Verify the path by hand from the node, so that skipping a check later hides only a false negative:

   ```bash
   # from the node being added
   curl -k --max-time 5 https://<vip>:6443/healthz
   curl -k --max-time 5 -o /dev/null -w '%{http_code}\n' https://<vip>:11443/v2/
   ```

2. Measure the link from where the checks run, the provider Pod's network namespace on global:

   ```bash
   kubectl get pods -A -o wide | grep cluster-api-provider-alauda-apiservice
   # on the global node that runs that Pod
   sudo crictl ps | grep cluster-api-provider-alauda-apiservice
   PID=$(sudo crictl inspect --output go-template --template '{{.info.pid}}' <container-id>)
   sudo nsenter -n -t "$PID" ping -c 20 <node-ip>
   sudo nsenter -n -t "$PID" traceroute -n <node-ip>
   ```

3. For bandwidth, run `iperf3` from a global master against the workload node on a port that the firewall already allows and that nothing else listens on, in reverse mode. Stop the server afterwards.

   ```bash
   # on the workload node
   iperf3 -s -p <test-port>
   # on a global master
   iperf3 -c <node-ip> -p <test-port> -t 10 -R
   ```

4. High latency or low bandwidth is a network fix first. When the checks still fail on a slow link that does work, skip the connectivity checkers on global. The timeout itself cannot be raised.

   > **Warning:** `SKIP_CHECKERS` turns the named checks off for every later node add on this global, and changing the environment restarts `cluster-api-provider-alauda-apiservice`. Use it only after the manual tests above succeed from the node. A node that really cannot reach the VIP then fails later in the join instead of at the check. The value replaces any existing list; keep names already present, comma-separated. Rollback: `kubectl -n cpaas-system set env deployment/cluster-api-provider-alauda-apiservice SKIP_CHECKERS-`, or set it back to the previous list.

   ```bash
   kubectl -n cpaas-system set env deployment/cluster-api-provider-alauda-apiservice --list | grep SKIP_CHECKERS || true
   kubectl -n cpaas-system set env deployment/cluster-api-provider-alauda-apiservice \
     SKIP_CHECKERS=VALIDATE_CONNECT_MASTER_PORT,VALIDATE_CONNECT_CLUSTER_ADDRESS
   kubectl -n cpaas-system rollout status deployment/cluster-api-provider-alauda-apiservice
   ```

   On slow links the longer list below has been used; on a high-latency link `TYPE_INSTALL_NCAT` was added as well, and the three control-plane nodes were then added one at a time. Setting the variable on another component, or only ticking an option in the page, has no effect; it must be on this Deployment, and the rollout must finish before the retry.

   ```bash
   kubectl -n cpaas-system set env deployment/cluster-api-provider-alauda-apiservice \
     SKIP_CHECKERS=VALIDATE_PLATFORM_URL,VALIDATE_REGISTRY_ADDR,VALIDATE_CONNECT_MASTER_PORT,VALIDATE_CONNECT_CLUSTER_ADDRESS,VALIDATE_SSH_CONNECTION
   ```

5. Retry the add in a private (incognito) browser window so that a cached page is not reused. On the 140 ms link, control-plane nodes were added by running the node check with the role set to compute node, then changing the role to control plane in the add dialog and confirming.

### Cause 4: port 22 is blocked or reset by a firewall between global and the node

1. Prove that the block is in the network and not in sshd by watching the node while the add runs:

   ```bash
   # on the node being added, while the add runs
   sudo journalctl -u ssh -u sshd -f
   sudo tcpdump -i <nic> -nn 'tcp port 22 and (tcp[tcpflags] & tcp-rst != 0)'
   ```

   Resets that sshd did not send, or a port that closes only during the add, point at the firewall. To see the RPS pattern, capture on both ends during one attempt:

   ```bash
   sudo tcpdump -i <nic> -nn -A 'tcp port 22 and host <global-node-ip>' | grep -E 'SSH-2.0|Flags \[R'
   ```

2. Fix it on the firewall:
   - Brute-force detection: raise the detection threshold (or exempt the global nodes as sources) before the cluster or the nodes are added, and restore the normal value after the add completes. Every later node add opens the same burst of SSH connections. "Adding a node to an ACP cluster fails on UseDNS or UsePAM, the node does not boot after init.sh, or a cloned node fails at yum" (Cause 4) has a loop test for this pattern.
   - RPS between segments: disable that feature for the platform's SSH traffic; the node is then added.
   - Port 22 not open: allow TCP 22 (or the SSH port in use) from all global nodes to all workload cluster nodes. The management components keep using SSH to synchronize node information.

### Cause 5: the add stays waiting, or fails with a different error on every attempt

1. Check both directions before you retry:

   ```bash
   # from the provider Pod's network namespace on global (see Cause 3 for PID)
   sudo nsenter -n -t "$PID" bash -c 'timeout 3 bash -c "</dev/tcp/<node-ip>/22" && echo ssh-open'
   # from the node being added
   curl -k --max-time 5 https://<global-vip>:6443/healthz
   curl -k --max-time 5 -o /dev/null -w '%{http_code}\n' https://<global-vip>:11443/v2/
   ```

2. Open every policy the deployment requires (see the communication matrix of your version and Cause 6 of "Node add availability check and preflight failures on ACP"), then run the add again. The add completes once the policies are fully open.

## Diagnostic Steps

```bash
# global cluster
kubectl get pods -A -o wide | grep cluster-api-provider-alauda
kubectl logs deploy/cluster-api-provider-alauda-apiservice -n cpaas-system --tail=200
kubectl -n cpaas-system set env deployment/cluster-api-provider-alauda-apiservice --list | grep SKIP_CHECKERS || true
# on the node being added
sudo journalctl -u ssh -u sshd --since '30 min ago' | tail -n 50
```

SSH errors are only meaningful from inside the provider Pod; a manual login from a master host does not reproduce its source address or its login method.

- `sudo` prompts or `unable to authenticate ... [none password]`: Cause 1.
- `not allowed because not listed in AllowUsers` in the node's sshd log, even when it is followed by `Failed password for invalid user`: Cause 2.
- Long round-trip times from the provider namespace, or a timeout with a working manual test: Cause 3.
- Port 22 that closes or resets only during the add, or many `Connection reset by <global-node-ip> ... [preauth]` lines: Cause 4.
- No error, or a different error each time: Cause 5.
- Every node step in the execution progress shows success and the cluster stays at `EnsureWaitClusterModuleReady`: the nodes were added, and the failure is not SSH; see "Cluster creation stuck at EnsureWaitClusterModuleReady, ChartDownloading, or plugins that never become ready on ACP".
