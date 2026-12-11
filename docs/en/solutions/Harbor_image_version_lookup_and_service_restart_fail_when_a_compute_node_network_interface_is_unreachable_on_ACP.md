---
kind:
  - Troubleshooting
products:
  - Alauda DevOps
ProductsVersion: []
---

# Harbor image version lookup and service restart fail when a compute-node network interface is unreachable on ACP

## Issue

During an application deployment, the platform cannot retrieve an image version from Harbor. Existing services also cannot be restarted, even though Harbor appears to be running and its Pods are healthy. The failure is intermittent or affects operations that require Harbor processes to communicate with one another.

## Root Cause

### Cause 1: a compute node's network interface is faulty

A compute node that runs Harbor processes cannot be reached because its network interface has failed. Harbor processes on that node cannot communicate normally, so image-version lookup and service restart operations fail while the Harbor service can still appear healthy. Restarting the affected node restores its network interface and Harbor communication.

## Resolution

### Cause 1: a compute node's network interface is faulty

1. Identify the node that runs the affected Harbor process and compare it with the other nodes:

   ```bash
   kubectl -n <harbor-namespace> get pods -o wide
   kubectl get nodes -o wide
   kubectl get pods -A -o wide --field-selector spec.nodeName=<node-name>
   ```

2. From a reachable control-plane host, check whether the node is responsive. On the node, inspect its network interfaces and recent kernel messages:

   ```bash
   ping -c 3 <node-address>
   ssh <node-user>@<node-address> 'ip -br link; ip -br address; journalctl -k --since "1 hour ago" | grep -iE "link|nic|network|carrier" | tail -50'
   ```

   A node that cannot be reached while other nodes and Harbor processes are reachable, together with a link or interface failure on that node, confirms this cause.

3. Repair the network interface or its physical path. If the interface does not recover, schedule a maintenance window and restart the affected node.

   > **Warning:** Restarting a compute node interrupts every workload running on it and can make Harbor unavailable while its processes are rescheduled or recover. Do this only when the node is confirmed unreachable because of its network-interface failure and the workloads have an appropriate recovery or failover path. Record the node state and workload placement first. Rollback: do not repeatedly reboot the node; if the interface remains faulty, keep the node out of service and repair or replace the network path.

   ```bash
   kubectl cordon <node-name>
   kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data
   sudo reboot
   ```

4. After the node returns, verify the node and Harbor components. Uncordon the node only after its network interface is healthy and its workloads can be scheduled safely:

   ```bash
   kubectl get node <node-name>
   kubectl -n <harbor-namespace> get pods -o wide
   kubectl uncordon <node-name>
   ```

5. Retry image-version lookup and the service restart operation. They should complete after Harbor processes can communicate through the repaired node.

## Diagnostic Steps

- Harbor Pods are running, but image-version lookup and service restart fail at the same time: inspect the nodes hosting those Pods.
- The node hosting the affected Harbor process cannot be reached, while other nodes are reachable: inspect the node's interface and physical network path.
- Harbor operations work after the affected node is restarted: the node network interface was the cause.
- If all Harbor Pods and nodes are reachable, do not restart a node based only on the symptom; investigate Harbor API, authentication, and storage failures instead.
