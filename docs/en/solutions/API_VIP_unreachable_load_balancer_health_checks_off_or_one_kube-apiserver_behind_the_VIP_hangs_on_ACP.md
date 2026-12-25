---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.1"
  - "4.2"
  - "4.3"
---

# API VIP unreachable, load balancer health checks off, or one kube-apiserver behind the VIP hangs on ACP

## Issue

The Kubernetes API of a running cluster is unreliable through its VIP, while the API servers themselves are mostly healthy. Typical reports:

- A large set of nodes is `NotReady`, kubelet logs `connection reset by peer` or `dial tcp <vip>:6443: i/o timeout` against `https://<vip>:6443/api/v1/nodes`, and the platform is down.
- Cluster creation sits on "Install Kubernetes" for a long time, and master1 has only a handful of containers.
- `kubectl` against the VIP returns HTTP 401 or `the server doesn't have a resource type "pod"`, while `/etc/kubernetes/admin.conf` works.
- A DevOps pipeline and a console YAML save return HTTP 502.
- A pipeline `kubectl` fails with `net/http: TLS handshake timeout` against the API VIP on port 443, while the same call to a master IP succeeds; restarting HAProxy clears it until the next connection burst.
- A business cluster shows an abnormal status in the platform, and the first guess is that the CNI has failed.
- The platform cannot be accessed, and `kubectl` on a node reports that it cannot connect to the API server.

`curl -k https://127.0.0.1:6443/healthz` on a healthy master can still return `ok`. The fault is then the path in front of the API, one member that the VIP still selects, or a credential.

## Root Cause

### Cause 1: the external load balancer has no health check, so a long etcd restart keeps receiving VIP traffic

One follower's etcd is restarted after a parameter change and stays down for a long time because the data volume is large; kube-apiserver on that node stays abnormal. Workers reach the control plane through the VIP, and the load balancer (on an HCS environment, with health checks not enabled because of a provider defect) keeps forwarding to that node. Removing a healthy etcd member does not repair a VIP that ignores backend health.

### Cause 2: the VIP TLS handshake returns no server certificate, connection reset by peer

A new cluster installation stays on "Install Kubernetes". kubelet hits `connection reset by peer` against the API VIP and reports that the node does not exist, control-plane containers restart, and kube-scheduler and kube-controller-manager log `Bad Request`. The deploy log can contain `tls: private key does not match public key` although the certificate files inspect clean. Direct access to the node IP is normal, but the TLS handshake to the VIP returns no server certificate: the forwarding path of the hardware load balancer is not a plain layer-4 pass-through.

### Cause 3: kubelet cannot reach the external VIP on 6443, and nodes stay NotReady or flap

kubelet on the nodes cannot reach the external load-balancer VIP on port 6443, so nodes never register or cannot report status. Two forms:

- The platform is unavailable after a shared storage pool used by the nodes filled up. Freeing space does not restore the platform; the external load balancer is also broken, and the nodes stay `NotReady` until it is repaired.
- An application Pod restart reports `node is not ready`, nodes move between `NodeNotReady` and `NodeReady`, and kubelet health alerts fire on several nodes, with no sustained memory, disk, PID, or inode pressure. The load balancer in front of port 6443 is interrupted, and the nodes return to `Ready` once it recovers.

### Cause 4: one kube-apiserver behind the VIP hangs or returns 401, while the other masters answer

After kube-apiserver on one master is restarted, `kubectl` fails. A low-privilege kubeconfig whose `server` is the VIP receives HTTP 401 `Unauthorized`, so kubectl reports `the server doesn't have a resource type "pod"`. `/etc/kubernetes/admin.conf` works. Pointing that kubeconfig at master1 or master2 works; pointing it at master3 hangs. Restarting kube-apiserver on master3 restores kubectl.

### Cause 5: HTTP 502 on pipeline and console writes during a network fluctuation

DevOps pipeline builds return HTTP 502 (`"StatusCode": 502`, `"Status": "Failure"`), and saving a Deployment YAML on the console fails the same way. kube-apiserver average latency peaks above 200 ms, with no kube-apiserver alert. etcd logs have no `leader changed`, the etcd Pods are `Running`, the API server did not restart, node load is normal, and the API server log has no timeout line. A network fluctuation causes it, and operations recover without a control-plane change.

### Cause 6: HAProxy LimitNOFILE=4096, and VIP port 443 times out in the TLS handshake

`kubectl` against the VIP fails with `couldn't get current server API group list: Get "https://<VIP>/api?timeout=32s": net/http: TLS handshake timeout`. Direct calls to the master IPs succeed, and only port 443 is slow. A curl from a client to the VIP shows the TCP connect in milliseconds and the TLS handshake finishing only after tens of seconds. `LimitNOFILE` of the HAProxy service is `4096`; with about 2000 concurrent connections, bidirectional TCP forwarding uses up those descriptors and clients time out. Changing the etcd heartbeat or the HAProxy process model does not fix it.

### Cause 7: global HAProxy timeouts left far above the defaults, so connections release slowly

API calls time out; restarting HAProxy helps, then the timeouts return. kube-apiserver CPU can be high, and the global HA connection count is high (`netstat -an | grep ESTABLISHED | wc -l` in the thousands). The `defaults` section of `/etc/haproxy/haproxy.cfg` has `timeout client 240m` and `timeout server 240m`, which release idle connections far too slowly. API server log lines such as `couldn't get resource list for admission.certmanager.k8s.io/v1beta1` in the same window do not explain the load.

### Cause 8: the cluster status is abnormal and the CNI is suspected, but the API VIP on 6443 is unreachable

The platform shows a business cluster as abnormal. A connectivity test to the cluster VIP on port 6443 fails, and `journalctl -fu kubelet` on a node shows every API call to the VIP timing out:

- `failed to list *v1.ConfigMap` (and `*v1.Secret`, `*v1.CSIDriver`) with `dial tcp <vip>:6443: i/o timeout`
- `"Error updating node status, will retry" err="error getting node ...: net/http: request canceled while waiting for connection (Client.Timeout exceeded while awaiting headers)"` and `"Unable to update node status" err="update node status exceeds retry count"`
- projected volume `kube-api-access-*` failing with `failed to fetch token: ... dial tcp <vip>:6443: i/o timeout`

The VIP forwarding on the network side is broken, not the CNI.

### Cause 9: the platform kubeconfig Secret expired, and kubectl on the node has no kubeconfig

The platform cannot be accessed, and `kubectl` on a node cannot connect to the API server, while the API servers and the VIP are healthy. Two separate things are involved: the client certificate in the platform-side Secret `<cluster>-kubeconfig` in `cpaas-system` on global has expired (about one year after the cluster was created; fixed in 4.3 and later), and `kubectl` on the node is run without a kubeconfig.

## Resolution

### Cause 1: the external load balancer has no health check, so a long etcd restart keeps receiving VIP traffic

Compare the local API and the VIP from a master and from a worker:

```bash
kubectl -n kube-system get pods -l component=kube-apiserver -o wide
curl -k --max-time 5 https://127.0.0.1:6443/healthz || true
curl -k --max-time 5 https://<vip>:6443/healthz || true
```

Worker success through the VIP while a master's local healthz fails means the VIP still sends traffic to the bad member. Enable health checks on the load balancer's API pool with the load balancer's own procedure, so that a down master is taken out of rotation. No etcd membership change is part of this repair.

### Cause 2: the VIP TLS handshake returns no server certificate, connection reset by peer

```bash
echo | openssl s_client -connect <node-ip>:6443 2>/dev/null | openssl x509 -noout -subject -dates || true
echo | openssl s_client -connect <vip>:6443 2>/dev/null | openssl x509 -noout -subject -dates || true
curl -k --max-time 5 https://<node-ip>:6443/healthz || true
```

When the node IP returns a certificate and a health body, and the VIP handshake returns no certificate or resets, have the network owner change the forwarding path to plain layer-4 TCP without TLS handling. Local certificates, kubeconfig, and manifests need no edit.

### Cause 3: kubelet cannot reach the external VIP on 6443, and nodes stay NotReady or flap

```bash
curl -k --max-time 5 https://<vip>:6443/healthz || true
sudo journalctl -u kubelet --since "30 min ago" | grep <vip> || true
kubectl describe node <node-name> | grep -A5 Conditions
```

Free a full storage pool if etcd or the container runtime has no space, but expect that alone not to be enough. Repair the external load balancer so that kubelet reaches `<vip>:6443`; the nodes then return to `Ready` and the platform components come back. When nodes flap without pressure conditions, wait for the load balancer to recover; no etcd or manifest change is needed.

### Cause 4: one kube-apiserver behind the VIP hangs or returns 401, while the other masters answer

1. Identify the master whose `:6443` hangs while the others return a health body. Use `admin.conf`, so that a 401 from the VIP kubeconfig is not mistaken for a dead API:

   ```bash
   export KUBECONFIG=/etc/kubernetes/admin.conf
   curl -k --max-time 5 https://<master-ip>:6443/healthz || true
   ```

2. Restart kube-apiserver on that master by moving its static Pod manifest out and back.

   > **Warning:** Moving `kube-apiserver.yaml` out of the manifests directory stops kube-apiserver on this master until the file is restored. Only on the one master whose endpoint hangs, in a maintenance window, while another master still serves `admin.conf`. Rollback: `sudo mv /tmp/kube-apiserver.yaml.restart /etc/kubernetes/manifests/kube-apiserver.yaml`. No etcd data is touched.

   ```bash
   sudo mv /etc/kubernetes/manifests/kube-apiserver.yaml /tmp/kube-apiserver.yaml.restart
   sleep 20
   sudo mv /tmp/kube-apiserver.yaml.restart /etc/kubernetes/manifests/kube-apiserver.yaml
   ```

3. Wait until that Pod is Ready and its `:6443` answers; kubectl through the VIP then lists Pods. A 401 against every master, including with `admin.conf`, is not this cause; see Cause 9.

### Cause 5: HTTP 502 on pipeline and console writes during a network fluctuation

```bash
kubectl -n kube-system get pods -l 'component in (etcd,kube-apiserver)'
kubectl -n kube-system logs etcd-<node-name> --tail=200 | grep -F 'leader changed' || true
```

No `leader changed`, no API server restart, no timeout line in the API server log, and a 502 that later clears: leave the control plane alone and check the network path with its owner.

### Cause 6: HAProxy LimitNOFILE=4096, and VIP port 443 times out in the TLS handshake

1. Confirm the signature:

   ```bash
   systemctl show haproxy | grep -i LimitNOFILE
   curl -k -o /dev/null -s --max-time 60 -w 'tcp=%{time_connect} tls=%{time_appconnect} total=%{time_total}\n' https://<vip>/healthz
   ls /proc/$(pidof -s haproxy)/fd | wc -l
   ```

   A TCP connect in milliseconds with `tls=` in tens of seconds, `LimitNOFILE=4096`, and an open-descriptor count near 4096 confirm it.

2. Raise the limit with a drop-in and restart HAProxy.

   > **Warning:** `systemctl restart haproxy` drops VIP forwarding until the process is back, and clients using the VIP fail across the restart. Only when the handshake timeout and the `4096` limit are both confirmed, in a maintenance window. Rollback: remove the drop-in, run `systemctl daemon-reload`, and restart HAProxy again.

   ```bash
   sudo systemctl edit haproxy
   # add:
   # [Service]
   # LimitNOFILE=200000
   sudo systemctl daemon-reload
   sudo systemctl restart haproxy
   systemctl show haproxy | grep -i LimitNOFILE
   ```

### Cause 7: global HAProxy timeouts left far above the defaults, so connections release slowly

1. Read the loaded timeouts and the connection count:

   ```bash
   grep -n -A10 '^defaults' /etc/haproxy/haproxy.cfg | grep -i timeout
   netstat -an | grep ESTABLISHED | wc -l
   ```

2. Restore the default timeouts in the `defaults` section and reload HAProxy.

   > **Warning:** Reloading HAProxy briefly interrupts new VIP connections. Only when the current file shows timeouts longer than the values below. Rollback: `sudo cp /etc/haproxy/haproxy.cfg.before-timeout /etc/haproxy/haproxy.cfg` and reload again.

   ```text
   timeout connect 10s
   timeout client 300s
   timeout server 300s
   ```

   ```bash
   sudo cp /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg.before-timeout
   sudo vi /etc/haproxy/haproxy.cfg
   sudo haproxy -c -f /etc/haproxy/haproxy.cfg
   sudo systemctl reload haproxy
   ```

   The timeouts do not return after this change.

### Cause 8: the cluster status is abnormal and the CNI is suspected, but the API VIP on 6443 is unreachable

```bash
nc -vz -w 3 <vip> 6443
curl -k --max-time 5 https://<vip>:6443/healthz || true
curl -k --max-time 5 https://<master-ip>:6443/healthz || true
```

When the VIP does not answer on 6443 and a master IP does, have the network team that owns the load balancer or VIP device restore the forwarding. The cluster status returns to normal with no change inside the cluster; do not restart CNI components or delete CNI state for this signature. If both the VIP and the master IPs answer, continue with the CNI and node checks.

### Cause 9: the platform kubeconfig Secret expired, and kubectl on the node has no kubeconfig

1. On a node, run `kubectl` with the admin kubeconfig, or copy it into place:

   ```bash
   kubectl --kubeconfig /etc/kubernetes/admin.conf get nodes
   mkdir -p /root/.kube && cp /etc/kubernetes/admin.conf /root/.kube/config
   ```

2. On global, check the client certificate of the cluster's kubeconfig Secret:

   ```bash
   kubectl get secret -n cpaas-system <cluster>-kubeconfig -o jsonpath='{.data.value}' \
     | base64 -d | awk '/client-certificate-data/ {print $2}' | base64 -d | openssl x509 -noout -enddate
   ```

3. If `notAfter` is in the past, back up and delete the Secret so that it is regenerated with a renewed certificate, on the global cluster and, in a disaster-recovery setup, on the standby global cluster as well. Follow Cause 2 of "Console returns HTTP 500 or clusters show abnormal because the global-kubeconfig or cluster kubeconfig Secret expired on ACP" for the procedure and its Warning, then run the check in step 2 again.

## Diagnostic Steps

```bash
curl -k --max-time 5 https://127.0.0.1:6443/healthz || true
curl -k --max-time 5 https://<vip>:6443/healthz || true
echo | openssl s_client -connect <vip>:6443 2>/dev/null | openssl x509 -noout -subject -dates || true
kubectl --kubeconfig /etc/kubernetes/admin.conf get nodes
kubectl --kubeconfig /etc/kubernetes/admin.conf -n kube-system get pods -l component=kube-apiserver -o wide
```

- The VIP still reaches a master whose local healthz fails, and the load balancer has no health check: Cause 1.
- The node IP presents a certificate, the VIP handshake does not, and kubelet logs `connection reset by peer`: Cause 2.
- kubelet cannot open the VIP, or nodes flap `NotReady` with no pressure while the load balancer is interrupted: Cause 3.
- One master hangs, `admin.conf` and the other masters work, and the VIP kubeconfig gets 401: Cause 4.
- 502, latency above 200 ms, no leader change, no API server restart: Cause 5.
- VIP 443 TLS handshake timeout, master IP works, `LimitNOFILE=4096`: Cause 6.
- API timeouts return after a HAProxy restart, with timeouts far longer than connect 10s / client 300s / server 300s: Cause 7.
- Cluster abnormal in the platform, CNI suspected, `nc -vz <vip> 6443` fails while a master IP answers: Cause 8.
- The VIP and the API servers answer, `kubectl --kubeconfig /etc/kubernetes/admin.conf` works on the node, and the `<cluster>-kubeconfig` client certificate has expired: Cause 9.
- `database space exceeded`, `slow fdatasync`, or etcd leader changes while the VIP answers: see "kube-apiserver readiness alerts and etcd leader changes from disk or backup IO on ACP".
