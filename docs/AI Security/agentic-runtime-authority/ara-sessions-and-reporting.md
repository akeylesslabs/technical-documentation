---
title: Sessions and Reporting
excerpt: Monitor and audit AI agent activity with Agentic Runtime Authority sessions.
deprecated: false
hidden: false
metadata:
  title: Agentic Runtime Authority Sessions and Reporting
  description: >-
    Review Agentic Runtime Authority sessions in the Akeyless Console,
    understand session statuses, and grant access to reporting data.
  robots: index
---
Each session and resource query is logged by the runtime services of [Agentic Runtime Authority](https://docs.akeyless.io/docs/agentic-runtime-authority) (ARA). Use sessions to monitor agent activity and to support audit workflows.

## Session Records

Each runtime session is traceable for monitoring and audit workflows:

* **Session recording**: Each runtime request is recorded as an ARA session with execution metadata (for example secret path, target type, agent or Model Context Protocol (MCP) identifiers, status, and payload).
* **Access scope**: Runtime behavior is scoped by role rules and secret permissions.
* **Monitoring and audit**: Use the `ara-reports-access` administrative rule to grant access to Agentic Runtime Authority reporting data for compliance and investigation workflows.

## Monitoring Access

Use the `ara-reports-access` administrative rule to grant access to Agentic Runtime Authority reporting data. The rule accepts `none`, `scoped`, or `all`. For role setup details, see [Set Visibility With The CLI](https://docs.akeyless.io/docs/ara-rbac#set-visibility-with-the-cli).

## View Sessions In The Console

1. Log in to the Akeyless Console, and go to **Agentic Runtime Authority** > **Sessions**.
2. Review the summary for the last seven days: **Session Count**, **Agent Count**, **Blocked Requests**, and **Total Actions**.
3. Select a session to view its requests in order, each with its status.

When [AI Quorum](https://docs.akeyless.io/docs/ara-access-and-rules#ai-quorum) evaluates a request, the session details also show the vote of each model.

## Forensic Traceability

Forensic Traceability shows what happened in a session, request by request. To open it, select **Forensic Traceability** in the **Actions** menu of a session.

Each request appears on a timeline as two entries:

* **The request** - The AI Connector, the payload the agent sent, the user's original prompt when the agent passed one, and the time.
* **The outcome** - The status of the request. An approved request shows the action that ran. Any other status shows the reason the request did not run.

For a request that AI Quorum evaluated, the outcome also lists each model with its vote and its reason.

## Session Statuses

Each request in a session has one of these statuses:

| Status    | Meaning                                                                                                                                                                               |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Approved  | The request passed the checks, and the Gateway ran it.                                                                                                                                |
| Blocked   | The request did not run. An input rule denied it, a tool permission blocks the tool, the role has no **Allow Access** capability on the secret, or the secret is not an AI Connector. |
| Overruled | The request did not run. AI Quorum evaluated it, and at least one model allowed it while at least one model denied it.                                                                |
| Failed    | The request did not complete because of an error, for example an unreachable target.                                                                                                  |

### What's Next

* [ARA RBAC model](https://docs.akeyless.io/docs/ara-rbac)
* [Access and Rules](https://docs.akeyless.io/docs/ara-access-and-rules)