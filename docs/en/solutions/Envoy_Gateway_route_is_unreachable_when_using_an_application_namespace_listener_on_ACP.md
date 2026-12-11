---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.4.1
---

# Envoy Gateway route is unreachable when it uses an application-namespace listener on ACP

## Issue

An `HTTPRoute` created in an application namespace can select listeners from both the shared gateway namespace and the application namespace. The route attached to the shared Gateway works, but the route attached to the application-namespace listener does not receive traffic.

## Root Cause

### Cause 1: the selected listener belongs to a different Gateway data plane

The route page lists listeners from Gateway objects whose route type matches and whose `allowedRoutes.namespaces` permits the route namespace. It does not treat a listener in the application namespace as an additional port on the shared Gateway.

A Gateway in the application namespace is a separate Gateway with its own Envoy data plane, Service, address, and status. Being selectable proves only that the listener permits the route to attach; it does not prove that the Gateway is programmed or that the request is being sent to that Gateway's address. The exact reason an unprogrammed or unreachable application-namespace Gateway does not receive traffic must be confirmed from its status and data-plane resources.

## Resolution

### Cause 1: the selected listener belongs to a different Gateway data plane

Use one of the following supported layouts.

1. For a shared Gateway, keep the `Gateway` and its listeners in the shared gateway namespace. Create the `HTTPRoute` in the application namespace and attach it to the shared listener. The listener's `allowedRoutes.namespaces` must allow the application namespace, preferably with a matching namespace selector rather than an unrestricted `All` when the set of application namespaces is known.

2. If the application needs its own Gateway, treat it as an independent traffic entry point. Use that Gateway's `status.addresses` or its Envoy Service address when sending requests; do not use the shared Gateway VIP and assume that the application Gateway listener is another shared port.

3. Check the route and Gateway after applying the intended configuration:

   ```bash
   kubectl get gateway <gateway-name> -n <gateway-namespace> -o yaml
   kubectl get httproute <route-name> -n <application-namespace> -o yaml
   ```

   The Gateway should report accepted and programmed conditions, and the HTTPRoute should report an accepted parent with resolved references. Use the address reported by the selected Gateway for the request.

## Diagnostic Steps

1. List the Gateways and listeners that can be candidates for the route:

   ```bash
   kubectl get gateway -A -o jsonpath='{range .items[*]}{.metadata.namespace}/{.metadata.name}{"\n"}{range .spec.listeners[*]}{"  "}{.name}{" protocol="}{.protocol}{" from="}{.allowedRoutes.namespaces.from}{"\n"}{end}{end}'
   ```

   A listener from the application namespace is evidence of another Gateway object in that namespace, not another listener on the shared Gateway. `from: Same` allows routes only from the Gateway namespace; `All` or a matching `Selector` can allow a route from another namespace.

2. Inspect the Gateway's conditions and addresses:

   ```bash
   kubectl get gateway <gateway-name> -n <gateway-namespace> -o jsonpath='{.status}{"\n"}'
   ```

   Confirm `Accepted` and `Programmed` are `True`, and check `status.addresses`. A missing or unprogrammed address means the Gateway is not ready to receive traffic.

3. Inspect the route parent conditions:

   ```bash
   kubectl get httproute <route-name> -n <application-namespace> -o jsonpath='{.status.parents}{"\n"}'
   ```

   `Accepted=True` and `ResolvedRefs=True` indicate that the route attached and its references resolved. A false condition identifies a route configuration problem rather than a listener-selection problem.

4. Inspect the Envoy Service and Pods for the application-namespace Gateway:

   ```bash
   kubectl get svc,pod -A -l gateway.envoyproxy.io/owning-gateway-namespace=<application-namespace> -o wide
   ```

   The output should contain the data-plane Service and Ready Envoy Pods owned by that Gateway namespace. If no Service or Ready Pod is found, troubleshoot that independent Gateway before testing its listener.
