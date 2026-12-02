---
title: Multi-Region and Global DNS
deprecated: false
hidden: true
metadata:
  robots: index
---
This page explains how to run [Secure Remote Access (SRA)](https://docs.akeyless.io/docs/secure-remote-access) in more than one region and send users to the closest region with latency-based DNS, such as AWS Route 53 latency-based routing.

## The problem

A common first attempt is to deploy the same [Gateway](https://docs.akeyless.io/docs/gateway-overview) with SRA in several regions and put a latency-based DNS record in front of each URL: one record for the Gateway URL and one for the SRA URL. DNS resolves each URL on its own, so one user can reach the Gateway in one region and the SRA bastion in another. The session then fails, because the bastion looks for the connection in its own region's cache and does not find it.

SRA does not share session state between regions. Each deployment keeps its sessions in its own [cache](https://docs.akeyless.io/docs/gateway-caching). To use latency-based DNS, every request in a session must reach the same region. The configuration on this page does that.

## How a session uses the cache

An SRA session is set up in two steps: the first step saves the session in the cache, and the second step reads it. Both steps must reach the same deployment.

**Browser sessions through the [SRA portal](https://docs.akeyless.io/docs/sra-portal)**

1. The Gateway authenticates the user and checks their [SRA permissions](https://docs.akeyless.io/docs/sra-rbac-model).
2. The Gateway returns its **Cluster URL** to the portal, and the portal sends the session requests to that URL.
3. The web bastion prepares the session and saves it in the cache.
4. The browser opens the session connection. The web bastion pod that receives it reads the session from the cache. If the connection reaches a deployment that doesn't have the session, the user sees `WebSocket session <id> not found`.

**CLI sessions through [Akeyless Connect](https://docs.akeyless.io/docs/sra-akeyless-connect)**

1. `akeyless connect` sends a setup request to the Gateway given with `-g` (`--gateway-url`).
2. The SSH bastion creates a one-time session user and saves it in the cache.
3. The CLI opens an SSH connection to the **Allowed SSH URL** configured on that Gateway, or to the host given with `-v` (`--via-sra`).
4. The SSH bastion pod that receives the connection reads the session user from the cache.

For the ports each step uses, see [Runtime Components and Ports](https://docs.akeyless.io/docs/sra-runtime-components-and-ports).

<Callout icon="🚧" theme="warn">
  ### **More than one bastion pod needs the cluster cache**

  Without a cluster cache, each bastion pod keeps sessions in its own memory, which works only with a single pod. With two or more pods, or with autoscaling, enable the [Cluster Cache](https://docs.akeyless.io/docs/cluster-cache-standalone) or [Cluster Cache HA](https://docs.akeyless.io/docs/cluster-cache-ha).
</Callout>

## Supported configuration: a dedicated Gateway cluster per region

Give each region its own Gateway cluster and its own URLs, and use latency-based DNS only for the single address users open first.

### Step 1: Deploy a separate Gateway cluster in each region

Install a complete deployment, Gateway with SRA plus its cache, in each region with [SRA on Kubernetes](https://docs.akeyless.io/docs/sra-setup-k8s) or [SRA on Docker Compose](https://docs.akeyless.io/docs/sra-docker).

Give each region a different cluster name. A Gateway cluster is identified by its Gateway Access ID and its `clusterName`, and its settings, including its Cluster URL and Remote Access configuration, belong to that cluster. Two regions deployed with the same Access ID and cluster name are one cluster and share one set of URLs. See [Configure Gateway](https://docs.akeyless.io/docs/configure-gateway).

```yaml values.yaml (us-east-1)
clusterName: sra-us-east-1
```

```yaml values.yaml (eu-west-1)
clusterName: sra-eu-west-1
```

### Step 2: Set a regional Cluster URL

Set each cluster's Cluster URL to a hostname that always resolves to that region, never to the latency-based record. This is the URL the portal sends session requests to.

```yaml values.yaml (us-east-1)
env:
  - name: CLUSTER_URL
    value: 'https://gw-us.example.com:8000'
```

See [Helm Values Reference](https://docs.akeyless.io/docs/gateway-kubernetes-helm-values-reference).

### Step 3: Set regional Remote Access URLs

On each regional Gateway, set the allowed bastion URLs and the Allowed SSH URL to that region's own hostnames:

```shell
akeyless gateway update remote-access \
  --gateway-url https://gw-us.example.com:8000 \
  --allowed-urls https://<US_BASTION_URL> \
  --allowed-ssh-url <US_SSH_HOST>:22
```

You can also set the Allowed SSH URL in **Manage Gateway** > **Remote Access** > **Configuration**. See [Redirect and SSH URL Hardening](https://docs.akeyless.io/docs/sra-redirect-and-ssh-url-hardening) and [Akeyless Connect](https://docs.akeyless.io/docs/sra-akeyless-connect).

### Step 4: Use latency-based routing only for the entry address

Create one latency-based record, for example `sra.example.com`, that points to the regional Gateways. Do not create latency-based records for the Cluster URLs or for the SSH hosts. After DNS picks a region for the entry address, the portal continues with that region's Cluster URL, so the rest of the session stays in the region.

```text
                       sra.example.com
                (latency-based record, entry only)
                   /                        \
     Gateway cluster sra-us-east-1    Gateway cluster sra-eu-west-1
     Cluster URL gw-us.example.com    Cluster URL gw-eu.example.com
     Allowed SSH URL <US_SSH_HOST>    Allowed SSH URL <EU_SSH_HOST>
     Gateway + bastions + cache       Gateway + bastions + cache
```

### Step 5: Keep sticky sessions inside each region

Configure session affinity on each regional load balancer or ingress. See [Sticky Sessions and Ingress Patterns](https://docs.akeyless.io/docs/sra-sticky-sessions-and-ingress-patterns) and [SRA Requirements](https://docs.akeyless.io/docs/sra-requirements).

## CLI users

Give CLI users their regional Gateway URL, for example in a [CLI profile](https://docs.akeyless.io/docs/cli-profiles), and connect with `-g` only:

```shell
akeyless connect -t <user>@<target> -g https://gw-us.example.com:8000 -c <cert-issuer-name>
```

The CLI then uses the Allowed SSH URL of the same regional Gateway. If you pass `-v` as well, it must point to an SSH host in the same region as the `-g` Gateway.

## Configurations that fail

| Configuration                                                 | Result                                                                                                                                            |
| ------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Latency-based records on both the Gateway URL and the SRA URL | Session setup and session connection can reach different regions. Browser users see `WebSocket session <id> not found`, and CLI connections fail. |
| The Cluster URL is set to the latency-based record            | The portal sends each session request through the latency-based record, so requests in one session can reach different regions.                   |
| All regions use the same Gateway Access ID and cluster name   | All regions are one Gateway cluster with one Cluster URL and one Remote Access configuration, so they can't point users at regional hostnames.    |
| CLI `-g` points to one region and `-v` to another             | The session user is created in one region's cache and the SSH connection reaches the other region.                                                |

## Checklist per region

- [ ] Gateway with SRA and its cache are installed in the region.
- [ ] The cluster has its own `clusterName`.
- [ ] `CLUSTER_URL` is a regional hostname.
- [ ] Allowed bastion URLs and the Allowed SSH URL are regional hostnames.
- [ ] The cluster cache is enabled if any bastion runs more than one pod.
- [ ] Session affinity is configured on the regional load balancer.
- [ ] The latency-based DNS record covers only the entry address.
- [ ] If you limit users with an allowed access IDs list, every region uses the same list. See [Allowed Access IDs and SRA Entitlements](https://docs.akeyless.io/docs/sra-allowed-access-ids-and-sra-entitlements).
- [ ] Targets trust the SSH CA used by every region. See [SSH Certificates](https://docs.akeyless.io/docs/sra-ssh-certificates).

## Related pages

- [Runtime Components and Ports](https://docs.akeyless.io/docs/sra-runtime-components-and-ports)
- [Scaling and HPA Patterns](https://docs.akeyless.io/docs/sra-scaling-and-hpa-patterns)
- [Session Drops and Timeout Runbooks](https://docs.akeyless.io/docs/sra-session-drops-and-timeout-runbooks)
- [Gateway Caching](https://docs.akeyless.io/docs/gateway-caching)
