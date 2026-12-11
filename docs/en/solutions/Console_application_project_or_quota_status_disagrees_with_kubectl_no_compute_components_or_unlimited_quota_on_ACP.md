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

# Console application, project, or quota status disagrees with kubectl: no compute components or unlimited quota on ACP

## Issue

The console is up, but an application, a project, a quota page, or a node list does not match the API:

- A native or Helm Chart application shows no compute components (`0/0`, `无计算组件(0/0)`, "no compute components") while its workloads are Running.
- A native application shows `Failed` while every workload is Running.
- An ALB project dropdown omits a project that is already associated.
- After a project quota is configured (**Update Quota** with CPU, memory, and Pods values), the project details page still shows every quota as unlimited (`不限制`, "unlimited") and allocation as `0.00 / 不限制`.
- Users of a custom role get HTTP 403 on one cluster's node list after an upgrade to 4.2.
- A project shows an abnormal or error status, or creating or updating a project fails admission.
- Project quota updates fail and the overview quota does not match the YAML.

`kubectl` on the same object is the referee. If the object is already wrong, fix the object. If the object is right and the page is wrong, the usual writers are `metis` (`system:serviceaccount:cpaas-system:metis`) and the `global` `auth-controller2`.

## Root Cause

### Cause 1: metis cannot impersonate groups, so native applications show no compute components

The application shows no compute components, or `0/0`, while the Deployments are Running. The application event or API error is:

```text
groups "<name>" is forbidden: User "system:serviceaccount:cpaas-system:metis" cannot impersonate resource "groups" in API group "" at the cluster scope
```

The `metis` ClusterRole allows impersonating `users` but not `groups`. The same error appears for Helm Chart applications whose workloads are up. This is a product defect; adding the missing permission clears the list. The same fault is Cause 9 of [Application updates are slow, status stays Failed or Processing, or delete hangs because of captain on ACP](Application_updates_are_slow_status_stays_Failed_or_Processing_or_delete_hangs_because_of_captain_on_ACP.md).

### Cause 2: assemblyPhase is Failed while every workload is Running because the TLS key does not match

`kubectl` shows Running workloads, Ready counts, and no recent events, but `spec.assemblyPhase` is `Failed` even though the Running condition says all workloads are running. `metis` logs `Failed to handle Application` and `invalid secret <namespace>/<tls-secret>: certificate and private key do not match` during the Ingress certificate check. The certificate and key in the TLS Secret disagree, so `metis` will not mark the application succeeded. Editing `assemblyPhase` to `Succeeded` does not fix the Secret.

### Cause 3: auth-controller2 deleted the ProjectQuota with reason no-valid-binding

The namespace under the project exists, but the ProjectQuota is gone: `auth-controller2` on the `global` cluster garbage-collected it with reason `no-valid-binding`, although the ProjectBinding was present and labeled correctly. The garbage collection decided from a cached ProjectBinding snapshot and did not read the API again before the delete. On 4.2 every `auth-controller2` replica runs that garbage collection, which makes the race more likely. It is fixed in 4.2.6, 4.3.3, and 4.4.0.

### Cause 4: the project quota page stays unlimited on 4.2.2

Quotas were saved, but the project page still shows CPU, memory, and Pods as unlimited, with allocation `0.00 / 不限制`. This is a known 4.2.2 defect, fixed in 4.2.3.

### Cause 5: HTTP 403 listing nodes for a custom role after an upgrade to 4.2

Users of a custom role, including platform administrators who use it, get 403 on one cluster's node list while other clusters are fine. The API is `GET /kubernetes/<cluster>/api/v1/nodes` with `cannot list resource "nodes" in API group "" at the cluster scope`. The ClusterRole for the custom role did not get the new version label after the upgrade, so user bindings created after the upgrade do not match the full role; bindings created before still work. It is fixed in 4.2.5, 4.3.2, and 4.4.

### Cause 6: project status is wrong with ProjectNamespaceConflict 409

Creating or updating a project fails admission. `kubectl describe` on the project in the `global` cluster shows the webhook `project-clusters.auth.cpaas.io` returning `ProjectNamespaceConflict` (HTTP 409). A namespace with the project's name already exists on the `global` cluster, on the bound cluster, or on both. Creating a project also creates that namespace, so the leftover namespace blocks it.

### Cause 7: quota updates fail because a global node is damaged

The quota on the overview does not match the YAML and project quota updates fail, while the namespace and project YAML are already what you intend. A damaged node in the `global` cluster blocks the write; after the node is repaired, updates work. This is not the 4.2.2 display defect in Cause 4.

### Cause 8: a Helm Chart application shows no compute components because metis cannot impersonate users

In **Application Management** > **Native Applications**, a Helm Chart application shows `无计算组件(0/0)` although it contains DaemonSets and Deployments, some Running and some stopped or processing. Readiness is not required for that list: the application and its workloads are associated through labels. The ClusterRole `metis` lacks `impersonate` on `users`. This is fixed in 4.2.3. Cause 1 is the separate error `cannot impersonate resource "groups"`.

### Cause 9: the project is still bound to a cluster that was deleted

The project is displayed as abnormal. One of the clusters bound to the project is abnormal and has already been deleted from the platform, but the project still lists it. The binding was not removed before the cluster was deleted, so the project keeps reporting the missing cluster.

### Cause 10: leftover Tekton CRDs block quota reconciliation

ResourceQuota usage or limits remain stale, or a newly imported namespace shows unlimited quota after an update. The `kube-controller-manager` log contains `timed out waiting for quota monitor sync`. Tekton is no longer used, but its CRDs remain. The leftover Tekton resources can keep the controller from completing quota reconciliation, so the ResourceQuota status and console display do not update.

## Resolution

### Cause 1: metis cannot impersonate groups, so native applications show no compute components

1. Check the permission and find the ClusterRole bound to `metis`:

   ```bash
   kubectl auth can-i impersonate groups --as=system:serviceaccount:cpaas-system:metis
   kubectl get clusterrolebinding -o jsonpath='{range .items[*]}{.roleRef.name}{"\t"}{range .subjects[*]}{.namespace}{"/"}{.name}{" "}{end}{"\n"}{end}' | grep 'cpaas-system/metis'
   ```

2. Add the rule to that ClusterRole.

   > **Warning:** `impersonate` on `groups` lets `metis` act as the named group. Add only that resource on the existing `metis` ClusterRole; do not grant `impersonate` on `*` and do not bind the rule to a wider subject. Rollback: delete the rule you added.

   ```yaml
   - apiGroups: [""]
     resources: ["groups"]
     verbs: ["impersonate"]
   ```

3. `kubectl auth can-i impersonate groups --as=system:serviceaccount:cpaas-system:metis` prints `yes`, and the Running compute components appear.

### Cause 2: assemblyPhase is Failed while every workload is Running because the TLS key does not match

1. Compare the certificate and key moduli:

   ```bash
   kubectl get application -n <namespace> <application> -o jsonpath='assembly={.spec.assemblyPhase} running={.status.conditions[?(@.type=="Running")].message}{"\n"}'
   CRT=$(kubectl get secret -n <namespace> <tls-secret> -o jsonpath='{.data.tls\.crt}' | base64 -d)
   KEY=$(kubectl get secret -n <namespace> <tls-secret> -o jsonpath='{.data.tls\.key}' | base64 -d)
   printf '%s\n' "$CRT" | openssl x509 -noout -modulus | openssl md5
   printf '%s\n' "$KEY" | openssl rsa -noout -modulus | openssl md5
   ```

   The two MD5 lines must match.

2. Replace the Secret with a matching pair, then let `metis` reconcile. Do not patch `assemblyPhase` as the fix.

   > **Warning:** Replacing a TLS Secret changes the certificate clients see on that Ingress. Keep the previous Secret YAML so you can apply it back; rolling back to the mismatched pair returns `assemblyPhase` to `Failed`.

### Cause 3: auth-controller2 deleted the ProjectQuota with reason no-valid-binding

1. Confirm the reason:

   ```bash
   kubectl get deploy -A | grep auth-controller2
   kubectl logs deploy/auth-controller2 -n <namespace> --tail=200 | grep no-valid-binding
   ```

2. Upgrade to 4.2.6, 4.3.3, 4.4.0 or later. On an older 4.2 build, add `--enable-projectquota-gc=false` to the arguments of the `global` `auth-controller2` container.

   > **Warning:** The flag stops ProjectQuota garbage collection for every project, including quotas that really have no binding, and editing the Deployment restarts `auth-controller2`. Remove the flag after upgrading to a fixed version. Rollback: delete the argument, which turns the race back on.

3. If the association is still missing after garbage collection is disabled, recreate the missing ProjectQuota from a healthy project.

### Cause 4: the project quota page stays unlimited on 4.2.2

Upgrade the `global` cluster to 4.2.3 or later. Until then, check the project bindings and restart `auth-controller2`:

> **Warning:** Restarting `auth-controller2` pauses project and permission reconciliation until the new Pod is Ready. Rollback: the Deployment recreates the Pods from the same spec.

```bash
kubectl get projectbinding -A
kubectl rollout restart deployment -n <namespace> auth-controller2
```

Where a `projectbinding` is missing, create one by copying a working project of the same shape, then update the project object so the quota page refreshes. Do not enter quota numbers that were not saved.

### Cause 5: HTTP 403 listing nodes for a custom role after an upgrade to 4.2

Upgrade to 4.2.5, 4.3.2, or 4.4 when you can. Until then, re-render the role template:

> **Warning:** The annotate step rewrites every user binding for this role template, and users of that role may see a short permission interruption. Rollback is not a single delete; keep the exported role template.

```bash
RT=<roletemplate-name>
TS=$(date +%s)
kubectl get roletemplate "$RT" -o yaml > "$HOME/${RT}.before.yaml"
kubectl label roletemplate "$RT" auth.cpaas.io/roletemplate.frozen=false --overwrite
kubectl annotate roletemplate "$RT" auth.cpaas.io/bootstrap-fix="$TS" --overwrite
kubectl get userbinding -l auth.cpaas.io/role.name="$RT" -o name \
  | xargs -I {} kubectl annotate {} auth.cpaas.io/bootstrap-fix="$TS" --overwrite
```

The node list API returns 200 for a user bound after the upgrade.

### Cause 6: project status is wrong with ProjectNamespaceConflict 409

1. Read the project events and check the same-named namespace on the `global` cluster and on the bound cluster:

   ```bash
   kubectl describe project <project>
   kubectl get ns <project-name> --show-labels
   ```

2. Delete the unused same-named namespaces, delete the failed project if it is only a partial object, and create the project again.

   > **Warning:** Deleting a namespace deletes the workloads in it. Delete only a leftover namespace that you have confirmed is not in use, on both the `global` cluster and the bound cluster. Export it first. Rollback: recreate the namespace from the export; the project create then conflicts again until the name is freed.

### Cause 7: quota updates fail because a global node is damaged

```bash
kubectl get nodes
```

Return the damaged `global` node to `Ready` with the repair its fault requires, then retry the quota update. Do not keep editing the project YAML while the node is still down.

### Cause 8: a Helm Chart application shows no compute components because metis cannot impersonate users

1. Read the ClusterRole:

   ```bash
   kubectl get clusterrole metis -o yaml
   ```

2. Add the rule. Upgrading to 4.2.3 or later is the lasting fix.

   > **Warning:** `impersonate` on `users` lets `metis` act as that user. Add only this rule on ClusterRole `metis`, and only when the list is empty and the error is not the `groups` error of Cause 1. Rollback: delete the rule.

   ```bash
   kubectl edit clusterrole metis
   ```

   ```yaml
   - apiGroups:
     - ""
     resources:
     - users
     verbs:
     - impersonate
   ```

3. Reopen the application. Existing compute components are listed.

### Cause 9: the project is still bound to a cluster that was deleted

1. Update the project (for example change its display name or description) and read the error the console returns, then list the clusters the project is bound to and compare them with the platform cluster list:

   ```bash
   kubectl get project <project> -o yaml
   kubectl describe project <project>
   ```

2. Remove the deleted cluster from the project: in the **Project Management** view, open the project, click **Details**, then **Actions** > **Remove Cluster**, enter the name of the deleted cluster, and click **Remove**.

   > **Warning:** After a cluster is removed, the project can no longer use the resources under that cluster. Precondition: only for a cluster that has already been deleted from the platform; do not remove clusters that are still in use. Rollback: add the cluster again with **Actions** > **Add Cluster** if it is restored.

3. Refresh the project details. The project displays normally. Remove a cluster from its projects before deleting the cluster to avoid this state.

### Cause 10: leftover Tekton CRDs block quota reconciliation

1. Confirm the quota-controller signature and identify leftover Tekton CRDs:

   ```bash
   kubectl -n kube-system get pods | grep kube-controller-manager
   kubectl -n kube-system logs <kube-controller-manager-pod> --tail=200 | grep 'timed out waiting for quota monitor sync'
   kubectl get crd -o name | grep -i tekton
   ```

2. Confirm that Tekton is no longer used. Save each confirmed leftover CRD before removal:

   ```bash
   kubectl get crd <tekton-crd> -o yaml > <tekton-crd>.before.yaml
   ```

   > **Warning:** Deleting a CRD deletes the custom resources of that kind and can remove Tekton pipeline definitions and run history. Do this only when Tekton has been uninstalled and the listed CRDs are confirmed leftovers. Rollback requires restoring the CRD and any backed-up custom resources; do not delete a CRD merely because quota is stale.

3. Delete only the confirmed leftover Tekton CRDs, then wait for the quota controller to resynchronize:

   ```bash
   kubectl delete crd <tekton-crd>
   kubectl get resourcequota -A
   ```

4. Confirm that `timed out waiting for quota monitor sync` no longer recurs and that `status.used` and `status.hard` reflect the current objects. The quota page should then show the updated values.

## Diagnostic Steps

Print the object the page is accusing, then match the signature:

```bash
kubectl get application -n <namespace> <name> -o yaml
kubectl get project <project> -o yaml
kubectl get pods -n cpaas-system | grep -E 'metis|auth-controller'
```

```text
cannot impersonate resource "groups" from metis            -> Cause 1
assemblyPhase Failed, TLS cert and key do not match        -> Cause 2
ProjectQuota gone, reason no-valid-binding                 -> Cause 3
4.2.2 quota page still shows unlimited                     -> Cause 4
403 listing nodes for one cluster after a 4.2 upgrade      -> Cause 5
ProjectNamespaceConflict 409                               -> Cause 6
quota update fails and a global node is NotReady           -> Cause 7
Helm Chart application shows 0/0, metis lacks impersonate users -> Cause 8
project abnormal, a bound cluster no longer exists         -> Cause 9
quota monitor sync times out and unused Tekton CRDs remain -> Cause 10
```

A business cluster that shows 0 nodes because `global` cannot reach its API server is covered in [Console is inaccessible or a business cluster shows 0 nodes because global cannot reach an API server on ACP](Console_is_inaccessible_or_a_business_cluster_shows_0_nodes_because_global_cannot_reach_an_API_server_on_ACP.md).
