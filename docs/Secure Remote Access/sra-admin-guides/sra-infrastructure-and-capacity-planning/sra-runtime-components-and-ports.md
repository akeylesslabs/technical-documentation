---
title: Runtime Components and Ports
slug: sra-runtime-components-and-ports
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
Use this page to verify runtime component boundaries, required network paths, and control-plane wiring for Secure Remote Access (SRA).

For baseline prerequisites and deployment constraints before topology design, start with [SRA Requirements](https://docs.akeyless.io/docs/sra-requirements).

## Port Inventory

For the canonical baseline inventory, also see [SRA Requirements](https://docs.akeyless.io/docs/sra-requirements#port-inventory).

| Component | Port(s) | Purpose | Exposure |
| --- | --- | --- | --- |
| Gateway | `8000` | External API and SRA portal and web paths | User-facing |
| Gateway | `8080` | Internal API and health endpoint | Internal |
| Gateway | `8889` | Metrics endpoint when metrics are enabled | Internal/monitoring |
| SRA SSH bastion | `22` (Kubernetes Service, forwarded to pod port `2200`), `2222` (Docker host mapping) | SSH data-plane sessions | User-facing |
| SRA SSH bastion | `9900` | SSH bastion control-plane API | Internal |
| SRA web bastion | `8888` | Web bastion service endpoint | Internal |
| ZTWA dispatcher | `9000` | Main web-session entrypoint | User-facing |
| ZTWA dispatcher | `2000` | Dispatcher metrics | Internal/monitoring |
| ZTWA web proxy | `19414` | Web proxy mode entrypoint (separate service from the dispatcher) | User-facing |
| ZTWA web-worker | `9090` | Worker service endpoint used by dispatcher | Internal |
| ZTWA media server | `8889/TCP` | Live view publishing and signaling | Internal |
| ZTWA media server | `8189/UDP` on every node (`hostPort` on Kubernetes) | Live view video to users' browsers | User-facing |
| Redis/cache | `6379` | Session and cache backend | Internal |

## Component Dependency Graph

The following flow summarizes the most common runtime dependency direction.

```mermaid
flowchart LR
  User[User or CLI Client] --> GW8000[Gateway :8000]
  User --> SSH22[SRA SSH Bastion :22]
  User --> DISP9000[Dispatcher :9000]
  User --> PROXY19414[Web Proxy :19414]
  User --> MEDIA8189[Media Server UDP :8189]

  GW8000 --> WEB8888[SRA Web Bastion :8888]
  GW8000 --> SSH9900[SRA SSH Bastion Control :9900]
  WEB8888 --> SSH22
  WEB8888 --> SSH9900
  WEB8888 --> GW8000
  SSH9900 --> GW8000
  WEB8888 --> GW8080[Gateway Internal API :8080]
  SSH9900 --> GW8080

  GW8000 --> REDIS6379[Redis :6379]
  WEB8888 --> REDIS6379
  SSH9900 --> REDIS6379
  DISP9000 --> WORKER9090[ZTWA Web Worker :9090]
  WORKER9090 --> DISP9000
  DISP9000 --> MEDIA8889[Media Server :8889]
  WORKER9090 --> MEDIA8889
```

## Internal Service Wiring

In containerized deployments, the following runtime variables commonly define service discovery. The example hostnames are Docker Compose service names. The unified Kubernetes chart sets these values itself, using `web-<FULLNAME>:8888` and `ssh-<FULLNAME>-internal:9900`.

* `REMOTE_ACCESS_WEB_SERVICE_INTERNAL_URL` for gateway to web bastion control path (for example `http://akeyless-sra-web:8888`).
* `REMOTE_ACCESS_SSH_SERVICE_INTERNAL_URL` for gateway to SSH bastion control path (for example `http://akeyless-sra-ssh:9900`).
* `INTERNAL_GATEWAY_API` for bastion components to gateway health/internal API (`8080`).
* `REDIS_ADDR` for cache and session backend (`6379`).

## Deployment Boundary Patterns

Use one of these topologies based on security and scale requirements:

1. Same cluster, single namespace: fastest to deploy and troubleshoot.
2. Same cluster, dedicated namespace for SRA components: improves policy isolation while keeping low latency.
3. Separate clusters for gateway and SRA bastions/dispatcher: useful for large organizations and blast-radius reduction; requires explicit networking and DNS reachability between clusters.

For Kubernetes deployments, expose the SSH bastion service according to [SRA setup on Kubernetes](https://docs.akeyless.io/docs/sra-setup-k8s) and keep internal control-plane ports non-public whenever possible.

## Namespace Isolation Guidance

For Kubernetes production deployments:

* Deploy SRA-related workloads into a dedicated namespace per environment.
* Apply namespace-scoped network policies so only required east-west paths are allowed.
* Keep Redis and control-plane endpoints (`8080`, `8888`, `9900`, `9090`, `8889`) cluster-internal.
* Restrict user-facing exposure to only the required entrypoints (`8000`, `22`, `9000`, `19414`, `8189/UDP`) based on enabled features.

### Implementation Pattern

Use this sequence to implement the isolation recommendations.

1. Create dedicated namespaces per environment (for example `sra-prod`, `sra-staging`).
2. Place Gateway and SRA runtime components in that namespace (or paired namespaces with explicit policies).
3. Apply default-deny ingress and egress policies first.
4. Add explicit allow rules only for required SRA runtime paths.
5. Expose only approved external services with `LoadBalancer` or ingress.
6. Validate effective policy behavior before production transition.

Apply changes in this order to reduce outage risk:

1. Create namespace and labels.
2. Deploy workloads and services.
3. Apply default-deny policies.
4. Apply explicit allow policies.
5. Run smoke tests before opening external traffic.

### Example Namespace Baseline

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: sra-prod
  labels:
    app.kubernetes.io/part-of: sra
    security-zone: remote-access
```

Write NetworkPolicy selectors against the labels that the charts set on the pods. Run `kubectl get pods -n <sra-namespace> --show-labels` to confirm them. For example, the ZTWA chart uses `app: dispatcher`, `app: web-worker`, `app: web-proxy`, and `app: mediamtx`.

### Baseline Controls to Apply

1. Namespace labels for policy selection and operations ownership.
2. Resource quotas and limit ranges to avoid noisy-neighbor impact.
3. Service account and RBAC scoping per component class (Gateway, bastion, dispatcher, worker).
4. Network policies for:

* Gateway to bastion control-plane ports (`8888`, `9900`).
* Web bastion to SSH bastion (pod ports `2200` and `9900`).
* Bastion components to the Gateway (`8000`) and the Gateway internal API (`8080`).
* Runtime components to Redis (`6379`).
* Dispatcher to web-worker (`9090`), and web-worker to dispatcher (`9000`).
* Dispatcher and web-worker to the media server (`8889`).

### Example NetworkPolicy Pattern

Start with default deny:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: sra-prod
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

Default deny also blocks egress, so each path needs both an egress rule on the source and an ingress rule on the destination. NetworkPolicy ports match pod ports, not Service ports. The following example shows only the ingress side of one path: dispatcher to web-worker on `9090`.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dispatcher-to-web-worker
  namespace: sra-prod
spec:
  podSelector:
    matchLabels:
      app: web-worker
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: dispatcher
      ports:
        - protocol: TCP
          port: 9090
```

Add rules for every path that the enabled features use:

| Source | Destination and pod port |
| --- | --- |
| Users | Gateway `8000`, SSH bastion `2200`, dispatcher `9000`, web proxy `19414`, media server `8189/UDP` |
| Gateway | Web bastion `8888`, SSH bastion `9900` |
| Web bastion | SSH bastion `2200` and `9900`, Gateway `8000` and `8080` |
| SSH bastion | Gateway `8000` and `8080` |
| Gateway and SRA bastions | Redis `6379` |
| Dispatcher | Web-worker `9090`, media server `8889` |
| Web-worker | Dispatcher `9000`, media server `8889` |
| Prometheus (when autoscaling is enabled) | Dispatcher `2000` |
| All components | DNS, and as required: target hosts, the Akeyless API, session forwarding destinations, and recording storage |

Validate the full policy set in a non-production environment before you enforce it.

### Example Validation Workflow

After applying namespace and policy controls, validate:

```shell
# Confirm workloads are in the expected namespace
kubectl get pods -n <sra-namespace>

# Verify only intended services are externally exposed
kubectl get svc -n <sra-namespace>

# Review applied network policies
kubectl get networkpolicy -n <sra-namespace>

# Validate gateway and component readiness
kubectl get endpoints -n <sra-namespace>

# Confirm endpoint slices map to expected component labels
kubectl get endpointslices -n <sra-namespace>
```

To validate policy enforcement, run a temporary diagnostic pod and test only approved paths:

```shell
kubectl run netcheck --rm -it --restart=Never -n <sra-namespace> --image=busybox:1.36 -- sh
# Inside pod, test allowed and denied connections using nc/curl as available
```

Then run a functional smoke test from the user perspective:

1. Portal/API access through Gateway (`8000`).
2. SSH session launch (`22`) when SSH access is enabled.
3. Web session launch through dispatcher (`9000` or `19414`) when ZTWA is enabled.

If any flow fails, inspect policy denies and service endpoint reachability before widening exposure.
