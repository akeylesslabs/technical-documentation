---
title: GCP Scanner
deprecated: false
hidden: false
metadata:
  robots: index
---
The GCP Scanner is a native scanner type that inspects a connected Google Cloud project, folder, or organization, discovering the full inventory of identities, including human and non-human identities such as Google Cloud users and groups, service accounts and their keys, and workload and workforce identity federation principals, and AI agents deployed on Agent Runtime and Cloud Run or listed in Agent Registry, along with secrets stored in Secret Manager and certificates managed through Private CA, Certificate Manager, and Compute Engine SSL certificates, and encryption keys in Cloud KMS, as well as the relationships between them. Each discovered object is evaluated against Identity & Secrets Intelligence security policies, which assess its risk posture and surface the resulting findings for review.

## What the GCP Scanner Discovers

Each scanner covers one or more object types, selected when the scanner is created:

| Object Type      | What is discovered                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Secrets**      | Secret Manager secrets, with their replication and customer-managed encryption key settings, expiration, labels, and version history (version counts by state, and last changed and last rotated dates), plus last-accessed dates from Cloud Audit Logs. Secret values are never read.                                                                                                                                                                                           |
| **Certificates** | Private CA certificate authorities and issued certificates, Certificate Manager certificates, and global and regional Compute Engine SSL certificates, each with its location, labels, and source-specific details such as CA pool, tier, and revocation status for Private CA, and managed domains and subject alternative names for Google-managed certificates.                                                                                                               |
| **Identities**   | Users, groups, service accounts and their user-managed keys, domains, workload and workforce identity federation principals, and public principals (`allUsers` and `allAuthenticatedUsers`), with the IAM roles they hold at the project, folder, and organization levels and on individual secrets and CA pools. Also IAM deny policies, service account impersonation paths, last-activity and last-authentication times, and the organization, folder, and project hierarchy. |
| **AI Agents**    | Agent Runtime agents (formerly Vertex AI Agent Engine), Cloud Run services deployed as agents, and agents listed in Agent Registry, with the identities they run as, the secrets they reference and read, who can invoke them, and the controls that govern them. |
| **Keys**         | Cloud KMS keys that have at least one version that isn't destroyed, with their state, algorithm, rotation period, labels, the IAM bindings on each key, its key ring, project, folders, and organization, and the resources that use each key for customer-managed encryption (CMEK). Read through Cloud Asset Inventory |

The scanner's scope can be set to a single Project, a Folder, or an entire Organization.

## Prerequisites

- An Akeyless account with the Identity & Secrets Intelligence license.
- A deployed and connected [Akeyless Gateway](doc:gateway-overview) version `4.52.0` and later.
- A Gateway with [Akeyless AI Insights](doc:akeyless-ai-insight) configured.
- A [GCP Target](doc:gcp-targets) representing the service account that will scan the project, folder, or organization.
- The service account used by the Target granted the permissions listed under [Required GCP Permissions](doc:gcp-scanner#required-gcp-permissions) below.
- Access to configure and run the scanner, granted via:
  - `Manage ISI Scanners` or `Admin` [Gateway Permission](doc:gateway-access-permissions-reference).
  - `Identity & Secrets Intelligence` [Administrative Rule](doc:rbac#administrative-rules) set to `Scoped` or `All`.
  - `List` permission on the GCP Target.

## Required GCP Permissions

The service account used by the Target needs read access to the Google Cloud services behind each object type selected on the scanner. Every table in this section has an **Object Type** column, so you can grant only what the selected object types need.

There are two ways to grant it:

- **Quick Setup** - assign a small set of predefined viewer roles. Fastest to configure, but grants more access than the scanner actually uses.
- **Granular Permissions** - assign only the exact permissions the scanner needs, following the principle of least privilege.

Both produce a complete scan, the difference is privilege scope, not scan coverage.

### Quick Setup

For each object type selected on the scanner, grant the service account the predefined roles listed below:

| Object Type      | Predefined roles                                                                                                                                                                                               |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Secrets**      | `roles/secretmanager.viewer`, `roles/logging.privateLogViewer`                                                                                                                                                 |
| **Certificates** | `roles/privateca.auditor`, `roles/certificatemanager.viewer`, `roles/compute.viewer`                                                                                                                           |
| **Identities**   | `roles/browser`, `roles/iam.securityReviewer`, `roles/policyanalyzer.activityAnalysisViewer`                                                                                                                   |
| **AI Agents**    | `roles/aiplatform.viewer`, `roles/run.viewer`, `roles/agentregistry.viewer`, `roles/iam.securityReviewer`, `roles/logging.privateLogViewer`, `roles/monitoring.viewer`, `roles/modelarmor.floorSettingsViewer` |
| **Keys**         | `roles/cloudasset.viewer` |

For **Folder** or **Organization** scope, also grant `roles/browser` on the folder or organization, whatever object types are selected, so the scanner can list the projects and folders underneath it.

<Callout icon="ℹ️" theme="info">
  ### Note

  For folder or organization scope, grant these roles at the folder or organization level so they inherit to all projects underneath. A project that does not inherit a role is reported as a gap in the scan details.
</Callout>

For **Keys**, grant `roles/cloudasset.viewer` on the scope root: the project, folder, or organization the scanner covers. Keys are read through Cloud Asset Inventory once for the whole scope.

<Callout icon="📘" theme="info">
  ### **Folder scope and organization bindings**

  With **Folder** scope, IAM bindings set at the organization level are not read, so the access policies of those keys are not evaluated and the keys are listed as **Partially Evaluated**. To evaluate them, use **Organization** scope.
</Callout>

### Granular Permissions

All permissions below are **read-only**. The scanner never requires write access to your Google Cloud environment, and never reads secret _values_, only metadata.

#### Required Permissions

The permissions listed below are required for the scan to complete successfully. If one is missing for an object type selected on the scanner, the scan fails, in the cases described below:

| Object Type          | Used for                                                                                   | Permission                                                                                                                   | If missing                                                                                                    |
| -------------------- | ------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| **All object types** | Listing the projects and folders under the scope root (Folder and Organization scope only) | `resourcemanager.projects.list`, `resourcemanager.folders.list`                                                              | The scan fails                                                                                                |
| **Secrets**          | Discovering Secret Manager secrets                                                         | `secretmanager.secrets.list`                                                                                                 | The scan fails if the scope is a project; otherwise reported as a gap for that project                        |
| **Certificates**     | Discovering Private CA certificate authorities and certificates                            | `privateca.locations.list`, `privateca.caPools.list`, `privateca.certificateAuthorities.list`, `privateca.certificates.list` | Skipped and reported as a gap.  Fails if the scope is a project and all three certificate sources are skipped |
| **Certificates**     | Discovering Certificate Manager certificates                                               | `certificatemanager.locations.list`, `certificatemanager.certs.list`                                                         | Skipped and reported as a gap. Fails if the scope is a project and all three certificate sources are skipped  |
| **Certificates**     | Discovering Compute Engine SSL certificates                                                | `compute.sslCertificates.list`, `compute.regionSslCertificates.list`                                                         | Skipped and reported as a gap.  Fails if the scope is a project and all three certificate sources are skipped |
| **Identities**       | Resolving the project's folder and organization hierarchy (Project scope only)             | `resourcemanager.projects.get`                                                                                               | The scan fails                                                                                                |
| **Identities**       | Reading the project IAM policy, the foundation of identity discovery                       | `resourcemanager.projects.getIamPolicy`                                                                                      | The scan fails if the scope is a project; otherwise reported as a gap for that project                        |
| **AI Agents**        | Discovering Agent Runtime agents                                                           | `aiplatform.reasoningEngines.list`                                                                                           | Skipped and reported as a gap                                                                                 |
| **AI Agents**        | Discovering Cloud Run agents                                                               | `run.locations.list`, `run.services.list`                                                                                    | Skipped and reported as a gap                                                                                 |
| **AI Agents**        | Discovering agents listed in Agent Registry, and checking which agents are registered      | `agentregistry.agents.list`                                                                                                  | Skipped and reported as a gap. Agents are not flagged as unregistered                                         |
| **Keys**             | Discovering Cloud KMS keys, their IAM policies, and the resources that use each key for CMEK | `cloudasset.assets.searchAllResources`, `cloudasset.assets.searchAllIamPolicies` | Keys are skipped and reported as a gap |

<br />

Under **Folder** or **Organization** scope, a failure in one project is reported as a gap for that project, and the scan continues with the remaining projects.&#x20;

#### Additional Permissions for Complete Coverage

These permissions are optional. If missing, the scan still completes, but with reduced visibility, and the policies that depend on them are not evaluated. Each gap is listed under **Required Permissions For Full Scan** in the scan details.

| Object Type      | Permission                                                                                                                                              | What it adds                                                                                                                                                        |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Secrets**      | `secretmanager.versions.list`                                                                                                                           | Last changed and rotated dates, and version counts                                                                                                                  |
| **Secrets**      | `logging.logEntries.list`                                                                                                                               | Last-accessed dates, from the last 90 days of audit logs. Requires Data Access audit logs, see [Prerequisites Beyond IAM](doc:gcp-scanner#prerequisites-beyond-iam) |
| **Secrets**      | `logging.privateLogEntries.list`                                                                                                                        | Reading the Data Access audit logs that record secret access. If missing, no gap is reported, and last-accessed dates stay empty                                    |
| **Certificates** | Any certificate source not granted above                                                                                                                | Coverage across all three certificate sources                                                                                                                       |
| **Identities**   | `resourcemanager.folders.get`, <br />`resourcemanager.organizations.get`                                                                                | The folder and organization hierarchy (Project scope). If missing, no gap is reported                                                                               |
| **Identities**   | `resourcemanager.folders.getIamPolicy`, `resourcemanager.organizations.getIamPolicy`                                                                    | Access inherited from folder and organization bindings                                                                                                              |
| **Identities**   | `iam.serviceAccounts.list`, <br />`iam.serviceAccountKeys.list`                                                                                         | Service accounts and their keys: key age, stale keys                                                                                                                |
| **Identities**   | `iam.serviceAccounts.getIamPolicy`                                                                                                                      | Service account impersonation paths                                                                                                                                 |
| **Identities**   | `iam.denypolicies.list`                                                                                                                                 | Deny policies, so the graph doesn't overstate access                                                                                                                |
| **Identities**   | `iam.roles.get`                                                                                                                                         | Custom role definitions                                                                                                                                             |
| **Identities**   | `secretmanager.secrets.list`, <br />`secretmanager.secrets.getIamPolicy`                                                                                | Secret-level access bindings                                                                                                                                        |
| **Identities**   | `privateca.caPools.getIamPolicy`, <br />plus the Private CA permissions under **Required Permissions**                                                  | CA pool access bindings. If a list permission other than `privateca.locations.list` is missing, no gap is reported                                                  |
| **Identities**   | `logging.logEntries.list`                                                                                                                               | Last-activity dates, from the last 90 days of audit logs                                                                                                            |
| **Identities**   | `logging.privateLogEntries.list`                                                                                                                        | Activity recorded in Data Access audit logs. If missing, no gap is reported                                                                                         |
| **Identities**   | `policyanalyzer.`<br />`serviceAccountLastAuthenticationActivities.query`, `policyanalyzer.`<br />`serviceAccountKeyLastAuthenticationActivities.query` | Service account and key last-authentication times (billing-enabled projects only)                                                                                   |
| **Identities**   | `admin.directory.group.member.readonly` (Workspace scope)                                                                                               | Google Workspace group membership, see [Prerequisites Beyond IAM](doc:gcp-scanner#prerequisites-beyond-iam)                                                         |
| **AI Agents**    | `run.services.getIamPolicy`                                                                                                                             | Who can invoke each Cloud Run agent, including public access (`allUsers`) and principals outside the organization                                                   |
| **AI Agents**    | `run.revisions.get`                                                                                                                                     | The Agent Identity principal of a Cloud Run agent deployed with Agent Identity. If missing, no gap is reported, and a warning is shown in the scan details           |
| **AI Agents**    | `agentregistry.mcpServers.list`                                                                                                                         | The number of MCP servers registered in Agent Registry                                                                                                              |
| **AI Agents**    | `resourcemanager.projects.get`                                                                                                                          | The project's folder and organization hierarchy (Project scope), and the project number used to link agents to default service accounts, service agents, and secret references |
| **AI Agents**    | `resourcemanager.projects.getIamPolicy`, <br />`resourcemanager.folders.getIamPolicy`, <br />`resourcemanager.organizations.getIamPolicy`               | The roles granted to each agent's identity across the hierarchy: agent access, privilege escalation, and permission-granting checks, and whether Data Access audit logs are enabled for Agent Runtime and Cloud Run |
| **AI Agents**    | `iam.roles.get`                                                                                                                                         | Custom role definitions, to resolve the permissions an agent's identity holds                                                                                       |
| **AI Agents**    | `iam.serviceAccountKeys.list`                                                                                                                           | User-managed keys of each agent's service account that are enabled and not expired                                                                                  |
| **AI Agents**    | `logging.logEntries.list`                                                                                                                               | The identity that created each agent, from the last 90 days of Admin Activity audit logs                                                                            |
| **AI Agents**    | `iam.serviceAccounts.get`                                                                                                                               | Whether the service account that created the agent still exists or is disabled                                                                                      |
| **AI Agents**    | `admin.directory.user.readonly` (Workspace scope)                                                                                                       | Whether the Workspace user that created the agent still exists or is suspended, see [Prerequisites Beyond IAM](https://docs.akeyless.io/docs/gcp-scanner#prerequisites-beyond-iam) |
| **AI Agents**    | `modelarmor.floorSettings.get`                                                                                                                          | Whether a Model Armor floor setting enforces guardrails on Agent Runtime agents, at the project or an ancestor folder or organization                               |
| **AI Agents**    | `logging.buckets.list`                                                                                                                                  | The retention period of the `_Default` log bucket, where Data Access audit logs are stored                                                                          |
| **AI Agents**    | `logging.logEntries.list`, <br />`logging.privateLogEntries.list`                                                                                       | The secrets each agent's identity read over the last 30 days, from Data Access audit logs. Requires Data Access audit logs, see [Prerequisites Beyond IAM](https://docs.akeyless.io/docs/gcp-scanner#prerequisites-beyond-iam) |
| **AI Agents**    | `monitoring.timeSeries.list`                                                                                                                            | Each agent's invocation count over the last 30 days, from Cloud Monitoring                                                                                          |

### Prerequisites Beyond IAM

Granting the permissions above is not sufficient on its own, the following must also be in place:

* **APIs enabled per scanned project**: Cloud Resource Manager, IAM, Secret Manager, and (per capability) Cloud Logging, Private CA, Certificate Manager, Compute Engine, Policy Analyzer, Gemini Enterprise Agent Platform, Cloud Run Admin , Agent Registry, Model Armor, Cloud Monitoring, and Cloud Asset (for keys). A disabled API is reported as a gap that names the API, granting a role does not fix it.
* **Data Access audit logs**: secret last-accessed dates and secret reads by AI agents require a `DATA_READ` audit-log configuration for Secret Manager (or all services) in the project.
* **Workspace groups and users**: group expansion requires domain-wide delegation configured in the Google Workspace Admin Console, plus a Workspace admin email set in the scanner settings. Checking the Workspace users that created AI agents also requires the `admin.directory.user.readonly` scope on the same delegation.

ISI doesn't read Cloud KMS Data Access audit logs, so the last use of GCP keys is not discovered, and the **Unused Key** policy doesn't run on them.

## Create a GCP Scanner

1. Log in to the Akeyless Console, and go to **Products > Identity & Secrets Intelligence > Scanners**.
2. Click **New**, and select the scanner type **GCP**, then click **Next**.
3. Define a **Name** for the scanner.
4. Select the **Gateway** that will execute the scans, and **Target** representing the project, folder, or organization to scan, then click **Next**.
5. Use the **Object Type** drop-down list to select the scanner's scope, and click **Finish**.

## Run a Scan

1. Log in to the Akeyless Console, and go to **Products > Identity & Secrets Intelligence > Scanners**.
2. Click the GCP scanner.
3. Click **Start Scan**.

Once the scan completes, results appear in **Inventory** for review.