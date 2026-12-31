---
products:
  - Alauda Application Services
kind:
  - Solution
ProductsVersion:
  - '4.1,4.2,4.3,4.4'
id: KB260700056
---

<!--
  Authoring model (oss-operator-factory): this guide is authored ONCE by hand. On later
  Nacos releases, only the slots fenced with `factory:auto:*` markers below are updated by
  the factory pipeline (version, supported versions, operand image tags, known limitations).
  Do NOT hand-edit inside a factory:auto block — those are regenerated from component.yaml /
  release evidence. Prose outside the markers is human-owned and preserved across releases.
-->

# Alauda support for Nacos — Installation Guide

## Overview

**Nacos** (listed in OperatorHub as **Alauda support for Nacos**) packages the open-source
[Nacos](https://nacos.io/) platform — Alibaba's dynamic service discovery, configuration
management, and service management platform — as an Operator for Alauda Container Platform (ACP).

Install the Operator once per cluster from **OperatorHub**, then deploy a `Nacos` instance from the
ACP **Catalog** (App Market) UI or with `kubectl`. The Operator reconciles each `Nacos` custom
resource into a Nacos `StatefulSet` and `Service` (`nacos-cs`), with sensible defaults for a
ready-to-use **standalone** instance backed by **embedded** storage.

This guide explains how to:

1. Install the Nacos Operator from **OperatorHub**.
2. Create a `Nacos` instance from the **Catalog (App Market)** UI or via `kubectl`.
3. Configure persistence, service exposure, authentication, and external MySQL.
4. Run a complete set of verification test cases (health, Web Console & authentication, config
   CRUD, service discovery, and restart persistence).

### Supported Versions

<!-- factory:auto:supported-versions BEGIN -->
| Item | Version |
|------|---------|
| ACP | 4.1, 4.2, 4.3, 4.4 |
| Architectures | amd64 (x86_64), arm64 |
| Alauda support for Nacos (bundle) | v3.0.1 |
| Nacos server (operand) | v3.0.1 (`docker.io/nacos/nacos-server:v3.0.1`, multi-arch) |
| Upstream chart | `nacos-group/nacos-k8s` `/helm` @ `1b98fe67a4b2` (appVersion 3.0.1) |
<!-- factory:auto:supported-versions END -->

> **Networking:** This release is validated on both IPv4 and IPv6 clusters. Release testing covered
> ACP 4.3 on amd64/IPv6 and ACP 4.1–4.2 on arm64/IPv4 (plus arm64/IPv6 on ACP 4.2); other
> architecture × IP-stack combinations (including dual-stack) are expected to work.

## Prerequisites

- **Cluster administrator (one-time Operator install):**
  - An ACP cluster at one of the supported versions above with `cluster-admin` access.
  - The Nacos Operator package available in the target cluster's **OperatorHub**. If it is not
    uploaded yet, push the self-contained plugin package with the `violet` CLI (downloaded from
    **App Store > App Onboarding**, matching your ACP version):
    ```bash
    violet push <nacos-operator-plugin-package>.tgz \
      --platform-address="https://<acp-console>" \
      --platform-username="<user>" --platform-password="<password>" \
      --clusters="<target-cluster>"
    ```
- **Project user (creating a Nacos instance):**
  - Access to a target **Project**, **Cluster**, and **Namespace** where the Nacos Operator is
    installed (AllNamespaces mode in `operators`, or in your namespace).
  - A dynamic `StorageClass` if you plan to enable PVC persistence.
  - (Optional) `kubectl` configured against the target cluster for CLI deployment and API test
    cases.

## Install the Operator

1. In the ACP Console, go to **Administrator > Marketplace > OperatorHub**, select the target
   cluster, search for **Nacos** (**Alauda support for Nacos**), and click **Install**.
2. Keep the default channel (`alpha`), select the installation mode (recommended: all namespaces
   in `operators` so project users can create instances from the Catalog), and confirm. The platform
   creates a `Subscription` and approves the `InstallPlan`.

### Verify the Operator

```bash
# The CSV should reach the Succeeded phase
kubectl -n <operator-namespace> get csv | grep nacos-operator

# The operator controller Deployment should be Available
kubectl -n <operator-namespace> get deploy | grep nacos-operator
```

Expected: `nacos-operator.v3.0.1` is in phase `Succeeded`, and the controller Deployment reports
`1/1` ready.

## Deploy a Nacos Instance

You can create a `Nacos` instance either from the **Catalog (App Market)** UI (recommended for
project developers and non-admin users) or with `kubectl`.

> [!IMPORTANT]
> **One Nacos instance per namespace:** The Nacos chart creates a fixed Service named `nacos-cs`
> (and `nacos-hs` in cluster mode). Deploy at most **one** `Nacos` instance per namespace to avoid
> Service name collisions.

### Option A: Create from the Catalog (App Market) UI

1. In the ACP Console, switch to **Container Platform** and select your target **Project**,
   **Cluster**, and **Namespace**.
2. Open **Catalog** (the App Market page, also reachable via **Applications > Applications >
   Create > Create from Catalog**).
3. Find **Nacos** (**Alauda support for Nacos**) under Operator-backed applications and click
   **Create** (or **Deploy**).
4. Configure the form fields (or switch to the **YAML** tab to edit the manifest directly):
   - **Name**: Instance name (default: `nacos`).
     - If the name contains `nacos` (for example `nacos` or `my-nacos`), the StatefulSet and pod
       are named `<name>` and `<name>-0`. Otherwise they are named `<name>-nacos` and
       `<name>-nacos-0`.
   - **Topology**: Keep **Mode** = `standalone` and **Replicas** = `1` for quick start. For
     `cluster` mode, set **Replicas** ≥ `3` (odd) and configure external MySQL first.
   - **Storage**: Keep **Storage Type** = `embedded` for standalone quick start. If switching to
     `mysql`, complete [External MySQL Prerequisites](#external-mysql-prerequisites) before clicking
     **Create**.
   - **Persistence**: Toggle **Enable PVC** on and select a **StorageClass** (for example
     `sc-topolvm` or `ceph-rbd`) if you want embedded configuration data and console credentials to
     survive pod restarts. Leaving it off uses ephemeral `emptyDir` storage.
   - **Service**:
     - Default **Service Type** is `NodePort` with **NodePort** = `30000`.
     - **Shared-cluster note:** `NodePort` pins port `7848` (`old-raft-rpc`) to `30000`, while
       `8848` (`http`) and `8080` (`console`) receive auto-assigned NodePorts. If another Nacos
       instance already uses NodePort `30000` on the same cluster, either change **NodePort** to an
       unused port (`30000–32767`) or set **Service Type** to `ClusterIP` and expose Nacos through
       your own Gateway/Ingress.
   - **Resources (Advanced)**: Default requests are `500m` CPU / `2Gi` memory; adjust to fit your
     namespace quota.
   - **Security (Advanced)**: Override **Auth Token** in production with your own base64-encoded
     secret (at least 32 decoded bytes; see the security note below).
5. Click **Create**. ACP opens **Applications > Operator Backed Apps**, where you can watch the
   instance reconcile.

### Option B: Create with `kubectl`

Create a target namespace and apply a `Nacos` custom resource:

```bash
export NAMESPACE=nacos-demo
kubectl create namespace ${NAMESPACE}
```

**Minimal standalone (ephemeral `emptyDir`, `NodePort`):**

```yaml
apiVersion: nacos-operator.alauda.io/v1
kind: Nacos
metadata:
  name: nacos
  namespace: nacos-demo
spec: {}   # defaults: standalone, embedded storage, persistence off, NodePort
```

**Recommended standalone for shared clusters (PVC persistence enabled, `ClusterIP` or custom NodePort):**

```yaml
apiVersion: nacos-operator.alauda.io/v1
kind: Nacos
metadata:
  name: nacos
  namespace: nacos-demo
spec:
  global:
    mode: standalone
  nacos:
    replicaCount: 1
    storage:
      type: embedded
  persistence:
    enabled: true
    data:
      storageClassName: <your-storageclass>
      resources:
        requests:
          storage: 5Gi
  service:
    type: NodePort          # or ClusterIP on shared clusters
    nodePort: 30000         # pins port 7848 (old-raft-rpc); change if 30000 is already taken
```

Apply the manifest:

```bash
kubectl apply -f nacos.yaml
```

### Wait for Nacos to Become Ready

```bash
export NAMESPACE=nacos-demo
export STS=nacos            # <cr-name> if it contains "nacos", else <cr-name>-nacos

kubectl -n ${NAMESPACE} rollout status statefulset/${STS} --timeout=600s
kubectl -n ${NAMESPACE} get pods,pvc,svc
```

> [!NOTE]
> The chart's `startupProbe` waits **180 seconds** (`initialDelaySeconds: 180`) before its first
> readiness check, so expect **3–5 minutes** (longer if PVC provisioning is slow) for the pod to
> transition to `1/1 Running`.

Expected: `${STS}-0` is `1/1 Running` (and `data-${STS}-0` is `Bound` when persistence is enabled),
and Service `nacos-cs` exposes these ports:

| Port | Name | Purpose | NodePort behavior (when `service.type=NodePort`) |
|------|------|---------|--------------------------------------------------|
| 8848 | `http` | Nacos server — SDK, config & naming client APIs | Auto-assigned |
| 8080 | `console` | Nacos 3.x Web Console & `/v3/console/health/*` | Auto-assigned |
| 9848 / 9849 | `client-rpc` / `raft-rpc` | gRPC client & Raft RPC | Auto-assigned |
| 9080 | `mcp` | MCP endpoint | Auto-assigned |
| 7848 | `old-raft-rpc` | Legacy Raft RPC | Pinned to `spec.service.nodePort` (default `30000`) |

## Verification and Test Cases

Run the test cases below after your Nacos instance reaches `1/1 Running`. Set your environment
variables once:

```bash
export NAMESPACE=nacos-demo
export POD=nacos-0
export SVC="nacos-cs.${NAMESPACE}.svc.cluster.local"
```

If you exposed Nacos via `NodePort`, resolve a cluster node IP and the assigned console/HTTP ports:

```bash
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
case "$NODE_IP" in *:*) HOST="[$NODE_IP]" ;; *) HOST="$NODE_IP" ;; esac
CONSOLE_PORT=$(kubectl -n ${NAMESPACE} get svc nacos-cs -o jsonpath='{.spec.ports[?(@.name=="console")].nodePort}')
HTTP_PORT=$(kubectl -n ${NAMESPACE} get svc nacos-cs -o jsonpath='{.spec.ports[?(@.name=="http")].nodePort}')
echo "Console URL: http://${HOST}:${CONSOLE_PORT}/"
echo "Server HTTP: http://${HOST}:${HTTP_PORT}"
```

> [!TIP]
> If `service.type` is `ClusterIP` (or node IPs are not directly reachable from your workstation),
> run `kubectl -n ${NAMESPACE} port-forward svc/nacos-cs 8080:8080 8848:8848` and use
> `HOST=127.0.0.1`, `CONSOLE_PORT=8080`, `HTTP_PORT=8848` for the external commands below.

### Test Case 1: Health, Server State, and Service Endpoints

Verify that the `nacos-cs` Service has ready endpoints and that the Nacos 3.x readiness, liveness,
and server-state endpoints respond cleanly:

```bash
# 1. Confirm Service endpoints are populated
kubectl -n ${NAMESPACE} get endpoints nacos-cs

# 2. Readiness and liveness probes (expect HTTP 200 and {"code":0,"message":"success","data":"ok"})
curl -s -w " (HTTP %{http_code})\n" "http://${HOST}:${CONSOLE_PORT}/v3/console/health/readiness"
curl -s -w " (HTTP %{http_code})\n" "http://${HOST}:${CONSOLE_PORT}/v3/console/health/liveness"

# 3. Server state (expect HTTP 200 with "version":"3.0.1" and "startup_mode":"standalone")
curl -s -w " (HTTP %{http_code})\n" "http://${HOST}:${CONSOLE_PORT}/v3/console/server/state"
```

**Pass criteria:**
- `endpoints/nacos-cs` lists the pod IP.
- Readiness and liveness return `HTTP 200` with `"data":"ok"`.
- Server state returns `HTTP 200` showing `"version":"3.0.1"` and your expected `startup_mode`.

### Test Case 2: Web Console Access and Admin Authentication

> [!IMPORTANT]
> **Nacos 3.x changes vs. Nacos 2.x:**
> 1. The Web Console is served at the **root path** `http://${HOST}:${CONSOLE_PORT}/` (not
>    `/nacos/`, which returns `HTTP 500`).
> 2. There is **no default `nacos`/`nacos` password**. On a fresh instance, the `nacos` admin user
>    does not exist yet and must be initialized on first visit in the browser or via the admin init
>    API below.

1. **Browser check:** Open `http://${HOST}:${CONSOLE_PORT}/` in a browser. On first visit, set an
   administrator password for user `nacos`, then sign in and confirm the Console dashboard loads.
2. **CLI / API check (including negative auth control):**

```bash
# Confirm root console page serves HTTP 200
curl -s -o /dev/null -w "Console /: HTTP %{http_code}\n" "http://${HOST}:${CONSOLE_PORT}/"

# Initialize the admin user once (skip if you already initialized it in the browser)
export NACOS_ADMIN_PASS='NacosDemo@2026'
curl -s -w " (HTTP %{http_code})\n" -X POST \
  "http://${HOST}:${CONSOLE_PORT}/v3/auth/user/admin" \
  -d "password=${NACOS_ADMIN_PASS}"

# Log in and extract the JWT access token
TOKEN=$(curl -s -X POST "http://${HOST}:${CONSOLE_PORT}/v3/auth/user/login" \
  -d "username=nacos&password=${NACOS_ADMIN_PASS}" | jq -r '.accessToken')
echo "Token length: ${#TOKEN}"

# Positive check: authenticated v3 Console API call (expect HTTP 200, "code":0)
curl -s -w " (HTTP %{http_code})\n" \
  "http://${HOST}:${CONSOLE_PORT}/v3/console/cs/config/list?pageNo=1&pageSize=10&accessToken=${TOKEN}"

# Negative control: invalid token must be rejected (expect HTTP 403)
curl -s -w " (HTTP %{http_code})\n" \
  "http://${HOST}:${CONSOLE_PORT}/v3/console/cs/config/list?pageNo=1&pageSize=10&accessToken=invalid"
```

**Pass criteria:**
- `/` returns `HTTP 200`.
- Login returns a non-empty `accessToken`, the authenticated config-list request returns `HTTP 200`,
  and the invalid-token control returns `HTTP 403`.

### Test Case 3: Configuration Management (Create, Read, Update, Delete)

Exercise the config client API against `nacos-cs.<namespace>.svc.cluster.local:8848`. Running
`curl` via `kubectl exec` inside the Nacos pod requires no external probe image (works on
air-gapped and IPv6-only clusters) and tests Service DNS and routing end to end:

```bash
kubectl -n ${NAMESPACE} exec ${POD} -- sh -c "
set -e
# Create -> expect: true (HTTP 200)
curl -s -w ' (HTTP %{http_code})\n' -X POST 'http://${SVC}:8848/nacos/v1/cs/configs' \
  -d 'dataId=demo.properties&group=DEFAULT_GROUP&content=env=dev'
sleep 1

# Read -> expect: env=dev (HTTP 200)
curl -s -w ' (HTTP %{http_code})\n' \
  'http://${SVC}:8848/nacos/v1/cs/configs?dataId=demo.properties&group=DEFAULT_GROUP'

# Update -> expect: true (HTTP 200), then read back -> env=prod (HTTP 200)
curl -s -w ' (HTTP %{http_code})\n' -X POST 'http://${SVC}:8848/nacos/v1/cs/configs' \
  -d 'dataId=demo.properties&group=DEFAULT_GROUP&content=env=prod'
sleep 1
curl -s -w ' (HTTP %{http_code})\n' \
  'http://${SVC}:8848/nacos/v1/cs/configs?dataId=demo.properties&group=DEFAULT_GROUP'

# Delete -> expect: true (HTTP 200)
curl -s -w ' (HTTP %{http_code})\n' -X DELETE \
  'http://${SVC}:8848/nacos/v1/cs/configs?dataId=demo.properties&group=DEFAULT_GROUP'
sleep 1

# Negative control: deleted config -> expect: HTTP 404 (config data not exist)
curl -s -w ' (HTTP %{http_code})\n' \
  'http://${SVC}:8848/nacos/v1/cs/configs?dataId=demo.properties&group=DEFAULT_GROUP'
"
```

> [!NOTE]
> If the pod-to-own-Service-ClusterIP path does not converge (some CNIs lack hairpin support),
> replace `${SVC}` with `localhost` to confirm Nacos itself is healthy while investigating Service
> routing.

**Pass criteria:** Create/Update/Delete return `true (HTTP 200)`, reads match `env=dev` then
`env=prod`, and the post-delete read returns `HTTP 404`.

### Test Case 4: Service Discovery (Register, List, Deregister)

Verify service registration, discovery lookup, and deregistration through `nacos-cs`:

```bash
kubectl -n ${NAMESPACE} exec ${POD} -- sh -c "
set -e
# Register -> expect: ok (HTTP 200)
curl -s -w ' (HTTP %{http_code})\n' -X POST 'http://${SVC}:8848/nacos/v1/ns/instance' \
  -d 'serviceName=demo-svc&ip=10.0.0.1&port=8080'
sleep 1

# Discover -> expect: hosts[] containing 10.0.0.1:8080 with healthy=true (HTTP 200)
curl -s -w ' (HTTP %{http_code})\n' \
  'http://${SVC}:8848/nacos/v1/ns/instance/list?serviceName=demo-svc'

# Deregister -> expect: ok (HTTP 200)
curl -s -w ' (HTTP %{http_code})\n' -X DELETE \
  'http://${SVC}:8848/nacos/v1/ns/instance?serviceName=demo-svc&ip=10.0.0.1&port=8080'
sleep 1

# Negative control: list after deregister -> expect: \"hosts\":[] (HTTP 200)
curl -s -w ' (HTTP %{http_code})\n' \
  'http://${SVC}:8848/nacos/v1/ns/instance/list?serviceName=demo-svc'
"
```

**Pass criteria:** Register and deregister return `ok (HTTP 200)`, the first list contains
`10.0.0.1:8080` (`"healthy":true`), and the post-deregister list returns `"hosts":[]`.

### Test Case 5: Persistence and Recovery Across Pod Restart

Verify that Nacos recovers cleanly after a pod restart — and, when `persistence.enabled: true`,
that embedded configuration data and the initialized admin password survive on the PVC:

```bash
# 1. Publish a sentinel config before restart
kubectl -n ${NAMESPACE} exec ${POD} -- curl -s -w " (HTTP %{http_code})\n" -X POST \
  "http://${SVC}:8848/nacos/v1/cs/configs" \
  -d 'dataId=persist-check.properties&group=DEFAULT_GROUP&content=survived=true'

# 2. Record the current pod UID and delete the pod
OLD_UID=$(kubectl -n ${NAMESPACE} get pod ${POD} -o jsonpath='{.metadata.uid}')
kubectl -n ${NAMESPACE} delete pod ${POD}

# 3. Wait for the StatefulSet to recreate the pod and pass startupProbe (~3-5 min)
kubectl -n ${NAMESPACE} rollout status statefulset/${STS} --timeout=600s
NEW_UID=$(kubectl -n ${NAMESPACE} get pod ${POD} -o jsonpath='{.metadata.uid}')
echo "Pod UID changed: ${OLD_UID} -> ${NEW_UID}"

# 4. Read the sentinel config back
kubectl -n ${NAMESPACE} exec ${POD} -- curl -s -w " (HTTP %{http_code})\n" \
  "http://${SVC}:8848/nacos/v1/cs/configs?dataId=persist-check.properties&group=DEFAULT_GROUP"

# 5. Clean up the sentinel config
kubectl -n ${NAMESPACE} exec ${POD} -- curl -s -X DELETE \
  "http://${SVC}:8848/nacos/v1/cs/configs?dataId=persist-check.properties&group=DEFAULT_GROUP"
```

**Pass criteria:**
- **With `persistence.enabled: true`:** `NEW_UID != OLD_UID`, step 4 returns `survived=true (HTTP 200)`,
  and the `nacos` admin login from Test Case 2 still succeeds without re-initializing.
- **With `persistence.enabled: false` (`emptyDir`):** `NEW_UID != OLD_UID`, step 4 returns
  `HTTP 404` (expected for ephemeral storage), and Test Cases 1, 3, and 4 pass on the fresh pod.

## Configuration Reference

The `Nacos` custom resource `spec` maps directly to the Nacos Helm chart `values.yaml`. The ACP
Catalog form exposes the main settings below; you can also set any value in the YAML view:

| Group | CR path | Notes |
|-------|---------|-------|
| Topology | `global.mode`, `nacos.replicaCount` | `standalone` (default) or `cluster`. **Cluster mode requires `nacos.replicaCount` ≥ 3 and external MySQL storage** (see Storage), and is subject to the limitations below |
| Storage | `nacos.storage.type`, `nacos.storage.db.*` | `embedded` (default; standalone only) or external `mysql` (`nacos.storage.db.{host,port,name,username,password,param}`) — required for cluster mode; **requires manual schema initialization** (see [External MySQL Prerequisites](#external-mysql-prerequisites)) |
| Persistence | `persistence.enabled`, `persistence.data.storageClassName`, `persistence.data.resources.requests.storage` | Retain embedded data and console users across pod restarts |
| Service | `service.type`, `service.nodePort` | `NodePort` (default) or `ClusterIP` + your own Gateway/Ingress. `service.nodePort` (default `30000`) pins port `7848` (`old-raft-rpc`); `8848` and `8080` are auto-assigned |
| Resources | `resources.requests.cpu`, `resources.requests.memory` | Server container requests (form defaults: `500m` / `2Gi`) |
| Security | `nacos.authToken` | **Override in production** — see below |

> [!IMPORTANT]
> Nacos server 3.x enables its auth plugin by default and initializes the JWT signing key from
> `nacos.authToken`, which must base64-decode to **≥ 32 bytes**. Because an empty or invalid token
> prevents Nacos from starting, this Operator ships a **public placeholder** token so a default
> instance boots out of the box. **In production, override `nacos.authToken`** (Catalog form
> **Security > Auth Token**, or `spec.nacos.authToken`) with your own value (for example,
> `openssl rand -base64 32`). Note that v1 client open-APIs (`/nacos/v1/cs`, `/nacos/v1/ns`) stay
> open in the default configuration, matching upstream chart behavior.

### Persistence (optional)

Standalone + embedded storage uses an `emptyDir` by default, so embedded Derby data does not survive
a pod restart. To retain data across restarts, enable persistence with a `StorageClass` (note: a
StatefulSet's `volumeClaimTemplates` are immutable, so enable persistence when creating the
instance, or delete and recreate the `Nacos` resource if changing it later):

```yaml
apiVersion: nacos-operator.alauda.io/v1
kind: Nacos
metadata:
  name: nacos
  namespace: nacos-demo
spec:
  persistence:
    enabled: true
    data:
      storageClassName: <your-sc>
      resources:
        requests:
          storage: 5Gi
```

### External MySQL Prerequisites

> [!IMPORTANT]
> Unlike earlier Alauda Nacos 2.x Helm charts, the upstream `nacos-group/nacos-k8s` chart managed by
> this Operator does **not** include a database schema-initialization container or Job. You **must**
> create the database and import the Nacos 3.x SQL schema **before** creating a `Nacos` CR with
> `nacos.storage.type: mysql`. Starting Nacos against an empty database fails at startup with
> `[migrate] config_info namespace migrate pre check failed`.

1. **Create the database and a dedicated MySQL user** with full privileges on that database:

   ```sql
   CREATE DATABASE IF NOT EXISTS nacos DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   CREATE USER IF NOT EXISTS 'nacos'@'%' IDENTIFIED BY '<strong-password>';
   GRANT ALL PRIVILEGES ON nacos.* TO 'nacos'@'%';
   FLUSH PRIVILEGES;
   ```

2. **Initialize the Nacos 3.0.1 schema** against that database before deploying the `Nacos` CR:
   - Online environments: download `distribution/conf/mysql-schema.sql` from the matching upstream
     release tag (`https://github.com/alibaba/nacos/blob/3.0.1/distribution/conf/mysql-schema.sql`)
     and import it:
     ```bash
     mysql -h <mysql-host> -P <mysql-port> -u nacos -p nacos < mysql-schema.sql
     ```
   - Air-gapped environments: `/home/nacos/conf/mysql-schema.sql` is also bundled inside the
     `nacos-server:v3.0.1` container image.

3. **Check `nacos.storage.db.param` for MySQL 8.x.** The chart defaults `nacos.storage.db.param` to
   `characterEncoding=utf8&connectTimeout=1000&socketTimeout=3000&autoReconnect=true&useSSL=false`.
   When connecting to MySQL 8.x (`caching_sha2_password`) with `useSSL=false`, JDBC fails with
   `Public Key Retrieval is not allowed` unless you append `allowPublicKeyRetrieval=true` (or enable
   TLS / use `mysql_native_password`):

   ```yaml
   apiVersion: nacos-operator.alauda.io/v1
   kind: Nacos
   metadata:
     name: nacos
     namespace: nacos-demo
   spec:
     global:
       mode: cluster
     nacos:
       replicaCount: 3
       authToken: "<your-base64-secret-at-least-32-decoded-bytes>"
       storage:
         type: mysql
         db:
           host: "<mysql-host>"
           port: 3306
           name: nacos
           username: nacos
           password: "<strong-password>"
           param: "characterEncoding=utf8&connectTimeout=1000&socketTimeout=3000&autoReconnect=true&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC"
   ```

## Known Limitations

<!-- factory:auto:known-limitations BEGIN -->
- **Server version follows the official chart (3.0.1).** The official `nacos-group/nacos-k8s` chart
  declares `appVersion: 3.0.1`; newer upstream server versions (3.2.x) will be picked up in a later
  plugin release published to the Marketplace.
- **Release validation is standalone-focused; cluster mode is not exercised in this release.**
  Cluster mode (`global.mode: cluster`) requires `nacos.replicaCount` ≥ 3 **and** external MySQL
  storage (embedded storage is standalone-only), and release testing covered the standalone
  topology.
- **Cluster mode on arm64 is a known limitation.** The chart's `peer-finder` init image
  (`nacos/nacos-peer-finder-plugin:1.1`) is **amd64-only**, and it is rendered only when
  `global.mode: cluster`. Standalone (the default) does not use it, so it is unaffected.
- **One instance per namespace.** The chart uses fixed Service names (`nacos-cs`, and `nacos-hs` in
  cluster mode), so deploy at most one `Nacos` resource per namespace.
- **Production must override the default Auth Token** (see the Security note above) — the shipped
  placeholder is public.
<!-- factory:auto:known-limitations END -->

## Cleanup

Delete the `Nacos` resource **before** uninstalling the Operator (otherwise finalizer cleanup on the
`Nacos` resource cannot complete):

```bash
kubectl delete nacos nacos -n ${NAMESPACE}
# If persistence was enabled, delete any retained PVC if you no longer need the data:
kubectl delete pvc -n ${NAMESPACE} -l app.kubernetes.io/name=nacos
kubectl delete namespace ${NAMESPACE}

# (Admin only) Uninstall the Operator from Administrator > Marketplace > OperatorHub > Installed, or:
kubectl -n <operator-namespace> delete subscription nacos-operator
kubectl -n <operator-namespace> delete csv nacos-operator.v3.0.1
```

## FAQ

**Q: Browsing `http://<host>:<console-port>/nacos/` returns `HTTP 500`, or logging in with `nacos`/`nacos` returns `User nacos not found`.**
In Nacos 3.x, the Web Console is served at the root path `http://<host>:<console-port>/` (not
`/nacos/`), and the `nacos` admin user is not pre-created. Open `/` in a browser to initialize the
`nacos` admin password, or call `POST /v3/auth/user/admin` (see
[Test Case 2](#test-case-2-web-console-access-and-admin-authentication)).

**Q: Creating a second Nacos instance fails with `provided port is already allocated` on port `30000`.**
By default, `service.type` is `NodePort` and `service.nodePort` pins port `7848` (`old-raft-rpc`) to
`30000`. Either set `service.type: ClusterIP` or specify a different unused `service.nodePort`
(`30000–32767`) for the second instance (and place each instance in its own namespace so `nacos-cs`
does not collide).

**Q: The Nacos pod fails to start with `java.lang.Exception: [migrate] config_info namespace migrate pre check failed`.**
Reaching `ConfigMigrateService` means Nacos connected to MySQL, but the startup pre-check query
against `config_info` failed on all retries. Container stdout (`kubectl logs`) only prints this
outer exception — inspect `/home/nacos/logs/nacos.log` inside the container (or mounted PVC) for the
underlying SQL or conflict message. The two typical causes are:
1. **Uninitialized MySQL schema (most common on a fresh install):** the `config_info` table does not
   exist (or the DB user lacks `SELECT` privileges). Import Nacos 3.0.1's `mysql-schema.sql` first
   (see [External MySQL Prerequisites](#external-mysql-prerequisites)), then restart the pod.
2. **Reusing or upgrading an existing Nacos 2.x database:** Nacos 3.x migrates the empty default
   namespace (`tenant_id = ''`) to `'public'`. If `config_info` contains conflicting rows with the
   same `(data_id, group_id)` under both `tenant_id = ''` and `tenant_id = 'public'`, resolve the
   duplicates and ensure 3.x schema tables (such as `config_info_gray`) are present before restarting.

**Q: The Nacos pod is in `CrashLoopBackOff` right after install.**
Check the logs for `IllegalArgumentException: the length of secret key must ... >= 32 bytes`. That
means `nacos.authToken` was set to an invalid (too-short / `nil`) value. Leave it unset to use the
default in non-production, or supply a base64-encoded value that decodes to at least 32 bytes.

**Q: The Nacos pod is stuck in `ImagePullBackOff`.**
The plugin `.tgz` package is self-contained and bundles the required images, which `violet push`
loads into the platform registry automatically. An `ImagePullBackOff` usually indicates an
incomplete package upload or a cluster registry/pull-secret issue — inspect `kubectl -n ${NAMESPACE}
describe pod ${POD}` for the exact registry error and re-upload the package if needed.

**Q: My embedded config disappeared after a pod restart.**
Standalone + embedded storage uses an `emptyDir` by default. Enable `persistence` with a
`StorageClass` (see [Persistence](#persistence-optional)) to retain data across restarts.

**Q: How do I expose the console outside the cluster without NodePort?**
Set `spec.service.type: ClusterIP` and place your own Gateway/Ingress in front of the `nacos-cs`
Service (console on port `8080`, server on `8848`).

**Q: How do I upgrade Nacos?**
Upgrade the Operator to the new version from **OperatorHub**; it reconciles existing `Nacos`
resources to the matching version.
