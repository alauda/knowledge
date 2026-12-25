---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 3.18.x
  - 4.1.x
  - 4.2.x
  - 4.3.x
  - 4.4.x
---

# Node add check reports the platform image registry unreachable although the registry port is open on ACP

## Issue

While hosts are added to a newly created cluster, the add-host page runs a host check after **Add** is clicked, and one item fails:

```text
访问镜像仓库地址：节点无法访问平台镜像仓库地址<registry-domain>，将导致节点部署失败
```

(Access registry address: the node cannot access the platform image registry address `<registry-domain>`, which will cause node deployment to fail.) The node cannot be added while this item fails.

On the host being added, `telnet <registry-domain> 11443` connects, and `curl` against port `11443` returns `404`. From the host's point of view, the registry seems to be reachable.

The check runs `validator_tmp` on the node over SSH, uses the registry address and port the platform is configured with, resolves the name with the node's resolver, and has a time limit. The registry line can therefore also be caused by the clock, a truncated `validator_tmp`, a second port that is not open, or a slow DNS server (Causes 2 to 5).

## Root Cause

### Cause 1: the registry address checker fails although the node reaches the registry

The host check is run by the `cluster-api-provider-alauda-apiservice` Deployment in the `cpaas-system` namespace of the `global` cluster. One of its checkers, `VALIDATE_REGISTRY_ADDR`, tests whether the node can access the platform image registry at the registry address the platform is configured with. A failed checker blocks the node addition.

The two manual tests do not show the same thing as the checker:

- A successful `telnet` proves only that a TCP connection to that port opens.
- `404` from `curl https://<registry-domain>:11443/` is a normal answer from a container registry, whose API is served under `/v2/`. It shows that something answers on the port, not that the registry API is usable from the node by its configured name.

When the node really reaches the registry by its configured address and the checker still fails, the reason for the failure is not established. The way forward is to confirm the access by hand and skip the checker for the node addition.

### Cause 2: the clocks are not synchronized and the registry line is a side effect

The availability check fails on every node with the registry line, `i/o timeout` errors, and `validator_tmp` file-creation failures, while the node reaches the registry on 11443. The real fault is that the nodes are not time-synchronized. When several nodes are added at once on 4.2.4, the add can time out with no error at all: in the browser developer tools the `exec?ignore_warning=false` request fails with `X-Error: 504` after about 140 seconds. Adding a single node shows the reasons: a clock offset of 16 seconds (the check allows 10), the registry line, and `dial tcp <ip>:6443: connect: connection refused` from global. In that case the primary and standby global clusters were 16 seconds apart, and the new node could not resolve the platform domain name.

### Cause 3: validator_tmp on the node is truncated: Exec format error

The registry line appears together with other network lines, and the provider log or the UI names the real reason:

```text
VALIDATE_REGISTRY_ADDR ... exit code 126: stderr bash: /usr/local/bin/validator_tmp: cannot execute binary file: Exec format error
```

The validator binary copied to the node is incomplete; `file /usr/local/bin/validator_tmp` reports `data`, and the file is far smaller than a good copy. Every check that runs the validator then reports a network failure, so the screen looks like a network problem.

### Cause 4: TCP 443 from the nodes to the platform is not open

While a business cluster is deployed, adding its nodes fails on the registry line although a port test from the node to the registry succeeded. The path that is missing is TCP 443 from the business cluster nodes to the platform; a successful test of one port does not cover the 443 path the check needs.

### Cause 5: the registry domain resolves slowly because the first nameserver times out

The registry line fails, and `telnet` from the node to the registry IP on 443 connects. On the node:

- `ping <registry-domain>` answers with 0% packet loss, but name resolution before the first reply is slow, while `ping <registry-ip>` answers at once.
- `curl https://<registry-domain>` hangs or answers late, while a request by IP answers at once.
- `/etc/resolv.conf` lists two `nameserver` entries, and `nslookup <registry-domain>` prints `;; communications error to <first-nameserver>#53: timed out` several times before the second nameserver answers with the registry address.

The network between the node and its first DNS server is slow, so every lookup of the registry domain waits for that server to time out, and the check gives up first.

## Resolution

### Cause 1: the registry address checker fails although the node reaches the registry

1. On the `global` cluster, read the registry addresses the provider uses, and any checkers that are already skipped:

   ```bash
   kubectl -n cpaas-system set env deployment/cluster-api-provider-alauda-apiservice --list \
     | grep -E 'PLATFORM_URL|REGISTRY_ADDRESS|SKIP_CHECKERS'
   ```

2. On the host being added, test that registry address by name, over HTTPS, against the registry API:

   ```bash
   time getent hosts <registry-domain>
   curl -k --connect-timeout 5 --max-time 10 -o /dev/null -w '%{http_code}\n' https://<registry-domain>:11443/v2/
   ```

   Expected when the registry is reachable: the name resolves at once to the registry address, and `curl` prints an HTTP status such as `200` or `401`. If resolution is slow or fails, or `curl` times out, the check is right: fix name resolution or the network path from the node first. If the nodes of the cluster cannot reach the address of the platform built-in registry at all, give the registry an address they can reach (see "Add External Address for Built-in Registry" in the ACP documentation).

3. Only when step 2 succeeds, skip the registry checker on the provider. Add the checker names to the `SKIP_CHECKERS` environment variable of the Deployment, as one comma-separated value:

   ```text
   SKIP_CHECKERS=VALIDATE_REGISTRY_ADDR,VALIDATE_CONNECT_CLUSTER_ADDRESS
   ```

   If step 1 shows that `SKIP_CHECKERS` already exists, keep its current names and append the new ones; the variable holds a single list.

   > **Warning:** Changing the Deployment environment restarts the `cluster-api-provider-alauda-apiservice` Pod on the `global` cluster; do not run other node or cluster operations until it is `Running` again. A skipped checker no longer protects any node addition: a node that cannot pull images can join and its Pods then stay in `ImagePullBackOff`. Do this only after the manual test in step 2 has succeeded from every host being added. Save the Deployment first; roll back by removing the names again (or `kubectl apply -f` the saved file) as soon as the nodes are added.

   ```bash
   kubectl -n cpaas-system get deployment cluster-api-provider-alauda-apiservice -o yaml > /tmp/cluster-api-provider-alauda-apiservice.yaml
   kubectl -n cpaas-system set env deployment/cluster-api-provider-alauda-apiservice \
     SKIP_CHECKERS=VALIDATE_REGISTRY_ADDR,VALIDATE_CONNECT_CLUSTER_ADDRESS
   kubectl -n cpaas-system rollout status deployment/cluster-api-provider-alauda-apiservice
   ```

4. Add the hosts again from the add-host page.

5. After the nodes have joined, check that Pods on them pull their images and start, then restore the checkers:

   ```bash
   kubectl get pod -A -o wide --field-selector spec.nodeName=<new-node> | grep -v -E 'Running|Completed'
   kubectl -n cpaas-system set env deployment/cluster-api-provider-alauda-apiservice SKIP_CHECKERS-
   ```

   If `SKIP_CHECKERS` held other names before step 3, set it back to that previous value instead of removing it.

The registry checker can have a different name in some versions (for example `VALIDATE_PLATFORM_REGISTRY` with provider image `capi-provider-alauda-apiservice:v4.2.12` during a 4.2.4 global installation, where `SKIP_CHECKERS=VALIDATE_PLATFORM_URL,VALIDATE_PLATFORM_REGISTRY` was used). Take the name from the provider log of your version (Diagnostic Steps, step 1). During a global installation, the provider runs inside the bootstrap cluster on the first node, so the variable is set there.

### Cause 2: the clocks are not synchronized and the registry line is a side effect

1. Check the clock on the new node, on the host that runs `cluster-api-provider-alauda-apiservice`, and, with a primary and standby global pair, on a node of each global cluster:

   ```bash
   kubectl -n cpaas-system get pods -o wide | grep cluster-api-provider-alauda-apiservice
   # on each of those hosts, at the same moment
   date -u; chronyc tracking | grep -E 'System time|Leap'
   # on the new node
   getent hosts <platform-domain>
   ```

2. Synchronize all of them to the same NTP source (see "Configuring chrony / NTP on Cluster Nodes"), and make the platform domain resolvable on the new node.
3. If several nodes only time out (`X-Error: 504`), add one node first to see the individual reasons, then add the others. With the clocks and name resolution fixed, the add proceeds without skipping any checker.

### Cause 3: validator_tmp on the node is truncated: Exec format error

1. Confirm the signature:

   ```bash
   kubectl logs deploy/cluster-api-provider-alauda-apiservice -n cpaas-system --tail=500 | grep -E 'VALIDATE_[A-Z_]+|Exec format error'
   # on the node being added
   file /usr/local/bin/validator_tmp; ls -lh /usr/local/bin/validator_tmp
   ```

2. Replace the validator with a complete copy as described in Cause 3 of "Cluster creation fails before the nodes join: setup script, SSH key, validator copy, NIC check, or CPU architecture on ACP". Do not skip the registry checker for this signature; the network was never the problem.

### Cause 4: TCP 443 from the nodes to the platform is not open

1. Test the exact address and every port the check may use, from the node:

   ```bash
   # on the node being added
   for p in 443 11443; do
     curl -k --max-time 5 -o /dev/null -w "$p %{http_code}\n" "https://<platform-address>:$p/v2/" || echo "$p failed"
   done
   ```

   Any HTTP status (`200`, `401`, `404`) means the connection and TLS handshake work; a timeout or `failed` means that port is still blocked.

2. Open TCP 443 from every node of the business cluster to the platform address, then run the check again.

### Cause 5: the registry domain resolves slowly because the first nameserver times out

1. Measure resolution on the node and query each nameserver on its own:

   ```bash
   cat /etc/resolv.conf
   time getent hosts <registry-domain>
   nslookup <registry-domain> <first-nameserver>
   nslookup <registry-domain> <second-nameserver>
   ```

   A lookup that takes seconds, or `communications error to <nameserver>#53: timed out` from one server while the other answers at once, confirms this cause.

2. Repair the DNS server or the network path to it. Once resolution is fast again, run the check and add the node; no checker needs to be skipped.

## Diagnostic Steps

1. Read the provider log on the `global` cluster for the checker that failed:

   ```bash
   kubectl -n cpaas-system logs deployment/cluster-api-provider-alauda-apiservice --tail=500 | grep -E 'VALIDATE_[A-Z_]+'
   ```

   Expected for this issue: `VALIDATE_REGISTRY_ADDR` reported as failed for the host being added.

2. On the host being added, compare a test by IP with a test by name:

   ```bash
   getent hosts <registry-domain>
   curl -k --connect-timeout 5 -o /dev/null -w '%{http_code}\n' https://<registry-domain>:11443/v2/
   curl -k --connect-timeout 5 -o /dev/null -w '%{http_code}\n' --resolve <registry-domain>:11443:<registry-ip> https://<registry-domain>:11443/v2/
   ```

   - Both requests return an HTTP status quickly: the node reaches the registry; this issue applies, use the Resolution.
   - Only the request with `--resolve` succeeds, or `getent` is slow: the node's name resolution is the problem; fix DNS on the node instead of skipping the checker.
   - Both time out: the registry port is not reachable from the node; fix the network path.

3. Check the other signatures before skipping any checker:

   ```bash
   # on the node being added
   date -u
   file /usr/local/bin/validator_tmp 2>/dev/null
   time getent hosts <registry-domain>
   curl -k --max-time 5 -o /dev/null -w '%{http_code}\n' https://<registry-domain>/v2/
   ```

   - A clock offset of more than 10 seconds from the host that runs the provider Pod, or `X-Error: 504` when several nodes are added: Cause 2.
   - `Exec format error`, or `file` reports `data`: Cause 3.
   - Port 11443 answers and port 443 times out: Cause 4.
   - `getent hosts` takes seconds, or `nslookup` shows `communications error ... timed out` for one nameserver: Cause 5.
   - Every manual test passes quickly and the clock is right: Cause 1.
