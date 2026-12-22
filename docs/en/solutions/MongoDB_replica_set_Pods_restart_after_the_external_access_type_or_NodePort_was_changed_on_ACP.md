---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion: []
---

# MongoDB replica set Pods restart after the external access type or NodePort was changed on ACP

## Issue

A MongoDB replica set runs on ACP. After the instance's external access settings were changed, for example the access type was changed from NodePort to ClusterIP and back to NodePort, or the NodePort was changed, the cluster is abnormal and its Pods keep restarting; one member of the replica set is abnormal and the others cannot join it.

The confirmed signature is in the replica set configuration: the `host` of each member in `rs.conf()` is a node IP with a NodePort that does not match the current NodePort of that member's Service.

## Root Cause

### Cause 1: The replica set configuration still holds NodePort addresses that no longer match the current routing

Replica set members address each other using the `host` values stored in the replica set configuration (`rs.conf()`). With NodePort external access those values are `<node-ip>:<node-port>` of each member's Service. When the external access type or NodePort is changed, the Services get new NodePorts, but the replica set configuration is not rewritten by that change. Each member keeps trying to reach the others on the old NodePorts; heartbeats and elections fail, the replica set cannot form a majority, and the Pods keep restarting.

The confirmed evidence is that the member hosts in `rs.conf()` differ from the current NodePorts of the member Services. The MongoDB Pods themselves can be healthy while the replica set configuration and the current routing disagree. Changing the external access type from NodePort to ClusterIP and back to NodePort is one way this mismatch can happen.

## Resolution

### Cause 1: The replica set configuration still holds NodePort addresses that no longer match the current routing

1. Read the current replica set configuration from any member Pod, connecting to the local mongod instead of the broken member addresses:

   ```bash
   kubectl -n <namespace> exec -it <rs-pod> -- mongo --host 127.0.0.1 --port 27017 \
     -u clusterAdmin -p '<password>' --authenticationDatabase admin --eval 'rs.conf()'
   ```

   Note each member's `_id`, `host` and other fields. The `host` values show the old NodePorts.

2. Read the current NodePort of each member's Service and match it to the member Pod it selects:

   ```bash
   kubectl -n <namespace> get svc -o wide
   kubectl -n <namespace> get svc <member-service> -o jsonpath='{.spec.ports[0].nodePort}{"\n"}'
   ```

   Build the current address `<node-ip>:<new-node-port>` for the member that holds the latest data. The node IP is the same node that runs that member Pod.

3. Find the member whose data is the latest. Connect to each member Pod and compare the last oplog entry time:

   ```bash
   kubectl -n <namespace> exec -it <rs-pod> -- mongo --host 127.0.0.1 --port 27017 \
     -u clusterAdmin -p '<password>' --authenticationDatabase admin --eval 'rs.printReplicationInfo()'
   ```

   The member whose output shows the most recent oplog last event time holds the latest data. Connect to that member for the next step.

4. Replace the replica set configuration with that single member, keeping all its other fields unchanged and setting its `host` to its current NodePort address, then force the reconfiguration:

   > **Warning:** The new configuration contains only the member with the latest data, so the replica set temporarily has a single member and no redundancy; the other Pods rejoin by themselves after the reconfiguration succeeds. Data that existed only on the other members is discarded when they resync from the chosen member, and writes fail briefly while the configuration changes. Precondition: you are connected to the member whose `rs.printReplicationInfo()` shows the latest oplog, its `host` is updated to its current NodePort address, all its other fields (`_id`, `priority`, `votes`, `tags`, and the rest) are unchanged, and a backup exists. Rollback: none for data discarded on the other members; restore from backup if data is lost.

   ```javascript
   cfg = rs.conf()
   cfg.members = [
     {
       "_id": <same-id>,
       "host": "<node-ip>:<new-node-port>",
       "arbiterOnly": <same>,
       "buildIndexes": <same>,
       "hidden": <same>,
       "priority": <same>,
       "tags": <same>,
       "slaveDelay": <same>,
       "votes": <same>
     }
   ]
   cfg.version = <current-version-plus-1>
   rs.reconfig(cfg, {force: true})
   ```

   Copy the member object of that Pod from `rs.conf()` and change only its `host`. `cfg.version` must be one greater than the version shown by `rs.conf()` before the change.

5. Wait for the other members to rejoin the replica set. After the reconfiguration succeeds, the other Pods join automatically and resync from the chosen member:

   ```bash
   kubectl -n <namespace> exec -it <rs-pod> -- mongo --host 127.0.0.1 --port 27017 \
     -u clusterAdmin -p '<password>' --authenticationDatabase admin --eval 'rs.status()'
   ```

   Expected: the other members appear again and are `PRIMARY` or `SECONDARY`, none is `STARTUP`, `RECOVERING` or unreachable, and the Pod restarts stop.

## Diagnostic Steps

1. Read the replica set configuration and compare the member hosts with the current NodePorts:

   ```bash
   kubectl -n <namespace> exec -it <rs-pod> -- mongo --host 127.0.0.1 --port 27017 \
     -u clusterAdmin -p '<password>' --authenticationDatabase admin --eval 'rs.conf().members'
   kubectl -n <namespace> get svc -o wide
   ```

   Member hosts with `<node-ip>:<old-node-port>` while the member Services show different NodePorts is Cause 1.

2. Check the replica set state and which members are reachable:

   ```bash
   kubectl -n <namespace> exec -it <rs-pod> -- mongo --host 127.0.0.1 --port 27017 \
     -u clusterAdmin -p '<password>' --authenticationDatabase admin --eval 'rs.status()'
   ```

   Expected for this cause: members are unreachable or stuck in `STARTUP`/`RECOVERING` at the old `host` addresses. A healthy member set with a different error is not this cause.

3. Check the Pod state and events:

   ```bash
   kubectl -n <namespace> get pods
   kubectl -n <namespace> describe pod <rs-pod> | sed -n '/Events:/,$p'
   ```

   Restarting replica set Pods whose configuration points at old NodePorts match this cause. Pods that fail on image pull, PVC binding or OOM are a different failure.

4. Before forcing the reconfiguration, run `rs.printReplicationInfo()` on every member and confirm which member has the most recent oplog last event time. That member is the one kept as the single member in the new configuration.
