---
title: Secret Policies
deprecated: false
hidden: false
metadata:
  robots: index
---
Secret hygiene is one of the most common paths to a breach, a stale, over-permissioned, or unrotated secret is exactly the kind of exposure attackers look for. Secret Policies encode what good secret hygiene looks like, so every secret in your environment is judged against the same bar instead of relying on manual review.

## Available Secret Policies

Identity & Secrets Intelligence currently ships the following built-in Secret Policies:

| Policy                                       | Severity | What It Flags                                                                           | Applies To                                    |
| -------------------------------------------- | -------- | --------------------------------------------------------------------------------------- | --------------------------------------------- |
| **Orphaned Secret**                          | Critical | A secret with no identifiable owner or associated application                           | AWS, Akeyless, GCP, Azure, GitHub             |
| **Public Access via Resource Policy**        | Critical | A resource policy that allows public access to the secret                               | AWS, Akeyless, GCP                            |
| **Live Secret Committed to Code**            | Critical | A working credential found committed to source, in repo history or the current codebase | GitHub and GitLab code secrets                |
| **Critical Blast-Radius Code Secret**        | Critical | A live, hardcoded credential in code that reaches a credential store or control plane   | GitHub and GitLab code secrets                |
| **Live Secret with Contained Reach**         | High     | A working credential committed to code whose impact analysis found its reach contained  | GitHub and GitLab code secrets                |
| **Rotation Overdue**                         | High     | A secret that hasn't been rotated in the last 180 days                                  | AWS, Akeyless, GCP, Azure, GitHub             |
| **Automatic Rotation Disabled**              | High     | A secret that doesn't have automatic rotation enabled                                   | AWS, Akeyless, GCP, GitHub                    |
| **Least Privilege Access Control**           | High     | A secret that's accessible by an unusually large number of entities (more than 10)      | AWS, Akeyless, GCP, Azure, GitHub             |
| **Stale Privileged Secret**                  | High     | A high-privilege secret (more than 10 accessors) that hasn't been used in 90+ days      | AWS, Akeyless, GCP, GitHub                    |
| **Unused Secret**                            | Medium   | A secret that has never been used since it was created (minimum age 30 days)            | AWS, Akeyless, GCP, GitHub                    |
| **Stale Secret**                             | Medium   | A secret that hasn't been used in the last 90 days                                      | AWS, Akeyless, GCP, GitHub                    |
| **Cross-Account Access via Resource Policy** | Medium   | A resource policy that allows access from an external account                           | AWS, Akeyless, GCP                            |
| **Revoked Secret Found in Git History**      | Medium   | A revoked or rotated credential that still exists in git history                        | GitHub and GitLab code secrets                |
| **Missing Metadata**                         | Low      | A secret that lacks tags, labels, or documentation                                      | AWS, Akeyless, GCP, Azure, GitHub, Kubernetes |
| **Excessive Versions**                       | Low      | A secret with more than 10 retained versions                                            | AWS, Akeyless, GCP                            |
| **Unvalidated Secret Pattern in Code**       | Low      | A secret-like pattern found in code that hasn't been validated as a real credential     | GitHub and GitLab code secrets                |

## Dynamic Secrets

The [Akeyless Scanner](doc:akeyless-scanner) discovers dynamic secrets as placeholder nodes with no stored value, rotation schedule, or version history. Policies that depend on those properties don't run against them. Only these six policies evaluate a dynamic secret, and three of them are redefined for it:

| Policy                              | Applies as-is, or redefined for dynamic secrets                                                                                                                                             |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Orphaned Secret**                 | As-is: flags a dynamic secret with no owner tag or custom field.                                                                                                                             |
| **Missing Metadata**                | As-is: flags a dynamic secret with no description or tags.                                                                                                                                   |
| **Least Privilege Access Control**  | As-is, but the fix text focuses on narrowing which identities can generate credentials from the dynamic secret, instead of telling you to rotate it or move it to a dynamic secret.         |
| **Unused Secret**                   | Redefined: "used" means a credential was generated from the dynamic secret, so this flags one that has never generated a credential.                                                         |
| **Stale Secret**                    | Redefined: flags a dynamic secret that hasn't generated a credential in the last 90 days. The fix text doesn't tell you to rotate or update the secret.                                      |
| **Stale Privileged Secret**         | Inherits the Stale Secret and Least Privilege Access Control redefinitions above, since it combines both.                                                                                    |

### What's Next

- [Policies](doc:policies)
- [Identity Policies](doc:identity-policies)
- [Certificate Policies](doc:certificate-policies)
