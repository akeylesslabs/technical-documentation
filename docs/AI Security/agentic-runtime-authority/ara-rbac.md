---
title: ARA RBAC model
excerpt: >-
  Control which identities can use an AI Connector and view Agentic Runtime
  Authority sessions.
deprecated: false
hidden: false
metadata:
  title: Agentic Runtime Authority RBAC
  description: >-
    Grant runtime execution access with the Allow Access role rule, and control
    Agentic Runtime Authority dashboard visibility with ara-reports-access.
  robots: index
---
[Role-based access control (RBAC)](https://docs.akeyless.io/docs/rbac) grants permissions through Access Roles. An Access Role holds rules on paths and applies to every client that authenticates with an Authentication Method that is associated with the role.&#x20;

In Agentic Runtime Authority (ARA), RBAC controls which identities can use an [AI Connector](https://docs.akeyless.io/docs/ai-connectors). To grant access, add an **Agentic Runtime Authority** rule with the **Allow Access** capability to a role, on the path of the secret behind the AI Connector. Every identity that authenticates with an [Authentication Method](https://docs.akeyless.io/docs/access-and-authentication-methods) associated with the role can then use the AI Connector. The rule applies only to secrets that are already added as AI Connectors.<br />To define what an agent can do after it has access, see [Access and Rules](https://docs.akeyless.io/docs/ara-access-and-rules).

RBAC also controls what each identity sees:

| Permission                                                                     | Rule type                      | What it shows                                                                             |
| ------------------------------------------------------------------------------ | ------------------------------ | ----------------------------------------------------------------------------------------- |
| **Allow Access**                                                               | Agentic Runtime Authority rule | The secret in the agent's `list-secrets` results. The agent can also use the AI Connector |
| Any item permission: **List**, **Read**, **Create**, **Update**, or **Delete** | Item rule                      | The AI Connector on the **AI Connectors** page                                            |
| **List** or **Read**                                                           | Item rule                      | The details of the AI Connector                                                           |
| **Deny**                                                                       | Item rule                      | Nothing. **Deny** hides the AI Connector, even when another rule grants a permission      |

<br />The **Agentic Runtime Authority** administrative rule supports these values:<br />

| Permission | What it shows                                                                                                                                       |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **None**   | No sessions on the **Sessions** page                                                                                                                |
| **Scoped** | The sessions of the secrets under the paths that the roles cover through item rules, Secure Remote Access rules, or Agentic Runtime Authority rules |
| **All**    | Every session in the account                                                                                                                        |

Account administrators see every session. The **Agentic Runtime Authority** menu appears to every user in an account that has Agentic Runtime Authority. What each page shows depends on the user's roles.

### Grant Access With The CLI

To grant the **Allow Access** capability with the CLI, run the following command:

```shell
akeyless set-role-rule \
  --role-name <role-name> \
  --path <secret-path> \
  --rule-type ara-rule \
  --capability allow_access
```

Where:

* `role-name`: The name of the role.
* `path`: The path of the secret behind the AI Connector, or a path pattern, such as `/apps/analytics/*`, that covers several secrets.
* `rule-type`: The rule type. Use `ara-rule`.
* `capability`: The capability to grant. Use `allow_access`.

### Grant Access In The Console

1. Open the Access Role that is associated with the agent's Authentication Method.
2. Add a rule with the **Agentic Runtime Authority** type.
3. Set the path to the path of the secret behind the AI Connector.
4. Select the **Allow Access** capability.
5. Save the role.

## Control Session Visibility

The **Agentic Runtime Authority** administrative rule on a role controls which sessions appear on the **Agentic Runtime Authority** > **Sessions** page:

* **None**: Shows no sessions.
* **Scoped**: Shows the sessions of the secrets under the paths that the user's roles cover through item rules, Secure Remote Access rules, or Agentic Runtime Authority rules. These include the sessions of every agent that used those secrets.
* **All**: Shows every session in the account.

Account administrators see every session. Session visibility and AI Connector access are separate: **Allow Access** alone shows no sessions, and session visibility doesn't grant access to an AI Connector.

### Set Visibility With The CLI

To set session visibility on a new role, run the following command:

```shell
akeyless create-role \
  --name <role-name> \
  --ara-reports-access <none|scoped|all>
```

To set session visibility on an existing role, run the following command:

```shell
akeyless update-role \
  --name <role-name> \
  --ara-reports-access <none|scoped|all>
```

Where:

* `name`: The name of the role.
* `ara-reports-access`: The sessions that the role can view: `none`, `scoped`, or `all`.

For more information, see [CLI Reference - Access Roles](https://docs.akeyless.io/docs/cli-reference-access-roles).

### Set Visibility In The Console

1. Open the Access Role.
2. Go to **Administrative Rules**.
3. Set **Agentic Runtime Authority** to **None**, **Scoped**, or **All**.
4. Save the role.

## Associate The Role With An Authentication Method

A role applies to an agent or a user through an Authentication Method. To associate the role, run the following command:

```shell
akeyless assoc-role-am \
  --role-name <role-name> \
  --am-name <auth-method-name>
```

Where:

* `role-name`: The name of the role.
* `am-name`: The name of the Authentication Method that the agent or the user authenticates with.

The Akeyless MCP server authenticates with the CLI profile, or the authentication flags, that are set on the [mcp-runtime-authority command](https://docs.akeyless.io/docs/cli-reference#mcp-runtime-authority).

### What's Next

* [Access and Rules](https://docs.akeyless.io/docs/ara-access-and-rules)
* [Sessions and Reporting](https://docs.akeyless.io/docs/ara-sessions-and-reporting)