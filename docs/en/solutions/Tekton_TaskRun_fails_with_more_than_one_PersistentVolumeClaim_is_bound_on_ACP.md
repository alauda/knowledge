---
kind:
  - Troubleshooting
products:
  - Alauda DevOps
ProductsVersion: []
---

# Tekton TaskRun fails with more than one PersistentVolumeClaim is bound, and coschedule does not sync, on ACP

## Issue

A pipeline build in Alauda DevOps Pipelines fails, and the build task binds two PersistentVolumeClaim workspaces, for example a `source` workspace and a `cache` workspace for a Maven build. The failure reports:

```text
2 errors occurred:
* more than one PersistentVolumeClaim is bound
* Operation cannot be fulfilled on taskruns.tekton.dev "<taskrun-name>": the object has been modified; please apply your changes to the latest version and try again
```

The TaskRun keeps reporting `more than one PersistentVolumeClaim is bound`. Setting `spec.pipeline.coschedule` to `disabled` on `TektonConfig config` does not help: the `feature-flags` ConfigMap in `tekton-pipelines` still shows `coschedule` as `workspaces`, and the same validation failure continues.

The second error, `the object has been modified; please apply your changes to the latest version and try again`, is a concurrent update conflict on the TaskRun object. It is not a storage failure and is cleared by running the pipeline again.

## Root Cause

### Cause 1: A TaskRun binds more than one PVC workspace while the Affinity Assistant is enabled

The TaskRun's `spec.workspaces` contains two PVC-backed workspaces with different claims, for example:

```text
source  pvc-<id>
cache   <cache-claim>
```

When `spec.pipeline.coschedule` is not `disabled`, Tekton co-locates tasks that share a workspace PVC. With the Affinity Assistant enabled (the default `disable-affinity-assistant: false`), a TaskRun that binds more than one PersistentVolumeClaim workspace is rejected with `more than one PersistentVolumeClaim is bound`.

### Cause 2: coschedule disabled does not reach feature-flags because disable-affinity-assistant is false

Patching `TektonConfig config` to set `spec.pipeline.coschedule: disabled` leaves `feature-flags` in `tekton-pipelines` at `coschedule: workspaces`. The `tekton-operator` cannot apply the change: the Tekton Pipelines admission webhook rejects the combination of `coschedule: disabled` with the default `disable-affinity-assistant: false`, and its log reports:

```text
Main Reconciliation failed: TektonPipeline/main: installer set not ready, wait:
Revalidating tekton pipelines: validation failed: admission webhook
"config.webhook.pipeline.tekton.dev" denied the request:
coschedule value disabled is incompatible with existing install state 'false'
```

The setting never reaches the controller, so the TaskRun still fails as in Cause 1. Setting `spec.pipeline.disable-affinity-assistant: true` together with `spec.pipeline.coschedule: disabled` makes the combination valid; the operator then syncs both values into `feature-flags` and the pipeline runs.

## Resolution

### Cause 1: A TaskRun binds more than one PVC workspace while the Affinity Assistant is enabled

1. Confirm the TaskRun binds two PVC workspaces:

   ```bash
   kubectl get taskrun -n <namespace> <taskrun-name> \
     -o jsonpath='{range .spec.workspaces[*]}{.name}{"\t"}{.persistentVolumeClaim.claimName}{"\n"}{end}'
   ```

   Two different `claimName` values confirm this cause. Do not delete those PVCs for this error.

2. Read the current pipeline settings and back them up:

   ```bash
   kubectl get tektonconfig config \
     -o jsonpath='coschedule={.spec.pipeline.coschedule}{"\n"}disable-affinity-assistant={.spec.pipeline.disable-affinity-assistant}{"\n"}'
   ```

3. Set both values on `TektonConfig config`:

   > **Warning:** Setting `coschedule: disabled` stops Tekton from forcing tasks that share a workspace PVC onto one node. A ReadWriteOnce claim already bound to one node will not mount on a task that lands on another node. Precondition: the TaskRun confirms two different PVC workspaces with `more than one PersistentVolumeClaim is bound`. Rollback: patch both fields back to the values printed in step 2.

   ```bash
   kubectl patch tektonconfig config --type=merge \
     -p '{"spec":{"pipeline":{"coschedule":"disabled","disable-affinity-assistant":true}}}'
   ```

4. Confirm the controller's ConfigMap received the values. Do not edit this ConfigMap by hand:

   ```bash
   kubectl get cm -n tekton-pipelines feature-flags \
     -o jsonpath='coschedule={.data.coschedule}{"\n"}disable-affinity-assistant={.data.disable-affinity-assistant}{"\n"}'
   ```

   The expected output is `coschedule=disabled` and `disable-affinity-assistant=true`.

5. Run the pipeline again. If the controller still reads `coschedule: workspaces`, go to Cause 2.

### Cause 2: coschedule disabled does not reach feature-flags because disable-affinity-assistant is false

1. Read the `TektonConfig` values and the ConfigMap the controller actually reads:

   ```bash
   kubectl get tektonconfig config \
     -o jsonpath='coschedule={.spec.pipeline.coschedule}{"\n"}disable-affinity-assistant={.spec.pipeline.disable-affinity-assistant}{"\n"}'
   kubectl get cm -n tekton-pipelines feature-flags -o jsonpath='{.data.coschedule}{"\n"}{.data.disable-affinity-assistant}{"\n"}'
   ```

   `coschedule=disabled` on the `TektonConfig` with `workspaces` in `feature-flags`, and an empty or `false` `disable-affinity-assistant`, matches this cause.

2. Read the `tekton-operator` log and confirm the webhook rejection:

   ```bash
   kubectl get deploy -n tekton-operator
   kubectl logs -n tekton-operator -l name=tekton-operator --tail=200 | grep -iE 'coschedule|Revalidating'
   ```

3. Add `disable-affinity-assistant: true` together with `coschedule: disabled`:

   > **Warning:** Same impact and precondition as Cause 1 step 3. Rollback: patch `spec.pipeline.coschedule` and `spec.pipeline.disable-affinity-assistant` back to the values saved before the change.

   ```bash
   kubectl patch tektonconfig config --type=merge \
     -p '{"spec":{"pipeline":{"coschedule":"disabled","disable-affinity-assistant":true}}}'
   ```

4. Confirm `feature-flags` shows `coschedule: disabled` and `disable-affinity-assistant: true`, then run the pipeline again. Do not retry the already failed TaskRun; submit a new run.

## Diagnostic Steps

1. Check what the failed TaskRun binds and what the pipeline settings are:

   ```bash
   kubectl get taskrun -n <namespace> <taskrun-name> \
     -o jsonpath='{range .spec.workspaces[*]}{.name}{"\t"}{.persistentVolumeClaim.claimName}{"\n"}{end}'
   kubectl get tektonconfig config \
     -o jsonpath='coschedule={.spec.pipeline.coschedule}{"\n"}disable-affinity-assistant={.spec.pipeline.disable-affinity-assistant}{"\n"}'
   kubectl get cm -n tekton-pipelines feature-flags \
     -o jsonpath='coschedule={.data.coschedule}{"\n"}disable-affinity-assistant={.data.disable-affinity-assistant}{"\n"}'
   ```

2. Tell the two causes apart:

   | What you see | Cause |
   | --- | --- |
   | `.spec.workspaces` lists two different `claimName` values, and `feature-flags` has `coschedule: workspaces` | Cause 1 |
   | `TektonConfig` has `coschedule: disabled` but `feature-flags` still has `coschedule: workspaces`, and the `tekton-operator` log shows the webhook rejecting `coschedule value disabled is incompatible` | Cause 2 |
   | `TektonConfig` and `feature-flags` both show `coschedule: disabled` and `disable-affinity-assistant: true`, but the pipeline still fails | A different failure; read the new TaskRun condition message |

## Related articles

- [Pipeline task Pod does not start: connector-csi OOMKilled, controller image pull, Connector placeholder, or PodSecurity](Pipeline_task_Pod_does_not_start_connector-csi_OOMKilled_controller_image_pull_Connector_placeholder_or_PodSecurity.md)
- [TektonConfig stuck Not Ready after Tekton operator upgrade on ACP](TektonConfig_stuck_Not_Ready_after_Tekton_operator_upgrade_on_ACP.md)
