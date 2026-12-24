---
title: Key Policies
deprecated: false
hidden: false
metadata:
  robots: index
---
Encryption keys protect your most sensitive data, but a key with no owner, rotation turned off, or a policy that lets anyone use it puts all of that data at risk. Key Policies encode key-management best practices, so every customer-managed key in AWS KMS, Google Cloud KMS, Azure Key Vault, and Akeyless is judged against the same bar.

## Available Key Policies

Identity & Secrets Intelligence currently ships the following built-in Key Policies:

| Policy                                  | Severity                                              | What It Flags                                                                                                                                         | Applies To                |
| --------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- |
| **Public Access via Key Policy**        | Critical                                              | A key policy or IAM binding that lets any principal use the key                                                                                       | AWS, GCP                  |
| **Orphaned Key**                        | High                                                  | A key with no owner tag, label, or custom field                                                                                                       | AWS, Akeyless, GCP, Azure |
| **Key Automatic Rotation Disabled**     | High                                                  | A key that supports automatic rotation, with rotation turned off                                                                                      | AWS, Akeyless, GCP, Azure |
| **Key Rotation Overdue**                | High                                                  | A key whose rotation period, or the age of its current key material, is over 365 days (90 days for GCP)                                               | AWS, Akeyless, GCP, Azure |
| **Over-Privileged Key**                 | High                                                  | A key that more than 10 identities can use for cryptographic operations                                                                               | AWS, Akeyless             |
| **Separation of Duties Violation**      | High                                                  | A single principal that can both administer the key and use it for cryptographic operations                                                           | AWS, Akeyless, GCP, Azure |
| **Key Weak Algorithm**                  | High                                                  | A key that uses RSA under 2048 bits, a weak elliptic curve, or DES, 3DES, or RC4                                                                      | AWS, Akeyless, GCP, Azure |
| **Cross-Account Access via Key Policy** | Medium                                                | A key that a principal from another AWS account, outside the scanned GCP organization, or from another Microsoft Entra tenant can use                 | AWS, GCP, Azure           |
| **Unused Key**                          | Medium                                                | A key that wasn't used for a cryptographic operation in the last 90 days                                                                              | AWS, Azure                |
| **Key Expiring Soon**                   | Medium                                                | A key, or its imported key material, that expires within the next 30 days                                                                             | AWS, Azure                |
| **Disabled Key**                        | Low, High when the key protects at least one resource | A key that has been disabled for 90 days or more                                                                                                      | AWS, Akeyless, GCP, Azure |
| **Key Missing Metadata**                | Low                                                   | A key with no description and no tags or labels                                                                                                       | AWS, Akeyless, GCP, Azure |
| **Key Not Quantum Ready**               | Low                                                   | A key that uses RSA, an elliptic curve, or AES-128 instead of a post-quantum algorithm (ML-DSA, ML-KEM) or AES-256                                    | AWS, Akeyless, GCP, Azure |
| **Key Scheduled for Deletion**          | Info                                                  | A key scheduled for deletion, with the deletion date                                                                                                  | AWS, Akeyless, GCP, Azure |
| **Key Expired**                         | Info                                                  | A key, or its imported key material, that has already expired                                                                                        | AWS, Azure                |

**Info** findings are shown on the key, but don't raise its risk score.

Keys created in the last 90 days are not flagged by **Orphaned Key**, **Key Automatic Rotation Disabled**, **Key Rotation Overdue**, **Unused Key**, or **Key Missing Metadata**.

## Remediation

Each finding includes remediation steps for the key's provider, and an Akeyless remediation path: create an Akeyless classic key, attach it to the cloud KMS through [External KMS](https://docs.akeyless.io/docs/external-kms), and govern the key's owner, rotation, access, and audit in Akeyless. Resources that use the current key must be re-pointed to the new key or re-encrypted.

<Callout icon="📘" theme="info">
  ### **Keys managed by Akeyless**

  On an AWS or GCP key marked **Managed by Akeyless**, the **Orphaned Key**, **Key Automatic Rotation Disabled**, **Key Rotation Overdue**, **Unused Key**, **Key Expiring Soon**, **Key Expired**, and **Key Missing Metadata** policies are evaluated on the Akeyless key that manages it, not on the cloud key.
</Callout>

## What's Next

- [Policies](https://docs.akeyless.io/docs/policies)
- [Secret Policies](https://docs.akeyless.io/docs/secret-policies)
- [Identity Policies](https://docs.akeyless.io/docs/identity-policies)
- [Certificate Policies](https://docs.akeyless.io/docs/certificate-policies)
- [Post-Quantum Readiness Policies](https://docs.akeyless.io/docs/post-quantum-readiness-policies)