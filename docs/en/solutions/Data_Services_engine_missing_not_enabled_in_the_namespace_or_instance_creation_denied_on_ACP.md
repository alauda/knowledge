---
kind:
  - Troubleshooting
products:
  - Alauda Application Services
  - Alauda Container Platform
ProductsVersion:
  - "3.18"
  - "4.0"
  - "4.1"
  - "4.2"
  - "4.3"
---

# Data Services engine missing, not enabled in the namespace, or instance creation denied on ACP

## Issue

An instance cannot even be started from Data Services because the create path is blocked before any workload exists:

- The Redis page reports that the current namespace has not enabled the Redis feature and that Redis Operator must be deployed, although OperatorHub shows `rds-operator` (for example `rds-operator:v4.1.3`) as `Succeeded`.
- A newly created cluster shows `当前命名空间未启用 MySQL-MGR 功能` (MySQL-MGR is not enabled in the current namespace).
- PostgreSQL was installed from OperatorHub and the install reported success, but PostgreSQL does not appear under Data Services, or the PostgreSQL menu is missing from the Data Services business view.
- After a platform upgrade, a project administrator who could create Redis instances before is now denied.
- A persistent Redis instance is requested with a host directory on a chosen node as its storage, and the create form offers no such option.

This article covers these "cannot start creating" cases. When the instance object exists but stays in Processing, see the Related articles below.

Related articles: `Data_Services_instance_with_LoadBalancer_access_fails_with_service_not_ready_on_ACP.md` (`service not ready` with `LoadBalancer` access), `Data_Services_instance_stays_Processing_with_no_StatefulSet_Pending_Pods_or_Pods_without_an_IP_on_ACP.md` (no StatefulSet, Pods `Pending`, Pods without an IP).

## Root Cause

### Cause 1: Only the RDS framework operator is installed, not the engine operator

`rds-operator` is the RDS Framework. Its CSV being `Succeeded` does not deploy Redis Operator, the MySQL-MGR operator, or any other engine operator. Each engine is enabled only when its own operator is installed in the cluster. For MySQL-MGR, the operator is `Alauda Database Service for MySQL`; installing it from OperatorHub with the default configuration enables MySQL-MGR for every namespace of that cluster. The same applies to PostgreSQL and RabbitMQ when the page names that operator.

For PostgreSQL, the menu itself is part of the Alauda Container Platform Data Services Frontend plugin: until that plugin is deployed, the PostgreSQL menu is missing from the Data Services business view even if the PostgreSQL operator is installed.

### Cause 2: The plugin is installed but its Data Services entry is hidden by a feature gate

Some Data Services management pages are Alpha features. They stay hidden until the matching feature gate is enabled, even when the package and its operator are installed. PostgreSQL appears under Data Services only after both of these Alpha gates are enabled:

- `middleware-rds-postgresql` ("Provide the capability to manage PostgreSQL(UI)")
- `middleware-rds-postgresql-backup` ("Provide the capability to perform backup and restore operations for PostgreSQL (UI)")

### Cause 3: Project administrator cannot create Redis after a platform upgrade

The platform upgrade changed the Redis permissions, and `redis-operator` was left on its previous release. The new permissions come with Redis operator `5.0` or later. That operator release is allowed only when the cluster has no Redis `5.0` instance left.

### Cause 4: Persistence was requested as a directory on a named node

Persistent Redis deployment does not accept a host directory on a chosen node. Persistence has to be provided through a StorageClass.

## Resolution

### Cause 1: Only the RDS framework operator is installed, not the engine operator

1. Check which operators are actually installed:

   ```bash
   kubectl get csv -A | grep -E 'rds-operator|redis-operator'
   kubectl get deploy -A | grep redis-operator
   kubectl get csv -A | grep -i -E 'mysql|postgres|pg-operator|rabbitmq'
   ```

2. For Redis, publish Redis Operator to the application marketplace and install it in the target cluster. Installing or upgrading `rds-operator` does not deploy it.
3. For the MySQL-MGR message, install `Alauda Database Service for MySQL` on the cluster from Platform Management > App Marketplace > OperatorHub. If it is not listed, upload its package to the platform first.
4. For PostgreSQL or RabbitMQ, install the operator the page names in the same way.
5. If the PostgreSQL menu is missing from the business view, deploy the Alauda Container Platform Data Services Frontend plugin first. If the page then says PostgreSQL is not enabled in the current namespace, run step 1 again and confirm a PostgreSQL operator CSV is `Succeeded` in that cluster.

### Cause 2: The plugin is installed but its Data Services entry is hidden by a feature gate

1. Open the feature gate page of the platform (`/console-platform/feature-gate` on the platform address), or list the same objects as `AlaudaFeatureGate` resources:

   ```bash
   kubectl get alaudafeaturegates.alauda.io -n cpaas-system
   ```

2. Enable the gate that matches the missing entry. Its name contains the engine. For PostgreSQL, enable both `middleware-rds-postgresql` and `middleware-rds-postgresql-backup`:

   ```bash
   kubectl patch alaudafeaturegate <gate-name> -n cpaas-system --type=merge -p '{"spec":{"enabled":true}}'
   ```

3. Reload the Data Services page after `spec.enabled` is `true`. To hide the entry again, set `spec.enabled` back to `false`.

Enabling the gate only shows the UI. It does not install a missing operator. If the page then asks for an operator, continue with Cause 1.

Node placement for PostgreSQL instances is set on the Data Services create page, not in OperatorHub. The platform administrator labels and taints the target nodes. The Scheduling Configuration section of the Create PostgreSQL Instance page then takes the Node Labels and the Pod Toleration. An instance created through the OperatorHub form does not show these settings.

### Cause 3: Project administrator cannot create Redis after a platform upgrade

1. Check the operator release and the Redis versions in use before granting extra RBAC. Extra RoleBindings do not replace the operator upgrade.

   ```bash
   kubectl get deploy -A | grep redis-operator
   kubectl get csv -A | grep redis-operator
   kubectl get redis -A -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,VER:.spec.version
   ```

   `spec.version` may be absent on older objects. If the column is empty, read the image tag of a data Pod, or the version the console shows. Do not assume `5.0`.

2. Upgrade `redis-operator` to the release that matches the upgraded platform. Use operator `5.0` or later only when no Redis `5.0` instance remains.
3. If a Redis `5.0` instance is still present, upgrade or remove those instances before moving the operator to `v5.0.1`. Redis operator `4.1.x` runs on ACP `4.2` while Redis `5.0` instances are still required.

### Cause 4: Persistence was requested as a directory on a named node

Create the instance with a StorageClass. A host directory on a selected node is not a supported Redis persistence setting, even when the directory exists and the node can write to it. If the workload must use a local disk, expose that disk through a StorageClass (TopoLVM or another local provisioner) and select that class in the instance. Do not add the node directory to the Pod spec by hand.

## Diagnostic Steps

1. Tell a missing operator from a stuck instance. If the instance object does not exist at all and no engine operator Deployment is running, this article applies.

   ```bash
   kubectl get redis,postgresql,rabbitmqclusters,opensearchclusters -A
   kubectl get csv -A | grep -E 'rds-operator|redis-operator|postgres|rabbitmq|opensearch|mysql'
   ```

   Expected for Cause 1: `rds-operator` is `Succeeded`, and there is no CSV for the engine the page names.

2. Check the feature gates when the entry is missing but the operator is installed:

   ```bash
   kubectl get alaudafeaturegates.alauda.io -n cpaas-system -o custom-columns=NAME:.metadata.name,ENABLED:.spec.enabled | grep -i -E 'rds|postgres|redis|mysql'
   ```

   Expected for Cause 2: the gate for the missing engine shows `false` or no value.

3. When creation is denied for a project administrator after an upgrade, compare the `redis-operator` CSV version with the platform version. An operator older than the release shipped with the platform points to Cause 3.

4. When the instance object exists but never becomes Ready, read its Service events, StatefulSets and Pod events, and use the related article that matches.
