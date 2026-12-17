---
title: Agentic Runtime Authority
excerpt: >-
  Configure Agentic Runtime Authority for controlled AI agent access and runtime
  query governance.
deprecated: false
hidden: false
metadata:
  title: Agentic Runtime Authority
  description: >-
    Configure Agentic Runtime Authority to apply runtime controls, role-based
    access, and MCP workflows for AI agent access.
  robots: index
slug: agentic-runtime-authority
---
Agentic Runtime Authority allows AI agents to securely communicate with protected resources through the [Akeyless Gateway](https://docs.akeyless.io/docs/gateway-overview). It provides controlled, authorized access so agents can interact with supported secrets without exposing long-lived credentials. In this context, **runtime control** means the authorization checks and input or output rules that Akeyless enforces when an agent sends a live request to a protected resource. Policies on Dynamic Secrets define what agents can and cannot do—input rules restrict allowed operations, and output rules filter returned data—ensuring secure and compliant runtime execution.

## In This Section

Use these pages to set up and operate Agentic Runtime Authority (ARA):

* [Quick Setup](https://docs.akeyless.io/docs/ara-quick-setup): Set up one AI Connector, one agent, and one recorded session from start to finish.
* [AI Connectors](https://docs.akeyless.io/docs/ai-connectors): Create and manage the secrets that agents reach, including remote Model Context Protocol (MCP) servers.
* [Access and Rules](https://docs.akeyless.io/docs/ara-access-and-rules): Define what an agent can do through an AI Connector with the secret, input rules, output rules, and AI Quorum.
* [RBAC](https://docs.akeyless.io/docs/ara-rbac): Control which identities can use an AI Connector and view sessions.
* [Sessions and Reporting](https://docs.akeyless.io/docs/ara-sessions-and-reporting): Monitor and audit agent activity.

## Secretless AI And Agentic Runtime Authority

Akeyless secures agent access in two layers. **Secretless AI** removes the credential from the agent. **Agentic Runtime Authority** completes it with runtime control over each action the agent takes.

|                  | Secretless AI                                                                                    | Agentic Runtime Authority                                                                                                         |
| ---------------- | ------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------- |
| Purpose          | Gives an agent access to a resource without exposing a credential                                | Controls what the agent does with that access                                                                                     |
| How it works     | The Gateway runs the agent request with a credential that never reaches the agent                | The Gateway checks each request against input rules before it runs, and applies output rules to the result                        |
| Configured with  | An [AI Connector](https://docs.akeyless.io/docs/ai-connectors) and an **Allow Access** role rule | an **Allow Access** role rule and **Enable Agentic Runtime Authority** on the AI Connector, with rules and, optionally, AI Quorum |
| Protects against | Credential exposure and theft                                                                    | Unsafe or unintended actions by an agent that holds valid access                                                                  |

Agentic Runtime Authority extends Akeyless AI security beyond secretless credential retrieval by adding runtime controls and reporting for agent access. Every request is recorded as a session in both layers.

Three controls decide what an agent can do. Configure them in this order:

| Control | Decides | Configured In |
| --- | --- | --- |
| Secret | Which resource the agent reaches, and with which privileges | [Access and Rules](https://docs.akeyless.io/docs/ara-access-and-rules) |
| Rules | Which actions are allowed, and what data is returned | [Access and Rules](https://docs.akeyless.io/docs/ara-access-and-rules) |
| Role-based access control (RBAC) | Which identities can use an AI Connector and view sessions | [RBAC](https://docs.akeyless.io/docs/ara-rbac) |

## Architecture

The following diagrams show how an agent request flows through the Gateway, with Agentic Runtime Authority and with Secretless AI alone. Select a tab to switch between them:

```mermaid Agentic Runtime Authority
sequenceDiagram
    participant U as User
    participant C as AI Agent
    participant M as akeyless-RTA-mcp
    participant A as Akeyless API
    participant G as Akeyless Gateway
    participant L as AI Quorum (LLMs)
    participant R as Database / Cloud

    U->>C: "Query prod postgres for user count"
    C->>M: list-secrets
    M->>A: list-items (authenticated, role-scoped)
    A-->>M: secret paths + target types (no values)
    M-->>C: /prod/db/postgres-ro
    C->>M: query-db (path + SQL)
    M->>G: POST /config/target_query
    Note over G: 1. RBAC: RTA execute permission on path
    Note over G: 2. Input rules (read-only, no multi-statement...)
    alt Input rule violated
        G-->>M: BLOCKED (never reaches target)
    end
    opt AI Quorum enabled
        G->>L: validate action
        L-->>G: verdicts (any deny = block)
        alt Any model denies
            G-->>M: BLOCKED
        end
    end
    Note over G: 3. Fetch JIT/rotated credential (stays in GW)
    G->>R: execute with credential
    R-->>G: raw results
    Note over G: 4. Output rules (PII, secrets...)
    alt Output rule violated
        G-->>M: BLOCKED / redacted
    end
    G-->>M: JSON results (no credentials)
    M-->>C: { count: 42 }
    C-->>U: "There are 42 users"
    Note over G: RTA session recorded for audit
```
```mermaid Secretless AI
sequenceDiagram
    participant U as User
    participant C as AI Agent
    participant M as akeyless-RTA-mcp
    participant A as Akeyless API
    participant G as Akeyless Gateway
    participant R as Database / Cloud

    U->>C: "Query prod postgres for user count"
    C->>M: list-secrets
    M->>A: list-items (authenticated, role-scoped)
    A-->>M: secret paths + target types (no values)
    M-->>C: /prod/db/postgres-ro
    C->>M: query-db (path + SQL)
    M->>G: POST /config/target_query
    Note over G: 1. RBAC: Allow Access permission on path
    alt No permission
        G-->>M: BLOCKED (never reaches target)
    end
    Note over G: 2. Fetch JIT/rotated credential (stays in GW)
    G->>R: execute with credential
    R-->>G: raw results
    G-->>M: JSON results (no credentials)
    M-->>C: { count: 42 }
    C-->>U: "There are 42 users"
    Note over G: Session recorded for audit
```

## Supported Targets And Secret Types

**Agentic Runtime Authority** supports these target categories for runtime execution:

* **Database targets**: MySQL, PostgreSQL, MSSQL, Oracle, Snowflake, HanaDB, Redshift, MongoDB, Redis, and Cassandra.
* **Service targets**: AWS, GCP, Azure, Kubernetes (native K8s, EKS, and GKE), and GitHub.
* **Remote command targets**: SSH, Windows, LDAP (Active Directory).

The runtime authority execution path supports these secret types:

* **Dynamic secrets**: For just-in-time, temporary credentials with zero standing privileges.
* **Rotated secrets**: For regularly rotated credentials.
* **Static secrets**: For MCP-based service workflows, including OAuth authorization-code flows.
* **SSH Certificate Issuers**: For running remote commands on SSH hosts with short-lived signed certificates.

For the supported types by AI Connector category, see [AI Connectors](https://docs.akeyless.io/docs/ai-connectors).

## Runtime Entry Points

Runtime authority is exposed through these entry points:

* The [runtime-authority CLI command](https://docs.akeyless.io/docs/cli-reference#runtime-authority) for direct runtime execution through Gateway target query.
* The [mcp-runtime-authority CLI command](https://docs.akeyless.io/docs/cli-reference#mcp-runtime-authority) for MCP-based integrations.
* MCP tools: `list-secrets`, `list-sub-tools`, `query-db`, and `service-execute`.
* The `ara-reports-access` role administrative rule for dashboard visibility.
* The ARA role-rule **Allow Access** capability (`allow_access`) for runtime execution.
* Repeated `--input-rule` and `--output-rule` flags on the `ai-connector add` command.

## Prerequisites

The following requirements apply to every Agentic Runtime Authority workflow.

### Required

* [Akeyless Gateway](https://docs.akeyless.io/docs/gateway-overview) with runtime authority support enabled. See [Configure Rules In The Console](https://docs.akeyless.io/docs/ara-access-and-rules#configure-rules-in-the-console).
* [Akeyless AI Insights](https://docs.akeyless.io/docs/akeyless-ai-insight) Enabled at the account level.
* [Akeyless AI Insights](https://docs.akeyless.io/docs/akeyless-ai-insight) Enabled at the GW level with one or more Models.
* A Dynamic Secret, Rotated Secret, or Static Secret configured for the runtime workflow.
* A role with ARA execution permissions to the relevant secret path and, when required, reporting visibility.
* An authentication method associated with that role.

### Optional

* A supported desktop client, such as Claude Desktop or Cursor, when the agent connects through MCP.
* Akeyless CLI installed for CLI-based setup or execution flows.

## Policy Control And Traceability Summary

Agentic Runtime Authority policy controls are central to secure agent execution. **Input and output rules define what the agent can send and what data it can receive**, and each runtime session is traceable for monitoring and audit workflows.

### Control: What the Agent Can and Cannot Do

* **Input rules**: Constrain what the agent is allowed to send (queries, prompts, commands) when accessing dynamic, rotated, or static secrets. Blocked requests are denied before reaching the target.
* **Output rules**: Constrain what data can be returned to the agent from protected resources. Blocked response content is filtered or redacted.

For configuration steps, see [Access and Rules](https://docs.akeyless.io/docs/ara-access-and-rules).

### Traceability: Full Audit Trail

* **Session recording**: Each runtime request is recorded as an ARA session with execution metadata (for example secret path, target type, agent or MCP identifiers, status, and payload).
* **Access scope**: Runtime behavior is scoped by role rules and secret permissions.
* **Monitoring and audit**: Use the `ara-reports-access` administrative rule to grant access to Agentic Runtime Authority reporting data for compliance and investigation workflows.

For monitoring steps, see [Sessions and Reporting](https://docs.akeyless.io/docs/ara-sessions-and-reporting).

## Related AI Guides

* [Identity and Secrets Intelligence](https://docs.akeyless.io/docs/identity-and-secrets-intelligence)
* [Akeyless AI Insights](https://docs.akeyless.io/docs/akeyless-ai-insight)
* [Prompt Injection Protection for AI Agents](https://docs.akeyless.io/docs/prompt-injection-protection-for-ai-agents)