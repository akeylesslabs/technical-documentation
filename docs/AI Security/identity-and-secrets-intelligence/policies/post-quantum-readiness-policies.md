---
title: Post-Quantum Readiness Policies
deprecated: false
hidden: false
metadata:
  robots: index
---
A quantum computer that is large enough can break RSA and elliptic-curve cryptography, the algorithms that protect most certificates and keys today. Post-Quantum Readiness Policies bring together every finding that flags a certificate or key which isn't yet using a post-quantum-resistant algorithm, so you can see your organization's quantum-readiness posture in one place instead of checking each object type separately.

## Available Post-Quantum Readiness Policies

Identity & Secrets Intelligence currently ships the following built-in Post-Quantum Readiness Policies:

| Policy                     | Severity | What It Flags                                                                                                                                                                                                                                                                                                                                                             | Applies To                |
| --------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- |
| **Key Not Quantum Ready**   | Low      | A key that uses RSA, an elliptic curve, or AES-128 instead of a post-quantum algorithm (ML-DSA, ML-KEM) or AES-256                                                                                                                                                                                                                                                       | AWS, Akeyless, GCP, Azure   |
| **Not Quantum Ready**       | Low      | The certificate's signature algorithm isn't resistant to quantum computing. Any named algorithm is flagged unless it's a post-quantum algorithm (such as ML-DSA, SLH-DSA, XMSS, LMS/HSS, or a hybrid classical+post-quantum), this includes RSA, ECDSA, ECC, Ed25519, DSA, and other classical algorithms. Certificates with no signature algorithm, or an algorithm the scanner can't identify, aren't flagged | Certificates                |

These policies also appear under their own object type: **Key Not Quantum Ready** on [Key Policies](doc:key-policies), and **Not Quantum Ready** on [Certificate Policies](doc:certificate-policies).

## Remediation

Move the key or certificate to a post-quantum algorithm. For keys, see [Post-Quantum Classic Keys](doc:post-quantum-classic-keys) for the supported ML-DSA and ML-KEM key types. For certificates, see [Post-Quantum Cryptography in CLM](doc:clm-post-quantum-cryptography) to build a certificate authority and issue certificates with ML-DSA keys.

## What's Next

- [Policies](doc:policies)
- [Secret Policies](doc:secret-policies)
- [Identity Policies](doc:identity-policies)
- [Certificate Policies](doc:certificate-policies)
- [Key Policies](doc:key-policies)
