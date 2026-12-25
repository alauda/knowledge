---
kind:
  - Troubleshooting
products:
  - Alauda Application Services
  - Alauda Container Platform
ProductsVersion:
  - 4.3.3
  - "4.5"
---

# MySQL-MGR offers only MySQL 8.4 or cannot run MySQL 8.0, and supported data service versions on ACP

## Issue

A MySQL-MGR instance in Data Services has to run MySQL 8.0, but the installed operator is Alauda Data Services Relational Database E1 v4.4.4, which deploys MySQL 8.4. The MySQL-MGR operator version and the MySQL server version do not match the application requirement, and the question is which operator version must be installed and how to move from the v4.4.4 operator to it.

A related question on ACP 4.5 asks which versions of MySQL-MGR, Redis, RocketMQ, ZooKeeper and Nacos are supported and installable on that platform, when the cluster previously had the MySQL 8.4 operator and the Redis 7.2 operator and the application asks for MySQL 8.0, Redis 7.0 and RocketMQ 5.3.1.

## Root Cause

### Cause 1: Relational Database E1 v4.4.4 deploys MySQL 8.4 and does not support MySQL 8.0

The MySQL-MGR operator is delivered as Alauda Data Services Relational Database E1. On ACP 4.3.3, MySQL 8.0 is available only with Relational Database E1 v4.3.7. The v4.4.4 plugin deploys MySQL 8.4, which is incompatible with MySQL 8.0, so the 8.4 instances cannot stay when the platform returns to the v4.3.7 operator. The operator version has to be rolled back as a whole: the existing MySQL 8.4 MGR instances are deleted, the high-version operator is uninstalled, its `ImageVersion` and `ArtifactVersion` objects are removed, and the v4.3.7 operator is deployed.

On ACP 4.5, Relational Database E1 v4.3.7 is adapted to platform version 4.5 and supports MySQL 8.0.45 only. MySQL 8.0 is officially end-of-life, so a new deployment should only use it while the application requires it.

### Cause 2: The supported middleware versions on ACP 4.5 differ from the requested versions

On ACP 4.5 the available versions and operator packages are:

| Component | Version and adaptation |
| --- | --- |
| MySQL-MGR 8.0 | Alauda Data Services Relational Database E1 v4.3.7 is adapted to platform 4.5 and supports MySQL 8.0.45 only. |
| Redis | Only Redis 7.2 is provided. |
| RocketMQ | RocketMQ Operator v4.0.12 is adapted to platform 4.5 and supports RocketMQ 4.9.3 and 5.3.3. |
| ZooKeeper | ZooKeeper v3.8.6-260611 is adapted to platform 4.3. Contact technical support before planning it on ACP 4.5. |
| Nacos | Alauda support for Nacos v3.0.1 is adapted to platform 4.5 and supports v3.0.1. Do not use Nacos v2.2.3: it has an official bug that is not fixed. |

So the requested Redis 7.0 and RocketMQ 5.3.1 are not among the supported versions for ACP 4.5, and the ZooKeeper package is adapted to platform 4.3.

## Resolution

### Cause 1: Relational Database E1 v4.4.4 deploys MySQL 8.4 and does not support MySQL 8.0

1. Confirm the installed operator version and the MySQL instances that exist:

   ```bash
   kubectl get csv -A | grep -i -E 'relational|mysql|rds'
   kubectl get mysql -A
   kubectl get pods -A | grep -i mysql
   ```

   Continue only when the Relational Database E1 operator is v4.4.4 and MySQL 8.4 MGR instances exist.

2. Delete every MySQL 8.4 MGR instance before changing the operator.

   > **Warning:** Deleting a MySQL-MGR instance deletes its Pods and, depending on the volume reclaim policy, its data. Precondition: the instance is a MySQL 8.4 instance that has to be replaced by MySQL 8.0, and a verified backup exists for any data that must survive. Save the CR first with `kubectl get mysql <instance> -n <namespace> -o yaml`. Rollback: restore the instance from the backup after reinstalling a compatible operator; deleted data on volumes with reclaim policy `Delete` does not return.

   ```bash
   kubectl -n <namespace> delete mysql <instance>
   ```

3. Uninstall the v4.4.4 Relational Database E1 operator in **Administrator** > **Marketplace** > **OperatorHub**, and confirm that its CSV is gone:

   ```bash
   kubectl get csv -A | grep -i -E 'relational|mysql'
   ```

4. Delete the `ImageVersion` and `ArtifactVersion` objects of that operator version. Save each object before deleting it:

   > **Warning:** Deleting an `ImageVersion` or `ArtifactVersion` removes that operator version from the platform. Precondition: only the v4.4.4 operator has been uninstalled, and the objects you delete belong to it; keep the objects for the v4.3.7 package. Rollback: re-create the saved object from YAML.

   ```bash
   kubectl get imageversion | grep -i -E 'relational|mysql|mgr'
   kubectl get artifactversion -A | grep -i -E 'relational|mysql|mgr'
   kubectl get imageversion <imageversion-name> -o yaml > <imageversion-name>.yaml
   kubectl delete imageversion <imageversion-name>
   kubectl -n <namespace> get artifactversion <artifactversion-name> -o yaml > <artifactversion-name>.yaml
   kubectl -n <namespace> delete artifactversion <artifactversion-name>
   ```

5. Deploy the Alauda Data Services Relational Database E1 v4.3.7 operator from OperatorHub (upload the v4.3.7 package first if it is not offered), and wait until its CSV is `Succeeded`:

   ```bash
   kubectl get csv -A | grep -i -E 'relational|mysql'
   ```

6. Create the MySQL-MGR instance again with MySQL 8.0. On ACP 4.5, v4.3.7 supports MySQL 8.0.45 only.

### Cause 2: The supported middleware versions on ACP 4.5 differ from the requested versions

1. Select the versions from the table in the Root Cause that are supported on ACP 4.5:
   - MySQL-MGR 8.0: Relational Database E1 v4.3.7, MySQL 8.0.45 only. To move there from the 8.4 operator, follow Resolution Cause 1.
   - Redis: Redis 7.2 is the version provided on ACP 4.5; use 7.2.
   - RocketMQ: RocketMQ Operator v4.0.12 with RocketMQ 4.9.3 or 5.3.3.
   - Nacos: Alauda support for Nacos v3.0.1 with v3.0.1. Do not select v2.2.3.
   - ZooKeeper: version v3.8.6-260611 is adapted to platform 4.3. Contact technical support before planning ZooKeeper on ACP 4.5.

2. Check the operator packages that the cluster actually has before planning the installation:

   ```bash
   kubectl get csv -A | grep -i -E 'relational|mysql|redis|rocketmq|nacos|zookeeper'
   kubectl get imageversion | grep -i -E 'mysql|redis|rocketmq|nacos|zookeeper'
   ```

## Diagnostic Steps

1. Check the platform version and the installed operators:

   ```bash
   kubectl get csv -A | grep -i -E 'relational|mysql|redis|rocketmq|nacos|zookeeper'
   ```

   A Relational Database E1 v4.4.4 CSV with MySQL-MGR instances present is Cause 1. For ACP 4.5, compare the CSV versions and ImageVersions with the table in Cause 2.

2. Check the MySQL-MGR instances and their MySQL version:

   ```bash
   kubectl get mysql -A
   kubectl get mysql -A -o yaml | grep -n -i -E 'mysql/arch|version'
   ```

   Any instance running MySQL 8.4 with the v4.4.4 operator matches Cause 1. A `version` of `8.0` requires Relational Database E1 v4.3.7.

3. Check the versions available for the other data services:

   ```bash
   kubectl get redis -A -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,VERSION:.spec.version
   kubectl get imageversion | grep -i -E 'redis|rocketmq|nacos|zookeeper'
   ```

   Redis instances that show `7.2` match the version provided on ACP 4.5.

4. Confirm the v4.4.4 objects are gone after the rollback:

   ```bash
   kubectl get csv,imageversion,artifactversion -A | grep -i -E 'relational|mysql|mgr'
   ```

   Expected after Cause 1: the v4.4.4 CSV, ImageVersion and ArtifactVersion are absent, and the v4.3.7 package is the one installed.
