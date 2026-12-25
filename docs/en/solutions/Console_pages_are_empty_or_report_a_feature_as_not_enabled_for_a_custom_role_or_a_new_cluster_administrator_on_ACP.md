---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.0"
  - "4.0.5"
---

# Console pages are empty or report a feature as not enabled for a custom role or a new cluster administrator on ACP

## Issue

A user sees an empty page, or a message that a feature is not available, while a platform administrator sees the same data:

- A user on a custom project administrator role opens the virtual machine page and sees `当前集群未开启虚拟化功能` (virtualization is not enabled on the current cluster). In the browser, `GET .../apis/apiextensions.k8s.io/v1/customresourcedefinitions/virtualmachines.kubevirt.io` returns `403`: `customresourcedefinitions.apiextensions.k8s.io "virtualmachines.kubevirt.io" is forbidden: User "<user>" cannot get resource "customresourcedefinitions" in API group "apiextensions.k8s.io" at the cluster scope`.
- **Data Services** shows a Redis cluster as not deployed for a project administrator on a custom role, while the page names Alauda Container Platform Data Services RDS Framework as deployed.
- After a cluster is onboarded and the user is granted cluster administrator, the **Nodes** and **Pods** pages are blank and **Monitoring** is incomplete.

Related articles: [Creating resources from YAML is forbidden even though the role looks sufficient on ACP](Creating_resources_from_YAML_is_forbidden_even_though_the_role_looks_sufficient_on_ACP.md) covers creates and deletes that return forbidden.

## Root Cause

### Cause 1: the custom role lacks the `infrastructure-crd` rule

The console decides whether virtualization is enabled by reading the cluster-scoped CRD `virtualmachines.kubevirt.io`. The custom role has every **Virtual Machine** permission checked in role management, but it lacks read access to CRDs, which is the rule `functionResourceRef: infrastructure-crd` with `get`, `list`, `watch`. Checking the virtual machine permission in the UI does not add this dependent CRD permission. This is not a defect: platform permissions depend on each other, so a custom role should be copied from a system role or be given the `infrastructure-crd` rule. A user on the built-in `project-admin-system` role sees the virtual machines.

### Cause 2: a custom project administrator role created before an upgrade lacks the Data Services permissions

The project administrator is on a custom role that was created before the upgrade to 4.0.5 (for example a copy of the built-in role with the load balancer configuration permissions removed). The Data Services permission entries are not part of that role and cannot be selected on it, so the Data Services page shows the instances as not deployed. The built-in `project-admin-system` role displays them.

If a user on `project-admin-system` also sees Redis as not deployed, the Data Services components are not installed on that cluster; check OperatorHub of that cluster.

### Cause 3: granting cluster administrator did not create the Kubernetes binding on the business cluster

Assigning the cluster administrator role on the platform did not create the corresponding Kubernetes role binding in the connected business cluster. The console queries for nodes, Pods, and monitoring run as that user on the business cluster and return nothing. Creating the missing Kubernetes role binding there makes the pages load.

## Resolution

### Cause 1: the custom role lacks the `infrastructure-crd` rule

1. On the `global` cluster, check the custom role template, and check CRD read access on the cluster that hosts the virtual machines:

   ```bash
   kubectl get roletemplate <custom-project-admin> -o yaml > custom-project-admin.before.yaml
   grep -n infrastructure-crd custom-project-admin.before.yaml
   kubectl auth can-i get customresourcedefinitions.apiextensions.k8s.io --as=<user>
   ```

   No match in the template and `no` from `auth can-i` confirm the gap.

2. Add the rule to the role template, in **Resource Management** or with `kubectl edit roletemplate <custom-project-admin>`, as one more entry under `spec.rules`, indented like the other entries:

   ```yaml
     - functionResourceRef: infrastructure-crd
       verbs:
         - get
         - list
         - watch
   ```

   > **Warning:** Every user bound to `<custom-project-admin>` gains `get`, `list`, and `watch` on CRDs. Precondition: the `virtualmachines.kubevirt.io` CRD request returns `403` for this role, and `project-admin-system` shows the virtual machines. Rollback: `kubectl apply -f custom-project-admin.before.yaml`.

3. Log in again as the user. The virtual machine page loads and lists the virtual machines. Binding the user to the built-in `project-admin-system` role, or to a copy of a system role, has the same effect.

### Cause 2: a custom project administrator role created before an upgrade lacks the Data Services permissions

1. Compare the user's permissions with the built-in role:

   ```bash
   kubectl get roletemplate | grep -i project-admin
   kubectl auth can-i --list --as=<user> -n <namespace> | grep -i -e redis -e rds
   ```

2. Bind the user to the built-in `project-admin-system` role for that project. If load balancer configuration must stay excluded, create a new custom role from the current `project-admin-system` instead of keeping the role created before the upgrade.

3. The Data Services page shows the Redis instances.

### Cause 3: granting cluster administrator did not create the Kubernetes binding on the business cluster

1. On the business cluster, compare the user with a cluster administrator whose **Nodes** page works:

   ```bash
   kubectl auth can-i list nodes --as=<user>
   kubectl get clusterrolebinding,rolebinding -A -o wide | grep <user>
   kubectl get clusterrolebinding,rolebinding -A -o wide | grep <working-cluster-admin>
   ```

   `list nodes` is `no`, and the working user has a binding this user lacks.

2. Copy the working user's binding and change the subject to `<user>`.

   > **Warning:** `<user>` receives whatever the copied binding grants on this business cluster. Precondition: the cluster is onboarded, the platform shows the user as cluster administrator, and the business cluster has no matching binding. Rollback: delete the binding you created.

   ```bash
   kubectl get clusterrolebinding <working-binding> -o yaml > /tmp/working-binding.yaml
   ```

   Edit the copy: give it a new `metadata.name`, set the subject to `<user>`, and remove `metadata.resourceVersion`, `metadata.uid`, and `metadata.creationTimestamp`. Then apply it:

   ```bash
   kubectl apply -f /tmp/working-binding.yaml
   ```

3. The **Nodes**, **Pods**, and **Monitoring** pages return data for the user.

## Diagnostic Steps

```bash
kubectl auth can-i --list --as=<user> -n <namespace>
kubectl get userbinding | grep <user>
kubectl get roletemplate <role> -o yaml | head -40
```

| What you see | Cause |
| --- | --- |
| `当前集群未开启虚拟化功能` on a custom role only, `403` on CRD `virtualmachines.kubevirt.io` | Cause 1 |
| Data Services Redis "not deployed" on a custom role created before 4.0.5, `project-admin-system` sees it | Cause 2 |
| Blank **Nodes** and **Pods** after cluster administrator was granted on an onboarded cluster, `auth can-i list nodes` is `no` | Cause 3 |
