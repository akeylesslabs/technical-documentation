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

## Featured Use Cases

Some of the use cases Identity & Secrets Intelligence covers:

| Use Case                    | What It Finds                                                                           | Details                                                                                          |
| --------------------------- | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| Post-quantum readiness      | Certificates and keys that still use RSA, elliptic-curve, or other classical algorithms | [Post-Quantum Readiness Policies](https://docs.akeyless.io/docs/post-quantum-readiness-policies) |
| AI agent posture            | Agents that are unowned, over-privileged, or running on shared or static credentials    | [AI Agents Policies](https://docs.akeyless.io/docs/ai-agents-policies)                           |
| Secret exposure and hygiene | Exposed, unused, stale, or unrotated secrets                                            | [Secret Policies](https://docs.akeyless.io/docs/secret-policies)                                 |
| Identity privilege          | Over-privileged identities and risky identity configurations                            | [Identity Policies](https://docs.akeyless.io/docs/identity-policies)                             |
| Certificate lifecycle       | Expired, expiring, wildcard, and weak certificates                                      | [Certificate Policies](https://docs.akeyless.io/docs/certificate-policies)                       |
| Encryption key governance   | Public, orphaned, unrotated, and weak keys                                              | [Key Policies](https://docs.akeyless.io/docs/key-policies)                                       |

This isn't a full list. See [Policies](https://docs.akeyless.io/docs/policies) for every built-in policy.

## Supported Environments

AWS, Azure, GCP, GitHub, GitLab, Atlassian, Kubernetes, Anthropic (Claude), and Akeyless itself.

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
   akeyless assoc-role-am \
     --am-name <auth-method-name> \
     --role-name <role-name>
   ```
   Where:
   * `--am-name`: the Auth Method to associate with the role.
   * `--role-name`: the path of the Access Role to associate.

## Operational Views

Use these views to explore the product from high-level posture down to specific remediation actions:

| View                     | Purpose                                                                                                                                                                                                                                                                 |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Dashboard**            | trends, top 5 issues to address first, and Scanners Overview.                                                                                                                                                                                                           |
| Inventory                | Drill into findings by type, status, and severity. Export findings in `CSV` or `JSON` format, open finding surfacing why it matters, a graph of related objects and blast radius, and remediation steps, including AI-powered investigation and remediation assistance. |
| [Scanners](doc:scanners) | Manage scanners and review scan history and details.                                                                                                                                                                                                                    |
| [Policies](doc:policies) | Review policy scope and status.                                                                                                                                                                                                                                         |

## Next Steps

* [Scanners](doc:scanners) for scanner setup
* [Policies](doc:policies) for view policies