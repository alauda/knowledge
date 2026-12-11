---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.2.6
---

# An unused Kibana Pod remains in the ACP log storage deployment

## Issue

A log-center configuration still has `kibana.install: true`, but the Kibana Pod is not usable and has no corresponding Ingress. Elasticsearch may also contain old indices whose names appear to be related to Kibana. The question is whether Kibana can be removed by changing the setting to `false`.

## Root Cause

ACP no longer uses Kibana after ACP 3.14.1. A Kibana deployment left in a later log-center configuration is therefore an unused component; its presence does not mean that the current platform log UI depends on it.

## Resolution

1. Confirm that the deployment is an unused Kibana component: the Kibana Pod exists, the expected Ingress is absent, and the platform version is later than ACP 3.14.1.

2. Use the platform's supported log-center component uninstall operation to uninstall Kibana. Do not delete the Pod alone.

   > **Warning:** Uninstalling Kibana removes the Kibana workload and can remove its stored or managed configuration. Do this only after confirming that no remaining workflow depends on Kibana and that the current platform log UI is the intended replacement. Roll back by reinstalling Kibana through the supported log-center operation if it is still required.

3. Check that the Kibana Pod is gone and that the platform log UI continues to work. Treat old Kibana-related Elasticsearch indices separately: do not delete an index merely because its name appears to be related to Kibana.

## Diagnostic Steps

1. Check the log-center configuration and workload:

   ```bash
   kubectl get minfo -A | grep -i logcenter
   kubectl get pods -A | grep -i kibana
   kubectl get ingress -A | grep -i kibana
   ```

2. A Kibana Pod with no corresponding Ingress on an ACP version later than 3.14.1 supports this issue. If the current platform log UI is also unavailable, investigate that UI and the log storage separately before uninstalling Kibana.

3. Identify old indices through Elasticsearch's index metadata and retention policy before removing anything. Index deletion is not required to uninstall the unused Kibana workload.
