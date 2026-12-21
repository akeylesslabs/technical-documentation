---
title: Overview
slug: certificate-lifecycle-management
excerpt: 'Post-quantum ready certificate lifecycle management: issue, store, discover, provision, renew, and revoke certificates.'
deprecated: false
hidden: false
metadata:
  title: 'Certificate Lifecycle Management Overview | Akeyless'
  description: 'Akeyless Certificate Lifecycle Management (CLM) is post-quantum ready. Build certificate authorities and issue certificates with ML-DSA keys, and manage the full certificate lifecycle.'
  robots: index
next:
  description: ''
---
Akeyless Certificate Lifecycle Management (CLM) creates, stores, discovers, provisions, renews, and revokes digital certificates from one place. Certificates secure communication, prove identity, and build trust between systems. Akeyless CLM manages them through their whole life, and lowers the risk of an expired or forgotten certificate.

Akeyless CLM is ready for post-quantum cryptography (PQC). A private certificate authority (CA) in Akeyless can sign with an ML-DSA key (NIST FIPS 204), and the certificates that it issues can hold ML-DSA keys as well. The guides in this section use ML-DSA-65 by default wherever it is supported.

## Post-Quantum Ready

A large quantum computer can break the RSA and elliptic-curve (EC) algorithms that most certificates use today. Certificates with a long life, such as CA certificates, are the first to be at risk, because they must stay trusted for many years.

Akeyless CLM covers the move to post-quantum algorithms in three ways:

* **Issue**: Create a root CA, an intermediate CA, and leaf certificates that are signed with ML-DSA. The signer key is a [Post-Quantum Classic Key](https://docs.akeyless.io/docs/post-quantum-classic-keys) of type `MLDSA44`, `MLDSA65`, or `MLDSA87`.
* **Find**: [Certificate Discovery](https://docs.akeyless.io/docs/certificate-discovery) builds an inventory of the certificates in use. Identity Security Intelligence (ISI) flags every certificate that is [Not Quantum Ready](https://docs.akeyless.io/docs/certificate-policies) and every key that is [Not Quantum Ready](https://docs.akeyless.io/docs/key-policies).
* **Replace**: Issue a new certificate from an ML-DSA issuer, [provision](https://docs.akeyless.io/docs/certificate-provisioning) it to its target, and [revoke](https://docs.akeyless.io/docs/certificate-revocation-list) the old one. RSA and EC issuers keep working next to ML-DSA issuers, so each system can move when it is ready.

See [Post-Quantum Cryptography in CLM](https://docs.akeyless.io/docs/clm-post-quantum-cryptography) for the supported algorithms, the requirements, and the features that still need RSA or EC keys.

## The Certificate Lifecycle

| Stage | What Akeyless Does | Guide |
| --- | --- | --- |
| Build a CA | Creates root and intermediate CAs. The signer keys stay inside Akeyless. | [Certificate Authorities](https://docs.akeyless.io/docs/certificate-authorities) |
| Issue | Issues certificates from a private CA, from a public CA, or over the ACME and SCEP protocols. | [PKI Certificate Issuer](https://docs.akeyless.io/docs/ssh-and-pkitls-certificates), [Public CA](https://docs.akeyless.io/docs/public-ca), [ACME Server](https://docs.akeyless.io/docs/acme-server), [SCEP Server](https://docs.akeyless.io/docs/scep-server) |
| Store | Keeps certificates and their private keys as encrypted items, with versions and expiration events. | [Certificate Storage](https://docs.akeyless.io/docs/certificate-storage) |
| Discover | Scans hosts and networks, and adds the certificates that it finds to the inventory. | [Certificate Discovery](https://docs.akeyless.io/docs/certificate-discovery) |
| Provision | Delivers certificates to servers, load balancers, and cloud services. | [Certificate Provisioning](https://docs.akeyless.io/docs/certificate-provisioning) |
| Renew | Renews certificates before they expire, by hand or automatically. | [Certificate Renewal](https://docs.akeyless.io/docs/certificate-renewal) |
| Revoke | Revokes certificates and publishes a certificate revocation list (CRL). | [Certificate Revocation](https://docs.akeyless.io/docs/certificate-revocation-list) |
| Use | Uses certificates for workload authentication, `kubectl` access, and code signing. | [Certificate Authentication PKI](https://docs.akeyless.io/docs/certificate-authentication-pki), [kubectl Access](https://docs.akeyless.io/docs/kubectl-access), [Signing Tools](https://docs.akeyless.io/docs/signing-tools) |

## Where to Start

* To issue a first post-quantum certificate in a few minutes, follow the [CLM Quick Start](https://docs.akeyless.io/docs/clm-quick-start).
* To plan a CA hierarchy, read [Certificate Authorities](https://docs.akeyless.io/docs/certificate-authorities).
* To check what works with ML-DSA today, read [Post-Quantum Cryptography in CLM](https://docs.akeyless.io/docs/clm-post-quantum-cryptography).
* To set up certificate-based login for workloads, follow [Certificate Authentication PKI](https://docs.akeyless.io/docs/certificate-authentication-pki).

## Key Protection and Access Control

Akeyless CLM does not depend on an external key management service. The keys that sign certificates are managed inside the Akeyless Platform:

* A [DFC Key](https://docs.akeyless.io/docs/encryption-keys) is an RSA key that never exists in one piece.
* A [Classic Key](https://docs.akeyless.io/docs/classic-keys) is stored encrypted and is used through an Akeyless Gateway. ML-DSA keys are Classic Keys.

Akeyless works with a wide range of [Authentication Methods](https://docs.akeyless.io/docs/access-and-authentication-methods), so a workload does not need a stored secret to request a certificate. [Role-Based Access Control (RBAC)](https://docs.akeyless.io/docs/rbac) decides which identity can use which issuer, and the [PKI Certificate Issuer](https://docs.akeyless.io/docs/ssh-and-pkitls-certificates) decides what a certificate can contain.

The secrets that are used for provisioning can be [rotated](https://docs.akeyless.io/docs/rotated-secrets) automatically. Operations are tracked in the [Audit Logs](https://docs.akeyless.io/docs/audit-logs) and in the [Event Center](https://docs.akeyless.io/docs/event-center), which can send a notice before a certificate expires.

## Command-Line Interface

All CLM operations are grouped under one command, `akeyless clm`:

```shell
akeyless clm create certificate \
--issuer-name /pki/issuers/web \
--key-file-path ./app.key \
--common-name app.example.com
```

The [CLI Reference - Certificates](https://docs.akeyless.io/docs/cli-reference-certificates) page lists every command, and maps each older command, such as `get-pki-certificate`, to its replacement.

## Frequently Asked Questions

### Is Akeyless CLM Ready for Post-Quantum Cryptography?

Yes. A private CA issuer can use an ML-DSA signer key, and it signs both certificates and CRLs with ML-DSA. Leaf certificates can hold ML-DSA keys, and they can be stored, renewed, and revoked like any other certificate.

### Which Post-Quantum Algorithms Are Supported?

ML-DSA (NIST FIPS 204) in three sizes: `MLDSA44`, `MLDSA65`, and `MLDSA87`. The guides use `MLDSA65`.

### What Is Needed to Use ML-DSA?

An Akeyless Gateway, because ML-DSA keys are Classic Keys. An ML-DSA signer key for an issuer needs Gateway version 5.9.0 or later on every Gateway that is connected to the account.

### Can RSA and EC Certificates Still Be Used?

Yes. RSA and EC issuers and certificates work as before, and they can run next to ML-DSA issuers. Some features, such as public CA issuance, SCEP, and OCSP, still need RSA or EC keys. The full list is in [Post-Quantum Cryptography in CLM](https://docs.akeyless.io/docs/clm-post-quantum-cryptography#features-that-need-rsa-or-ec-keys).
