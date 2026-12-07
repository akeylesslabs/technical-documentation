---
title: CLI and Gateway Version Compatibility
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
The [Akeyless CLI](https://docs.akeyless.io/docs/cli) and the [Akeyless Gateway](https://docs.akeyless.io/docs/gateway-overview) don't check each other's version, and no fixed list of supported CLI and Gateway pairs exists. The CLI calls the same API whether it reaches Akeyless SaaS directly or goes through a Gateway, so compatibility is decided feature by feature, not by CLI and Gateway version pairs.

Version requirements depend on the feature:

* **Gateway features**: Akeyless checks the version of your Gateway for the features listed in [Gateway Version Requirements](#gateway-version-requirements). An older Gateway can cause the request to be rejected, return a warning, or silently skip the feature.
* **CLI commands and flags**: each new command or flag needs the CLI version it was released in. An older CLI doesn't recognize it. To see when a command or flag was added, check the CLI changelog. Keep the CLI current with `akeyless update`.

## Gateway Version Requirements

Akeyless checks the Gateway version for the following features. This is the complete list of features with a minimum Gateway version.

| Feature                                                                                                                                                       | Minimum Gateway version | With an older Gateway                                                                                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Changing Gateway permissions, other than the Admin permission                                                                                                 | `3.32.0`                | The request is rejected.                                                                                                                        |
| Secure Remote Access (SRA) rules in Access Roles                                                                                                              | `3.46.0`                | The rules are **silently left out** of the role when the Gateway reads it. Users get no SRA access through that Gateway, and no error is shown. |
| `AND`/`OR` operators in [Access Role and group sub-claims](https://docs.akeyless.io/docs/sub-claims)                                                          | `4.19.0`                | A warning asks you to upgrade your Gateways. The configuration is saved.                                                                        |
| Runtime Authority rules in Access Roles                                                                                                                       | `4.23.0`                | The rules are **silently left out** of the role when the Gateway reads it. No error is shown.                                                   |
| [PFX certificate provisioning to remote hosts](https://docs.akeyless.io/docs/cli-reference-encryption-keys#assoc-target-item) (`--certificate-format pfx`)    | `5.5.0`                 | The request is rejected. Older Gateways would write the certificate in PEM format.                                                              |
| [JKS certificate provisioning](https://docs.akeyless.io/docs/certificate-provisioning-to-ssh) (`--certificate-format jks`)                                    | `5.8.0`                 | The request is rejected. Older Gateways would write the certificate in PEM format.                                                              |
| [PFX certificate provisioning to Azure Key Vault](https://docs.akeyless.io/docs/cli-reference-encryption-keys#assoc-target-item) (`--certificate-format pfx`) | `5.8.0`                 | The request is rejected.                                                                                                                        |
| [IIS certificate binding](https://docs.akeyless.io/docs/cli-reference-encryption-keys#assoc-target-item) (`--iis-*` flags)                                    | `5.8.0`                 | The request is rejected. Older Gateways import the PFX certificate but don't bind it to the IIS website. Requires `--certificate-format pfx`.   |

<Callout icon="📘" theme="info">
  ### Note

  Upgrade every instance in a Gateway cluster. If any instance is older than the minimum version, the feature behaves as described for an older Gateway.
</Callout>

## Deprecated Functionality

Deprecated commands and flags still work. Replace them in your scripts and automation before you upgrade, so they aren't affected when they're removed.

### CLI Commands and API Actions

| Deprecated                                                                                                                          | Use instead                                                    |
| ----------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| `get-target`                                                                                                                        | `target get`                                                   |
| `delete-target`                                                                                                                     | `target delete`                                                |
| `update-target-details`, and its aliases `update-web-target-details`, `update-ldap-target-details`, and `update-ssh-target-details` | `target update <target-type>`, for example `target update ssh` |
| `rotate-token`                                                                                                                      | `uid-rotate-token`                                             |

The API actions for these commands are deprecated in the same way.

### CLI Flags

| Command                                                                                      | Deprecated flag                       | Use instead                              |
| -------------------------------------------------------------------------------------------- | ------------------------------------- | ---------------------------------------- |
| Item create and update commands                                                              | `--metadata` (`-m`), `--new-metadata` | `--description` (CLI `1.62.0` and later) |
| Item create and update commands                                                              | `--comment`, `--new-comment`          | `--description` (CLI `1.63.0` and later) |
| `update-secret-val`, `update-rotated-secret`, `gateway-update-item`, `update-target-details` | `--new-version`                       | `--keep-prev-version`                    |
| `update-ssh-target`                                                                          | `--update-version`                    | `--keep-prev-version`                    |
| `gateway-create-rotated-secret`, `update-rotated-secret`                                     | `--ssh-username`                      | `--rotated-username`                     |
| `gateway-create-rotated-secret`, `update-rotated-secret`                                     | `--ssh-password`                      | `--rotated-password`                     |
| `gateway-create-rotated-secret`                                                              | `--rotator-creds-type`                | `--authentication-credentials`           |
| `create-auth-method-azure-ad`                                                                | `--audience`                          | None. Remove the flag.                   |
| `decrypt-file`                                                                               | `--cyphertext-header`                 | None. Remove the flag.                   |

### Gateway

Functionality deprecated in a major Gateway version, and the version where the change takes effect, is listed on the Breaking Changes page for that version. For example, Gateway `5.0.0` removes the built-in telemetry and internal log forwarding. See [Gateway v5.0.0](https://docs.akeyless.io/docs/gateway-v500).

## Before You Upgrade

1. Check your versions. For the CLI, run `akeyless --version`. For the Gateway, open **Gateways** in the Akeyless Console.
2. If you use a feature in [Gateway Version Requirements](#gateway-version-requirements), upgrade every Gateway instance to at least that version. Check the SRA and Runtime Authority rows first, because an older Gateway causes no error for those.
3. Search your scripts and pipelines for the commands and flags in [Deprecated Functionality](#deprecated-functionality), and replace them.
4. Before a major Gateway upgrade, read the Breaking Changes page for the versions you're moving across.
5. Upgrade a non-production environment first, and run your automation against it.
