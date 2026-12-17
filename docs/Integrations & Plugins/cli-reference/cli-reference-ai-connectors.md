---
title: CLI Reference - AI Connectors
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
This section outlines the CLI commands relevant to [AI Connectors](https://docs.akeyless.io/docs/ai-connectors).

The `ai-connector` commands are the recommended way to manage AI Connectors and their [Agentic Runtime Authority](https://docs.akeyless.io/docs/agentic-runtime-authority) settings. The Agentic Runtime Authority flags of `update-item`, the `--ai-connector-only` flag of `list-items`, and the deprecated Agentic Runtime Authority flags of the secret create and update commands still work, but use the `ai-connector` commands instead.

An AI Connector can be a Static Secret, a Rotated Secret, a Dynamic Secret, or an SSH Certificate Issuer. Items in a personal folder can't be AI Connectors. A Remote MCP secret that you create with `create-mcp-secret` is an AI Connector from the start.

<CLIGeneralFlags />

## `ai-connector add`

Adds an item as an AI Connector that agents can reach through Agentic Runtime Authority. Run it again on an existing AI Connector to change its Agentic Runtime Authority settings.

Each flag that you set replaces the stored value, and the settings that you omit stay as they are. For example, `--input-rule` replaces all the existing input rules of the AI Connector, so pass every input rule that you want to keep.

### Usage

```shell
akeyless ai-connector add \
--name <Item name> \
--enable-agentic-runtime-authority <true/false> \
--input-rule "name=<Rule name>,rule=<Rule definition>" \
--output-rule "name=<Rule name>,rule=<Rule definition>"
```

### Flags

`-n, --name`: **Required**, Name of the item to add as an AI Connector

`--enable-agentic-runtime-authority`: Turns Agentic Runtime Authority rule enforcement on or off for this AI Connector \[`true`/`false`]. When `false`, the custom input and output rules aren't enforced

`--ara-enabled`: Same as `--enable-agentic-runtime-authority`, kept for existing scripts. Use `--enable-agentic-runtime-authority` instead

`--enable-ai-quorum`: Turns AI Quorum checks on or off for this AI Connector \[`true`/`false`]. Quorum models are consulted in addition to the Default model before a risky action is allowed. AI Quorum runs only when it's also turned on for the account with `update-account-settings --enable-ai-quorum true`

`--input-rule`: Agentic input rule in `name=...,rule=...` format, for example: `name=rule1,rule=Sanitize input`. To specify multiple rules, repeat the flag

`--output-rule`: Agentic output rule in `name=...,rule=...` format, for example: `name=rule1,rule=Mask secrets`. To specify multiple rules, repeat the flag

`--ara-allowed-host`: Host that an agent can reach through this AI Connector, in `host` or `host:port` format. To specify multiple hosts, repeat the flag. Can't be used with `--ara-allowed-target` (relevant only for SSH Certificate Issuer, LDAP Rotated Secret, and LDAP Dynamic Secret)

`--ara-allowed-target`: Linked target whose hosts an agent can reach through this AI Connector. To specify multiple targets, repeat the flag. Can't be used with `--ara-allowed-host` (relevant only for SSH Certificate Issuer, LDAP Rotated Secret, and LDAP Dynamic Secret)

`--ara-host-provider`: Allowed hosts provider \[`explicit`/`target`], default is `explicit`. To clear the allowed hosts and fall back to the Secure Remote Access hosts, set this flag without `--ara-allowed-host` or `--ara-allowed-target`

## `ai-connector list`

Lists the items that are AI Connectors

### Usage

```shell
akeyless ai-connector list \
--path <Path to folder>
```

### Flags

`--filter`: Filter by item name or part of it

`--tag`: Filter by item tag

`--path`: Path to folder

`--pagination-token`: Next page reference

`--auto-pagination[=enabled]`: Retrieve all items using pagination, when disabled retrieving only first 1000 items

## `ai-connector remove`

Removes an item from the AI Connectors. The item itself isn't deleted.

### Usage

```shell
akeyless ai-connector remove \
--name <Item name>
```

### Flags

`-n, --name`: **Required**, Name of the item to remove from the AI Connectors
