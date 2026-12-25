---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.2.x
---

# Kafka client commands against the log storage Kafka fail with NoSuchFileException keystore.jks after upgrading to ACP 4.2

## Issue

After the platform is upgraded from ACP 3.18 to ACP 4.2, Kafka command-line tools that worked before can no longer connect to the Kafka of the log storage (`cpaas-kafka`). A command such as the following, run in `/opt/kafka/bin` of a `cpaas-kafka` broker Pod with the client properties file that was written before the upgrade:

```bash
./kafka-topics.sh --bootstrap-server cpaas-kafka:9092 --list --command-config ../config/client.properties
```

fails with:

```text
ERROR Modification time of key store could not be obtained: /opt/kafka/config/certs/keystore.jks (org.apache.kafka.common.security.ssl.DefaultSslEngineFactory)
java.nio.file.NoSuchFileException: /opt/kafka/config/certs/keystore.jks
org.apache.kafka.common.KafkaException: Failed to create new KafkaAdminClient
```

The question is usually how the Kafka authentication configuration has to be changed for the new version.

## Root Cause

### Cause 1: the keystore moved to /tmp/kafka/certs in ACP 4.2

In ACP 4.2, the `keystore.jks` file of the log storage Kafka is in `/tmp/kafka/certs`. Client properties files written for earlier versions set `ssl.keystore.location` to `/opt/kafka/config/certs/keystore.jks`, which no longer exists, so the Kafka client cannot load its SSL configuration and the admin client is never created.

## Resolution

### Cause 1: the keystore moved to /tmp/kafka/certs in ACP 4.2

1. Confirm where the certificate files are in the broker Pod:

   ```bash
   kubectl -n cpaas-system exec cpaas-kafka-0 -- ls -l /tmp/kafka/certs/
   kubectl -n cpaas-system exec cpaas-kafka-0 -- ls -l /opt/kafka/config/certs/
   ```

   Expected: `keystore.jks` is listed under `/tmp/kafka/certs/`, and the old directory does not exist or does not contain it.

2. In the client properties file, point `ssl.keystore.location` to the new directory. Every other line of the file stays as it is:

   ```properties
   ssl.keystore.location=/tmp/kafka/certs/keystore.jks
   ```

   If the file also refers to other files under `/opt/kafka/config/certs/` (for example `ssl.truststore.location`), compare them with the listing from step 1 and point them to the files that exist.

3. Run the command again:

   ```bash
   kubectl -n cpaas-system exec -it cpaas-kafka-0 -- bash
   cd /opt/kafka/bin
   ./kafka-topics.sh --bootstrap-server cpaas-kafka:9092 --list --command-config <client-properties-file>
   ```

   Expected: the topic list, for example `ALAUDA_LOG_TOPIC`, `ALAUDA_AUDIT_TOPIC` and `ALAUDA_EVENT_TOPIC`.

## Diagnostic Steps

1. Read the path the client is trying to open from the error and compare it with the file:

   ```bash
   kubectl -n cpaas-system exec cpaas-kafka-0 -- grep -n 'location' <client-properties-file>
   ```

   A `location` value under `/opt/kafka/config/certs/` together with `NoSuchFileException` for that path is this cause.

2. If the keystore path is correct and the command still fails, the problem is elsewhere, for example an authentication error from the broker. Read the broker log:

   ```bash
   kubectl -n cpaas-system logs cpaas-kafka-0 --tail=80
   ```
