---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Envoy Gateway resets connections or fails probes: VIP ARP takeover, connection limit, or port overlap on ACP

## Issue

Traffic through an Envoy Gateway (data-plane Pods `envoy-<gateway>-...` in the gateway namespace, for example `envoy-gateway-operator`) fails intermittently. One or more of the following is seen:

- From a client outside the cluster, some requests to the gateway VIP and port succeed and others fail with:

  ```text
  curl: (56) Recv failure: Connection reset by peer
  ```

- The gateway access log contains entries with `"response flags": "UO"`.
- Several gateway Pods log readiness probe failures, sometimes with a few restarts:

  ```text
  Readiness probe failed: Get "http://<pod-ip>:19003/ready": context deadline exceeded (Client.Timeout exceeded while awaiting headers)
  ```

These symptoms can have different causes at the same time. Check each cause below; fixing one can leave the symptom of another.

## Root Cause

### Cause 1: a node with wrong ARP parameters takes over the VIP

The nodes are expected to run with `net.ipv4.conf.all.arp_ignore = 1` and `net.ipv4.conf.all.arp_announce = 2`. With these values a node answers an ARP request only for addresses on the interface that received it, and announces only its own interface address. A node that holds the VIP address locally on another interface (for example on a dummy interface used for Service addresses) but runs with `arp_ignore = 0` and `arp_announce = 0` answers ARP requests for the VIP as well. Clients and switches then send VIP traffic to that node, which is not the node that should forward it, and connections are reset.

The kernel uses the higher of the `all` value and the interface value for both parameters, so a node with an interface value of `0` is still correct when `all` is set to `1` and `2`. The node to correct is the one whose effective value is lower.

### Cause 2: the active upstream connections of a route reach the Envoy connection limit

Envoy applies a circuit breaker to every upstream cluster. When the number of active connections to the backend of a route reaches the `max_connections` threshold (the Envoy default is 1024), new connections are rejected immediately: the access log shows `"response flags": "UO"` (upstream overflow), the `upstream_cx_overflow` counter of that cluster grows, and the client sees the connection reset. A route carrying many long-lived TCP connections reaches the limit first; the stats then show `upstream_cx_active: 1024`.

Two changes resolve it: changing the `externalTrafficPolicy` of the gateway Service from `Local` to `Cluster` (the change that resolved it), or raising the `max_connections` threshold of that cluster with an `EnvoyPatchPolicy`. With `Local`, external traffic is delivered only to the gateway Pods on the node that received it; with `Cluster`, it is spread across all gateway Pods. The connection limit applies to each Envoy instance.

### Cause 3: the node ephemeral port range overlaps the NodePort range

The kubelet probes a Pod from the node, and the probe connection takes its source port from the node ephemeral range `net.ipv4.ip_local_port_range`. When that range has been widened so that it overlaps the Kubernetes NodePort range (default `30000-32767`), a probe can use a source port that is also an allocated NodePort. Packets of that connection can then match the Service forwarding rules of the NodePort, and the handshake reply is forwarded to another Pod instead of back to the kubelet. The probe times out, and the gateway Pod is marked not ready or restarted.

Packet captures of the failing probes show source ports that are NodePorts in use (for example `31964` and `32016`) and SYN-ACK replies delivered to other Pods. Setting `net.ipv4.ip_local_port_range = 32768 60999` (the Linux default, which does not overlap the default NodePort range) removes the overlap.

## Resolution

### Cause 1: a node with wrong ARP parameters takes over the VIP

1. On every node, read the effective ARP parameters (Diagnostic Step 2) and find the node whose values differ.

2. Correct the values on that node and make them persistent.

   > **Warning:** Impact: changes how the node answers ARP; VIP traffic moves back to the node that should own it, and connections that were going through the wrong node are reset once. Precondition: only on a node whose effective `arp_ignore`/`arp_announce` differ from the `1`/`2` used by the other nodes, and only when the ARP capture shows that node answering for the VIP. Rollback: set the previous values back with `sysctl -w` and remove the file.

   ```bash
   sysctl -w net.ipv4.conf.all.arp_ignore=1
   sysctl -w net.ipv4.conf.all.arp_announce=2
   cat > /etc/sysctl.d/90-arp.conf <<'EOF'
   net.ipv4.conf.all.arp_ignore = 1
   net.ipv4.conf.all.arp_announce = 2
   EOF
   sysctl --system | grep -E 'arp_(ignore|announce)'
   ```

   Check that no other sysctl file sets a different value for the same keys (`grep -rn arp_ /etc/sysctl.conf /etc/sysctl.d/`).

3. Repeat the ARP capture (Diagnostic Step 2). Only the expected node answers for the VIP. If external connections are still reset, continue with Cause 2.

### Cause 2: the active upstream connections of a route reach the Envoy connection limit

Use one of the two options.

**Option A: change the gateway Service to `externalTrafficPolicy: Cluster`.** Set it on the `EnvoyProxy` that the Gateway references; a direct edit of the generated Service is reconciled away.

> **Warning:** Impact: the gateway Service is updated; with `Cluster`, the original client address can be replaced by source NAT before it reaches Envoy, so access logs and IP-based policies no longer see the real client IP (see [Envoy Gateway access log shows a Kube-OVN join address instead of the real client IP on ACP](Envoy_Gateway_access_log_shows_a_Kube-OVN_join_address_instead_of_the_real_client_IP_on_ACP.md)). Precondition: only when `"response flags": "UO"` and a growing `upstream_cx_overflow` are confirmed, and the loss of the client IP is acceptable. Rollback: run the same patch with `"value": "Local"`.

```bash
kubectl patch envoyproxy <envoyproxy-name> -n <gateway-namespace> --type=json \
  -p='[{"op": "replace", "path": "/spec/provider/kubernetes/envoyService/externalTrafficPolicy", "value": "Cluster"}]'
kubectl get svc -n <gateway-namespace> -o custom-columns='NAME:.metadata.name,POLICY:.spec.externalTrafficPolicy'
```

**Option B: raise `max_connections` for the affected cluster with an `EnvoyPatchPolicy`.**

1. Enable `EnvoyPatchPolicy` in the `EnvoyGatewayCtl` that manages the gateway. Merge the field into the existing object; do not replace its other configuration:

   ```bash
   kubectl get envoygatewayctl -A
   kubectl edit envoygatewayctl <ctl-name> -n <ctl-namespace>
   ```

   ```yaml
   spec:
     config:
       envoyGateway:
         extensionApis:
           enableEnvoyPatchPolicy: true
   ```

2. Create the policy in the Gateway namespace. `<cluster-name>` is the cluster name shown in the stats (Diagnostic Step 3), for example `tcproute/<route-namespace>/<route-name>/rule/-1`. The threshold value is an example; size it to the connection count the backend can serve.

   > **Warning:** Impact: Envoy accepts more concurrent connections toward that backend, which moves the load to the backend. Precondition: only for a cluster whose `upstream_cx_active` sits at the limit and whose `upstream_cx_overflow` grows. Rollback: `kubectl delete envoypatchpolicy <policy-name> -n <gateway-namespace>`.

   ```yaml
   apiVersion: gateway.envoyproxy.io/v1alpha1
   kind: EnvoyPatchPolicy
   metadata:
     name: <policy-name>
     namespace: <gateway-namespace>
   spec:
     targetRef:
       group: gateway.networking.k8s.io
       kind: Gateway
       name: <gateway-name>
     type: JSONPatch
     jsonPatches:
       - type: "type.googleapis.com/envoy.config.cluster.v3.Cluster"
         name: "<cluster-name>"
         operation:
           op: add
           path: "/circuit_breakers/thresholds/0/max_connections"
           value: 16384
   ```

3. Check that the policy is accepted and that the new threshold is in effect:

   ```bash
   kubectl get envoypatchpolicy <policy-name> -n <gateway-namespace> -o jsonpath='{.status}{"\n"}'
   kubectl -n <gateway-namespace> exec <envoy-pod> -c envoy -- curl -s 127.0.0.1:19000/clusters | grep '<cluster-name>::default_priority::max_connections'
   ```

After either option, `upstream_cx_overflow` stops growing and the `UO` entries stop.

### Cause 3: the node ephemeral port range overlaps the NodePort range

1. Compare the ephemeral range with the NodePort range (Diagnostic Step 4).

2. Move the ephemeral range out of the NodePort range on every node where they overlap.

   > **Warning:** Impact: new outgoing connections from the node use the new source-port range; existing connections are not affected. A smaller range means fewer ports for outgoing connections. Precondition: only when `ip_local_port_range` overlaps the NodePort range. Rollback: set the previous range back with `sysctl -w` and restore the file.

   ```bash
   grep -rn ip_local_port_range /etc/sysctl.conf /etc/sysctl.d/
   sysctl -w net.ipv4.ip_local_port_range="32768 60999"
   ```

   Change the value in the sysctl file that sets it (or add `net.ipv4.ip_local_port_range = 32768 60999` to a file under `/etc/sysctl.d/`) so that it survives a reboot, then run `sysctl --system`.

3. Watch the readiness events of the gateway Pods; new `Readiness probe failed ... 19003/ready` events should stop.

## Diagnostic Steps

1. Reproduce from a client outside the cluster and note the pattern:

   ```bash
   for i in $(seq 1 20); do curl -s -o /dev/null -w '%{http_code}\n' --max-time 5 http://<vip>:<port>/ || echo failed; done
   ```

   Some answers and some `Connection reset by peer` point to Cause 1 or Cause 2.

2. Find which MAC address answers for the VIP, and the ARP parameters on each node:

   ```bash
   # on a host in the same layer-2 segment as the VIP
   arping -c 5 -I <interface> <vip>
   # on each node
   sysctl -a 2>/dev/null | grep -E '\.arp_(ignore|announce) '
   tcpdump -nn -i <interface> arp and host <vip>
   ```

   Replies from more than one MAC address, or from a node that should not hold the VIP, together with `arp_ignore = 0` / `arp_announce = 0` on that node (as effective value), confirm Cause 1.

3. Check the access log and the upstream counters of the gateway:

   ```bash
   kubectl -n <gateway-namespace> get pods -o wide | grep envoy-
   kubectl -n <gateway-namespace> logs <envoy-pod> -c envoy --tail=2000 | grep -c '"UO"'
   kubectl -n <gateway-namespace> exec <envoy-pod> -c envoy -- curl -s 127.0.0.1:19000/stats \
     | grep -E 'upstream_cx_(active|overflow|connect_fail|connect_timeout|total)' | grep -v ': 0$'
   ```

   A cluster with `upstream_cx_active` at the limit (for example `1024`) and a large, growing `upstream_cx_overflow` confirms Cause 2. Run the stats command twice a minute apart to see the growth.

4. Compare the ephemeral port range with the NodePort range and the NodePorts in use:

   ```bash
   sysctl net.ipv4.ip_local_port_range
   kubectl get svc -A -o jsonpath='{range .items[*]}{range .spec.ports[*]}{.nodePort}{"\n"}{end}{end}' | grep -v '^$' | sort -n | uniq
   ```

   A range that starts below `32768` and covers NodePorts in use (for example `1024 65000`) matches Cause 3. To confirm, capture the probe traffic on the node of a failing Pod and look for probe connections whose source port is a NodePort in use and whose SYN-ACK is not delivered back:

   ```bash
   tcpdump -nn -i any 'host <pod-ip> and tcp port 19003'
   ```

5. Check the probe events of the gateway Pods:

   ```bash
   kubectl -n <gateway-namespace> describe pod <envoy-pod> | grep -E 'Restart Count|Readiness|Liveness|Unhealthy'
   ```

   Probe timeouts on several gateway Pods with low CPU and memory usage, together with the overlap in step 4, match Cause 3.
