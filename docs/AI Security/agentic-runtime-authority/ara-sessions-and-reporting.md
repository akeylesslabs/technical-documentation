---
title: Sessions and Reporting
excerpt: >-
  Monitor and audit AI agent activity with Agentic Runtime Authority sessions.
deprecated: false
hidden: false
metadata:
  title: Agentic Runtime Authority Sessions and Reporting
  description: >-
    Review Agentic Runtime Authority sessions in the Akeyless Console, understand
    session statuses, and grant access to reporting data.
  robots: index
---
Each session and resource query is logged by the runtime services of [Agentic Runtime Authority](https://docs.akeyless.io/docs/agentic-runtime-authority) (ARA). Use sessions to monitor agent activity and to support audit workflows.

## Session Records

Each runtime session is traceable for monitoring and audit workflows:

* **Session recording**: Each runtime request is recorded as an ARA session with execution metadata (for example secret path, target type, agent or Model Context Protocol (MCP) identifiers, status, and payload).
* **Access scope**: Runtime behavior is scoped by role rules and secret permissions.
* **Monitoring and audit**: Use the `ara-reports-access` administrative rule to grant access to Agentic Runtime Authority reporting data for compliance and investigation workflows.

## Monitoring Access

Use the `ara-reports-access` administrative rule to grant access to Agentic Runtime Authority reporting data. The rule accepts `none`, `scoped`, or `all`. For role setup details, see [Control Dashboard Visibility](https://docs.akeyless.io/docs/ara-rbac#control-dashboard-visibility).

## View Sessions In The Console

1. Log in to the Akeyless Console, and go to **Agentic Runtime Authority** > **Sessions**.
2. Review the summary for the last seven days: **Session Count**, **Agent Count**, **Blocked Requests**, and **Total Actions**.
3. Select a session to view its requests in order, each with its status.

When [AI Quorum](https://docs.akeyless.io/docs/ara-access-and-rules#ai-quorum) evaluates a request, the session details also show the vote of each model.

## Session Statuses

Each request in a session has one of these statuses:

| Status | Meaning |
| --- | --- |
| Approved | The request passed the checks, and the Gateway ran it. |
| Blocked | The request did not run. An input rule denied it, the role has no **Allow Access** capability on the secret, or the secret is not an AI Connector. |
| Overruled | The request did not run. AI Quorum evaluated it, and the models disagreed. |
| Failed | The request did not complete because of an error, for example an unreachable target. |

## Example: Security Analyst

Use this example to run an auditable read-only query through Gateway runtime authority.

1. Run a read-only query against an ARA-enabled secret.
2. Confirm the request succeeds and returns expected rows.
3. Verify the session in ARA reporting.

To run the query, use the following command:

```shell
akeyless runtime-authority \
  --name /demo/apps/analytics/postgres-ro \
  --payload 'SELECT count(*) FROM customers;' \
  --agent-id ai-assistant-01 \
  -u https://<gateway-url>:8000 \
  --profile <profile-name>
```

Expected output (example; response fields vary by target type and query):

```json
{
  "target_type": "postgres",
  "results": [
    {
      "count": 42
    }
  ]
}
```

### What's Next

* [RBAC](https://docs.akeyless.io/docs/ara-rbac)
* [Access and Rules](https://docs.akeyless.io/docs/ara-access-and-rules)
