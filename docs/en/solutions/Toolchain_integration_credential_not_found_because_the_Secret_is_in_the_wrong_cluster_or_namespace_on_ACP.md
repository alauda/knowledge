---
kind:
  - Troubleshooting
products:
  - Alauda DevOps
ProductsVersion:
  - "3.18.1"
---

# Toolchain integration credential is not found because the Secret is in the wrong cluster or namespace on ACP

## Issue

A project-level toolchain integration is created through the API, but a later operation reports `Secret "<secret-name>" not found`, or the credential does not appear in the project's toolchain credentials list. The Secret was created with the Kubernetes Secrets API and its name was supplied in the integration request.

## Root Cause

### Cause 1: the Secret was created in the business cluster instead of the global cluster

Project-level toolchain integration credentials are stored in the global cluster, in the namespace whose name is the project name. A Secret with the same name in a business cluster namespace is a different Kubernetes object and is not found by the project integration.

### Cause 2: the Secret does not identify the integration type

A Harbor integration credential must have the label `core.katanomi.dev/integrationClass: harbor`. Without that label, the Secret is not identified as a Harbor integration credential for the project.

## Resolution

### Cause 1 and Cause 2: create the Secret in the global project namespace with the integration label

1. Set the global cluster context and create or apply the Secret in the namespace named for the project. Use a Secret of type `kubernetes.io/basic-auth` and provide the credentials required by the integration:

   ```yaml
   apiVersion: v1
   kind: Secret
   metadata:
     name: <secret-name>
     namespace: <project-name>
     labels:
       core.katanomi.dev/integrationClass: harbor
   type: kubernetes.io/basic-auth
   stringData:
     username: <harbor-username>
     password: <harbor-password>
   ```

   ```bash
   kubectl config use-context <global-cluster-context>
   kubectl apply -f <secret-file>.yaml
   kubectl -n <project-name> get secret <secret-name> \
     -o jsonpath='{.metadata.labels.core\.katanomi\.dev/integrationClass}{"\\n"}'
   ```

   The command must print `harbor`.

2. In the toolchain integration creation request, reference the Secret by both its name and its namespace:

   ```json
   "secretRef": {
     "name": "<secret-name>",
     "namespace": "<project-name>"
   }
   ```

3. Create or update the project-level integration again, then check the project's toolchain credentials list. The referenced Secret must exist in the global cluster's project namespace; do not use a Secret created only in the business cluster.

## Diagnostic Steps

1. Confirm which cluster and namespace contain the Secret:

   ```bash
   kubectl get secret -A | grep '<secret-name>'
   kubectl -n <project-name> get secret <secret-name> -o jsonpath='{.metadata.namespace}{"\\n"}{.metadata.labels}{"\\n"}'
   ```

   The expected location is the global cluster and the namespace named for the project. A result only in a business cluster or in another namespace confirms Cause 1.

2. Confirm the label used to classify a Harbor credential:

   ```bash
   kubectl -n <project-name> get secret <secret-name> \
     -o jsonpath='{.metadata.labels.core\.katanomi\.dev/integrationClass}{"\\n"}'
   ```

   Expected output is `harbor`. An empty result or another value confirms Cause 2.

3. Confirm that the integration request uses the same Secret name and namespace as the object found above. A successful integration creation followed by `Secret "<secret-name>" not found` indicates that the request points to a different cluster or namespace, not that the Secret data is empty.
