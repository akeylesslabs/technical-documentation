---
title: PKI Certificate Issuer
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
  pages:
    - type: basic
      slug: kubectl-access
      title: Kubectl Access
slug: ssh-and-pkitls-certificates
---
## Introduction

Akeyless can act as a Certificate Authority (CA) for the internal environment. This page focuses on PKI Cert Issuer, [read more about how to create and work with SSH certificates](https://docs.akeyless.io/docs/sra-ssh-certificates).

Akeyless PKI is ready for post-quantum cryptography (PQC). The signer key of a PKI Issuer can be an ML-DSA key, and the issuer then signs certificates and certificate revocation lists (CRLs) with ML-DSA. The examples on this page use `MLDSA65` keys, and they work the same way with RSA and elliptic-curve (EC) keys. See [Post-Quantum Cryptography in CLM](https://docs.akeyless.io/docs/clm-post-quantum-cryptography) for the requirements and for the features that still need RSA or EC keys.

To start building your chain of trust using Akeyless PKI Issuer, you can either generate your CA certificate as part of the signing key creation, or bring your own CA certificate with its signing key.

Using the PKI Issuer templates alongside the defined constraints enables maximum security with common PKI use cases, for example, limiting a PKI Issuer to accept issuance requests of specific key types and algorithms for example **RSA4096** for specific **Allowed Domains** while templating the resulted certificate to use a specific list of **Key Usage** with a well defined **Location** settings.

To create a new ML-DSA key with a self-signed CA certificate:

1. Create a CSR configuration file. For example:

   ```shell
   cat <<EOF > csr.conf
   countryName=US
   stateOrProvinceName=NY
   localityName=NY
   organizationName=Akeyless
   organizationalUnitName=Security
   commonName=akeylessSign

   [ v3_req ]
   basicConstraints=critical, CA:TRUE
   keyUsage=critical, keyCertSign, digitalSignature, cRLSign
   EOF
   ```

2. Create the **Signer Key**:

   ```shell Create-Key-In-Akeyless
   akeyless clm create signer-key \
   --name <signer-key-name> \
   --key-type classic-key \
   --alg MLDSA65 \
   --self-signed true \
   --certificate-ttl 365 \
   --conf-file-path ./csr.conf \
   --certificate-format pem \
   --gateway-url 'https://<Your-Akeyless-GW-URL>:8000'
   ```

   You can find the complete list of parameters for this command in the [CLI Reference - Certificates](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-signer-key) section.

> ℹ️ **Note:**
>
> ML-DSA keys are [Classic Keys](https://docs.akeyless.io/docs/classic-keys), so the command needs `--key-type classic-key` and a Gateway, version 5.9.0 or later. To create a [DFC Key](https://docs.akeyless.io/docs/encryption-keys) with RSA instead, remove `--key-type` and `--gateway-url`, and set `--alg RSA4096`.

If you want to use your existing RSA key, upload your RSA private key with the matching certificate for signing intermediate CA or leaf certificates based on your chain of trust, using the following command:

```shell Upload CA
akeyless clm create signer-key \
--name <Key Name> \
--import \
--alg <RSA2048> \
--key-file-path </path/to/RSAKey.pem> \
--cert-file-path </path/to/CACert>
```

### Managing the Signer Key Certificate

You can replace the certificate on an existing signer key, or read it back. To create a signer key with a certificate, or to import one, see the steps above.

#### Attach or Replace a Certificate

The same command attaches a first certificate or replaces the current one.

For a DFC or Classic key:

```shell
akeyless update-item \
--name /pki/keys/my-key \
--cert-file-path ./my-cert.crt \
--certificate-format pem
```

For a Classic key, you can also use the CLM command:

```shell
akeyless clm update certificate \
--signer-key-name /pki/keys/my-key \
--cert-file-path ./my-cert.crt \
--gateway-url 'https://<Your-Akeyless-GW-URL>:8000'
```

#### Get the Certificate

This works for both DFC and Classic keys:

```shell
akeyless describe-item --name /pki/keys/my-key | jq -r '.certificates'
```

The output is normally PEM and starts with `-----BEGIN CERTIFICATE-----`. If you get one long base64 string instead, decode it:

```shell
akeyless describe-item --name /pki/keys/my-key | jq -r '.certificates' | base64 -d > my-cert.crt
```

### Creating a Certificate Issuer

A PKI Issuer enables you to issue certificates while the certificate templates are well-defined at the issuer level.

<Callout icon="ℹ️" theme="info">
  ### **Using Classic Key as a Signer Key:**

  To use a [Classic key](https://docs.akeyless.io/docs/classic-keys) as the **Signer Key** for a **PKI Issuer,** make sure **Classic** is **enabled** as an Allowed **Protection Key Type** in your account:

  - **Account Settings** → **Key Management** → **Protection Key type**
</Callout>

To create the PKI Issuer, use the following command:

```shell Create PKI Cert Issuer
akeyless clm create root-ca-issuer \
--name <my_pki_cert_issuer> \
--signer-key-name <signer-key-name> \
--ttl 30d \
--destination-path /path/to/store/issued/certificates \
--create-public-crl \
--gw-cluster-url 'https://<Your-Akeyless-GW-URL>:8000' \
--expiration-event-in 30 \
--allowed-extra-extensions '{"OID":["Value"]}' \
--split-certificate-chain false
```

Where:

- `name`: A unique name for the PKI issuer item. The name can include a path to the virtual folder where you want to create a new PKI cert issuer using the slash / separators. If the folder does not exist, it will be created together with the item.

- `signer-key-name`: The CA private key which contains the root certificate to be used for certificate signing.

- `ttl`: The time to live of the issued certificates supported units are `s,m,h,d`.

- `destination-path`: A path in Akeyless to save generated certificates using the issued certs under this path, to work with advanced features and events. Required for **CRL**.

- `create-public-crl`: Optional, to maintain a public CRL at: `https://vault.akeyless.io/crl/<account-id>/<cert-issuer-display-id>`.

- `create-private-crl` Optional, creates the CRL endpoint on the [Gateway](https://docs.akeyless.io/docs/gateway-overview) at: `https://<gatewayURL>/crl/<cert-issuer-display-id>`.

- `gw-cluster-url` Akeyless Gateway Configuration Manager URL (port 8000). Required for **private CRL**, and for a CRL of an issuer with an ML-DSA signer key.

- `expiration-event-in`: How many days before the expiration of the certificate would you like to be notified. To specify multiple events, use the argument multiple times: --expiration-event-in 30 --expiration-event-in 60 to get events 60 and 30 days in advance.

- `auto-renew`: Automatically renew certificates before expiration. Requires `destination-path` to be set.

- `scheduled-renew`: Number of days before the certificate's expiration date to trigger automatic renewal. The countdown is based on the **certificate's actual expiry**, not the issuer `ttl`.

- `allowed-extra-extensions`: A `json` string that defines the allowed extra extensions for the PKI cert issuer, for example, `'{"1.2.3":["test"]}'`.

- `split-certificate-chain[=false]`: When enabled, separates the leaf certificate from the certificate chain.

You can find the complete list of parameters for this command in the [CLI Reference - Certificates](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-root-ca-issuer) section.

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  Set `--auto-renew` and `--scheduled-renew` on the PKI Issuer to automatically renew any issued certificate before it expires. Renewal is scheduled based on the certificate's actual expiration date, not the issuer `ttl`, so the schedule remains accurate even when a signing CA issues certificates with a shorter validity than requested.
</Callout>

### Creating a Certificate Signing Request Using the CLI

You can generate a Certificate Signing Request (CSR) in Akeyless to issue a new certificate using the PKI Issuer.

It is possible to either use an existing Classic Key/DFC key or [create a new one](https://docs.akeyless.io/docs/classic-keys).

To create an ML-DSA key and its CSR in one command:

```shell
akeyless clm create csr \
--name <name/of/new/Classic-Key> \
--alg MLDSA65 \
--common-name <mydomain.com> \
--gateway-url 'https://<Your-Akeyless-GW-URL>:8000' > mycsr.csr
```

To use an existing key, leave out `--alg`. For an RSA or EC key, set `--alg` to that algorithm, for example `RSA2048`.

Where:

- `name`: Full name of the existing key, or of a new [Classic Key](https://docs.akeyless.io/docs/classic-keys) or DFC Key that will be generated.

- `generate-key`: Use this flag to generate a new classic key or dfc key with the CSR.

- `alg`: Algorithm to use for generating the new key supporting: `MLDSA44`, `MLDSA65`, `MLDSA87`, `RSA1024`, `RSA2048`, `RSA3072`, `RSA4096`, `EC256`, `EC384`. For a new ML-DSA key without `--certificate-type` or `--key-usage`, the certificate type is `ssl-client`, because an ML-DSA key cannot be used for encryption.

- `common-name`: Certificate common name.

- `gateway-url`: Akeyless Gateway URL (port `8000`). to generate the classic key/dfc key, relevant only when using `generate-key` option.

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  When using a wildcard certificate, if the `*` character is used in the name, it will be automatically replaced with `~` in the Akeyless Console when the `--destination-path` is specified (that is, when the certificate is stored in Akeyless).
</Callout>

You can find the complete list of parameters for this command in the [CLI Reference - Certificates](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-csr) section.

### Creating a Certificate Signing Request Using the Akeyless Console

1. Go to **Certificate Management> Certificates > generate CSR**

2. **CSR Key:&#x20;**&#x45;ither generate a new key or use an existing one.

3. **Key Type:&#x20;**&#x45;ither [Classic](https://docs.akeyless.io/docs/classic-keys) or [DFC](https://docs.akeyless.io/docs/encryption-keys).

4. **Key Name:&#x20;**&#x44;efine a **Name** of the encryption key, and specify the **Location** as a path to the virtual folder where you want to create it, using slash `/` separators. If the folder does not exist, it will be created together with the encryption key.

5. Define the remaining parameters as follows:

   - **Key Algorithm:&#x20;**&#x43;hoose the Key Algorithm.

   - **Hash Algorithm:&#x20;**&#x43;hoose the Hash Algorithm.

   - **Export Private Key**: if checked, the private key will be exposed (only relevant for Classic Keys).

   - **Gateway:** Choose a Gateway from the Drop-Down list (only relevant to Classic Keys).

6. Click **Next**

   - **Common Name:&#x20;**&#x53;et the Common Name for the certificate.

   - **Subject Alternative Name:&#x20;**&#x41; comma-separated list of DNS alternative names.

   - **Email Addresses:&#x20;**&#x41; comma-separated list of Email Address alternative names.

   - **IP Address SAN:&#x20;**&#x41; comma-separated list of IP Address alternative names.

   - **URI SANs:&#x20;**&#x41; comma-separated list of URI alternative names.

   - **Mark key usage as critical:&#x20;**&#x41;dd **Critical&#x20;**&#x20;to the key usage extension.&#x20;

   - **Key Usage:** Choose the Key Usage from the Drop-Down list.

   - **Extended Key Usage:** Choose the Extended Key Usage from the Drop-Down list.

7. Click **Next:**

   - **Country**: The country to be included in the CSR.

   - **Organization**: The organization name to be included in the CSR.

   - **Department**: The department or organizational unit name.

   - **City**: The city or locality name.

   - **State**: The state, province, or region name.

8. Click **Finish**

A pop-up window displays the generated CSR, allowing you to copy it.

### Issuing a Certificate

To issue and sign a new certificate, use the following command:

```shell Issue Certificate
akeyless clm create certificate \
--issuer-name <my_pki_cert_issuer> \
--csr-file-path ./mycsr.csr \
--outfile pki-certificate.pem
```

Where:

- `issuer-name`: **Required**, the name of the PKI certificate issuer.

- `csr-file-path`: Path to the Certificate Signing Request file.

- `outfile`: Output file path with the certificate. If not provided, the file with the certificate will be created in the same location as the provided public key with the -cert extension.

<Callout icon="✅" theme="okay">
  ### **Tip:**

  You can provide the private key as well as part of the sign command for future certificate renewals using the `key-file-path` option.
</Callout>

You can find the complete list of parameters for this command in the [CLI Reference - Certificates](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-certificate) section.

### Signer Certificate Validation

Before Akeyless issues a certificate, it checks the certificate of the issuer's signing key. Issuance is refused when that certificate is:

* **Expired**: The error reads `the issuer's signer certificate expired on <date>, certificates cannot be issued`.

* **Revoked in Akeyless**: The error reads `the issuer's signer certificate is revoked, certificates cannot be issued`.

The check applies to every issuance from the issuer, including issuances through the CLI, the Console, ACME, SCEP, and automatic renewals.

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  To issue certificates again, give the signing key a new, valid certificate, or set the issuer to use a different signing key.
</Callout>

### Revoke a Certificate

To revoke an existing certificate run the following command:

```shell
akeyless clm revoke certificate \
--name <certificate name> \
--item-id <certificate item id> \
--version <certificate version> \
--serial-number <certificate serial number>
```

Where:

- `name`: Certificate item name to revoke.

- `item-id`: The item ID of the certificate to revoke.

- `serial-number`: The serial number of the certificate to revoke, in `base10` or `hex` format.

- `version`: Certificate version to revoke. Required if `item-id` or `name` are used.

Here you can provide a certificate full name, or use the `item-id` or the certificate `serial-number` instead. If a CRL (Certificate Revocation List) is maintained, the certificate is added to the revocation list.

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  To view the **Certificate Revocation List**, the **PKI Cert Issuer's** signing key **must** include the `cRLSign` extension.
</Callout>

## Working With Certificates in the Console

### Prerequisites

Creating a CA private key and root certificate to build your chain of trust:

1. Log in to the Akeyless Console, and go to **Items > New > Encryption Key > DFC**.

2. Define a **Name** of the key, and specify the **Location** as a path to the virtual folder where you want to create the new key, using slash `/` separators. If the folder does not exist, it will be created together with the key.

3. Define the remaining parameters as follows:

- **Description:** General description of the key (optional).

- **Tags:** Assign tags to the key (optional).

- **Delete Protection:** When enabled, protects the secret from accidental deletion.

- **Type:** The encryption algorithm used for the key.

- **Customer Fragment:** If you have an existing [customer fragment](https://docs.akeyless.io/docs/dfc-overview), you may attach it to the key. If you wish to generate one, please refer to [these instructions](https://docs.akeyless.io/docs/cli-reference-encryption-keys#gen-customer-fragment).

- **Generate-Self-Signed-Certificate:** Enable this option to generate your root CA certificate as part of the key creation.

### Creating a Certificate Issuer

1. Go to **Items > New > PKI Cert Issuer**

2. Define a **Name** of the cert issuer, and specify the **Location** as a path to the virtual folder where you want to create it, using slash `/` separators. If the folder does not exist, it will be created together with the cert issuer.

3. Define the remaining parameters as follows:

   - **Description:** General description of the key (optional).

   - **Tags:** Assign tags to the key (optional).

   - **Delete Protection:** When enabled, protects the secret from accidental deletion.

   - **Signer Key:** The name of the signer key you defined in advance.

   - **Certificate TTL:** The time to the expiration of the certificate.

   - **Allowed domains list:** Specify the allowed domains for the certificates issued.

   - **Allowed URI sans:** Specify the allowed URI for the certificates issued.

4. [Read more about the descriptions of advanced and location parameters.](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-root-ca-issuer).

### Issuing a Certificate

To issue a certificate using an existing PKI issuer through the console, go through the following steps:

1. Go to the folder in which your certificate issuer is located and select it.

2. Under the key details, you will see a button reading **Generate PKI Certificate**, tap it.

3. Fill in the public key (`PEM` format) or the `CSR` .

4. Tap generate, and if all parameters are valid, you will get a certificate.