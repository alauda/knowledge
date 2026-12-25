---
kind:
  - Troubleshooting
products:
  - Alauda DevOps
ProductsVersion:
  - "4.3"
---

# Jenkins job waits for the next available executor, stays queued, or hangs before the agent Pod runs on ACP

## Issue

A Jenkins pipeline is triggered and never reaches its first step. It stays queued (`排队中`, Queued), or it hangs right after it starts and later ends on a timeout. The job log stops at:

```text
[Pipeline] node
Still waiting to schedule task
Waiting for next available executor
```

Variants of the same problem:

- The log reports the agent as `offline`, or no agent Pod is ever created.
- The build agent Pod (for example a `java21` agent) is `Pending` with `FailedScheduling: 0/<N> nodes are available: 1 Insufficient cpu, ... didn't match Pod's node affinity/selector`.
- The first complaint is a script error inside a project container, `Error: ENOMEM: not enough memory, read`, and pipeline runs hang at creation and end by timeout or manual termination with no reason in the Jenkins log.
- Many pipelines time out together while Jenkins cannot connect to Kubernetes, and a large number of agent Pods are in abnormal states.
- After a platform upgrade, Jenkins looks unavailable because the build container never starts: `failed to create containerd task: failed to create shim task: context deadline exceeded: unknown`.

In all of these, Jenkins has accepted the job, and the agent Pod that would become its executor is rejected, never created, never scheduled, never started, or never released. Raising the number of static executors in Jenkins does not help.

A Tekton `PipelineRun` that stays `PipelineRunPending` is a different gate; see [PipelineRun stuck in PipelineRunPending on ACP DevOps Pipelines](PipelineRun_stuck_in_PipelineRunPending_on_ACP_DevOps_Pipelines.md).

## Root Cause

### Cause 1: the agent Pod is rejected by the namespace ResourceQuota

Jenkins creates each agent as a Pod through the Kubernetes plugin. When the new Pod would push the namespace usage above a `hard` value of a `ResourceQuota` (for example `limits.cpu` of `20` with `18140m` already used, and an agent that asks for `limits.cpu=3`), the API server rejects the Pod with `exceeded quota: <quota-name>`. The Pod never reaches the scheduler, so free node capacity does not matter, and the job log stays on `Waiting for next available executor` until it times out. The same applies when the exceeded key is `limits.memory`, `requests.cpu`, or `requests.memory`.

When the namespace quota cannot be raised because the project quota is fully allocated, see [Jenkins pipeline stays queued because the namespace or project quota is used up or Jenkins is OOMKilled on ACP](Jenkins_pipeline_stays_queued_because_the_namespace_or_project_quota_is_used_up_or_Jenkins_is_OOMKilled_on_ACP.md).

### Cause 2: the only node the agent may use has no requestable CPU left

The agent Pod is created and stays `Pending`. Every node except one is excluded by untolerated taints or by the Pod's node affinity or selector (for example a `kubernetes.io/hostname` selector added to the build node), and the one matching node has no requestable CPU or memory left. Scheduling counts requests, not actual usage, so a node at 5% CPU usage with `15215m (96%)` of its CPU requested cannot take an agent that requests `500m`. Operator Pods or application Pods on that node often hold most of the requests.

A typical event:

```text
0/9 nodes are available: 1 Insufficient cpu, 3 node(s) had untolerated taint {node-role.kubernetes.io/cpaas-system: }, 5 node(s) didn't match Pod's node affinity/selector
```

The Jenkins log then shows only `Refusing to build ExecutorStepExecution.PlaceholderTask{label=<agent-label>,...} and cancelling it because associated build is complete`, and `Unable to patch Pipeline ... pipeline already finished, can not update` (code 422) after the run is terminated.

If the VM behind the node was given more CPU, the Kubernetes node still reports the old capacity until kubelet restarts, because kubelet reads node capacity when it starts.

### Cause 3: no agent Pod is created because the build node image cannot be pulled

The job uses a custom build node. While the job waits, `kubectl get pods -A | grep <pipeline-name>` returns nothing on the cluster where Jenkins runs: the agent Pod is never generated, so the job waits for an executor forever. Making the build node image available from a repository that the cluster can pull without extra credentials (for example a public repository) let the pipeline build normally. The exact reason the original image location failed was not established.

### Cause 4: the pipeline selects a build node label that does not exist on the Jenkins instance

The pipeline's global configuration sets its build node by label (for example `nodejs-10`), and the Jenkins instance has no build node with that label. Jenkins accepts the job and waits for an executor with that label; no agent Pod is created, no quota is exceeded, and no `FailedScheduling` event appears. Other pipelines on the same Jenkins instance that select an existing build node run normally. This is common after an upgrade or a cleanup of build nodes, when a pipeline still refers to a label that has been removed or renamed.

### Cause 5: hung, leftover, or abnormal agent Pods block the queue

A single pipeline's agent Pod hangs, and the Jenkins build queue backs up behind it: later builds stay queued and then fail on timeout. Or a large number of agent Pods accumulate in abnormal states (most `Error`, a few `Running`), each still holding large requests (for example 12.5 CPU and 14–18 Gi of memory), and pipelines time out across the board. Cleaning up the leftover agent Pods, including Pods whose pipelines no longer exist, clears the backlog.

A related source of leftovers is a pipeline that is terminated while a step is still running a command such as `curl`. The `jnlp` container has already ended the Jenkins task, so the `sh` child processes lose their parent and remain as zombie processes. Because they never report back to Jenkins, the agent Pod stays `Running` and is never reclaimed. Zombie-process alerts on the node are the visible sign.

### Cause 6: a host security agent prevents the agent container from starting

The agent Pod exists but its container never starts. `crictl inspect` on the build node shows the container in `CONTAINER_EXITED` with `exitCode: 128`, `reason: "StartError"`, the message `failed to create containerd task: failed to create shim task: context deadline exceeded: unknown`, and `startedAt: 1970-01-01...`, which means the container never ran. A third-party host security and scanning agent installed on the nodes blocked the container start. Disabling the security and scanning components on the node let Jenkins agents start again.

## Resolution

### Cause 1: the agent Pod is rejected by the namespace ResourceQuota

1. Read the `FailedCreate` event and note which quota key it names:

   ```bash
   kubectl get events -A --field-selector reason=FailedCreate --sort-by=.lastTimestamp | grep -i quota
   kubectl -n <namespace> describe resourcequota <quota-name>
   ```

2. Compute the new hard value as current usage plus the agent request, plus headroom for the agents that may start together. For `18140m` used and an agent with `limits.cpu=3`, the hard limit must be at least `22`.

   > **Warning:** Raising the quota admits more agent Pods in that namespace; they still consume node CPU and memory and can crowd out other workloads. Precondition: the event contains `exceeded quota` and names the resource. Save the object first. Rollback: `kubectl apply -f /tmp/rq-<quota-name>.yaml`. Do not delete the ResourceQuota; that removes the limit for every Pod in the namespace.

   ```bash
   kubectl -n <namespace> get resourcequota <quota-name> -o yaml > /tmp/rq-<quota-name>.yaml
   kubectl -n <namespace> patch resourcequota <quota-name> --type=json \
     -p='[{"op":"replace","path":"/spec/hard/limits.cpu","value":"<new-cpu-limit>"}]'
   ```

   For memory, replace `/spec/hard/limits.memory` instead. If the key is absent, use `add` instead of `replace`. A namespace that belongs to a project can also be updated in **Project Management** > **Namespaces** > **Update Quota**.

3. Run the job again. The agent Pod reaches `Running`. If the next event is `0/N nodes are available`, continue with Cause 2.

### Cause 2: the only node the agent may use has no requestable CPU left

1. Read the event and the allocation of the node the agent may use:

   ```bash
   kubectl -n <agent-namespace> describe pod <agent-pod> | sed -n '/Events/,$p'
   kubectl -n <agent-namespace> get pod <agent-pod> -o jsonpath='{.spec.nodeSelector}{"\n"}{.spec.tolerations}{"\n"}'
   kubectl describe node <node> | sed -n '/Allocated resources/,/Events/p'
   kubectl get pods -A --field-selector spec.nodeName=<node> \
     -o custom-columns=NS:.metadata.namespace,NAME:.metadata.name,CPU_REQ:.spec.containers[*].resources.requests.cpu
   ```

2. Free requestable CPU on that node: move some operator Pods off it, or lower the CPU and memory settings of application workloads that run there.

   > **Warning:** Moving a workload or lowering its requests restarts its Pods. Precondition: the agent event is `Insufficient cpu` or `Insufficient memory` for the node it is pinned to, and the restart of the chosen workloads is acceptable now. Save each manifest first with `kubectl get <kind> <name> -n <ns> -o yaml > /tmp/<name>.yaml`. Rollback: `kubectl apply -f /tmp/<name>.yaml`. Do not lower requests below what the workload needs.

3. If the node's VM was resized and `kubectl describe node <node>` still shows the old CPU under `Capacity`, restart kubelet on that node.

   > **Warning:** While kubelet restarts, the node does not report and new Pods are not started on it; running Pods keep running. Precondition: the VM CPU was expanded and `Capacity` shows the old value. One node at a time, off-peak. If kubelet does not start, read `journalctl -u kubelet` on the node before doing anything else.

   ```bash
   # on the node
   systemctl restart kubelet
   systemctl is-active kubelet
   # from a client
   kubectl describe node <node> | grep -A 5 Capacity
   ```

4. To keep agents on dedicated nodes on purpose, configure it on the build node of the Jenkins instance instead of editing the Jenkins configuration directly: label the target nodes, then in **Toolchain Management** > **Instance Management** > the Jenkins instance > **Build Nodes**, edit the build node and select that label in its **Node Selector** field. If the dedicated nodes are tainted, the agent Pod also needs a matching toleration, otherwise the event shows `had untolerated taint`. Size those nodes so their free requests cover the agents that can start at the same time.

5. Run the job again. The agent Pod reaches `Running` and the job leaves `Waiting for next available executor`.

### Cause 3: no agent Pod is created because the build node image cannot be pulled

1. While the job waits, confirm that no agent Pod exists and read the plugin and Jenkins logs:

   ```bash
   kubectl get pods -A | grep <pipeline-name>
   kubectl get pods -A | grep katanomi-plugin
   kubectl -n <katanomi-namespace> logs <katanomi-plugin-pod> --tail=100
   kubectl -n <jenkins-namespace> logs deploy/<jenkins-deployment> --tail=200 | grep -Ei 'agent|pod|template|error'
   ```

2. Check the image reference of the custom build node and make that image pullable by the cluster without extra credentials, for example by pushing it to a public repository of the platform registry. If the image has to stay in a private project, give the agent Pod pull access to it.

3. Run the job again. An agent Pod appears and the build starts.

### Cause 4: the pipeline selects a build node label that does not exist on the Jenkins instance

1. Read the build node label in the pipeline's global configuration (or the `agent { label '<label>' }` line of the Jenkinsfile).
2. Open **Toolchain Management** > **Instance Management** > the Jenkins instance > **Build Nodes** and compare the label with the **Platform Default** and **Custom** build nodes listed there.
3. If the label is not in the list, change the pipeline to a build node that exists, or add a custom build node with that label (see [Jenkins custom build node is missing from the pipeline selector or does not take effect on ACP](Jenkins_custom_build_node_is_missing_from_the_pipeline_selector_or_does_not_take_effect_on_ACP.md)).
4. Run the pipeline again. An agent Pod with the selected build node is created and the run leaves the queue.

### Cause 5: hung, leftover, or abnormal agent Pods block the queue

1. List agent Pods that are unhealthy or much older than any running build:

   ```bash
   kubectl get pods -n <agent-namespace> --sort-by=.metadata.creationTimestamp -o wide
   kubectl get pods -n <agent-namespace> --field-selector=status.phase!=Running,status.phase!=Succeeded
   ```

   Match each old Pod to a build. A Pod whose pipeline no longer exists, or whose build has finished or been terminated, is a leftover.

2. Delete the leftovers.

   > **Warning:** Deleting an agent Pod stops whatever runs in it; a build that is really still running fails. Precondition: the queue is backed up or pipelines time out, and you confirmed in Jenkins that the Pod's build is finished, terminated, or belongs to a pipeline that no longer exists. Rollback: none; run the job again.

   ```bash
   kubectl -n <agent-namespace> delete pod <leftover-agent-pod>
   kubectl -n <agent-namespace> delete pod --field-selector=status.phase=Failed
   ```

   The second command removes every `Failed` Pod in the namespace; run it only when the namespace holds Jenkins agents and nothing else.

3. When the node reports zombie processes, find them and their parent:

   ```bash
   # on the node
   ps -A -ostat,ppid,pid,cmd | grep -e '^[Zz]'
   ```

   A zombie cannot be killed itself; it disappears when its parent reaps it or exits. Send `kill -HUP` to the parent shown in the `PPID` column, or, when the parent is inside a leftover agent Pod whose build was terminated, delete that agent Pod as above. Make long-running steps in the Jenkinsfile handle termination cleanly so that a Terminate does not leave children behind.

4. Run a pipeline and watch the next runs. New agent Pods start and the queue drains.

### Cause 6: a host security agent prevents the agent container from starting

1. Confirm the start failure on the node that should run the agent:

   ```bash
   crictl ps -a | grep -Ei 'jnlp|<agent-name>'
   crictl inspect <container-id> | grep -Ei 'state|exitCode|reason|message|startedAt'
   ```

   `StartError`, exit code `128`, `failed to create shim task: context deadline exceeded`, and a `startedAt` in 1970 match this cause.

2. Test with the security agent disabled on one node.

   > **Warning:** Disabling a host security or scanning agent removes that protection from the node. Precondition: the agent container fails to start on that node, and the node owner's security team approves the test. Disable it on one node first. Rollback: re-enable the security component; if agents then fail again, ask the security vendor for an exclusion for the container runtime and agent processes instead of leaving it disabled.

3. The agent Pod starts on that node. Agree the long-term exclusion with the node's security owner.

## Diagnostic Steps

1. While the job waits, find out whether an agent Pod exists and in which state:

   ```bash
   kubectl get pods -A | grep -Ei '<pipeline-name>|jnlp'
   kubectl get events -A --field-selector reason=FailedCreate --sort-by=.lastTimestamp | grep -i quota
   kubectl get events -A --field-selector reason=FailedScheduling --sort-by=.lastTimestamp | tail -20
   ```

2. Match the result:

   | What you see | Cause |
   | --- | --- |
   | `exceeded quota` with a `requested:` / `limited:` pair | Cause 1 |
   | Agent Pod `Pending`, `Insufficient cpu` (or memory) on the only node it may use; or only `Error: ENOMEM` from a script while runs hang | Cause 2 |
   | No agent Pod, custom build node, the label exists on the instance | Cause 3 |
   | No agent Pod, no quota or scheduling event, the pipeline's build node label is not listed on the Jenkins instance | Cause 4 |
   | Many old or abnormal agent Pods, a queue backed up behind one hung build, or zombie-process alerts after a Terminate | Cause 5 |
   | Agent Pod exists, container never starts, `StartError` and `failed to create shim task: context deadline exceeded` | Cause 6 |

3. If the run has no execution record at all and Manage Jenkins shows `Alauda DevOps Sync plugin is not working`, the job never reached the queue; see [Jenkins pipelines hang or show Plugin cannot get mapped Jenkins resource by name or context canceled on ACP](Jenkins_pipelines_hang_or_show_Plugin_cannot_get_mapped_Jenkins_resource_by_name_or_context_canceled_on_ACP.md).
