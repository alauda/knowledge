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

# Application details return 404, an HPA is missing, Stop does nothing, or an Ingress is garbage-collected on ACP

## Issue

The console is open, but an application page does not match what is expected:

- The application list (including a DevOps application view) shows a record as abnormal, and its details page returns 404 with a message that the resource does not exist.
- `kubectl get hpa` lists an HPA that the workload page does not show.
- Clicking **Stop** on an OAM application gives no response.
- An Ingress disappeared, and the audit log names `system:serviceaccount:kube-system:generic-garbage-collector` as the deleter.
- A Deployment cannot be associated with a native application: creating the application from YAML says that the application resource already exists, or the application is listed without compute components.
- Can the `ownerReferences` on an application's resources be removed? Do stopped native applications (`已停止(0/1)`, "Stopped (0/1)") still hold CPU requests?

`kubectl` on the named object is the referee: if the object is wrong, fix the object; if the object is right, look at what links it to the application.

Related articles: project, cluster, component, and `auth-controller2` status problems are covered in [Project stays Creating, auth-controller2 webhook deleted, or a cluster, component or health check shows abnormal on ACP](Project_stays_Creating_auth-controller2_webhook_deleted_or_a_cluster_component_or_health_check_shows_abnormal_on_ACP.md).

## Root Cause

### Cause 1: application details return 404 because the Deployment is gone

The details page returns 404 because the Deployment behind that row does not exist: `kubectl get deploy` in the row's cluster and namespace does not find it. The page matches the API; it is not a stale console route.

### Cause 2: an HPA is in the API but missing on the page because it has no ownerReference

An HPA created in the console carries owner references. An HPA created from a manifest without an `ownerReference` exists in the API but is not shown on the page. Adding the `ownerReference` makes it appear.

### Cause 3: Stop on an OAM application does nothing because a name has the form xxx.conf

Names of the form `xxx.conf` are not allowed inside an OAM application. When the application contains such a name, clicking **Stop** gives no response. The name must be changed to the form `xxx-config`.

### Cause 4: an Ingress was deleted by the garbage collector after its application was deleted

The audit event is a `delete` on `/apis/networking.k8s.io/v1/namespaces/<namespace>/ingresses/<name>` by user `system:serviceaccount:kube-system:generic-garbage-collector`, with a `kube-controller-manager` user agent. This is not a defect. Resources associated with an application carry `ownerReferences` that point at it, and Kubernetes garbage collection deletes objects whose owner has been deleted. Deleting the application therefore cleaned up its associated resources, including the Ingress.

### Cause 5: a Deployment cannot be associated with a native application because the YAML contains an Application

The create-from-YAML editor of a native application expects the compute component YAML (for example a Deployment). The console generates its own `Application` from the name entered on the page. When the pasted YAML also contains `kind: Application`, or its `componentKinds` lists `Application`, the application is wrapped in two `Application` layers: creation reports that the application resource already exists, the application shows as failed with a failure to create the compute component, or the list shows no compute components. The full mechanism and recovery are in [Creating a custom application from YAML fails with applications.app.k8s.io already exists on ACP](Creating_a_custom_application_from_YAML_fails_with_applications.app.k8s.io_already_exists_on_ACP.md).

### Cause 6: removing ownerReferences detaches resources from their application

Resources associated with an `application`, such as Deployments, ConfigMaps, and Services, carry `ownerReferences` that point at it. The application manages them through that link. Removing the `ownerReferences` breaks the application's management of those resources: they can no longer be updated or deleted through the application, and they are no longer cleaned up with it (Cause 4).

### Cause 7: a stopped native application shows 0/1 and does not hold CPU requests

A Custom Application shown as `已停止(0/1)` in **Application Management** > **Native Applications** has no running Pods. Only existing Pods consume cluster resources, CPU requests included, so a stopped application whose Pods are gone holds no CPU requests.

## Resolution

### Cause 1: application details return 404 because the Deployment is gone

```bash
kubectl get deploy -n <namespace> <name>
```

`NotFound` confirms the cause. Recreate the Deployment only if that workload is still wanted. The list row stays abnormal while the object is absent.

### Cause 2: an HPA is in the API but missing on the page because it has no ownerReference

1. Find the HPA without an owner:

   ```bash
   kubectl get hpa -n <namespace> -o custom-columns='NAME:.metadata.name,KIND:.metadata.ownerReferences[*].kind,OWNER:.metadata.ownerReferences[*].name'
   ```

2. Copy the `ownerReference` shape from an HPA that the console created for a similar workload, and set the owner name and uid to the workload this HPA scales.

   > **Warning:** An `ownerReference` ties the HPA lifetime to that owner; deleting the owner can delete the HPA. Precondition: only when the page hides an HPA that has no `ownerReference`. Rollback: remove the block you added; the page hides the HPA again.

   ```bash
   kubectl edit hpa -n <namespace> <name>
   ```

3. Refresh the page. The HPA is listed.

### Cause 3: Stop on an OAM application does nothing because a name has the form xxx.conf

1. Search the OAM application for names that end in `.conf`, and save it:

   ```bash
   kubectl get applications.core.oam.dev -n <namespace> <application> -o yaml | grep -n '\.conf'
   kubectl get applications.core.oam.dev -n <namespace> <application> -o yaml > "$HOME/<application>-oam.yaml"
   ```

2. Rename it to the form `xxx-config` and update everything that references it in the same change.

   > **Warning:** Renaming an object inside the application creates it under the new name and drops the old one. Anything that references the old name (a volume that mounts a ConfigMap, an environment reference) must be updated in the same change, or the workload fails to start. Precondition: only for the `xxx.conf` name that blocks Stop. Rollback: apply the saved YAML, which restores the old name and the blocked Stop.

   ```bash
   kubectl edit applications.core.oam.dev -n <namespace> <application>
   ```

3. Retry **Stop** from the console.

### Cause 4: an Ingress was deleted by the garbage collector after its application was deleted

1. Check which owner the remaining objects point at:

   ```bash
   kubectl get ingress,svc,deploy -n <namespace> -o custom-columns='KIND:.kind,NAME:.metadata.name,OWNER:.metadata.ownerReferences[*].kind,OWNERNAME:.metadata.ownerReferences[*].name'
   ```

2. To get the Ingress back, recreate it from its saved YAML or from the application that should own it.

3. To keep an object when its owner is deleted, remove its `ownerReferences` first, or delete the owner with `kubectl delete --cascade=orphan`. Do this only for objects that are meant to outlive the application (see Cause 6).

   > **Warning:** Restoring an etcd snapshot to recover a single object rolls back every object in the cluster to the snapshot time. It needs a maintenance window, a verified snapshot, and the platform's etcd restore procedure, and it can only be undone by restoring a newer snapshot. Use it only when recreating the object is not possible.

### Cause 5: a Deployment cannot be associated with a native application because the YAML contains an Application

1. Check the application:

   ```bash
   kubectl get applications.app.k8s.io -n <namespace> <application> -o jsonpath='{.spec.componentKinds}{"\n"}'
   ```

   An entry with kind `Application` confirms the cause.

2. Follow the Resolution of the linked article: remove the failed `Application` only when it has no components, then create the application again with only the compute component YAML in the editor, for example:

   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: <workload-name>
   spec:
     ...
   ```

### Cause 6: removing ownerReferences detaches resources from their application

Keep the `ownerReferences` on resources that the application should keep managing. Check them with:

```bash
kubectl get deploy,cm,svc -n <namespace> -o custom-columns='KIND:.kind,NAME:.metadata.name,OWNER:.metadata.ownerReferences[*].kind,OWNERNAME:.metadata.ownerReferences[*].name'
```

### Cause 7: a stopped native application shows 0/1 and does not hold CPU requests

Check that no Pods of the application remain and read the quota usage:

```bash
kubectl get pods -n <namespace> --show-labels | grep <application>
kubectl describe resourcequota -n <namespace>
```

No Pods means no CPU requests are held.

## Diagnostic Steps

Match the page to the object before changing a controller:

```bash
kubectl get deploy,hpa -n <namespace>
kubectl get applications.app.k8s.io -n <namespace> <application> -o yaml
```

```text
details page 404 and the Deployment is NotFound                       -> Cause 1
HPA in kubectl, absent on the page, ownerReference empty              -> Cause 2
OAM application Stop does nothing, a name of the form xxx.conf        -> Cause 3
Ingress deleted by generic-garbage-collector after an application delete -> Cause 4
application already exists or no compute components, componentKinds has Application -> Cause 5
remove ownerReferences from application resources?                    -> Cause 6
Stopped (0/1) application and CPU requests                            -> Cause 7
```
