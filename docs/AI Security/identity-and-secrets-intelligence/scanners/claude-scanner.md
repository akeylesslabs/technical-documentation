---
title: Claude Scanner
deprecated: false
hidden: false
metadata:
  robots: index
---
The Claude Scanner is a native scanner type that inspects a connected Anthropic organization, discovering its Managed Agents: the agents running in Claude, the MCP servers they connect to, the vault users that own their credentials, and the vault credentials themselves, along with the relationships between them, and, when the Target holds a Compliance Key, the Compliance keys and the organization posture of the Claude organizations linked to it. Each discovered object is evaluated against Identity & Secrets Intelligence security policies, which assess its risk posture and surface the resulting findings for review.

## What the Claude Scanner Discovers

Each scanner covers one or more object types, selected when the scanner is created. The last column lists what an optional **Compliance Key** on the Claude Target adds to each object type:

| Object Type    | What is discovered | Added by a Compliance Key |
| -------------- | ------------------ | ------------------------- |
| **AI Agents**  | Managed Agents, one per agent per workspace, with the model, the MCP servers they connect to, their toolsets, skills, sub-agents, session count, last session, the networking mode of the environments their sessions ran in, and whether the agent is archived | Nothing |
| **Identities** | The vault users that own the credentials Managed Agents use, one per vault external user ID | No new identities. The findings of the organization members who own a linked organization also show its [organization posture](doc:claude-scanner#organization-posture): the organization settings that are in an unsafe state or differ between the organizations they own, and the controls that Anthropic's security posture check rates as failed or not attested |
| **Secrets**    | The vault credentials used by Managed Agents, with their type, the MCP server URL or environment variable they target, allowed hosts, and expiry | A finding for each Compliance key of the linked organizations, with its scopes, status, creator, the organizations that list it, and whether it can read or delete user content |

Every distinct MCP server URL found across the agents of the organization is also shown once, with its host, the names agents gave it, and how many agents and credentials connect to it.

The scanner covers the whole Anthropic organization behind the [Claude Target](doc:claude-target), fanning out across every workspace the target's API key can read.

A Compliance Key extends the scan to the linked organizations: the Claude Enterprise organization, its Team organizations, and the scanned Anthropic organization itself, or a single organization when the key was created for that organization only. For these organizations the scanner adds only what the last column lists. Their users, groups, plugins, chats, and activity are not added to the findings.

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

The Claude Scanner authenticates with the **API Key** set on the Claude Target, and with the optional [Compliance Key](doc:claude-scanner#compliance-key) set next to it. For the API key, use an organization-scoped API key of a service account:

| Role          | Enables                                                                                                                                      |
| ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Admin**     | Full coverage: members, invites, workspaces, API keys, usage, the compliance settings, workspace member roles, and Managed Agents             |
| **Developer** | The same Managed Agents coverage, with least privilege, but not the compliance settings or the workspace member roles                         |

An Admin API key, or an `org:admin` OAuth access token, is also accepted on the Target. Either reads every other listing, but not the Managed Agents endpoints.

<Callout icon="⚠️" theme="warning">
  ### Warning

  A scan whose Target holds an Admin API key or an `org:admin` token reports the permission gap **Anthropic managed agents**, and the AI Agents object type is not covered. Earlier AI Agents findings from a previous scan with a service-account key are kept, not pruned, while the gap is open.
</Callout>

Credential values are never returned by Anthropic. The scanner only reads credential metadata: its type, the MCP server URL or environment variable name it is bound to, and its allowed hosts.

### Compliance Key

The **Compliance Key** is optional. It is set on the Claude Target in addition to the Target's own authentication, never instead of it. Without it, the scan is unchanged. With it, the scan adds the Compliance keys of the linked organizations to the **Secrets** findings, and the organization posture of the linked organizations to the **Identities** findings, and nothing else.

A Compliance key is created in claude.ai under **Organization settings > API**, by the primary owner to cover all linked organizations, or by an organization owner to cover that organization only.

Grant the key the scopes of the object types selected on the scanner:

| Object Type                      | Scope                       | Used for                                                                                                                                  |
| -------------------------------- | --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **Secrets**<br />**Identities**  | `read:compliance_org_data`  | The linked organizations and their settings, which list the Compliance keys, the security posture, and whether an organization has plugins |
| **Identities**                   | `read:compliance_user_data` | The owners of each linked organization, on whom its posture is shown                                                                       |

The `read:compliance_user_data` scope also allows reading chats, files, and session transcripts. The scanner uses it only to list the users of an organization and their roles.

A read the Compliance key is refused is skipped and reported as a gap in the scan details, once per scan, that names the missing scope or the reason the key was refused: **Anthropic linked organizations**, **Anthropic organization settings**, **Anthropic organization users**, **Anthropic security posture**, or **Anthropic plugins**. Posture that could not be read raises no finding.

## Per-Workspace Scanning

An organization-scoped API key reads every workspace the organization has, one at a time, using the workspace's ID. A workspace-scoped API key reads only its own workspace. A workspace the key cannot read is reported as a gap in the scan details, and the scan continues with the remaining workspaces. A failed or truncated listing for a workspace skips pruning of its earlier findings, so a temporary access or API error does not remove existing findings from Inventory.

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
