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
Most [Akeyless CLI](https://docs.akeyless.io/docs/cli) commands work against any currently supported [Akeyless Gateway](https://docs.akeyless.io/docs/gateway-overview) version, since the CLI calls the same API whether it reaches the Akeyless SaaS directly or through a Gateway. There is no single blanket version pairing that the CLI or Gateway enforces.

Some CLI flags and Gateway features, however, depend on a minimum CLI or Gateway version. If you use one of these features against an older CLI or Gateway, the command or flag isn't recognized or the operation fails. Before upgrading or pinning a CLI or Gateway version, check the requirements below against the features you rely on.

## Known minimum version requirements

| Feature | Minimum version | Notes |
| --- | --- | --- |
| [Route all CLI traffic through the Gateway](https://docs.akeyless.io/docs/cli#route-all-cli-traffic-through-the-gateway) (`--force-gateway-routing`) | CLI `1.154.0` | Persists Gateway routing in `.akeyless/settings` for all profiles. |
| [Set or view the default CLI profile](https://docs.akeyless.io/docs/cli-profiles#manage-the-default-profile) (`set-default-profile`, `get-default-profile`) | CLI `1.142.0` | |
| [AI Security MCP integrations](https://docs.akeyless.io/docs/mcp) | CLI `1.130.0` | Required for MCP server command support. |
| [JKS certificate provisioning](https://docs.akeyless.io/docs/certificate-provisioning-to-ssh) (`--certificate-format jks`) | Gateway `5.8.0` | Also applies to JKS provisioning for Azure Key Vault targets. |
| [PFX certificate provisioning for Azure Key Vault targets](https://docs.akeyless.io/docs/cli-reference-encryption-keys#assoc-target-item) (`--certificate-format pfx`) | Gateway `5.8.0` | |
| [IIS certificate binding](https://docs.akeyless.io/docs/cli-reference-encryption-keys#assoc-target-item) (`--iis-*` flags) | Gateway `5.8.0` | Requires `--certificate-format pfx`; relevant to Windows targets over WinRM and their linked targets. |
| `AND`/`OR` operators in [Access Role and group sub-claims](https://docs.akeyless.io/docs/sub-claims) | Gateway `4.19.0` | |

<Callout icon="📘" theme="info">
  ### Note

  This list reflects version gates that Akeyless has documented or confirmed in the product source. It isn't a complete, continuously updated matrix of every CLI and Gateway version combination. If a command or flag you rely on isn't listed here, check its entry in the [CLI Reference](https://docs.akeyless.io/docs/cli-reference) or [Gateway Overview](https://docs.akeyless.io/docs/gateway-overview) for a version requirement, or contact Akeyless support.
</Callout>

## Deprecated functionality

Akeyless tracks functionality that is deprecated alongside a major Gateway version, including the Gateway version in which the change takes effect, on the [Breaking Changes](https://docs.akeyless.io/docs/gateway-v500) pages. Review the relevant breaking-changes page before upgrading to a new major Gateway version.

## Recommendations

* Keep the CLI and Gateway up to date to avoid missing features or fixes tied to a minimum version.
* Before upgrading the Gateway or CLI in an environment with automation or scripts, check the [Breaking Changes](https://docs.akeyless.io/docs/gateway-v500) pages for the versions you're moving across.
* When a command or flag fails unexpectedly after an upgrade, confirm the CLI and Gateway versions in use and compare them against the requirements above.
