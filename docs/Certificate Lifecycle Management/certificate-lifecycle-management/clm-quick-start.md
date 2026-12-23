---
title: CLM Quick Start
excerpt: 'Create a post-quantum certificate authority and issue a first ML-DSA certificate.'
deprecated: false
hidden: false
metadata:
  title: 'CLM Quick Start | Akeyless'
  description: 'A short tutorial that creates a post-quantum root CA with an ML-DSA-65 key in Akeyless, creates an issuer, and issues and checks a first certificate.'
  robots: index
next:
  description: ''
---
This tutorial creates a post-quantum certificate authority (CA) in Akeyless and issues a first certificate from it. The CA key and the certificate key are both ML-DSA-65 keys, and no private key leaves Akeyless.

At the end of the tutorial, the account holds:

* A root CA key of type `MLDSA65`, with a self-signed CA certificate.
* A PKI certificate issuer that signs with that key.
* A certificate for `app.example.com` that is signed with ML-DSA.

## Prerequisites

* The [Akeyless CLI](https://docs.akeyless.io/docs/cli), with a profile that can create items under `/pki/quickstart`.
* An [Akeyless Gateway](https://docs.akeyless.io/docs/gateway-overview), version 5.9.0 or later. Every Gateway that is connected to the account must run this version or later.
* **Classic** enabled as an allowed **Protection Key Type**, under **Account Settings** > **Key Management** > **Protection Key type**.
* OpenSSL 3.5 or later, only for the last step that checks the certificate.

> ℹ️ **Note:**
>
> To follow this tutorial with RSA instead, replace `MLDSA65` with `RSA4096` in every command.

## Step 1: Create the Root CA Key

Create an ML-DSA Classic Key with a self-signed CA certificate that is valid for ten years:

```shell
akeyless clm create signer-key \
--name /pki/quickstart/root-key \
--key-type classic-key \
--alg MLDSA65 \
--self-signed true \
--certificate-ttl 3650 \
--certificate-common-name "Quickstart Root CA" \
--certificate-organization "Example Corp" \
--gateway-url 'https://<Your-Akeyless-GW-URL>:8000'
```

The self-signed certificate is a CA certificate. Its key usage allows it to sign certificates and certificate revocation lists (CRLs).

## Step 2: Create the Issuer

An issuer holds the rules for the certificates that it signs: which names are allowed, how long a certificate is valid, and where certificates are stored.

```shell
akeyless clm create root-ca-issuer \
--name /pki/quickstart/issuer \
--signer-key-name /pki/quickstart/root-key \
--allowed-domains example.com \
--allow-subdomains \
--server-flag \
--client-flag \
--ttl 90d \
--destination-path /pki/quickstart/certs \
--expiration-event-in 30
```

This issuer signs certificates for `example.com` and its subdomains, for up to 90 days, and stores each certificate under `/pki/quickstart/certs`. Akeyless sends an event 30 days before a certificate expires.

## Step 3: Create a Key and a Signing Request

Create an ML-DSA key for the application:

```shell
akeyless create-classic-key \
--name /pki/quickstart/app-key \
--alg MLDSA65 \
--gateway-url 'https://<Your-Akeyless-GW-URL>:8000'
```

Create a certificate signing request (CSR) from that key. The command uses the existing key because `--alg` is not set:

```shell
akeyless clm create csr \
--name /pki/quickstart/app-key \
--common-name app.example.com \
--alt-names app.example.com \
--gateway-url 'https://<Your-Akeyless-GW-URL>:8000' > app.csr
```

> ℹ️ **Note:**
>
> A key that is created outside Akeyless works too. With OpenSSL 3.5 or later, run `openssl genpkey -algorithm ML-DSA-65 -out app.key`, skip the CSR, and pass `--key-file-path app.key --common-name app.example.com` in the next step.

## Step 4: Issue the Certificate

```shell
akeyless clm create certificate \
--issuer-name /pki/quickstart/issuer \
--csr-file-path app.csr \
--outfile app.crt
```

The certificate is written to `app.crt`, and a certificate item is stored under `/pki/quickstart/certs`.

## Step 5: Check the Certificate

Check the signature algorithm with OpenSSL:

```shell
openssl x509 -in app.crt -noout -subject -issuer -text | grep -E "subject=|issuer=|Signature Algorithm"
```

The output shows `ML-DSA-65` as the signature algorithm, and `Quickstart Root CA` as the issuer.

List the certificates that the issuer created:

```shell
akeyless clm list certificate \
--path /pki/quickstart/certs
```

## Clean Up

To remove the items that this tutorial created, delete everything under the tutorial folder:

```shell
akeyless delete-items --path /pki/quickstart
```

## Next Steps

* Add an intermediate CA: [Build Your Chain of Trust - Manual Guide](https://docs.akeyless.io/docs/ca-chain-of-trust-manually).
* Publish a CRL and renew certificates automatically: [PKI Certificate Issuer](https://docs.akeyless.io/docs/ssh-and-pkitls-certificates), [Certificate Renewal](https://docs.akeyless.io/docs/certificate-renewal), and [Certificate Revocation](https://docs.akeyless.io/docs/certificate-revocation-list).
* Deliver the certificate to a server or a cloud service: [Certificate Provisioning](https://docs.akeyless.io/docs/certificate-provisioning).
* Check what works with ML-DSA: [Post-Quantum Cryptography in CLM](https://docs.akeyless.io/docs/clm-post-quantum-cryptography).
