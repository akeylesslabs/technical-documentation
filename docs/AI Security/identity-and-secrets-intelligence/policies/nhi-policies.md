---
title: NHI Policies
deprecated: false
hidden: false
metadata:
  robots: index
---
A non-human identity (NHI), a service account, API key, workload identity, or automation, usually outlives the person who created it. NHI Policies track who owns each non-human identity and validate that owner against your connected identity providers, so an identity that nobody can account for surfaces as a finding instead of sitting unmonitored in your environment.

## Available NHI Policies

Identity & Secrets Intelligence currently ships the following built-in NHI Policies:

| Policy                    | Severity | What It Flags                                                                                       |
| ------------------------- | -------- | ----------------------------------------------------------------------------------------------------- |
| **Orphaned Owner**        | Critical | A non-human identity whose attributed owner no longer resolves against a connected identity provider  |
| **Orphaned NHI Identity** | Medium   | A non-human identity with no owner or creator attributed                                               |

## How Owner Validation Works

Identity & Secrets Intelligence resolves the owner or creator recorded for each non-human identity against the human identities visible from your connected scanners, for example AWS IAM, Microsoft Entra ID, Google Cloud IAM, GitHub, GitLab, or Akeyless. If that owner no longer resolves, or no owner was ever recorded, the identity surfaces as a finding in Dashboard and Inventory under the matching policy above.

### What's Next

- [Policies](doc:policies)
- [Identity Policies](doc:identity-policies)
- [Secret Policies](doc:secret-policies)
- [Certificate Policies](doc:certificate-policies)
