---
kind:
  - How To
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.3.x
---

# Changing the sshd port on ACP cluster nodes and adding nodes that do not listen on port 22

## Issue

A security policy requires moving `sshd` off TCP port `22` on the hosts that run an ACP cluster. Before the change, operators ask:

- Can the SSH port of hosts that are already cluster nodes be changed, or does the platform depend on port `22`?
- Does anything have to be changed on the platform for the existing nodes, and does `sshd` have to be restarted?
- What has to be done differently when nodes are added later?

The **Communication Matrix** in the product documentation lists `22/TCP` (`sshd`) as a platform port, which is why the question comes up.

## Root Cause

### Cause 1: the sshd port of nodes that are already in the cluster

The SSH port of existing cluster nodes can be changed. The change is made on each host in the `sshd` configuration and takes effect when `sshd` is restarted; nothing has to be changed on the platform for nodes that have already joined.

The `22/TCP` entry in the Communication Matrix describes the default port. When a host firewall is enabled on the nodes and its rules were built from that matrix, they allow `22`, so the rules have to allow the new port instead.

### Cause 2: nodes that are added after the port change

When the platform adds a node, it connects over SSH to the port entered in the **SSH Port** field of the node settings (the field shows `22` as its example). On hosts whose `sshd` listens on another port, that field must be set to the new port in the **Add Node** dialog (and in the node settings when a new cluster is created). The SSH port and authentication information must be the same for all nodes added in one **Add Node** dialog, so nodes with different SSH ports are added in separate dialogs.

## Resolution

### Cause 1: the sshd port of nodes that are already in the cluster

1. Choose a port that no platform component uses. Compare it with the ports in the **Communication Matrix** of the product documentation and check that nothing listens on it on the node:

   ```bash
   sudo ss -lntp | grep -w ':<new-port>' || echo "port <new-port> is free"
   ```

2. If a host firewall is enabled on the node, allow the new port from the same sources that reach port `22` today, before `sshd` is moved. With `firewalld`:

   ```bash
   sudo firewall-cmd --permanent --add-port=<new-port>/tcp
   sudo firewall-cmd --reload
   ```

   On hosts with SELinux in enforcing mode, `sshd` can only bind a port that is labelled for SSH (general SELinux behavior):

   ```bash
   getenforce
   sudo semanage port -a -t ssh_port_t -p tcp <new-port>
   ```

3. Change the port in `/etc/ssh/sshd_config` and restart `sshd`.

   > **Warning:** A syntax error or a blocked port can stop `sshd` from accepting new logins after the restart. Change one node at a time, keep the current SSH session (or a console) open until a new login on the new port works, and back up the file first. Rollback: restore the backup and restart `sshd`.

   ```bash
   sudo cp -a /etc/ssh/sshd_config /root/sshd_config.bak
   sudo vi /etc/ssh/sshd_config        # set: Port <new-port>
   sudo sshd -t && sudo systemctl restart sshd
   sudo sshd -T | grep -i '^port '
   ```

   Keep the other settings of the file unchanged. Node preparation sets `UseDNS no` (and `UsePAM no` while a node is being added); see "Adding a node to an ACP cluster fails on UseDNS or UsePAM, the node does not boot after init.sh, or a cloned node fails at yum".

4. From another host, open a new session on the new port before closing the old one:

   ```bash
   ssh -p <new-port> <user>@<node-ip> hostname
   ```

5. Once logins on the new port work, remove the firewall rule for `22` if the policy requires it.

### Cause 2: nodes that are added after the port change

1. Prepare the new hosts with `sshd` on the new port, as in Cause 1.
2. In **Clusters** > **Clusters**, open the cluster, and on the **Nodes** tab click **Add Node**. Set **SSH Port** to the new port instead of `22`.
3. Add nodes that use different SSH ports in separate **Add Node** dialogs.
4. Make sure the new port is reachable from the `global` cluster to the new hosts. When the `global` cluster cannot reach the hosts over SSH directly, use the **Proxy** option of the node settings (SOCKS5 only).

## Diagnostic Steps

1. On a node, confirm which port `sshd` uses and listens on:

   ```bash
   sudo sshd -T | grep -i '^port '
   sudo ss -lntp | grep sshd
   ```

   Expected: `port <new-port>` and a `LISTEN` socket on `<new-port>` owned by `sshd`. If `sshd -T` shows the new port but nothing listens on it, `sshd` was not restarted, or SELinux or another process blocks the bind (`sudo journalctl -u sshd -n 50`).

2. From a control-plane node of the `global` cluster, check that the new port of the host to be added is reachable:

   ```bash
   timeout 5 bash -c '</dev/tcp/<node-ip>/<new-port>' && echo open || echo blocked
   ```

   `open` is required before a node is added with that port. `blocked` with `sshd` listening points to a host firewall or a network ACL in between.

3. If adding a node fails at the availability check right after the port change, compare the **SSH Port** entered in the dialog with the output of step 1; a dialog still set to `22` connects to a port where `sshd` no longer listens.
