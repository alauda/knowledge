---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.4.1
---

# Restrict project administrators from creating or deleting Envoy Gateways on ACP

## Issue

Project administrators should manage their projects and routes, but they must not be able to create or delete Envoy Gateways. The permissions are inherited from the built-in `legacy-project-admin-system` `RoleTemplate`, whose `acp-gatewayapi` rule grants the wildcard verb `*`.

## Root Cause

### Cause 1: the project administrator RoleTemplate grants wildcard Gateway API permissions

The built-in project administrator role includes the `acp-gatewayapi` FunctionResource. When its verbs are `*`, project administrators receive all permissions represented by that FunctionResource, including Envoy Gateway operations. Removing the wildcard from this rule can also remove route permissions unless the route FunctionResource is granted separately.

## Resolution

### Cause 1: the project administrator RoleTemplate grants wildcard Gateway API permissions

Perform these steps on the cluster that contains the platform role definitions, using an account allowed to edit the built-in RoleTemplate.

1. Save the current RoleTemplate:

   ```bash
   kubectl get roletemplate legacy-project-admin-system -o yaml > legacy-project-admin-system.before.yaml
   ```

2. Inspect the Gateway API rules:

   ```bash
   kubectl get roletemplate legacy-project-admin-system -o jsonpath='{range .spec.rules[*]}{.functionResourceRef}{" "}{.verbs}{"\n"}{end}' \
     | grep -E 'acp-gatewayapi($|-routes)'
   ```

   The output identifies the `acp-gatewayapi` rule and, when present, the `acp-gatewayapi-routes` rule.

3. Edit the built-in RoleTemplate:

   > **Warning:** Impact: this changes the project administrator permissions for every project that uses this built-in role. Precondition: only make the change after confirming the desired Gateway and route operations. Rollback: restore the saved rule from `legacy-project-admin-system.before.yaml` with `kubectl edit roletemplate legacy-project-admin-system`.

   ```bash
   kubectl edit roletemplate legacy-project-admin-system
   ```

   In the rule whose `functionResourceRef` is `acp-gatewayapi`, replace `verbs: ["*"]` with the explicit verbs that project administrators still need, excluding the verbs for creating and deleting Gateways. Do not leave the wildcard on this rule.

   If project administrators must continue to manage routes, keep or add a separate rule for `acp-gatewayapi-routes` with the required route verbs. The confirmed configuration uses `verbs: ["*"]` for this route rule; narrow it if the role should have fewer route operations.

   Leave unrelated rules unchanged.

4. Verify that the RoleTemplate contains the intended rules:

   ```bash
   kubectl get roletemplate legacy-project-admin-system -o jsonpath='{range .spec.rules[*]}{.functionResourceRef}{" "}{.verbs}{"\n"}{end}' \
     | grep -E 'acp-gatewayapi($|-routes)'
   ```

5. Sign in as a project administrator and verify that the user can perform the retained route operations but cannot create or delete a Gateway. If the user still has the Gateway permission, check whether another role grants it.

## Diagnostic Steps

1. Confirm the rule that grants the unwanted permission:

   ```bash
   kubectl get roletemplate legacy-project-admin-system -o jsonpath='{range .spec.rules[*]}{.functionResourceRef}{" "}{.verbs}{"\n"}{end}' \
     | grep acp-gatewayapi
   ```

   `acp-gatewayapi [*]` confirms that the built-in role still grants the wildcard Gateway API permission. A separate `acp-gatewayapi-routes` entry controls route permissions.

2. If the user can still create or delete a Gateway after the change, inspect the user's other role bindings. The change in this article affects only the project administrator RoleTemplate and does not revoke permissions granted by another role.
