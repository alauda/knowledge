---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Kube-OVN centralized gateway uses one gateway node until the ECMP feature gate is enabled on ACP

Related articles: [Kube-OVN Pod egress times out: ECMP gateway without SNAT, distributed gateway conntrack, or a host mangle rule on ACP](Kube-OVN_Pod_egress_times_out_ECMP_gateway_without_SNAT_distributed_gateway_conntrack_or_a_host_mangle_rule_on_ACP.md).

## Issue

A Kube-OVN subnet uses a centralized gateway (`gatewayType: centralized`) with more than one gateway node, yet all egress of the subnet leaves through one gateway node, and the ECMP option of the subnet cannot be enabled:

- `kubectl get subnet <subnet> -o yaml` shows `gatewayType: centralized` and several entries in `gatewayNode`, but `enableEcmp` is `false` or unset, so the gateway stays in primary-backup mode and only the master gateway node forwards traffic.
- On the feature gate page, `ovn-subnet-ecmp-gateway` is listed as stage Alpha and its toggle is off; the ECMP option of the subnet is Alpha and needs this feature to be enabled first.

The questions behind this are how to make a centralized gateway share outbound traffic across all its gateway nodes, and what happens to running Pods when the gateway setting of a subnet is changed.

## Root Cause

### Cause 1: a centralized gateway forwards through one gateway node until ECMP is enabled, and ECMP needs its feature gate

Packets that a Pod of a centralized subnet sends to the external network go to the `ovn0` interface of the gateway nodes and leave through the host routing rules. By default the gateway works in primary-backup mode: only the master gateway node processes the subnet's traffic and the other gateway nodes stand by, so listing several gateway nodes does not by itself distribute egress.

To send outbound traffic through multiple equal-cost paths to all available gateway nodes, the subnet has to enable ECMP. ECMP for a centralized gateway is an Alpha feature behind the `ovn-subnet-ecmp-gateway` feature gate ("Kube-OVN Overlay subnet uses a centralized gateway, supports enabling the ECMP feature", stage Alpha, added in 3.15). The gate is off by default, so the ECMP option cannot be enabled on the subnet until the gate is turned on. On the Subnet the switch is `spec.enableEcmp`, available since Kube-OVN v1.12.0; after an upgrade from an earlier version the subnet inherits the value of the former global `enable-ecmp` parameter.

## Resolution

### Cause 1: a centralized gateway forwards through one gateway node until ECMP is enabled, and ECMP needs its feature gate

1. Read the subnet's gateway type, gateway nodes and ECMP switch:

   ```bash
   kubectl get subnet <subnet> -o jsonpath='gw={.spec.gatewayType} ecmp={.spec.enableEcmp} nodes={.spec.gatewayNode}{"\n"}'
   ```

   For this cause: `gw=centralized` with more than one node listed and `ecmp=false` or empty.

2. Enable the `ovn-subnet-ecmp-gateway` feature gate. In the console open `<platform-access-address>/console-platform/feature-gate`, find the gate list of the cluster and switch `ovn-subnet-ecmp-gateway` on. From the command line:

   ```bash
   kubectl -n cpaas-system get alaudafeaturegates.alauda.io ovn-subnet-ecmp-gateway -o jsonpath='{.spec.enabled}{"\n"}'
   kubectl -n cpaas-system patch alaudafeaturegates.alauda.io ovn-subnet-ecmp-gateway --type=merge -p '{"spec":{"enabled":true}}'
   ```

   > **Warning:** This turns on an Alpha feature. Enable it only when `ovn-subnet-ecmp-gateway` is confirmed off and egress has to be spread over several gateway nodes. To roll back, turn the toggle off on the feature gate page or set `spec.enabled` to `false` with the same `kubectl patch` command.

3. Turn ECMP on for the subnet, either with the **ECMP (Alpha)** option under the centralized gateway type on the subnet page or on the Subnet object. Save the subnet first:

   ```bash
   kubectl get subnet <subnet> -o yaml > /root/subnet-<subnet>.before.yaml
   kubectl patch subnet <subnet> --type=merge -p '{"spec":{"enableEcmp":true}}'
   ```

   > **Warning:** Changing the gateway configuration of a subnet (gateway type or gateway nodes) interrupts egress from its Pods briefly during the switch; it recovers immediately. Apply it in a maintenance window with the saved subnet at hand. To roll back, apply the saved subnet (`kubectl apply -f /root/subnet-<subnet>.before.yaml`).

   In ECMP mode outbound traffic is distributed over all available gateway nodes; `kube-ovn-controller` probes the node status with ping, detects a failure within 5 seconds and completes the failover within 5 to 10 seconds, during which some traffic can fail. In primary-backup mode failover is based on Node Ready status and can take several minutes after a power loss.

4. Confirm that more than one gateway node now forwards the subnet's egress. Make several new connections from Pods of the subnet to an external address and check on each gateway node that traffic leaves it:

   ```bash
   tcpdump -ni any -c 20 host <external-destination>
   ```

   With several gateway nodes forwarding, the traffic is seen on more than one of them instead of only on the master.

## Diagnostic Steps

1. Read the subnet gateway fields:

   ```bash
   kubectl get subnet <subnet> -o jsonpath='gw={.spec.gatewayType} ecmp={.spec.enableEcmp} nodes={.spec.gatewayNode}{"\n"}'
   ```

   `gw=centralized`, several gateway nodes, and `ecmp=false` or empty: the gateway runs in primary-backup mode and forwards through one node, which is Cause 1 unless ECMP is not wanted.

2. Check the ECMP feature gate. On the feature gate page, search for `ovn-subnet-ecmp-gateway`: stage Alpha, added in 3.15, toggle off. From the command line:

   ```bash
   kubectl -n cpaas-system get alaudafeaturegates.alauda.io | grep -i ecmp
   ```

   Gate off: the ECMP option cannot be enabled on the subnet until step 2 of the Resolution is done. Depending on the cluster state the gate can also be a cluster-level `ClusterAlaudaFeatureGate` object; the feature gate page lists it either way.

3. Check which address external peers see from the subnet. `natOutgoing: true` makes egress use the IP of the gateway node that forwards it; if the subnet lists several gateway nodes but external peers always see the same gateway node address, only one gateway node is forwarding:

   ```bash
   kubectl get subnet <subnet> -o jsonpath='nat={.spec.natOutgoing}{"\n"}'
   ```
