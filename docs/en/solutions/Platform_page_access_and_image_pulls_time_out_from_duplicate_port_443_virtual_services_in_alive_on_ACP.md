---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Platform page access and image pulls time out intermittently from duplicate port 443 virtual services in alive on ACP

## Issue

Platform page access and image pulls time out intermittently, and several platform services behave abnormally at the same time while the nodes and Pods are running. The cluster uses a self-built VIP provided by `alive`, the keepalived static Pod that runs on the control-plane nodes in `kube-system`.

## Root Cause

### Cause 1: alive generates two duplicate port 443 virtual services and its built-in health check port conflicts

`alive` reads its source configuration and generates the forwarding configuration that keepalived loads. When the source configuration defines the port `443` virtual service twice, the generated forwarding configuration contains two duplicate `port: 443` virtual services. When the built-in health check `httpPort` of `alive` is not set to `0`, that health check port also conflicts with the forwarding configuration. The IPVS forwarding rules become abnormal and traffic forwarding becomes unstable, so platform page access and image pulls through the VIP time out intermittently.

## Resolution

### Cause 1: alive generates two duplicate port 443 virtual services and its built-in health check port conflicts

1. On each control-plane node, back up the alive source configuration and check it for duplicate port `443` virtual services and the `httpPort` setting:

   ```bash
   cp -a /etc/kubernetes/alive/alive.yaml /root/alive.yaml.bak
   grep -n -E 'port: ?443|httpPort' /etc/kubernetes/alive/alive.yaml
   ```

   Expected for this cause: two `port: 443` entries in the virtual service list, and `httpPort` not set to `0`.

2. Edit `/etc/kubernetes/alive/alive.yaml`: remove the duplicate port `443` virtual service definition so that one remains, and set `httpPort` to `0` to disable the built-in health check port.

   > **Warning:** Changing the alive source configuration and restarting keepalived moves or briefly drops the cluster VIP; open console sessions, API calls, and image pulls through the VIP are interrupted. Do this on one control-plane node at a time in a maintenance window. Precondition: the duplicate port `443` virtual service definition and the `httpPort` value are confirmed in the source configuration. Rollback: restore `/root/alive.yaml.bak` to `/etc/kubernetes/alive/alive.yaml` and restart keepalived again.

3. On that node, find its alive Pod and restart keepalived so that alive regenerates the forwarding configuration:

   ```bash
   kubectl get pods -n kube-system -o wide | grep alive
   kubectl exec -n kube-system <alive-pod> -- pkill keepalived
   ```

   Use the alive Pod whose `NODE` column is the control-plane node being changed.

4. Wait until the alive Pod is `Running` and `1/1` ready again, then repeat steps 1 to 3 on the other control-plane nodes, one node at a time.

5. Check the regenerated forwarding configuration and test access:

   ```bash
   ipvsadm -Ln | grep ':443'
   curl -k --max-time 5 -o /dev/null -w '%{http_code}\n' https://<platform-domain>/
   ```

   Expected: the duplicated port `443` virtual service is gone from the IPVS rules, the platform page answers, and image pulls complete without intermittent timeouts.

## Diagnostic Steps

1. Check the alive source configuration on each control-plane node:

   ```bash
   grep -n -E 'port: ?443|httpPort' /etc/kubernetes/alive/alive.yaml
   ```

   Expected for this cause: two `port: 443` virtual service definitions, and `httpPort` not set to `0`.

2. Check the IPVS forwarding rules on the node:

   ```bash
   ipvsadm -Ln
   ```

   Duplicate or inconsistent port `443` virtual service and forwarding entries match this cause.

3. Confirm that the alive Pod is running on each control-plane node:

   ```bash
   kubectl get pods -n kube-system -o wide | grep alive
   ```

   Expected: one `alive` Pod per control-plane node, in `Running` state and `1/1` ready. If the Pod is not running, this cause does not apply.
