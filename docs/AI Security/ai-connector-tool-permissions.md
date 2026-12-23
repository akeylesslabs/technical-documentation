---
title: AI Connector Tool Permissions
excerpt: >-
  Scan an AI Connector's tool tree and allow or deny individual tools and
  sub-commands before agents can use them.
deprecated: false
hidden: false
metadata:
  title: AI Connector Tool Permissions
  description: >-
    Scan the tools an AI Connector exposes, then allow or deny each tool and
    sub-command so agents can only run what you approve.
  robots: index
---
An [AI Connector](https://docs.akeyless.io/docs/ai-connectors) can expose many tools, and some of those tools break down further into sub-commands, for example a cloud connector's `aks` tool exposing `aks cluster list` as one of several sub-commands. Without tool permissions, once an agent can reach an AI Connector it can call every tool the connector exposes. **Tool Permissions** let the Gateway scan that tool tree, then allow or deny access at the tool level or at the sub-command level, so an agent can use only the tools and sub-commands an admin approves. This is enforced by the Gateway itself, separate from the AI judgment calls [Agentic Runtime Authority](https://docs.akeyless.io/docs/agentic-runtime-authority) input and output rules make.

## How The Gateway Scans The Tool Tree

The Gateway scans an AI Connector on two levels:

* **Tools** - a Remote MCP server's tools, a Local MCP service's tools, or the tools of a remote-host or database connector.
* **Sub-commands** - the operations a tool exposes. A cloud or Kubernetes tool exposes its individual commands (such as `aks cluster list`) as sub-commands. A remote-host connector's `run`, `upload`, and `download` tools take sub-commands too. A database connector's `query-db` tool breaks down by SQL statement type: `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `DDL`, `DCL`, and `EXECUTE`. A tool without sub-commands, such as the AWS CLI tool, is scanned and stored as a single entry.

The scan covers every AI Connector kind: Remote MCP, Local MCP services, remote hosts, and databases.

A tool's setting applies to all of its sub-commands. Setting a sub-command afterwards overrides the tool's setting for that sub-command only, until the tool itself is set again, which resets its sub-commands back to the tool's setting.

## Defaults

* The first scan of a connector allows every tool and sub-command it finds.
* A tool or sub-command that first appears in a later scan, for example because the underlying MCP server or database added one, is denied until an admin allows it.

## Enforcement

Once tool permissions are set on an AI Connector, the Gateway rejects a call to a denied tool or sub-command no matter how the agent phrases it: structured tool arguments, CLI-style text, natural language, or, for a database, the SQL statement itself. A denied call is recorded the same way as a call to an item the caller has no RBAC permission for.

`list-sub-tools` still returns denied tools and sub-commands to the agent, marked as denied, so an agent, or an admin reviewing the connector, can see the full tool tree and which parts are off-limits.

`list-items`, `ai-connector list`, and `describe-item` return the connector's allowed and total tool counts alongside its other Agentic Runtime Authority settings.

## Scan And Set Tool Permissions With The CLI

Use `ai-connector get-tools` to scan an AI Connector and list its tools, sub-commands, and their current states:

```shell
akeyless ai-connector get-tools --name /demo/apps/analytics/postgres-ro
```

A connector with no tool permissions yet has none of its tools restricted. Use `--init` to start it with every scanned tool allowed, the same tree the Console's first save stores:

```shell
akeyless ai-connector update-tools \
  --name /demo/apps/analytics/postgres-ro \
  --init
```

Once tool permissions exist, use repeated `--tool` and `--sub-tool` flags to change them. Each of these flags scans the connector first, so a misspelled tool or sub-command name is rejected before anything is saved:

```shell
akeyless ai-connector update-tools \
  --name /demo/apps/analytics/postgres-ro \
  --tool "query-db=allowed" \
  --sub-tool "query-db/DELETE=blocked" \
  --sub-tool "query-db/DDL=blocked"
```

* `--tool <name>=allowed|blocked` - sets a tool and resets its sub-commands to that state. Repeat the flag for multiple tools.
* `--sub-tool <tool>/<sub-command>=allowed|blocked` - overrides a single sub-command, or adds a new entry on a tool that accepts admin-entered names (such as a remote host's `run` tool, or a Kubernetes kind). Repeat the flag for multiple sub-commands.
* `--remove-sub-tool <tool>/<sub-command>` - deletes a stored, admin-entered sub-command name; it's the only way to remove one.
* `--clear` - removes all stored tool permissions, so the connector's tools stop being restricted.
* `--tools-json <file>` - replaces the stored tool permissions outright with a JSON file you provide, instead of scanning the connector and applying the flags above.
* `--expected-hash <hash>` - guards the update against a concurrent change: the update is refused when the tool permissions changed since the hash was read. Defaults to the hash of the tree the command just scanned or read.
* `--oauth-state <state>` - finishes a scan of a Remote MCP connector that uses OAuth 2.1 Authorization Code: when a scan requires sign-in it returns an authorization URL, and the command is re-run with the returned state after the user signs in.

To set tool permissions when first adding a connector, pass `--tools-json` to `ai-connector add <type>` as well.

### `--tools-json` File Format

```json
{
  "tools": [
    {
      "name": "aks",
      "state": "allowed",
      "catalog_revision": 0,
      "sub_tools": [
        { "name": "aks_cluster_get", "state": "blocked" },
        { "name": "ls", "state": "allowed", "entry": true }
      ]
    }
  ]
}
```

* `state` is `allowed` or `blocked`.
* `catalog_revision` pins the tool to the sub-command set the Gateway knew about when the permissions were saved; Akeyless uses it to detect sub-commands added since.
* `entry` marks a sub-command an admin typed in, such as a Kubernetes custom resource kind or a remote-host program name, rather than one the Gateway's scan found on its own.

## View Tool Permissions

`describe-item` on an AI Connector returns, alongside its other Agentic Runtime Authority settings:

* The saved tool permissions.
* `tool_permissions_hash` - a hash of the saved tool permissions, used as `--expected-hash` to detect concurrent changes.
* `tools_allowed` and `tools_total` - the connector's allowed and total tool counts.
* `tool_permissions_enforced` - whether the connected Gateway enforces tool permissions.

## Related AI Guides

* [AI Connectors](https://docs.akeyless.io/docs/ai-connectors)
* [Agentic Runtime Authority](https://docs.akeyless.io/docs/agentic-runtime-authority)
* [MCP Server](https://docs.akeyless.io/docs/mcp)
