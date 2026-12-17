---
title: Quick Setup
excerpt: >-
  Set up Agentic Runtime Authority from start to finish with one AI Connector,
  one agent, and one recorded session.
deprecated: false
hidden: false
metadata:
  title: Agentic Runtime Authority Quick Setup
  description: >-
    Add an AI Connector, grant an agent access, add the Akeyless MCP server to
    the agent, and verify the session in Agentic Runtime Authority.
  robots: index
---
This guide describes how to set up [Agentic Runtime Authority](https://docs.akeyless.io/docs/agentic-runtime-authority) (ARA) from start to finish. Each step links to the page that covers that part in detail.

The result is:

* An AI Connector on an existing Dynamic Secret, with rules.
* A role that allows an agent to use the AI Connector.
* An AI agent that reaches the resource through the Akeyless Model Context Protocol (MCP) server.
* A recorded session for each request.

## Prerequisites

* An Akeyless account with Agentic Runtime Authority on the Enterprise or Enterprise+ tier.
* An existing secret of a type that Agentic Runtime Authority supports. See [Supported Targets And Secret Types](https://docs.akeyless.io/docs/agentic-runtime-authority#supported-targets-and-secret-types). This guide uses a PostgreSQL Dynamic Secret.
* An [Akeyless Gateway](https://docs.akeyless.io/docs/gateway-overview) version 5.9.0 or later, reachable from the machine where the agent runs on its configuration port (`8000`). The Gateway Access ID must have `read` permission on the secret.
* [Akeyless AI Insights](https://docs.akeyless.io/docs/akeyless-ai-insight) enabled at the account level, and configured on the Gateway with an LLM target.
* An authentication method for the agent.
* Akeyless CLI version 1.158.0 or later, installed on the machine where the agent runs, with a CLI profile that uses the authentication method of the agent.
* `update` permission on the secret, and permission to create access roles and associate them with authentication methods, for the user who runs this guide.

## Step 1: Add An AI Connector

An AI Connector is the secret that the agent uses to reach a resource. The permissions of the secret set what the agent can do on the resource, so this guide uses a read-only database Dynamic Secret.

To add the secret as an AI Connector and turn on Agentic Runtime Authority, run the following command:

```shell
akeyless ai-connector add \
  --name /demo/apps/analytics/postgres-ro \
  --enable-agentic-runtime-authority true \
  --output-rule "name=mask-email,rule=Mask email addresses in the returned results."
```

Where:

* `name`: The full path of the Dynamic Secret.
* `enable-agentic-runtime-authority`: Turns on rule enforcement for this AI Connector.
* `output-rule`: A rule in `name=...,rule=...` format. Repeat the flag for more than one rule.

To use the Console wizard instead, or to connect a remote MCP server, see [AI Connectors](https://docs.akeyless.io/docs/ai-connectors). To write input and output rules, see [Access and Rules](https://docs.akeyless.io/docs/ara-access-and-rules).

## Step 2: Grant The Agent Access

A role with the **Allow Access** capability lets an identity use the AI Connector.

1. Add the Agentic Runtime Authority rule to the role:

    ```shell
    akeyless set-role-rule \
      --role-name <role-name> \
      --path /demo/apps/analytics/postgres-ro \
      --rule-type ara-rule \
      --capability allow_access
    ```

2. Associate the role with the authentication method of the agent:

    ```shell
    akeyless assoc-role-am \
      --role-name <role-name> \
      --am-name <auth-method-name>
    ```

For the Console steps and for dashboard visibility, see [RBAC](https://docs.akeyless.io/docs/ara-rbac).

## Step 3: Add The MCP Server To The Agent

To integrate Akeyless with the AI agent, add the **Akeyless MCP server** configuration to the agent's config file. For general MCP concepts, command syntax, and client setup patterns, see [MCP Server](https://docs.akeyless.io/docs/mcp). The configuration below is specific to the [mcp-runtime-authority subcommand](https://docs.akeyless.io/docs/cli-reference#mcp-runtime-authority).

Create the configuration file for the client:

| Client | Configuration file |
| --- | --- |
| Claude | `~/Library/Application Support/Claude/claude_desktop_config.json` |
| Cursor | `~/.cursor/mcp.json` |
| GitHub Copilot | `~/.copilot/mcp-config.json` |

### For Claude And Cursor

Use the following configuration template for both **Claude** and **Cursor**. Replace the placeholder values with the environment details:

```json
{
  "mcpServers": {
    "akeyless-connector": {
      "command": "akeyless",
      "args": [
        "mcp-runtime-authority",
        "--gateway-url",
        "https://<Your-Akeyless-GW-URL>:8000",
        "--profile",
        "profile_name"
      ]
    }
  }
}
```

### For GitHub Copilot

Use the following configuration for **GitHub Copilot**:

```json
{
  "mcpServers": {
    "akeyless-connector": {
      "command": "akeyless",
      "args": [
        "mcp-runtime-authority",
        "--gateway-url", "https://<your-akeyless-gw-url>:8000",
        "--profile", "<profile-name>"
      ],
      "env": {},
      "tools": ["*"]
    }
  }
}
```

Start it the same way as any other Copilot MCP server: reload or restart Copilot, or run `/mcp show akeyless-connector` (interactive mode) to confirm that it is live.

### Configuration Values

The following values apply to every client:

* `gateway-url`: The Gateway URL where the Dynamic Secret exists.
* `secret-name`: Optional. Use this only to set a default path for the `query-db` MCP tool. This does not replace RBAC scoping for the server. Use role rules and secret permissions to restrict which secrets the profile can access.
* `profile`: The CLI profile with the required RBAC permissions for working with Agentic Runtime Authority.

To start the server with a default secret path, add `--secret-name`:

```shell
akeyless mcp-runtime-authority \
  --gateway-url https://<gateway-url>:8000 \
  --secret-name /demo/apps/analytics/postgres-ro \
  --profile <profile-name>
```

### Akeyless MCP Tools

When the MCP server is running, it exposes these workflows to the agent:

* `list-secrets`: Lists ARA-supported secrets that the current profile can access.
* `query-db`: Runs database queries. `payload` and `agent-id` are required. `secret-name` is required per request only when no default `--secret-name` was provided at server startup.
* `service-execute`: Runs service actions against supported service targets, including OAuth-backed flows such as GitHub. `secret-name`, `payload`, and `agent-id` are required.

For OAuth-backed service flows, `service-execute` can also require `auth-code` and `state` on the follow-up call after the server returns an authorization URL. See the [OAuth 2.1 workflow](https://docs.akeyless.io/docs/ai-connectors#oauth-21-workflow-for-service-execute).

## Step 4: Run A Request And Check The Session

Ask the agent a question that needs the AI Connector, for example:

```text
Query /demo/apps/analytics/postgres-ro for the current user and database.
```

To test the AI Connector without an agent, use the [runtime-authority command](https://docs.akeyless.io/docs/cli-reference#runtime-authority) for direct runtime queries through the Gateway:

```shell
akeyless runtime-authority \
  --name /demo/apps/analytics/postgres-ro \
  --payload 'SELECT current_user, current_database();' \
  --agent-id ai-assistant-01 \
  -u https://<gateway-url>:8000 \
  --profile <profile-name>
```

Each request is recorded as a session. To review it, see [Sessions and Reporting](https://docs.akeyless.io/docs/ara-sessions-and-reporting).

### What's Next

* [AI Connectors](https://docs.akeyless.io/docs/ai-connectors)
* [Access and Rules](https://docs.akeyless.io/docs/ara-access-and-rules)
* [RBAC](https://docs.akeyless.io/docs/ara-rbac)
* [Sessions and Reporting](https://docs.akeyless.io/docs/ara-sessions-and-reporting)
