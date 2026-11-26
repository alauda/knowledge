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

# ALB backend protocol and ports: HTTPS-only backends, Istio 502, extra TCP ports, Nacos, IPv6 and Ingress ports on ACP

Related articles: [WebSocket and HTTP/2 through ALB: rules, headers, proxy timeouts and client port exhaustion on ACP](WebSocket_and_HTTP2_through_ALB_rules_headers_proxy_timeouts_and_client_port_exhaustion_on_ACP.md), [ALB HTTPS serves no certificate, an old port default certificate, or returns TLS alert 80 on ACP](ALB_HTTPS_serves_no_certificate_an_old_port_default_certificate_or_returns_TLS_alert_80_on_ACP.md).

## Issue

A service published through the platform load balancer (ALB) does not work with the protocol or port the team expected:

- OpenSearch serves HTTPS on `9200`, and an external application can only call HTTP.
- A domain resolved to the ALB and forwarded to an Istio gateway Service returns `502`, while resolving the domain straight to the Istio Service works.
- The ALB behind an F5 forwards `80` and `443`, and the team asks whether it can also forward `3306` and `6379`, and at what risk.
- `app.example.com:80` should be forwarded to an external VIP on `8080`.
- Nacos through the ALB stops working: the browser shows `ERR_SSL_PROTOCOL_ERROR` ("This site can't provide a secure connection") on the Nacos HTTPS domain; or the ALB has ports `8848` and `9848` for Nacos and traffic does not reach the Pods while the Service IP and Pod IP answer.
- An IPv6 address bound to the ALB does not answer while IPv4 does.
- The external port of an Ingress rule cannot be customized.

## Root Cause

### Cause 1: an HTTPS-only backend must be offered to callers as HTTP

The ALB port for `9200` was created with protocol TCP, so the ALB passed the TLS stream through unchanged and callers had to speak HTTPS. An ALB HTTP port can accept HTTP from clients and forward to the backend over HTTPS (backend protocol `HTTPS`).

### Cause 2: 502 when the ALB forwards to an Istio gateway that serves HTTPS

When the ALB forwards to the Istio Service it can set the Host header, but it does not send SNI. The Istio HTTPS listener needs SNI, so the TLS handshake from the ALB to Istio fails and the ALB returns `502`.

### Cause 3: extra TCP ports such as 3306 and 6379 through the ALB behind an F5

The ALB can forward arbitrary ports: open the port on the ALB with a rule to the backend, and open the matching forwarding on the F5. The ALB is an nginx proxy, and forwarding `3306` or `6379` this way carries no special risk.

### Cause 4: a domain on port 80 cannot be forwarded to an external VIP on another port

Forwarding `<domain>:80` to an external VIP on a different port such as `8080` is not supported by the ALB.

### Cause 5: Nacos over HTTPS stops working and nginx reports no cert found although the rule and certificate exist

The ALB `nginx` container log repeats `[lua] cert.lua:92: no cert found for <domain>, context: ssl_certificate_by_lua*` with `SSL_do_handshake() failed (SSL: error:1417A179:SSL routines:tls_post_process_client_hello:cert ...`, while the domain rule and its certificate exist: the ALB policy for `443` contains the rule (`internal_dsl` `["IN","HOST",<domain>]`, `backend_protocol: "HTTP"`) and a `cert`/`key` entry for the domain, and the `alb2` container log (`cert.go:68`) prints a `port-cert` map with the domain mapped to its certificate Secret. The `nginx` container had briefly spiked in CPU and memory. A restart of the ALB restored access. The likely failure is dynamic certificate synchronization inside the ALB; the logs from before the restart were lost, so the mechanism is not confirmed.

Nacos also needs two exposed ports, because its gRPC port is the HTTP port plus 1000 (for example ALB `8005` over HTTP to container `8848`, and ALB `9005` to container `9848`).

### Cause 6: Nacos port 9848 on a TCP listener does not reach the backend Pods

Nacos uses `8848` for HTTP (client, console and OpenAPI), `9848` for client-to-server gRPC, `9849` for server-to-server gRPC and `7848` for Raft. Through the load balancer, a listener created as TCP for `9848` does not forward the traffic; changing the listener protocol for `9848` from TCP to gRPC resolves it.

### Cause 7: an IPv6 address on the ALB does not answer because the client has no IPv6 path

ALB can listen on IPv6 (confirmed on 3.14.1). When the client environment has no IPv6 connectivity, no request ever reaches the ALB address.

### Cause 8: the external port of an Ingress rule is fixed at 80 and 443

Ingress rules are served on the fixed external ports `80` for HTTP and `443` for HTTPS; the platform load balancer adds those two listeners for Ingress automatically. A service that must be reached on another port, such as `8080`, needs a listener port of that number on the load balancer, not a different port inside the Ingress.

## Resolution

### Cause 1: an HTTPS-only backend must be offered to callers as HTTP

Delete the TCP port `9200` on the ALB and create port `9200` with protocol HTTP. On the new port, use **Update default internal route** and set balancing algorithm Round Robin (RR), the internal route group to the OpenSearch Service on port `9200`, session persistence none, and backend protocol `HTTPS`. The port list then shows `9200` as `HTTP`; callers use HTTP and the ALB forwards over HTTPS.

> **Warning:** Deleting the port stops all traffic on `9200` until the new port exists, and callers that used HTTPS on `9200` must switch to HTTP. Plain HTTP exposes the data in clear text between the caller and the ALB; use it only on a trusted network, in an agreed window. Roll back by deleting the HTTP port and recreating the TCP port.

```bash
kubectl -n cpaas-system get ft | grep <alb-name>-09200
kubectl -n cpaas-system get ft <alb-name>-09200 -o yaml > /tmp/<alb-name>-09200.yaml
curl -sS -o /dev/null -w '%{http_code}\n' http://192.0.2.10:9200/
```

### Cause 2: 502 when the ALB forwards to an Istio gateway that serves HTTPS

Choose one: let the ALB forward to Istio over HTTP, serve this entry with ingress-nginx instead of the ALB, or change the Istio HTTPS configuration. Removing TLS from the Istio gateway and forwarding over HTTP is a working choice when TLS terminates on the ALB.

> **Warning:** Without TLS on the Istio gateway, the ALB-to-Istio hop is clear text inside the cluster; the security owner has to accept that. Save the Istio Gateway objects first and restore their TLS settings to roll back.

```bash
kubectl -n <istio-namespace> get gateway.networking.istio.io -o yaml > /tmp/istio-gateways.yaml
kubectl -n cpaas-system logs <alb-pod> -c nginx --since=10m | grep -iE 'SSL|handshake|502' | tail
```

### Cause 3: extra TCP ports such as 3306 and 6379 through the ALB behind an F5

Add the port on the ALB (TCP for databases) with a rule to the backend Service, and ask the F5 owner to forward the same port to the ALB nodes. Keep the port outside the NodePort range and free on the ALB nodes.

```bash
nc -vz -w 3 192.0.2.10 3306
```

### Cause 4: a domain on port 80 cannot be forwarded to an external VIP on another port

Use the port `80` listener with domain rules that forward to Services in the cluster. If the target must stay an external VIP, give clients that VIP and port directly, or publish it on a device that supports such forwarding.

### Cause 5: Nacos over HTTPS stops working and nginx reports no cert found although the rule and certificate exist

1. Expose both Nacos ports (the HTTP port and the HTTP port plus 1000).
2. Confirm the signature: `no cert found` in `nginx` while the policy has the domain's certificate:

   ```bash
   kubectl -n cpaas-system logs <alb-pod> -c nginx --since=30m | grep -E 'no cert found|SSL_do_handshake' | tail
   kubectl -n cpaas-system logs <alb-pod> -c alb2 --since=30m | grep -E 'cert.go|port-cert' | tail
   kubectl -n cpaas-system exec <alb-pod> -c nginx -- grep -c '<domain>' /etc/alb2/nginx/policy.new
   ```

   If the policy has no certificate for the domain, this is not the cause; bind the certificate as in the ALB HTTPS article in the Related articles.

3. Save the ALB logs, then restart the ALB.

   > **Warning:** The restart drops connections on each replica in turn, including Nacos client connections, which reconnect afterwards. Save the logs first; they are needed to analyze the synchronization failure. There is nothing to roll back.

   ```bash
   for p in $(kubectl -n cpaas-system get pods -l service_name=alb2-<alb-name> -o name); do kubectl -n cpaas-system logs "$p" --all-containers --since=2h > "/tmp/$(basename "$p").log"; done
   kubectl -n cpaas-system rollout restart deploy/<alb-deploy>
   kubectl -n cpaas-system rollout status deploy/<alb-deploy>
   ```

### Cause 6: Nacos port 9848 on a TCP listener does not reach the backend Pods

Edit load balancer port `9848` and change its protocol from TCP to gRPC, keeping the default internal route to the Nacos Service port `9848`. Leave `8848` as HTTP. If the console cannot change the protocol of an existing port, delete the port and create it again with protocol gRPC.

> **Warning:** Recreating the listener drops every Nacos client connection on `9848` until the new listener is ready; registrations and configuration pushes stall during the gap. Note the old port's route first; roll back by recreating the port as TCP with the same route.

```bash
kubectl get frontends.crd.alauda.io -n cpaas-system | grep -E '9848|8848'
kubectl get frontends.crd.alauda.io -n cpaas-system <frontend-name> -o jsonpath='{.spec.protocol}{"\n"}'
```

A `9848` frontend with protocol `tcp` is this cause. If the jsonpath prints nothing, check the field name with `kubectl explain frontends.spec`.

### Cause 7: an IPv6 address on the ALB does not answer because the client has no IPv6 path

Test IPv6 from the client network to any known IPv6 service first. If the client cannot reach IPv6 at all, the ALB is not the fault. If it can, check that the ALB object carries the IPv6 address and that nginx listens on it:

```bash
curl -6 -sS -o /dev/null -w '%{http_code}\n' 'http://[2001:db8::10]:<alb-port>/'
kubectl get alb2 -n <namespace> <alb-name> -o yaml
kubectl -n <namespace> exec <alb-pod> -c nginx -- sh -c 'ss -lnt | grep -E "\[::\]|:::"'
```

### Cause 8: the external port of an Ingress rule is fixed at 80 and 443

Keep the Ingress on `80` or `443`. To serve the application on another port, add a listener port (for example `8080`) to the load balancer and attach the backend Service to it as a rule or as the default route. The port must be free on the ALB nodes and outside the NodePort range.

## Diagnostic Steps

1. Read the port protocol and the backend protocol of a frontend and list its rules:

   ```bash
   kubectl -n cpaas-system get ft <alb-name>-<port> -o yaml | grep -n -E 'protocol|backendProtocol|port:'
   kubectl -n cpaas-system get rules | grep <alb-name>-<port>
   ```

2. Compare a request through the ALB with one sent directly to the Service or Pod.

- A TCP port in front of an HTTPS backend and callers that need HTTP: Cause 1.
- `502` with an upstream SSL handshake error toward an Istio HTTPS gateway: Cause 2.
- `no cert found` while the policy contains the domain's certificate: Cause 5. Other lines such as `service "<name>" not found`, `frontend alb-443-https has no default service.` or `no balancer found for alb-5601-tcp` belong to other rules and do not explain the handshake failure.
- A `9848` listener with protocol TCP: Cause 6.
- IPv6 failing only from a client without IPv6 connectivity: Cause 7.
