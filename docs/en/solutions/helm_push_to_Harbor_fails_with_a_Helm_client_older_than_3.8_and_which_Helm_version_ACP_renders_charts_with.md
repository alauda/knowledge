---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - "4.0"
  - "4.2"
---

# helm push to Harbor fails with a Helm client older than 3.8, and which Helm version ACP renders charts with

## Issue

- Pushing a chart package (`.tgz`) to Harbor with the workstation's `helm` fails, and `helm version` reports a 3.6-series client. Without a push plugin, a 3.6 client answers `Error: unknown command "push" for "helm"`.
- A third-party chart's documentation asks for a Helm release newer than the one the platform uses (for example Helm `v3.18.4` with Kubernetes `>=v1.30.0`), and the questions are which Helm version ACP uses, whether it can be upgraded, and whether installing a newer Helm on the cluster affects the platform's chart deployments.

| Signature | Cause |
| --- | --- |
| `helm push` to Harbor fails; `helm version` is below 3.8 | Cause 1 |
| A chart needs a Helm newer than the version the platform renders with | Cause 2 |

Related articles: [Publish a custom Helm chart to Catalog when the built-in chart repository is read-only on ACP](Publish_a_custom_Helm_chart_to_Catalog_when_the_built-in_chart_repository_is_read-only_on_ACP.md).

## Root Cause

### Cause 1: the Helm client is older than 3.8

OCI registry support and `helm push` are generally available only from Helm 3.8. A 3.6 client has no `push` command, and a 3.7 client treats OCI as an experimental feature, so the package cannot be pushed to Harbor as an OCI artifact. With a newer client (3.19 works), the same push to the same Harbor succeeds; neither Harbor nor the chart needs a change.

### Cause 2: the platform renders charts with the Helm built into captain

The platform's Helm capability is provided by the `captain` component, which renders charts into resource YAML. `captain` ships with the platform base components and has no separate release, so its Helm version follows the platform version and cannot be upgraded on its own. The built-in Helm module is:

| ACP | Built-in Helm module |
| --- | --- |
| 4.0 | `helm.sh/helm/v3 v3.12.1` |
| 4.2 | `helm.sh/helm/v3` replaced by `github.com/alauda/helm/v3`, a build based on v3.12.1 (pseudo-version `v3.12.1-0.<timestamp>-1c2e74fe589f`) |

A third-party chart used through the platform chart repository must therefore render under Helm 3.12. The Helm client installed on a workstation (`helm version`) is a different program and does not change what `captain` uses.

A newer Helm client can be installed on a host and used to deploy a chart that needs it. A release installed that way is managed only by that client: ACP shows the Kubernetes resources it creates, but not an application, and the platform's other chart applications are not affected.

## Resolution

### Cause 1

1. Check the client version on the machine that runs the push; continue when it is below 3.8:

   ```bash
   helm version --short
   ```

2. Install a Helm client of 3.8 or later and push with an OCI reference. `<harbor>` is the Harbor host and `<project>` an existing Harbor project the account can push to:

   ```bash
   helm registry login <harbor> --username <harbor_user>
   helm push <chart>-<version>.tgz oci://<harbor>/<project>
   ```

   A successful push prints `Pushed: <harbor>/<project>/<chart>:<version>`. Add `--insecure-skip-tls-verify` to `helm push` only when Harbor uses a certificate the workstation does not trust.

3. A chart that is in Harbor only because of `helm push` is not yet listed in Catalog; upload it through Catalog as described in [Catalog does not list a Helm chart that is already in Harbor, or a newly uploaded chart version, on ACP](Catalog_does_not_list_a_Helm_chart_that_is_already_in_Harbor_or_a_newly_uploaded_chart_version_on_ACP.md).

### Cause 2

1. Check the `captain` build on the cluster; its tag follows the platform version:

   ```bash
   kubectl -n cpaas-system get deploy captain-controller-manager \
     -o jsonpath='{.spec.template.spec.containers[0].image}{"\n"}'
   ```

2. Before deciding that the Helm version is the problem, render the chart with a Helm 3.12 client. A chart that fails on its own template content fails the same way with any Helm; see [Helm chart deployment from Catalog fails or creates the wrong objects on ACP](Helm_chart_deployment_from_Catalog_fails_or_creates_the_wrong_objects_on_ACP.md).

   ```bash
   helm template <release> <chart.tgz> -f <values.yaml> > /dev/null
   ```

3. When the chart really needs a newer Helm than the platform bundles, either ask the chart owner for a version compatible with Helm 3.12, or install the chart with a separate, newer Helm client on a host with access to the cluster:

   ```bash
   helm version --short
   helm install <release> <chart> -n <namespace> -f <values.yaml>
   helm list -n <namespace>
   ```

   Keep managing that release with the same client, and do not deploy the same release name from Catalog as well: a later platform deployment of the same release conflicts with it, see [Helm chart deployment from Catalog fails or creates the wrong objects on ACP](Helm_chart_deployment_from_Catalog_fails_or_creates_the_wrong_objects_on_ACP.md) (Cause 6).

## Diagnostic Steps

1. On the machine that runs the push:

   ```bash
   helm version --short
   ```

   A version below `v3.8.0`, or `Error: unknown command "push" for "helm"`, selects Cause 1.

2. A push that fails with a newer client is not Cause 1. A certificate error points at Harbor's certificate; `denied` or `unauthorized` points at the account's permission on the Harbor project.

3. For a chart that needs a newer Helm, compare its documented minimum Helm version with the table in Cause 2. A requirement above 3.12 selects Cause 2. The workstation's `helm version` says nothing about what `captain` uses.
