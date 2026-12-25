---
kind:
  - Troubleshooting
products:
  - Alauda DevOps
ProductsVersion:
  - "3.16"
  - "3.16.2"
  - "4.3"
---

# Pipeline fails with 401, tls internal error, or API timeouts from clock skew, a shared credential, or the network on ACP

## Issue

Pipeline runs fail although credentials, projects, and integrations look correct:

- Clone or image-build stages cannot reach the API: `Unable to connect to the server: remote error: tls: internal error`. Runs return `401`, triggers drop out (a commit sometimes starts nothing), and katanomi restarts. Rotating the Harbor project binding, making the project public, or restarting Jenkins does not help.
- An image pull returns `unauthorized` and the pipeline says the registry credentials were not found; the `imageRepository` integration status is abnormal.
- After a move to 3.16, an external GitLab integration returns `401 Unauthorized` from `/api/v4/todos`, the project list does not load, and branches cannot be selected.
- A `kubectl` call inside the pipeline fails with `couldn't get current server API group list ... net/http: TLS handshake timeout` and `Unable to connect to the server`, or times out on the global VIP port 443.
- A task stage reports a certificate error.

For code scan and credential lookup errors (`Could not find credentials entry with ID ''`, `secret not found`, SonarQube `not authorized` or `403`, a failed quality gate), see [Pipeline credential and SonarQube errors: Could not find credentials entry, secret not found, 403, or quality gate on ACP](Pipeline_credential_and_SonarQube_errors_Could_not_find_credentials_entry_secret_not_found_403_or_quality_gate_on_ACP.md).

## Root Cause

### Cause 1: control-plane clocks are skewed

etcd embeds a timestamp in its rafthttp heartbeats and warns `the clock difference against peer ... is too high` once members disagree by more than one second. A gap of minutes makes etcd change leader. katanomi then restarts, clone and image-build stages fail their API calls with `tls: internal error`, and triggers are missed. The same skew puts the Kubernetes tokens that operators use outside their validity window, so operator calls return `401`, and image pull and push prompt for Harbor credentials even when the project is assigned, already public, and Jenkins and `devops-operator` have been restarted. Credential changes do not help; correcting control-plane time and then restarting the operators does.

A clock that jumps when it is corrected is a risk of its own: a step, especially backward, moves the etcd leader and can briefly make the API unavailable. This matters also when every node agrees with every other node but all of them are off from real time (for example because they were synchronized to one node whose clock was wrong) and they are being moved to a correct NTP server.

### Cause 2: the global and business clusters share one Harbor integration credential

The global cluster and the business cluster use one shared Harbor integration credential. The two conflict, the `imageRepository` integration status becomes abnormal, and the pipeline cannot find registry credentials, so a pull that worked before returns `unauthorized`. Re-assigning the project hides the problem once and then it returns. Each cluster needs its own Harbor integration credential. See also [Harbor returns 401 because of time skew, the node auth container, Harbor Core, or a shared integration credential](Harbor_returns_401_because_of_time_skew_the_node_auth_container_Harbor_Core_or_a_shared_integration_credential.md).

### Cause 3: GitLab `/api/v4/todos` returns `401 Unauthorized` on 3.16

The original credential method of the 3.16 external GitLab integration has a defect: after the move to 3.16 (including the upgrade path through 3.16.2), an integration that listed branches before returns `401 Unauthorized` from `/api/v4/todos`. Regenerating the old binding does not help. Creating the integration with credential type `oauth2` clears the 401.

### Cause 4: the network path between the pipeline Pod and the global cluster times out

A step such as `get secret -o yaml` cannot reach the API server. The log alternates between `couldn't get current server API group list: Get "https://<cluster-api>/api?timeout=32s": net/http: TLS handshake timeout` and `dial tcp <cluster-api>:443: i/o timeout`, then `Unable to connect to the server`. A pipeline run starts a Pod that calls the global cluster to fetch cluster resources, so a network fault between that Pod and the global VIP on port 443 produces this. The failures are often intermittent and a re-run succeeds. Unlike Cause 1, the error is a timeout, not `tls: internal error`, and etcd shows no clock warning.

### Cause 5: a task stage reports a certificate error that clears after `erebus` is restarted

An application build reports a certificate error in its task stage. The request-forwarding component `erebus` on the global cluster is involved, and restarting it restores the builds. The underlying cause has not been established.

## Resolution

### Cause 1: control-plane clocks are skewed

1. Compare the clocks of the control-plane nodes and check that chrony has a reachable source:

   ```bash
   kubectl get nodes -l node-role.kubernetes.io/control-plane= -o name
   kubectl debug -q node/<control-plane-node> --image=<image-with-systemd> --profile=sysadmin -- timedatectl
   # on each node
   chronyc tracking
   chronyc sources -v
   ```

   A `System clock synchronized: no`, a source marked `^?`, or clocks that differ by more than a second confirm the skew. Start chrony where it is stopped, and open UDP/123 where no source is reachable.

2. Bring the clocks together by slewing, not stepping. In slew mode chrony does not set the clock forward or back; it only makes it run slightly faster or slower until it reaches the correct time, so time stays monotonic and the nodes stay consistent with each other.

   > **Warning:** Stepping a control-plane clock, especially backward, forces etcd leader movement and can make the API unavailable for a short time. Precondition: the clocks are skewed, or all nodes are being moved to a different NTP source. Before restarting chronyd with a new source, remove or comment out any `makestep` line in `/etc/chrony.conf` (a line such as `makestep 1.0 3` steps the clock when the offset is larger than the threshold), so that chrony slews. Change one control-plane node at a time, in a maintenance window, and wait until etcd is healthy and logs no new `clock difference against peer` before the next node. Move the global and business clusters in the same window so that they do not drift apart. Rollback: a corrected clock is not restored by setting the wrong time back; leave NTP running so the nodes stay aligned. Keep the NTP server list in the node configuration channel, see [Configuring chrony / NTP on Cluster Nodes](Configuring_chrony_NTP_on_Cluster_Nodes.md).

   A large offset converges slowly. At a slew rate of 500 ppm (0.5 ms per second), an offset of 7 minutes takes about 10 days to remove; during that period the platform clock stays ahead of (or behind) real time by a shrinking amount. The rate chrony may use is limited by `maxslewrate`.

3. After the control-plane clocks agree within a second, restart the operators that returned 401, because their tokens were issued while the clock was wrong. etcd does not need a restart. Restarting them while the clock is still wrong issues another bad token.

   > **Warning:** Rolling these operators interrupts trigger delivery and integration reconcile until the new Pods are Ready; runs that already have agent Pods keep going. Precondition: control-plane clocks are synchronized. Rollback: none needed. If 401 returns, the clock is still skewed; do not change Harbor passwords to compensate.

   ```bash
   kubectl get deploy -A | grep -Ei 'katanomi|devops-operator|devops-tool'
   kubectl -n <operator-namespace> rollout restart deploy/<operator-deployment>
   kubectl -n <operator-namespace> rollout status deploy/<operator-deployment>
   ```

4. A pipeline clone and image push no longer print `tls: internal error` or `401`, and etcd logs no new `clock difference against peer` lines. See also [etcd rafthttp reports clock difference against peer is too high](etcd_rafthttp_reports_clock_difference_against_peer_is_too_high.md).

### Cause 2: the global and business clusters share one Harbor integration credential

1. Confirm that both clusters reference the same Harbor integration credential, and find the global katanomi Deployment:

   ```bash
   kubectl get deploy -A | grep -i katanomi
   kubectl -n cpaas-system get deploy <katanomi-deployment> -o jsonpath='{.spec.replicas}{"\n"}'
   ```

2. Scale the global katanomi down so that it stops rewriting the shared object. Leave the business-cluster katanomi running.

   > **Warning:** Scaling global katanomi to 0 stops global-cluster pipeline reconcile, triggers, and integration status until you scale it back. Precondition: the pull is `unauthorized`, the integration says credentials were not found, `imageRepository` is abnormal, and both clusters share one Harbor integration credential. Record the replica count. Rollback: `kubectl -n cpaas-system scale deploy/<katanomi-deployment> --replicas=<previous>`.

   ```bash
   kubectl -n cpaas-system scale deploy/<katanomi-deployment> --replicas=0
   ```

3. Create a separate Harbor integration credential for the global cluster and another for the business cluster, and bind each integration to its own credential. Then scale global katanomi back:

   ```bash
   kubectl -n cpaas-system scale deploy/<katanomi-deployment> --replicas=<previous>
   ```

4. The image pull no longer returns `unauthorized` and `imageRepository` is not abnormal. If the error changes to `tls: internal error` or a new operator `401`, continue with Cause 1.

### Cause 3: GitLab `/api/v4/todos` returns `401 Unauthorized` on 3.16

1. Stop using the original external GitLab credential binding and create the integration again with credential type `oauth2`.
2. Reload the project list and confirm that the pipeline can select a branch.

A `401` returned while a trigger creates a GitLab webhook with a low-privilege token is a different problem; do not convert a working admin token to `oauth2` for it.

### Cause 4: the network path between the pipeline Pod and the global cluster times out

1. Re-run the pipeline once. If it fails again, test the path from a Pod in the same namespace to the address in the error:

   ```bash
   kubectl -n <namespace> run api-check --rm -it --restart=Never --image=<image-with-curl> -- \
     curl -sk -o /dev/null -w '%{http_code} %{time_connect} %{time_appconnect}\n' https://<cluster-api>/version
   ```

2. A timeout or a very long connect time is a network problem between the pipeline Pod and the global cluster. Hand it to the network owner with the address, port 443, the source node, and the time of the failures. Credential or clock changes do not fix a timeout.

### Cause 5: a task stage reports a certificate error that clears after `erebus` is restarted

1. On the global cluster, find `erebus` and save its log:

   ```bash
   kubectl get deploy -A | grep erebus
   kubectl -n <erebus-namespace> logs deploy/<erebus-deployment> --tail=80 > /tmp/erebus.log
   ```

2. Restart it.

   > **Warning:** Restarting `erebus` interrupts requests forwarded through it, including platform API calls from pipeline tasks, until the new Pod is Ready. Precondition: task stages fail with a certificate error and the control-plane clocks agree (Cause 1 is ruled out). Rollback: none needed.

   ```bash
   kubectl -n <erebus-namespace> rollout restart deploy/<erebus-deployment>
   kubectl -n <erebus-namespace> rollout status deploy/<erebus-deployment>
   ```

3. The task stage runs without the certificate error.

## Diagnostic Steps

Decide which failure you have before rotating any credential:

```bash
kubectl -n kube-system logs -l component=etcd --tail=200 --prefix | grep -F 'clock difference against peer'
kubectl get deploy -A | grep -Ei 'katanomi|devops'
kubectl get events -A --sort-by=.lastTimestamp | grep -Ei '401|unauthorized|tls: internal error' | tail -30
```

| What you see | Cause |
| --- | --- |
| `clock difference against peer`, `tls: internal error`, katanomi restarts, or a Harbor credential prompt that survives making the project public | Cause 1 |
| `unauthorized` plus credentials not found and an abnormal `imageRepository`, no etcd clock warning, both clusters share one Harbor credential | Cause 2 |
| 3.16, branch selection fails and `/api/v4/todos` returns 401, and a new binding of the old type still fails | Cause 3 |
| `TLS handshake timeout` or `i/o timeout` to the API on 443, no clock warning | Cause 4 |
| Certificate error in a task stage, clocks in sync | Cause 5 |

Related articles: [Pipeline credential and SonarQube errors: Could not find credentials entry, secret not found, 403, or quality gate on ACP](Pipeline_credential_and_SonarQube_errors_Could_not_find_credentials_entry_secret_not_found_403_or_quality_gate_on_ACP.md).
