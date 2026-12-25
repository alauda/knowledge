---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.3.x
---

# Cluster Network Policy page alternates between Create and Configure Now when both cluster network policy feature gates are on ACP

## Issue

In the console, open `平台管理` (Platform Management) > `网络管理` (Network Management) > `集群网络策略` (Cluster Network Policy). The page does not stay in one state:

- On one load it shows the `创建集群网络策略` (Create Cluster Network Policy) button.
- After switching to the container platform and back, it shows `立即配置` (Configure Now) instead.
- Reloading or navigating away and back shows one state or the other again, although no policy was changed.

The feature gate list of the cluster shows both `cluster-network-policy` and `cluster-network-policy-next` enabled.

## Root Cause

### Cause 1: both cluster network policy feature gates are enabled at the same time

ACP provides two UIs for cluster network policies: the old one, behind the `cluster-network-policy` feature gate and kept for compatibility, and the new one, behind `cluster-network-policy-next` (Alpha, added in 4.1.0), which is more flexible and provides a native YAML editor. The two feature switches are not meant to be enabled at the same time; only the gate of the UI in use should be on. When both `cluster-network-policy` and `cluster-network-policy-next` are enabled on the cluster simultaneously, the page can render either of the two entry states, so it alternates between the `创建集群网络策略` (Create Cluster Network Policy) button and `立即配置` (Configure Now) each time it is loaded again.

## Resolution

### Cause 1: both cluster network policy feature gates are enabled at the same time

1. Open the feature gate page `<platform-access-address>/console-platform/feature-gate`, find the gate list titled with the cluster, and read `cluster-network-policy` and `cluster-network-policy-next`. In the affected state both are enabled.

2. Keep only the gate of the UI you use: for the new cluster network policy UI keep `cluster-network-policy-next` on and turn `cluster-network-policy` off. From the command line:

   ```bash
   kubectl -n cpaas-system get alaudafeaturegates.alauda.io | grep cluster-network-policy
   kubectl -n cpaas-system patch alaudafeaturegates.alauda.io cluster-network-policy --type=merge -p '{"spec":{"enabled":false}}'
   ```

   > **Warning:** Turning a gate off hides that cluster network policy UI from the console. Do it only when both `cluster-network-policy` and `cluster-network-policy-next` are confirmed enabled and the page alternates. To roll back, turn the same toggle on again on the feature gate page, or patch `spec.enabled` back to `true`.

3. Reload the cluster network policy page. It shows one state and stays in it.

## Diagnostic Steps

1. Open `平台管理` (Platform Management) > `网络管理` (Network Management) > `集群网络策略` (Cluster Network Policy), then switch to the container platform and back. Two different states for the same cluster point at both cluster network policy UIs being active.

2. Read the two gates on the feature gate page or from the command line:

   ```bash
   kubectl -n cpaas-system get alaudafeaturegates.alauda.io | grep cluster-network-policy
   ```

   Expected when this cause applies: both `cluster-network-policy` and `cluster-network-policy-next` are listed with `spec.enabled` `true`, and on the feature gate page both toggles are on. Depending on the cluster state a gate can also be a cluster-level `ClusterAlaudaFeatureGate` object; the feature gate page lists both forms.

3. If only one of the two gates is enabled and the page still alternates, this cause does not apply; check the console plugins installed on the platform before changing feature gates.
