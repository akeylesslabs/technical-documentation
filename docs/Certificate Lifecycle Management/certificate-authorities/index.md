---
title: Certificate Authorities
slug: certificate-authorities
excerpt: 'Plan and build root and intermediate certificate authorities, with post-quantum or classical keys.'
deprecated: false
hidden: false
metadata:
  title: 'Certificate Authorities | Akeyless'
  description: 'How to plan and build a private certificate authority hierarchy in Akeyless: signer keys, root and intermediate issuers, ML-DSA and RSA options, and the commands for each step.'
  robots: index
next:
  description: ''
---
Akeyless can act as a private certificate authority (CA). A CA in Akeyless is made of two items:

* A **signer key**: The private key of the CA, together with its CA certificate. The key stays inside Akeyless.
* A **PKI certificate issuer**: The rules for the certificates that the key signs, such as the allowed names, the validity period, and the key usage.

This page explains how to choose the key type and the hierarchy, and points to the guide for each way to build a CA.

## Chain of Trust

A chain of trust is a hierarchy of certificates, where each certificate is signed by the one above it:

* **Root CA**: The top of the chain. Its certificate is self-signed, and it signs intermediate CA certificates.
* **Intermediate CA**: Signed by the root CA, or by another intermediate CA. It signs leaf certificates.
* **Leaf certificate**: The certificate that an application, a server, or a workload uses.

![Illustration of a certificate chain: a root CA signs an intermediate CA, and the intermediate CA signs leaf certificates](https://files.readme.io/61741a52fb97a98d5eacb4c17b807b6ca1b9a75a504e506af7e9c6c6b67dfcaf-Akeyless_Certificate-Chain.png)

Leaf certificates are issued from an intermediate CA, so the root CA key is used only a few times in its life. If an intermediate CA must be replaced, the root CA and everything that trusts it stay in place.

## Choose the Signer Key Type

| Signer Key | Algorithms | Post-Quantum | Notes |
| --- | --- | --- | --- |
| [Classic Key](https://docs.akeyless.io/docs/classic-keys) with ML-DSA | `MLDSA44`, `MLDSA65`, `MLDSA87` | Yes | Recommended for new hierarchies. Needs a Gateway, version 5.9.0 or later. |
| [DFC Key](https://docs.akeyless.io/docs/encryption-keys) | `RSA2048`, `RSA3072`, `RSA4096` | No | The key never exists in one piece. Needed for SCEP and for `clm create intermediate-ca-issuer`. |
| Classic Key with RSA or elliptic curve (EC) | RSA and EC types | No | Needs a Gateway. |

An account can hold all three at the same time. A common setup is a new ML-DSA hierarchy for systems that can read ML-DSA certificates, next to an RSA hierarchy for the systems that cannot yet.

See [Post-Quantum Cryptography in CLM](https://docs.akeyless.io/docs/clm-post-quantum-cryptography) for the full list of what works with ML-DSA.

> ℹ️ **Note:**
>
> To use a Classic Key as the signer key of an issuer, **Classic** must be enabled as an allowed **Protection Key Type** in the account: **Account Settings** > **Key Management** > **Protection Key type**.

## Ways to Build a CA

| Goal | Guide | Commands | Key Types |
| --- | --- | --- | --- |
| A post-quantum root CA and a first certificate | [CLM Quick Start](https://docs.akeyless.io/docs/clm-quick-start) | `clm create signer-key`, `clm create root-ca-issuer` | ML-DSA |
| A post-quantum root and intermediate CA, step by step | [Build Your Chain of Trust - Manual Guide](https://docs.akeyless.io/docs/ca-chain-of-trust-manually) | `clm create signer-key`, `clm create root-ca-issuer`, `clm create csr`, `clm create certificate`, `clm update certificate`, `clm link issuer` | ML-DSA, RSA, EC |
| A root and intermediate CA in one command | [Build Your Chain of Trust](https://docs.akeyless.io/docs/build-your-chain-of-trust) | `clm create chain-of-trust` | ML-DSA, RSA, EC |
| A root CA or an intermediate CA in one command each | [CLI Reference - Certificates](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-root-ca-issuer) | `clm create root-ca-issuer`, `clm create intermediate-ca-issuer` | ML-DSA, RSA, EC for a root CA. RSA for an intermediate CA. |
| An issuer that uses a public CA | [Public CA](https://docs.akeyless.io/docs/public-ca) | `clm create external-ca-issuer` | RSA, EC |

## Design Guidelines

* **Keep the root CA for CA certificates only**: Let the root issuer sign intermediate CA certificates, and issue leaf certificates from an intermediate issuer.
* **Limit the path length**: Set the path length of each CA certificate to the number of CA levels that are allowed below it. A root with one intermediate level needs a path length of 1 on the root certificate and 0 on the intermediate certificate.
* **Plan the validity periods**: A certificate should not be valid for longer than the CA certificate that signed it. Give the root the longest period, the intermediate a shorter one, and leaf certificates the shortest.
* **Limit access with RBAC**: Give the permission to use the root issuer to very few identities. Workloads need access only to the issuer that signs their leaf certificates. See [Role-Based Access Control](https://docs.akeyless.io/docs/rbac).
* **Separate issuers by use**: Use one issuer for each purpose, for example one for server certificates and one for client authentication, so that each has its own rules.
* **Publish revocation data**: Enable a certificate revocation list (CRL) on each issuer. See [Certificate Revocation](https://docs.akeyless.io/docs/certificate-revocation-list).

## Inspect a CA

Show an issuer, with the certificate chain up to the root:

```shell
akeyless clm get issuer \
--name /pki/pqc/intermediate-issuer \
--include-chain true
```

Show the CRL, OCSP, and ACME addresses of an issuer:

```shell
akeyless clm get issuer \
--name /pki/pqc/intermediate-issuer \
--show-endpoints true
```

List the issuers in a folder:

```shell
akeyless clm list issuer \
--path /pki/pqc
```

## Related Resources

* [PKI Certificate Issuer](https://docs.akeyless.io/docs/ssh-and-pkitls-certificates): The issuer settings, and how to issue certificates.
* [Issuers](https://docs.akeyless.io/docs/issuers): The Issuers tab in the Akeyless Console.
* [Certificate Authentication PKI](https://docs.akeyless.io/docs/certificate-authentication-pki): A CA hierarchy for workload authentication.
