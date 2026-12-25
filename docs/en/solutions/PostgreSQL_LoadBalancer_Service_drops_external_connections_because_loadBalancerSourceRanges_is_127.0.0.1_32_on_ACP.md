---
kind:
  - Troubleshooting
products:
  - Alauda Application Services
ProductsVersion: []
---

# PostgreSQL LoadBalancer Service drops external connections because loadBalancerSourceRanges is 127.0.0.1/32 on ACP

## Issue

Clients outside the cluster cannot connect to a PostgreSQL instance through its LoadBalancer address. `telnet <loadbalancer-ip> 5432` from another cluster or from a business network does not connect, while the instance itself is healthy.

The Service of the instance carries the field `spec.loadBalancerSourceRanges` with the value `127.0.0.1/32`. Removing or changing that field directly on the Service does not help: the value comes back shortly after the edit.

## Root Cause

### Cause 1: the allowedSourceRanges of the PostgreSQL CR defaults to 127.0.0.1/32

`loadBalancerSourceRanges` is the source-address allowlist of a Kubernetes `LoadBalancer` Service: only clients whose address is in one of the listed CIDRs are let through, and the rest is dropped. kube-proxy enforces it on every node (in IPVS mode through the `KUBE-LOAD-BALANCER-SOURCE-CIDR` ipset).

The PostgreSQL operator owns this Service and writes its `loadBalancerSourceRanges` from `spec.allowedSourceRanges` of the `postgresql` custom resource. When `allowedSourceRanges` is not set, the operator uses `127.0.0.1/32`, which lets no external client in. Because the operator reconciles the Service from the CR, a manual edit of the Service is reverted. The value has to be changed in the CR.

## Resolution

### Cause 1

1. Back up the CR and the Service, and confirm the values:

   ```bash
   kubectl -n <namespace> get postgresql <cluster-name> -o yaml > pg-cr-before.yaml
   kubectl -n <namespace> get svc <cluster-name> -o yaml > svc-before.yaml
   kubectl -n <namespace> get postgresql <cluster-name> -o jsonpath='{.spec.allowedSourceRanges}{"\n"}'
   kubectl -n <namespace> get svc <cluster-name> -o jsonpath='{.spec.type}{" "}{.spec.loadBalancerSourceRanges}{"\n"}'
   ```

   Expected for this cause: the CR shows no value or `["127.0.0.1/32"]`, and the Service shows `LoadBalancer ["127.0.0.1/32"]`.

2. Before opening access, check that the database accepts the new clients: `pg_hba` must allow their addresses, and `max_connections` must leave room for the additional connections.

3. Set `allowedSourceRanges` in the CR to the CIDRs of the networks that need access. Validate the patch with a server-side dry run first:

   > **Warning:** This opens the PostgreSQL port to every address in the listed CIDRs. List only the client networks that need access. Avoid `0.0.0.0/0`; if you use it for a short test, replace it with the client networks at once. Rollback: patch `allowedSourceRanges` back to `["127.0.0.1/32"]`, or restore it from `pg-cr-before.yaml`.

   ```bash
   kubectl -n <namespace> patch postgresql <cluster-name> --type=merge --dry-run=server \
     -p '{"spec":{"allowedSourceRanges":["<client-cidr>"]}}'
   kubectl -n <namespace> patch postgresql <cluster-name> --type=merge \
     -p '{"spec":{"allowedSourceRanges":["<client-cidr>"]}}'
   ```

4. Check that the operator has processed the change and that the Service now carries the new list, and stays that way:

   ```bash
   kubectl -n <namespace> get postgresql <cluster-name> \
     -o jsonpath='gen={.metadata.generation} observed={.status.observedGeneration}{"\n"}'
   kubectl -n <namespace> get svc <cluster-name> -o jsonpath='{.spec.loadBalancerSourceRanges}{"\n"}'
   ```

   Expected: `gen` and `observed` are equal, and the Service lists `<client-cidr>` instead of `127.0.0.1/32`.

5. Test from a client in one of the allowed networks:

   ```bash
   telnet <loadbalancer-ip> 5432
   ```

To return to the restrictive default, either patch `allowedSourceRanges` back to `["127.0.0.1/32"]` or remove the field, which makes the operator fall back to `127.0.0.1/32`:

```bash
kubectl -n <namespace> patch postgresql <cluster-name> --type=json \
  -p '[{"op":"remove","path":"/spec/allowedSourceRanges"}]'
```

## Diagnostic Steps

1. Compare the CR and the Service (step 1 of the Resolution). A Service value of `127.0.0.1/32` that matches the CR, or a CR without the field, is this cause. If the Service lists the client network and connections still fail, the allowlist is not the problem; check `pg_hba` and the network path.

2. Edit the Service and read it again after a short while. A value that returns to `127.0.0.1/32` shows that the operator manages it and that the CR is the place to change it.

3. On a cluster where kube-proxy runs in IPVS mode, check on each node that the ipset contains the load balancer address together with the client CIDR after the change:

   ```bash
   ipset list KUBE-LOAD-BALANCER-SOURCE-CIDR | grep <loadbalancer-ip>
   ```

   Expected: an entry that combines `<loadbalancer-ip>`, port `5432` and `<client-cidr>`. With only `127.0.0.1/32` listed for that address, external clients are dropped.
