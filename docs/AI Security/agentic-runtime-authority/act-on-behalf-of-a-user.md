---
title: 'Act On Behalf Of A User '
excerpt: Gateway Versions Below 5.8.0
deprecated: false
hidden: true
metadata:
  robots: index
---
An AI Connector of type **OAuth 2.1 - Authorization Code** lets the agent act on the remote MCP server with a user's sign-in. The user signs in to the provider once and approves the access that the AI Connector requests. The Gateway exchanges that approval for tokens, keeps them, and renews them automatically. The agent never sees the user's password or tokens.

On Gateway versions below 5.8.0, the Gateway cannot receive the provider's redirect. The user copies an authorization code from the browser instead, and the agent passes it to the Gateway.

<Callout icon="ℹ️" theme="info">
  ### Note

  On Gateway version 5.8.0 or later, the Gateway completes the sign-in by itself. See [AI Connectors: Act On Behalf Of A User](https://docs.akeyless.io/docs/ai-connectors#act-on-behalf-of-a-user).
</Callout>

### Prerequisites

* An OAuth app on the provider's side, with its Client ID and, if the provider issues one, its Client Secret.
* A Redirect URI that is registered in the provider's OAuth app. The page behind it does not need to load. The Gateway never receives this redirect, and the user only needs the address that the browser lands on.

### Create The AI Connector

1. In the Console, go to **Agentic Runtime Authority** > **AI Connectors** and create a new AI Connector. The **Create AI Connector** wizard opens.

2. In **Select Type**, choose **Custom AI Connector**.

3. In **Basic Configuration**, enter a name, select the authentication type **OAuth 2.1 - Authorization Code**, and fill in the fields:

   | Field             | Required | What to enter                                                                                                                                   |
   | ----------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
   | **URL**           | Yes      | The URL of the remote MCP server.                                                                                                               |
   | **Client ID**     | Yes      | The Client ID of the provider's OAuth app.                                                                                                      |
   | **Client Secret** | No       | The Client Secret of the provider's OAuth app, if it has one.                                                                                   |
   | **Token URL**     | No       | The provider's token endpoint. When empty, the Gateway discovers it from the MCP server.                                                        |
   | **Scopes**        | No       | The access the AI Connector requests, separated by spaces, for example `read write`.                                                            |
   | **Redirect URI**  | Yes      | The Redirect URI that is registered in the provider's OAuth app, for example `https://example.com/callback`. The two values must match exactly. |
   | **Refresh Token** | No       | Leave empty. The Gateway fills it in after the first sign-in.                                                                                   |

   Do not leave **Redirect URI** empty. When it is empty, the Gateway uses `http://localhost:0/oauth/callback`, which works only if the provider accepts that value.

4. In **Agentic Runtime Authority**, turn on **Enable Agentic Runtime Authority**, add input and output rules as needed, and finish the wizard.

To create the same AI Connector from the CLI:

```shell
akeyless create-mcp-secret oauth-authorization-code \
  --name /demo/services/github/oauth-app \
  --url <mcp-server-url> \
  --oauth-client-id <client-id> \
  --oauth-client-secret <client-secret> \
  --oauth-scopes <scopes> \
  --oauth-redirect-uri https://example.com/callback

akeyless ai-connector add \
  --name /demo/services/github/oauth-app \
  --enable-agentic-runtime-authority true
```

### Sign In

The first request through the AI Connector starts the sign-in:

1. The agent sends an action through the AI Connector. The Gateway has no sign-in for the provider yet, so it does not run the action. It returns a sign-in link and a `state` value instead, and the agent shows the link to the user.

2. The user opens the link within 10 minutes, signs in to the provider, and approves the requested access. The provider sends the browser to the Redirect URI, with two values in the address bar:

   ```text
   https://example.com/callback?code=<oauth-authorization-code>&state=<oauth-state>
   ```

3. The user copies the `code` and `state` values, or the full address, and gives them to the agent.

4. The agent sends the same action again with `auth-code` and `state`. The Gateway exchanges the code for tokens, runs the action on the remote MCP server, and returns the result.

Later actions need no `auth-code` or `state`. The Gateway keeps the sign-in and renews it automatically.

The code works once, and the `state` value must be passed exactly as returned. If the sign-in expired or the values were already used, the agent sends the action again without `auth-code` and `state` to get a new link.

The code alone cannot be exchanged for tokens, because the Gateway holds the PKCE verifier for the sign-in.

### Example

Initial call:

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

Follow-up call, after the user approves:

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