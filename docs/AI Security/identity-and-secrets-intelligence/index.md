---
title: Identity & Secrets Intelligence
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
---
Akeyless Identity & Secrets Intelligence provides centralized discovery, risk assessment, and remediation support for identities, secrets, certificates, and encryption keys across cloud accounts, Kubernetes clusters, GitHub, and Akeyless environments. It scans connected sources and evaluates discovered assets against security policies to identify policy violations and security risks, including exposed secrets, excessive privileges, and certificate lifecycle issues. Findings include risk severity and contextual relationships between affected assets and connected resources, enabling security teams to assess the potential blast radius of a compromise, understand downstream impact, and prioritize remediation. By combining policy-driven detection, dependency visibility, and remediation guidance, Identity & Secrets Intelligence helps address security gaps and reduce identity- and credential-related exposure.

## How It Works

1. **Discover**: Scanners enumerate every secret, identity, certificate, and encryption key across a connected environment.
2. **Evaluate**: Policies assess that inventory against built-in rules for secret hygiene, identity privilege, certificate lifecycle risk, and key management.
3. **Remediate**: Any object in violation surfaces as a finding in Inventory. Its **Security Graph** tab maps the roles, identities, and resources connected to that finding, and its **Remediate** tab, including **AI-Powered Remediation**, provides the fix.

## Key Features

* Continuous discovery of secrets, identities, certificates, and encryption keys across connected environments
* Built-in policies covering secret hygiene, identity privilege, certificate lifecycle risk, and key management
* Graph-based investigation of related objects and blast radius
* AI-powered remediation assistance on individual findings
* Dashboard with security posture, trends, and status indicators to prioritize investigation and remediation

## Supported Environments

AWS, Azure, GCP, GitHub, GitLab, Kubernetes, Anthropic (Claude), and Akeyless itself.

## Access And Availability

Before you can use Identity & Secrets Intelligence, confirm the following:

* The account has the Identity and Secrets Intelligence feature enabled.
* The user is account admin, or has an [Access Role](doc:rbac) with Identity & Secrets Intelligence administrative rule set to `scoped` or `all`.

To set up an Access Role for ISI, run the following commands:

1. Create a new Access Role:

   ```shell
   akeyless create-role \
     --name <role-name> \
     --isi-access <scoped|all>
   ```

   Where:

   * `--name`: the name of the Access Role to create.
   * `--isi-access`: the level of ISI administrative access to grant the role, `scoped` or `all`.
2. Associate the Role with an [Authentication Methods](doc:access-and-authentication-methods) Auth Method:
   ```shell
   akeyless update-auth-method-access \
     -n <auth-method-name> \
     --new-access-rules </path/to/role>
   ```
   Where:
   * `-n`: the Auth Method to associate with the role.
   * `--new-access-rules`: the path of the Access Role to associate.

## Operational Views

Use these views to explore the product from high-level posture down to specific remediation actions:

| View                     | Purpose                                                                                                                                                                                                                                                                 |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Dashboard**            | trends, top 5 issues to address first, and Scanners Overview.                                                                                                                                                                                                           |
| Inventory                | Drill into findings by type, status, and severity. Export findings in `CSV` or `JSON` format, open finding surfacing why it matters, a graph of related objects and blast radius, and remediation steps, including AI-powered investigation and remediation assistance. |
| [Scanners](doc:scanners) | Manage scanners and review scan history and details.                                                                                                                                                                                                                    |
| [Policies](doc:policies) | Review policy scope and status.                                                                                                                                                                                                                                         |

## Encryption Keys

Identity & Secrets Intelligence inventories customer-managed encryption keys as their own object type, next to secrets, certificates, and identities, and evaluates them against [Key Policies](doc:key-policies).

| Source       | Keys discovered                                                                    |
| ------------ | ---------------------------------------------------------------------------------- |
| **AWS**      | AWS KMS keys in the region set on the AWS Target, including multi-Region replicas  |
| **GCP**      | Cloud KMS keys in the scanned project, folder, or organization                     |
| **Azure**    | Azure Key Vault keys in the scanned subscription, including soft-deleted keys      |
| **Akeyless** | Classic keys and DFC keys                                                          |

**Keys** is an opt-in object type. An existing scanner scans keys only after you add **Keys** to its **Object Type** scope.

For each key, Inventory shows its state, algorithm, rotation settings, owner, last use where the provider records it, who can administer and use it in the **Security Graph**, and its **protected resources**: how many resources the key encrypts, with the first 50 names. A disabled key that still protects resources is raised to a higher severity, because the data it protects can't be read.

* **Provider-managed keys**: AWS managed keys, Azure Key Vault keys created for a certificate, and the Akeyless account default key are listed in Inventory but not scored.
* **Managed by Akeyless**: An AWS or GCP key attached to an Akeyless classic key through [External KMS](https://docs.akeyless.io/docs/external-kms) is marked **Managed by Akeyless** and links to the Akeyless key. Its owner, rotation, expiry, usage, and metadata policies are evaluated on the Akeyless key instead of the cloud key.
* **Evaluation status**: When the scanner can list a key but can't read all of it, the key is kept and marked **Partially Evaluated** or **Not Evaluated**, and the checks that didn't run are listed on the key. A check that didn't run never raises a finding.

## Next Steps

* [Scanners](doc:scanners) for scanner setup
* [Policies](doc:policies) for view policies
* [Key Policies](doc:key-policies) for the policies that evaluate encryption keys
