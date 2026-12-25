---
kind:
  - Troubleshooting
products:
  - Alauda DevOps
ProductsVersion: []
---

# Jenkinsfile parameters or Git branch variables are unavailable in a CI/CD pipeline on ACP

## Issue

A pipeline created from a Jenkinsfile does not show an execution-parameters dialog, or the Jenkinsfile cannot obtain the branch used for checkout. A common requirement is to clone `master` and create a tag named by `TAG_NAME` only when a Boolean parameter `TAG_FLAG` is true. The graphical pipeline editor does not provide this multi-condition branch-and-tag scenario.

## Root Cause

### Cause 1: the Jenkinsfile does not declare build parameters

The script-based pipeline function uses the Jenkinsfile as its source and supports Jenkins native parameterized builds. Parameters must be declared in the Jenkinsfile's `parameters` configuration. If the Jenkinsfile has no parameter definition, the product has no execution parameters to present.

For example, a Declarative Jenkinsfile can declare the requested values as follows:

```groovy
pipeline {
  parameters {
    booleanParam(name: 'TAG_FLAG', defaultValue: false)
    string(name: 'TAG_NAME', defaultValue: '')
  }
  // stages and steps follow
}
```

### Cause 2: the requested Git variables are supplied by the Git plugin, not Jenkins core

`GIT_BRANCH` and `GIT_LOCAL_BRANCH` are Git-plugin-provided environment variables. Jenkins core does not guarantee these variables. If the product Jenkins instance does not include the Git plugin, the variables are unavailable. Users cannot install the Git plugin or other plugins themselves through the product.

When the Git plugin is available, `GIT_BRANCH` normally includes the remote name, such as `origin/master`, while `GIT_LOCAL_BRANCH` does not include that prefix, such as `master`.

## Resolution

### Cause 1: the Jenkinsfile does not declare build parameters

1. Create the pipeline with the Jenkins function's script-based creation method and add a `parameters` block to the Jenkinsfile. Define every value that must be supplied at execution time, including `TAG_FLAG` and `TAG_NAME`.
2. Save or update the pipeline, then choose **Run** or **Build** in the product page. The execution-parameters dialog should contain the declared parameters.
3. Use the values in the Jenkinsfile's conditional logic. The graphical pipeline editor does not support the described multi-condition branch-and-tag flow; use the Jenkinsfile for this scenario.

### Cause 2: the Git plugin is not present or the Jenkinsfile uses the wrong variable

1. In Jenkins plugin management, search for the Git plugin. If it is present, use the variable that matches the desired form:

   ```groovy
   echo "remote branch: ${env.GIT_BRANCH}"
   echo "local branch: ${env.GIT_LOCAL_BRANCH}"
   ```

   Use `GIT_BRANCH` when the remote prefix is needed and `GIT_LOCAL_BRANCH` when the local name is needed.

2. If the Git plugin is not present, the product does not provide these variables. Do not attempt to install a plugin from the product UI; use a supported checkout configuration or another value explicitly supplied as a Jenkinsfile parameter.

3. Git repository addresses and deployment namespaces can likewise be represented by Jenkinsfile parameters or other Jenkinsfile-supported variables rather than being hard-coded. The product support scope covers the pipeline function; for Jenkinsfile language details, consult the Jenkins documentation.

## Diagnostic Steps

1. Check whether the Jenkinsfile contains a parameter definition:

   ```bash
   grep -n -E 'parameters|TAG_FLAG|TAG_NAME' Jenkinsfile
   ```

   A `parameters` block containing the expected names is required before an execution-parameters dialog can be populated.

2. Check the pipeline creation method. The parameter dialog applies to a pipeline created through the product's Jenkins **script creation** function. A graphical pipeline with the requested conditional tag logic is not expected to expose the same Jenkinsfile parameters.

3. Check Git variable availability in a run:

   ```groovy
   echo "GIT_BRANCH=${env.GIT_BRANCH}"
   echo "GIT_LOCAL_BRANCH=${env.GIT_LOCAL_BRANCH}"
   ```

   Values such as `origin/master` and `master` confirm the Git plugin variables. Empty or missing values require checking whether the Git plugin is installed and whether the checkout step was provided by that plugin.
