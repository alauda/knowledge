---
kind:
  - Troubleshooting
products:
  - Alauda DevOps
ProductsVersion:
  - "3.16"
  - "4.0"
  - "4.3"
---

# Jenkins custom build node is missing from the pipeline selector or does not take effect on ACP

## Issue

A custom build node (a custom agent image) of the toolchain Jenkins does not show up or does not work where the pipeline needs it:

- The project needs a Node.js version (for example 15 or 16) that is not among the built-in build nodes. The **Build Node** **Label** dropdown of **Pipeline Global Configuration** lists only entries such as `node`, `node-stretch`, `nodejs`, `nodejs-10`, `nodejs-12`, `nodejs-14`, `nodejs-20`, and `nodejs-latest`.
- An image pushed to the platform registry is not in the **Environment Version** dropdown of the build node, which offers only entries such as `Latest ( NodeJS 24 )`.
- A custom build node (for example `nodejs-16`) is configured exactly like a working one (`nodejs-14`), but it is not an option in the **Build Node** **Label** dropdown, even after restarting `jenkins`, `devops-apiserver`, and `devops-controller`.
- After an upgrade from 3.16 to 4.0, administrators cannot find the Jenkins instance or its build node page to configure the Node.js or JDK base images.
- A pipeline that uses a custom template fails on a custom build node, for example a Java image with npm added.

The build node configuration lives on the Jenkins instance: **Toolchain Management** > **Instance Management** > the Jenkins instance > **Build Nodes**. The tab lists the **Platform Default** nodes (for example `base`, `base2`, `java`, `java8`, `java21`, `golang1.24`, `nodejs20`, `nodejs24`, `python3.7`) above the **Custom** nodes.

## Root Cause

### Cause 1: the required version is not one of the built-in build images

The platform ships a fixed set of built-in build nodes, so only a few Node.js major versions are available by default. This is not a defect: the toolchain Jenkins supports custom build nodes, and any other version is added as a custom build node with its own image. The same applies to any other toolchain, for example a second Java 8 build node that uses a different Nexus address.

### Cause 2: a pushed image does not appear in the build image list

Images pushed to the registry do not appear in the **Environment Version** dropdown automatically. The dropdown is not the only way to set the image: the field accepts a full image address typed in by hand.

### Cause 3: the Jenkins Service Name of the sync plugin does not match the toolchain integration name

In the Jenkins system configuration (**Manage Jenkins** > **System**, section **Alauda DevOps Sync**), "sync Alauda DevOps Pipelines with Jenkins" is enabled, but the **Jenkins Service Name** field does not match the name shown on the Jenkins toolchain integration card. Build nodes of that Jenkins are then not synced to the platform, so a new custom build node never appears in the pipeline selector. This affects some older Jenkins instances after a platform upgrade. Restarting `jenkins`, `devops-apiserver`, and `devops-controller` does not change it, which also rules out a slow configuration sync. Setting the field to the integration name makes the option appear.

### Cause 4: since 4.0 the build node page is under Instance Management on the cluster that runs Jenkins

In 4.0 the entry point for a Jenkins instance's build nodes moved to **Instance Management**. The instance is listed only after switching to the cluster where it runs, which is often a business cluster rather than the cluster selected first. Nothing is broken.

### Cause 5: the template runs its stages in a container name that the custom build node does not define

A custom pipeline template runs its steps inside a named container, for example a build function that wraps every step in `container('<template-container-name>')` (`cd` into the module, `mvn clean initialize ...`, `ant`, `mvn install -Dmaven.test.skip=true ...`). When the custom build node defines its container under a different name, the stages have no container of that name to run in and the pipeline fails. The image is not the problem; the container name is. A Node.js stage likewise looks for a container named `nodejs`.

## Resolution

### Cause 1: the required version is not one of the built-in build images

1. Get an image with the version the code needs (pull it from Docker Hub or build your own), retag it to the platform registry under the `devops` path, and push it:

   ```bash
   docker pull node:16
   docker tag node:16 <platform-registry>/devops/nodejs:16
   docker push <platform-registry>/devops/nodejs:16
   ```

2. Open **Toolchain Management** > **Instance Management**, select the cluster, open the Jenkins instance, and on its **Build Nodes** tab choose **Add Build Node** in the **Custom** section. Fill in the form:

   | Field | Required | Value |
   | --- | --- | --- |
   | **Name** | Yes | for example `nodejs-16` |
   | **Container** > **Container Name** and **Image Address** | Yes | the container name the pipelines expect (`nodejs` for Node.js stages), and the pushed image address |
   | **Resource Requests** | Yes | CPU and memory |
   | **Resource Limits** | Yes | CPU and memory |
   | **Labels**, **Secrets**, **Node Selector**, **Build Cache**, **Environment Variables** | No | as the project needs |

3. Save the build node and select it in **Pipeline Global Configuration**. When replacing an existing build node (for example a Java 8 node that moves to a new Nexus), keep the old node until the new one has been tested, then switch the pipelines over.

### Cause 2: a pushed image does not appear in the build image list

1. Confirm that the image is in the registry and has the expected version:

   ```bash
   docker pull <platform-registry>/devops/nodejs:16
   docker run --rm <platform-registry>/devops/nodejs:16 node --version
   ```

2. Type the full image address (for example `<platform-registry>/devops/nodejs:16`) into the **Environment Version** field of the custom build node instead of selecting it, and save.

3. If the build node is saved but the pipeline dropdown still does not show it, continue with Cause 3.

### Cause 3: the Jenkins Service Name of the sync plugin does not match the toolchain integration name

1. Read the name on the Jenkins toolchain integration card in the platform (`<integration-name>`, often of the form `<name>-<suffix>` or `<name>`).
2. Open Jenkins, go to **Manage Jenkins** > **System**, find the **Alauda DevOps Sync** section, and confirm that "sync Alauda DevOps Pipelines with Jenkins" is enabled.
3. If **Jenkins Service Name** differs from `<integration-name>`, set it to `<integration-name>` and save.

   > **Warning:** This field ties Jenkins to the DevOps integration that every project and pipeline bound to it uses; a wrong value breaks pipeline sync for all of them. Precondition: the two names really differ. Record the current value and do this in a quiet period. Rollback: set the field back to the recorded value and save.

4. Reload **Pipeline Global Configuration**. The custom build node (for example `nodejs-16`) is listed in the **Build Node** **Label** dropdown.

If the names already match, this cause does not apply; collect the build node definition, the DevOps component Pod events, and the pipeline page state for further analysis.

### Cause 4: since 4.0 the build node page is under Instance Management on the cluster that runs Jenkins

1. Open **Instance Management**.
2. Switch to the cluster that runs the Jenkins instance. If the instance is not listed, switch to the next cluster.
3. Select the Jenkins instance and open its **Build Nodes** tab. All build nodes of that Jenkins, including the Node.js and JDK base images, are configured there.

### Cause 5: the template runs its stages in a container name that the custom build node does not define

1. Compare the container names the template uses with the container names of the build node:

   ```bash
   grep -n "container('" Jenkinsfile
   kubectl get pod -n <jenkins-agent-namespace> <agent-pod> -o jsonpath='{.spec.containers[*].name}{"\n"}'
   ```

2. Rename the container on the custom build node to the name the template uses (`<template-container-name>`). The image, resources, and build caches can stay as they are.

   > **Warning:** Renaming the build node container affects every pipeline that runs on this build node; a template that used the old name stops finding it. Precondition: you listed the templates that use this build node and the container name each references. Rollback: set the container name back and save the build node.

3. Run the pipeline again. Its stages start inside the named container.

## Diagnostic Steps

1. Check the DevOps components and the Jenkins Pod, and when they last restarted:

   ```bash
   kubectl get pods -A | grep -E 'devops-apiserver|devops-controller|jenkins'
   ```

2. Compare the custom build node that is missing with one that does appear (for example `nodejs-14`). The same container name, image path, and label pattern, but a missing option, points away from the build node itself and toward Cause 3.

3. Match the result:

   | What you see | Cause |
   | --- | --- |
   | The needed version is not among the built-in build nodes | Cause 1 |
   | The image pulls and prints the right version, but is not in the **Environment Version** list | Cause 2 |
   | A saved custom build node never appears in the selector, restarts do not help, and **Jenkins Service Name** differs from the integration card name | Cause 3 |
   | 4.0 or later, and the instance shows up after switching clusters in **Instance Management** | Cause 4 |
   | A template container name is missing from the build node's **Container Name** or from the agent Pod's container list | Cause 5 |

4. A pipeline that selects a build node label which does not exist on the instance stays queued instead of failing; see Cause 4 in [Jenkins job waits for the next available executor, stays queued, or hangs before the agent Pod runs on ACP](Jenkins_job_waits_for_the_next_available_executor_stays_queued_or_hangs_before_the_agent_Pod_runs_on_ACP.md).
