---
title: Post-Quantum Cryptography in CLM
excerpt: 'Build certificate authorities and issue certificates with ML-DSA keys.'
deprecated: false
hidden: false
metadata:
  title: 'Post-Quantum Cryptography in CLM | Akeyless'
  description: 'How Akeyless Certificate Lifecycle Management supports post-quantum cryptography: ML-DSA signer keys, ML-DSA certificates, requirements, and the features that still need RSA or EC keys.'
  robots: index
next:
  description: ''
---
Akeyless Certificate Lifecycle Management (CLM) supports post-quantum cryptography (PQC). A private certificate authority (CA) can sign certificates and certificate revocation lists (CRLs) with ML-DSA, the digital signature algorithm that NIST standardized in FIPS 204. Leaf certificates can hold ML-DSA keys too.

This page lists the supported algorithms, the requirements, what works with ML-DSA, and what still needs RSA or elliptic-curve (EC) keys.

## Why It Matters for Certificates

A certificate is trusted because of a signature. A quantum computer that is large enough can forge RSA and EC signatures, and then a certificate that is signed with those algorithms can no longer be trusted.

The certificates that live longest are at risk first. A root CA certificate is often valid for ten years or more, so a root that is created today with RSA may still be in use when RSA is no longer safe. Building new CAs with ML-DSA removes that risk for new hierarchies, and RSA and EC hierarchies can keep running next to them until each system is ready to move.

## Supported Algorithms

ML-DSA keys in Akeyless are [Post-Quantum Classic Keys](https://docs.akeyless.io/docs/post-quantum-classic-keys).

| Key Type | Standard | NIST Security Category | Typical Use |
| --- | --- | --- | --- |
| `MLDSA44` | FIPS 204 | 2 | Smaller signatures, where size matters most |
| `MLDSA65` | FIPS 204 | 3 | General use. The guides in this section use this type. |
| `MLDSA87` | FIPS 204 | 5 | The highest security level |

Distributed Fragments Cryptography (DFC) signing keys are RSA keys. A DFC key cannot be an ML-DSA key.

## Requirements

* Akeyless CLI version 1.159.0 or later, for the `akeyless clm` commands.
* An [Akeyless Gateway](https://docs.akeyless.io/docs/gateway-overview). ML-DSA keys are Classic Keys, and Classic Keys are created and used through a Gateway.
* Gateway version 5.9.0 or later on every Gateway that is connected to the account, to use an ML-DSA key as the signer key of a PKI issuer. Post-Quantum Classic Keys in general need version 5.8.0 or later.
* **Classic** must be enabled as an allowed **Protection Key Type** in the account, under **Account Settings** > **Key Management** > **Protection Key type**. This is needed to use any Classic Key as the signer key of an issuer.
* OpenSSL 3.5 or later on the client, only to create or inspect ML-DSA keys and certificates locally.

## What Works with ML-DSA

| Capability | Details |
| --- | --- |
| Signer key of a private CA issuer | The issuer signs certificates and CRLs with ML-DSA. |
| Self-signed root CA certificate | Created together with the key, with `clm create signer-key --self-signed true`. |
| Intermediate CA | The root issuer signs the certificate of an ML-DSA intermediate key. See [Build Your Chain of Trust - Manual Guide](https://docs.akeyless.io/docs/ca-chain-of-trust-manually). |
| Leaf certificates | A certificate can be issued for an ML-DSA public key, an ML-DSA private key in PKCS#8 format, or a certificate signing request (CSR) that is signed with ML-DSA. |
| One-command chain of trust | `clm create chain-of-trust` with `--key-type classic-key` and `--alg MLDSA65`. See [Build Your Chain of Trust](https://docs.akeyless.io/docs/build-your-chain-of-trust). |
| Key generation inside a command | `clm create root-ca-issuer` (with `--key-type classic-key` and `--alg MLDSA65`) and `clm create csr` (with `--alg MLDSA65`) can generate the ML-DSA key. |
| CSR from a key in Akeyless | `clm create csr` creates a CSR from an existing ML-DSA Classic Key, or from a new key that it generates. |
| Renewal | `clm renew certificate` and automatic renewal work for ML-DSA certificates. |
| Revocation | Revoked certificates are added to a CRL that is signed with ML-DSA. |
| [ACME Server](https://docs.akeyless.io/docs/acme-server) | An issuer with an ML-DSA signer key can be used as an ACME server. The account key of the ACME client stays RSA or ECDSA. |
| Mixed hierarchies | RSA, EC, and ML-DSA issuers can exist in the same account at the same time. |

## Features That Need RSA or EC Keys

Some features are not available with ML-DSA today. Use RSA or EC keys for them.

| Feature | With ML-DSA | What to Use |
| --- | --- | --- |
| Online Certificate Status Protocol (OCSP) | Not available on an issuer with an ML-DSA signer key | A CRL (`--create-public-crl` or `--create-private-crl`) |
| [Public CA](https://docs.akeyless.io/docs/public-ca) issuance | Not available | An RSA or EC key for public certificates |
| PFX and JKS formats | Not available for a certificate with an ML-DSA key | PEM format |
| `clm create intermediate-ca-issuer` | Needs a DFC RSA key | The [manual guide](https://docs.akeyless.io/docs/ca-chain-of-trust-manually) |
| `clm link issuer --re-sign true` | Needs a DFC RSA key | `clm link issuer --re-sign false`, after the parent signed the child's certificate |
| Private key export with `clm create csr --export-private-key` | Not available | Keep the key in Akeyless |
| [SCEP Server](https://docs.akeyless.io/docs/scep-server) | Needs DFC RSA keys | An RSA issuer for SCEP devices |
| [ACME](https://docs.akeyless.io/docs/acme-server) account keys | The account key of an ACME client is RSA or ECDSA | An RSA or EC account key in the ACME client |
| [Certificate authentication](https://docs.akeyless.io/docs/certificate-authentication-pki) | Client certificates must hold RSA or ECDSA keys | An RSA or EC identity certificate |
| [kubectl Access](https://docs.akeyless.io/docs/kubectl-access) with `--output-mode kube-exec-creds` | Needs an RSA private key | An RSA key |
| [SSH certificates](https://docs.akeyless.io/docs/sra-ssh-certificates) | SSH certificate issuers use RSA or EC keys | An RSA or EC key |

## Build a Post-Quantum CA

A post-quantum CA is built from a signer key and an issuer:

1. Create an ML-DSA signer key with a self-signed CA certificate:

   ```shell
   akeyless clm create signer-key \
   --name /pki/pqc/root-key \
   --key-type classic-key \
   --alg MLDSA65 \
   --self-signed true \
   --certificate-ttl 3650 \
   --certificate-common-name "Example PQC Root CA" \
   --gateway-url 'https://<Your-Akeyless-GW-URL>:8000'
   ```

2. Create an issuer that signs with that key:

   ```shell
   akeyless clm create root-ca-issuer \
   --name /pki/pqc/root-issuer \
   --signer-key-name /pki/pqc/root-key \
   --allowed-domains example.com \
   --allow-subdomains \
   --ttl 90d \
   --destination-path /pki/pqc/certs
   ```

3. Issue certificates with `clm create certificate`.

The [CLM Quick Start](https://docs.akeyless.io/docs/clm-quick-start) walks through these steps and issues a first certificate. To add an intermediate CA, follow [Build Your Chain of Trust - Manual Guide](https://docs.akeyless.io/docs/ca-chain-of-trust-manually).

## Find What Is Not Quantum Ready

Moving to post-quantum algorithms starts with knowing which certificates and keys still use RSA or EC.

* [Certificate Discovery](https://docs.akeyless.io/docs/certificate-discovery) scans hosts and networks, and adds the certificates that it finds to the Akeyless inventory.
* Identity Security Intelligence (ISI) applies the **Not Quantum Ready** [certificate policy](https://docs.akeyless.io/docs/certificate-policies) to every certificate whose signature algorithm is not a post-quantum algorithm.
* ISI applies the **Key Not Quantum Ready** [key policy](https://docs.akeyless.io/docs/key-policies) to keys that use RSA, an elliptic curve, or AES-128.
* Both policies are also grouped together under [Post-Quantum Readiness Policies](https://docs.akeyless.io/docs/post-quantum-readiness-policies).

## Plan the Move

A step-by-step move keeps services running while the algorithms change:

1. **Take inventory**: Run Certificate Discovery, and review the Not Quantum Ready findings.
2. **Set priorities**: Start with CA certificates and other certificates with a long life.
3. **Build the new hierarchy**: Create ML-DSA signer keys and issuers next to the existing RSA or EC issuers.
4. **Check each system**: Confirm that the servers, clients, and libraries that use a certificate can read ML-DSA certificates before they get one.
5. **Replace**: Issue new certificates from the ML-DSA issuers, [provision](https://docs.akeyless.io/docs/certificate-provisioning) them, and [revoke](https://docs.akeyless.io/docs/certificate-revocation-list) the old ones.
6. **Keep it that way**: Use [RBAC](https://docs.akeyless.io/docs/rbac) to limit who can use the older issuers, and watch for new Not Quantum Ready findings.

## Related Resources

* [Post-Quantum Classic Keys](https://docs.akeyless.io/docs/post-quantum-classic-keys): The ML-DSA signing keys and the ML-KEM encryption keys.
* [PQC Support Reference](https://docs.akeyless.io/docs/gateway-pqc-support-reference): Hybrid post-quantum TLS for connections to Akeyless and to the Gateway.
* [CLI Reference - Certificates](https://docs.akeyless.io/docs/cli-reference-certificates): Every `akeyless clm` command.
