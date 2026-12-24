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
| **Public Access via Resource Policy**        | Critical | A resource policy that allows public access to the secret                               | AWS, Akeyless, GCP                            |
| **Critical Blast-Radius Code Secret**        | Critical | A live, hardcoded credential in code that reaches a credential store or control plane   | GitHub and GitLab code secrets                |
| **Live Secret Committed to Code**            | Critical for a public repository, High for a private repository | A working credential found committed to source, in repo history or the current codebase | GitHub and GitLab code secrets                |
| **Live Secret with Contained Reach**         | High     | A working credential committed to code whose impact analysis found its reach contained  | GitHub and GitLab code secrets                |
| **Least Privilege Access Control**           | High     | A secret that's accessible by an unusually large number of entities (more than 10)      | AWS, Akeyless, GCP, Azure, GitHub             |
| **Stale Privileged Secret**                  | High     | A high-privilege secret (more than 10 accessors) that hasn't been used in 90+ days      | AWS, Akeyless, GCP, GitHub                    |
| **Stale Secret**                             | High     | A secret that hasn't been used in the last 90 days                                      | AWS, Akeyless, GCP, GitHub                    |
| **Unused Secret**                            | High     | A secret that has never been used since it was created (minimum age 30 days)            | AWS, Akeyless, GCP, GitHub                    |
| **Orphaned Secret**                          | Medium   | A secret with no identifiable owner or associated application                           | AWS, Akeyless, GCP, Azure, GitHub             |
| **Rotation Overdue**                         | Medium   | A secret that hasn't been rotated in the last 180 days                                  | AWS, Akeyless, GCP, Azure, GitHub             |
| **Automatic Rotation Disabled**              | Medium   | A secret that doesn't have automatic rotation enabled                                   | AWS, Akeyless, GCP, GitHub                    |
| **Cross-Account Access via Resource Policy** | Medium   | A resource policy that allows access from an external account                           | AWS, Akeyless, GCP                            |
| **Missing Metadata**                         | Low      | A secret that lacks tags, labels, or documentation                                      | AWS, Akeyless, GCP, Azure, GitHub, Kubernetes |
| **Excessive Versions**                       | Low      | A secret with more than 10 retained versions                                            | AWS, Akeyless, GCP                            |
| **Unvalidated Secret Pattern in Code**       | Low      | A secret-like pattern found in code that hasn't been validated as a real credential     | GitHub and GitLab code secrets                |
| **Revoked Secret Found in Git History**      | Info     | A revoked or rotated credential that still exists in git history                        | GitHub and GitLab code secrets                |

**Live Secret Committed to Code** is Critical for a public repository, and High for a private one. Internal GitHub and GitLab repositories count as private. If the scanner can't determine a repository's visibility, the finding stays Critical. When findings are sorted by severity, **Critical Blast-Radius Code Secret** findings are ranked above **Live Secret Committed to Code** findings of the same severity.

**Info** findings are shown on the secret, but don't raise its risk score.

### What's Next

- [Policies](doc:policies)
- [Identity Policies](doc:identity-policies)
- [Certificate Policies](doc:certificate-policies)
- [Key Policies](doc:key-policies)
