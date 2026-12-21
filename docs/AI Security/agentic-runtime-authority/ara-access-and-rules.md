---
title: Access and Rules
excerpt: >-
  Define what an AI agent can do through an AI Connector with the secret, input
  rules, output rules, and AI Quorum.
deprecated: false
hidden: false
metadata:
  title: Agentic Runtime Authority Access and Rules
  description: >-
    Understand how the secret behind an AI Connector grants agent access, and
    configure Agentic Runtime Authority input rules, output rules, and AI
    Quorum.
  robots: index
---
An AI Connector defines what an AI agent can do on a protected resource. This definition is built on three layers. An action runs only when all three layers allow it, and each layer can only narrow what the layer before it allows:

1. **Access (RBAC)**: Controls which AI Connectors the agent can use. The agent authenticates to Akeyless with its own Authentication Method, and an Access Role on that Authentication Method lists the AI Connectors that the agent can use. A request to any other AI Connector is refused. For more information, see [RBAC](https://docs.akeyless.io/docs/ara-rbac).
2. **Identity**: Controls what the agent can do on the resource. The secret behind the AI Connector authenticates to the resource as an identity, such as a temporary user, a managed account, a short-lived SSH certificate, or an MCP token. The resource enforces the permissions of that identity, and the agent never receives the credential. For more information, see [Access By Secret Type](https://docs.akeyless.io/docs/ara-access-and-rules#access-by-secret-type).
3. **Rules**: Control which actions and returned data are allowed. Input rules check each action before it runs, and output rules mask or remove data in the result before the agent receives it. AI Quorum can add more models to each check. For more information, see [Input And Output Rules](https://docs.akeyless.io/docs/ara-access-and-rules#input-and-output-rules).

A built-in safety check also runs on every request, even when an AI Connector has no rules.

## Access By Secret Type

The secret type decides which access the agent receives:

| Secret type | Access the agent receives |
| --- | --- |
| Dynamic Secret | A temporary credential that is created for the agent, with the permissions that are defined on the Dynamic Secret |
| Rotated Secret | The existing account that the Rotated Secret manages, with the permissions that the account already holds |
| Static Secret for a remote Model Context Protocol (MCP) server | The actions that the MCP server allows for the stored token or OAuth scopes |
| SSH Certificate Issuer | A short-lived signed certificate for the allowed users of the issuer, on its allowed hosts |

To define the permissions of a secret, see [Dynamic Secrets](https://docs.akeyless.io/docs/how-to-create-dynamic-secret) and [Rotated Secrets](https://docs.akeyless.io/docs/rotated-secrets). For the supported types, see [AI Connectors](https://docs.akeyless.io/docs/ai-connectors).

### Restrict Hosts For Remote Commands

An SSH Certificate Issuer or an LDAP secret can list the hosts that an agent may reach. Which hosts the agent can reach depends on which host lists are set on the secret:

* **Allowed hosts are set**: The agent can reach only the allowed hosts. The allowed hosts completely replace the Secure Remote Access hosts of the secret.
* **Only Secure Remote Access hosts are set**: The agent can reach the Secure Remote Access hosts of the secret.
* **Neither list is set**: Every host is refused.

To set the allowed hosts with the CLI, run the following command:

```shell
akeyless ai-connector add \
  --name <connector-name> \
  --ara-allowed-host <host>:<port>
```

Where:

* `name`: The full path of the AI Connector.
* `ara-allowed-host`: A host that an agent may reach through this AI Connector, in `host` or `host:port` format. Repeat the flag for more than one host. To use the hosts of a linked target instead, use `--ara-allowed-target`.

## Input And Output Rules

Agentic Runtime Authority supports input rules and output rules on the secret behind an AI Connector. Use these rules to limit unsafe actions and reduce accidental exposure of sensitive data.

* **Input rules**: Control what the agent can send, such as queries, prompts, and commands. When an action breaks an input rule, it's blocked before it reaches the resource.
* **Output rules**: Control what data is returned to the agent. An output rule can replace a value with `***`, remove a column, or drop rows from the result. An output rule rejects the whole result only when its text says to reject, block, deny, or not return the result.

Rules are enforced only while **Enable Agentic Runtime Authority** is turned on. When it's turned off, the rules stay saved but aren't enforced, and the AI Connector works as [Secretless AI](https://docs.akeyless.io/docs/agentic-runtime-authority). Either way, the built-in safety check runs on every request.

### Configure Rules In The Console

Use the Console to turn on Agentic Runtime Authority and to manage rules on a secret:

1. Open the Secret that the AI agent will use.
2. Open the **Agentic Runtime Authority** step or details tab.
3. Turn on **Enable Agentic Runtime Authority**.
4. Review the **Input Rules** table. Add an **Input Rule** to block disallowed prompts.
5. Review the **Output Rules** table. Add an **Output Rule** to block disallowed response content.
6. Add, edit, or delete rules as needed.
7. Save the Dynamic Secret.

The same settings are available on the **Agentic Runtime Authority** tab of an AI Connector. See [AI Connectors](https://docs.akeyless.io/docs/ai-connectors#view-and-edit-an-ai-connector).

For new Dynamic Secrets, the current Console implementation can pre-populate default input rules for these producer types:

* MySQL
* PostgreSQL
* Redshift
* MSSQL
* Oracle
* Snowflake
* HanaDB
* Cassandra
* Redis
* MongoDB

These defaults are producer-specific. For example, SQL producers receive read-only and no-multi-statement input rules by default.

### Configure Rules With The CLI

The `ai-connector add` command accepts repeated `--input-rule` and `--output-rule` flags in `name=...,rule=...` format. To set rules on an AI Connector, run the following command:

```shell
akeyless ai-connector add \
  --name /demo/apps/analytics/postgres-ro \
  --enable-agentic-runtime-authority true \
  --input-rule "name=read-only-sql,rule=Only allow read-only SQL statements: SELECT, SHOW, DESCRIBE, DESC, EXPLAIN, WITH. Reject any DML or DDL statements such as INSERT, UPDATE, DELETE, DROP, ALTER, CREATE, TRUNCATE, GRANT, REVOKE." \
  --output-rule "name=mask-email,rule=Mask email addresses in the returned results."
```

Where:

* `name`: The full path of the AI Connector.
* `enable-agentic-runtime-authority`: Turns rule enforcement on or off for this AI Connector, `true` or `false`.
* `input-rule`: An input rule. Repeat the flag for more than one rule.
* `output-rule`: An output rule. Repeat the flag for more than one rule.

Example input and output rule values:

```text
name=read-only-sql,rule=Only allow read-only SQL statements: SELECT, SHOW, DESCRIBE, DESC, EXPLAIN, WITH. Reject any DML or DDL statements such as INSERT, UPDATE, DELETE, DROP, ALTER, CREATE, TRUNCATE, GRANT, REVOKE.
name=mask-email,rule=Mask email addresses in the returned results.
```

The current CLI parser requires both `name` and `rule` for each repeated flag.

## Rule Examples

Use this example, for a Platform Engineer, to set baseline runtime guardrails on a Dynamic Secret using input and output rules.

1. Define producer-appropriate input rules.
2. Apply the rules to the AI Connector.
3. Save and test a safe query to confirm rule behavior.

The following rules are examples for two producer types:

```text PostgreSQL
name=read-only-sql,rule=Only allow read-only SQL statements: SELECT, SHOW, DESCRIBE, DESC, EXPLAIN, WITH. Reject any DML or DDL statements such as INSERT, UPDATE, DELETE, DROP, ALTER, CREATE, TRUNCATE, GRANT, REVOKE.
```
```text Redis
name=denied-commands,rule=Deny the following Redis commands: KEYS, FLUSHALL, FLUSHDB, DEBUG, SHUTDOWN, BGSAVE, BGREWRITEAOF, SLAVEOF, REPLICAOF, CLUSTER, MIGRATE, MONITOR, SUBSCRIBE, PSUBSCRIBE, EVAL, EVALSHA, EVALRO, EVALSHA_RO, SCRIPT. Also deny CONFIG subcommands SET, REWRITE, and RESETSTAT.
```

To apply the PostgreSQL example, use the command in [Configure Rules With The CLI](https://docs.akeyless.io/docs/ara-access-and-rules#configure-rules-with-the-cli).

## AI Quorum

By default, Agentic Runtime Authority validates each agent action against a single LLM.

AI Quorum validates each action against multiple LLMs configured on the Gateway under [AI Insights](https://docs.akeyless.io/docs/akeyless-ai-insight), rather than relying on a single model. If any one of the models determines that the action violates policy, the Gateway blocks the action. The system always defaults to the most restrictive verdict.

The Gateway also cancels all pending model requests and records them with a `skipped` vote. This saves tokens and returns the result faster.

To implement AI Quorum, run the following commands:

1. Enable at the account level

    ```shell
    akeyless update-account-settings --enable-ai-quorum true
    ```

2. Enable at the item level

    ```shell
    akeyless update-item --name <item-name> --enable-ai-quorum true
    ```

AI Quorum is also available in the Console, in the **Agentic Runtime Authority** step of an AI Connector. See [AI Connectors](https://docs.akeyless.io/docs/ai-connectors#step-3-agentic-runtime-authority).

### What's Next

* [RBAC](https://docs.akeyless.io/docs/ara-rbac)
* [Sessions and Reporting](https://docs.akeyless.io/docs/ara-sessions-and-reporting)