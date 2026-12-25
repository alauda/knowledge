---
kind:
  - Troubleshooting
products:
  - Alauda DevOps
ProductsVersion:
  - "4.2"
  - "4.3"
---

# GitLab web UI returns HTTP 500 or CI job logs fail to write back on ACP

## Issue

The GitLab instance is deployed and its Pods are `Running`, but requests fail:

- GitLab shows `500: We're sorry, something went wrong on our end` right after deployment, and restarting webservice, PostgreSQL, and Gitaly does not help.
- Saving any setting returns 500, for example unchecking **Require expiration date** under **Admin** > **Settings** > **General** > **Account and limit**.
- Users get errors opening GitLab after usage grew.
- The sign-in page `/users/sign_in` returns 500, or login returns 500 and an error log shows `psycopg2.OperationalError: connection to server at "<pg-address>", port 5432 failed: timeout expired`.
- gitlab-runner jobs run, but the job log cannot be written back to GitLab.
- GitLab returns 500 on access, and the problem goes away when Redis is restarted.
- After maintenance on NFS storage, the GitLab API (for example `GET /api/v4/projects`) returns 500, and the GitLab toolchain integration shows `数据加载错误 请重试` (data loading error, retry).
- Signing in to GitLab through the platform (Dex) shows `Something went wrong (500)` on `/users/auth/dex`, while signing in with a GitLab account and password works.

Every 500 page carries a request ID. Search the webservice log for it first; the matching entry names the failing subsystem.

## Root Cause

### Cause 1: the object storage `endpoint` has no `http://` prefix

The object storage connection of GitLab (the `connection` key of the object storage Secret, usually `gitlab-object-storage`, referenced from `spec.helmValues.global.appConfig.object_store.connection`) has `endpoint` set to a bare host, for example an in-cluster MinIO Service name, with `provider: AWS` and `path_style: true`. Without the scheme, webservice fails on requests that touch object storage, such as storing an avatar, and returns 500. The webservice log shows `"exception.class":"URI::InvalidURIError","exception.message":"bad URI(is not URI?): [FILTERED]"` with a backtrace through `fog-aws ... storage.rb ... 'connection'` and `store_avatar!`. Restarting components does not help until the value is fixed. Gitaly messages such as `failed to clean up memory cgroups` at the same time are not the cause.

### Cause 2: the Rails secret no longer matches the database

GitLab generates a Rails secret (default `<instance>-rails-secret`) at deployment and uses it to encrypt values stored in the database. When a failed first deployment is cleaned up by deleting the Rails secret and GitLab is redeployed on the same database, the new deployment generates a new Rails secret while the database still holds values encrypted with the old one. Decryption fails with an `OpenSSL::Cipher::CipherError`, and every settings save returns 500.

### Cause 3: PostgreSQL connections reach `max_connections`

Usage grows until PostgreSQL connections reach the instance maximum (for example 100 on a 1-core, 2 GiB instance). New connections are refused and users see errors. Scaling the instance to 2 cores and 4 GiB raised the maximum to 200.

### Cause 4: GitLab writes to a read-only PostgreSQL member

The sign-in page returns 500 and the webservice log shows `PG::ReadOnlySqlTransaction: ERROR: cannot execute INSERT in a read-only transaction`, raised when GitLab records the sign-in with `INSERT INTO "authentication_events" ...`. The session GitLab used was read-only, which is the behaviour of a standby member: the primary and replica data were inconsistent, together with a problem with the `postgres` password. A restart of PostgreSQL recovers the service.

### Cause 5: `ci_jwt_signing_key` is missing

On a GitLab instance deployed from OperatorHub (for example 17.8.5), the application setting `ci_jwt_signing_key` is empty. GitLab CI uses this key, and without it the job log upload from gitlab-runner fails on both sides.

### Cause 6: the Redis that GitLab uses is unhealthy

GitLab keeps sessions, cache, and Sidekiq queues in Redis, so an unhealthy or unreachable Redis surfaces in webservice as failed requests. Restarting that Redis restores access. The exact mechanism has not been confirmed.

### Cause 7: PostgreSQL connections time out after a node network fault

Login returns 500 with `psycopg2.OperationalError: connection to server at "<pg-address>", port 5432 failed: timeout expired`, a connection timeout between the PostgreSQL primary and a replica. OVN failed on one node while PostgreSQL was restarting. After the OVN fault was repaired and PostgreSQL and the GitLab webservice were restarted, login worked. Why the timeout started has not been confirmed.

### Cause 8: GitLab cannot read its repositories on NFS after an NFS change

The GitLab components keep their data on NFS volumes. After maintenance on the NFS storage, such as an expansion, the existing mounts on the nodes that run the GitLab Pods become abnormal. Gitaly can still list the top of its repository volume and `df` reports normal usage, but reading files inside a repository fails with `Remote I/O error`. GitLab answers API requests that read those repositories with 500, and the webservice log records `Gitlab::Git::CommandError` with `remote I/O error`. The Pods stay `Running` (sidekiq may show restarts), so the Pod list does not show the fault. Rebooting the nodes that run the GitLab Pods releases the abnormal mounts.

### Cause 9: the platform uses a self-signed certificate, so sign-in through Dex fails

The platform Dex service is served over HTTPS and needs an enterprise-issued (trusted) certificate for toolchain single sign-on. When the platform uses a self-signed certificate, signing in to GitLab through Dex is not supported and fails with `Something went wrong (500)` on `/users/auth/dex`, even if GitLab itself, under the same parent domain, has a valid certificate. Password sign-in to GitLab is unaffected. A browser security warning when opening the platform console is the visible sign.

## Resolution

### Cause 1: the object storage `endpoint` has no `http://` prefix

1. Save the current Secret: `kubectl -n <gitlab-namespace> get secret gitlab-object-storage -o yaml > gitlab-object-storage-before.yaml`.
2. Write the connection with the scheme in `endpoint` (`https://` when the object storage serves TLS), keeping every other key of the current value:

   ```yaml
   # rails-storage.yaml
   provider: AWS
   region: us-east-1
   aws_access_key_id: <access-key>
   aws_secret_access_key: <secret-key>
   endpoint: "http://<minio-service>.<minio-namespace>.svc.cluster.local:9000"
   path_style: true
   ```

3. Apply it and restart webservice:

   ```bash
   kubectl -n <gitlab-namespace> create secret generic gitlab-object-storage \
     --from-file=connection=rails-storage.yaml --dry-run=client -o yaml | kubectl apply -f -
   kubectl -n <gitlab-namespace> rollout restart deploy/<instance>-webservice-default
   ```

### Cause 2: the Rails secret no longer matches the database

The Rails secret and the database must always be kept as a pair. If a copy of the original Rails secret exists, restore it; that keeps the data. Otherwise rebuild the database together with a fresh deployment.

> **Warning:** This deletes the GitLab instance and recreates its PostgreSQL database; all data in it (project metadata, users, settings) is lost and cannot be recovered. Precondition: the instance is new or its data is backed up, and the `OpenSSL` `Cipher` error follows a redeploy that reused the database. The saved YAML restores only the instance configuration.

```bash
kubectl -n <gitlab-namespace> get gitlabofficial <instance> -o yaml > gitlabofficial-<instance>.yaml
kubectl -n <gitlab-namespace> delete gitlabofficial <instance>
kubectl -n <pg-namespace> exec -it <pg-primary-pod> -- psql -U postgres \
  -c 'DROP DATABASE IF EXISTS <gitlab-db> WITH (FORCE);' \
  -c 'CREATE DATABASE <gitlab-db> OWNER <gitlab-db-user>;'
```

Remove `metadata.resourceVersion`, `metadata.uid`, `metadata.creationTimestamp`, `metadata.generation`, `metadata.managedFields`, and `status` from the saved file, then `kubectl apply -f gitlabofficial-<instance>.yaml`. From then on, back up `<instance>-rails-secret` together with every database backup; see [How to Perform Disaster Recovery for GitLab](How_to_perform_disaster_recovery_for_gitlab.md).

### Cause 3: PostgreSQL connections reach `max_connections`

Scale the PostgreSQL instance used by GitLab (for example from 1 core and 2 GiB to 2 cores and 4 GiB).

> **Warning:** Resizing PostgreSQL restarts its Pods; GitLab and every other client lose their connections, and a replicated instance can switch over. Precondition: a maintenance window and node capacity for the new size. Rollback: scale back, which restarts the Pods again.

```bash
kubectl -n <pg-namespace> exec -it <pg-primary-pod> -- psql -U postgres -c 'SHOW max_connections;' \
  -c 'SELECT count(*) FROM pg_stat_activity;'
```

### Cause 4: GitLab writes to a read-only PostgreSQL member

> **Warning:** Restarting PostgreSQL interrupts GitLab and every other client; a failover can promote another member. Precondition: the 500 errors come from PostgreSQL (Diagnostic Step 3), and the Pod list, logs, and operator status are collected first so the divergence can still be analysed. A restart changes no configuration.

```bash
kubectl -n <pg-namespace> get pods
kubectl -n <pg-namespace> delete pod <pg-pod>
```

Check that the `postgres` password in the PostgreSQL Secret matches the instance, then confirm that the sign-in page loads and that the host GitLab uses reaches the primary (`pg_is_in_recovery()` returns `f`).

### Cause 5: `ci_jwt_signing_key` is missing

> **Warning:** The command writes a new RSA key into the GitLab application settings; it acts only when the key is blank. Precondition: a recent database backup, and Diagnostic Step 5 returned `true`. Rollback: restore the application settings from that backup.

```bash
kubectl exec -n <gitlab-namespace> <webservice-pod> -c webservice -- \
bash -c "cd /srv/gitlab && bin/rails runner \"
settings = ApplicationSetting.current
if settings.ci_jwt_signing_key.blank?
new_key = OpenSSL::PKey::RSA.new(2048).to_pem
ApplicationSetting.find_each { |s| s.update!(ci_jwt_signing_key: new_key) }
puts 'generated'
else
puts 'already set, nothing to do'
end
\""
```

Job log write-back recovers once the key exists. The GitLab operator does not deploy gitlab-runner; deploy and register it separately.

### Cause 6: the Redis that GitLab uses is unhealthy

Find the Redis instance from `spec.helmValues.global.redis` of the `GitlabOfficial` resource, check it, then restart its Pods.

> **Warning:** Restarting Redis drops GitLab sessions (users sign in again) and interrupts cache and background jobs until Redis is back; a sentinel deployment can fail over, and other services that share this Redis are interrupted too. Precondition: the webservice log for the 500 request names Redis, or the Redis Pods are not healthy (Diagnostic Step 6). A restart changes no configuration.

```bash
kubectl -n <redis-namespace> get pods -o wide | grep <redis-name>
kubectl -n <redis-namespace> delete pod <redis-pod>
```

If the 500 errors return, collect the webservice and Redis logs from the time of the error before restarting again.

### Cause 7: PostgreSQL connections time out after a node network fault

1. Repair the OVN fault on the affected node first.
2. Restart PostgreSQL and the GitLab webservice.

   > **Warning:** Restarting PostgreSQL interrupts every client and can promote another member; restarting webservice drops in-flight requests. Precondition: the log shows `timeout expired` on port 5432 (not the `ReadOnlySqlTransaction` of Cause 4) and the OVN fault is repaired. A restart changes no configuration.

   ```bash
   kubectl -n <pg-namespace> delete pod <pg-pod>
   kubectl -n <gitlab-namespace> rollout restart deploy/<instance>-webservice-default
   kubectl -n <gitlab-namespace> rollout status deploy/<instance>-webservice-default
   ```

### Cause 8: GitLab cannot read its repositories on NFS after an NFS change

1. Confirm that reading repository files fails:

   ```bash
   kubectl -n <gitlab-namespace> logs deploy/<instance>-webservice-default --tail=200 | grep -Ei 'CommandError|remote I/O'
   kubectl -n <gitlab-namespace> exec <instance>-gitaly-0 -- ls -l /home/git/repositories/@hashed/<xx>/<yy>/<hash>.git/config
   kubectl -n <gitlab-namespace> exec <instance>-gitaly-0 -- sh -c 'df -h /home/git/repositories; mount | grep repositories'
   kubectl get pods -A -o wide | grep -i gitlab
   ```

   `ls` fails with `Remote I/O error` while `df` answers and `mount` shows the volume as `type nfs`.

2. Reboot the nodes that run the GitLab Pods, one at a time, to release the abnormal mounts.

   > **Warning:** Rebooting a node restarts every Pod on it; GitLab and other workloads on that node are unavailable until they are rescheduled or the node is back. Precondition: the NFS storage itself is healthy again and `Remote I/O error` is confirmed from inside the Gitaly Pod. Drain the node first (`kubectl drain <node> --ignore-daemonsets --delete-emptydir-data`) and `kubectl uncordon <node>` after it is `Ready`. Rollback: none.

3. GitLab API requests and the toolchain project list load again. The same fault in the toolchain integration is described in [GitLab toolchain integration fails: token-gitlab not found, Internal error, projects API 500, or an extra bot project](GitLab_toolchain_integration_fails_token-gitlab_not_found_Internal_error_projects_API_500_or_an_extra_bot_project.md).

### Cause 9: the platform uses a self-signed certificate, so sign-in through Dex fails

1. Open the platform console and check its certificate in the browser; a self-signed certificate (browser security warning) confirms this cause.
2. Replace the platform certificate with an enterprise-issued, trusted certificate whose names cover the platform address. Toolchain single sign-on through Dex works once the platform uses it.
3. Until then, users sign in to GitLab with their GitLab account and password.

Other Dex sign-in errors on the GitLab page (`'host' required`, `certificate verify failed`) are covered in [GitLab or Argo CD login through the platform Dex fails: host required, certificate verify, invalid_client, LDAP groups](GitLab_or_Argo_CD_login_through_the_platform_Dex_fails_host_required_certificate_verify_invalid_client_LDAP_groups.md).

## Diagnostic Steps

1. Take the request ID from the 500 page and search for it in the webservice log:

   ```bash
   kubectl -n <gitlab-namespace> logs <webservice-pod> -c webservice --tail=5000 | grep '<request-id>'
   kubectl -n <gitlab-namespace> logs <webservice-pod> -c webservice --tail=2000 | grep -E '"status":500|Error'
   ```

   | Log text | Cause |
   | --- | --- |
   | `URI::InvalidURIError` / `bad URI(is not URI?)` with `fog-aws` | Cause 1 |
   | `OpenSSL` and `Cipher` | Cause 2 |
   | `too many clients` or connection refused from PostgreSQL | Cause 3 |
   | `PG::ReadOnlySqlTransaction` | Cause 4 |
   | Redis errors for the request | Cause 6 |
   | `psycopg2.OperationalError` / `port 5432 failed: timeout expired` | Cause 7 |
   | `Gitlab::Git::CommandError` with `remote I/O error` | Cause 8 |

2. Check the object storage endpoint; a value without `http://` or `https://` is Cause 1:

   ```bash
   kubectl -n <gitlab-namespace> get secret gitlab-object-storage -o jsonpath='{.data.connection}' | base64 -d
   ```

3. Check PostgreSQL connections, replication, and which member GitLab uses (`t` means a read-only replica):

   ```bash
   kubectl -n <pg-namespace> exec -it <pg-primary-pod> -- psql -U postgres -c 'SHOW max_connections;' \
     -c 'SELECT client_addr, state, sync_state FROM pg_stat_replication;'
   kubectl -n <gitlab-namespace> get gitlabofficial <instance> -o jsonpath='{.spec.helmValues.global.psql.host}{"\n"}'
   kubectl -n <pg-namespace> exec -it <pg-pod> -- psql -U postgres -c 'SELECT pg_is_in_recovery();'
   ```

4. For Cause 2, compare the `metadata.creationTimestamp` of the Rails secret with the time of the first deployment: `kubectl -n <gitlab-namespace> get secret | grep rails-secret`.

5. For runner log upload failures, `true` here is Cause 5:

   ```bash
   kubectl exec -n <gitlab-namespace> <webservice-pod> -c webservice -- \
     bash -c "cd /srv/gitlab && bin/rails runner \"puts ApplicationSetting.current.ci_jwt_signing_key.blank?\""
   ```

6. For Redis, check the instance named in `spec.helmValues.global.redis`: `kubectl -n <redis-namespace> get pods | grep <redis-name>`. Pods not `Running` and Ready point to Cause 6.

7. A 500 only on `/users/auth/dex` while password sign-in works, with a self-signed platform certificate, is Cause 9.
