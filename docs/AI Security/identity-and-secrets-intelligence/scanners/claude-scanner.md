---
title: Claude Scanner
deprecated: false
hidden: false
metadata:
  robots: index
---
The Claude Scanner is a native scanner type that inspects a connected Anthropic organization, discovering its Managed Agents: the agents running in Claude, the MCP servers they connect to, the vault users that own their credentials, and the vault credentials themselves, along with the relationships between them, as well as the Compliance keys and the organization posture of the Claude organizations linked to it. Each discovered object is evaluated against Identity & Secrets Intelligence security policies, which assess its risk posture and surface the resulting findings for review.

## What the Claude Scanner Discovers

Each scanner covers one or more object types, selected when the scanner is created:

| Object Type    | What is discovered |
| -------------- | ------------------ |
| **AI Agents**  | Managed Agents, one per agent per workspace, with the model, the MCP servers they connect to, their toolsets, skills, sub-agents, session count, last session, the networking mode of the environments their sessions ran in, and whether the agent is archived |
| **Identities** | The vault users that own the credentials Managed Agents use, one per vault external user ID. Also the [organization posture](doc:claude-scanner#organization-posture) of the linked organizations, shown on the organization members who own them: the organization settings that are in an unsafe state or differ between the organizations they own, and the controls that Anthropic's security posture check rates as failed or not attested |
| **Secrets**    | The vault credentials used by Managed Agents, with their type, the MCP server URL or environment variable they target, allowed hosts, and expiry. Also the Compliance keys of the linked organizations, with their scopes, status, creator, the organizations that list them, and whether they can read or delete user content |

Every distinct MCP server URL found across the agents of the organization is also shown once, with its host, the names agents gave it, and how many agents and credentials connect to it.

The scanner covers the whole Anthropic organization behind the [Claude Target](doc:claude-target), fanning out across every workspace the target's API key can read. The linked organizations are the Claude Enterprise organization, its Team organizations, and the scanned Anthropic organization itself.

## Prerequisites

- An Akeyless account with the Identity & Secrets Intelligence license.
- A deployed and connected [Akeyless Gateway](doc:gateway-overview).
- A Gateway with [Akeyless AI Insights](doc:akeyless-ai-insight) configured.
- A [Claude Target](doc:claude-target) representing the Anthropic organization to scan.
- The Claude Target configured with the API key, and optionally the Compliance Key, described under [Required Anthropic Credentials](doc:claude-scanner#required-anthropic-credentials) below.
- Access to configure and run the scanner, granted via:
  - `Manage ISI Scanners` or `Admin` [Gateway Permission](doc:gateway-access-permissions-reference).
  - `Identity & Secrets Intelligence` [Administrative Rule](doc:rbac#administrative-rules) set to `Scoped` or `All`.
  - `List` permission on the Claude Target.

## Required Anthropic Credentials

The Claude Scanner authenticates with the **API Key** set on the Claude Target, and with the optional [Compliance Key](doc:claude-scanner#compliance-key) set next to it.

### API Key

The Target accepts two different kinds of key: the API key of a service account, which has a role, and an Admin API key, which is a separate key type. For the widest coverage, use an organization-scoped API key of a service account with the **Admin** role:

| Credential on the Target                                                        | Coverage                                                                                                                                                      |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **API key of a service account** with the **Admin** role                        | Recommended. Members, invites, workspaces, API keys, usage, the compliance settings, workspace member roles, and Managed Agents                               |
| **API key of a service account** with the **Developer** role                    | Least privilege. The same as the Admin role, without the compliance settings and the workspace member roles                                                   |
| **Admin API key** (`sk-ant-admin01-...`), or an `org:admin` OAuth access token  | The same as the Admin role, without Managed Agents: the **AI Agents** object type is not covered, and the scan reports the gap **Anthropic managed agents**   |

An organization-scoped key reads every workspace of the organization, and a workspace-scoped key reads only its own workspace. A workspace the key cannot read is reported as a gap in the scan details. Earlier findings of a workspace, or of Managed Agents, that can no longer be read are kept, not removed.

Credential values are never returned by Anthropic. The scanner only reads credential metadata: its type, the MCP server URL or environment variable name it is bound to, and its allowed hosts.

### Compliance Key

The **Compliance Key** is optional. It is set on the Claude Target in addition to the Target's own authentication, never instead of it, and adds the following to the scan:

- **Secrets**: The Compliance keys of the linked organizations.
- **Identities**: The [organization posture](doc:claude-scanner#organization-posture) of the linked organizations, shown on the organization members who own them.

It adds nothing to **AI Agents**. Without a Compliance Key, neither is discovered, and the rest of the scan is unchanged. The users, groups, plugins, chats, and activity of the linked organizations are not added to the findings.

A Compliance key is created in claude.ai under **Organization settings > API**, by the primary owner to cover all linked organizations, or by an organization owner to cover that organization only. A key created for one organization adds the findings of that organization only.

Grant the key the scopes of the object types selected on the scanner:

| Object Type                      | Scope                       | Used for                                                                                                                                  |
| -------------------------------- | --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **Secrets**<br />**Identities**  | `read:compliance_org_data`  | The linked organizations and their settings, which list the Compliance keys, the security posture, and whether an organization has plugins |
| **Identities**                   | `read:compliance_user_data` | The owners of each linked organization, on whom its posture is shown                                                                       |

The `read:compliance_user_data` scope also allows reading chats, files, and session transcripts. The scanner uses it only to list the users of an organization and their roles.

A read the Compliance key is refused is skipped and reported as a gap in the scan details, once per scan, that names the missing scope or the reason the key was refused: **Anthropic linked organizations**, **Anthropic organization settings**, **Anthropic organization users**, **Anthropic security posture**, or **Anthropic plugins**. Posture that could not be read raises no finding.

## Organization Posture

Organization posture is what a Compliance Key adds to the **Identities** findings. With the key, the scanner reads the following from the linked organizations:

| Read with the Compliance Key                                   | From                                | Shown in the findings                                                                                                                                            |
| -------------------------------------------------------------- | ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The organization settings, as configured by its administrators | Every linked organization           | The settings in an unsafe state, for the six settings covered by a [posture policy](doc:claude-scanner#claude-findings-and-policies), and the settings whose value differs between the organizations a member owns |
| The security posture check Anthropic runs on the organization  | The Claude Enterprise organization  | The controls rated as failed or not attested, each with its section, current value, and wanted value                                                              |

The full configuration of an organization is not listed in the findings. Settings in a safe state, settings that are the same in every owned organization, and controls that passed are not shown.

The posture is not a separate finding. It is shown on the finding of each member who owns the organization and can change its settings, together with the organizations the member owns and the role in each: the primary owner and the owners of a claude.ai organization, and the admins of the scanned Anthropic organization.

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  Posture is shown only on owners who are also members of the scanned Anthropic organization. A linked organization none of whose owners is a member of it has no posture findings.
</Callout>

## Create a Claude Scanner

1. Log in to the Akeyless Console, and go to **Products > Identity & Secrets Intelligence > Scanners**.
2. Click **New**, and select the scanner type **Claude**, then click **Next**.
3. Define a **Name** for the scanner.
4. Select the **Gateway** that will execute the scans, and the **Target** representing the Anthropic organization to scan, then click **Next**.
5. Use the **Object Type** drop-down list to select **Identities**, **Secrets**, **AI Agents**, or any combination, and click **Finish**.

## Run a Scan

1. Log in to the Akeyless Console, and go to **Products > Identity & Secrets Intelligence > Scanners**.
2. Click the Claude scanner.
3. Click **Start Scan**.

Once the scan completes, results appear in **Inventory** for review. Permission gaps, including the ones of a Compliance Key, and any workspace the Target's key could not read, appear in the scan details.

## Claude Findings and Policies

Claude findings are evaluated against the following Identity & Secrets Intelligence policies:

- **Agent With Unrestricted Network Access** (Medium)
- **MCP Server Without Credential** (Medium)
- **Shared Credential Across Agents** (High)
- **Static/Long-Lived Credential in Use** (High)

For more information, see [AI Agent Policies](doc:ai-agents-policies).

Vault credentials are also evaluated against the regular [Secret Policies](doc:secret-policies), once the scanner knows how a credential is used by an agent.

With a Compliance Key on the Target, the Compliance keys and the owners of the linked organizations are also evaluated against the following policies:

| Object Type                     | Policy                                              | Severity | What it flags                                                                               |
| ------------------------------- | --------------------------------------------------- | -------- | ------------------------------------------------------------------------------------------- |
| **Secrets**                     | **Compliance Key Rotation Overdue**                 | Medium   | An active key created more than 180 days ago. A Compliance key does not expire on its own   |
| **Identities**                  | **Anthropic Security Posture Control Failed**       | Medium   | Anthropic rates at least one control of an owned Claude Enterprise organization as failed   |
| **Identities**                  | **Anthropic Security Posture Control Not Attested** | Low      | At least one control of an owned Claude Enterprise organization is waiting for attestation  |
| **Identities**                  | **Connector Tools Allowed Without Approval**        | Medium   | Connector tools are set to always allow by default                                          |
| **Identities**                  | **Public Projects Allowed**                         | Medium   | Members can make projects public                                                            |
| **Identities**                  | **External Chat Sharing Allowed**                   | Medium   | Members can share chats outside the organization                                            |
| **Identities**                  | **Plugin Scanning Off**                             | Medium   | The organization has plugins, and plugin scanning is off or not available                   |
| **Identities**                  | **No IP Allowlist**                                 | Low      | The IP allowlist is off                                                                     |
| **Identities**                  | **No Session Time Limit**                           | Low      | No session duration is set                                                                  |

A posture policy raises one finding per owner, which lists every organization or control it applies to.
