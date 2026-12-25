---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# Adding project members is slow when auth-controller2 processes many user bindings on ACP

## Issue

Adding a member to a project sometimes takes more than 30 seconds before the member is imported successfully. The delay occurs while the platform is importing the member and evaluating the operator's permissions.

## Root Cause

### Cause 1: the operator's business-role bindings make authorization evaluation expensive

During member import, `auth-controller2` checks the operator's own bindings, then filters resources and evaluates authorization. When the operator is the `admin` account and business roles are also bound to that account, the authorization evaluation has unnecessary business-role bindings to process. The platform administrator role does not require a business-role binding.

A large number of `userbinding` resources can add another delay: `auth-controller2` queries the API server without a cache client, and querying becomes slow when the cluster has more than 2000 `userbinding` resources.

## Resolution

1. Confirm that the slow operation is project member import and that the operator is the `admin` account. Check whether business roles are bound to that account and count the cluster's `userbinding` resources.

2. Remove business-role bindings from the `admin` account. Keep the platform administrator role that the account needs.

   > **Warning:** Removing a business-role binding removes the `admin` account's permissions supplied by that binding. Do this only when the account is intended to use the platform administrator role without business roles. Rollback: bind the same business role to the account again if the removed permissions are required.

3. Retry adding the project member and compare the import time with the previous attempt.

## Diagnostic Steps

1. Check the operator's role bindings in the platform user-management page. The `admin` account having both the platform administrator role and business-role bindings matches this cause.

2. Count the `userbinding` resources:

   ```bash
   kubectl get userbinding --no-headers | wc -l
   ```

   A count greater than `2000` matches the API-server query condition described for this delay.

3. Confirm that the symptom is limited to member import. If other platform operations are slow as well, investigate general API-server or platform-component latency separately.
