---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "3.16"
  - "3.18"
  - "4.0"
  - "4.1"
  - "4.2"
  - "4.3"
  - "4.4"
---

# Project stays Creating, auth-controller2 webhook deleted, or a cluster, component or health check shows abnormal on ACP

## Issue

The console is open, but platform objects are drawn in a state that does not match the cluster:

- The platform shows a business cluster and its nodes as abnormal, while `kubectl get nodes` on that cluster is `Ready`.
- A project never leaves the creating state. `auth-controller2` logs errors, an OIDC integration error appears, or the `global` cluster fails to list Pods at the same time.
- `validatingwebhookconfiguration/auth-controller2` is missing from the `global` cluster.
- The cluster function-component status is abnormal while the component containers are Running.
- Several platform health checks fail together (for example `metis`, `mysql`, `nevermover`, `olm`, `kube-scheduler`, `csi`, `metallb`, and `vmagent`).

`kubectl` on the named object is the referee. Restarting display components (`apollo`, `erebus`, `sentry`) does not fix an object that is itself wrong or a controller that is stuck.

Related articles: application details that return 404, HPAs missing from the page, OAM applications that cannot be stopped, and garbage-collected Ingresses are covered in [Application details return 404, an HPA is missing, Stop does nothing, or an Ingress is garbage-collected on ACP](Application_details_return_404_an_HPA_is_missing_Stop_does_nothing_or_an_Ingress_is_garbage-collected_on_ACP.md).

## Root Cause

### Cause 1: the cluster view is abnormal because alauda-manager on global is stuck

The platform draws a business cluster and its nodes as abnormal. On that cluster the nodes are `Ready`, leftover Pods are mostly completed Jobs, and `kubelet` is active. The browser shows `apollo` errors, and restarting `apollo`, `erebus`, and `sentry` does not bring the view back. On the `global` cluster the Kubernetes ModuleInfo (`minfo`) of that cluster shows an error, while the business cluster's AppReleases do not. Latency from `global` to the business cluster swings (about 50 to 100 ms and higher), `minfo` calls to the business API on port 6443 time out and are marked failed, and the `alauda-manager` Pod (`cluster-api-provider-alauda-manager`) on `global` is stuck. Restarting it restores the cluster view.

After the view recovers, the console can still mark operators such as the Kafka operator and the Redis operator abnormal while those operators and their instances are Running.

### Cause 2: a project stays Creating because project fields are missing

Project creation never finishes. The stuck project's YAML lacks fields that a project which finished creating has, and the same-named namespace on the business cluster lacks the project association (on ACP the label `cpaas.io/project`). `auth-controller2` cannot reconcile the incomplete object; the OIDC error and the failed Pod listing that appear at the same time follow from it and clear together with it.

### Cause 3: ValidatingWebhookConfiguration auth-controller2 was deleted

`validatingwebhookconfiguration/auth-controller2` is gone from the `global` cluster because it was deleted. The object contains certificate data specific to this platform, so creating a replacement from another cluster's YAML is not a suitable recovery, even when both run the same platform version. The AppRelease (`ars`) that owns `auth-controller2` recreates the webhook when it is updated.

### Cause 4: a function component looks abnormal because one compute node is abnormal

The cluster function-component status is abnormal, other containers are Running, and one compute node is abnormal. The component status follows the node: restoring that node brings the component status back.

### Cause 5: several platform health checks fail and olm-registry-platform is OOMKilled

Health checks fail together for several platform services. On the `global` cluster, `olm-registry-platform` in `cpaas-system` keeps restarting and its last state is `OOMKilled`. Its memory limit is too low; raising the limit in the `olm-registry` ConfigMap lets the Pod stay up. The other failures in the same window are single request timeouts inside the tolerated range, and those Pods do not restart.

## Resolution

### Cause 1: the cluster view is abnormal because alauda-manager on global is stuck

1. On the business cluster, confirm the nodes are `Ready`. From the `global` side, confirm the business API times out on port 6443 and that `alauda-manager` is the Pod that is stuck:

   ```bash
   kubectl get nodes
   kubectl get pods -A | grep alauda-manager
   curl -k --max-time 5 https://<business-api-address>:6443/readyz
   ```

2. Restart the stuck Deployment on `global`.

   > **Warning:** Restarting `cluster-api-provider-alauda-manager` pauses cluster-view updates until the new Pod is Ready. Precondition: only when the platform node status is wrong, the business nodes are `Ready`, and this Pod is stuck after `apollo`, `erebus`, and `sentry` were already restarted. It does not open a port 6443 path that is still timing out. Rollback: the Pod returns from the same spec.

   ```bash
   kubectl rollout restart deployment -n <namespace> cluster-api-provider-alauda-manager
   kubectl rollout status deployment -n <namespace> cluster-api-provider-alauda-manager
   ```

3. The cluster view follows the nodes again. If an operator such as Kafka or Redis still looks abnormal, compare with `kubectl` before repairing it; the operator and its instances can already be healthy.

### Cause 2: a project stays Creating because project fields are missing

1. Compare the stuck project with one that finished creating:

   ```bash
   kubectl get project <stuck> -o yaml > "$HOME/stuck-project.yaml"
   kubectl get project <healthy> -o yaml > "$HOME/healthy-project.yaml"
   diff -u "$HOME/healthy-project.yaml" "$HOME/stuck-project.yaml"
   kubectl get ns <project-name> --show-labels
   ```

2. Add the spec and label fields that the healthy project has and the stuck one lacks. Leave `metadata.uid` and `resourceVersion` unchanged. On the business cluster, set the association label when the healthy project's namespace has it and this namespace does not.

   > **Warning:** Writing project fields or the namespace label `cpaas.io/project` changes which project owns that namespace and can unblock or re-route admission. Precondition: only when the project is stuck creating and the diff shows those fields missing. Keep the exports. Rollback: apply the stuck project's export and remove the label you added.

   ```bash
   kubectl edit project <stuck>
   kubectl label namespace <project-name> cpaas.io/project=<project-name>
   ```

3. The project status and `auth-controller2` return to normal.

### Cause 3: ValidatingWebhookConfiguration auth-controller2 was deleted

1. Confirm the webhook is absent and find the AppRelease that owns `auth-controller2`:

   ```bash
   kubectl get validatingwebhookconfiguration auth-controller2
   kubectl get ars -n cpaas-system | grep -i auth
   ```

2. Update that AppRelease so that its controller recreates the webhook. One reversible way to produce an update is to add an annotation:

   > **Warning:** Do this only when `validatingwebhookconfiguration/auth-controller2` is confirmed absent. Do not `kubectl apply` a webhook manifest taken from another environment. Rollback of the annotation: `kubectl annotate ars -n cpaas-system <ars-name> recreate-at-`. If the recreated webhook is still wrong, collect the `ars` status instead of deleting the webhook again.

   ```bash
   kubectl annotate ars -n cpaas-system <ars-name> recreate-at="$(date -Iseconds)" --overwrite
   kubectl get validatingwebhookconfiguration auth-controller2
   ```

3. The webhook exists again after the AppRelease reconciles.

### Cause 4: a function component looks abnormal because one compute node is abnormal

```bash
kubectl get nodes
kubectl describe node <node-name> | sed -n '/Conditions/,/Addresses/p'
```

Return the abnormal compute node to `Ready` with the repair that its fault requires. The function-component status follows that recovery; no component reinstall is needed.

### Cause 5: several platform health checks fail and olm-registry-platform is OOMKilled

1. Confirm the termination reason and find the ConfigMap:

   ```bash
   kubectl get pods -n cpaas-system | grep olm-registry
   kubectl describe pod -n cpaas-system <olm-registry-pod> | grep -E 'OOMKilled|Reason|Exit Code'
   kubectl get cm -n cpaas-system | grep olm-registry
   ```

2. Export the ConfigMap, then raise the memory limit value it already contains.

   > **Warning:** A higher memory limit lets `olm-registry-platform` use more RAM and can pressure the node. Precondition: only when this Pod's last termination is `OOMKilled`. Rollback: apply the exported ConfigMap. Leave the limits of the services whose checks failed only once, without a restart, unchanged.

   ```bash
   kubectl get cm -n cpaas-system <olm-registry-configmap> -o yaml > "$HOME/olm-registry-cm.yaml"
   kubectl edit cm -n cpaas-system <olm-registry-configmap>
   ```

3. The `olm-registry-platform` Pod stays Running. A health-check row that was a single in-tolerance timeout does not need a restart.

## Diagnostic Steps

```bash
kubectl get nodes
kubectl get project <project> -o yaml
kubectl get validatingwebhookconfiguration auth-controller2
kubectl get pods -A | grep -E 'alauda-manager|auth-controller2|olm-registry'
```

```text
platform node status abnormal, business nodes Ready, alauda-manager stuck -> Cause 1
project stuck creating, project fields or namespace label missing         -> Cause 2
validatingwebhookconfiguration auth-controller2 is gone                    -> Cause 3
function component abnormal, one compute node abnormal                     -> Cause 4
several health checks red, olm-registry-platform OOMKilled                 -> Cause 5
```

A business cluster that shows 0 nodes because `global` cannot reach its API server is covered in [Console is inaccessible or a business cluster shows 0 nodes because global cannot reach an API server on ACP](Console_is_inaccessible_or_a_business_cluster_shows_0_nodes_because_global_cannot_reach_an_API_server_on_ACP.md).
