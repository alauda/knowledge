---
kind:
  - How To
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Prevent project administrators from creating namespaces through the acp-namespaces rule of their RoleTemplate on ACP

## Issue

Users who hold the built-in project administrator role can create namespaces in their projects. The platform administrators want to take that ability away from project administrators, and ask whether this needs a custom role.

## Root Cause

### Cause 1: the project administrator RoleTemplate grants every verb on acp-namespaces

Platform roles are defined by `RoleTemplate` objects on the `global` cluster. Each entry in `spec.rules` points at a `FunctionResource` through `functionResourceRef` and lists the verbs the role gets on that function. The built-in project administrator role is backed by the RoleTemplate `legacy-project-admin-system`. Its rule for `acp-namespaces`, the FunctionResource for the `namespaces` resource, grants all verbs (`"*"`), and that includes creating namespaces.

Changing the `acp-namespaces` permission in `legacy-project-admin-system` changes what every project administrator can do with namespaces. A separate custom role is not needed for this.

## Resolution

### Cause 1: the project administrator RoleTemplate grants every verb on acp-namespaces

Run these steps against the `global` cluster with a platform administrator account.

1. Save the current RoleTemplate so that you can roll back:

   ```bash
   kubectl get roletemplate legacy-project-admin-system -o yaml > legacy-project-admin-system.bak.yaml
   ```

2. Check the current verbs of the `acp-namespaces` rule (Diagnostic Steps, step 1).

3. Remove `create` from the `acp-namespaces` rule.

   > **Warning:** This changes a built-in role. Every user bound to the project administrator role, in every project, loses the verbs you remove as soon as the platform regenerates the role. Keep the verbs that project administrators still need on existing namespaces. To roll back, edit the RoleTemplate again and set the `acp-namespaces` verbs back to the values saved in `legacy-project-admin-system.bak.yaml`.

   ```bash
   kubectl edit roletemplate legacy-project-admin-system
   ```

   Find the rule for `acp-namespaces` and replace `"*"` with an explicit list that has no `create`. For example, to keep every other namespace verb:

   ```yaml
   spec:
     rules:
       - functionResourceRef: acp-namespaces
         verbs:
           - get
           - list
           - watch
           - update
           - patch
           - delete
   ```

   Leave all other rules unchanged.

4. Ask a project administrator to sign in again and try to create a namespace in the project. The creation is now refused, while the existing namespaces of the project stay visible.

5. The change is made on a built-in role. After every platform upgrade, run Diagnostic Steps, step 1 again to check that the `acp-namespaces` rule still has the verbs you set.

## Diagnostic Steps

1. On the `global` cluster, list the rules of the project administrator RoleTemplate:

   ```bash
   kubectl get roletemplate legacy-project-admin-system \
     -o jsonpath='{range .spec.rules[*]}{.functionResourceRef}{" "}{.verbs}{"\n"}{end}' | grep acp-namespaces
   ```

   Before the change: `acp-namespaces ["*"]`, which lets project administrators create namespaces. After the change: the list you set, without `create`.

2. Confirm which FunctionResource the rule refers to:

   ```bash
   kubectl get functionresource acp-namespaces -o jsonpath='{.spec.rules[*].resources}{"\n"}'
   ```

   Expected: `["namespaces"]`.

3. If a project administrator can still create namespaces after the change, check in the console whether that user also holds another role, for example a platform or cluster role, that grants namespace creation. The change in this article only affects the project administrator role.
