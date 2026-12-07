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
Use this page to check compatibility before you upgrade the [Akeyless CLI](https://docs.akeyless.io/docs/cli) or the [Akeyless Gateway](https://docs.akeyless.io/docs/gateway-overview).

## How Compatibility Works

The CLI and the Gateway don't need matching versions. The CLI calls the same API whether it connects to Akeyless SaaS directly or through a Gateway, so there's no matrix of supported CLI and Gateway version pairs. You can upgrade either one on its own.

Version requirements apply to individual features only:

* **CLI**: a new command or flag needs the CLI version it was released in. An older CLI doesn't recognize it and the command fails.
* **Gateway**: some features need a minimum Gateway version. Check the feature's documentation before you rely on it.

### Gateway Version Checks

For features that need a minimum Gateway version, Akeyless checks the Gateway version when you use the feature. If the Gateway is too old, the request is usually rejected with a message that names the required version. For some features, Akeyless shows a warning instead, or the older Gateway doesn't apply the feature.

<Callout icon="📘" theme="info">
  ### Note

  The check uses the **oldest** instance in the Gateway cluster. One instance that wasn't upgraded blocks the feature for the whole cluster, so upgrade every instance.
</Callout>

## Check Your Versions

* **CLI**: run `akeyless --version`. If a newer version is available, the output says so. Add `--json` for output you can use in scripts and monitoring.
* **Gateway**: in the Akeyless Console, go to **Gateways**. Each Gateway instance shows its version.

## Deprecations

Deprecated CLI commands, flags, and API actions keep working, so upgrading the CLI or Gateway doesn't break existing scripts that use them. Some deprecated commands and flags are marked `[Deprecated]` in their CLI help (`akeyless <command> -h`), together with the command or flag to use instead.

Breaking changes in a major Gateway version, including removed functionality and the version it's removed in, are listed on that version's Breaking Changes page, for example [Gateway v5.0.0](https://docs.akeyless.io/docs/gateway-v500).

## Before You Upgrade

1. **Review what changed.**
   * CLI: run `akeyless update --show-changelog` to see the changes between your version and the latest one. Nothing is installed.
   * Gateway: for a major version, read its Breaking Changes page.
2. **Test first.** Upgrade a non-production environment, and run your automation and scripts against it.
3. **Upgrade the Gateway before using a new Gateway feature.** Upgrade every instance in the cluster.
4. **Upgrade the CLI.** Run `akeyless update` for the latest version, or `akeyless update --version <version>` to install a specific version.
