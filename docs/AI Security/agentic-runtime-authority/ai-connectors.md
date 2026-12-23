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

# !!!!change to new flow!!!!

An AI Connector of type **OAuth 2.1 - Authorization Code** lets the agent act on the remote MCP server on behalf of a user. The user signs in to the provider once and approves the access that the AI Connector requests. From then on, the agent works with that user's identity: the provider applies the user's permissions, limited to the approved scopes, and records every action under the user's account. The agent never sees the user's password or tokens; the Gateway holds them.

The first request through the AI Connector starts the sign-in:

1. The agent sends an action through the AI Connector. The Gateway has no sign-in for the provider yet, so it does not run the action. It returns a sign-in link instead, and the agent shows the link to the user.
2. The user opens the link within 10 minutes, signs in to the provider, and approves the requested access. The browser shows **Authorization complete**.
3. The agent sends the same action again. The Gateway now holds the user's sign-in, so it runs the action on the remote MCP server and returns the result.

The agent never receives the user's sign-in. The Gateway keeps it and renews it automatically, so later actions run without another sign-in.

### Example: Application Developer

Use this example to request a service action through MCP and then complete OAuth when consent is required.

1. Start the MCP runtime authority server.
2. Send the initial `service-execute` request without `auth-code` and `state`.
3. Open the returned authorization URL and approve consent.
4. Send a follow-up `service-execute` request with `auth-code` and `state`.

Start MCP runtime authority:

```shell
akeyless mcp-runtime-authority \
  --gateway-url https://<gateway-url>:8000 \
  --profile <profile-name>
```

Send a prompt such as the following to the agent:

```text
Use service-execute on /demo/services/github/oauth-app to list open pull requests in akeylesslabs/technical-documentation.
```

Initial MCP tool call (before consent):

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

Follow-up MCP tool call (after consent redirect):

```json
{
  "tool": "service-execute",
  "arguments": {
    "secret-name": "/demo/services/github/oauth-app",
    "payload": "{\"action\":\"list-repositories\"}",
    "agent-id": "ai-assistant-01",
    "auth-code": "<oauth-authorization-code>",
    "state": "<oauth-state-from-initial-response>"
  }
}
```

<br />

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

   > **Note:** The Gateway callback address is available from Gateway version 5.8.0. For Gateway versions below 5.8.0, see [Manual Code Flow](link-to-manual-code-flow) for the value to enter and how to complete the sign-in.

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