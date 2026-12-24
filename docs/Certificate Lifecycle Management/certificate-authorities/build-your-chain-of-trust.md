---
title: Build Your Chain of Trust
excerpt: 'Create a root CA and an intermediate CA in one command.'
deprecated: false
hidden: false
metadata:
  title: 'Build Your Chain of Trust | Akeyless'
  description: 'Create a root CA issuer and an intermediate CA issuer in one command with akeyless clm create chain-of-trust, then issue leaf certificates.'
  robots: index
next:
  description: ''
---
Akeyless offers the creation of a private certificate authority (CA), in which a root CA signs intermediate certificates, and the intermediate CA signs server and client certificates. This hierarchy is called a **Chain of Trust**.

> ℹ️ **Post-quantum by default:**
>
> The examples on this page create the chain with `MLDSA65` keys. ML-DSA needs Akeyless CLI version 1.159.0 or later, and Gateway version 5.9.0 or later on every Gateway that is connected to the account. See [Post-Quantum Cryptography in CLM](https://docs.akeyless.io/docs/clm-post-quantum-cryptography) for what is supported.

The certificate chain includes the following components:

* **Root CA**: The Root CA is an authority responsible for signing Intermediate certificates. In the examples on this page, its key is an ML-DSA [Classic Key](https://docs.akeyless.io/docs/classic-keys). Without `--key-type` and `--alg`, the command creates RSA [DFC Keys](https://docs.akeyless.io/docs/encryption-keys), whose private key never exists as a single piece.

* **Intermediate CA**: Signed by the **Root CA**, the Intermediate CA is tasked with signing Client certificates. These certificates are trusted by the Root CA, as it has authorized the Intermediate CA.

* **Leaf Certificate**: A certificate that is being used by any application.

![Illustration for: Intermediate CA: Signed by the Root CA, the Intermediate CA is tasked with signing Client certificates. These certificates are trusted by the Root CA, as it has…](https://files.readme.io/61741a52fb97a98d5eacb4c17b807b6ca1b9a75a504e506af7e9c6c6b67dfcaf-Akeyless_Certificate-Chain.png)

## Creating a Chain of Trust

The whole chain of trust can be generated using one dedicated CLI command, which automatically creates:

* **Root** and **Intermediate** PKI Issuers.

* **Signer key** with a signed certificate for each issuer which includes the following parameters:

    * **basicConstraints**: `critical`, `CA:TRUE`, `pathlen:1`

    * **keyUsage**: `critical`, `cRLSign`, `digitalSignature`, `keyCertSign`

If a step fails, the command removes the items that it already created.

> ⚠️ **Warning:**
>
> Automatic creation of a Chain of Trust is not supported if the Item Naming Convention configured in Global Settings contains a literal space character. In this case, follow the [manual guide](https://docs.akeyless.io/docs/ca-chain-of-trust-manually) to build the Chain of Trust.

Example for generating a **Chain of Trust** where the `common-name` for the **Root** issuer will be: `My-First-Chain Root CA` and the `common-name` for the **Intermediate** issuer will be: `My-First-Chain Intermediate CA`:

```shell
akeyless clm create chain-of-trust \
--pki-chain-name My-First-Chain \
--key-type classic-key \
--alg MLDSA65 \
--allowed-domains example.com \
--extended-key-usage client-auth \
--ttl-intermediate 10d \
--gateway-url 'https://<Your-Akeyless-GW-URL>:8000'
```

Where:

* `pki-chain-name`: The name of the **Root** and **Intermediate** issuers and the main folder contain all of the related objects.

* `key-type` and `alg`: The type and the algorithm of the signer keys. ML-DSA (`MLDSA44`, `MLDSA65`, `MLDSA87`) needs `classic-key`.

* `allowed-domains`: Domains that will be allowed by the issuer.

* `extended-key-usage[=server-auth,client-auth]`: extended key usage for the intermediate (`server-auth` / `client-auth` / `code-signing`).

* `ttl-intermediate`: The maximum requested Time To Live for the issued certificate by default in seconds, supported formats are `s`, `m`, `h`, `d`. It applies to the intermediate CA certificate and its issuer. Use `--ttl-root` to set a different value for the root.

* `gateway-url`: Akeyless Gateway URL (port `8000`).

Running the command above will create a **Certificate Chain** under **/My-First-Chain** folder, where certificates for `example.com` domain can be issued with a `TTL` of 10 days.

> ✅ **Tip:**
>
> You can change the `pathlen` value by using the `--max-path-len` flag, and the common names by using the `--common-name-root` and `--common-name-intermediate` flags. Without `--key-type` and `--alg`, the keys are DFC `RSA4096` keys. OCSP is not available with ML-DSA keys, so use a certificate revocation list (`--create-public-crl`) to publish revocation data.

You can find the complete list of parameters for this command in the [CLI Reference - Certificates section.](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-chain-of-trust)

### Items Structure

The following is the structure of the items related to the newly created CA:

* **PKI** - A root folder that will contain all **Certs**, **Issuers** and **Keys**.
* **Certs** - Contains the certificate for both **Root** and **Intermediate** issuers.
* **Issuers** - Contains the both **Root** and **Intermediate** issuers.
* **Keys** - Contains the signer keys for both **Root** and **Intermediate** issuers.

Once the certificate is generated, a new folder named **certificates** will be created, containing the newly generated certificate.

### Issuing a Leaf Certificate

Once the chain is created, a certificate can be generated from the **Intermediate** issuer.

First, Create a [Certificate Signing Request](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-csr):

```shell
akeyless clm create csr \
--name /My-First-Chain/keys/example-com \
--alg MLDSA65 \
--common-name example.com \
--gateway-url 'https://<Your-Akeyless-GW-URL>:8000' > example.csr
```

Where:

* `name`: **Required**, Full path to the key that signs the CSR. With `--alg`, the command creates the key. To use an existing key, leave out `--alg`.

* `common-name`: **Required**, `common-name` to be included in the CSR certificate. In this case, we use `example.com` as this is the `common-name` that we set in the allowed domains of the issuer.

The next step will be to generate the certificate using the **Intermediate** issuer:

```shell
akeyless clm create certificate \
--issuer-name /My-First-Chain/pki/issuers/intermediate/issuer \
--csr-file-path example.csr
```

Where:

* `issuer-name`: The full path for the **Intermediate** issuer.

* `csr-file-path`: Path to the CSR that was created earlier.

Running the command above will create a certificate with the `example.com` Common Name. Clicking **View Certificate Details** shows the full certificate chain.

## Multi-Intermediate PKI Chains

In some compliance environments you may need a deeper PKI hierarchy, for example:

```text
Root CA → Intermediate CA 1 → Intermediate CA 2 → Leaf Certificate
```

`clm create chain-of-trust` creates a single Root → Intermediate chain in one step. The steps below use DFC RSA keys, because `clm create intermediate-ca-issuer` needs them. For a deeper chain with ML-DSA keys, follow the [manual guide](https://docs.akeyless.io/docs/ca-chain-of-trust-manually#creating-intermediate-ca).

To build a deeper chain with RSA keys:

1. Run `clm create chain-of-trust` with `--max-path-len 2`, and without `--key-type` and `--alg`, to create the Root CA and the first Intermediate CA (Intermediate 1). A path length of `2` allows one more CA level below Intermediate 1.
2. Run `clm create intermediate-ca-issuer` with `--parent-ca-issuer` set to the Intermediate 1 issuer. The command creates the Intermediate 2 signer key, has Intermediate 1 sign its certificate, and creates the Intermediate 2 issuer.
3. Issue leaf certificates from Intermediate 2.

```shell
akeyless clm create intermediate-ca-issuer \
--name /My-First-Chain/intermediate-2 \
--parent-ca-issuer /My-First-Chain/pki/issuers/intermediate/issuer \
--allowed-domains example.com \
--allow-subdomains \
--ttl 10d \
--gw-cluster-url 'https://<Your-Akeyless-GW-URL>:8000'
```

> ℹ️ **Note:**
>
> `clm create intermediate-ca-issuer` needs a parent issuer with a DFC RSA signer key, and it creates a DFC RSA key. For other key types, including ML-DSA, add the layer with the steps in the [manual guide](https://docs.akeyless.io/docs/ca-chain-of-trust-manually#creating-intermediate-ca).

### Known Limitation: `--allow-subdomains` and Other Flags

`clm create chain-of-trust` does not expose all PKI issuer configuration options. Flags such as `--allow-subdomains` are not available in `clm create chain-of-trust`.

> ❗ **Important:**
>
> If your intermediate issuer requires `--allow-subdomains` or similar options, set them after the chain is created with `clm update intermediate-ca-issuer`, or create the intermediate issuer with `clm create intermediate-ca-issuer` and pass the flags directly.

For example, to allow subdomains on the intermediate issuer of the chain:

```shell
akeyless clm update intermediate-ca-issuer \
--name /My-First-Chain/pki/issuers/intermediate/issuer \
--allow-subdomains
```

Refer to the [CLI Reference - Certificates section](https://docs.akeyless.io/docs/cli-reference-certificates) for the full list of issuer parameters.
