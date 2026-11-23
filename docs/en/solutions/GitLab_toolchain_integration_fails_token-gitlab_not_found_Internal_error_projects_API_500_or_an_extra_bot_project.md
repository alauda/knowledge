---
kind:
  - Troubleshooting
products:
  - Alauda DevOps
ProductsVersion:
  - "4.2.2"
  - "4.3"
---

# GitLab toolchain integration fails: token-gitlab not found, Internal error, projects API 500, or an extra bot project

## Issue

A GitLab toolchain integration of DevOps v3 is configured and does not work in pipelines. One of these symptoms is shown:

- Creating a CI pipeline says the GitLab token cannot be found, or updating a build returns `Secret "token-gitlab" not found` (`"reason": "NotFound"`, `"code": 404`), while the token page does not show the token and the toolchain integration page shows no error.
- A GitLab 17 (or later) integration reports an error and cannot be used.
- After the GitLab credential is updated, requests intermittently return `Internal error`.
- `GET /integrations/v1alpha1/namespaces/<ns>/integrations/<gitlab-integration>/projects/<ns>` returns `500 (Internal Server Error)` on every call.
- After GitLab projects are assigned, the code management list shows an extra entry named like `project_<id>_bot_<hash>` that does not exist as a project in GitLab.
- The integration instance shows an abnormal status with `gitlab returned error: GET .../api/v4/todos: 403 {message: 403 Forbidden - Your account has been blocked.}`.
- A Jenkins pipeline fails to pull code from GitLab with `ERROR: Error cloning remote repo 'origin'`, `git fetch ... returned status code 128`, `remote: HTTP Basic: Access denied`, and `fatal: Authentication failed for '<repo-url>.git/'`, after the API address of the GitLab integration was changed in its integration card.
- The project list of the GitLab integration shows `数据加载错误 请重试` (data loading error, retry). In the browser developer tools the `projects` request through `katanomi-plugin` returns `500` with `"reason": "InternalError"` and `Internal error occurred: GET http://<gitlab-host>/api/v4/projects: 500`, while every GitLab Pod is `Running`.

These integrations are served by katanomi (`katanomi-api` and `katanomi-plugin` in `cpaas-system`). Each platform project is expected to have a namespace of the same name in the cluster. Related articles: "Harbor toolchain integration fails: images not selectable, katanomi-plugin timeout, or push asks for credentials" covers the Harbor integration.

## Root Cause

### Cause 1: `Secret "token-gitlab" not found` because the integration uses the external GitLab address

The GitLab integration was registered with an external network address, while the platform's internal authentication goes through the internal network address. The front end and the back end validate against different addresses, so pipeline creation cannot find the token and pipeline execution fails. The error body is `"status": "Failure"`, `"reason": "NotFound"`, `"details": {"name": "token-gitlab", "kind": "Secret"}`, `"code": 404`.

### Cause 2: GitLab 17 or later integration error because incremental job logging needs object storage

GitLab 17 and later turn on incremental job logging, which uploads archived job logs incrementally to object storage. When the GitLab instance has no object storage configured, the DevOps integration fails. Turning off **Turn on incremental logging** in GitLab fixes the integration.

### Cause 3: intermittent `Internal error` after the GitLab credential is updated

After the credential is updated, requests sometimes work and sometimes return `Internal error`. The error comes from GitLab, not from the platform. The old GitLab credentials left behind by the update cause it; deleting them recovers the integration.

### Cause 4: the integration projects API returns 500 because node DNS is broken

The DNS server configured on the node is malfunctioning. katanomi cannot resolve the GitLab address, and the projects API returns 500 on every call.

### Cause 5: an extra `project_<id>_bot_<hash>` entry with subtype `GitUser`

When an external GitLab is integrated with root permissions and projects are assigned, the code management list of the project can show an extra entry named like `project_62_bot_<hash>`, labelled as platform-assigned, whose code repository tab is empty. GitLab creates a bot user of that name when a project access token is created for project ID `<id>`. The platform syncs GitLab user (personal) namespaces as well as groups, so the bot user's personal namespace is synced as a tool project with `subType: GitUser`. The entry does not affect usage.

### Cause 6: `403 Forbidden - Your account has been blocked` because the credential password no longer matches the GitLab account

The password stored in the integration's credential no longer matches the GitLab account's current password, for example because the password was changed in GitLab. GitLab rejects the integration's API requests with `403 Forbidden - Your account has been blocked.`, and logging in to the GitLab web console with the same account and password returns `Invalid login or password.`

### Cause 7: `HTTP Basic: Access denied` on clone after the integration's API address was changed away from the GitLab domain name

The GitLab service is addressed by a domain name. When the API address of an existing GitLab integration is changed through the integration card to a different address, the platform does not recognize the GitLab service correctly under the new address. Code pulls from Jenkins then fail authentication with `remote: HTTP Basic: Access denied` and `fatal: Authentication failed`. Changing the integration's API address back to the GitLab domain name restores the pulls; the repository's clone URL (`spec.httpCloneUrl` of its `GitRepository` object, `meta.katanomi.dev/v1alpha1`) then uses the domain-based address again. This differs from Cause 1, where a new integration is created rather than the address of an existing one being edited.

### Cause 8: projects API 500 because GitLab cannot read its repositories on NFS after an NFS change

The GitLab components keep their data on NFS volumes. After maintenance on the NFS storage, such as an expansion, the existing mounts on the nodes that run the GitLab Pods become abnormal. Gitaly can still list the top of its repository volume, and `df` reports normal usage, but reading files inside a repository fails with `Remote I/O error` (for example `HEAD` or `config` under `/home/git/repositories/@hashed/...`). GitLab answers API requests that read those repositories, such as `GET /api/v4/projects` or `GET /api/v4/groups/<group>`, with 500, and the webservice log records `Gitlab::Git::CommandError` with `remote I/O error`. katanomi passes that 500 on to the integration. The Pods stay `Running` with no restarts, so the Pod list does not show the fault. Rebooting the nodes that run the GitLab Pods releases the abnormal mounts, and the projects load again.

## Resolution

### Cause 1: `Secret "token-gitlab" not found` because the integration uses the external GitLab address

1. Compare the integration's address with the address the cluster uses to reach GitLab:

   ```bash
   kubectl get pods -A | grep katanomi-api
   kubectl -n <katanomi-namespace> exec deploy/<katanomi-api-deploy> -- getent hosts <gitlab-internal-host>
   ```

2. Create a new GitLab integration with the internal network address, assign it to the project, and point the pipeline at it. Keep the external-address integration until the new one works, then remove it.

3. Create the pipeline again. Pipeline creation finds the token and the pipeline runs.

### Cause 2: GitLab 17 or later integration error because incremental job logging needs object storage

> **Warning:** Turning the option off changes how every project on that GitLab stores CI job logs. Precondition: only when GitLab is 17 or later, has no object storage configured, and the integration fails. Note the current settings first. Rollback: turn the option on again after object storage is configured.

1. In GitLab, open **Admin Area > Settings > CI/CD** (`/admin/application_settings/ci_cd`) and expand **Job logs** (the last section).
2. Under **Incremental logging configuration**, clear **Turn on incremental logging** and save. GitLab answers "Application settings saved successfully".
3. Retry the integration. Its status in DevOps becomes healthy.

### Cause 3: intermittent `Internal error` after the GitLab credential is updated

1. Test the token that GitLab sees. `<decoded-token>` is the token saved in the integration's Secret, base64-decoded:

   ```bash
   curl -v "https://<gitlab-domain>/api/v4/version" -H "PRIVATE-TOKEN: <decoded-token>"
   ```

   A JSON version answer means the token and connectivity are fine.

2. Delete the old GitLab credentials that the update left behind.

   > **Warning:** Deleting a credential that a pipeline still references breaks that pipeline. Precondition: only when `Internal error` started after a credential update and the new credential works with the `curl` check. Confirm which pipelines use the old credential first. Rollback: recreate the credential with its previous token.

3. The error no longer returns.

### Cause 4: the integration projects API returns 500 because node DNS is broken

1. Resolve the GitLab host from the node and from a Pod:

   ```bash
   # on the node
   getent hosts <gitlab-host>
   cat /etc/resolv.conf
   # from a Pod
   kubectl -n <katanomi-namespace> exec deploy/<katanomi-api-deploy> -- getent hosts <gitlab-host>
   ```

   A failed or wrong answer is this cause.

2. Repair the DNS server that the node uses. As a temporary workaround, add a hosts entry for GitLab on the node (`192.0.2.20` stands for the real GitLab address).

   > **Warning:** A hosts entry pins the name on that node only and goes stale if GitLab moves. Precondition: only when the node's DNS server fails for the GitLab name. Back up `/etc/hosts`. Rollback: remove the line. Remove the entry after the DNS service is repaired.

   ```bash
   cp /etc/hosts /tmp/hosts.bak
   echo '192.0.2.20 <gitlab-host>' >> /etc/hosts
   ```

3. The projects API returns data instead of 500.

### Cause 5: an extra `project_<id>_bot_<hash>` entry with subtype `GitUser`

Confirm that the entry is a GitLab bot user, not a project:

```bash
kubectl get projects.meta.katanomi.dev -A -o yaml | grep -n -B4 -A8 '_bot_'
```

The object shows `subType: GitUser`. In GitLab, open `/projects/<id>` for the ID in the name; it redirects to the project whose access token created the bot. No action is required. The DevOps v4 GitLab integration, available from ACP 4.1, is the alternative when this listing is not wanted.

### Cause 6: `403 Forbidden - Your account has been blocked` because the credential password no longer matches the GitLab account

1. Log in to the GitLab web console with the account and password stored in the integration's credential. `Invalid login or password.` confirms the mismatch.
2. Find out the account's current password from its owner, or reset it in GitLab.
3. Update the credential used by the integration with the current password, then check the integration status again. It returns to normal once GitLab accepts the credential.
4. If GitLab still answers `Your account has been blocked`, a GitLab administrator checks the account in **Admin Area > Users** and unblocks it.

### Cause 7: `HTTP Basic: Access denied` on clone after the integration's API address was changed away from the GitLab domain name

1. In the failed Jenkins job log, note the host in the `git fetch ... -- https://<host>/<group>/<project>` line, and compare it with the domain name under which GitLab is served.
2. Open the GitLab integration and check its API address in the integration card. If it was changed from the GitLab domain name to another address, change it back to the domain name and save.
3. Check the repository's clone URL in the platform: the `GitRepository` object of the repository shows `spec.httpCloneUrl` starting with `https://<gitlab-domain>/` again.
4. Run the pipeline again. The clone stage completes.

### Cause 8: projects API 500 because GitLab cannot read its repositories on NFS after an NFS change

1. Confirm that GitLab itself fails to read repository files. Take a repository path from the webservice or Gitaly log:

   ```bash
   kubectl -n <gitlab-namespace> logs deploy/<instance>-webservice-default --tail=200 | grep -Ei 'CommandError|remote I/O'
   kubectl -n <gitlab-namespace> logs <instance>-gitaly-0 --tail=500 | grep -i 'remote I/O'
   kubectl -n <gitlab-namespace> exec <instance>-gitaly-0 -- ls -l /home/git/repositories/@hashed/<xx>/<yy>/<hash>.git/config
   kubectl -n <gitlab-namespace> exec <instance>-gitaly-0 -- sh -c 'df -h /home/git/repositories; mount | grep repositories'
   ```

   `ls` fails with `Remote I/O error`, while `df` answers and `mount` shows the volume as `type nfs`.

2. Ask the storage owner whether NFS maintenance, such as an expansion, was done before the errors started, and that the NFS server and export are healthy again.

3. List the nodes that run the GitLab Pods, and reboot them one at a time.

   > **Warning:** Draining and rebooting a node restarts every Pod on it, and GitLab is unavailable while its Pods move or restart. Precondition: files inside the NFS-backed GitLab volumes fail with `Remote I/O error`, the errors started after the NFS change, and the NFS server is healthy. Do it in a maintenance window. Rollback: none for the reboot; run `kubectl uncordon <node>` if you stop after the drain.

   ```bash
   kubectl -n <gitlab-namespace> get pod -o wide
   kubectl drain <node> --ignore-daemonsets --delete-emptydir-data
   # on the node
   reboot
   # after the node is Ready again
   kubectl uncordon <node>
   ```

4. After the GitLab Pods are `Running` again, the `ls` in step 1 returns the file, and the integration project list loads.

## Diagnostic Steps

```bash
kubectl get pods -A | grep -E 'katanomi-api|katanomi-plugin'
kubectl -n <katanomi-namespace> logs deploy/<katanomi-api-deploy> --tail=100 | grep -Ei 'gitlab|timeout|500'
```

Capture the failing request in the browser developer tools; the path and the status code identify the cause.

- Token not found at pipeline creation, and the integration uses an external address: Cause 1.
- GitLab 17 or later without object storage: Cause 2.
- Intermittent `Internal error` after a credential update: Cause 3.
- `500` on the integration projects API, and DNS resolution of the GitLab host fails on the node: Cause 4.
- An extra `project_<id>_bot_<hash>` tool project with subtype `GitUser`: Cause 5.
- `403 Forbidden - Your account has been blocked` from the integration, and the same account gets `Invalid login or password.` on the GitLab login page: Cause 6.
- Jenkins clone fails with `HTTP Basic: Access denied`, and the integration's API address is no longer the GitLab domain name: Cause 7. To check the token separately from the address, run `git ls-remote https://oauth2:<token>@<gitlab-domain>/<group>/<project>.git` from a machine that reaches GitLab; a list of refs means the token is valid and the address is the problem.
- `500` on the integration projects API, GitLab's own `/api/v4/projects` also returns 500, DNS resolves, and Gitaly or webservice logs `Remote I/O error` on repository files: Cause 8.

When katanomi logs domain resolution timeouts for a platform Service name such as `katanomi-plugin.cpaas-system`, rather than for the GitLab host, the fault is cluster DNS, not GitLab. Check the node `/etc/resolv.conf` for a `search` line with site domains, and the CoreDNS log for that Service name being forwarded upstream:

```bash
kubectl get ep -A | grep katanomi
kubectl -n kube-system logs -l k8s-app=kube-dns --tail=200 | grep -iE 'katanomi|i/o timeout'
cat /etc/resolv.conf
```
