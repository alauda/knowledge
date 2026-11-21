---
kind:
  - Troubleshooting
products:
  - Alauda Application Services
ProductsVersion:
  - 4.1.x
---

# Kafka KRaft controllers keep re-electing and clients lose connections on slow network storage on ACP

## Issue

A Kafka instance in KRaft mode (for example Kafka 3.8) keeps changing its active controller, and applications that use the instance report connection errors. The controller Pods stay `Running`, but their logs repeat leader changes:

```text
[RaftManager id=3] Node 5 disconnected.
[RaftManager id=3] Did not receive fetch request from the majority of the voters within 3000ms. Current fetched voters are [].
[RaftManager id=3] Completed transition to ResignedState(localId=3, epoch=<epoch>, voters=[3, 4, 5], ...)
[QuorumController id=5] processBrokerHeartbeat: event failed with NotControllerException in 20 microseconds. Exception message: The active controller appears to be node 5.
[RaftManager id=5] Completed transition to Unattached(epoch=<epoch>, voters=[3, 4, 5], electionTimeoutMs=...) from Leader(localId=5, ...)
[RaftManager id=5] Vote request VoteRequestData(...) with epoch <epoch> is rejected
[QuorumController id=5] In the new epoch <epoch>, the leader is (none).
[QuorumController id=5] processBrokerHeartbeat: event failed with NotControllerException in 37 microseconds. Exception message: No controller appears to be active.
```

The election epoch climbs into the tens of thousands. At the same time, the network between the controller Pods looks healthy: `ping` between them shows no loss, their names resolve, and the controller port answers. Restarting the controller Pods does not stop the elections.

The instance data volumes come from a network-backed StorageClass, such as Ceph RBD, with high disk latency or low I/O throughput.

## Root Cause

### Cause 1: KRaft controllers run on network storage that is too slow for them

In KRaft mode the controllers keep the cluster metadata in a Raft quorum, and each controller writes that metadata log to its own volume. KRaft relies on the page cache being flushed to disk. When the volume is network storage with high latency and low I/O performance, these flushes are slow, the controllers miss the quorum timing, and they keep resigning and re-electing a leader. While no controller is active, broker heartbeats fail with `NotControllerException`, and clients see connection errors.

Kafka in KRaft mode can run on Ceph, but Ceph RBD has not been validated for Kafka, and Ceph is not recommended for KRaft in production. Production use needs disks whose performance meets Kafka's stability requirements, for example local storage provided by TopoLVM.

## Resolution

### Cause 1: KRaft controllers run on network storage that is too slow for them

1. Confirm the signature with Diagnostic Steps 1 to 4: the elections continue, the network checks pass, and the controller and broker volumes come from a network-backed StorageClass.

2. Test the storage. Run an I/O-sensitive test on a volume from the same StorageClass (Diagnostic Step 5). If other I/O-heavy workloads on the same StorageClass also fail to come up or stay unstable, the storage is the limit, not Kafka. Have the storage owner check the latency and throughput of the backing storage.

3. Move the instance to storage that meets Kafka's performance needs. For production, use local storage such as a TopoLVM StorageClass:

   1. Create a new Kafka instance with the same Kafka version and the same specification, and select the local StorageClass for its volumes.
   2. Check that the new instance stays stable: its controller log no longer shows the repeated `ResignedState` and `NotControllerException` lines, and the epoch stops climbing.
   3. Move producers and consumers to the new instance, and move the data you need with your Kafka data migration procedure.

   > **Warning:** Moving clients to a new instance changes the bootstrap address that applications use, and records still on the old instance are not moved automatically. Do this only after the new instance has run stably, in a maintenance window agreed with the application owners. Keep the old instance until every client is confirmed on the new one; to roll back, point the clients back to the old instance.

4. If the instance has to stay on network storage, it can only be used outside production unless the storage owner can show that the disk performance meets Kafka's stability requirements.

## Diagnostic Steps

1. Confirm the instance runs in KRaft mode and find its controller and broker Pods:

   ```bash
   kubectl -n <namespace> get pods -o wide | grep <instance>
   ```

   Expected for this cause: separate `controller` Pods next to the broker Pods, all `Running`.

2. Read the controller log and look for the election loop:

   ```bash
   kubectl -n <namespace> logs <controller-pod> --tail=500 | grep -E 'ResignedState|Unattached|NotControllerException|Did not receive fetch request|leader is \(none\)'
   ```

   Expected: the lines in the Issue section repeat, with a new and growing epoch each time.

3. Rule out the network between the controllers:

   ```bash
   kubectl -n <namespace> exec <controller-pod> -- ping -c 5 <other-controller-pod-ip>
   kubectl -n <namespace> exec <controller-pod> -- nslookup <other-controller-pod>.<instance>-kafka-brokers
   kubectl -n <namespace> exec <controller-pod> -- curl -s <instance>-kafka-brokers.<namespace>.svc.cluster.local:9090
   ```

   Expected for this cause: no packet loss, the names resolve, and `curl` returns `curl: (1) Received HTTP/0.9 when not allowed`, which means the port is reachable. If `ping` loses packets or names do not resolve, the cause is the network, not this article. Use `getent hosts` if the image has no `nslookup`.

4. Identify the StorageClass behind the instance volumes:

   ```bash
   kubectl -n <namespace> get pvc | grep <instance>
   kubectl get storageclass <storageclass> -o jsonpath='{.provisioner}{"\n"}'
   ```

   Expected for this cause: a network-storage provisioner such as Ceph RBD (a name ending in `rbd.csi.ceph.com`), not a local-storage provisioner such as TopoLVM.

5. Measure synchronous write latency on a volume of the same StorageClass. Create a test Pod with a PVC from that StorageClass mounted at `/data`, then run:

   ```bash
   kubectl -n <namespace> exec <test-pod> -- dd if=/dev/zero of=/data/ddtest bs=4k count=2000 oflag=dsync
   kubectl -n <namespace> exec <test-pod> -- rm -f /data/ddtest
   ```

   Compare the reported throughput with the same test on a local-storage volume. Synchronous writes that are many times slower on the network StorageClass support this cause. Delete the test Pod and PVC afterwards.

6. Check the memory use of the controller containers as a separate item:

   ```bash
   kubectl -n <namespace> top pod | grep <instance>
   ```

   If a controller runs close to its memory limit, raise its memory as well. This is a separate check; restarting the controllers does not stop the elections while the storage is too slow.
