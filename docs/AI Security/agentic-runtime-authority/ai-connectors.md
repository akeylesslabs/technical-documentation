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
An **AI Connector** is an Akeyless item that an AI agent can use to reach a resource without ever seeing its credentials (Secretless AI). The item can be a static secret, a rotated or dynamic secret, or an SSH Certificate Issuer. When an agent connects to the Akeyless Agentic Runtime Authority MCP server, it lists the AI Connectors available to it and uses one to act on a resource, such as a database, a cloud account, a Kubernetes cluster, a host, or a remote MCP server. Turn on [Agentic Runtime Authority](https://docs.akeyless.io/docs/agentic-runtime-authority) (ARA) on a connector to also check each action against input and output rules and, optionally, AI Quorum. The **AI Connectors** page, under **Agentic Runtime Authority** next to **Sessions**, is where you list, create, and edit these connectors.

## AI Connectors List

The AI Connectors page lists the account's AI Connectors, with search to filter by name. When no AI Connectors exist yet, the page shows an empty state with an option to add one.

Use **Add** to open the create wizard, or select an existing row to open its details drawer.

## Create An AI Connector

The create wizard has three steps:

1. **Select Type** - Choose **Remote MCP** or **Local MCP & Connectors**.
2. **Basic Configuration** - Fields depend on the type chosen in step 1.
3. **Agentic Runtime Authority** - Turn on Agentic Runtime Authority, then configure rules and AI Quorum.

### Step 1: Select Type

* **Remote MCP** creates a brand-new static secret that holds the authentication configuration for a remote MCP server, in one flow that also turns the new secret into an AI Connector.
* **Local MCP & Connectors** attaches Agentic Runtime Authority to an **existing** dynamic or rotated secret. Static secrets never appear in this picker; use Remote MCP to create one instead.

### Step 2: Basic Configuration

**For Remote MCP**, this step collects the fields of the new static secret:

* **Name** - the AI Connector's name is the secret's name; there is no separate display name.
* **Location** - the path the secret is saved under.
* **Description**
* **Tags**
* **Delete Protection**
* **Type** - one of:
    * **Bearer Token**
    * **OAuth 2.1 Client Credentials**
    * **OAuth 2.1 Authorization Code**
* **Protection Key** - the encryption key used for the secret value; the account default is used when none is chosen.
* **Value** - the fields required by the selected type (for example the bearer token, or the OAuth client ID, client secret, token URL, scopes, and redirect URI).

**For Local MCP & Connectors**, this step is a picker of existing secrets. Only dynamic and rotated secrets of a type Agentic Runtime Authority supports are listed:

| Category | Supported types |
| --- | --- |
| Local MCP (cloud and platform) | AWS (dynamic, rotated), Google Cloud (dynamic, rotated), Azure (rotated), Kubernetes, EKS, and GKE (dynamic), GitHub (dynamic) |
| Direct connector - databases (dynamic, rotated) | MySQL, PostgreSQL, SQL Server, Oracle, Snowflake, SAP HANA, Redshift, MongoDB, Redis, Cassandra |
| Direct connector - hosts | SSH (rotated), Windows and LDAP (dynamic, rotated), RDP (dynamic), a linked target (rotated), plus dynamic secrets on a linked target |

The secret that is selected here grants the agent its access to the resource. See [Access By Secret Type](https://docs.akeyless.io/docs/ara-access-and-rules#access-by-secret-type).

### Step 3: Agentic Runtime Authority

Agentic Runtime Authority is required to finish the wizard:

* Turn on **Enable Agentic Runtime Authority**. Rules and AI Quorum are unavailable, and **Finish** stays disabled, until this toggle is on.
* Configure **Input Rules** and **Output Rules** to control what the agent can send and receive.
* Configure **AI Quorum** to validate each action against multiple LLMs instead of one. See [AI Quorum](https://docs.akeyless.io/docs/ara-access-and-rules#ai-quorum).
* Select **Finish** to save the AI Connector.

## View And Edit An AI Connector

Selecting an AI Connector from the list opens a details drawer with two tabs:

* **General** - the Basic Configuration fields from the create wizard.
* **Agentic Runtime Authority** - the input rules, output rules, and AI Quorum setting.

Saving changes from either tab updates the underlying secret.

## Delete An AI Connector

Deleting an AI Connector from the list clears only its AI Connector object. It does not delete the secret, and it does not clear the secret's stored Agentic Runtime Authority rules or AI Quorum setting, those values stay on the secret in case it is added back as an AI Connector later. Because the Gateway refuses every Agentic Runtime Authority call on a secret that is not currently marked as an AI Connector, removing it stops agents from reaching it through Agentic Runtime Authority even though the stored rules are not cleared.

## CLI And API Parity

Every AI Connectors page action maps to an existing CLI command, which is also available through the API and SDKs:

| Console action | CLI |
| --- | --- |
| List | `ai-connector list` (or `list-items --ai-connector-only`) |
| View | `describe-item` |
| Create a Remote MCP connector | `create-mcp-secret bearer-token`, `create-mcp-secret oauth-client-credentials`, or `create-mcp-secret oauth-authorization-code` |
| Add an existing secret as a connector | `ai-connector add --name <name>` |
| Edit Agentic Runtime Authority settings | `ai-connector add --name <name>` with `--enable-agentic-runtime-authority`, `--ara-enabled`, `--enable-ai-quorum`, `--input-rule`, and `--output-rule` |
| Remove | `ai-connector remove --name <name>` |

For Remote MCP secret fields and update syntax, see `create-mcp-secret` and `update-mcp-secret` in the [CLI Reference](https://docs.akeyless.io/docs/cli-reference). For Agentic Runtime Authority rule and AI Quorum syntax, see [Configure Rules With The CLI](https://docs.akeyless.io/docs/ara-access-and-rules#configure-rules-with-the-cli).

## Secret Structure Requirements

Agentic Runtime Authority (ARA) runs against existing Akeyless secrets. The required structure depends on the target type, but these baseline requirements apply in all cases:

* The secret path is stable and scoped by RBAC so the calling role can access only the intended path.
* The secret type is supported for ARA runtime execution (dynamic, rotated, or static).
* ARA is enabled on the secret in the Console.
* Input and output rules are configured when runtime guardrails are needed.

For OAuth 2.1-backed service workflows, use a static secret that includes the service's OAuth client configuration. At minimum, keep the following values available in the secret definition and service setup:

* Client identity values (for example, client ID and client secret).
* Authorization and token endpoints for the target service.
* Redirect URI values that match the OAuth app registration.
* Required scopes for the operations the agent must run.

### Create A Static MCP Secret

To use a static secret as an MCP target, create it with the `create-mcp-secret` command for the MCP server's authentication type:

* [Bearer token](https://docs.akeyless.io/docs/cli-reference-static-secrets#create-mcp-secret-bearer-token)
* [OAuth 2.0 Authorization Code](https://docs.akeyless.io/docs/cli-reference-static-secrets#create-mcp-secret-oauth-authorization-code)
* [OAuth 2.0 Client Credentials](https://docs.akeyless.io/docs/cli-reference-static-secrets#create-mcp-secret-oauth-client-credentials)

### Static MCP Secret JSON Fields

When a static secret is used as an MCP target for `service-execute`, the secret value must be JSON with MCP connection and auth settings.

| Field | Type | Required | Notes |
| --- | --- | --- | --- |
| `mcp_url` | string | yes | MCP server URL. |
| `mcp_type` | string | no | Short vendor label (for example, `hubspot`). Auto-derived from `mcp_url` host when omitted. |
| `auth_type` | string | no | Use `header`, `oauth_client_credentials`, or `oauth_authorization_code`. If omitted, the runtime treats the MCP server as unauthenticated. |
| `header_name` | string | only `header` | Use `Authorization` for bearer auth headers. |
| `header_value` | string | only `header` | For example, `Bearer <api-key>`. |
| `oauth_client_id` | string | both OAuth modes | Required for `oauth_client_credentials` and `oauth_authorization_code`. |
| `oauth_client_secret` | string | only `oauth_client_credentials` | Client secret for machine-to-machine token exchange. |
| `oauth_token_url` | string | no | Token endpoint. Auto-discovered from MCP metadata when omitted. |
| `oauth_scopes` | \[]string | no | Optional scopes list. |
| `oauth_redirect_uri` | string | no | Required for hosted IdP flows. Local CLI defaults typically use localhost. |
| `oauth_refresh_token` | string | no | Persisted by runtime after first auth-code exchange; usually not set manually. |

The following examples show the secret value for each `auth_type`.

`header` (static bearer token):

```json
{
  "mcp_url": "https://mcp.postman.com/minimal",
  "auth_type": "header",
  "header_name": "Authorization",
  "header_value": "Bearer <api-key>"
}
```

`oauth_client_credentials` (machine-to-machine):

```json
{
  "mcp_url": "https://mcp.example.com/sse",
  "auth_type": "oauth_client_credentials",
  "oauth_client_id": "client-id",
  "oauth_client_secret": "client-secret",
  "oauth_token_url": "https://auth.example.com/oauth/token",
  "oauth_scopes": ["read", "write"]
}
```

`oauth_authorization_code` (browser user flow):

```json
{
  "mcp_url": "https://mcp.linear.app/sse",
  "auth_type": "oauth_authorization_code",
  "oauth_client_id": "client-id",
  "oauth_redirect_uri": "https://your-tenant.akeyless.io/oauth/callback",
  "oauth_scopes": ["read"]
}
```

## OAuth 2.1 Workflow For `service-execute`

When `service-execute` targets an OAuth-backed service, use this runtime sequence:

1. The agent calls `service-execute` with `secret-name`, `payload`, and `agent-id`.
2. The runtime returns an authorization URL when user consent is required.
3. The user signs in and approves access in the provider consent page.
4. The provider redirects back with an authorization code and state value.
5. The agent calls `service-execute` again with `auth-code` and `state` (plus the original request context) to complete the flow.
6. The action is executed and returned through the ARA runtime path.

Treat `state` as a required anti-forgery value and preserve it exactly between the initial and follow-up calls.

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

## Related AI Guides

* [Agentic Runtime Authority](https://docs.akeyless.io/docs/agentic-runtime-authority)
* [Quick Setup](https://docs.akeyless.io/docs/ara-quick-setup)
* [Access and Rules](https://docs.akeyless.io/docs/ara-access-and-rules)
* [Akeyless AI Insights](https://docs.akeyless.io/docs/akeyless-ai-insight)
* [MCP Server](https://docs.akeyless.io/docs/mcp)
