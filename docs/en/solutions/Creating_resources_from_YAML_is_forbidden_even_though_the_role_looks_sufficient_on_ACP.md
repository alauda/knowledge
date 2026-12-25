---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.0"
  - "4.2"
  - "4.2.2"
---

# Creating resources from YAML is forbidden even though the role looks sufficient on ACP

## Issue

A create or delete returns `forbidden`, although the user already has project administrator, namespace developer, or cluster administrator:

- Creating a Deployment from YAML returns `deployments is forbidden: User "<user>" cannot create resource "deployments" in API group "" in the namespace "<namespace>"`. Adding namespace developer does not change it. The YAML contains several resource types.
- A project administrator publishes a native application from YAML. Creation shows a `资源不可用` (resource unavailable) dialog with `clusterrolebindings.rbac.authorization.k8s.io is forbidden`. Opening the application then says `资源不存在` (resource does not exist), while a platform administrator can see its compute components.
- `cannot delete resource "kafkatopics" in API group "platform.confluent.io"` for a project administrator.
- Creating `endpointslices` fails for a user bound to a cluster or project administrator role, while `ac auth` says create is allowed.
- An LDAP user needs CRD permissions on one cluster only.

Related articles: [Console pages are empty or report a feature as not enabled for a custom role or a new cluster administrator on ACP](Console_pages_are_empty_or_report_a_feature_as_not_enabled_for_a_custom_role_or_a_new_cluster_administrator_on_ACP.md) covers pages that stay empty instead of returning forbidden.

## Root Cause

### Cause 1: a multi-resource YAML pasted into the single-Deployment create entry is sent with API group `""`

The audit line shows `authorization.k8s.io/decision: forbid` for `APIGroup: ""`, `APIVersion: "v1"`, on `/api/v1/namespaces/<namespace>/deployments`, impersonated through `system:serviceaccount:cpaas-system:k8sadmin`. Deployments are not in the core API group. The YAML held several objects (ServiceAccount, Service, ConfigMap, Secret, DaemonSet, Deployment, and others) and was pasted into **Container Platform** > **Compute Components** > **Deployments** > **Create Deployment** > **YAML**. That entry is meant for a single Deployment, and the combined submit sends the Deployment down the core path. Creating each object alone through the same entry succeeds. It is not a missing role.

### Cause 2: a native application YAML contains cluster-scoped objects that a project administrator cannot create

A project administrator applies a native application YAML that includes cluster-scoped RBAC (a `ClusterRole` and a `ClusterRoleBinding`, for example for a monitoring agent's ServiceAccount) and webhook objects. Creating those returns `403` `clusterrolebindings.rbac.authorization.k8s.io is forbidden: ... at the cluster scope`. The namespaced compute components are still created, so the deploy looks partly successful. The application still references the `ClusterRoleBinding`; when it is opened, the query for that object fails for the project user with `500 InternalError` `cannot list resource "clusterrolebindings"`, and the console shows "resource does not exist". A platform administrator can read cluster-scoped objects and sees the components.

### Cause 3: the API group the client uses is not covered by the built-in role

The client calls `kafkatopics.platform.confluent.io`. The project administrator rules for Kafka topics cover `kafka.strimzi.io`, and they do not apply to `platform.confluent.io`, so the delete is forbidden in a namespace of the user's own project.

### Cause 4: the role in effect lacks `create` on `endpointslices`, and `ac auth` reports the opposite

The create fails for a user bound to `project-admin-system` who is treated as admin, and `ac auth` reports that create is allowed. Correcting `addressType: IPv4` in the manifest, or submitting the YAML as a native application, does not change it. Checking with `kubectl` shows that the role in effect on the cluster does not include `create` on `endpointslices` (`discovery.k8s.io`). Adding that RBAC rule allows the create.

### Cause 5: a platform role cannot be limited to one cluster

CRDs are cluster-scoped, and roles created on the platform cannot be scoped to a single cluster, so a CRD permission on one cluster only cannot be granted through a platform role. It has to be managed as native RBAC with the kubeconfig of the target cluster.

### Cause 6: the custom role lacks `create` on `roles` and `rolebindings`

A user can create a Role in one environment but not another even when the platform versions match. The environments can have different custom role rules. If the role's `customRules` do not include the `roles` and `rolebindings` resources in the `rbac.authorization.k8s.io` API group with the `create` verb, creating those objects is forbidden.

### Cause 7: namespace labels are checked by the namespace admission webhook

A user can have permissions for every resource inside a namespace and still be unable to label the namespace. Namespace labels update the namespace object itself, so the request must be authorized to update the platform's namespace resource. The `default-namespace.auth.cpaas.io` admission webhook rejects the request when that namespace-level permission is missing, with an error such as `namespaces "<namespace>" is forbidden: user does not have permission to update namespace`.

## Resolution

### Cause 1: a multi-resource YAML pasted into the single-Deployment create entry is sent with API group `""`

1. Confirm the user can create Deployments in the right group:

   ```bash
   kubectl auth can-i create deployments.apps -n <namespace> --as=<user>
   ```

   `yes` while the failing request used API group `""` matches this cause.

2. Submit the multi-resource YAML through **Container Platform** > **Application Management** > **Native Applications** > **YAML Create** (paste only the workload resources, not an `Application` object), or create the objects one at a time through the original entry.

### Cause 2: a native application YAML contains cluster-scoped objects that a project administrator cannot create

1. List the cluster-scoped kinds in the YAML before submitting it as a project user:

   ```bash
   grep -n -E '^kind: (ClusterRole|ClusterRoleBinding|MutatingWebhookConfiguration|ValidatingWebhookConfiguration|CustomResourceDefinition)$' <application>.yaml
   kubectl auth can-i create clusterrolebindings --as=<user>
   ```

   `no` for a project administrator is expected; it is why these objects must be split out.

2. Remove the cluster-scoped objects from the YAML and create the native application again as the project administrator. Have a cluster administrator create the cluster-scoped objects separately.

3. The application is listed as processing while its Pods start, and its detail page opens with the workloads.

### Cause 3: the API group the client uses is not covered by the built-in role

1. Check the denied verb and group:

   ```bash
   kubectl auth can-i delete kafkatopics.platform.confluent.io -n <namespace> --as=<user>
   ```

2. Create one ClusterRole for that group and resource, and bind it with a RoleBinding in each namespace that should allow it. A RoleBinding keeps the grant inside that namespace. Include the verbs the client needs; the denied verb was `delete`.

   > **Warning:** Subjects of the RoleBinding can delete `kafkatopics.platform.confluent.io` in `<namespace>`. Precondition: the error names `platform.confluent.io` and the user already has project administrator on the namespace. Rollback: `kubectl delete rolebinding kafkatopic-platform-confluent -n <namespace>`, and when no namespace uses it any more, `kubectl delete clusterrole kafkatopic-platform-confluent`.

   ```bash
   kubectl apply -f - <<'EOF'
   apiVersion: rbac.authorization.k8s.io/v1
   kind: ClusterRole
   metadata:
     name: kafkatopic-platform-confluent
   rules:
     - apiGroups: ["platform.confluent.io"]
       resources: ["kafkatopics"]
       verbs: ["get", "list", "watch", "delete"]
   EOF
   kubectl create rolebinding kafkatopic-platform-confluent \
     -n <namespace> --clusterrole=kafkatopic-platform-confluent --user=<user>
   ```

### Cause 4: the role in effect lacks `create` on `endpointslices`, and `ac auth` reports the opposite

1. Check on the cluster where the create failed, with `kubectl` rather than `ac auth`:

   ```bash
   kubectl get clusterrolebinding,rolebinding -A -o wide | grep <user>
   kubectl auth can-i create endpointslices.discovery.k8s.io --as=<user>
   ```

2. Add `create` on `endpointslices`.

   > **Warning:** The subject gains `create` on EndpointSlices; a ClusterRoleBinding grants it in every namespace (use a RoleBinding to limit it). Precondition: `kubectl auth can-i create endpointslices.discovery.k8s.io` is `no` and the create error is for `endpointslices`. Rollback: delete the binding you added.

   ```bash
   kubectl create clusterrole endpointslice-create --verb=create --resource=endpointslices.discovery.k8s.io
   kubectl create clusterrolebinding <user>-endpointslice-create \
     --clusterrole=endpointslice-create --user=<user>
   ```

   For a ServiceAccount, bind it with `--serviceaccount=<namespace>:<name>` instead of `--user`.

### Cause 5: a platform role cannot be limited to one cluster

Create the RBAC for the CRDs as native Kubernetes objects on the target cluster, using that cluster's kubeconfig (see [Generate a New kubeconfig for ACP Cluster Access](Generate_a_New_kubeconfig_for_ACP_Cluster_Access.md)). For example:

```bash
kubectl create clusterrole crd-manage --verb=get,list,watch,create,update,patch \
  --resource=customresourcedefinitions.apiextensions.k8s.io
kubectl create clusterrolebinding <user>-crd-manage --clusterrole=crd-manage --user=<user>
```

### Cause 6: the custom role lacks `create` on `roles` and `rolebindings`

1. Check the permissions on the cluster where creation fails:

   ```bash
   kubectl auth can-i create roles.rbac.authorization.k8s.io -n <namespace> --as=<user>
   kubectl auth can-i create rolebindings.rbac.authorization.k8s.io -n <namespace> --as=<user>
   ```

   Both commands return `no` when this cause applies.

2. Add the missing rules to the custom role's `customRules` and apply the updated role configuration:

   ```yaml
   - apiGroups:
       - rbac.authorization.k8s.io
     resources:
       - roles
       - rolebindings
     verbs:
       - create
   ```

3. Retry creating the Role. If the Role creation also creates a RoleBinding, verify that both resources return `yes` from the checks in step 1.

### Cause 7: namespace labels are checked by the namespace admission webhook

1. Check the namespace-level authorization and reproduce the exact request:

   ```bash
   kubectl auth can-i patch namespaces --as=<user>
   kubectl auth can-i update namespaces --as=<user>
   kubectl label namespace <namespace> <label-key>=<label-value> --as=<user>
   ```

   A missing `update` result together with `default-namespace.auth.cpaas.io` and `does not have permission to update namespace` identifies this cause. The `--as` option requires an administrator credential; if the caller does not use impersonation, run the command using the affected user's kubeconfig.

2. In **Platform Management** > **Resource Management** on the global cluster, search for `roletemplate`. Copy an administrator role, retain only the namespace permissions needed by the user, and include `patch` and `update` for the `acp-namespaces` resource.
3. Bind the custom role to the user in the required project, then retry the label operation.

## Diagnostic Steps

```bash
kubectl auth can-i --list --as=<user> -n <namespace>
kubectl get userbinding | grep <user>
```

| What you see | Cause |
| --- | --- |
| `deployments` forbidden in API group `""`, multi-object YAML, single objects succeed | Cause 1 |
| Native application "resource does not exist" for a project administrator, 500 `cannot list resource "clusterrolebindings"`, YAML had cluster-scoped RBAC | Cause 2 |
| `kafkatopics` forbidden in `platform.confluent.io` | Cause 3 |
| `endpointslices` create fails, `ac auth` said allowed | Cause 4 |
| CRD permissions needed on one cluster only | Cause 5 |
| Role creation works in one same-version environment but `create` on `roles` or `rolebindings` is `no` in the other | Cause 6 |
| Namespace label request is denied by `default-namespace.auth.cpaas.io` and says the user cannot update the namespace | Cause 7 |

A native application that is created but shows no compute components, and whose YAML contained its own `kind: Application`, is covered in [Creating a custom application from YAML fails with applications.app.k8s.io already exists on ACP](Creating_a_custom_application_from_YAML_fails_with_applications.app.k8s.io_already_exists_on_ACP.md). A `403` that names `violates PodSecurity` is covered in [Pods are forbidden by the namespace Pod Security policy, or new namespaces stay restricted on ACP](Pods_are_forbidden_by_the_namespace_Pod_Security_policy_or_new_namespaces_stay_restricted_on_ACP.md).
