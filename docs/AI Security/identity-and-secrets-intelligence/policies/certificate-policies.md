---
title: Certificate Policies
deprecated: false
hidden: false
metadata:
  robots: index
---
Certificate Policies evaluate every certificate in your Inventory for lifecycle risk and cryptographic strength. When a certificate matches a policy's condition, it's surfaced as a finding in **Dashboard** and **Inventory**, with a severity that reflects how urgently it needs attention.

## Available Certificate Policies

Identity & Secrets Intelligence currently ships the following built-in Certificate Policies:

| Policy                          | Severity | What It Flags                                                                                                                                                                                                                                                                                                                                                                                                  |
| ------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Certificate Expired**         | High     | The certificate has already expired                                                                                                                                                                                                                                                                                                                                                                            |
| **Certificate About to Expire** | High     | The certificate is due to expire within the next 30 days                                                                                                                                                                                                                                                                                                                                                       |
| **Wildcard Certificate Usage**  | High     | The certificate is a wildcard certificate                                                                                                                                                                                                                                                                                                                                                                      |
| **Weak Algorithm**              | High     | The certificate uses a weak or deprecated cryptographic algorithm, such as SHA-1, MD5, or a small RSA key size                                                                                                                                                                                                                                                                                                 |
| **Excessive Validity Period**   | Medium   | The certificate's validity period exceeds CA/Browser Forum guidance (more than 398 days)                                                                                                                                                                                                                                                                                                                       |
| **Not Quantum Ready**           | Low      | The certificate's signature algorithm isn't resistant to quantum computing. Any named algorithm is flagged unless it's a post-quantum algorithm (such as ML-DSA, SLH-DSA, XMSS, LMS/HSS, or a hybrid classical+post-quantum) this includes RSA, ECDSA, ECC, Ed25519, DSA, and other classical algorithms. Certificates with no signature algorithm, or an algorithm the scanner can't identify, aren't flagged |

### What's Next

- [Policies](doc:policies)
- [Secret Policies](doc:secret-policies)
- [Identity Policies](doc:identity-policies)
- [Key Policies](doc:key-policies)
- [Post-Quantum Readiness Policies](doc:post-quantum-readiness-policies)
