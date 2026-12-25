---
kind:
  - Troubleshooting
products:
  - Alauda DevOps
ProductsVersion:
  - "3.16"
  - "3.16.2"
  - "4.3"
---

# Pipeline credential and SonarQube errors: Could not find credentials entry, secret not found, 403, or quality gate on ACP

## Issue

A pipeline reaches its build or scan stage and fails on a credential lookup or a SonarQube permission:

- A Jenkins Maven build logs `secret not found` for the Nexus address and stops with `Could not find credentials entry with ID ''`.
- A Jenkins pipeline reports that its Git secret is not found; it works again after the GitLab project assignment is removed and assigned again.
- The code scan stage stops with `You're not authorized to run analysis. Please contact the project administrator.`
- The scan finishes analysis and then fails with `get measures error`, `status code: 403, msg: {"errors":[{"msg":"Insufficient privileges"}]}`.
- The scan fails with a message to view details on the SonarQube dashboard, and a missing SonarQube webhook is suspected.

For `401`, `tls: internal error`, `unauthorized` image pulls, or API timeouts, see [Pipeline fails with 401, tls internal error, or API timeouts from clock skew, a shared credential, or the network on ACP](Pipeline_fails_with_401_tls_internal_error_or_API_timeouts_from_clock_skew_a_shared_credential_or_the_network_on_ACP.md).

## Root Cause

### Cause 1: the SonarQube user behind the token cannot run analysis on the project

The scan stage reaches SonarQube and is refused with `You're not authorized to run analysis. Please contact the project administrator.` The token is present; the SonarQube user it belongs to does not have **Execute Analysis** on the target project. A Kubernetes Secret rotation does not grant a SonarQube project permission.

### Cause 2: the SonarQube user behind the token cannot read the project results

The scan step prints `waiting for sonar finish analysis`, then `get scan result from sonar`, then `get measures error` with status `403` and `Insufficient privileges`. The analysis was accepted, and reading the result back was refused: the SonarQube account behind the pipeline's token lacks permissions on that project. This is a different permission from Cause 1, which blocks the analysis from starting.

### Cause 3: the scan fails on the quality gate, not on a missing SonarQube webhook

The scan output says that the quality gate did not pass and points to the SonarQube dashboard for details. This is a code-quality result, not an integration fault. The product's sonar scan does not require a webhook under SonarQube **Administration** > **Webhooks**; an entry there (for example one named `devops-jenkins` pointing at Jenkins) is neither needed nor the cause.

### Cause 4: the Nexus integration address has a `/nexus` path

The Jenkins Maven build looks up the Nexus credential and the ID resolves to an empty string, so the log shows `secret not found` for the Nexus address followed by `Could not find credentials entry with ID ''`. The Nexus integration's API address includes an extra `/nexus` URI path, and that form hits a known defect that keeps the credential from being resolved. Integrating Nexus through its directly exposed address, without the `/nexus` sub-path, avoids it.

### Cause 5: the Git secret is not found until the GitLab project is assigned again

A Jenkins pipeline fails because its Git secret cannot be found, also intermittently after an upgrade. Removing the GitLab project assignment and assigning it again makes the pipeline work. The underlying cause has not been established; re-assignment is the workaround.

## Resolution

### Cause 1: the SonarQube user behind the token cannot run analysis on the project

1. In SonarQube, open the user that owns the pipeline token and grant **Execute Analysis** on the project the stage scans.
2. Run the scan stage again. The analysis starts.

If SonarQube is not reached at all (connection refused or a TLS error), this permission change does nothing; fix the scan endpoint first.

### Cause 2: the SonarQube user behind the token cannot read the project results

1. In SonarQube, give the user that owns the token permissions on the target project; reading measures through the SonarQube web API needs at least **Browse** on the project.
2. Issue a new token for that user, store it in the credential the pipeline uses, and run the pipeline again.
3. Check that the token can read results:

   ```bash
   curl -s -u <new-token>: "https://<sonar-host>/api/measures/component?component=<project-key>&metricKeys=coverage" | head -c 300
   ```

   A JSON body with `component` instead of `Insufficient privileges` means the token can read results, and the scan step passes `get scan result from sonar`.

### Cause 3: the scan fails on the quality gate, not on a missing SonarQube webhook

1. Read the gate status of the project:

   ```bash
   curl -s -u <token>: "https://<sonar-host>/api/qualitygates/project_status?projectKey=<project-key>"
   ```

   `"status":"ERROR"` with the failing conditions confirms this cause.

2. Open the project on the SonarQube dashboard and review the issues and conditions that failed the gate. Fix the code, or have the SonarQube administrator adjust the quality gate assigned to the project, then run the scan again. No SonarQube webhook needs to be added or changed.

### Cause 4: the Nexus integration address has a `/nexus` path

1. Open the Nexus integration and read its API address. An address of the form `https://<nexus-host>/nexus` is this cause.
2. Integrate Nexus again with its directly exposed address, without the `/nexus` path, assign it to the project again, and run the build.

   > **Warning:** Replacing the Nexus integration changes the credential that Maven builds in the assigned projects resolve; builds that start during the change can fail to find a credential. Precondition: the build log shows `Could not find credentials entry with ID ''` and the integration address has the `/nexus` path. Note the current integration settings and project assignments first. Rollback: recreate the previous integration from those notes.

3. The Maven stage finds the Nexus credential. If Nexus is reachable only under `/nexus`, its exposure has to change first.

### Cause 5: the Git secret is not found until the GitLab project is assigned again

1. In the GitLab toolchain integration, remove the project assignment and assign the project again.

   > **Warning:** While the project is unassigned, pipelines in that project cannot use the GitLab integration and runs started in that window fail. Precondition: the pipeline fails with `secret not found` and the GitLab integration is otherwise healthy. Do it between runs. Rollback: assign the project again.

2. Run the pipeline. It finds its secret.

When asking technical support for a permanent fix, state whether the pipeline's Git stage was configured by typing the repository or by selecting the repository and credential.

## Diagnostic Steps

Read the exact line where the stage stopped:

| What you see | Cause |
| --- | --- |
| `You're not authorized to run analysis. Please contact the project administrator.` | Cause 1 |
| `get measures error` with 403 `Insufficient privileges` after `waiting for sonar finish analysis` | Cause 2 |
| The scan reports that the quality gate did not pass, whatever the SonarQube webhook page shows | Cause 3 |
| `Could not find credentials entry with ID ''` in a Jenkins Maven build, Nexus integration address ends in `/nexus` | Cause 4 |
| `secret not found` for the Git repository that clears after the GitLab project is assigned again | Cause 5 |

Related articles: [Pipeline fails with 401, tls internal error, or API timeouts from clock skew, a shared credential, or the network on ACP](Pipeline_fails_with_401_tls_internal_error_or_API_timeouts_from_clock_skew_a_shared_credential_or_the_network_on_ACP.md).
