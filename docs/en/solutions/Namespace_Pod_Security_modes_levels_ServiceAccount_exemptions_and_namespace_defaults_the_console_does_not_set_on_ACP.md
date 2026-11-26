---
kind:
  - HowTo
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.0"
  - "4.2"
  - "4.3"
---

# Namespace Pod Security modes, levels, ServiceAccount exemptions, and namespace defaults the console does not set on ACP

## Issue

The question is how the namespace security policy works, or whether a namespace-wide default can be set, rather than why a specific Pod is rejected:

- "The security standard defaults to `restricted`. How do I change the YAML so that containers still run? What do `enforce`, `audit`, and `warn` mean, and what do `restricted` and `baseline` mean? Does every service in a `restricted` namespace need these settings?"
- A backup ServiceAccount needs `hostNetwork` only, and raising the whole namespace to `privileged` is not acceptable. `kubectl get AdmissionConfiguration` returns `the server doesn't have a resource type "AdmissionConfiguration"`.
- "When a namespace is created, the default container group security policy must not allow `privileged`; it should default to `baseline` plus `runAsNonRoot=true`. Is that possible?"
- "Can the Pod update strategy be delete-before-create for a few namespaces only?"

A Pod or ReplicaSet event that already says `violates PodSecurity` is covered in [Pods are forbidden by the namespace Pod Security policy, or new namespaces stay restricted on ACP](Pods_are_forbidden_by_the_namespace_Pod_Security_policy_or_new_namespaces_stay_restricted_on_ACP.md).

## Root Cause

### Cause 1: `AdmissionConfiguration` is not a resource; a ServiceAccount is exempted in the kube-apiserver admission file

`AdmissionConfiguration` is kube-apiserver configuration, not a Kubernetes resource, so `kubectl get` cannot return it. kube-apiserver loads it from the file given by `--admission-control-config-file`, on ACP `/etc/kubernetes/admission/psa-config.yaml`. That file holds a `PodSecurityConfiguration` with cluster defaults (for example `enforce: "privileged"`, `audit: "baseline"`, `warn: "baseline"`) and `exemptions`: `usernames`, `runtimeClasses`, and `namespaces` (for example `[kube-system, cpaas-system]`).

A ServiceAccount that needs one privileged setting, such as `hostNetwork`, can be exempted without moving the namespace to `privileged`, by adding its username `system:serviceaccount:<namespace>:<serviceaccount>` under `exemptions.usernames`. Pod Security Admission then skips Pods created by that ServiceAccount, in every namespace.

### Cause 2: meaning of the modes and levels

The modes decide what happens on a violation:

- `Enforce` rejects creation or modification of a non-compliant Pod; it is intended for production environments that need strict enforcement. It applies only to Pods: a Deployment that violates the standard is accepted, and its Pods are rejected.
- `Audit` allows the Pod and records the violation in the audit log, for monitoring without blocking.
- `Warn` allows the Pod and returns a warning to the client, for test environments or a policy transition.
- `Audit` and `Warn` apply both to Pods and to their controllers, such as a Deployment.

The levels:

- `Privileged`: unrestricted, for trusted workloads such as system components; `securityContext` is not validated.
- `Baseline`: minimal restrictions that prevent known privilege escalation; it blocks `hostNetwork`, `hostPID`, privileged containers, and `hostPath` volumes.
- `Restricted`: the strictest level; on top of `Baseline` it requires `runAsNonRoot: true`, `seccompProfile.type: RuntimeDefault`, `allowPrivilegeEscalation: false`, and dropped Linux capabilities.

Pod Security Admission validates and never mutates: no namespace setting adds these fields to workloads, so in a `restricted` namespace each workload's YAML has to set them.

### Cause 3: the console cannot make new namespaces default to `baseline` plus `runAsNonRoot=true`

The platform UI has no setting that makes new namespaces default to `baseline` plus `runAsNonRoot=true`, and none that removes `privileged` from the choices; the requirement is met by editing the YAML of the resources. In Kubernetes terms it spans two objects: the level is the namespace's `pod-security.kubernetes.io/*` labels, and `runAsNonRoot` is a `securityContext` field of the Pod or container. Pod Security Admission checks `runAsNonRoot` only at `restricted`, so a `baseline` namespace admits Pods that run as root unless the workload sets `runAsNonRoot: true`.

### Cause 4: the update strategy is a field of each workload, not of the namespace

The platform UI cannot set the Pod update strategy per namespace. For a Deployment the strategy is `spec.strategy.type`: `RollingUpdate` (the default) starts new Pods while old ones still run, and `Recreate` terminates all old Pods before any new Pod is created, which is delete-before-create. Applying it to selected namespaces means setting `Recreate` on the Deployments in those namespaces.

## Resolution

### Cause 1: `AdmissionConfiguration` is not a resource; a ServiceAccount is exempted in the kube-apiserver admission file

1. On a control-plane node, read the file kube-apiserver loads and back it up:

   ```bash
   ps -ef | grep '[k]ube-apiserver' | tr ' ' '\n' | grep -e admission-control-config-file -e enable-admission-plugins
   sudo cp -a /etc/kubernetes/admission/psa-config.yaml /etc/kubernetes/admission/psa-config.yaml.bak
   sudo grep -n -e defaults -e exemptions -e usernames -e namespaces /etc/kubernetes/admission/psa-config.yaml
   ```

2. Add only the ServiceAccount username. Keep the existing `namespaces` and `runtimeClasses` entries:

   ```yaml
   exemptions:
     usernames:
       - "system:serviceaccount:<namespace>:<serviceaccount>"
     runtimeClasses: []
     namespaces:
       - kube-system
       - cpaas-system
   ```

3. Make kube-apiserver load the file again by removing its container; kubelet recreates it from the static Pod.

   > **Warning:** Removing the kube-apiserver container stops the API on that control-plane node until kubelet recreates it; in-flight API calls on that node fail. The exempted ServiceAccount skips Pod Security Admission in every namespace. Precondition: the namespace must stay at `baseline` or `restricted`, and only this ServiceAccount needs the privileged setting. One control-plane node at a time, in a maintenance window. Check that `crictl ps | grep kube-apiserver-` prints a container before removing it. Rollback: restore `psa-config.yaml.bak` and restart kube-apiserver the same way.

   ```bash
   crictl ps | grep kube-apiserver-
   crictl ps | grep kube-apiserver- | awk '{print $1}' | xargs crictl rm -f
   ```

4. Repeat on every control-plane node of the cluster, and on each cluster that needs the exemption. The cluster's `KubeadmControlPlane` (`<cluster-name>-kcp` in `cpaas-system`) also carries the control-plane configuration; keep it in step with the file, otherwise a later control-plane reconcile can overwrite the node file. Back it up before editing:

   ```bash
   kubectl get kubeadmcontrolplane -n cpaas-system
   kubectl get kubeadmcontrolplane <cluster-name>-kcp -n cpaas-system -o yaml > kcp.before.yaml
   kubectl get kubeadmcontrolplane <cluster-name>-kcp -n cpaas-system -o yaml | grep -n psa-config
   ```

### Cause 2: meaning of the modes and levels

A Pod template that satisfies `restricted`:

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
          image: <image>
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
```

The image must be able to run as a non-root user; if it only runs as root, the container fails to start, and that workload needs a lower level on its namespace. Use only volume types that `restricted` allows, such as `configMap`, `secret`, `emptyDir`, `persistentVolumeClaim`, `projected`, and `downwardAPI`, and no `hostPath`, `hostNetwork`, `hostPID`, or `privileged: true`.

Before switching a namespace to `restricted`, a server-side dry run lists the running Pods that would violate it, without changing the label:

```bash
kubectl label --dry-run=server --overwrite namespace <namespace> pod-security.kubernetes.io/enforce=restricted
```

`Warn` on the namespace gives the same feedback on each `kubectl apply` without blocking.

### Cause 3: the console cannot make new namespaces default to `baseline` plus `runAsNonRoot=true`

1. Set the level on each namespace after it is created. Preview the running Pods that would violate `baseline` first:

   ```bash
   kubectl get namespace <namespace> -o yaml | grep pod-security.kubernetes.io
   kubectl label --dry-run=server --overwrite namespace <namespace> pod-security.kubernetes.io/enforce=baseline
   ```

   > **Warning:** On a namespace that is currently `privileged`, new Pods that use `hostPath`, `hostNetwork`, `hostPID`, or `privileged: true` are rejected from the next creation on; running Pods are not evicted, and the rejection shows up on their next restart or rollout. Precondition: the dry run lists no workload that must keep those settings. Rollback: set the labels back to the values printed by the first command.

   ```bash
   kubectl label namespace <namespace> \
     pod-security.kubernetes.io/enforce=baseline \
     pod-security.kubernetes.io/audit=baseline \
     pod-security.kubernetes.io/warn=baseline \
     --overwrite
   ```

2. Set `runAsNonRoot` in the workload YAML. The image must declare a numeric non-root user, or the Pod must set a `runAsUser` other than `0`.

   > **Warning:** Changing the Pod template starts a rollout that replaces every Pod of the workload. Precondition: the image is confirmed to run as non-root. Rollback: `kubectl rollout undo deployment/<deployment> -n <namespace>`.

   ```bash
   kubectl patch deployment <deployment> -n <namespace> --type=merge \
     -p '{"spec":{"template":{"spec":{"securityContext":{"runAsNonRoot":true}}}}}'
   kubectl rollout status deployment/<deployment> -n <namespace>
   ```

### Cause 4: the update strategy is a field of each workload, not of the namespace

1. List the Deployments and their strategy:

   ```bash
   kubectl get deployment -n <namespace> -o custom-columns=NAME:.metadata.name,STRATEGY:.spec.strategy.type
   ```

2. Set `Recreate` on the Deployments that require delete-before-create. `rollingUpdate` must be cleared, because the API rejects `rollingUpdate` settings on a `Recreate` strategy.

   > **Warning:** With `Recreate`, every later rollout stops all Pods of the Deployment before the new ones start, so the workload is unavailable during the replacement. Changing only `spec.strategy` does not restart Pods. Precondition: only for Deployments in the namespaces that require it. Rollback: `kubectl patch deployment <deployment> -n <namespace> --type=merge -p '{"spec":{"strategy":{"type":"RollingUpdate"}}}'`.

   ```bash
   for d in $(kubectl get deployment -n <namespace> -o name); do
     kubectl patch "$d" -n <namespace> --type=merge \
       -p '{"spec":{"strategy":{"type":"Recreate","rollingUpdate":null}}}'
   done
   ```

3. When the Deployment comes from a chart, a GitOps repository, or another manifest source, make the same change there, or the next sync writes the old strategy back.

## Diagnostic Steps

```bash
kubectl get namespace <namespace> -o yaml | grep pod-security.kubernetes.io
kubectl get deployment -n <namespace> -o custom-columns=NAME:.metadata.name,STRATEGY:.spec.strategy.type
kubectl get pod <pod> -n <namespace> -o jsonpath='{.spec.securityContext}{"\n"}'
```

| Question | Cause |
| --- | --- |
| Exempt one ServiceAccount without raising the namespace; `AdmissionConfiguration` is not a resource | Cause 1 |
| Meaning of `enforce`, `audit`, `warn`, `privileged`, `baseline`, `restricted`, or a Pod template that runs under `restricted` | Cause 2 |
| New namespaces should default to `baseline` + `runAsNonRoot=true`, and `privileged` should not be offered | Cause 3 |
| Delete-before-create Pod updates for some namespaces only | Cause 4 |
| A Pod or ReplicaSet event says `violates PodSecurity`, or new namespaces come up `restricted` | [Pods are forbidden by the namespace Pod Security policy, or new namespaces stay restricted on ACP](Pods_are_forbidden_by_the_namespace_Pod_Security_policy_or_new_namespaces_stay_restricted_on_ACP.md) |
