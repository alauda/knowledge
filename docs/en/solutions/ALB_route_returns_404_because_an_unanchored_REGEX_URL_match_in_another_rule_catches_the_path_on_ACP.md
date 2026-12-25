---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# ALB route returns 404 because an unanchored REGEX URL match in another rule catches the path on ACP

## Issue

A rule was added to an ALB port for a path prefix such as `/apis/<app>/`. Requests for one API under that prefix return 404 when they go through the ALB, for example:

```text
$ curl -s -i -X POST -H "Content-Type: application/json" -d '{}' http://<alb-address>/apis/<app>/workPersonal/loginMonitor
HTTP/1.1 404
Via: alb
X-ALB-ERR-REASON: BackendError : read 315 byte data from backend
{"timestamp":...,"status":404,"error":"Not Found","path":"/apis/<app>/workPersonal/loginMonitor"}
```

The same request sent from inside the container, to the Pod IP and `targetPort`, or to the Service ClusterIP returns `200` with the expected body. The Service, its Endpoints and the Pod are all healthy, and the namespace has no Ingress: the route is an ALB `Rule` (`rules.crd.alauda.io`) created on the ALB port, stored in `cpaas-system` and labelled with `alb2.cpaas.io/frontend=<frontend>`. The rule for `/apis/<app>/` looks correct and points to the right Service and port.

## Root Cause

### Cause 1: a REGEX URL condition in another rule on the same port matches part of the path

A `REGEX` URL condition in a rule's `dslx` matches when the regular expression is found anywhere in the request path, unless the expression is anchored with `^` (and `$`). Another rule on the same Frontend (ALB port) carried an `OR` list of URL conditions that included `(REGEX URL /login)`. The path `/apis/<app>/workPersonal/loginMonitor` contains the substring `/login`, so that rule matched the request and the ALB forwarded it to that rule's Service (for example `<other-app>:80`). The other application has no handler for the path and answered 404.

Three details make this look like a problem of the intended backend:

- `X-ALB-ERR-REASON: BackendError : read <n> byte data from backend` means the ALB did match a rule and the 404 body came from the backend it forwarded to. It does not mean that no rule matched.
- Both rules can have the same priority. When more than one rule on a port matches, only one of them serves the request, and the one you just created is not necessarily it. Priority is an integer from 0 to 10, and a lower number is a higher priority.
- The rule's `spec.url` can show an anchored value such as `^/login` while its `dsl` / `dslx` hold the unanchored `/login`. Read `dslx`, not `url`, to see what the rule matches.

## Resolution

### Cause 1: a REGEX URL condition in another rule on the same port matches part of the path

1. Find the rule that actually served the request. Send the failing request through the ALB with the header `cpaas-trace: true`:

   ```bash
   curl -s -i -X POST -H "Content-Type: application/json" -H "cpaas-trace: true" -d '{}' \
     http://<alb-address>/apis/<app>/<api-path>
   ```

   The response carries an `x-cpaas-trace` header such as:

   ```text
   x-cpaas-trace: {"upstream":"<rule-name>","index":"1","rule":"<rule-name>","upstream_ip":"<pod-ip>:<port>","alb_pod":"<alb-pod>"}
   ```

   If `rule` is not the rule you created for `/apis/<app>/`, and `upstream_ip` is not an address of the intended Service, this cause applies.

2. Read the matching conditions of the rule named in the trace:

   ```bash
   kubectl get rule -n cpaas-system <rule-name> -o yaml
   ```

   Look under `spec.dslx` (or the `spec.dsl` string) for `REGEX` URL values that are not anchored, for example:

   ```yaml
   dsl: (AND (OR (REGEX URL /login) (REGEX URL /apis/<other-app>/) (REGEX URL /static/css) ...))
   dslx:
   - type: URL
     values:
     - - REGEX
       - /login
   ```

3. Back up both rules before changing them:

   ```bash
   kubectl get rule -n cpaas-system <rule-name> -o yaml > "$HOME/<rule-name>.before.yaml"
   kubectl get rule -n cpaas-system <app-rule-name> -o yaml > "$HOME/<app-rule-name>.before.yaml"
   ```

4. Tighten the broad condition and anchor the intended route.

   > **Warning:** Changing a rule's match conditions changes which requests reach its Service on that ALB port. A path that used to match the broad expression on purpose (for example `/login/` sub-paths or `/login?...`) stops reaching it if the new expression excludes it. Precondition: only when the `x-cpaas-trace` header shows the request served by the other rule, and that rule has an unanchored `REGEX` value that is a substring of the failing path. Rollback: restore the rule in the console with the original values, or `kubectl replace -f "$HOME/<rule-name>.before.yaml"`.

   - In the rule that matched by mistake, replace the unanchored value with an anchored one: `^/login$` to match only `/login`, or `^/login(/|$)` to match `/login` and paths below it.
   - Give `/apis/<app>/` its own anchored condition, for example `^/apis/<app>(/|$)`, pointing to `<app>:<service-port>`.

   Make the change where the rule is maintained, normally on the ALB port's rule list in the console, so that the next edit there does not bring the old value back. Review the other `REGEX` values of the same rules for the same problem.

5. Send the request again with `cpaas-trace: true`. The trace shows the `/apis/<app>/` rule and an `upstream_ip` from the Endpoints of `<app>`, and the response is the same as the direct call.

## Diagnostic Steps

1. Prove the backend itself works, from a node or Pod in the cluster:

   ```bash
   kubectl -n <namespace> get svc <app> -o jsonpath='{.spec.clusterIP} {.spec.ports[*].port}->{.spec.ports[*].targetPort}{"\n"}'
   curl -s -i -X POST -H "Content-Type: application/json" -d '{}' http://<cluster-ip>:<service-port>/apis/<app>/<api-path>
   ```

   Expected: the same `200` as from inside the container. A failure here is a Service or application problem, not this cause.

2. Compare the traced upstream with the Service's endpoints:

   ```bash
   kubectl -n <namespace> get endpoints <app> -o wide
   kubectl -n <namespace> get pod -l <service-selector> -o wide
   ```

   Expected for this cause: the `upstream_ip` in `x-cpaas-trace` (address and port) is not in this list.

3. List every rule on the same ALB port with its priority and conditions, and look for an unanchored expression that is a substring of the failing path:

   ```bash
   kubectl get rule -n cpaas-system -l alb2.cpaas.io/frontend=<frontend> \
     -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.priority}{"\t"}{.spec.dsl}{"\n"}{end}'
   ```

   `<frontend>` is the value of the `alb2.cpaas.io/frontend` label on your own rule. Expected for this cause: another rule contains a `REGEX URL` value without `^`, such as `/login`, that occurs inside the failing path.

4. Rule out other 404 sources. A 404 without `X-ALB-ERR-REASON: BackendError`, or a trace that names your own rule and an `upstream_ip` from the intended Endpoints, is not this cause; check the backend path, a `rewrite_target`, or the port number instead.
