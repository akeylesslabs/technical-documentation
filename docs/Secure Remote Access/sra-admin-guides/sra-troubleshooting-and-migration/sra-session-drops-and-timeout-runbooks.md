---
title: Session Drops and Timeout Runbooks
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
slug: sra-session-drops-and-timeout-runbooks
---
Use this page to diagnose and resolve unexpected session termination in SSH, RDP, and web-access flows.

## Common Causes

| Symptom pattern                                         | Common cause                                                                   |
| ------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Active sessions terminate during rollout or autoscaling | Bastion pod restart or HPA scale-in terminated a pod that held active sessions |
| Sessions close after fixed idle window                  | Ingress or load balancer timeout shorter than expected session duration        |
| New SSH sessions fail during spikes                     | `CONFIG_MAX_STARTUPS` threshold reached on SSH bastion                         |
| Session ends near a configured policy limit             | Session TTL expiry (item TTL or the Gateway default)                           |

## Runbook 1: Bastion Restart or HPA Scale-In

### Diagnostics

1. Check for pod restarts and recent scale events in the bastion namespace.
2. Review bastion and gateway logs around drop time.
3. Confirm session state with `list-sra-sessions` using both active and completed or terminated filters.

```shell
akeyless list-sra-sessions --status-type connecting --status-type connected --status-type completed --status-type terminated --status-type failed
```

### Resolution

1. Use conservative scale-in and rollout settings for SRA pods.
2. Configure PodDisruptionBudgets with the `gateway.pdb`, `sra.webConfig.pdb`, and `sra.sshConfig.pdb` chart values. They are disabled by default. A PodDisruptionBudget limits evictions, such as node drains. It does not limit HPA scale-in or rollouts.
3. Delay disruptive operations during peak session windows.

For HPA guardrails, see [Scaling and HPA Patterns](https://docs.akeyless.io/docs/sra-scaling-and-hpa-patterns).

## Runbook 2: Timeout Misalignment

### Diagnostics

1. Compare configured session TTL with ingress and load balancer idle/response timeout values.
2. Check platform defaults for your ingress or load balancer tier.
3. Correlate timeout interval with user-reported disconnect timing.

### Resolution

1. Set ingress and load balancer timeout values to match or exceed expected SRA session duration.
2. If a custom TTL is used, align network timeout values to that TTL.
3. Re-test long-lived sessions after timeout changes.
4. For SSH sessions, review the keepalive settings under the `sra.sshConfig.keepalive` chart value.

For platform-specific timeout references, see [SRA Requirements](https://docs.akeyless.io/docs/sra-requirements#session-timeout-and-ttl-alignment).

## Runbook 3: `CONFIG_MAX_STARTUPS` Saturation

### Diagnostics

1. Inspect SSH bastion logs for rejected unauthenticated connection bursts.
2. Verify current `CONFIG_MAX_STARTUPS` value in deployment environment configuration.
3. Check concurrent unauthenticated connection patterns during incident windows.

### Resolution

1. Increase `CONFIG_MAX_STARTUPS` based on observed burst profile. Use the `start:rate:full` format, with 1 to 3 digits in each field. Values in any other format are ignored. The OpenSSH default is `10:30:100`.
2. Reduce unauthenticated connection storms by smoothing client retry behavior.
3. Combine with ingress and scaling controls to avoid repeated saturation.

Example deployment value:

```yaml
sra:
  env:
    - name: CONFIG_MAX_STARTUPS
      value: "200:30:300"
```

## Runbook 4: Session TTL Expiry

### Diagnostics

1. Check the TTL of the item or dynamic secret used for the session. The Gateway default session TTL applies when the session's secret does not return its own TTL, as dynamic secrets do.
2. Review effective Gateway SRA config for default session TTL (`--default-session-ttl-minutes`).
3. Compare session start/end timestamps to TTL policy.
4. Confirm whether expiration behavior matches intended security policy.

### Resolution

1. If the TTL is too short for operational use, update the dynamic secret TTL, or the default session TTL for secrets that do not return their own.
2. Reconfirm timeout alignment across ingress, load balancer, and session policy.
3. Communicate policy changes to operators and users.

For TTL policy configuration, see [Session TTL and Security Controls](https://docs.akeyless.io/docs/sra-session-ttl-and-security-controls).

## Minimum Incident Dataset to Capture

When escalating an incident, collect:

- Affected cluster name and deployment mode (unified or split).
- Session ID samples and status transitions.
- Bastion/gateway restart evidence and scale-event timestamps.
- Ingress or load balancer timeout values.
- Effective `CONFIG_MAX_STARTUPS` setting.

## Runbook 5: RDP Tab Closes Without Error

### Diagnostics

1. Verify that the Akeyless URL configured for your deployment matches your account's region. In unified deployments, check the Gateway. In split deployments, check the bastion.
2. Check bastion authentication logs for errors during the RDP session initiation flow.
3. Confirm WebSocket connectivity between the browser and bastion by inspecting browser console errors and network traffic.

### Resolution

1. Correct the Akeyless URL if it does not match your account's region, and then redeploy.
2. Test browser WebSocket connectivity to the bastion endpoint.
3. Re-initiate the RDP session after configuration changes.

### Minimum Incident Data for RDP Failures

When escalating RDP connection failures, collect in addition to the above:

- The Akeyless URL configured for the deployment.
- Bastion authentication log excerpts around the time of RDP session initiation.

## Runbook 6: Active SSH Sessions Drop at Fixed Short Intervals

Use this runbook when SSH sessions disconnect around a fixed short interval (for example, 30 to 60 seconds) even while users are continuously active.

### Diagnostics

1. Compare direct client-to-target SSH behavior with SSH through SRA. If direct SSH is stable but SRA SSH drops, focus on ingress or load balancer path.
2. Measure the disconnect interval. A consistent interval often indicates an ingress or backend timeout, not an SSH daemon issue.
3. Review ingress controller configuration and annotations for timeout values on the Gateway and bastion routes.
4. In Kubernetes environments that use GKE ingress, check whether backend timeout is still on the default `30s` value.

### Resolution

1. Increase ingress or load balancer timeout values to match expected SSH session duration.
2. For GKE ingress, configure `BackendConfig` or `GCPBackendPolicy` `timeoutSec` for SRA services. These policies do not apply to native SSH, which uses the SSH bastion `LoadBalancer` Service by default. For that path, check the load balancer idle timeout and the `sra.sshConfig.keepalive` chart value.
3. If multiple ingress controllers or site-specific ingress resources are used, verify timeout settings are consistent across all SRA-related ingress objects.
4. Re-test sustained SSH activity sessions after timeout updates.

## Runbook 7: Inactive Session Terminates After Tab Backgrounding

Use this runbook when a session that was left idle in a background tab has disconnected by the time the user returns to it, with no server-side restart, timeout, or TTL expiry to explain it.

### Diagnostics

1. Confirm no bastion pod restart, scale event, ingress timeout, or TTL expiry occurred in the relevant window.
2. Check whether the user was running multiple concurrent SRA sessions in separate browser tabs.
3. Ask the affected user whether the tab was backgrounded (minimized, switched away from, or left inactive) for an extended period before the disconnect was noticed.

### Resolution

1. Tell the affected user this is expected browser behavior, not an SRA or Gateway-side issue: browsers can suspend inactive background tabs to conserve system resources, and a suspended tab can cause its SRA connection to drop.
2. Advise the user to keep the SRA tab active/focused for long-running sessions, or to reduce the number of concurrent SRA tabs open at once.
3. If your organization has guidance for it, point the user to their browser's settings for exempting a tab from memory-saving/tab-suspension features.

For platform timeout baselines, see [SRA Requirements](https://docs.akeyless.io/docs/sra-requirements#session-timeout-and-ttl-alignment).
