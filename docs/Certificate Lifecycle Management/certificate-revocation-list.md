---
title: Certificate Revocation List
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
Akeyless enables you to proactively revoke certificates before their scheduled expiration date and seamlessly add them to a **Certificate Revocation List (CRL)**, ensuring enhanced security and trust in your certificate management process. Each [PKI Cert Issuer](https://docs.akeyless.io/docs/ssh-and-pkitls-certificates) generates a consistent **Certificate Revocation List (CRL)** for all its issued certificates. In addition, Akeyless supports the **Online Certificate Status Protocol (OCSP)**, providing real-time certificate status verification to further strengthen your PKI security and streamline revocation checking.

An issuer with a post-quantum ML-DSA signer key signs its CRL with ML-DSA. OCSP is not available for such an issuer, so use a CRL (`--create-public-crl` or `--create-private-crl`) to publish revocation data. See [Post-Quantum Cryptography in CLM](https://docs.akeyless.io/docs/clm-post-quantum-cryptography).

> ℹ️ **Note:**
>
> Your PKI Issuer **Signer Key** must be set with the `keyusage:critical,cRLSign` extension to maintain a **CRL** and support self-signed certificate revocation.

## Revoke a Certificate Using the Akeyless CLI

To revoke a certificate with the CLI, run the following command:

```shell
akeyless clm revoke certificate \
--name <Certificate name> \
--version <Certificate version>
```

Where:

* `name`: The certificate's full name. Alternatively, it can be provided using `item-id`.
* `version`: Certificate version to revoke.
* `serial-number`: The serial number of the certificate to revoke, in `base10` or `hex` format. It can be used instead of the name.

Upon successful revocation, the certificate status will change from **Valid** to **Revoked**.

You can find the complete list of parameters for this command in the [CLI Reference - Certificates](https://docs.akeyless.io/docs/cli-reference-certificates#clm-revoke-certificate) section.

## Revoke a Certificate Using the Akeyless Console

To revoke a certificate from the console:

1. Log in to the Akeyless Console, go to **Items**, and find the certificate you wish to revoke.
2. Click on the **Certificate**, open the Action Menu (three dots), and click **Revoke**.

## Revocation List

Once the certificate is revoked, it is added to the **Certificate Revocation List**. The CRL is updated automatically when a certificate is revoked using either the CLI command or the console. No manual CRL refresh step is required. For each issuer the following formats are maintaining the revocation list when applicable:

**Public CRL** at: `https://vault.akeyless.io/crl/<account-id>/<cert-issuer-display-id>`.

**Private CRL** endpoint on the [Gateway](https://docs.akeyless.io/docs/gateway-overview) at `https://<gatewayURL>:8000/crl/<cert-issuer-display-id>`.

**Public OCSP** at: `https://vault.akeyless.io/ocsp/<account-id>/<cert-issuer-display-id>`.

**Private OCSP** endpoint on the [Gateway](https://docs.akeyless.io/docs/gateway-overview) at `https://<gatewayURL>:8000/ocsp/<cert-issuer-display-id>`.

> ℹ️ **Note:**
>
> OCSP support is optional. Applications that do not implement OCSP can rely on CRL-based revocation checking alone. Both mechanisms reflect the same revocation state; you do not need to implement OCSP unless your environment or compliance requirements specifically call for it.

To print the CRL and OCSP addresses of an issuer with the CLI, run:

```shell
akeyless clm get issuer \
--name <PKI Cert Issuer name> \
--show-endpoints true
```

To view any existing **Certificate Revocation List** information on a **Certificate Item** click the **View Certificate Details** and scroll down to **CRL Distribution points**, where the **CRL Endpoints** will be listed.
