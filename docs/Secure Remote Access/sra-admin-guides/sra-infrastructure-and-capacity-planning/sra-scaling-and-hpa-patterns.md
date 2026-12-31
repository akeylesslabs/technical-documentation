---
title: Scaling and HPA Patterns
slug: sra-scaling-and-hpa-patterns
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
Use this page to configure autoscaling behavior for SRA components while protecting active sessions during scale events.

For baseline prerequisites, timeout alignment context, and ingress/session requirements, start with [SRA Requirements](https://docs.akeyless.io/docs/sra-requirements).

## Horizontal Pod Autoscaler (HPA) Configuration Surfaces

For Helm-based deployments, HPA controls are available for gateway and SRA components.

For baseline HPA behavior, metric types, and scaling algorithm details, see the Kubernetes [Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) documentation.

Common settings include:

* `minReplicas`
* `maxReplicas`
* CPU target utilization (for example `cpuAvgUtil`)
* Memory target utilization (for example `memAvgUtil`)

In unified gateway chart deployments, these are configured under gateway and SRA component values (`gateway.hpa`, `sra.webConfig.hpa`, `sra.sshConfig.hpa`).

In the unified gateway chart, keep the following in mind:

* HPA requires resource requests on the component that it scales.
* Enable `sra.sshConfig.hpa` only when shared persistent storage is configured.
* When the SSH bastion runs more than one replica, set `sra.sshConfig.sshHostKeysPath` so that replicas and restarts present the same host key.

In Zero Trust Web Access (ZTWA) chart 4.x deployments, only the web workers scale:

* Set `HPA.enabled` and `metrics.enabled`, and configure `HPA.webWorker.busyWorkersPercentage`, `HPA.webWorker.minReplicas`, and `HPA.webWorker.maxReplicas`.
* Scaling uses the busy workers percentage, not CPU or memory. It requires Prometheus and [Prometheus Adapter](https://github.com/kubernetes-sigs/prometheus-adapter).
* Set `webProxy.replicaCount` when HPA is enabled.
* Each release runs one dispatcher, and the web workers run on the same node as the dispatcher. The capacity of that node limits how far the workers can scale.

For an example, see [Autoscaling](https://docs.akeyless.io/docs/sra-web-access-on-k8s#autoscaling).

## Sticky Session Requirement

Session-oriented protocols require affinity controls at the ingress or load balancer layer.

For environments with database-style and other long-lived interactive sessions, configure sticky session behavior on your ingress or cloud load balancer so traffic stays pinned appropriately while sessions are active.

For platform-specific affinity patterns, see [Sticky Sessions and Ingress Patterns](https://docs.akeyless.io/docs/sra-sticky-sessions-and-ingress-patterns).

## Scale-In Risk and Session Protection

Scale-in events can terminate pods that still hold active user sessions.

Use these safeguards together:

* Configure a conservative scale-in window before terminating pods.
* Add PodDisruptionBudget resources to reduce voluntary disruption from evictions, such as node drains. In the unified gateway chart, use `gateway.pdb`, `sra.webConfig.pdb`, and `sra.sshConfig.pdb`.
* Roll out capacity changes gradually and watch active-session counts during each step.

For ZTWA deployments, `webWorker.terminationGracePeriodSeconds` (default `3600`) sets how long a worker pod has to finish its live session before a scale-down or an upgrade stops it.

## Session-Based Autoscaling Signals

CPU and memory are baseline autoscaling signals. If your monitoring stack supports it, add session-aware custom metrics to improve scaling accuracy.

Example metrics to consider:

* Active sessions per bastion or dispatcher pod.
* Busy worker percentage for ZTWA worker pools.
* Session queue growth and wait time.

Validate metric quality before attaching it to production HPA policies. For production tuning guidance, see Kubernetes [Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/).

## Multi-Cluster Scaling Pattern

For multi-cluster operations:

1. Deploy gateway and bastion/dispatcher components with unique cluster naming per environment.
2. Register and verify each bastion fleet by using `list-sra-bastions`.
3. Scale clusters independently based on local load profile.
4. Keep configuration parity across clusters for policy and session controls.

Use [Cluster and Instance Health](https://docs.akeyless.io/docs/sra-cluster-and-instance-health) and [Version Drift and Upgrade Signals](https://docs.akeyless.io/docs/sra-version-drift-and-upgrade-signals) to validate post-scale stability.
