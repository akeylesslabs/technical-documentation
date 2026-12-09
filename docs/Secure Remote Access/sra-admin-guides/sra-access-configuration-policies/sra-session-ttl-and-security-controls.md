---
title: Session TTL and Security Controls
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
slug: sra-session-ttl-and-security-controls
---
Use this page to configure session lifetime and key runtime security controls for Secure Remote Access.

## Session TTL

Gateway remote access supports a default session time-to-live (TTL) value in minutes.

Example:

```shell
akeyless gateway update remote-access \
  --default-session-ttl-minutes <TTL_MINUTES> \
  --gateway-url https://<YOUR_AKEYLESS_GW_URL>:8000
```

For standalone bastion behavior and deployment considerations, see [Session Management](https://docs.akeyless.io/docs/sra-session-management).

## Network Idle Timeout Alignment

In addition to session TTL, ingress and load balancer idle timeout values must align with expected session duration.

For platform-specific timeout guidance, see [SRA Requirements](https://docs.akeyless.io/docs/sra-requirements#session-timeout-and-ttl-alignment).

## SSH Key Exchange Security

Gateway remote access configuration supports explicit key exchange algorithm control:

```shell
akeyless gateway update remote-access \
  --kexalgs <ALGORITHM_1>,<ALGORITHM_2> \
  --gateway-url https://<YOUR_AKEYLESS_GW_URL>:8000
```

Use only approved algorithms required by your organization.

## Access ID Allow and Block Lists

Gateway remote access configuration supports allow and block lists of access IDs that may open Remote Access sessions:

```shell
akeyless gateway update remote-access \
  --allowed-access-ids <ACCESS_ID_1> \
  --allowed-access-ids <ACCESS_ID_2> \
  --blocked-access-ids <ACCESS_ID_3> \
  --gateway-url https://<YOUR_AKEYLESS_GW_URL>:8000
```

* `--allowed-access-ids`: When this list is not empty, only the listed access IDs can open Remote Access sessions. An empty list allows every identity that passes RBAC.
* `--blocked-access-ids`: Listed access IDs are refused, even when they are also on the allowed list.

Repeat a flag to list several access IDs. An empty value clears that list, and a flag left out of a command keeps its previously saved list.

Each list holds up to 1,000 access IDs. Blank and duplicate entries are ignored. Access IDs are lowercase (`p-xxxxxxxxxxxx`); an invalid entry rejects the whole update and is named by position only.

`akeyless gateway get remote-access` returns the current lists as `allowed_access_ids` and `blocked_access_ids` under `global`.

These lists add to RBAC - the identity still needs SRA permissions on the target.

## Auditing Remote Access Configuration Changes

Every Remote Access configuration change, whether made from the Console, the CLI, or the API, writes an account Audit Logs event, `update_gateway_remote_access_configuration`, carrying the access ID that made the change.

The Gateway audit log also writes one line per kind of setting changed, with the caller and the old and new values, for example:

```
SRA session recording settings changed by p-abc123def456: capture_output: true -> false, mask_patterns: 0 -> 2 rules
SRA SSH forwarding settings changed by p-abc123def456: allow_agent_forwarding: false -> true
SRA access ID list settings changed by p-abc123def456: blocked_access_ids: +p-1234abcd5678
```

Mask patterns are counted, never printed. Access list changes show up to 20 added and 20 removed IDs, then a count of the rest. A change to a setting that is fixed by a bastion deployment variable is suffixed `(fixed by a bastion deployment, whose value stays in effect)`.

## DLP Attachment (ZTWA)

For web session controls, ZTWA supports DLP integration under dispatcher and worker deployment configuration.

DLP settings include enablement, host and path configuration, mode, log level, and audit forwarding.

For configuration structure, see [Zero Trust Web Access on K8s Advanced Configuration](https://docs.akeyless.io/docs/sra-web-access-on-k8s-adv-config).

## Full screen and Browser Control Context

ZTWA worker runtime can disable fullscreen mode and expose internal browser address bar by setting `DISABLE_FULLSCREEN=true` in the worker environment configuration.

Use this control when operations teams require explicit browser chrome visibility for support or policy reasons.

## Additional Runtime Controls

Additional controls commonly configured with these settings include:

- Keyboard layout mapping for remote desktop sessions.
- Maximum unauthenticated startup connection thresholds.
- Proxy and no-proxy configuration for bastion runtime egress.

See [Kubernetes Advanced Configuration](https://docs.akeyless.io/docs/sra-advanced-configuration-k8s) and [Docker Compose Advanced Configuration](https://docs.akeyless.io/docs/sra-advanced-configuration-docker).
