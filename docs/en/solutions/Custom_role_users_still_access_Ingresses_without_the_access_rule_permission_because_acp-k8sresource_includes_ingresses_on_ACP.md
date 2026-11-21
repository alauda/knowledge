---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.0.x
---

# Custom role users still access Ingresses without the access rule permission because acp-k8sresource includes ingresses on ACP

## Issue

A platform administrator wants to control the Ingress page of a custom role (Container Platform → Network → Ingress, `容器平台 / 网络 / 入站规则`), so that users with the role do not see it or cannot change Ingresses.

In the role's Container Platform permissions, the related items `访问规则` (access rules), `负载均衡配置` (load balancer configuration) and `外部路由` (external routes) are left unchecked, or set to view only. A user who is bound to the role still opens Container Platform → Network → Ingress and manages Ingresses as before.

## Root Cause

### Cause 1: the Kubernetes Resources permission of the role also covers ingresses

Each permission item of a role is backed by a `FunctionResource` object (`functionresources.auth.alauda.io`) that lists the API groups and resources the item grants. A custom role is stored as a `RoleTemplate` whose rules reference these objects through `functionResourceRef`.

The item `Kubernetes 资源` (Kubernetes Resources) is backed by the FunctionResource `acp-k8sresource`. Besides workloads, Services and Pods, it lists `ingresses` (and `ingressclasses`) under the API groups `extensions` and `networking.k8s.io`. When a role grants Kubernetes Resources with view, create, update and delete, it grants the same verbs on Ingresses, whatever is set on the access rule item. Unchecking `访问规则` therefore does not take the Ingress page away.

To keep Kubernetes Resources and remove Ingresses from it, the role has to reference a copy of `acp-k8sresource` without `ingresses`.

## Resolution

### Cause 1

Run these steps against the `global` cluster with a platform administrator account.

1. Export the built-in FunctionResource:

   ```bash
   kubectl get functionresources.auth.alauda.io acp-k8sresource -o yaml > acp-k8sresource.yaml
   cp acp-k8sresource.yaml acp-k8sresource.orig.yaml
   ```

2. Edit `acp-k8sresource.yaml` into a new object:
   - Set `metadata.name` to `acp-k8sresource-ingress-readonly`.
   - Delete `metadata.creationTimestamp`, `metadata.resourceVersion` and `metadata.uid`.
   - In the rules for the API groups `extensions` and `networking.k8s.io`, delete the `ingresses` entry from `resources`. Keep `ingressclasses` and every other entry.

   The two rules then look like this:

   ```yaml
       - apiGroup: extensions
         bindCluster: unlimit
         bindNamespacePart: common
         bindScope: namespace
         resources:
         - ingressclasses
       - apiGroup: networking.k8s.io
         bindCluster: unlimit
         bindNamespacePart: common
         bindScope: namespace
         resources:
         - ingressclasses
   ```

   Do not edit the built-in `acp-k8sresource` itself; built-in roles use it too.

3. Create the new FunctionResource:

   ```bash
   kubectl apply -f acp-k8sresource.yaml
   kubectl get functionresources.auth.alauda.io acp-k8sresource-ingress-readonly
   ```

4. Point the custom role at the new object.

   > **Warning:** The change applies to every user bound to this custom role, in every project or namespace where it is bound, as soon as the role is regenerated. Only change custom roles, never a built-in role. Back up the RoleTemplate first. Rollback: set `functionResourceRef` back to `acp-k8sresource`, or apply the backup.

   ```bash
   kubectl get roletemplate | grep -i <custom-role-name>
   kubectl get roletemplate <roletemplate-name> -o yaml > <roletemplate-name>.bak.yaml
   kubectl edit roletemplate <roletemplate-name>
   ```

   In `spec.rules`, replace `functionResourceRef: acp-k8sresource` with `functionResourceRef: acp-k8sresource-ingress-readonly`. Leave the verbs and all other rules unchanged.

5. Assign the custom role to the user, sign in as that user and open Container Platform → Network → Ingress. Expected: the page shows that the user has no permission.

With this change, the Kubernetes Resources item no longer grants anything on Ingresses. What the user can do on the Ingress page then depends only on the permission items that you grant for it.

## Diagnostic Steps

1. List the rules of the custom role:

   ```bash
   kubectl get roletemplate <roletemplate-name> \
     -o jsonpath='{range .spec.rules[*]}{.functionResourceRef}{" "}{.verbs}{"\n"}{end}'
   ```

   Expected for this cause: an `acp-k8sresource` rule with write verbs (or `"*"`), while the access rule item is unchecked.

2. Check which FunctionResources grant `ingresses`:

   ```bash
   kubectl get functionresources.auth.alauda.io acp-k8sresource -o yaml | grep -n -B6 'ingresses'
   ```

   Expected: `ingresses` under `apiGroup: extensions` and `apiGroup: networking.k8s.io`.

3. After the change, the RoleTemplate lists `acp-k8sresource-ingress-readonly` instead of `acp-k8sresource`, and the same `grep` on the new object returns only `ingressclasses`.

4. If the role has no `acp-k8sresource` rule and the user still has Ingress access, the access comes from another role bound to the same user. Check all roles of the user in the role management page.
