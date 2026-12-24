---
title: Atlassian Scanner
deprecated: false
hidden: false
metadata:
  robots: index
---
The Atlassian Scanner is a native scanner type that inspects a connected Atlassian site, Jira and Confluence, discovering credentials hardcoded in issues, pages, comments, and attachments, along with whether each credential still works. Each discovered object is evaluated against Identity & Secrets Intelligence security policies, which assess its risk posture and surface the resulting findings for review.

## What the Atlassian Scanner Discovers

The Atlassian Scanner is a code scanner, like the [GitHub](doc:github-scanner) and [GitLab](doc:gitlab-scanner) Scanners, except it finds credentials pasted into Jira and Confluence content instead of committed to source code:

* **Hardcoded credentials in Jira**: Issue content, including fields and comments, across every project in scope, plus the site's Jira Automation rules when an **Automation API Key** is configured on the [Atlassian Target](doc:atlassian-target).
* **Hardcoded credentials in Confluence**: Page content across every space in scope.
* **Attachments**: Image and PDF attachments on Jira issues and Confluence pages are scanned as well. Text is extracted from PDFs, and both image and PDF content is also read with OCR.
* **Validation status**: Whether each credential still authenticates, has been revoked or rotated, or could not be validated.
* **Cloud identity correlation**: A validated AWS, GCP, or Azure credential is linked in the Security Graph to the same identity discovered by the matching [AWS](doc:aws-scanner), [GCP](doc:gcp-scanner), or [Azure](doc:azure-scanner) Scanner.

A scanner scans the Jira projects and Confluence spaces of the site referenced by its [Atlassian Target](doc:atlassian-target). Use the **Include** and **Exclude** lists, set separately for Jira projects and Confluence spaces, to limit a scan to specific projects or spaces, as described in [Create an Atlassian Scanner in the Akeyless Console](doc:atlassian-scanner#create-an-atlassian-scanner-in-the-akeyless-console) below. Leave both lists empty to scan every project and space the Target's credential can access.

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  If you also scan that cloud account with the [AWS](doc:aws-scanner), [GCP](doc:gcp-scanner), or [Azure](doc:azure-scanner) Scanner, both scanners link to the same identity. The Atlassian finding then shows what the leaked credential grants: the identity's permissions and the resources it can access, as discovered by that scanner. Without the cloud scanner, the identity is shown by name only.
</Callout>

## Prerequisites

* An Akeyless account with the Identity & Secrets Intelligence license.
* A deployed and connected [Akeyless Gateway](doc:gateway-overview).
* A Gateway with [Akeyless AI Insights](doc:akeyless-ai-insight) configured.
* Outbound HTTPS access from the Gateway to the Atlassian site, Cloud or Data Center.
* An [Atlassian Target](doc:atlassian-target) holding the credential that will scan the site.
* The credential used by the Target granted the access listed under [Required Atlassian Permissions](doc:atlassian-scanner#required-atlassian-permissions) below.
* Access to configure and run the scanner, granted via:
  1. `Manage ISI Scanners` or `Admin` [Gateway Permission](doc:gateway-access-permissions-reference).
  2. `Identity & Secrets Intelligence` [Administrative Rule](doc:rbac#administrative-rules) set to `Scoped` or `All`.
  3. `List` permission on the Atlassian Target.

## Required Atlassian Permissions

What the scan needs from the credential depends on the credential type configured on the [Atlassian Target](doc:atlassian-target):

| Credential                                             | Scanning requires                                                                                                                                          |
| ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Atlassian Cloud OAuth 2.0 service account                | Scopes `read:jira-work` for Jira, and `read:page:confluence` for Confluence. Connecting also requires a `read:jira-user` scope and `read:space:confluence`. |
| Atlassian Cloud user API token or service account API token | No individual scopes. The scan sees whatever the underlying account can see.                                                                                 |
| Data Center personal access token                       | No individual scopes. The scan sees whatever the underlying account can see.                                                                                 |

Regardless of credential type, the underlying account also needs:

* Jira product access, and Confluence's **Can use** global permission.
* **Browse Projects** permission on each Jira project in scope, and permission to view each Confluence space in scope.

For full coverage, use a Jira administrator and Confluence administrator account. A narrower account still works for the projects and spaces it can browse or view.

### If Access Is Missing

| Situation                                                                                 | Result                                                                             |
| ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| The token is invalid or expired, or (Cloud OAuth) missing a required scope                   | The scan fails, reported as the Atlassian token being invalid or expired              |
| (Cloud) The credential has no access to Confluence                                           | The scan fails, reported as the Atlassian credentials having no access to Confluence |
| The credential cannot browse a specific Jira project, or view a specific Confluence space | That project or space returns no findings. No error is raised.                        |
| No **Automation API Key** is configured on the Target                                       | Jira Automation rules are reported as not read                                        |

## Create an Atlassian Scanner in the Akeyless Console

Atlassian scanners are created and run from the Akeyless Console. The Atlassian Target can be created from the Console or the CLI, as described in [Atlassian Target](doc:atlassian-target).

1. Log in to the Akeyless Console, and go to **Products > Identity & Secrets Intelligence > Scanners**.
2. Click **New**, and select the scanner type **Atlassian**, then click **Next**.
3. Define a **Name** for the scanner.
4. Select the **Gateway** that will execute the scans, and the **Target** representing the Atlassian site to scan.
5. Optionally, enter **Include** or **Exclude** lists of Jira projects and Confluence spaces to limit the scan's scope. Leave them blank to scan every project and space the Target's credential can access. Click **Finish**.

## Run a Scan

1. Log in to the Akeyless Console, and go to **Products > Identity & Secrets Intelligence > Scanners**.
2. Click the Atlassian scanner.
3. Click **Start Scan**.

Once the scan completes, results appear in **Inventory** for review. Access gaps that do not fail the scan, such as a project the credential cannot browse, appear in the scan details.

## Atlassian Findings and Policies

Atlassian findings are evaluated against the same Identity & Secrets Intelligence policies for credentials committed to code as the GitHub and GitLab Scanners:

- Live Secret Committed to Code
- Critical Blast-Radius Code Secret
- Live Secret with Contained Reach
- Revoked Secret Found in Git History
- Unvalidated Secret Pattern in Code

For more information, see [Secret Policies](doc:secret-policies).

Secret lifecycle policies such as Unused Secret, Stale Secret, and Rotation Overdue do not apply to Atlassian findings, because they describe secrets held in a managed secret store rather than values pasted into an issue or page.
