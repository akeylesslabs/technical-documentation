---
title: Build Your Chain of Trust - Manual Guide
excerpt: 'Build a post-quantum root CA and intermediate CA step by step, with ML-DSA keys.'
deprecated: false
hidden: false
metadata:
  title: 'Build Your Chain of Trust - Manual Guide | Akeyless'
  description: 'Step-by-step guide to build a root CA, an intermediate CA, and leaf certificates in Akeyless with ML-DSA-65 keys, using the akeyless clm commands.'
  robots: index
next:
  description: ''
---
Akeyless can act as a private certificate authority (CA). A root CA signs intermediate CA certificates, and an intermediate CA signs the certificates that servers and clients use. This hierarchy is called a **Chain of Trust**.

This guide builds the chain step by step, with post-quantum ML-DSA-65 keys at every level. The same steps work with RSA and elliptic-curve (EC) keys.

The certificate chain includes the following components:

* **Root CA**: The Root CA is the authority that signs Intermediate CA certificates. In this guide, its key is an ML-DSA [Classic Key](https://docs.akeyless.io/docs/classic-keys).

* **Intermediate CA**: Signed by the **Root CA**, the Intermediate CA signs leaf certificates. These certificates are trusted by everything that trusts the Root CA.

* **Leaf Certificate**: A certificate that is used by an application.

![Illustration of a certificate chain: a root CA signs an intermediate CA, and the intermediate CA signs leaf certificates](https://files.readme.io/61741a52fb97a98d5eacb4c17b807b6ca1b9a75a504e506af7e9c6c6b67dfcaf-Akeyless_Certificate-Chain.png)

## Prerequisites

* An [Akeyless Gateway](https://docs.akeyless.io/docs/gateway-overview), version 5.9.0 or later. Every Gateway that is connected to the account must run this version or later to use ML-DSA signer keys.
* **Classic** enabled as an allowed **Protection Key Type** in the account: **Account Settings** > **Key Management** > **Protection Key type**.

> ℹ️ **Note:**
>
> This guide uses the environment variable `MY_GW` to store the Gateway address (`https://<Your-Akeyless-GW-URL>:8000`). The Gateway address can also be used directly.

To build the same chain with RSA keys, replace `MLDSA65` with `RSA4096` in every command. To create a root and one intermediate CA in one command, see [Build Your Chain of Trust](https://docs.akeyless.io/docs/build-your-chain-of-trust).

## Creating a Root CA

The Root CA validates every certificate in the chain. Store the Root PKI Cert Issuer and the Root CA key in a folder that only authorized users can access.

### Creating a Root CA Signer Key

Create the configuration file for the self-signed certificate of the **Root CA**:

```shell
cat <<EOF > csr.conf
countryName= US
stateOrProvinceName= NY
localityName= NY
organizationName= Akeyless
organizationalUnitName= Security
commonName= Example Root CA

[ v3_req ]
basicConstraints  = critical, CA:TRUE, pathlen:1
keyUsage = critical, digitalSignature, cRLSign, keyCertSign
EOF
```

Where:

* `CA:TRUE`: Basic Constraints that mark the certificate as a CA certificate, which can sign other certificates.

* `pathlen:1`: The number of CA levels that are allowed below the root. A value of `1` allows one intermediate level.

* `digitalSignature`, `keyCertSign`, `cRLSign`: Key Usage for CA certificates.

Run the following command to create the key and the certificate:

```shell
akeyless clm create signer-key \
--name /Chain/Root/CA \
--key-type classic-key \
--alg MLDSA65 \
--self-signed true \
--certificate-ttl 3650 \
--certificate-format pem \
--conf-file-path csr.conf \
--gateway-url $MY_GW
```

Where:

* `name`: A unique name for the key. The name can include a path to the virtual folder where the key is created, using slash `/` separators. If the folder does not exist, it is created together with the item.

* `key-type`: The type of the key: `dfc` (default) or `classic-key`. ML-DSA keys are Classic Keys.

* `alg`: The key algorithm. The post-quantum options are `MLDSA44`, `MLDSA65`, and `MLDSA87`.

* `self-signed`: Whether to generate a self-signed certificate with the key. If set, `--certificate-ttl` must be provided.

* `certificate-ttl`: The validity period of the generated certificate, in days.

* `certificate-format`: The format of the returned certificate: `pem` or `der`.

* `conf-file-path`: Path to the configuration file that contains the certificate data.

* `gateway-url`: The Akeyless Gateway URL (port `8000`).

The complete list of parameters for this command is in the [CLI Reference - Certificates](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-signer-key) section.

The result is a private key with a self-signed certificate that is valid for ten years. It is the **Signer Key** of the top [PKI Certificate Issuer](https://docs.akeyless.io/docs/ssh-and-pkitls-certificates) in the chain. That issuer signs the Intermediate layer of the chain of trust.

### Creating a Root PKI Issuer

Run the following command to create the Root PKI Issuer:

```shell
akeyless clm create root-ca-issuer \
--name /Chain/Root/RootIssuer \
--signer-key-name /Chain/Root/CA \
--gw-cluster-url $MY_GW \
--allow-any-name \
--not-enforce-hostnames \
--destination-path /Chain/Intermediate/Certificates \
--create-public-crl \
--ttl 1825d \
--expiration-event-in 30 \
--basic-constraints critical,CA:true,pathlen:0 \
--key-usage digital-signature,crl-sign,cert-sign \
--organization-units Security \
--organizations Akeyless \
--country US \
--locality NY
```

At this point, the following items exist:

* **Root CA Key**: A Signer Key with a Self-Signed Certificate.
* **Root PKI Cert Issuer**: To sign the certificate of a new Intermediate CA.

Certificates from this issuer are CA certificates (`CA:true`) with a path length of `0`, so an Intermediate CA can sign leaf certificates but not further CA certificates. They are valid for up to five years, with the **Key Usage**, **OU**, and **Location** settings of the issuer, and they are stored under the `/Chain/Intermediate/Certificates` folder. An event about the upcoming expiration is triggered 30 days before expiration.

> ℹ️ **Note:**
>
> With `--signer-key-name`, the `--basic-constraints` flag sets the Basic Constraints of the certificates that the issuer signs. Without `--signer-key-name`, the command generates the key itself, and the flag describes the root CA certificate. The command can also generate an ML-DSA key, with `--key-type classic-key` and `--alg MLDSA65`. This guide creates the key first, so that the key and its self-signed certificate are set up on their own.

The complete list of parameters for this command is in the [CLI Reference - Certificates](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-root-ca-issuer) section.

The next step creates an **Intermediate Signer Key** with a certificate that is signed by the **Root PKI Cert Issuer**, and uses this key as the signer of the **Intermediate PKI Issuer**.

## Creating Intermediate CA

Intermediate certificates sit between the root certificate and the leaf certificates. A chain always includes at least one intermediate certificate, and it can include more.

### If You Started with `clm create chain-of-trust`

`clm create chain-of-trust` creates a single Root → Intermediate chain in one step, with ML-DSA, RSA, or EC keys, and it does not expose all PKI issuer options. Continue with this manual flow to add more intermediate layers to such a chain.

For full details, see [Build Your Chain of Trust](https://docs.akeyless.io/docs/build-your-chain-of-trust#multi-intermediate-pki-chains).

### Create an Intermediate Signer Key

Create the ML-DSA key of the Intermediate CA:

```shell
akeyless clm create signer-key \
--name /Chain/Intermediate/InterKey \
--key-type classic-key \
--alg MLDSA65 \
--gateway-url $MY_GW
```

Create a certificate signing request (CSR) for a CA certificate from that key. The command uses the existing key because `--alg` is not set:

```shell
akeyless clm create csr \
--name /Chain/Intermediate/InterKey \
--common-name "Example Intermediate CA" \
--certificate-type certificate-signing \
--critical \
--gateway-url $MY_GW > intermediate.csr
```

Issue the certificate with the **Root PKI Issuer** that was created earlier:

```shell
akeyless clm create certificate \
--issuer-name /Chain/Root/RootIssuer \
--csr-file-path intermediate.csr \
--outfile intermediate.crt
```

Add the issued certificate to the **Intermediate Signer Key**:

```shell
akeyless clm update certificate \
--signer-key-name /Chain/Intermediate/InterKey \
--cert-file-path ./intermediate.crt \
--gateway-url $MY_GW
```

The **Intermediate Signer Key** now has a certificate that is signed by the **Root CA**. The next step creates the **Intermediate PKI Issuer**, which issues leaf certificates.

### Create an Intermediate PKI Cert Issuer

Run the following command to create the **Intermediate PKI Cert Issuer**:

```shell
akeyless clm create root-ca-issuer \
--name /Chain/Intermediate/InterPKIIssuer \
--signer-key-name /Chain/Intermediate/InterKey \
--gw-cluster-url $MY_GW \
--allowed-domains myexample.com \
--destination-path /Chain/Intermediate/Leaf \
--create-public-crl \
--ttl 30d \
--expiration-event-in 10 \
--client-flag \
--organization-units IT \
--organizations Akeyless \
--country US \
--locality NY
```

Only certificates for the domain `myexample.com` are accepted. They are valid for 30 days, and they are stored under the `/Chain/Intermediate/Leaf` folder, with the **Extended Key Usage** of `client auth` and the **OU** and **Location** settings of the issuer. An event about the upcoming expiration is triggered 10 days before expiration.

> ℹ️ **Note:**
>
> The `--client-flag` setting configures the Client Authentication Extended Key Usage (EKU) policy on the PKI issuer. Certificates issued from this issuer, including console-based issuance flows, apply the configured EKU policy.

Then record the Root issuer as the parent of this issuer:

```shell
akeyless clm link issuer \
--child /Chain/Intermediate/InterPKIIssuer \
--parent /Chain/Root/RootIssuer \
--re-sign false
```

> ℹ️ **Note:**
>
> With `--signer-key-name`, `clm create root-ca-issuer` creates an issuer on a key that already holds a CA certificate, at any level of the chain. `clm link issuer` then marks the issuer as an intermediate and sets its parent. `--re-sign false` keeps the certificate that the Root already signed. The one-step `clm create intermediate-ca-issuer` command and `--re-sign true` need a DFC RSA key, so they are not used with ML-DSA.

## Issuing a Leaf Certificate

The **Intermediate PKI Cert Issuer** can now issue leaf certificates.

Create an ML-DSA [Classic Key](https://docs.akeyless.io/docs/classic-keys) for the leaf certificate:

```shell
akeyless create-classic-key \
--name /Chain/Intermediate/Leaf/MyFirstKey \
--alg MLDSA65 \
--gateway-url $MY_GW
```

Create a CSR from the key:

```shell
akeyless clm create csr \
--name /Chain/Intermediate/Leaf/MyFirstKey \
--common-name myexample.com \
--gateway-url $MY_GW > leaf.csr
```

Generate a certificate using the **Intermediate PKI Cert Issuer**:

```shell
akeyless clm create certificate \
--issuer-name /Chain/Intermediate/InterPKIIssuer \
--csr-file-path leaf.csr \
--outfile leaf.crt
```

To check the result, show the issuer with its chain:

```shell
akeyless clm get issuer \
--name /Chain/Intermediate/InterPKIIssuer \
--include-chain true
```

With OpenSSL 3.5 or later, `openssl x509 -in leaf.crt -noout -text` shows `ML-DSA-65` as the signature algorithm.

## Intermediate CA Expiry and Sunset Behavior

When an intermediate CA's certificate expires, any leaf certificates it has signed become invalid per standard PKI validation rules, because the chain of trust can no longer be verified up to a trusted root. Some relying-party applications may be configured to ignore expired intermediates, but this is not standard behavior and should not be relied upon.

To replace an expired or retiring intermediate CA:

1. Create a new intermediate signer key and have it signed by the root PKI issuer.
2. Create a new intermediate PKI cert issuer using the new signer key.
3. Begin issuing new leaf certificates from the new issuer.

Because the root CA and its trust anchor remain in place, only the intermediate signing key needs to be replaced, not the root. This limits the effect of an intermediate expiry or compromise to that intermediate alone.

The same steps move a chain from RSA to ML-DSA: create a new ML-DSA hierarchy next to the existing one, issue new leaf certificates from it, and retire the RSA issuers when no system depends on them.

> ℹ️ **Note:**
>
> Akeyless plans to add validation to prevent issuing leaf certificates with a validity period longer than their issuer's remaining lifetime. This check is not yet enforced; plan your intermediate and leaf TTLs accordingly to avoid unexpected expiry scenarios.

## Rate Limits for Certificate Issuance

Standard Akeyless API rate limits apply to all certificate signing requests, including `clm create certificate`. For high-volume use cases, such as a large fleet of devices enrolling in parallel, plan request batching or staggered enrollment to avoid hitting rate limits. Contact [Akeyless support](mailto:support@akeyless.io) if you need guidance on rate limit thresholds for your account tier.
