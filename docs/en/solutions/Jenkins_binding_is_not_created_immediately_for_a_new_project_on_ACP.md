---
kind:
  - Troubleshooting
products:
  - Alauda DevOps
ProductsVersion: []
---

# Jenkins is not assigned automatically to a new project on ACP

## Issue

After a new project is created, no Jenkins instance is available for its pipelines and no automatic Jenkins assignment is visible. The project namespace is new, so its `JenkinsBinding` may not exist yet.

## Root Cause

### Cause 1: automatic JenkinsBinding creation is still being retried

The platform creates a `JenkinsBinding` for a new project namespace asynchronously. It generally appears within five minutes. The creation can be retried three times and can take up to 15 minutes. During this interval, the project does not yet have the automatic Jenkins assignment.

If the binding is still absent after 15 minutes, or it exists with an error condition, investigate the binding and the Jenkins automatic-assignment policy instead of continuing to wait.

## Resolution

### Cause 1: automatic JenkinsBinding creation is still being retried

1. Check whether a binding has been created for the new project:

   ```bash
   kubectl get jenkinsbinding -A
   kubectl get jenkinsbinding -n <project-namespace>
   ```

   A binding for the new project namespace confirms that the assignment controller has created the object. If it is not present yet and the namespace is less than 15 minutes old, allow the automatic retries to complete.

2. If the binding exists, inspect its status and conditions:

   ```bash
   kubectl describe jenkinsbinding <binding-name> -n <project-namespace>
   ```

   A healthy binding has no error condition. An error condition identifies a separate binding or assignment problem that must be corrected before the project can use Jenkins.

3. Check the configured automatic-assignment policy on the Jenkins instance:

   ```bash
   kubectl get jenkinses.devops.alauda.io jenkins -o json \
     | jq '{policy:.spec.toolBindingPolicy,phase:.status.phase,conditions:.status.conditions}'
   ```

   If `jq` is unavailable, inspect the same fields in the YAML:

   ```bash
   kubectl get jenkinses.devops.alauda.io jenkins -o yaml
   ```

   Confirm that the policy permits assignment to the new project. If the binding has not been created after 15 minutes, create the project binding manually using the platform's Jenkins binding workflow, then verify the binding status and the project pipeline page.

## Diagnostic Steps

1. Record the namespace creation time and compare it with the binding creation time:

   ```bash
   kubectl get ns <project-namespace> -o jsonpath='{.metadata.creationTimestamp}{"\\n"}'
   kubectl get jenkinsbinding -n <project-namespace> -o jsonpath='{range .items[*]}{.metadata.name}{" "}{.metadata.creationTimestamp}{"\\n"}{end}'
   ```

   A binding created a few minutes after the namespace is the expected asynchronous behavior.

2. Use the following decision points:

   - No binding, and the namespace is less than 15 minutes old: wait for automatic retries.
   - Binding exists with an error condition: follow the condition text and review the automatic-assignment policy.
   - No binding after 15 minutes: automatic creation did not complete; use the manual binding workflow and investigate the controller or policy.
   - Binding is healthy but the pipeline still cannot run: the automatic assignment problem is resolved; investigate the pipeline or Jenkins instance separately.
