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
[Agentic Runtime Authority](https://docs.akeyless.io/docs/agentic-runtime-authority) (ARA) uses separate role-based access control (RBAC) controls for runtime execution and dashboard visibility.

To define what an agent can do after it has access, see [Access and Rules](https://docs.akeyless.io/docs/ara-access-and-rules).

## Grant Runtime Execution Access

Use the role-rule workflow for a role that executes Agentic Runtime Authority operations on a path.

### Grant Access With The CLI

To add the **Allow Access** capability to a role with the CLI, run the following command:

```shell
akeyless set-role-rule \
  --role-name <role-name> \
  --path <secret-path> \
  --rule-type ara-rule \
  --capability allow_access
```

Where:

* `role-name`: The name of the role to update.
* `path`: The path of the ARA-enabled secret, or a path pattern that covers several secrets.
* `rule-type`: The rule type. Use `ara-rule` for Agentic Runtime Authority.
* `capability`: The capability to grant. Use `allow_access` for runtime execution.

### Grant Access In The Console

1. Open the access role that should run Agentic Runtime Authority queries.
2. Add a role rule with the type **Agentic Runtime Authority**.
3. Set the path to the relevant Agentic Runtime Authority (ARA)-enabled secret path.
4. Select the **Allow Access** capability.
5. Save the role.

Use the administrative rule separately for reporting visibility.

## Control Dashboard Visibility

Use the `ara-reports-access` administrative rule on a role to control access to the Agentic Runtime Authority dashboard.

Supported values are:

* `none` - No dashboard access.
* `scoped` - Shows sessions that match the role scope.
* `all` - Shows all sessions in the account.

This rule controls dashboard visibility. Runtime execution also depends on the relevant Agentic Runtime Authority role rule and underlying secret permissions.

### Set Visibility With The CLI

For command syntax, see [CLI Reference - Access Roles](https://docs.akeyless.io/docs/cli-reference-access-roles). Use the create role command when creating a new role:

```shell
akeyless create-role \
  --name <role-name> \
  --ara-reports-access <none|scoped|all>
```

Use the update role command when modifying an existing role:

```shell
akeyless update-role \
  --name <role-name> \
  --ara-reports-access <none|scoped|all>
```

### Set Visibility In The Console

Use the Console to configure dashboard visibility on a role without using the CLI:

1. Open the relevant access role in the Akeyless Console.
2. Open the administrative rules section.
3. Locate **Agentic Runtime Authority**.
4. Set the reporting scope to `None`, `Scoped`, or `All`.
5. Save the role.

## Associate The Role With An Authentication Method

A role applies to an agent or a user through an authentication method. To associate the role, run the following command:

```shell
akeyless assoc-role-am \
  --role-name <role-name> \
  --am-name <auth-method-name>
```

Where:

* `role-name`: The name of the role.
* `am-name`: The name of the authentication method that the agent or the user authenticates with.

The Akeyless MCP server uses the CLI profile, or the authentication flags, that are set on the [mcp-runtime-authority command](https://docs.akeyless.io/docs/cli-reference#mcp-runtime-authority).

## Example: Security Administrator

Use this example to grant dashboard visibility for compliance and investigations.

1. Create a role with scoped ARA reporting visibility.

    ```shell
    akeyless create-role \
      --name <role-name> \
      --ara-reports-access scoped
    ```

    If the role already exists, update it instead:

    ```shell
    akeyless update-role \
      --name <role-name> \
      --ara-reports-access scoped
    ```

2. Assign this role to the users or auth methods that should view ARA reports.

    ```shell
    akeyless assoc-role-am \
      --role-name <role-name> \
      --am-name <auth-method-name>
    ```

3. After a runtime query is executed, open the Agentic Runtime Authority reporting view in the Console and verify that session records are visible.

### What's Next

* [Access and Rules](https://docs.akeyless.io/docs/ara-access-and-rules)
* [Sessions and Reporting](https://docs.akeyless.io/docs/ara-sessions-and-reporting)