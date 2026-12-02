---
title: Sizing Secure Remote Access
deprecated: false
hidden: true
metadata:
  robots: index
---
Use this page to size a [Secure Remote Access (SRA)](https://docs.akeyless.io/docs/secure-remote-access) deployment for privileged sessions: SSH, RDP, database, Kubernetes and web access.

The Gateway sizing tables in [Gateway Best Practices](https://docs.akeyless.io/docs/gateway-best-practices) are based on secret retrieval, caching and delivery workloads. Remote access sessions load the system differently: they stay open for a long time, stream data continuously, and RDP and web sessions can be recorded and encoded. Size SRA with the guidance on this page.

## What drives load on each component

| Component                                                 | Handles                                                                                                                      | Grows with                                                                         |
| --------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| [Gateway](https://docs.akeyless.io/docs/gateway-overview) | Sign-in, SRA permission checks, the SRA portal, and the web session traffic it forwards to the web bastion                   | Number of sign-ins and concurrent browser sessions                                 |
| SRA web bastion                                           | Browser sessions (RDP, SSH in the browser, database web client), and encoding of RDP recordings when a recorded session ends | Concurrent browser sessions, and recorded RDP sessions and their recording quality |
| SRA SSH bastion                                           | CLI sessions from [Akeyless Connect](https://docs.akeyless.io/docs/sra-akeyless-connect) and SSH clients                     | Concurrent CLI sessions and bursts of new SSH logins                               |
| Cache                                                     | Session records shared by all Gateway and bastion pods                                                                       | Number of active and pending sessions                                              |

For how the components connect, see [Runtime Components and Ports](https://docs.akeyless.io/docs/sra-runtime-components-and-ports).

## Minimum resources and chart defaults

Every SRA component needs at least 1 vCPU and 2 GiB of memory. See [SRA Requirements](https://docs.akeyless.io/docs/sra-requirements#minimum-resources).

The `akeyless-gateway` Helm chart uses these defaults when you don't override them:

| Component                           | Replicas | Requests               | Limits     | Autoscaling (HPA) | PodDisruptionBudget |
| ----------------------------------- | -------- | ---------------------- | ---------- | ----------------- | ------------------- |
| Gateway (`gateway.deployment`)      | 1        | Not set                | Not set    | Off               | Off                 |
| SRA web bastion (`sra.webConfig`)   | 1        | 1 vCPU, 2G memory      | Not set    | Off               | Off                 |
| SRA SSH bastion (`sra.sshConfig`)   | 1        | 1 vCPU, 2G memory      | Not set    | Off               | Off                 |
| Cache (`globalConfig.clusterCache`) | 1        | 250m CPU, 256Mi memory | 2Gi memory | Not applicable    | Not applicable      |

When `strictSecurityPolicy.enabled` is `true` and you don't set resources yourself, the chart applies requests of 1 vCPU and 2G memory and limits of 2 vCPU and 4G memory.

<Callout icon="🚧" theme="warn">
  ### **The defaults are not a production setup**

  The defaults run one pod of each component with no autoscaling. For production, set Gateway resource requests, run more than one pod of each component, and enable the cluster cache.
</Callout>

## Production starting point

1. **Gateway:** set requests of at least 1 vCPU and 2Gi memory per pod. For zone spread, run at least 3 replicas. See [Gateway Best Practices](https://docs.akeyless.io/docs/gateway-best-practices).
2. **Bastions:** run more than one pod of the web bastion and the SSH bastion, so a pod restart doesn't take all sessions of that type down.
3. **Cache:** with more than one bastion pod, the cache is required. Without it, each bastion pod keeps sessions in its own memory and a session fails if its requests reach a different pod. Use the [Cluster Cache](https://docs.akeyless.io/docs/cluster-cache-standalone), or [Cluster Cache HA](https://docs.akeyless.io/docs/cluster-cache-ha) for a highly available cache.
4. **Load balancer:** configure session affinity. See [Sticky Sessions and Ingress Patterns](https://docs.akeyless.io/docs/sra-sticky-sessions-and-ingress-patterns).
5. **Autoscaling and disruption:** enable HPA and a PodDisruptionBudget for each bastion, as described below.

## Autoscaling the bastions

Each bastion has its own HPA settings in the chart:

```yaml values.yaml
sra:
  webConfig:
    hpa:
      enabled: true
      minReplicas: 2
      maxReplicas: 10
      cpuAvgUtil: 70
      memAvgUtil: 70
    pdb:
      enabled: true
      minAvailable: 1
  sshConfig:
    hpa:
      enabled: true
      minReplicas: 2
      maxReplicas: 10
      cpuAvgUtil: 70
      memAvgUtil: 70
    pdb:
      enabled: true
      minAvailable: 1
```

The chart defaults are `minReplicas: 1`, `maxReplicas: 10`, and 70% average CPU and memory utilization. HPA needs resource requests to be set.

Scaling in can end active sessions on the pods that are removed. Use a conservative scale-in window and a PodDisruptionBudget, and roll out capacity changes gradually. See [Scaling and HPA Patterns](https://docs.akeyless.io/docs/sra-scaling-and-hpa-patterns).

To see how many sessions are active, use the Sessions page or `list-sra-sessions`. See [Sessions Overview](https://docs.akeyless.io/docs/sra-sessions-overview).

## Bursts of SSH logins

The SSH bastion limits how many SSH connections can wait for authentication at the same time. If many users connect at once, for example at the start of a shift, new connections can be refused while others are still logging in.

Set the limit with `CONFIG_MAX_STARTUPS` on the SSH bastion. The value has three numbers, `start:rate:full`, each up to three digits. The bastion applies it as the sshd `MaxStartups` setting. If the variable is not set, or does not match this format, the bastion keeps the sshd default.

```yaml values.yaml
sra:
  env:
    - name: CONFIG_MAX_STARTUPS
      value: "200:30:300"
```

See [Kubernetes Advanced Configuration](https://docs.akeyless.io/docs/sra-advanced-configuration-k8s#concurrent-unauthenticated-connections) and [Session Drops and Timeout Runbooks](https://docs.akeyless.io/docs/sra-session-drops-and-timeout-runbooks).

## Session recording

Recording affects two resources:

- **Web bastion CPU.** When a recorded RDP session ends, the web bastion encodes the recording into a video file. Higher quality means more encoding work:

  | Recording quality | Resolution | Bitrate  |
  | ----------------- | ---------- | -------- |
  | Low               | 854×480    | 500 kbps |
  | Medium (default)  | 1280×720   | 750 kbps |
  | High              | 1920×1080  | 1.5 Mbps |

  Set the quality in the Gateway console. See [RDP Recordings](https://docs.akeyless.io/docs/sra-rdp-recordings).

- **Storage.** Plan for about 150 MB to 1.5 GB per hour of RDP recording and about 100 MB to 1.2 GB per hour of web access recording. SSH transcripts are much smaller. See [Storage and Recording Capacity](https://docs.akeyless.io/docs/sra-storage-and-recording-capacity).

## Signals to scale

Watch these signals and add pods or resources when they persist:

- Bastion CPU or memory stays near the HPA target and HPA has reached `maxReplicas`.
- Web bastion CPU peaks after recorded RDP sessions end.
- New SSH logins are refused during busy periods.
- Gateway and cache memory approach their limits. See [Gateway Best Practices](https://docs.akeyless.io/docs/gateway-best-practices) for the Gateway metrics to monitor.

##
