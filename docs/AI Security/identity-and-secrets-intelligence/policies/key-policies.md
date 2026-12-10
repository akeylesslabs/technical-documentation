---
title: Key Policies
deprecated: false
hidden: true
metadata:
  robots: index
---
Encryption keys protect your most sensitive data, but a key with no owner, rotation turned off, or a policy that lets anyone use it puts all of that data at risk. Key Policies encode key-management best practices, so every customer-managed key in AWS KMS, Google Cloud KMS, Azure Key Vault (including Managed HSM), and Akeyless is judged against the same bar, and each finding shows the key's blast radius: the resources it protects.

## Available Key Policies

Identity & Secrets Intelligence currently ships the following built-in Key Policies:

| Policy                                  | Severity                                              | What It Flags                                                                                                     | Applies To                |
| --------------------------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ | -------------------------- |
| **Public Access via Key Policy**        | Critical                                              | A key policy or IAM binding that lets any principal use the key                                                   | AWS, GCP                  |
| **Key Scheduled for Deletion**          | High, Critical when the key protects at least one resource | A key, or its current version, scheduled for deletion, with the deletion date                                     | AWS, Akeyless, GCP, Azure |
| **Orphaned Key**                        | High                                                   | A key with no owner tag, label, or custom field                                                                   | AWS, Akeyless, GCP, Azure |
| **Key Automatic Rotation Disabled**     | High                                                   | A key that supports automatic rotation, with rotation turned off                                                  | AWS, Akeyless, GCP, Azure |
| **Key Rotation Overdue**                | High                                                   | A key whose rotation period, or the age of its current key material, is over 365 days (90 days for GCP)           | AWS, Akeyless, GCP, Azure |
| **Over-Privileged Key**                 | High                                                   | A key that more than 10 identities can use for cryptographic operations                                           | AWS, Akeyless, GCP, Azure |
| **Separation of Duties Violation**      | High                                                   | A single principal that can both administer the key and use it for cryptographic operations                       | AWS, Akeyless, GCP, Azure |
| **Key Expired**                         | High                                                   | A key, or its imported key material, that has already expired                                                     | AWS, Azure                |
| **Key Weak Algorithm**                  | High                                                   | A key that uses RSA under 2048 bits, a weak elliptic curve, or DES, 3DES, or RC4                                  | AWS, Akeyless, GCP, Azure |
| **Cross-Account Access via Key Policy** | Medium                                                 | A key that a principal from another AWS account, or from outside the scanned GCP organization, can use            | AWS, GCP                  |
| **Owner Role on Key Project**           | Medium                                                 | A GCP project, or a parent folder or organization, containing the key that has an Owner role binding              | GCP                       |
| **Unused Key**                          | Medium                                                 | A key that wasn't used for a cryptographic operation in the last 90 days                                          | AWS, Akeyless, GCP, Azure |
| **Key Never Expires**                   | Medium                                                 | An Azure key with no expiration date, or one more than 365 days out                                                | Azure                     |
| **Key Expiring Soon**                   | Medium                                                 | A key, or its imported key material, that expires within the next 30 days                                        | AWS, Azure                |
| **Deletion Protection Weak**            | Medium                                                 | An Azure vault with purge protection or soft delete turned off, or a GCP key whose destroy window is under 30 days | Azure, GCP                |
| **Disabled Key**                        | Low, High when the key protects at least one resource  | A key that has been disabled for 90 days or more                                                                  | AWS, Akeyless, GCP, Azure |
| **Key Missing Metadata**                | Low                                                    | A key with no description and no tags or labels                                                                   | AWS, Akeyless, GCP, Azure |
| **Key Not Quantum Ready**               | Low                                                    | A key that uses RSA, an elliptic curve, or AES-128 instead of a post-quantum algorithm (ML-DSA, ML-KEM) or AES-256 | AWS, Akeyless, GCP, Azure |

Keys created in the last 30 days are not flagged by **Orphaned Key**, **Key Automatic Rotation Disabled**, **Key Rotation Overdue**, **Unused Key**, or **Key Missing Metadata**.

## Remediation

Each finding includes remediation steps for the key's provider, and an Akeyless remediation path: create an Akeyless classic key, attach it to the cloud KMS through [External KMS](https://docs.akeyless.io/docs/external-kms), and govern the key's owner, rotation, access, and audit in Akeyless. Resources that use the current key must be re-pointed to the new key or re-encrypted.

<Callout icon="📘" theme="info">
  ### **Keys managed by Akeyless**

  A cloud key is marked **Managed by Akeyless** when it's linked to an Akeyless classic key: an AWS key with imported material from Akeyless, an Azure BYOK key from Akeyless, or a GCP external key whose EKM URI points to Akeyless. On a key marked **Managed by Akeyless**, the **Orphaned Key**, **Key Automatic Rotation Disabled**, **Key Rotation Overdue**, **Unused Key**, **Key Expiring Soon**, **Key Expired**, **Key Never Expires**, and **Key Missing Metadata** policies are evaluated on the Akeyless key that manages it, not on the cloud key. **Public Access via Key Policy**, **Cross-Account Access via Key Policy**, **Over-Privileged Key**, **Separation of Duties Violation**, **Owner Role on Key Project**, **Key Scheduled for Deletion**, and **Deletion Protection Weak** still run on the cloud key, since they depend on the cloud provider's own policy and state.
</Callout>

## What's Next

- [Policies](https://docs.akeyless.io/docs/policies)
- [Secret Policies](https://docs.akeyless.io/docs/secret-policies)
- [Identity Policies](https://docs.akeyless.io/docs/identity-policies)
- [Certificate Policies](https://docs.akeyless.io/docs/certificate-policies)
