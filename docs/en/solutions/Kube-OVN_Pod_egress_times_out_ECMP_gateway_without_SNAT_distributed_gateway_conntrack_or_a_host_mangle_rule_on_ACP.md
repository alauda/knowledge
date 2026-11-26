---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.0"
  - "4.2"
  - "4.3"
---

# Kube-OVN Pod egress times out: ECMP gateway without SNAT, distributed gateway conntrack, or a host mangle rule on ACP

Related articles: [Kube-OVN traffic dropped by stale OVN chassis or router policies after a node is removed, moved or re-added on ACP](Kube-OVN_traffic_dropped_by_stale_OVN_chassis_or_router_policies_after_a_node_is_removed_moved_or_re-added_on_ACP.md), [Kube-OVN overlay bandwidth, ovs-ovn CPU, inner Pod addresses on security devices and genev_sys_6081 alerts on ACP](Kube-OVN_overlay_bandwidth_ovs-ovn_CPU_inner_Pod_addresses_on_security_devices_and_genev_sys_6081_alerts_on_ACP.md).

## Issue

The Kube-OVN CNI Pods are Ready and the Pod has an address, but connections from the Pod to a destination outside the overlay time out:

- With a centralized subnet gateway in ECMP mode, probes from a Pod to an external database port fail often, and the same probes are stable in active/standby mode. A capture on the gateway node shows some packets leaving with the Pod address as source.
- With a distributed gateway, some nodes SNAT Pod traffic to the external address and some do not; on the failing node the connection stays in `SYN_SENT` `[UNREPLIED]`.
- A Pod cannot reach an external load-balancer VIP on the node network, while `kubectl ko trace` shows no OVN drop.
- An egress gateway that should give overlay Pods a chosen external source address cannot be created on a node.
- On ACP 4.2.2, a Traefik gateway returns `504` and "cannot route to the backend service" for some calls (for example a login captcha) while the site homepage still opens, and the calling Pod is on an underlay subnet and reaches the service through a MetalLB VIP.

## Root Cause

### Cause 1: ECMP centralized gateway, some Pod connections leave without SNAT (ACP 4.3)

OVN does not share NAT and connection-tracking state across the gateway nodes of an ECMP centralized subnet. A trailing packet of an old connection can be hashed to a gateway that has no NAT state for it; that gateway creates a non-SNAT conntrack entry, and the next SYN that reuses the same source port follows that entry and leaves untranslated with the Pod address as source. The external peer never answers it. Clearing conntrack on the gateways does not remove the race. A SYN sent from the node address gets a SYN-ACK, so the external path is fine. This is an OVN defect seen on ACP 4.3; active/standby mode avoids it.

### Cause 2: distributed gateway, the return packet does not match conntrack

Physical reachability, NetworkPolicy, routes and `ovn0` are fine, yet the failing Pod's connection stays in `SYN_SENT` `[UNREPLIED]` and its node does not SNAT the traffic, while other nodes do. The evidence points at conntrack zone programming for a subset of logical ports on the distributed gateway, so the return packet does not match. The mechanism was not confirmed; moving the workload to a node that SNATs correctly restores it.

### Cause 3: a host security chain in the mangle table drops traffic to an external VIP

The Pod's route to the VIP leaves `eth0` through the subnet gateway, `kubectl ko trace` shows `nat(src)` and no ACL drop, and a capture on the egress node sees the packet on `ovn0` but not on the physical NIC. A chain in the host `mangle` table, installed by the host security policy, drops the flow. A Pod reaching a load-balancer VIP on the same network that this host chain filters is not a path the platform implements.

### Cause 4: an egress gateway needs an underlay NIC

An egress gateway that sources overlay Pod traffic from a chosen external address needs an underlay network on the gateway node. A node whose only NIC is the management NIC cannot host it, and no gateway manifest works around a missing NIC.

### Cause 5: on ACP 4.2.2 an underlay Pod cannot reliably call an in-cluster service through a MetalLB VIP

On ACP 4.2.2, a business Pod on a Kube-OVN underlay subnet that calls another in-cluster service through the MetalLB VIP in front of Traefik gets `504`, while the Traefik homepage loads. This path is supported from ACP 4.3.3.

## Resolution

### Cause 1: ECMP centralized gateway, some Pod connections leave without SNAT (ACP 4.3)

Switch the subnet from ECMP to active/standby (primary-backup) until the cluster runs a release with the OVN fix. The Subnet field is `spec.enableEcmp`; `false` is primary-backup mode.

> **Warning:** Primary-backup puts all egress of the subnet on one gateway node, which becomes a capacity bottleneck, and failover is based on Node Ready status, so it can take minutes after a power loss. Existing connections through the gateways can reset during the change. Only when the untranslated-SYN signature is confirmed (Diagnostic Steps). Roll back by applying the saved Subnet; the defect returns with ECMP.

```bash
kubectl get subnet <subnet> -o yaml > /root/subnet-<subnet>.before.yaml
kubectl get subnet <subnet> -o jsonpath='gw={.spec.gatewayType} ecmp={.spec.enableEcmp} nodes={.spec.gatewayNode}{"\n"}'
kubectl patch subnet <subnet> --type merge -p '{"spec":{"enableEcmp":false}}'
```

Retest with a short `nc -vz -w 3 <db-host> <port>` loop from a Pod. Do not use a conntrack flush as the fix.

### Cause 2: distributed gateway, the return packet does not match conntrack

Schedule the failing workload onto a node whose SNAT path is healthy, and keep it there until a build that fixes the conntrack zone programming is installed.

> **Warning:** Changing the node selector recreates the Pods and drops their connections. Do not cordon the faulty node if it runs other healthy workloads. Removing the selector is the rollback and can bring the timeout back.

```bash
kubectl -n <namespace> patch deploy <deploy> --type=strategic -p '{"spec":{"template":{"spec":{"nodeSelector":{"kubernetes.io/hostname":"<healthy-node>"}}}}}'
kubectl -n <namespace> get pod -o wide
```

### Cause 3: a host security chain in the mangle table drops traffic to an external VIP

Point the client at the Service ClusterIP of the backend instead of the external VIP, or publish the service through an external balancer that the Pod reaches after SNAT and that the host chain does not filter. Keep the trace as evidence. Do not delete the security chain or flush the `mangle` table; it is the host security policy.

```bash
kubectl ko trace <namespace>/<pod> <vip> tcp <port>
iptables -t mangle -S | grep -v -E 'KUBE-|ovn' | head -30
```

### Cause 4: an egress gateway needs an underlay NIC

Stop the gateway installation. Add a real underlay NIC and a ProviderNetwork on the gateway node first, or keep overlay `natOutgoing` and accept the node address as the source. The product procedure is in [Alauda Container Platform Egress Gateway Installation and Usage Guide](Alauda_Container_Platform_Egress_Gateway_Installation_and_Usage_Guide.md).

### Cause 5: on ACP 4.2.2 an underlay Pod cannot reliably call an in-cluster service through a MetalLB VIP

On 4.2.2, change the caller's proxy configuration so that its upstream is the backend Service DNS name (`<service>.<namespace>.svc.cluster.local`), not the MetalLB VIP. Upgrade to 4.3.3 or later to use the VIP path.

> **Warning:** Editing the proxy configuration reloads it and drops requests in flight through that proxy. Save the previous configuration and apply it again to roll back.

```bash
kubectl -n <namespace> get svc <backend-svc> -o wide
kubectl -n <namespace> get cm <proxy-config> -o yaml > /root/<proxy-config>.before.yaml
kubectl -n <namespace> edit cm <proxy-config>
```

## Diagnostic Steps

1. Split same-node Pod traffic, cross-node Pod traffic and external traffic. A same-node failure is not a gateway problem.

   ```bash
   kubectl -n <namespace> get pod <src> <dst> -o wide
   kubectl -n <namespace> exec <src> -- ping -c 3 <same-node-pod-ip>
   kubectl -n <namespace> exec <src> -- ping -c 3 <cross-node-pod-ip>
   ```

2. For an external timeout, check the subnet gateway mode and whether SNAT happened on the gateway or the Pod's node:

   ```bash
   kubectl get subnet <subnet> -o jsonpath='gw={.spec.gatewayType} ecmp={.spec.enableEcmp} nat={.spec.natOutgoing}{"\n"}'
   tcpdump -ni <gateway-nic> -c 30 host <destination>
   conntrack -L | grep <destination> | head
   ```

   - Centralized, `ecmp=true`, and some SYNs on the gateway NIC carry the Pod address: Cause 1.
   - Distributed, the failing node shows `SYN_SENT` `[UNREPLIED]` and no SNAT while other nodes SNAT: Cause 2.

3. Trace the OVN path to the destination and compare with a capture on the egress node:

   ```bash
   kubectl ko trace <namespace>/<pod> <destination> tcp <port>
   tcpdump -ni ovn0 -c 10 host <destination>
   tcpdump -ni <physical-nic> -c 10 host <destination>
   ```

   No OVN drop, the packet on `ovn0` but not on the physical NIC, and a non-platform chain in the `mangle` table: Cause 3.

4. A Traefik `504` only for calls that an underlay Pod makes through a MetalLB VIP on ACP 4.2.2, while the homepage loads: Cause 5.
