---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Pod running as a non-root user fails to start because it cannot bind port 80 on ACP

## Issue

The cluster requires every Pod to run as a non-root user (for example through `runAsNonRoot: true`, a `runAsUser` other than `0`, or a Pod Security policy that enforces it). An application whose container listens on port `80` (or any other port below `1024`) then fails to start. The Pod restarts or goes to `CrashLoopBackOff`, and the container log reports that the startup user has no permission to use port `80`. The exact text depends on the application, for example:

```text
bind() to 0.0.0.0:80 failed (13: Permission denied)
java.net.BindException: Permission denied
listen tcp :80: bind: permission denied
```

The application cannot be moved to another port, so changing the listening port is not an option.

## Root Cause

### Cause 1: ports below 1024 are privileged in the Pod's network namespace

The Linux kernel treats every port below the value of `net.ipv4.ip_unprivileged_port_start` as privileged. The default value is `1024`. Only a process running as root, or one that holds the `CAP_NET_BIND_SERVICE` capability, may bind a privileged port. When the container runs as a non-root user, its process has neither, so `bind()` on port `80` fails with `EACCES` (`Permission denied`) and the application exits.

`net.ipv4.ip_unprivileged_port_start` is a namespaced sysctl: each Pod has its own network namespace and therefore its own value. Lowering it for one Pod changes nothing on the node or in other Pods. Kubernetes lists it among the safe sysctls, so the kubelet accepts it in `spec.securityContext.sysctls` without any node configuration. It only applies when the Pod has its own network namespace; a Pod with `hostNetwork: true` shares the node's network namespace and cannot set network sysctls this way.

## Resolution

### Cause 1: ports below 1024 are privileged in the Pod's network namespace

1. Add the sysctl to the Pod template of the workload (Deployment, StatefulSet, DaemonSet or the Pod itself), at Pod level under `spec.template.spec.securityContext`, and keep the Pod off the host network. The value is the lowest port number that a non-root process may bind; `"80"` makes port `80` and every port above it bindable:

   ```yaml
   spec:
     template:
       spec:
         hostNetwork: false
         securityContext:
           sysctls:
           - name: net.ipv4.ip_unprivileged_port_start
             value: "80"
   ```

   The value must be a string (`"80"`, not `80`). If the Pod template already has a `securityContext` (for example with `runAsUser` or `runAsNonRoot`), add `sysctls` to that block instead of creating a second one. Keep the container-level `securityContext` (`runAsNonRoot`, `runAsUser`) as it is; the Pod still runs as a non-root user.

   To apply it with a patch instead of editing the YAML (this replaces an existing `sysctls` list, so merge any entries already there):

   ```bash
   kubectl -n <namespace> patch deployment <deployment> --type merge -p \
     '{"spec":{"template":{"spec":{"hostNetwork":false,"securityContext":{"sysctls":[{"name":"net.ipv4.ip_unprivileged_port_start","value":"80"}]}}}}}'
   ```

   > **Warning:** Changing the Pod template triggers a rolling update of the workload, so every Pod is recreated. Apply it when a rolling restart is acceptable. Rollback: remove the `sysctls` entry (or restore the saved YAML from `kubectl -n <namespace> get deployment <deployment> -o yaml > /tmp/<deployment>.before.yaml`) and let the workload roll again.

2. Wait for the rollout and confirm the Pods are `Running`:

   ```bash
   kubectl -n <namespace> rollout status deployment/<deployment>
   kubectl -n <namespace> get pod -l <selector> -o wide
   ```

3. If the application can be changed after all, an alternative that needs no sysctl is to let the container listen on a high port (for example `8080`) and keep port `80` on the Service, by setting the Service `port: 80` and `targetPort: 8080`. Clients that use the Service keep connecting on port `80`.

## Diagnostic Steps

1. Confirm that the container runs as a non-root user and that the failure is the bind on the privileged port:

   ```bash
   kubectl -n <namespace> get pod <pod> -o jsonpath='{.spec.securityContext}{"\n"}{.spec.containers[*].securityContext}{"\n"}'
   kubectl -n <namespace> logs <pod> --previous --tail=50
   ```

   Expected: a `runAsUser` other than `0` or `runAsNonRoot: true`, and a `Permission denied` on binding port `80` in the log. A log that shows `Address already in use` is a port conflict, not this issue.

2. After the change, read the value inside the running container:

   ```bash
   kubectl -n <namespace> exec <pod> -- cat /proc/sys/net/ipv4/ip_unprivileged_port_start
   kubectl -n <namespace> exec <pod> -- id
   ```

   Expected: `80`, and a non-zero `uid`. Without the sysctl, the first command prints `1024`.

3. If the new Pods do not start at all after the change, read their events:

   ```bash
   kubectl -n <namespace> describe pod <pod> | sed -n '/Events:/,$p'
   ```

   - `SysctlForbidden` or an admission error that names the sysctl: the Pod still has `hostNetwork: true`, or an admission policy in the namespace rejects Pod sysctls. Set `hostNetwork: false`, or have the policy allow `net.ipv4.ip_unprivileged_port_start`.
   - An error that the sysctl does not exist: the node kernel does not provide `net.ipv4.ip_unprivileged_port_start` (it was added in Linux 4.11). Check with `uname -r` and `sysctl net.ipv4.ip_unprivileged_port_start` on the node.
