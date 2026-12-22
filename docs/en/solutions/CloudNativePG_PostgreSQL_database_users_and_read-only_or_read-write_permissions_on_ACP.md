---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
  - Alauda Application Services
ProductsVersion:
  - 4.3.x
---

# CloudNativePG PostgreSQL database users and read-only or read-write permissions on ACP

## Issue

A PostgreSQL cluster is deployed with Alauda build of CloudNativePG (CNPG), and the team needs separate database accounts per environment and per project, for example a read-write account and a read-only account for each database, each with its own password. Looking for a user form or for a `spec.users` field as on other database engines does not create these roles on a CNPG cluster.

Related forms:

- A new database has to be created for a project, with a read-write account as its owner.
- A read-only account exists but cannot read the business tables; queries fail with `permission denied for schema public` or `permission denied for table <table>`, because the role lacks `USAGE` on schema `public` and `SELECT` on the tables.
- After the new accounts work, the old shared account has to be removed.

## Root Cause

### Cause 1: CNPG declares roles and databases in its own resources, not in a console user form

CloudNativePG never stores passwords inline in the `Cluster` resource. Every password comes from a Kubernetes Secret of type `kubernetes.io/basic-auth` in the same namespace as the cluster, with the keys `username` and `password`. The `username` must exactly match the PostgreSQL role name, and the Secret needs the label `cnpg.io/reload: "true"`: the operator watches only Secrets with that label, so with it a password change is applied at once, and without it the change is picked up only at a later, unrelated reconciliation.

Additional roles are declared inline under `spec.managed.roles`. Roles default to `login: false`, so a role without `login: true` cannot connect. Without `passwordSecret` the role is created with a `NULL` password. The names `postgres`, `streaming_replica`, and names starting with `pg_` or `cnpg_` are reserved and rejected by the admission webhook. Additional databases are their own `Database` resources (`postgresql.cnpg.io/v1`) with an `owner` that must be an existing role.

### Cause 2: Role attributes and membership do not grant schema or table privileges

`spec.managed.roles` controls role attributes and membership (`login`, `createdb`, `inRoles`) and the password, not privileges on schemas or tables. A newly created role has no `USAGE` on schema `public` and no `SELECT` or write privilege on existing tables. Read-only access needs `USAGE` on the schema and `SELECT` on the tables; read-write access needs the write privileges as well. Tables created later are not covered unless default privileges are set for the role that creates them. A role that exists in PostgreSQL can therefore still fail every query with a permission error.

### Cause 3: An old role cannot be dropped while it owns objects or has privileges

When a shared account is replaced by per-environment accounts, setting `ensure: absent` in `spec.managed.roles` makes CNPG drop the role. PostgreSQL refuses to drop a role that owns objects or still has privileges in a database, so the role stays until its owned objects are reassigned and its privileges are removed in every database where it was used. Roles that exist in PostgreSQL but are not listed in `spec.managed.roles` are left untouched by the operator.

## Resolution

### Cause 1: CNPG declares roles and databases in its own resources, not in a console user form

1. For each account, create the credential Secret. The `username` must equal the role name:

   ```bash
   kubectl -n <namespace> create secret generic <role>-creds \
     --type=kubernetes.io/basic-auth \
     --from-literal=username=<role> \
     --from-literal=password='<password>'
   kubectl -n <namespace> label secret <role>-creds cnpg.io/reload=true
   ```

2. Add the role to the `Cluster` resource. Keep every existing entry under `spec.managed.roles` and add the new ones:

   ```bash
   kubectl -n <namespace> edit cluster.postgresql.cnpg.io <cluster>
   ```

   ```yaml
   spec:
     managed:
       roles:
         - name: <rw-role>
           ensure: present
           login: true
           passwordSecret:
             name: <rw-role>-creds
         - name: <ro-role>
           ensure: present
           login: true
           passwordSecret:
             name: <ro-role>-creds
   ```

   The operator creates or alters the roles to match this list and keeps them there. The `app` role comes from `spec.bootstrap.initdb`; these additional roles are not created by it.

3. Create each new database with a `Database` resource. `spec.name` is the PostgreSQL database name, `spec.owner` is the read-write role from step 2, and `databaseReclaimPolicy: retain` keeps the database if the object is deleted (`delete` drops the database with the object):

   ```yaml
   apiVersion: postgresql.cnpg.io/v1
   kind: Database
   metadata:
     name: <database>-db
     namespace: <namespace>
   spec:
     cluster:
       name: <cluster>
     name: <database>
     owner: <rw-role>
     databaseReclaimPolicy: retain
   ```

4. Wait until the cluster is healthy and check the roles in PostgreSQL. Find the primary Pod in the `PRIMARY` column, then list the roles in it:

   ```bash
   kubectl -n <namespace> get cluster.postgresql.cnpg.io <cluster>
   kubectl -n <namespace> exec -it <primary-pod> -c postgres -- psql -U postgres -c '\du'
   ```

   Expected: phase `Cluster in healthy state` and the new roles listed with `Login` enabled.

### Cause 2: Role attributes and membership do not grant schema or table privileges

1. Connect to the primary Pod of the cluster as the local superuser, to the target database:

   ```bash
   kubectl -n <namespace> exec -it <primary-pod> -c postgres -- psql -U postgres -d <database>
   ```

2. Grant the read-write role access to the schema, existing tables and sequences:

   ```sql
   GRANT CONNECT ON DATABASE <database> TO <rw-role>;
   GRANT USAGE ON SCHEMA public TO <rw-role>;
   GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO <rw-role>;
   GRANT USAGE, SELECT, UPDATE ON ALL SEQUENCES IN SCHEMA public TO <rw-role>;
   ```

   Add `GRANT CREATE ON SCHEMA public TO <rw-role>;` only when the read-write account must create tables or other objects. Confirm that need with the application owner first.

3. Grant the read-only role access to the schema and existing tables only:

   ```sql
   GRANT CONNECT ON DATABASE <database> TO <ro-role>;
   GRANT USAGE ON SCHEMA public TO <ro-role>;
   GRANT SELECT ON ALL TABLES IN SCHEMA public TO <ro-role>;
   ```

4. Cover tables created later with default privileges. The `FOR ROLE` clause must name the role that creates the tables; if migrations run as another role, run the same statements for that role:

   ```sql
   ALTER DEFAULT PRIVILEGES FOR ROLE <rw-role> IN SCHEMA public
     GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO <rw-role>;
   ALTER DEFAULT PRIVILEGES FOR ROLE <rw-role> IN SCHEMA public
     GRANT SELECT ON TABLES TO <ro-role>;
   ```

5. Grant access separately in every database of the cluster; privileges are per database. Verify with:

   ```sql
   SELECT has_schema_privilege('<ro-role>', 'public', 'USAGE') AS ro_schema_usage,
          has_table_privilege('<ro-role>', 'public.<table>', 'SELECT') AS ro_select,
          has_table_privilege('<rw-role>', 'public.<table>', 'INSERT') AS rw_insert;
   ```

   Expected: `t` in every column.

### Cause 3: An old role cannot be dropped while it owns objects or has privileges

1. In every database where the old role was used, reassign its objects to the new owner and then remove its remaining privileges:

   ```sql
   REASSIGN OWNED BY <old-role> TO <rw-role>;
   DROP OWNED BY <old-role>;
   ```

2. Remove the role from the `Cluster` resource by setting `ensure: absent` on its entry in `spec.managed.roles`. If the role was created manually and is not listed there, drop it as superuser:

   ```sql
   DROP ROLE <old-role>;
   ```

   > **Warning:** Removing a role revokes its access, and `DROP OWNED` permanently drops any object the role still owns. Precondition: the application has switched to the new accounts, the old role owns no object that must be kept, and a backup exists. Rollback: recreate the role, its credential Secret and its grants; objects dropped by `DROP OWNED` do not come back.

## Diagnostic Steps

1. Confirm the engine is CloudNativePG. CNPG uses `Cluster` (`postgresql.cnpg.io/v1`) and `Database` resources; the Zalando PostgreSQL operator uses a `postgresql` resource (`acid.zalan.do/v1`):

   ```bash
   kubectl -n <namespace> get cluster.postgresql.cnpg.io
   kubectl -n <namespace> get databases.postgresql.cnpg.io
   ```

   No `Cluster` resource means this is not a CNPG cluster.

2. Check the roles the `Cluster` declares:

   ```bash
   kubectl -n <namespace> get cluster.postgresql.cnpg.io <cluster> -o jsonpath='{range .spec.managed.roles[*]}{.name}{" login="}{.login}{" secret="}{.passwordSecret.name}{"\n"}{end}'
   ```

   Expected for each client role: `login=true` and a `passwordSecret` name. A missing role, `login=false` or an empty secret matches Cause 1.

3. Check the credential Secret type, label and username:

   ```bash
   kubectl -n <namespace> get secret <role>-creds -o jsonpath='{.type}{" label="}{.metadata.labels.cnpg\.io/reload}{"\n"}'
   kubectl -n <namespace> get secret <role>-creds -o jsonpath='{.data.username}' | base64 -d; echo
   ```

   Expected: `kubernetes.io/basic-auth label=true`, and the username decodes to the role name.

4. Check schema and table privileges for the read-only role:

   ```bash
   kubectl -n <namespace> exec -it <primary-pod> -c postgres -- psql -U postgres -d <database> -c \
     "SELECT has_schema_privilege('<ro-role>', 'public', 'USAGE') AS schema_usage, has_table_privilege('<ro-role>', 'public.<table>', 'SELECT') AS table_select"
   ```

   Expected: `t` for both columns. `f` matches Cause 2.

5. Before removing an old role, list the objects it still owns in the current database:

   ```sql
   SELECT n.nspname AS schema, c.relname AS object
   FROM pg_class c JOIN pg_namespace n ON n.oid = c.relnamespace
   WHERE pg_get_userbyid(c.relowner) = '<old-role>';
   ```

   Expected before removal: no rows. Rows mean Cause 3.
