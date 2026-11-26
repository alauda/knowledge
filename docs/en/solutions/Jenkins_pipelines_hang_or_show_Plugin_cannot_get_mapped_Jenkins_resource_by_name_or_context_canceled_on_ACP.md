---
kind:
  - Troubleshooting
products:
  - Alauda DevOps
ProductsVersion:
  - "3.18"
  - "4.3"
---

# Jenkins pipelines hang or show Plugin cannot get mapped Jenkins resource by name or context canceled on ACP

## Issue

Jenkins pipelines do not run: clicking execute produces no execution record, or runs get stuck and never finish. **Manage Jenkins** shows a warning such as:

```text
Alauda DevOps Sync plugin is not working, cannot sync resource to Jenkins now. reason: [ResourceControllerManager] Plugin cannot get mapped Jenkins resource by name <name> in devops-apiserver, reason , body {"kind":"Status","apiVersion":"v1","metadata":{},"status":"Failure","message":"jenkinses.devops.alauda.io \"<name>\" not found","reason":"NotFound","details":{"name":"<name>","group":"devops.alauda.io","kind":"jenkinses"},"code":404}
```

Or, after a platform upgrade (for example from 3.14 to 3.18), the Jenkins instance in the platform shows a yellow exclamation mark next to its name with the message `context canceled`.

The platform keeps a Jenkins resource (`jenkinses.devops.alauda.io`) in devops-apiserver for every integrated Jenkins; its name is the name of the Jenkins integration card in the toolchain. The Alauda DevOps Sync plugin inside Jenkins looks that resource up by the name configured as its **Jenkins Service Name** to sync pipelines and runs. `devops-controller` runs in `cpaas-system` on the global cluster and maintains the instance status that the platform shows.

## Root Cause

### Cause 1: the Jenkins Service Name of the sync plugin does not match the toolchain integration name

The sync plugin asks devops-apiserver for a `jenkinses.devops.alauda.io` resource named after its configured **Jenkins Service Name** (the `jenkinsService` key under `unclassified.alaudaSync` in the Jenkins configuration). When that value differs from the name of the Jenkins integration card, the lookup returns `404 NotFound`, the sync manager never starts, and pipelines cannot be synced or executed.

This happens when the value carries the instance name with its generated suffix (for example `<name>-<suffix>`) while the integration is named `<name>`, which affects some older Jenkins instances after a platform upgrade. It also happens when an instance was redeployed under a different name than the integration it serves.

### Cause 2: `context canceled` after an upgrade because `devops-controller` carries a site-specific customization

After the upgrade, the Jenkins instance reports `context canceled`. `devops-controller` contained a component that had been developed separately and added to the product's controller Deployment. With that customization in place the instance status fails after the upgrade. Removing the added component from `devops-controller` returns the Jenkins instance to normal.

## Resolution

### Cause 1: the Jenkins Service Name of the sync plugin does not match the toolchain integration name

1. Compare the three names: the name in the warning, the integration names the platform has, and the name on the Jenkins integration card in **Toolchain**.

   ```bash
   # on the global cluster
   kubectl get jenkinses.devops.alauda.io -A
   # on the cluster that runs Jenkins
   kubectl get pods -A | grep -i jenkins
   ```

   If `kubectl get jenkinses.devops.alauda.io` reports that the resource type does not exist, run it on the global cluster. A name in the warning that is not in that list, while an integration with another name exists, is this cause.

2. Set the plugin's **Jenkins Service Name** to the integration name. Do not delete the Jenkins instance or its PVC for this.

   - In Jenkins: **Manage Jenkins** > **System**, section **Alauda DevOps Sync**, field **Jenkins Service Name**. Keep "sync Alauda DevOps Pipelines with Jenkins" enabled.
   - Where the instance is configured from its configuration ConfigMap (`data.jenkins.yaml`), change the same value there so that it is not reverted:

     ```yaml
     unclassified:
       alaudaSync:
         enabled: true
         jenkinsService: <integration-name>
     ```

   > **Warning:** This value ties Jenkins to the DevOps integration that every project and pipeline bound to it uses; a wrong value stops sync for all of them. Precondition: the warning names a resource that does not exist, and the integration card shows a different name. Record the current value first. Rollback: set the recorded value again and save.

   ```bash
   kubectl -n <jenkins-namespace> get cm | grep -i jenkins
   kubectl -n <jenkins-namespace> get cm <jenkins-config-cm> -o yaml > /tmp/jenkins-config-cm.yaml
   kubectl -n <jenkins-namespace> get cm <jenkins-config-cm> -o yaml | grep -n -A3 alaudaSync
   ```

3. Reload **Manage Jenkins** and click execute on the pipeline again. The sync warning is gone and the run gets an execution record.

4. When the integration really has to keep a different name from the instance and changing the field is not possible, the instance can instead be redeployed under the integration name on its original PVC.

   > **Warning:** Deleting the Jenkins instance stops Jenkins and every running build until the new instance is Ready; jobs and history survive only on the PVC. Precondition: you know the PVC that holds the current Jenkins home, it is not deleted together with the instance (check its `ownerReferences` and the reclaim policy of the bound PV), and its data is backed up. Rollback: deploy the instance again with its previous name and the same PVC.

   ```bash
   kubectl get pvc -n <jenkins-namespace>
   kubectl get pvc -n <jenkins-namespace> <jenkins-pvc> -o jsonpath='{.metadata.ownerReferences}{"\n"}{.spec.volumeName}{"\n"}'
   kubectl get pv <pv-name> -o jsonpath='{.spec.persistentVolumeReclaimPolicy}{"\n"}'
   ```

   Delete the instance from the console where it was deployed, deploy a new Jenkins instance whose name equals the integration name, and select the original PVC as its storage.

### Cause 2: `context canceled` after an upgrade because `devops-controller` carries a site-specific customization

1. Export `devops-controller` and look for anything the product release does not ship: extra containers, init containers, volumes, environment variables, or arguments. Compare with the same Deployment on an environment of the same version without customizations, if one is available.

   ```bash
   kubectl -n cpaas-system get deploy devops-controller -o yaml > /tmp/devops-controller.yaml
   kubectl -n cpaas-system get deploy devops-controller -o jsonpath='{range .spec.template.spec.containers[*]}{.name}{" "}{.image}{"\n"}{end}'
   kubectl -n cpaas-system get deploy devops-controller -o jsonpath='{range .spec.template.spec.initContainers[*]}{.name}{" "}{.image}{"\n"}{end}'
   ```

2. Remove the added part from `devops-controller`.

   > **Warning:** Editing `devops-controller` restarts it; pipeline pages and Jenkins instance status pause until it is Ready, and the function built into the customization is gone. Precondition: the instance shows `context canceled` after the upgrade, and the owner of the added component confirms it is not part of the product. Rollback: `kubectl apply -f /tmp/devops-controller.yaml`.

   ```bash
   kubectl -n cpaas-system edit deploy devops-controller
   kubectl -n cpaas-system rollout status deploy/devops-controller
   ```

3. The Jenkins instance shows no yellow exclamation mark.

## Diagnostic Steps

1. Open **Manage Jenkins** and read any Alauda DevOps Sync plugin warning first, then look at the instance status in the platform:

   ```bash
   kubectl get jenkinses.devops.alauda.io -A
   kubectl -n cpaas-system get pods | grep devops-controller
   kubectl -n cpaas-system logs deploy/devops-controller --tail=100 | grep -i -E 'jenkins|context canceled'
   ```

2. Match the result:

   - `Plugin cannot get mapped Jenkins resource by name <name>`, and `<name>` is not a `jenkinses.devops.alauda.io` resource or differs from the integration card name: Cause 1.
   - `context canceled` on the instance after an upgrade, and `devops-controller` contains a component that the release does not ship: Cause 2.
   - The run is created but waits on `Waiting for next available executor`: see [Jenkins job waits for the next available executor, stays queued, or hangs before the agent Pod runs on ACP](Jenkins_job_waits_for_the_next_available_executor_stays_queued_or_hangs_before_the_agent_Pod_runs_on_ACP.md).
   - A custom build node is missing from the pipeline selector: the same name mismatch is Cause 3 in [Jenkins custom build node is missing from the pipeline selector or does not take effect on ACP](Jenkins_custom_build_node_is_missing_from_the_pipeline_selector_or_does_not_take_effect_on_ACP.md).
