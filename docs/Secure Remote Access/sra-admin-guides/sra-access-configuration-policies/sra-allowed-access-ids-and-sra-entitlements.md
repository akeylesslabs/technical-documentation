---
title: Allowed Access IDs and SRA Entitlements
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
slug: sra-allowed-access-ids-and-sra-entitlements
---
Use this page to configure which identities can request SRA sessions from a given Gateway (or, for web application access, a given Zero Trust Web Access (ZTWA) deployment), and which privileged identity that deployment uses to fetch item data on the requester's behalf.

This is also the setting to use if you want to **restrict which users can get service from a specific Gateway** (or a specific ZTWA deployment) i.e. create an allow list scoped to one cluster/deployment, rather than relying on RBAC alone. It sits below RBAC: RBAC decides what a permitted identity is allowed to do; this allow list decides whether that identity's requests are even accepted by _this_ Gateway (or ZTWA deployment) in the first place.

## Entitlement Model

SRA request authorization at the deployment level is based on two identity classes:

- **Privileged Access ID**: The machine identity that authenticates to Akeyless and fetches the requested item data on behalf of a user. For the Gateway, this is the Gateway's own authentication method. Zero Trust Web Access (ZTWA) has its own setting for this identity. It typically needs `read` and `list` on the relevant secrets/targets.
- **Allowed/Authorized Access IDs**: The requester identities permitted to initiate remote access sessions through that specific Gateway or ZTWA deployment. Setting this list restricts usage to the listed identities only. For the Gateway, if the list is left empty, all Access IDs that otherwise pass RBAC are authorized to use the deployment. For ZTWA, the list is required.

Both must be configured correctly for a session to succeed: the Privileged Access ID must be able to fetch the item, and the requester's Access ID must be in the allow list (when one is configured) in addition to passing the [SRA RBAC](https://docs.akeyless.io/docs/sra-rbac-model) checks on the requested path.

**This is a deployment-level allow list, not a substitute for RBAC.** Passing this allow list does not by itself grant SRA access, the requester's Access Role still needs the relevant `sra-rule` capability (`allow_access`, `request_access`, or `justify_access_only`) on the target path. See [SRA RBAC Model](https://docs.akeyless.io/docs/sra-rbac-model).

## Naming Differs by Deployment Type  Use the Correct Key

There are two distinct SRA deployment types the **Gateway** and **Zero Trust Web Access (ZTWA)**- each with its own chart/env file, and each uses a different name for the requester allow list. They are functionally equivalent in purpose (restrict who may use that deployment), but the parameter name is **not interchangeable**  use the name that matches your deployment type.

| Deployment type              | Deployment model                                            | Privileged identity parameter                                                                 | Requester allow list parameter                                                                          |
| ---------------------------- | ----------------------------------------------------------- | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Gateway                      | Helm (`akeyless-gateway` chart)                             | Configured via the Gateway's own auth method (`globalConfig.gatewayAuth`)                     | `globalConfig.authorizedAccessIDs` (comma-separated list, under the chart's top-level/"Global" section) |
| Gateway                      | Docker Compose                                              | `GATEWAY_ACCESS_ID` / `GATEWAY_ACCESS_TYPE` in `gateway.env`                                  | `GATEWAY_AUTHORIZED_ACCESS_ID` in `gateway.env`                                                         |
| Zero Trust Web Access (ZTWA) | Helm (`akeyless-zero-trust-web-access` chart 4.0 and later) | `config.ztwaAuth.ztwaAccessID` (+ `config.ztwaAuth.ztwaExistingSecret` if using API Key auth) | `config.ztwaAuth.authorizedAccessIDs` (list, required)                                                  |
| Zero Trust Web Access (ZTWA) | Docker Compose                                              | `ZTWA_ACCESS_ID` (+ `ZTWA_ACCESS_KEY` if using API Key auth) in `.env`                        | `AUTHORIZED_ACCESS_IDS` in `.env` (comma-separated list, required)                                      |

This table is meant to prevent confusion with the following parameters: `globalConfig.allowedAccessPermissions` (Helm) / `ALLOWED_ACCESS_PERMISSIONS` (Docker Compose). That setting controls which Access IDs may **administer the Gateway itself** (admin console/API access and sub-claim permissions). It is unrelated to who may request an SRA session.

## Helm Example For Gateway

```yaml values.yaml
globalConfig:
  # Comma-separated list. Empty = all Access IDs that pass RBAC are authorized.
  authorizedAccessIDs: "<ACCESS_ID_1>,<ACCESS_ID_2>"
```

## Docker Compose Example For Gateway

```shell gateway.env
# Comma-separated list. Empty = all Access IDs that pass RBAC are authorized.
GATEWAY_AUTHORIZED_ACCESS_ID="<ACCESS_ID_1>,<ACCESS_ID_2>"
```

## Helm Example For ZTWA

```yaml values.yaml
config:
  ztwaAuth:
    ztwaAccessID: "<ZTWA_ACCESS_ID>"
    # For API Key auth only: a Kubernetes Secret with the key ztwa-access-key
    ztwaExistingSecret: "<SECRET_NAME>"
    # Required
    authorizedAccessIDs:
      - "<ACCESS_ID_1>"
      - "<ACCESS_ID_2>"
```

## Docker Compose Example For ZTWA

```shell .env
ZTWA_ACCESS_ID=<ZTWA_ACCESS_ID>
# For API Key auth only
ZTWA_ACCESS_KEY=<ACCESS_KEY>
# Required, comma-separated list
AUTHORIZED_ACCESS_IDS=<ACCESS_ID_1>,<ACCESS_ID_2>
```

## SSH Certificate Issuer Entitlements

For SSH-based SRA sessions, the SSH Certificate Issuer is part of the effective entitlement chain:

- Secure Remote Access must be enabled on the issuer.
- The issuer can restrict target hosts through host restriction controls.

For issuer configuration details, see [SSH Certificates](https://docs.akeyless.io/docs/sra-ssh-certificates).

## Validation Checklist

1. Confirm the Privileged Access ID/identity is configured and valid for your deployment type (Gateway/Unified SRA vs. ZTWA).
2. Confirm requester Access IDs are present in the correct allow list for the deployment type you're restricting: `authorizedAccessIDs` (Helm) or `GATEWAY_AUTHORIZED_ACCESS_ID` (Docker Compose) for Gateway/SRA, and `authorizedAccessIDs` (Helm) or `AUTHORIZED_ACCESS_IDS` (Docker Compose) for ZTWA.
3. Confirm you have not confused this with `allowedAccessPermissions`/`ALLOWED_ACCESS_PERMISSIONS` (Gateway admin access, not SRA requester access).
4. Confirm the requester's Access Role has the required SRA RBAC capability (`allow_access`, `request_access`, or `justify_access_only`) on the target path, see [SRA RBAC Model](https://docs.akeyless.io/docs/sra-rbac-model). Passing the allow list alone is not sufficient.
5. Confirm the SSH Certificate Issuer is enabled for SRA when SSH-based access is required.

## Related Pages

- [SRA RBAC Model](https://docs.akeyless.io/docs/sra-rbac-model)
- [Access Configuration and Policies](https://docs.akeyless.io/docs/sra-access-configuration-policies)
- [Zero Trust Web Access Topology](https://docs.akeyless.io/docs/sra-web-access-topology)
- [Zero Trust Web Access on Docker](https://docs.akeyless.io/docs/sra-web-access-docker)
- [Gateway Authentication and Access](https://docs.akeyless.io/docs/gateway-authentication-and-access)

<br />