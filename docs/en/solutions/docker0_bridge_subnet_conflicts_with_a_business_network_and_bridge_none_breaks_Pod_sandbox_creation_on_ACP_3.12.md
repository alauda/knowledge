---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 3.12.x
---

# docker0 bridge subnet conflicts with a business network, and bridge none breaks Pod sandbox creation on ACP 3.12

## Issue

On an ACP 3.12 cluster whose nodes use the Docker runtime, every node has a `docker0` bridge on Docker's default range `172.17.x.x` (a `/16`), and the nodes need to reach a business network that overlaps that range. On a node:

```text
3: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default
    inet <docker0-ip>/16 brd <docker0-broadcast> scope global docker0
<docker0-subnet>/16 dev docker0 proto kernel scope link src <docker0-ip> linkdown
```

The question is whether `docker0` can be removed or moved to another subnet.

A second symptom appears when `docker0` is disabled with `"bridge": "none"` in `/etc/docker/daemon.json` and the bridge is deleted: new Pods on that node no longer start, and their events show:

```text
FailedCreatePodSandBox: Failed to create pod sandbox: rpc error: code = Unknown desc = failed to start sandbox container for pod "<pod-name>": Error response from daemon: network none not found
```

## Root Cause

### Cause 1: Docker's default bridge holds the 172.17.x.x range on every node

When `/etc/docker/daemon.json` sets neither `bip` nor `bridge`, Docker creates `docker0` with its default address, the first address of the `/16` range `172.17.x.x`, and the kernel adds a connected route for that whole `/16` to it. Traffic from the node to any address in that range is sent to `docker0` instead of the default gateway, so a business network that overlaps it is unreachable from the node. The route is present even when the bridge is down (`linkdown`).

The platform's container networking does not use the `docker0` subnet, so it can be moved. It cannot be switched off, see Cause 2.

`docker ps` listing no containers outside Kubernetes does not mean the node is not on the Docker runtime. Check the runtime as shown in Diagnostic Steps before planning the change.

### Cause 2: "bridge": "none" removes a Docker network that Pod sandbox creation needs

On the Docker runtime, kubelet creates every Pod sandbox (the `pause` container) through Docker by way of dockershim, and sandbox creation depends on Docker's built-in networks. `"bridge": "none"` removes Docker's default bridge network. After that setting and the deletion of `docker0`, sandbox creation fails with `network none not found`, so no new Pod starts on the node.

## Resolution

### Cause 1: Docker's default bridge holds the 172.17.x.x range on every node

Change the `docker0` subnet with `bip` and keep the bridge enabled. Do this node by node.

1. Pick a new subnet that overlaps none of these: the business networks, the node network, the cluster Pod CIDR and the cluster Service CIDR. The example below writes it as `<new-bridge-ip>/<prefix-length>`: the gateway address of the new range, for example the first address of an unused `/16`.

2. Drain the node.

   > **Warning:** Draining evicts the Pods on the node to other nodes. Make sure the remaining nodes have capacity and that the workloads have more than one replica or tolerate a restart. Roll back with `kubectl uncordon <node>`.

   ```bash
   kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
   ```

3. Back up `daemon.json`, then add `bip` to it. Keep every existing key.

   ```bash
   cp -a /etc/docker/daemon.json /root/daemon.json.bak
   vi /etc/docker/daemon.json
   ```

   ```json
   {
     "bip": "<new-bridge-ip>/<prefix-length>",
     "...": "existing keys unchanged"
   }
   ```

   Check that the file is still valid JSON:

   ```bash
   python -m json.tool /etc/docker/daemon.json
   ```

4. Restart Docker so that it recreates `docker0` on the new subnet.

   > **Warning:** Restarting Docker on a node interrupts container operations on that node, and a broken `daemon.json` keeps Docker from starting. Do this only on a drained node. To roll back, restore `/root/daemon.json.bak` and restart Docker again.

   ```bash
   systemctl restart docker
   ip addr show docker0
   ip route | grep docker0
   docker network ls
   ```

   `docker0` now holds `<new-bridge-ip>/<prefix-length>`, the route for the `172.17.x.x` range is gone, and `docker network ls` still lists `bridge`, `host` and `none`.

5. Check that Pods start on the node, then return it to service:

   ```bash
   kubectl uncordon <node>
   kubectl get pods -A -o wide --field-selector spec.nodeName=<node>
   ```

6. Repeat for every node that must reach the business network. If every node has the same `docker0` subnet, every node needs the change.

7. Nodes added later are prepared with the platform's default Docker configuration, so apply the same `bip` to each new node. Check the setting again after a platform upgrade. Moving the cluster to the containerd runtime in a later upgrade removes the dependency on `docker0`.

### Cause 2: "bridge": "none" removes a Docker network that Pod sandbox creation needs

Do not use `"bridge": "none"` on nodes that run the Docker runtime. If it is already set and Pods fail with `network none not found`:

1. Drain the node as in Cause 1, step 2.

2. In `/etc/docker/daemon.json`, remove `"bridge": "none"` and set `"live-restore": false`, then restart Docker.

   > **Warning:** With `"live-restore": false`, restarting Docker stops every container on the node, including running Pods. Do this only on a drained node. To roll back, put the previous `daemon.json` back and restart Docker.

   ```bash
   cp -a /etc/docker/daemon.json /root/daemon.json.bridge-none
   vi /etc/docker/daemon.json
   systemctl restart docker
   docker network ls
   ```

   `docker network ls` lists the `bridge` network again.

3. Check that new Pods start on the node, then uncordon it. Then change the subnet as described for Cause 1.

## Diagnostic Steps

1. Confirm the runtime of the node:

   ```bash
   kubectl get nodes -o wide
   kubectl describe node <node> | grep -i "Container Runtime Version"
   docker info | grep -E "Server Version|Running"
   ```

   Expected for these causes: `docker://<version>` and a non-zero number of running containers. A `containerd://` runtime is a different setup and is not covered here.

2. Confirm the conflict:

   ```bash
   ip addr show docker0
   ip route | grep docker0
   ip route get <business-ip>
   ```

   Expected for Cause 1: `ip route get` for an address in the business network returns `dev docker0`.

3. Confirm the current Docker bridge settings:

   ```bash
   cat /etc/docker/daemon.json
   docker network ls
   ```

   No `bip` key and `docker0` in the `172.17.x.x` range matches Cause 1. A `"bridge": "none"` key, or a `docker network ls` without the `bridge` network, together with `network none not found` in Pod events, matches Cause 2.

4. Check whether any workload outside the platform namespace mounts the Docker socket and could depend on the Docker bridge:

   ```bash
   kubectl get pods --all-namespaces \
     -o=jsonpath='{range .items[*]}{"\n"}{.metadata.namespace}{":\t"}{.metadata.name}{":\t"}{range .spec.volumes[*]}{.hostPath.path}{", "}{end}{end}' \
     | grep -vF 'cpaas-system:' | sort | grep -F 'docker.sock'
   ```

   An empty result means no business workload uses the Docker socket directly.
