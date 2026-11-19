---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.2.x
---

# Platform API token returns 401 Unauthorized when sent directly to the cluster kube-apiserver on ACP

## Issue

An API token created in the ACP web console (user menu -> **Profile** -> **API Tokens** -> **Add API Token**) is used to call the standard Kubernetes API, and the request is rejected. A request sent straight to the cluster API server, for example:

```bash
curl -k -X GET https://<apiserver-address>:6443/version -H "Authorization: Bearer <platform-token>"
```

returns:

```json
{"kind": "Status", "apiVersion": "v1", "metadata": {}, "status": "Failure", "message": "Unauthorized", "reason": "Unauthorized", "code": 401}
```

The same happens when the token is put into a kubeconfig whose `server` is the API server address on port `6443`, or when a third-party system is configured to connect to a self-managed Kubernetes cluster with the API server address and the platform token: its connection check reports that the Kubernetes cluster cannot be reached. The questions are whether a platform token can authenticate against the standard Kubernetes API at all, and which token to use for it.

## Root Cause

A platform API token is a platform user credential. It is recognized and authenticated by the platform's API proxy, which is reached through the platform access address and forwards Kubernetes API calls to the cluster named in the path:

```text
https://<platform-address>/kubernetes/<cluster-name>/<kubernetes-api-path>
```

The kube-apiserver of the cluster does not recognize the platform token when it receives it directly, so every request that bypasses the proxy, including a kubeconfig pointed at `<apiserver-address>:6443`, fails authentication with HTTP `401 Unauthorized`. A `401` means the credential was not accepted at all; a permission problem with an accepted credential returns `403 Forbidden` instead.

The token itself is valid. Only the combination of a platform token with a direct API server address fails.

## Resolution

Choose one of the two supported combinations. Do not mix a platform token with a direct API server address.

### Option 1 (recommended): platform access address with the platform token

1. Send the standard Kubernetes API path through the platform proxy, prefixed with `/kubernetes/<cluster-name>`:

   ```bash
   curl -k -H "Authorization: Bearer <platform-token>" \
     "https://<platform-address>/kubernetes/<cluster-name>/version"
   curl -k -H "Authorization: Bearer <platform-token>" \
     "https://<platform-address>/kubernetes/<cluster-name>/api/v1/namespaces/<namespace>/pods"
   ```

2. For `kubectl` or a client library, use the same prefix as the server address in the kubeconfig:

   ```yaml
   apiVersion: v1
   kind: Config
   clusters:
     - name: <cluster-name>
       cluster:
         server: https://<platform-address>/kubernetes/<cluster-name>
         insecure-skip-tls-verify: true   # or certificate-authority-data for the platform certificate
   users:
     - name: <user>
       user:
         token: <platform-token>
   contexts:
     - name: <cluster-name>
       context:
         cluster: <cluster-name>
         user: <user>
   current-context: <cluster-name>
   ```

   For a third-party system, enter `https://<platform-address>/kubernetes/<cluster-name>` as the API address together with the platform token. The requests carry the permissions of the platform user who created the token.

### Option 2: direct API server access with a Kubernetes ServiceAccount token

When the caller must connect to `<apiserver-address>:6443` without going through the platform, use native Kubernetes authentication: a ServiceAccount, a token for it, and RBAC bindings that grant only what the caller needs.

1. Create the ServiceAccount and bind a role to it. The example grants read-only access in one namespace; choose the role and scope the caller really needs:

   ```bash
   kubectl create serviceaccount <sa-name> -n <namespace>
   kubectl create rolebinding <sa-name>-view -n <namespace> \
     --clusterrole=view --serviceaccount=<namespace>:<sa-name>
   ```

2. Issue a token for it. A time-limited token:

   ```bash
   kubectl create token <sa-name> -n <namespace> --duration=24h
   ```

   If the caller cannot renew tokens, a long-lived token can be stored in a Secret:

   > **Warning:** A Secret of type `kubernetes.io/service-account-token` holds a token that does not expire. Anyone who reads it can act with the ServiceAccount's permissions until the Secret is deleted. Precondition: the caller cannot use a time-limited token, and the RoleBinding grants only what it needs. Rollback: `kubectl delete secret <sa-name>-token -n <namespace>` revokes the token.

   ```bash
   kubectl apply -f - <<'EOF'
   apiVersion: v1
   kind: Secret
   metadata:
     name: <sa-name>-token
     namespace: <namespace>
     annotations:
       kubernetes.io/service-account.name: <sa-name>
   type: kubernetes.io/service-account-token
   EOF
   kubectl get secret <sa-name>-token -n <namespace> -o jsonpath='{.data.token}' | base64 -d
   ```

3. Use that token against the API server address:

   ```bash
   curl -k -H "Authorization: Bearer <serviceaccount-token>" \
     "https://<apiserver-address>:6443/api/v1/namespaces/<namespace>/pods"
   ```

## Diagnostic Steps

1. Send the same token to both addresses and compare the status codes:

   ```bash
   curl -k -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer <platform-token>" \
     "https://<apiserver-address>:6443/version"
   curl -k -s -o /dev/null -w '%{http_code}\n' -H "Authorization: Bearer <platform-token>" \
     "https://<platform-address>/kubernetes/<cluster-name>/version"
   ```

   Expected for this issue: `401` from the API server address and `200` through the platform address. If the platform address also returns `401`, the token itself is not accepted (incomplete copy, expired, or deleted); check it on the **API Tokens** tab and create a new one.

2. If the platform address returns `403`, the token is accepted and the platform user lacks permission for that resource; grant the user a role on that cluster or namespace instead of changing the token.

3. In a kubeconfig or a third-party connection form, check the server address. A host with `:6443` and no `/kubernetes/<cluster-name>` path, combined with a platform token, is this issue.
