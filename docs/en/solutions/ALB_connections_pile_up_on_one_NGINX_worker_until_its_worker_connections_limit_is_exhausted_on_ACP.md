---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 3.12.x
---

# ALB connections pile up on one NGINX worker until its worker_connections limit is exhausted on ACP

## Issue

An Alauda Load Balancer (ALB) carries a large number of long-lived client connections, for example tens of thousands of idle keep-alive or streaming connections. New connections start to fail although the ALB Pod as a whole is far from busy:

- Almost all connections sit on one NGINX worker process of the ALB, and that worker reaches its connection limit. The other workers of the same Pod hold few connections.
- The question comes up whether the ALB sets the NGINX directive `accept_mutex`, whether it can be turned on, and under which traffic patterns connections spread across workers or pile up on one.

## Root Cause

### Cause 1: the ALB NGINX accept settings do not balance connections between workers

Two NGINX properties together allow one worker to fill up:

- **A connection stays on the worker that accepted it** until the connection closes. An idle worker does not take over connections from a full one.
- **`worker_connections` is a per-worker limit**, not a per-Pod limit. Both the client connection and the connection the worker opens to the backend count against it.

The ALB NGINX configuration (on ACP 3.12, as on the earlier 2.6 release) accepts new connections like this:

- `accept_mutex` is not configured, so it has the NGINX default `off`: there is no accept lock and no turn-taking between workers.
- `multi_accept` is `on`: a worker that starts accepting can take a whole batch of pending connections until the queue is empty.
- `reuseport` is not used: all workers share one listening socket and one accept queue.

A new connection goes to whichever worker is woken by the kernel, gets CPU time and calls `accept` first. NGINX does not compare how many connections each worker holds. The kernel wake-up mechanism (`EPOLLEXCLUSIVE`) can wake the same worker again and again, so one worker can receive a long run of connections.

Traffic patterns that concentrate connections on one worker:

- **Long-lived connections opened one at a time, each with little work.** For example, a client opens a connection every few seconds, sends a short request and then keeps the connection idle. Idle connections do not keep the worker busy, so the same worker is always free to accept the next one, until its `worker_connections` is used up. A slow, steady build-up of idle connections is enough; the limit does not have to be hit in one burst.
- **Sequential short connections** (the next opens only after the previous closes) also land mostly on one worker. They close quickly, so they do not accumulate.
- **Bursts** of simultaneous connections do not necessarily spread either: with `multi_accept on` the first worker that starts accepting can take the whole batch.

Traffic that spreads connections better, but never evenly:

- Many clients connecting concurrently while the workers are busy reading, parsing and forwarding traffic on connections they already hold. While one worker is busy, another can be woken and accept.

What does not help:

- Raising the traffic on connections that already sit on one worker does not move them.
- Many connections do not make a worker busy. Idle long-lived connections use up the connection limit without stopping the worker from accepting more.
- A slow backend does not make a worker busy either. NGINX keeps accepting while it waits for upstream responses.
- High concurrency, many connections or a long uptime is no guarantee that connections are spread evenly.

On ACP 3.12 the ALB's `accept_mutex` setting is fixed in the ALB code and cannot be changed to `on`.

## Resolution

### Cause 1: the ALB NGINX accept settings do not balance connections between workers

Do not design for a single ALB Pod to hold a very large number of long-lived connections (for example around 80,000). Spread them over more ALB Pods instead:

1. Put a load balancer in front of the ALB, if there is none yet, and add every node that runs an ALB replica to its pool, so that client connections are distributed across ALB Pods.

2. Increase the number of ALB replicas through `.spec.config.replicas` on the `ALB2` object. Record the current value first:

   ```bash
   kubectl -n cpaas-system get alb2 <alb-name> -o jsonpath='{.spec.config.replicas}{"\n"}'
   ```

   > **Warning:** Adding replicas schedules new ALB Pods on further nodes that match the ALB node selector. In host network mode each replica needs its own node with the ALB ports free. Do this only after the front load balancer can send traffic to the new nodes. Reducing the value again removes Pods and drops the connections they hold; roll back by setting the recorded value again in a maintenance window.

   ```bash
   kubectl -n cpaas-system patch alb2 <alb-name> --type=merge -p '{"spec":{"config":{"replicas":<new-replica-count>}}}'
   kubectl -n cpaas-system get pod -o wide | grep <alb-name>
   ```

   The expected result is the new number of ALB Pods in `Running`, each on its own node.

3. Where the client can do it, close idle connections or open them through several connections in parallel rather than one after another, so they do not build up on one worker of one Pod.

Turning `accept_mutex` on is not an option on ACP 3.12: the value is fixed in the ALB code.

## Diagnostic Steps

1. Read the accept settings and the connection limit that the ALB NGINX actually uses. Run it in the `nginx` container of an ALB Pod:

   ```bash
   kubectl -n cpaas-system get pod -o wide | grep <alb-name>
   kubectl -n cpaas-system exec <alb-pod> -c nginx -- sh -c 'grep -rhE "accept_mutex|multi_accept|reuseport|worker_connections|worker_processes" /etc/alb2/nginx/ 2>/dev/null'
   ```

   Expected for this cause: `multi_accept on`, no `accept_mutex on`, no `reuseport` on the listeners, and the configured `worker_connections`.

2. Count the open file descriptors per NGINX worker process. Every connection uses one descriptor, so a worker far above the others holds most connections:

   ```bash
   kubectl -n cpaas-system exec <alb-pod> -c nginx -- sh -c 'for p in $(pgrep -f "nginx: worker"); do echo "$p $(ls /proc/$p/fd | wc -l)"; done'
   ```

   Expected for this cause: one worker close to `worker_connections` and the others much lower.

3. Look for the NGINX message for an exhausted worker in the ALB logs:

   ```bash
   kubectl -n cpaas-system logs <alb-pod> -c nginx --since=1h | grep -i "worker_connections are not enough"
   ```

   This message confirms that a worker hit its limit. If no worker is near the limit and the message is absent, the connection failures have another cause.
