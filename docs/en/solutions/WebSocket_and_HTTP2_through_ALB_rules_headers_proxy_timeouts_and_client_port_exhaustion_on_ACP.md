---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "3.12"
  - "3.14"
  - "3.16"
  - "3.18"
  - "4.0"
  - "4.1"
  - "4.2"
---

# WebSocket and HTTP/2 through ALB: rules, headers, proxy timeouts and client port exhaustion on ACP

Related articles: [ALB backend protocol and ports: HTTPS-only backends, Istio 502, extra TCP ports, Nacos, IPv6 and Ingress ports on ACP](ALB_backend_protocol_and_ports_HTTPS-only_backends_Istio_502_extra_TCP_ports_Nacos_IPv6_and_Ingress_ports_on_ACP.md), [ALB cuts long HTTP or TCP connections at about 120 seconds: proxy timeouts on ACP](ALB_cuts_long_HTTP_or_TCP_connections_at_about_120_seconds_proxy_timeouts_on_ACP.md).

## Issue

WebSocket or HTTP/2 through the platform load balancer (ALB) does not behave as expected:

- A production ALB port configured as HTTP must also carry WebSocket, and after a first change the application still reports problems.
- A team asks whether an HTTP listener can carry WebSocket without the classic `Upgrade` / `Connection` `proxy_set_header` lines, or how to configure WebSocket at all.
- WebSocket connections through the ALB start failing at about 26,000 concurrent connections, sometimes with `Address already in use`.
- WebSocket access works only after the ALB proxy timeouts are raised.
- A team asks whether the ALB supports HTTP/2 and how to configure it.

## Root Cause

### Cause 1: WebSocket on an HTTP port works only partly when only the port default route is used

An HTTP-based ALB supports WebSocket by default with a standard WebSocket-compatible configuration, visible in the ConfigMap that has the same name as the ALB. Creating a port creates a Frontend resource, and the protocol settings of that Frontend alone cannot fully support WebSocket. Complete rules created under the port use the full nginx configuration. Once such rules are in place, a remaining failure comes from the application's own settings.

### Cause 2: WebSocket does not need hand-written Upgrade headers or a second ingress controller

ALB HTTP and HTTPS frontends already speak WebSocket. The Upgrade handshake needs neither a hand-written `proxy_set_header Upgrade` block nor a second ingress controller, and one HTTP rule can carry ordinary HTTP and WebSocket on the same port. ALB does not honor nginx snippet annotations, so `proxy_http_version 1.1` snippets pasted into an annotation have no effect. The handshake error `Unexpected response code: 200` means the backend returned a normal HTTP body and did not switch protocols.

### Cause 3: the client host runs out of ephemeral source ports at about 26,000 connections

The test client host ran out of local source ports. `net.ipv4.ip_local_port_range` defines that range; the usual default `32768 60999` gives about 28,000 ports, which is exhausted at about 26,000 concurrent connections to one destination.

### Cause 4: idle WebSocket connections are closed by the ALB proxy timeouts

WebSocket access returned to normal after the ALB proxy timeouts were set to:

```nginx
proxy_connect_timeout 75s;
proxy_send_timeout 3600s;
proxy_read_timeout 3600s;
```

The HTTP idle timers of the ALB default to 120 seconds, and nginx closes a WebSocket connection that stays idle longer than `proxy_read_timeout`; this is consistent with the fix, although the earlier failure was not analyzed further.

### Cause 5: HTTP/2 is on by default between client and ALB and is not available toward backends

The ALB supports HTTP/2 between the client and the ALB as a built-in feature that is enabled by default and not set in the ConfigMap (confirmed on 3.12.2). HTTP/2 from the ALB to backend Services is not supported. The only switch is the one that turns client-side HTTP/2 off: `enableHTTP2` under `spec.config` of the `ALB2` resource.

## Resolution

### Cause 1: WebSocket on an HTTP port works only partly when only the port default route is used

Create complete rules under the HTTP port for the WebSocket paths (host, path, backend Service), rather than relying only on the port's default route. Then test the handshake; `101` means the ALB switched protocols, and further failures belong to the application.

```bash
curl -sS -i -N -H 'Connection: Upgrade' -H 'Upgrade: websocket' -H 'Sec-WebSocket-Version: 13' -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' http://app.example.com/<ws-path> --max-time 5 | head -n 1
```

### Cause 2: WebSocket does not need hand-written Upgrade headers or a second ingress controller

Use the existing HTTP or HTTPS rule. Do not add a parallel nginx Ingress only for WebSocket and do not paste snippets into annotations. If the handshake returns `200`, fix the backend route so that the request reaches the WebSocket handler. The effective proxy settings are in the ALB's ConfigMap:

```bash
kubectl -n cpaas-system get configmap <alb-name> -o jsonpath='{.data.http}' | head
```

gRPC is a separate listener protocol that can be selected on an ALB port.

### Cause 3: the client host runs out of ephemeral source ports at about 26,000 connections

Widen the ephemeral port range on the client host that opens the connections.

> **Warning:** A wider range can collide with services that listen on ports inside it, and firewalls may have to allow the new source ports. Check `ss -lnt` on the client for listeners between `10000` and `32767` and raise the lower bound if any exist. Roll back by writing the previous range back and running `sysctl -p`.

```bash
sysctl net.ipv4.ip_local_port_range
echo "10000 65535" > /proc/sys/net/ipv4/ip_local_port_range
echo 'net.ipv4.ip_local_port_range = 10000 65535' >> /etc/sysctl.conf
sysctl -p
```

The first `echo` applies at once and is lost on reboot; the line in `/etc/sysctl.conf` makes it persistent.

### Cause 4: idle WebSocket connections are closed by the ALB proxy timeouts

Set the timeouts the WebSocket application needs in the `http_server` section of that ALB's overwrite ConfigMap, as described in [ALB nginx settings are reverted after a restart or upgrade: change them through the overwrite ConfigMap on ACP](ALB_nginx_settings_are_reverted_after_a_restart_or_upgrade_change_them_through_the_overwrite_ConfigMap_on_ACP.md), then trigger an update of the `alb2` so that the change is rendered.

> **Warning:** These directives apply to every listener of the ALB, and idle connections are held for up to the new duration, which keeps worker connection slots and memory in use. Back up the overwrite ConfigMap and the `alb2` first; roll back by restoring them and triggering the update again.

```bash
kubectl -n cpaas-system annotate alb2 <alb-name> force-reload="$(date +%s)" --overwrite
kubectl -n cpaas-system get configmap <alb-name> -o yaml | grep -n -E 'proxy_(connect|send|read)_timeout'
```

Where the platform version supports per-rule timeouts, set the values only on the WebSocket rule instead; see the 120-second article in the Related articles.

### Cause 5: HTTP/2 is on by default between client and ALB and is not available toward backends

Nothing has to be enabled for client-side HTTP/2. To turn it off, edit the `ALB2` resource (`apiVersion: crd.alauda.io/v2beta1`, `kind: ALB2`) and add `enableHTTP2: "false"` under `spec.config`:

```yaml
spec:
  config:
    enableHTTP2: "false"
```

> **Warning:** Changing `spec.config` makes the ALB regenerate its configuration for every listener, and clients that negotiated HTTP/2 fall back to HTTP/1.1 on their next connection. Save the `alb2` YAML first; remove the field or set it to `"true"` to roll back.

```bash
kubectl -n cpaas-system get alb2 <alb-name> -o yaml > /tmp/<alb-name>-alb2.yaml
kubectl -n cpaas-system edit alb2 <alb-name>
```

A backend that only speaks HTTP/2 (for example a plain gRPC server) needs a listener with the gRPC protocol, not this switch.

## Diagnostic Steps

1. Handshake through the ALB (Causes 1, 2 and 4). `101` means the ALB switched protocols; a connection that then closes after a fixed idle time points at the timers:

   ```bash
   curl -sS -i -N -H 'Connection: Upgrade' -H 'Upgrade: websocket' -H 'Sec-WebSocket-Version: 13' -H 'Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==' http://app.example.com/<ws-path> --max-time 5 | head -n 20
   kubectl -n cpaas-system get rules | grep <alb-name>-<port>
   ```

2. Ephemeral ports on the client host (Cause 3):

   ```bash
   ss -tan state established | wc -l
   cat /proc/sys/net/ipv4/ip_local_port_range
   ```

   Established connections close to the size of the range: Cause 3.

3. HTTP/2 on the client side (Cause 5):

   ```bash
   curl -k -sS -o /dev/null -w '%{http_version}\n' --http2 https://app.example.com/
   kubectl -n cpaas-system get alb2 <alb-name> -o yaml | grep -n enableHTTP2
   ```

   `2` means the client negotiated HTTP/2 with the ALB; `1.1` together with `enableHTTP2: "false"` is the switch turned off.
