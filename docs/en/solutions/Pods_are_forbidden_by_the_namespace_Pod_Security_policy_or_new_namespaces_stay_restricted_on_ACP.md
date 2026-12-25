---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.0"
  - "4.0.2"
  - "4.2"
  - "4.2.1"
  - "4.2.2"
  - "4.3"
  - "4.3.2"
---

# Pods are forbidden by the namespace Pod Security policy, or new namespaces stay restricted on ACP

## Issue

A Deployment instance is created but its Pods are not, or a workload that runs on Docker fails on the platform with no application log. The ReplicaSet condition `ReplicaFailure` is `True` with reason `FailedCreate`, and its events repeat:

```text
Warning  FailedCreate  replicaset-controller  Error creating: pods "<pod>" is forbidden: violates PodSecurity "restricted:latest": allowPrivilegeEscalation != false (container "<container>" must set securityContext.allowPrivilegeEscalation=false), unrestricted capabilities (container "<container>" must set securityContext.capabilities.drop=["ALL"]), runAsNonRoot != true (pod or container "<container>" must set securityContext.runAsNonRoot=true), seccompProfile (pod or container "<container>" must set securityContext.seccompProfile.type to "RuntimeDefault" or "Localhost")
```

Other forms of the same problem:

- `violates PodSecurity "baseline:latest": hostPath volumes (volumes "<volume-1>", "<volume-2>")`, often reported as a "mount error" after applying a YAML.
- The container page accepts a YAML and shows no explanation when the Pod is rejected.
- After an upgrade (for example from 4.0.2 to 4.3.2), Deployment YAML that applied before is rejected, and the HPA of the workload reports `FailedGetResourceMetric ... no metrics returned from resource metrics API` because it has no Pods.
- New namespaces always come up `restricted`, and the request is to make `privileged` the default; or, after an upgrade, new namespaces carry three extra labels and service mesh applications in them fail to start.
- The question is how to control who can run privileged containers.

For the meaning of the modes and levels, exempting one ServiceAccount, and namespace-level defaults, see [Namespace Pod Security modes, levels, ServiceAccount exemptions, and namespace defaults the console does not set on ACP](Namespace_Pod_Security_modes_levels_ServiceAccount_exemptions_and_namespace_defaults_the_console_does_not_set_on_ACP.md).

## Root Cause

### Cause 1: the namespace enforces `restricted` and the workload does not meet it

The namespace Pod Security Admission policy (the console calls it the container group security policy) is stored as the namespace labels `pod-security.kubernetes.io/enforce`, `audit`, and `warn`. With `Enforce` set to `Restricted`, kube-apiserver rejects every Pod that does not set `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `runAsNonRoot: true`, and `seccompProfile.type: RuntimeDefault` (or `Localhost`), or that uses `hostPath`. Pod Security Admission only validates; it does not add these fields to the workload, so each workload in a `restricted` namespace has to set them itself. The message lists only the checks the Pod fails, so `restricted volume types` appears only when the Pod mounts `hostPath`.

Because the rejection happens at Pod creation, it is reported on the ReplicaSet or StatefulSet, not on a Pod, and the container page may show no extra prompt. The policy is defined on the namespace, not on the Deployment. Namespaces created through the platform default to `restricted`, so privileged mode, root, host paths, and host network are rejected there. This is the policy, not a missing RBAC role: `kubectl auth can-i create pods` answers `yes` for the same user.

### Cause 2: the namespace enforces `baseline` and the Pod mounts `hostPath`

`baseline` forbids `hostPath` volumes, so Pods that mount them are rejected at creation with `violates PodSecurity "baseline:latest": hostPath volumes`. The application seems to be created and never runs, and writes no log. The same image runs under Docker, which does not apply a namespace policy. The same `baseline` rejection can keep platform-deployed components (for example Harbor components at `0/1` with no Pod) from starting.

### Cause 3: the platform default for a new namespace is `restricted`, and that default is not a setting

Namespace creation defaults to `restricted` on purpose, so that a new namespace does not receive elevated permissions at creation. There is no switch, in the console or at a lower level, that makes `privileged` the default for every future namespace. The kube-apiserver `PodSecurityConfiguration` defaults apply only to a namespace that has no `pod-security.kubernetes.io/*` labels; namespace labels always take precedence.

After an upgrade, project-view namespace creation requires the container group security policy fields and defaults `Enforce`, `Audit`, and `Warn` to `Restricted`, which writes the three labels; workloads that need more, such as service mesh application Pods, then fail to start. These fields are controlled by the feature gate `pod-security-standard` (Alpha, added in v4.0). The same namespace policy is the control over who can run privileged containers: it blocks them unless the namespace policy is raised.

## Resolution

### Cause 1: the namespace enforces `restricted` and the workload does not meet it

1. Read the current labels and the rejection:

   ```bash
   kubectl get namespace <namespace> -o yaml | grep pod-security.kubernetes.io
   kubectl get rs -n <namespace>
   kubectl describe rs <replicaset> -n <namespace> | grep -A3 FailedCreate
   ```

2. Preferred: make the workload compliant. Add the required settings to the Pod template of every workload in the namespace; the image must be able to run as a non-root user.

   ```yaml
   spec:
     template:
       spec:
         securityContext:
           runAsNonRoot: true
           seccompProfile:
             type: RuntimeDefault
         containers:
           - name: <container>
             securityContext:
               allowPrivilegeEscalation: false
               capabilities:
                 drop: ["ALL"]
   ```

   Do not mount `hostPath`. If the image can only run as root, `runAsNonRoot: true` makes the container fail with `container has runAsNonRoot and image will run as root`; that workload needs a lower namespace level instead (step 3). After the change, the ReplicaSet creates the Pods.

3. Alternative: lower the namespace policy. In the console: **Project** > **Namespaces** > the namespace > **Operations** > **Update Pod Security Policy**, and set the `Enforce` standard to `Baseline` (enough when the Pod uses no host namespaces, `hostPath`, or privileged mode) or `Privileged` (when it does). The dialog recommends restricted mode for security. From the CLI:

   > **Warning:** A lower level admits Pods with weaker isolation for every workload in `<namespace>`; `privileged` admits `hostPath`, privileged containers, and host network. Precondition: the event contains `violates PodSecurity "restricted:latest"` and the workload cannot be changed to meet it. Save the current labels first. Rollback: set the three labels back to the saved values and restart the workload so that it is evaluated again.

   ```bash
   kubectl label namespace <namespace> \
     pod-security.kubernetes.io/enforce=baseline \
     pod-security.kubernetes.io/audit=baseline \
     pod-security.kubernetes.io/warn=baseline \
     --overwrite
   ```

   Use `privileged` instead of `baseline` when the workload needs host features.

4. The controller retries Pod creation by itself with exponential backoff, so the next retry can be minutes away. To retry immediately, restart the owner:

   ```bash
   kubectl rollout restart deployment/<deployment> -n <namespace>
   kubectl get events -n <namespace> --sort-by='.lastTimestamp' | grep -i PodSecurity
   ```

   A bare Pod is not recreated by its controller; recreate it from its YAML.

### Cause 2: the namespace enforces `baseline` and the Pod mounts `hostPath`

1. Confirm the standard and the volume:

   ```bash
   kubectl get namespace <namespace> --show-labels
   kubectl get deploy <deployment> -n <namespace> -o yaml | grep -n hostPath
   ```

2. If a PersistentVolumeClaim can replace the host path, add it at Pod level and mount it in the container. A `persistentVolumeClaim` volume is allowed by `baseline` and `restricted`. In the console form, add it under the Pod's **Storage Volumes** and then select it in the container's **Volume Mounts**; adding the volume without the mount does not expose it in the container.

   ```yaml
   spec:
     template:
       spec:
         volumes:
           - name: <volume-name>
             persistentVolumeClaim:
               claimName: <pvc-name>
         containers:
           - name: <container>
             volumeMounts:
               - name: <volume-name>
                 mountPath: <mount-path>
   ```

3. If the application must keep `hostPath`, set the namespace to `Privileged` for `Enforce`, `Audit`, and `Warn` (console: **Update Pod Security Policy**).

   > **Warning:** `privileged` allows `hostPath` and other privileged settings for every Pod in the namespace. Precondition: the events show `violates PodSecurity "baseline:latest": hostPath volumes`. Rollback: restore the previous `pod-security.kubernetes.io/*` values.

   ```bash
   kubectl label namespace <namespace> \
     pod-security.kubernetes.io/enforce=privileged \
     pod-security.kubernetes.io/audit=privileged \
     pod-security.kubernetes.io/warn=privileged \
     --overwrite
   kubectl rollout restart deployment/<deployment> -n <namespace>
   ```

### Cause 3: the platform default for a new namespace is `restricted`, and that default is not a setting

1. Set the level on each namespace that needs it: create the namespace, import it into the project if it is not listed there, and use **Update Pod Security Policy** or the label command of Cause 1. On a project-view create that shows the three policy fields, pick the level during creation. If the level the workload needs is unknown, `privileged` on all three does not block Pod creation.

2. To stop project-view creation from requiring the policy fields, disable the feature gate `pod-security-standard` on `/console-platform/feature-gate`. With the gate disabled, the creation form shows the three fields empty and a namespace can be created without them. To locate the object on the `global` cluster:

   ```bash
   kubectl get alaudafeaturegates.alauda.io -A | grep pod-security-standard
   ```

   > **Warning:** With the gate disabled, namespaces created afterwards in the project view do not get the Pod Security labels from the create dialog and fall back to the cluster's Pod Security Admission defaults. Namespaces already labeled keep their labels. Precondition: the requirement is to stop applying the `restricted` default at creation. Rollback: enable `pod-security-standard` again on the same page.

3. To keep developers from running privileged containers, leave the default in place and raise the policy only on the namespaces that must run them.

## Diagnostic Steps

```bash
kubectl get namespace <namespace> -o yaml | grep pod-security.kubernetes.io
kubectl get events -n <namespace> --sort-by='.lastTimestamp' | grep -i -e forbidden -e PodSecurity -e hostPath
kubectl get deploy <deployment> -n <namespace> -o yaml | grep -n -e hostPath -e hostNetwork -e privileged -e allowPrivilegeEscalation
kubectl auth can-i create pods -n <namespace> --as=<user>
```

| What you see | Cause |
| --- | --- |
| `violates PodSecurity "restricted:latest"` on the ReplicaSet | Cause 1 |
| `violates PodSecurity "baseline:latest": hostPath volumes`, or standard `baseline`, a `hostPath` volume, and no Pod logs | Cause 2 |
| New namespaces are `restricted`, three labels appeared after an upgrade, or the request is to change the default | Cause 3 |
| `auth can-i create pods` is `yes` while the event says `violates PodSecurity` | Not RBAC; Cause 1 or 2 |

The level after `violates PodSecurity` (`baseline:latest` or `restricted:latest`) and the list that follows tell you which cause applies and which fields fail. Pipeline task Pods rejected by Pod Security admission are covered in [Tekton pipeline Pod rejected by Pod Security admission because of the katanomi-setting-init init container](Tekton_pipeline_Pod_rejected_by_Pod_Security_admission_because_of_the_katanomi-setting-init_init_container.md).
