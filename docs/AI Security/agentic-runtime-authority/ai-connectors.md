---
title: AI Connectors
excerpt: >-
  List, create, and manage AI Connectors in the Akeyless Console for Agentic
  Runtime Authority.
deprecated: false
hidden: false
metadata:
  title: AI Connectors
  description: >-
    Use the Akeyless Console AI Connectors page to list, create, and edit the
    secrets agents reach through Agentic Runtime Authority.
  robots: index
---
An **AI Connector** is an Akeyless item that an AI agent can use to reach a resource without ever seeing its credentials (Secretless AI). The item can be a static secret, a rotated or dynamic secret, or an SSH Certificate Issuer. When an agent connects to the Akeyless Agentic Runtime Authority MCP server, it lists the AI Connectors available to it and uses one to act on a resource, such as a database, a cloud account, a Kubernetes cluster, a host, or a remote MCP server. Turn on [Agentic Runtime Authority](https://docs.akeyless.io/docs/agentic-runtime-authority)  on a connector to also check each action against input and output rules and, optionally, AI Quorum. The **AI Connectors** page, under **Agentic Runtime Authority** next to **Sessions**, is where you list, create, and edit these connectors.

## AI Connectors List

The AI Connectors page lists the account's AI Connectors, with search to filter by name.&#x20;

Use **Add** to open the create wizard, or select an existing row to open its details drawer.

## Create An AI Connector

Select **Add** to open the **Create AI Connector** wizard. The wizard has three steps:

1. **Select Type** - Choose the type of AI Connector.
2. **Basic Configuration** - Select an existing secret, or create a new one for a remote MCP server.
3. **Agentic Runtime Authority** - Optionally turn on Agentic Runtime Authority, rules, and AI Quorum.

### Step 1: Select Type

The types are grouped by category, with search to filter by name. Each type except **Custom AI Connector** adds an existing secret of that type:

### Step 2: Basic Configuration

**For an existing secret**, select it in **Name**. The list shows only secrets of the selected type that are not already AI Connectors. The step then shows the secret's **Location**, **Item Type**, **Target**, **Connection Type**, and **Gateway**, which cannot be edited here.

The selected secret becomes an AI Connector, which agents can use when their role has the Allow Access permission on it. See [RBAC](https://docs.akeyless.io/docs/ara-rbac).<br /><br />The secret's own permissions decide what the agent can do on the resource. See [Access By Secret Type](https://docs.akeyless.io/docs/ara-access-and-rules).

**For Custom AI Connector**, this step creates a static secret that holds the connection details of the remote MCP server:

* **Name** - The name of the AI Connector and of its secret.
* **Location** - The path the secret is saved under.
* **Description**, **Tags**, and **Delete Protection**.
* **Type** - **Bearer Token** (default), **OAuth 2.1 — Client Credentials**, or **OAuth 2.1 — Authorization Code**.
* **Protection Key** - The key that encrypts the secret value. The account default is used when none is selected.
* **Value** - The **URL** of the MCP server, and the fields of the selected type:
  * **Bearer Token**: **Bearer Token**.
  * **OAuth 2.1 — Client Credentials**: **Client ID**, **Client Secret**, and optionally **Token URL** and **Scopes**.
  * **OAuth 2.1 — Authorization Code**: **Client ID**, and optionally **Client Secret**, **Token URL**, **Scopes**, **Redirect URI**, and **Refresh Token**.<br />

### Step 3: Agentic Runtime Authority

This step sets the runtime control for the AI Connector. When **Enable Agentic Runtime Authority** is off, the AI Connector is used for Secretless AI only.

* **Enable Agentic Runtime Authority** - Turns on runtime control for this AI Connector. The rules and AI Quorum below apply only when it is on.
* **Enable AI Quorum** - Validates each action against multiple LLMs instead of one, and blocks the action when any model denies it. It is available only when AI Quorum is turned on for the account. See [AI Quorum](https://docs.akeyless.io/docs/ara-access-and-rules#ai-quorum).
* **Input Rules** - Define what the agent is allowed to send, such as queries, commands, or service actions. A request that breaks an input rule is blocked before it reaches the resource.
* **Output Rules** - Define what data can be returned to the agent. Content that breaks an output rule is filtered or redacted.
* **Allowed Hosts** - Shown only for an SSH Certificate Issuer or an LDAP secret. Limits the hosts that the agent can reach through this AI Connector. Add at least one host in **Host(s)**, or select linked **Targets**. It is required whether Agentic Runtime Authority is on or off.

To write rules, see [Access and Rules](https://docs.akeyless.io/docs/ara-access-and-rules).

Select **Finish** to save the AI Connector.

## View And Edit An AI Connector

Selecting an AI Connector from the list opens a details drawer with two tabs:

* **General** - the Basic Configuration fields from the create wizard.
* **Agentic Runtime Authority** - the input rules, output rules, and AI Quorum setting.

Saving changes from either tab updates the underlying secret.

## Delete An AI Connector

Deleting an AI Connector from the list clears only its AI Connector object. It does not delete the secret, and it does not clear the secret's stored Agentic Runtime Authority rules or AI Quorum setting, those values stay on the secret in case it is added back as an AI Connector later. Because the Gateway refuses every Agentic Runtime Authority call on a secret that is not currently marked as an AI Connector, removing it stops agents from reaching it through Agentic Runtime Authority even though the stored rules are not cleared.

### Create A Static MCP Secret

To use a static secret as an MCP target, create it with the `create-mcp-secret` command for the MCP server's authentication type:

* [Bearer token](https://docs.akeyless.io/docs/cli-reference-static-secrets#create-mcp-secret-bearer-token)
* [OAuth 2.1 Authorization Code](https://docs.akeyless.io/docs/cli-reference-static-secrets#create-mcp-secret-oauth-authorization-code)
* [OAuth 2.1 Client Credentials](https://docs.akeyless.io/docs/cli-reference-static-secrets#create-mcp-secret-oauth-client-credentials)

## Act On Behalf Of A User

An AI Connector of type **OAuth 2.1 - Authorization Code** lets the agent act on the remote MCP server with a user's sign-in. The user signs in to the provider once and approves the access that the AI Connector requests. The Gateway exchanges that approval for tokens, keeps them, and renews them automatically. The agent never sees the user's password or tokens.

### Create The AI Connector

1. In the Console, go to **Agentic Runtime Authority** > **AI Connectors** and create a new AI Connector. The **Create AI Connector** wizard opens.

2. In **Select Type**, choose **Custom AI Connector**.

3. In **Basic Configuration**, enter a name, select the authentication type **OAuth 2.1 - Authorization Code**, and fill in the fields:

   | Field             | Required | What to enter                                                                            |
   | ----------------- | -------- | ---------------------------------------------------------------------------------------- |
   | **URL**           | Yes      | The URL of the remote MCP server.                                                        |
   | **Client ID**     | Yes      | The Client ID of the provider's OAuth app.                                               |
   | **Client Secret** | No       | The Client Secret of the provider's OAuth app, if it has one.                            |
   | **Token URL**     | No       | The provider's token endpoint. When empty, the Gateway discovers it from the MCP server. |
   | **Scopes**        | No       | The access the AI Connector requests, separated by spaces, for example `read write`.     |
   | **Redirect URI**  | Yes      | `https://<your-gateway-address>/config/ara_oauth_callback`                               |
   | **Refresh Token** | No       | Leave empty. The Gateway fills it in after the first sign-in.                            |

   Register the same **Redirect URI** in the provider's OAuth app. The two values must match exactly.

   <Callout icon="ℹ️" theme="info">
     ### Note

     The Gateway callback address is available from Gateway version 5.8.0. For Gateway versions below 5.8.0, see [Manual Code Flow](https://docs.akeyless.io/docs/act-on-behalf-of-a-user) for the value to enter and how to complete the sign-in.
   </Callout>

4. In **Tools**, select a Gateway to scan the tools of the MCP server. When the Console asks you to sign in to the MCP server, open the sign-in link, approve the access, and select **Retry**. Then set the permission for each tool.

5. In **Agentic Runtime Authority**, turn on **Enable Agentic Runtime Authority**, add input and output rules as needed, and finish the wizard.

To create the same AI Connector from the CLI:

```shell
akeyless create-mcp-secret oauth-authorization-code \
  --name /demo/services/github/oauth-app \
  --url <mcp-server-url> \
  --oauth-client-id <client-id> \
  --oauth-client-secret <client-secret> \
  --oauth-scopes <scopes> \
  --oauth-redirect-uri https://<your-gateway-address>/config/ara_oauth_callback

akeyless ai-connector add \
  --name /demo/services/github/oauth-app \
  --enable-agentic-runtime-authority true
```

### Sign In

The first request through the AI Connector starts the sign-in:

1. The agent sends an action through the AI Connector. The Gateway has no sign-in for the provider yet, so it does not run the action. It returns a sign-in link instead, and the agent shows the link to the user.
2. The user opens the link within 10 minutes, signs in to the provider, and approves the requested access. The browser shows **Authorization complete**.
3. The agent sends the same action again. The Gateway now holds the sign-in, so it runs the action on the remote MCP server and returns the result.

Later actions run without another sign-in.

If the browser shows **Authorization failed**, the link expired, was already used, or the user cancelled. The agent sends the action again to get a new link.

### Example

The first call and the call after the sign-in are identical:

```json
{
  "tool": "service-execute",
  "arguments": {
    "secret-name": "/demo/services/github/oauth-app",
    "payload": "{\"action\":\"list-repositories\"}",
    "agent-id": "ai-assistant-01"
  }
}
```

## Related AI Guides

* [Agentic Runtime Authority](https://docs.akeyless.io/docs/agentic-runtime-authority)
* [Quick Setup](https://docs.akeyless.io/docs/ara-quick-setup)
* [Access and Rules](https://docs.akeyless.io/docs/ara-access-and-rules)
* [Akeyless AI Insights](https://docs.akeyless.io/docs/akeyless-ai-insight)
* [MCP Server](https://docs.akeyless.io/docs/mcp)

An **AI Connector** is an Akeyless item that an AI agent can use to reach a resource without ever seeing its credentials (Secretless AI). The item can be a static secret, a rotated or dynamic secret, or an SSH Certificate Issuer. When an agent connects to the Akeyless Agentic Runtime Authority MCP server, it lists the AI Connectors available to it and uses one to act on a resource, such as a database, a cloud account, a Kubernetes cluster, a host, or a remote MCP server. Set tool permissions on a connector to decide which of its tools an agent can call. Turn on [Agentic Runtime Authority](https://docs.akeyless.io/docs/agentic-runtime-authority)  on a connector to also check each action against input and output rules and, optionally, AI Quorum. The **AI Connectors** page, under **Agentic Runtime Authority** next to **Sessions**, is where you list, create, and edit these connectors.

## AI Connectors List

The AI Connectors page lists the account's AI Connectors, with search to filter by name.&#x20;

Use **Add** to open the create wizard, or select an existing row to open its details drawer.

## Create An AI Connector

Select **Add** to open the **Create AI Connector** wizard. The wizard has four steps:

1. **Select Type** - Choose the type of AI Connector.
2. **Basic Configuration** - Select an existing secret, or create a new one for a remote MCP server.
3. **Tools** - Set which tools of the AI Connector an agent can call.
4. **Agentic Runtime Authority** - Optionally turn on Agentic Runtime Authority, rules, and AI Quorum.

### Step 1: Select Type

The types are grouped by category, with search to filter by name. Each type except **Custom AI Connector** adds an existing secret of that type:

### Step 2: Basic Configuration

**For an existing secret**, select it in **Name**. The list shows only secrets of the selected type that are not already AI Connectors. The step then shows the secret's **Location**, **Item Type**, **Target**, **Connection Type**, and **Gateway**, which cannot be edited here.

The selected secret becomes an AI Connector, which agents can use when their role has the Allow Access permission on it. See [RBAC](https://docs.akeyless.io/docs/ara-rbac).<br /><br />The secret's own permissions decide what the agent can do on the resource. See [Access By Secret Type](https://docs.akeyless.io/docs/ara-access-and-rules).

**For Custom AI Connector**, this step creates a static secret that holds the connection details of the remote MCP server:

* **Name** - The name of the AI Connector and of its secret.
* **Location** - The path the secret is saved under.
* **Description**, **Tags**, and **Delete Protection**.
* **Type** - **Bearer Token** (default), **OAuth 2.1 — Client Credentials**, or **OAuth 2.1 — Authorization Code**.
* **Protection Key** - The key that encrypts the secret value. The account default is used when none is selected.
* **Value** - The **URL** of the MCP server, and the fields of the selected type:
  * **Bearer Token**: **Bearer Token**.
  * **OAuth 2.1 — Client Credentials**: **Client ID**, **Client Secret**, and optionally **Token URL** and **Scopes**.
  * **OAuth 2.1 — Authorization Code**: **Client ID**, and optionally **Client Secret**, **Token URL**, **Scopes**, **Redirect URI**, and **Refresh Token**.<br />

### Step 3: Tools

**The Gateway scans the tools again each time the tab opens, so tools and sub-commands that the resource added since the last save appear here, blocked and marked New.**

This step sets which tools of the AI Connector an agent can call. The Gateway scans the resource and lists its tools. Some tools also list sub-commands. For example, a database has one `query-db` tool with a sub-command for each SQL statement type, such as `SELECT`, `INSERT`, `UPDATE`, `DELETE`, and `DDL`.

* **Gateway** - The Gateway that scans the tools. Select one when the secret is not already tied to a Gateway.
* **All tools permission** - **All Allow** or **All Block** sets every tool at once.
* **Allow** or **Block** - Set on each tool and on each sub-command. A tool's setting applies to all of its sub-commands. A sub-command that you set afterwards keeps its own setting until the tool is set again.
* **Search sub-commands** and **Show new** - Filter the sub-commands of a tool.

Some tools take a list of names instead of fixed sub-commands. The `run` tool of a remote host takes program names, and the Kubernetes resource tools take custom kinds. The list allows names, it does not block them. When the list is empty, any program can run, or any custom kind is allowed.

A sub-command that can run other statements, such as `EXECUTE` on a database, runs only when every sub-command of its tool is allowed.

**Defaults**

* On the first scan, every tool is allowed.
* After the tool permissions are saved, a tool or sub-command that the resource adds later is blocked and marked **New** until you allow it. Use **Allow new sub-commands** on a tool to let its new sub-commands follow the tool's setting.
* When you continue without a scan, for example when no Gateway is selected or the scan fails, the AI Connector is saved without tool permissions, so every tool can run.

**For a Custom AI Connector of type OAuth 2.1 — Authorization Code**, the Gateway must sign in to the MCP server before it can list the tools. Open the sign-in link that the Console shows, approve the access, and select **Retry**. The **Redirect URI** must be the Gateway callback address. See [Act On Behalf Of A User](#act-on-behalf-of-a-user).

The Gateway refuses every call to a blocked tool or sub-command and records the call as a blocked session. When an agent lists the tools of an AI Connector, the blocked tools are marked as denied.

<Callout icon="ℹ️" theme="info">
  ### Note

  Tool permissions are enforced from Gateway version 5.10.0. On an older Gateway every tool can run, and the Console shows **This gateway does not enforce tool permissions yet. Upgrade the gateway.**
</Callout>

### Step 4: Agentic Runtime Authority

This step sets the runtime control for the AI Connector. When **Enable Agentic Runtime Authority** is off, the AI Connector is used for Secretless AI only.

* **Enable Agentic Runtime Authority** - Turns on runtime control for this AI Connector. The rules and AI Quorum below apply only when it is on.
* **Enable AI Quorum** - Validates each action against multiple LLMs instead of one, and blocks the action when any model denies it. It is available only when AI Quorum is turned on for the account. See [AI Quorum](https://docs.akeyless.io/docs/ara-access-and-rules#ai-quorum).
* **Input Rules** - Define what the agent is allowed to send, such as queries, commands, or service actions. A request that breaks an input rule is blocked before it reaches the resource.
* **Output Rules** - Define what data can be returned to the agent. Content that breaks an output rule is filtered or redacted.
* **Allowed Hosts** - Shown only for an SSH Certificate Issuer or an LDAP secret. Limits the hosts that the agent can reach through this AI Connector. Add at least one host in **Host(s)**, or select linked **Targets**. It is required whether Agentic Runtime Authority is on or off.

To write rules, see [Access and Rules](https://docs.akeyless.io/docs/ara-access-and-rules).

Select **Finish** to save the AI Connector.

## View And Edit An AI Connector

Selecting an AI Connector from the list opens a details drawer with three tabs:

* **General** - the Basic Configuration fields.
* **Tools** - the tool list and permissions.&#x20;
* **Agentic Runtime Authority** - the input rules, output rules, and AI Quorum setting.

Saving changes from any tab updates the underlying secret.

## Delete An AI Connector

Deleting an AI Connector from the list clears only its AI Connector object. It does not delete the secret, and it does not clear the secret's stored tool permissions, Agentic Runtime Authority rules or AI Quorum setting, those values stay on the secret in case it is added back as an AI Connector later. Because the Gateway refuses every Agentic Runtime Authority call on a secret that is not currently marked as an AI Connector, removing it stops agents from reaching it through Agentic Runtime Authority even though the stored rules are not cleared.

### Create A Static MCP Secret

To use a static secret as an MCP target, create it with the `create-mcp-secret` command for the MCP server's authentication type:

* [Bearer token](https://docs.akeyless.io/docs/cli-reference-static-secrets#create-mcp-secret-bearer-token)
* [OAuth 2.1 Authorization Code](https://docs.akeyless.io/docs/cli-reference-static-secrets#create-mcp-secret-oauth-authorization-code)
* [OAuth 2.1 Client Credentials](https://docs.akeyless.io/docs/cli-reference-static-secrets#create-mcp-secret-oauth-client-credentials)

## Manage Tool Permissions From The CLI

To list the tools of an AI Connector with their permissions:

```shell
akeyless ai-connector get-tools \
  --name /demo/services/github/oauth-app \
  --gateway-url https://<your-gateway-address>:8000
```

To set tool permissions, use `ai-connector update-tools`. The Gateway scans the AI Connector first, and the names you pass are checked against the scan.

```shell
# Start tool permissions on an AI Connector that has none: every scanned tool is allowed
akeyless ai-connector update-tools \
  --name /demo/databases/orders-db \
  --gateway-url https://<your-gateway-address>:8000 \
  --init

# Block a tool, and block one sub-command of another tool
akeyless ai-connector update-tools \
  --name /demo/databases/orders-db \
  --gateway-url https://<your-gateway-address>:8000 \
  --tool <tool-name>=blocked \
  --sub-tool query-db/DELETE=blocked

# Remove the tool permissions, so every tool can run
akeyless ai-connector update-tools \
  --name /demo/databases/orders-db \
  --clear
```

| Flag                             | What it does                                                                                                     |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `--init`                         | Starts tool permissions with every scanned tool allowed. Required with the other flags when none are stored yet. |
| `--tool <tool>=allowed\|blocked` | Sets a tool and all of its sub-commands.                                                                         |
| `--sub-tool <tool>/<sub>=...`    | Sets one sub-command. On a tool that takes a list of names, a new name is added to the list.                     |
| `--remove-sub-tool <tool>/<sub>` | Deletes a stored sub-command setting or a name from a list.                                                      |
| `--tools-json <file>`            | Replaces all tool permissions with the content of a file. Cannot be combined with the other tool flags.          |
| `--clear`                        | Removes the tool permissions. Cannot be combined with the other tool flags.                                      |

## Act On Behalf Of A User

An AI Connector of type **OAuth 2.1 - Authorization Code** lets the agent act on the remote MCP server with a user's sign-in. The user signs in to the provider once and approves the access that the AI Connector requests. The Gateway exchanges that approval for tokens, keeps them, and renews them automatically. The agent never sees the user's password or tokens.

### Create The AI Connector

1. In the Console, go to **Agentic Runtime Authority** > **AI Connectors** and create a new AI Connector. The **Create AI Connector** wizard opens.

2. In **Select Type**, choose **Custom AI Connector**.

3. In **Basic Configuration**, enter a name, select the authentication type **OAuth 2.1 - Authorization Code**, and fill in the fields:

   | Field             | Required | What to enter                                                                            |
   | ----------------- | -------- | ---------------------------------------------------------------------------------------- |
   | **URL**           | Yes      | The URL of the remote MCP server.                                                        |
   | **Client ID**     | Yes      | The Client ID of the provider's OAuth app.                                               |
   | **Client Secret** | No       | The Client Secret of the provider's OAuth app, if it has one.                            |
   | **Token URL**     | No       | The provider's token endpoint. When empty, the Gateway discovers it from the MCP server. |
   | **Scopes**        | No       | The access the AI Connector requests, separated by spaces, for example `read write`.     |
   | **Redirect URI**  | Yes      | `https://<your-gateway-address>/config/ara_oauth_callback`                               |
   | **Refresh Token** | No       | Leave empty. The Gateway fills it in after the first sign-in.                            |

   Register the same **Redirect URI** in the provider's OAuth app. The two values must match exactly.

   <Callout icon="ℹ️" theme="info">
     ### Note

     The Gateway callback address is available from Gateway version 5.8.0. For Gateway versions below 5.8.0, see [Manual Code Flow](https://docs.akeyless.io/docs/act-on-behalf-of-a-user) for the value to enter and how to complete the sign-in.
   </Callout>

4. In **Tools**, select a Gateway to scan the tools of the MCP server. When the Console asks you to sign in to the MCP server, open the sign-in link, approve the access, and select **Retry**. Then set the permission for each tool. See [Step 3: Tools](#step-3-tools).

5. In **Agentic Runtime Authority**, turn on **Enable Agentic Runtime Authority**, add input and output rules as needed, and finish the wizard.

To create the same AI Connector from the CLI:

```shell
akeyless create-mcp-secret oauth-authorization-code \
  --name /demo/services/github/oauth-app \
  --url <mcp-server-url> \
  --oauth-client-id <client-id> \
  --oauth-client-secret <client-secret> \
  --oauth-scopes <scopes> \
  --oauth-redirect-uri https://<your-gateway-address>/config/ara_oauth_callback

akeyless ai-connector add \
  --name /demo/services/github/oauth-app \
  --enable-agentic-runtime-authority true
```

### Sign In

The first request through the AI Connector starts the sign-in:

1. The agent sends an action through the AI Connector. The Gateway has no sign-in for the provider yet, so it does not run the action. It returns a sign-in link instead, and the agent shows the link to the user.
2. The user opens the link within 10 minutes, signs in to the provider, and approves the requested access. The browser shows **Authorization complete**.
3. The agent sends the same action again. The Gateway now holds the sign-in, so it runs the action on the remote MCP server and returns the result.

Later actions run without another sign-in.

If the browser shows **Authorization failed**, the link expired, was already used, or the user cancelled. The agent sends the action again to get a new link.

### Example

The first call and the call after the sign-in are identical:

```json
{
  "tool": "service-execute",
  "arguments": {
    "secret-name": "/demo/services/github/oauth-app",
    "payload": "{\"action\":\"list-repositories\"}",
    "agent-id": "ai-assistant-01"
  }
}
```

## Related AI Guides

* [Agentic Runtime Authority](https://docs.akeyless.io/docs/agentic-runtime-authority)
* [Quick Setup](https://docs.akeyless.io/docs/ara-quick-setup)
* [Access and Rules](https://docs.akeyless.io/docs/ara-access-and-rules)
* [Akeyless AI Insights](https://docs.akeyless.io/docs/akeyless-ai-insight)
* [MCP Server](https://docs.akeyless.io/docs/mcp)
