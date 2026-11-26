---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Project shows an abnormal status because a deleted cluster is still associated with it on ACP

## Issue

In the **Project Management** view, one project is displayed as abnormal (for example its status shows an error), while the other projects are normal. The project still lists a cluster that was abnormal and has since been deleted from the platform.

## Root Cause

### Cause 1: the project still references a cluster that no longer exists

A project keeps the clusters associated with it in `spec.clusters` of its `projects.auth.alauda.io` object on the `global` cluster. When a cluster is deleted from the platform without first being removed from the projects that use it, the project still references it, and as long as it does, the project is displayed as abnormal. Removing the deleted cluster from the project restores the normal display.

## Resolution

### Cause 1: the project still references a cluster that no longer exists

1. Identify the deleted cluster with the Diagnostic Steps. Do not delete the project, and do not touch the clusters that still exist.

2. Remove the deleted cluster from the project.

   > **Warning:** Removing a cluster from a project ends the project's access to resources on that cluster. Do this only for a cluster name that the Diagnostic Steps show no longer exists on the platform. Resources on an abnormal cluster cannot be cleaned up by the removal; for a cluster that still exists, repair it before removing it. Rollback: add the cluster to the project again with **Actions** > **Add Cluster** and set its quota.

   1. In the **Project Management** view, click the project name.
   2. In the left navigation bar, click **Details**.
   3. Click **Actions** > **Remove Cluster** in the upper right corner.
   4. In the **Remove Cluster** dialog, enter the name of the deleted cluster and click **Remove**.

3. Refresh the project details page. The project status returns to normal, and the deleted cluster is no longer listed.

## Diagnostic Steps

Run the commands on a control-plane node of the `global` cluster.

1. Try a harmless update of the project in the console, for example change its display name or description, and read the error that is returned, if any. An error that names a cluster points to that cluster.

2. List the clusters associated with the project, and its status:

   ```bash
   kubectl get project <project-name> -o jsonpath='{range .spec.clusters[*]}{.name}{"\n"}{end}'
   kubectl get project <project-name> -o jsonpath='{.status.phase}{"\n"}{range .status.conditions[*]}{.type}{" "}{.status}{" "}{.message}{"\n"}{end}'
   ```

3. List the clusters that exist on the platform:

   ```bash
   kubectl get cls
   ```

   A name that appears in step 2 and not in step 3 is a deleted cluster that is still associated with the project: this cause.

4. If every associated cluster exists and the conditions name a namespace instead (type `ProjectNameSpace` with `status` `False`), the abnormal status comes from the project's namespace on one of the clusters, not from a deleted cluster.
