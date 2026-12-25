---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Application creation fails with an istiod sidecar-injector webhook timeout after an etcd rollback on ACP

## Issue

An application fails to start, and the event of the workload shows that the admission call to the istiod sidecar injector timed out:

```text
failed calling webhook "namespace.sidecar-injector.istio.io": failed to call webhook: Post "https://istiod.istio-system.svc:443/<path>": context deadline exceeded
```

At the same time Pods in the cluster cannot reach each other through Service names, although reaching a Pod directly by its Pod IP works. The cluster's etcd data had been rolled back before the problem appeared.

## Root Cause

### Cause 1: kube-proxy keeps a stale resourceVersion after an etcd data rollback, so Service rules are missing or wrong

kube-proxy watches Services and Endpoints through the API server and keeps the `resourceVersion` it has seen. After the cluster's etcd data is rolled back to an earlier state, the records in etcd and the `resourceVersion` kube-proxy holds no longer agree, so kube-proxy cannot list and watch the API server properly. With the watch failing, the iptables rules that forward a Service address to its backends are abnormal or missing on the nodes. Service traffic then does not reach any backend, so containers cannot connect to each other through Service names.

The call from the API server to the `namespace.sidecar-injector.istio.io` webhook is one of these Service calls: it goes to the istiod Service address, `istiod.istio-system.svc:443`, and ends with `context deadline exceeded`. istiod itself can be healthy while this happens.

## Resolution

### Cause 1: kube-proxy keeps a stale resourceVersion after an etcd data rollback, so Service rules are missing or wrong

1. Confirm that kube-proxy is failing to list or watch, and save the Pod names:

   ```bash
   kubectl -n kube-system get pods -o wide | grep kube-proxy
   kubectl -n kube-system logs <kube-proxy-pod> --tail=100 | grep -iE 'resourceVersion|too old resource version|failed to list|failed to watch|conflict'
   ```

   Lines about `resourceVersion` (for example a watch that cannot continue because of a version conflict) confirm this cause.

2. Restart kube-proxy on every node.

   > **Warning:** While a kube-proxy Pod restarts, Service rules on its node are not updated. Delete the Pods after confirming the log lines above; the DaemonSet recreates each Pod, so there is nothing to roll back.

   ```bash
   kubectl -n kube-system delete pod <kube-proxy-pod> [<kube-proxy-pod> ...]
   kubectl -n kube-system get pods -o wide | grep kube-proxy
   ```

   Wait until every kube-proxy Pod is `Running` again, then test that a Pod can reach another Service by its name.

3. Restart istiod, istio-cni and the related Service Mesh components.

   > **Warning:** Restarting istiod and istio-cni interrupts configuration pushes and sidecar injection for a short time, and new Pods created during the restart may wait for injection. Do this only after kube-proxy has been restarted and Service names work again. Rollback: none is needed, the controllers recreate the Pods.

   ```bash
   kubectl get pods -A | grep -E 'istiod|istio-cni'
   kubectl -n <istiod-namespace> rollout restart deployment/<istiod-deployment>
   kubectl -n <istio-cni-namespace> rollout restart daemonset/<istio-cni-daemonset>
   kubectl -n <istiod-namespace> rollout status deployment/<istiod-deployment>
   ```

4. Create the application again. The webhook error is gone from its events and the application starts.

## Diagnostic Steps

1. kube-proxy Pods and their logs. Version conflict or list/watch errors here point at this cause:

   ```bash
   kubectl -n kube-system get pods -o wide | grep kube-proxy
   kubectl -n kube-system logs <kube-proxy-pod> --tail=100 | grep -iE 'resourceVersion|failed to list|failed to watch|conflict'
   ```

2. Check the Service rules on a node. A kube-proxy that cannot watch leaves Service chains missing, so the count is smaller than the number of Services or the specific Service has no chain:

   ```bash
   iptables-save -t nat | grep -c 'KUBE-SVC'
   kubectl get svc -A | grep -vc '^NAMESPACE'
   ```

   Counts far apart, or an existing Service with no chain in `iptables-save -t nat | grep <service-name>`, mean the rules were not programmed.

3. Check istiod itself, to separate this cause from a failing istiod. Healthy istiod Pods with endpoints, while Service calls still time out, point at Service routing and this cause:

   ```bash
   kubectl -n istio-system get pods,endpoints
   kubectl get validatingwebhookconfigurations,mutatingwebhookconfigurations | grep -i sidecar-injector
   ```

   If istiod Pods are not `Running` or the `istiod` Service has no endpoints, the webhook fails because of istiod, not because of the Service rules.

4. Test name-based access from a Pod. Reaching a Service address fails while the same Service's Pod IP answers, which matches this cause:

   ```bash
   kubectl -n <namespace> exec <pod> -- curl -sS -m 5 -k https://kubernetes.default.svc/healthz
   kubectl -n <namespace> get pods -o wide
   ```
