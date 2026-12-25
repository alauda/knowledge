---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.2.2"
---

# ALB client_header_buffer_size defaults to 1k and is changed in the overwrite ConfigMap on ACP

## Issue

The `client_header_buffer_size` directive is not present in the nginx configuration of an Alauda Load Balancer (ALB), so its default value is unclear, and it is not obvious whether adding the directive to the ALB ConfigMap overrides the default or is reverted. On a stock ALB the ConfigMap named after the ALB in `cpaas-system` contains lines such as:

```nginx
client_max_body_size 0;
large_client_header_buffers      4 16k;
http2_max_concurrent_streams  128;
```

but no `client_header_buffer_size` line.

## Root Cause

### Cause 1: the ALB default HTTP configuration does not set client_header_buffer_size, so nginx's 1k default applies

The HTTP configuration that the ALB generates does not set `client_header_buffer_size` explicitly, so nginx uses its own default, `1k`. The ALB does set `large_client_header_buffers 4 16k;`. `client_header_buffer_size` is only the initial buffer size; when a request line or a request header field does not fit in the initial buffer, nginx uses a large buffer of the size configured by `large_client_header_buffers` on demand (16k per field with the default `4 16k`, up to 4 large buffers).

### Cause 2: a direct edit of the same-named ALB ConfigMap is reverted, so the override must go in the overwrite ConfigMap

The ConfigMap named after the ALB in `cpaas-system` is rendered and managed by the ALB controller. Adding `client_header_buffer_size` to it directly is reverted; the durable place for nginx `http` settings is the overwrite ConfigMap referenced from `spec.config.overwrite.configmap` of the `alb2` resource, inside its `data.http` key.

## Resolution

### Cause 1: the ALB default HTTP configuration does not set client_header_buffer_size, so nginx's 1k default applies

1. Read the current values in the same-named ConfigMap and in the rendered file inside the ALB pod:

   ```bash
   kubectl -n cpaas-system get configmap <alb-name> -o yaml \
     | grep -E 'client_header_buffer_size|large_client_header_buffers|http2_max|client_max_body_size'
   kubectl -n cpaas-system exec <alb-pod> -c nginx -- \
     sh -c 'grep -R "client_header_buffer_size\|large_client_header_buffers\|client_max_body_size" /etc /alb/tweak 2>/dev/null | head'
   ```

   No `client_header_buffer_size` line means nginx uses the `1k` default. A `large_client_header_buffers 4 16k;` line means a single request header field or request line can use a 16k large buffer after the initial 1k buffer.

2. Decide whether a change is needed: with the default `large_client_header_buffers 4 16k;` a single header field up to 16k is already buffered through a large buffer. Raise `client_header_buffer_size` only when the initial buffer itself has to be larger. In this procedure the value `4k` is the example:

   ```nginx
   client_header_buffer_size 4k;
   ```

### Cause 2: a direct edit of the same-named ALB ConfigMap is reverted, so the override must go in the overwrite ConfigMap

1. Back up the `alb2` resource and the same-named ConfigMap:

   ```bash
   kubectl -n cpaas-system get configmap <alb-name> -o yaml > /tmp/<alb-name>-cm.backup.yaml
   kubectl -n cpaas-system get alb2 <alb-name> -o yaml > /tmp/<alb-name>-alb2.backup.yaml
   ```

2. Check whether an overwrite ConfigMap is already referenced. If the command prints a value, edit the ConfigMap it names instead of creating a new one:

   ```bash
   kubectl -n cpaas-system get alb2 <alb-name> -o jsonpath='{.spec.config.overwrite.configmap}{"\n"}'
   ```

3. If no overwrite is configured, create the overwrite ConfigMap as a copy of the same-named ConfigMap, keeping only `name`, `namespace` and `data`:

   ```bash
   kubectl -n cpaas-system get configmap <alb-name> -o json | python3 -c '
   import json, sys
   cm = json.load(sys.stdin)
   out = {
     "apiVersion": "v1",
     "kind": "ConfigMap",
     "metadata": {
       "name": cm["metadata"]["name"] + "-cm-update",
       "namespace": cm["metadata"]["namespace"],
     },
     "data": cm.get("data") or {},
   }
   json.dump(out, sys.stdout, indent=2)
   print()
   ' > /tmp/<alb-name>-cm-update.json
   kubectl apply -f /tmp/<alb-name>-cm-update.json
   ```

4. Add `client_header_buffer_size 4k;` to `data.http` in the overwrite ConfigMap, leaving the other lines in place, then apply the file.

5. Reference the overwrite ConfigMap from the `alb2`:

   > **Warning:** Pointing the ALB at an overwrite ConfigMap for the first time can make the ALB remount it and restart, which interrupts its listeners. On ACP 4.1 `spec.config.overwrite.configmap` is a list of `namespace/name` entries; if the `alb2` already carries an overwrite entry, keep the form it uses. Precondition: the overwrite ConfigMap content has been checked and the change is made in a maintenance window with more than one ALB replica. Rollback: apply the saved `alb2` YAML.

   ```bash
   kubectl -n cpaas-system patch alb2 <alb-name> --type=merge -p \
     '{"spec":{"config":{"overwrite":{"configmap":[{"name":"cpaas-system/<alb-name>-cm-update"}]}}}}'
   ```

6. Reload the ALB without deleting its Pods:

   > **Warning:** A bad `data.http` makes every replica of this ALB fail its reload or crash, which drops traffic for every Ingress and rule on it. Change one setting at a time. Rollback: re-apply the overwrite backup and set the annotation again.

   ```bash
   kubectl -n cpaas-system annotate alb2 <alb-name> force-reload="$(date +%s)" --overwrite
   ```

7. Confirm the rendered file in the ALB pod:

   ```bash
   kubectl -n cpaas-system exec <alb-pod> -c nginx -- sh -c 'grep -R "client_header_buffer_size" /alb/tweak | head'
   ```

## Diagnostic Steps

1. Read the header-buffer settings from the ALB ConfigMap and the rendered file:

   ```bash
   kubectl -n cpaas-system get configmap <alb-name> -o yaml \
     | grep -E 'client_header_buffer_size|large_client_header_buffers|http2_max|client_max_body_size'
   kubectl -n cpaas-system exec <alb-pod> -c nginx -- \
     sh -c 'grep -R "client_header_buffer_size\|large_client_header_buffers\|client_max_body_size" /etc /alb/tweak 2>/dev/null | head'
   ```

   Expected: `large_client_header_buffers 4 16k;` and no `client_header_buffer_size` line, which means the nginx default `1k` applies.

2. Tell whether an edit will persist:

   | What you see | Meaning |
   | --- | --- |
   | `kubectl -n cpaas-system get alb2 <alb-name> -o jsonpath='{.spec.config.overwrite.configmap}'` prints nothing | No overwrite is attached; a direct edit of the same-named ConfigMap is reverted (Cause 2) |
   | The overwrite ConfigMap exists and is referenced, and its `data.http` sets `client_header_buffer_size` | The value is live after reload; read `/alb/tweak` in the pod to confirm |

## Related articles

- [ALB nginx settings are reverted after a restart or upgrade; change them through the overwrite ConfigMap on ACP](ALB_nginx_settings_are_reverted_after_a_restart_or_upgrade_change_them_through_the_overwrite_ConfigMap_on_ACP.md)
- [ALB overwrite ConfigMap edits do not apply, nginx fails with init_by_lua, or access logs lack trace_id on ACP](ALB_overwrite_ConfigMap_edits_do_not_apply_nginx_fails_with_init_by_lua_or_access_logs_lack_trace_id_on_ACP.md)
