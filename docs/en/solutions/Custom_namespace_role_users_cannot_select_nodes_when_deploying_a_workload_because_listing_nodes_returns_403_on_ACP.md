---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.0"
---

# Custom namespace role users cannot select nodes when deploying a workload because listing nodes returns 403 on ACP

## Issue

A user whose access comes from a custom namespace role creates a workload in the Container Platform view and cannot select nodes for the containers: the node choice in the deployment form stays empty. A built-in role does not show the problem. In the browser developer tools (F12), the request that loads the cluster's node resources fails with HTTP `403 Forbidden` (insufficient permission).

## Root Cause

### Cause 1: the custom namespace role has no cluster view permission

The deployment form reads the nodes of the cluster to offer them for selection. Nodes are a cluster-scoped resource, so reading them needs a cluster-level query (view) permission. A custom role created with the namespace role type and only namespace-level permissions does not include it. The API server rejects the node query with `403`, and the form has nothing to offer. The workload itself and the user's namespace permissions are not at fault.

## Resolution

### Cause 1: the custom namespace role has no cluster view permission

Add read-only cluster view permission to the custom role in the platform role management:

1. In the left navigation bar, click **Users** > **Roles**, and open the custom namespace role that the affected user holds.
2. Edit the permission configuration of the role and select the cluster view (query) permission (`集群查看`, "cluster view"). Select view only; no create, update or delete permission on cluster resources is needed.
3. Save the role.
4. Sign in as the affected user (or refresh the console), open the deployment form again and select nodes. The node request now returns `200`, and the nodes are listed.

The change applies to every user bound to that role. To roll it back, clear the same permission on the role and save.

## Diagnostic Steps

1. In the browser developer tools, open the Network tab, reload the deployment form and find the request for the cluster's nodes (its path ends in `/api/v1/nodes`).

   Expected for this cause: status `403`. A `200` with an empty list points to the cluster having no schedulable nodes, not to permissions.

2. Check which role the user holds and whether it is a custom namespace role. With platform administrator access, compare the same form opened by a user that holds a built-in namespace role in the same namespace.

   Expected for this cause: the built-in role lists the nodes, and the custom role does not.

3. With cluster administrator access to the cluster, check whether the user may list nodes. Use the username exactly as the platform passes it to Kubernetes:

   ```bash
   kubectl auth can-i list nodes --as=<username>
   ```

   Expected for this cause: `no` before the change, `yes` after the cluster view permission is added to the role.
