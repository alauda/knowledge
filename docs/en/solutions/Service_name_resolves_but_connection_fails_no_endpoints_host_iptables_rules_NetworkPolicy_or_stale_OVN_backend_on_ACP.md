---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.2"
  - "4.3"
---

# Service name resolves but connection fails: no endpoints, host iptables rules, NetworkPolicy or stale OVN backend on ACP

## Issue

The report says "DNS is broken" or "cannot connect to Nacos", but the name resolves; what fails is the connection to the Service. Typical reports:

- Workloads cannot talk to each other by Service name, and in-cluster DNS is suspected.
- Services on one worker node fail to start because they cannot get configuration from Nacos: `NacosPropertySourceBuilder : get data from Nacos error,dataId:<data-id>` with `NacosException: http error, code=403,msg=user not found!`, although nobody changed Nacos.
- A controller times out calling one Service (for example `tekton-hub-api`) in an air-gapped environment, while the backend Pod IP and port work directly.
- Pods and Services look normal and the selector is correct; the Pod port answers and the Service port does not.
- After the database address behind a Service was changed, the application still reaches the old database through the Service name; the old database sees connections from node IPs, and restarting the application does not help.
- An application fails to start with `java.net.SocketException ... http://<domain>:80: Network unreachable` and `ResourceAccessException: I/O error on POST request for "http://<domain>/<path>": Network unreachable`.
- After a platform upgrade, Pods time out on their own Service while other Pods reach it and the Pods reach other Services.

## Root Cause

### Cause 1: the Service selector matches no Pods

The labels in the Service (internal route) selector select no Pod, so the Service has no endpoints. The name resolves to the ClusterIP and the connection has nowhere to go. After the labels are corrected, workloads resolve each other by FQDN, including StatefulSet members by `<statefulset>-<n>.<headless-service>.<namespace>.svc.cluster.local`.

### Cause 2: a host security agent's iptables rules drop Service traffic on one node

From Pods on the affected node, cross-node Pod IPs answer and Service IPs do not. A capture shows that after DNAT the traffic never enters the tunnel interface (`tunl0` on Calico IPIP). The node carries iptables rules that neither kube-proxy nor the CNI created, in chains such as `nfExtRuleIn` and `nfExtRuleOut` (`-A nfExtRuleIn -s <container-cidr-block> -j RETURN`, `-j LOG --log-prefix "nfer-<id> "`), owned by an endpoint security (EDR) agent running on the host. They intercept requests from part of the container CIDR. The Nacos `403 user not found!` is only what the client reported. The same chains on a Kube-OVN cluster blocked part of one container subnet's requests on one node; the chain names, not the CNI, are the signature.

### Cause 3: one Service times out until it is recreated

The Pod IP and port work from a Pod, the ClusterIP works from a node, other Services work, and NetworkPolicy, OVN and DNS show nothing. Deleting and recreating the Service restores requests. The underlying reason was not determined.

### Cause 4: the domain resolves to public IPv4 and IPv6 addresses the container cannot reach

The target domain is an internal name for a service that runs in the same cluster. CoreDNS has no `hosts` entry for it, so the `kubernetes` plugin falls through to `forward . /etc/resolv.conf`, and the upstream answers with a CNAME to a public IPv4 and an IPv6 address. `curl -v` from the container tries the IPv4 address, then fails on the IPv6 one with `Immediate connect fail for <ipv6-address>: Network is unreachable`. `;; Got recursion not available from <kube-dns-ip>` before the answers in `nslookup` is not the fault.

### Cause 5: a NetworkPolicy blocks the Service port

The Endpoints list the backend Pods (with a `targetRef` to each), so the selector is fine, but a NetworkPolicy in the cluster blocks access to the backend. Deleting the policy made the Service answer again. NetworkPolicy matches traffic arriving at the Pod, on the container port (`targetPort`), not the Service port.

### Cause 6: the Service still forwards to the old backend after its Endpoints were edited by hand (Kube-OVN)

Some connections to the ClusterIP reach an address that is no longer in the Service's Endpoints or EndpointSlice, and `conntrack` on the nodes holds DNAT entries for the Service pointing at it. The address had been changed by editing the Endpoints object in place, which is typical of a Service without a selector that points at a database outside the cluster. Kube-OVN did not pick up that in-place change, so the old address stayed in the OVN load balancer for the ClusterIP. The fault can come and go. Recreating the Service and the Endpoints resolves the misrouting.

### Cause 7: Pods time out on their own Service after an upgrade because ovs-ovn kept old Pods

When the `ovs-ovn` DaemonSet update strategy was changed to `OnDelete`, an upgrade updates the template but leaves the old `ovs-ovn` Pods running on some nodes. The `ovs-ovn` version mismatch across nodes breaks forwarding for a Pod that calls its own Service. The full procedure is in [Pods time out on their own Service after an upgrade because ovs-ovn uses OnDelete and keeps old Pods on ACP](Pods_time_out_on_their_own_Service_after_an_upgrade_because_ovs-ovn_uses_OnDelete_and_keeps_old_Pods_on_ACP.md).

### Cause 8: a Pod-to-Service path remains unavailable after an OVN-CNI reconnect

The Service, backend Pods and NetworkPolicy configuration can be healthy while a Pod in the same namespace cannot reach its Service. In the confirmed signature, the Kube-OVN overlay and CoreDNS were healthy, `ovs-ovn` and `kube-ovn-cni` had logged a connection loss and reconnection to the Open vSwitch socket, and restarting the affected business Pod restored access. The exact mechanism was not established; do not treat a business-Pod restart as proof that the Service or NetworkPolicy is wrong.

## Resolution

### Cause 1: the Service selector matches no Pods

Only when the Endpoints are empty while the Pods are Running. Correct the selector or the Pod labels (the console edit of the internal route does the same).

> **Warning:** A changed selector sends traffic to whatever Pods now match; a too-wide selector reaches the wrong application. Save the Service first and apply it again to roll back.

```bash
kubectl -n <namespace> get svc <service> -o yaml > /tmp/<service>.before.yaml
kubectl -n <namespace> get svc <service> -o jsonpath='{.spec.selector}{"\n"}'
kubectl -n <namespace> get pod --show-labels
kubectl -n <namespace> edit svc <service>
kubectl -n <namespace> get endpoints <service>
```

### Cause 2: a host security agent's iptables rules drop Service traffic on one node

Only when the failure is limited to one node, Pod IPs work, Service IPs do not, and the node has rules that are not from kube-proxy or the CNI. Cordon the node, remove only the foreign rules, and agree with the security product's owner how to keep them from returning.

> **Warning:** Removing the agent's rules disables part of the host security product on the node, and the agent may add them again. Inform the security owner and save the rules first; roll back with `iptables-restore < /root/iptables.before`. Removing rules from the kube-proxy or CNI chains breaks Service and Pod traffic until they re-sync.

```bash
kubectl cordon <node>
iptables-save > /root/iptables.before
iptables-save | grep -E 'nfExtRule|nfer-'
iptables-save | grep -vE 'KUBE-|cali-|ovn|flannel' | grep -E '^-A'
iptables -L <chain> -n --line-numbers
iptables -D <chain> <line-number>
kubectl -n <namespace> exec <pod-on-node> -- sh -c 'nc -vz -w 3 <service-cluster-ip> <port>'
kubectl uncordon <node>
```

### Cause 3: one Service times out until it is recreated

Only when direct Pod access works and no policy, OVN or DNS fault is found.

> **Warning:** While the Service is deleted, every client of it fails; if the ClusterIP in the saved YAML is taken meanwhile, the Service gets a new one. Use a short idle window; roll back by applying the saved YAML.

```bash
kubectl -n <namespace> get svc <service> -o yaml > /tmp/<service>.before.yaml
grep -vE '^  (resourceVersion|uid|creationTimestamp):' /tmp/<service>.before.yaml > /tmp/<service>.clean.yaml
kubectl -n <namespace> delete svc <service>
kubectl apply -f /tmp/<service>.clean.yaml
kubectl -n <namespace> get svc,endpoints <service>
```

### Cause 4: the domain resolves to public IPv4 and IPv6 addresses the container cannot reach

Point the application at the in-cluster Service (`<service>.<namespace>.svc.cluster.local`) instead of the domain, or have the owner of the DNS zone correct the record. Changing the application address restarts it; keep the previous value to roll back.

```bash
kubectl -n <namespace> exec <client-pod> -- nslookup <service>.<namespace>.svc.cluster.local
kubectl -n <namespace> exec <client-pod> -- curl -sv --max-time 5 http://<service>.<namespace>.svc.cluster.local:<port>/ -o /dev/null
```

### Cause 5: a NetworkPolicy blocks the Service port

Only when the Endpoints list the backend Pods and a NetworkPolicy or cluster-scoped policy selects the backend or the client. Fix the policy so that it allows the client to the backend's container port, or delete it as agreed with the namespace owner; see [Application breaks after a NetworkPolicy change: Ingress, Pod-to-Pod ping, Redis Sentinel or Harbor on ACP](Application_breaks_after_a_NetworkPolicy_change_Ingress_Pod-to-Pod_ping_Redis_Sentinel_or_Harbor_on_ACP.md).

> **Warning:** Deleting a policy removes the isolation it gave to every Pod it selects. Export all policies first; roll back with `kubectl apply -f /tmp/all-netpol.before.yaml`.

```bash
kubectl get networkpolicy -A -o yaml > /tmp/all-netpol.before.yaml
kubectl get networkpolicy -A
kubectl get adminnetworkpolicy
kubectl -n <namespace> delete networkpolicy <name>
kubectl -n <namespace> exec <client-pod> -- curl -sv --max-time 5 http://<service-cluster-ip>:<service-port>/ -o /dev/null
```

### Cause 6: the Service still forwards to the old backend after its Endpoints were edited by hand (Kube-OVN)

1. Stop the clients if possible. To fence the old backend meanwhile, drop it by destination on every node in both `FORWARD` (Pod egress) and `OUTPUT`; an `OUTPUT` rule alone does not catch Pod traffic.

   > **Warning:** These rules drop every connection from the node and its Pods to that address and port, including legitimate ones. Confirm that nothing in the cluster should reach it, save the rules, and remove them when done (`iptables -D` with the same arguments, or `iptables-restore < /root/iptables.before`).

   ```bash
   iptables-save > /root/iptables.before
   iptables -I FORWARD 1 -d <old-backend-ip>/32 -p tcp --dport <port> -j DROP
   iptables -I OUTPUT 1 -d <old-backend-ip>/32 -p tcp --dport <port> -j DROP
   ```

2. Recreate the Service and the Endpoints from saved YAML that carries only the correct backend address.

   > **Warning:** While the Service is deleted, every client fails to connect, and the ClusterIP can change if it is taken meanwhile. Check both files for the correct address first; roll back by applying the saved files.

   ```bash
   kubectl -n <namespace> get svc <service> -o yaml > /tmp/<service>.svc.before.yaml
   kubectl -n <namespace> get endpoints <service> -o yaml > /tmp/<service>.ep.before.yaml
   grep -vE '^  (resourceVersion|uid|creationTimestamp):' /tmp/<service>.svc.before.yaml > /tmp/<service>.svc.yaml
   grep -vE '^  (resourceVersion|uid|creationTimestamp):' /tmp/<service>.ep.before.yaml > /tmp/<service>.ep.yaml
   vi /tmp/<service>.ep.yaml     # keep only the correct backend in subsets.addresses
   kubectl -n <namespace> delete svc <service>
   kubectl -n <namespace> delete endpoints <service> --ignore-not-found
   kubectl apply -f /tmp/<service>.svc.yaml
   kubectl apply -f /tmp/<service>.ep.yaml
   ```

3. Clear the tracked connections that still point at the old backend on every node that runs clients. This resets those connections, and clients reconnect through the new Service; it cannot be undone and needs no rollback.

   ```bash
   conntrack -L -r <old-backend-ip> 2>/dev/null | head
   conntrack -D -r <old-backend-ip>
   ```

For later address changes on such a Service, recreate both objects instead of editing the Endpoints in place.

### Cause 8: a Pod-to-Service path remains unavailable after an OVN-CNI reconnect

Restart the affected business Pod only after the Service has endpoints, no applicable NetworkPolicy denies the traffic, and the node's OVN-CNI log contains the reconnect signature.

> **Warning:** Deleting or restarting the business Pod interrupts that workload and may terminate in-flight requests. Use this only when the `connection lost`/`reconnected` signature and the Service connectivity failure are both confirmed. Ensure the workload controller can recreate the Pod and keep the previous Pod specification for rollback; there is no rollback for requests already interrupted.

```bash
kubectl -n <namespace> get pod <pod> -o yaml > /tmp/<pod>.before-restart.yaml
kubectl -n <namespace> delete pod <pod>
kubectl -n <namespace> wait --for=condition=Ready pod/<pod> --timeout=120s
kubectl -n <namespace> exec <pod> -- sh -c 'nc -vz -w 3 <service-cluster-ip> <port>'
```

If the new Pod still cannot connect, investigate the node path and the Service causes above instead of repeatedly restarting the workload.

### Cause 7: Pods time out on their own Service after an upgrade because ovs-ovn kept old Pods

Compare the image of each `ovs-ovn` Pod with the DaemonSet template, then follow the linked article to recreate the outdated Pods one node at a time.

```bash
kubectl -n kube-system get ds ovs-ovn -o jsonpath='{.spec.updateStrategy.type}{"\n"}'
kubectl -n kube-system get pods -l app=ovs -o custom-columns=POD:.metadata.name,NODE:.spec.nodeName,IMAGE:.spec.containers[0].image
```

## Diagnostic Steps

1. Split name resolution from the connection:

   ```bash
   kubectl -n <namespace> exec <client-pod> -- nslookup <service>.<namespace>.svc.cluster.local
   kubectl -n <namespace> get svc,endpoints <service> -o wide
   kubectl -n <namespace> exec <client-pod> -- sh -c 'nc -vz -w 3 <service-cluster-ip> <port>'
   kubectl -n <namespace> exec <client-pod> -- sh -c 'nc -vz -w 3 <backend-pod-ip> <target-port>'
   ```

2. If only Pods on one node fail, capture on that node and list foreign iptables rules (Cause 2):

   ```bash
   tcpdump -i any -nn host <service-cluster-ip> or host <backend-pod-ip>
   ```

3. For `Network unreachable` to a domain, compare the answer with where the service runs (Cause 4):

   ```bash
   kubectl -n <namespace> exec <client-pod> -- nslookup <domain>
   kubectl -n <namespace> exec <client-pod> -- curl -v --max-time 10 http://<domain>/
   ```

4. When the Service reaches an address it should not, compare Endpoints, conntrack and the OVN load balancer (Cause 6):

   ```bash
   kubectl -n <namespace> get endpointslice -l kubernetes.io/service-name=<service> -o yaml
   conntrack -L -d <service-cluster-ip> 2>/dev/null | head -20
   kubectl ko nbctl lb-list | grep <service-cluster-ip>
   ```

5. When only a Pod's own Service fails, test the same ClusterIP from another Pod; another Pod succeeding after an upgrade points to Cause 7. If the OVN-CNI log shows a reconnect and only recreating the affected business Pod restores the path, the signature is Cause 8.

```bash
kubectl -n kube-system logs <kube-ovn-cni-pod> --since=30m | grep -E 'connection lost|failed to reconnect|successfully connected|reconnected'
```

- Endpoints empty: Cause 1. One node only, foreign chains: Cause 2. Everything else healthy and one Service still times out: Cause 3. Public IPv4/IPv6 answers for an in-cluster service: Cause 4. Endpoints populated, a policy present: Cause 5. An old backend in `conntrack` or `lb-list` after hand-edited Endpoints: Cause 6. Own Service only, after an upgrade: Cause 7.
