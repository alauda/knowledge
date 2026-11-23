---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.2.x
---

# Node add check reports the platform image registry unreachable although the registry port is open on ACP

## Issue

While hosts are added to a newly created cluster, the add-host page runs a host check after **Add** is clicked, and one item fails:

```text
访问镜像仓库地址：节点无法访问平台镜像仓库地址<registry-domain>，将导致节点部署失败
```

(Access registry address: the node cannot access the platform image registry address `<registry-domain>`, which will cause node deployment to fail.) The node cannot be added while this item fails.

On the host being added, `telnet <registry-domain> 11443` connects, and `curl` against port `11443` returns `404`. From the host's point of view, the registry seems to be reachable.

## Root Cause

### Cause 1: the registry address checker fails although the node reaches the registry

The host check is run by the `cluster-api-provider-alauda-apiservice` Deployment in the `cpaas-system` namespace of the `global` cluster. One of its checkers, `VALIDATE_REGISTRY_ADDR`, tests whether the node can access the platform image registry at the registry address the platform is configured with. A failed checker blocks the node addition.

The two manual tests do not show the same thing as the checker:

- A successful `telnet` proves only that a TCP connection to that port opens.
- `404` from `curl https://<registry-domain>:11443/` is a normal answer from a container registry, whose API is served under `/v2/`. It shows that something answers on the port, not that the registry API is usable from the node by its configured name.

When the node really reaches the registry by its configured address and the checker still fails, the reason for the failure is not established. The way forward is to confirm the access by hand and skip the checker for the node addition.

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
