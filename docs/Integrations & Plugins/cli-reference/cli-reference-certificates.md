---
title: CLI Reference - Certificates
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
This section outlines the CLI commands for [Certificate Lifecycle Management (CLM)](https://docs.akeyless.io/docs/certificate-lifecycle-management) and SSH certificates.

All CLM commands are grouped under `akeyless clm`. The second word is the action, and the third word is the object. For example, `akeyless clm create certificate`.

> ℹ️ **Note:**
>
> The `akeyless clm` commands replace the earlier certificate commands, such as `create-pki-cert-issuer` and `get-pki-certificate`. The earlier commands keep working, and their flag names are accepted by the new commands. See [Legacy Command Mapping](https://docs.akeyless.io/docs/cli-reference-certificates#legacy-command-mapping).

<CLIGeneralFlags />

## CLM Command Overview

| Command | Description |
| --- | --- |
| [clm create signer-key](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-signer-key) | Creates a signer key for an issuer. |
| [clm create root-ca-issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-root-ca-issuer) | Creates a root CA issuer. |
| [clm create intermediate-ca-issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-intermediate-ca-issuer) | Creates an intermediate CA issuer under an existing parent CA issuer. |
| [clm create external-ca-issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-external-ca-issuer) | Creates an issuer that is backed by a public CA target, for example Let's Encrypt, DigiCert, or GlobalSign. |
| [clm create chain-of-trust](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-chain-of-trust) | Creates a root CA issuer and an intermediate CA issuer in one command. |
| [clm create csr](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-csr) | Generates a Certificate Signing Request (CSR) from an existing key, or from a new key that the command generates. |
| [clm create certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-certificate) | Creates a certificate that is signed by a PKI issuer, from a public key, a private key, or a CSR. |
| [clm import certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-import-certificate) | Imports a certificate, and optionally its private key, as a certificate item. |
| [clm get issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-get-issuer) | Gets the details of a PKI certificate issuer. |
| [clm get certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-get-certificate) | Gets the value of a certificate item: the certificate, and optionally its chain and private key. |
| [clm list issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-list-issuer) | Lists the PKI certificate issuers that the caller can access. |
| [clm list certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-list-certificate) | Lists the certificates that the caller can access. |
| [clm update root-ca-issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-update-root-ca-issuer) | Updates a root CA issuer. |
| [clm update intermediate-ca-issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-update-intermediate-ca-issuer) | Updates an intermediate CA issuer. |
| [clm update external-ca-issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-update-external-ca-issuer) | Updates an external CA issuer that is backed by a public CA target. |
| [clm update certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-update-certificate) | Updates a certificate item (value, name, or tags), or the certificate that is attached to a Classic Key when `--signer-key-name` is passed. |
| [clm link issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-link-issuer) | Links a child issuer under a parent issuer. |
| [clm renew certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-renew-certificate) | Renews a PKI certificate. |
| [clm revoke certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-revoke-certificate) | Revokes a certificate and adds it to the Certificate Revocation List (CRL) of its issuer. |
| [clm provision target](https://docs.akeyless.io/docs/cli-reference-certificates#clm-provision-target) | Provisions a certificate to a target, provisions it again, or removes the link between the certificate and the target. |
| [clm discover run](https://docs.akeyless.io/docs/cli-reference-certificates#clm-discover-run) | Starts a certificate discovery scan. |
| [clm discover schedule](https://docs.akeyless.io/docs/cli-reference-certificates#clm-discover-schedule) | Runs a certificate discovery scan on a schedule, at most once every 24 hours. |
| [clm acme eab generate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-acme-eab-generate) | Generates an External Account Binding (EAB) for a certificate issuer. |
| [clm acme account list](https://docs.akeyless.io/docs/cli-reference-certificates#clm-acme-account-list) | Lists the ACME accounts of a certificate issuer. |
| [clm acme account deactivate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-acme-account-deactivate) | Deactivates or deletes an ACME account of a certificate issuer. |
| [clm delete issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-delete-issuer) | Deletes a PKI certificate issuer. |
| [clm delete certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-delete-certificate) | Deletes a certificate item. |

## Common Workflows

The commands are used together. The following table shows the usual order for common tasks.

| Task | Commands, in order |
| --- | --- |
| Build a chain of trust in one step | `clm create chain-of-trust` (ML-DSA with `--key-type classic-key` and `--alg MLDSA65`) |
| Build a post-quantum (ML-DSA) chain of trust step by step | `clm create signer-key`, `clm create root-ca-issuer`, `clm create signer-key`, `clm create csr`, `clm create certificate`, `clm update certificate`, `clm create root-ca-issuer`, `clm link issuer` |
| Add an intermediate CA under an existing root | `clm create intermediate-ca-issuer` |
| Issue a certificate | `clm create csr`, `clm create certificate` |
| Issue a certificate from a public CA | `clm create external-ca-issuer`, `clm create csr`, `clm create certificate`, `clm get certificate` |
| Bring an existing certificate under management | `clm import certificate`, or `clm discover run` |
| Deliver a certificate to a server or cloud service | `clm provision target` |
| Replace a certificate before it expires | `clm renew certificate` |
| Stop trusting a certificate | `clm revoke certificate` |
| Set up certificate authentication | `clm create signer-key`, `clm create root-ca-issuer`, `clm create intermediate-ca-issuer`, `auth-method create cert`, `clm create certificate` |

See [Post-Quantum Cryptography in CLM](https://docs.akeyless.io/docs/clm-post-quantum-cryptography) for the post-quantum flow, and [Certificate Authentication PKI](https://docs.akeyless.io/docs/certificate-authentication-pki) for the certificate authentication flow.

## Create

Commands that create signer keys, issuers, CSRs, and certificates.

### `clm create signer-key`

Creates a signer key for an issuer. The key can be a DFC key (default), a Classic Key, or an existing RSA key that is uploaded with `--import`. Post-quantum ML-DSA signer keys are Classic Keys.

#### Usage

```shell
akeyless clm create signer-key \
--name /pki/keys/root-ca \
--key-type classic-key \
--alg MLDSA65 \
--self-signed true \
--certificate-ttl 3650 \
--conf-file-path ./root-ca.conf \
--gateway-url 'https://<Your-Akeyless-GW-URL>:8000'
```

#### Flags

`-n, --name`: **Required**, signer key name.

`--key-type[=dfc]`: The type of the key to create (dfc/classic-key).

`-a, --alg`: Key algorithm. For `dfc`: `AES128GCM`, `AES256GCM`, `AES128SIV`, `AES256SIV`, `AES128CBC`, `AES256CBC`, `RSA1024`, `RSA2048`, `RSA3072`, `RSA4096`. For `classic-key`: `AES128GCM`, `AES256GCM`, `AES128SIV`, `AES256SIV`, `RSA1024`, `RSA2048`, `RSA3072`, `RSA4096`, `EC256`, `EC384`, `GPG`, `MLDSA44`, `MLDSA65`, `MLDSA87`, `MLKEM768`, `MLKEM1024`, `MLKEM768X25519`. For `--import`: `RSA1024`, `RSA2048`, `RSA3072`, `RSA4096`.

`--import`: Upload an existing RSA private key (`--rsa-key-file-path` or `--rsa-key-data`) as a DFC key instead of generating one. Only the key is uploaded.

`-t, --tag`: List of the tags attached to this key. To specify multiple tags use argument multiple times: -t Tag1 -t Tag2.

`-s, --split-level[=3]`: The number of fragments that the item will be split into (not includes customer fragment). Relevant for dfc keys and `--import`.

`-f, --customer-frg-id`: The customer fragment ID that will be used to create the key (if empty, the key will be created independently of a customer fragment). Relevant for dfc keys and `--import`.

`-u, --gateway-url[=http://localhost:8000]`: Gateway URL (Configuration Management port).

`-p, --key-file-path`: Path to the private key to import: an RSA private key file with `--import`, or the classic key value with `--key-type` classic-key.

`--key-data-base64`: The private key to import, base64 encoded: an RSA private key with `--import`, or the classic key value with `--key-type` classic-key.

`-c, --cert-file-path`: Path to a file that contain the certificate in a PEM format. Relevant for classic keys and `--import`.

`--cert-data-base64`: PEM Certificate in a Base64 format. Relevant for classic keys and `--import`.

`--gpg-alg`: Relevant only if the classic key algorithm is GPG; options: [RSA1024, RSA2048, RSA3072, RSA4096, Ed25519].

`-k, --protection-key-name`: The name of the key that protects the classic key value (if empty, the account default key will be used). Relevant only for `--key-type` classic-key.

`--overwrite[=false]`: When the overwrite flag is set, `--import` only updates an existing key. [true, false].

`--self-signed[=false]`: Whether to generate a self signed certificate with the key. If set, `--certificate-ttl` must be provided.

`--certificate-ttl`: TTL in days for the generated certificate. Required only for `--self-signed`.

`--certificate-common-name`: Common name for the generated certificate. Relevant only for `--self-signed`.

`--certificate-organization`: Organization name for the generated certificate. Relevant only for `--self-signed`.

`--certificate-country`: Country name for the generated certificate. Relevant only for `--self-signed`.

`--certificate-locality`: Locality for the generated certificate. Relevant only for `--self-signed`.

`--certificate-province`: Province name for the generated certificate. Relevant only for `--self-signed`.

`--hash-algorithm[=SHA256]`: Specifies the hash algorithm used for the encryption key's operations, available options: [SHA256, SHA384, SHA512] (only for RSA and EC keys).

`--conf-file-path`: Path to the configuration file that contains csr config data.

`--conf-file-data`: The csr config data in base64 encoding.

`--certificate-format`: The format of the returned certificate [pem/der].

`-e, --expiration-event-in`: How many days before the expiration of the certificate would you like to be notified. To specify multiple events, use argument multiple times: `--expiration-event-in` 1 `--expiration-event-in` 5.

`--auto-rotate`: Whether to automatically rotate every `--rotation-interval` days, or disable existing automatic rotation [true/false].

`--rotation-interval`: The number of days to wait between every automatic rotation (dfc: 7-365, classic-key: 1-365).

`--rotation-event-in`: How many days before the rotation of the item would you like to be notified. To specify multiple events, use argument multiple times: `--rotation-event-in` 1 `--rotation-event-in` 5.

`--item-custom-fields`: Additional custom fields to associate with the item, to specify multiple fields repeat the argument: `--item-custom-fields` fieldName1=value1 `--item-custom-fields` fieldName2=value2.

`-m, --metadata`: Deprecated. Use `--description` instead.

`--description`: Description of the object.

`--delete-protection`: Protection from accidental deletion of this object, [true/false].

> ℹ️ **Post-quantum signer keys:**
>
> ML-DSA signer keys (`MLDSA44`, `MLDSA65`, `MLDSA87`) are Classic Keys, so they need `--key-type classic-key` and a `--gateway-url`. DFC keys support RSA only for signing. `--protection-key-name` applies to Classic Keys only. See [Post-Quantum Cryptography in CLM](https://docs.akeyless.io/docs/clm-post-quantum-cryptography).

#### Related Commands

[clm create root-ca-issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-root-ca-issuer), [clm create csr](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-csr), [clm update certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-update-certificate)

### `clm create root-ca-issuer`

Creates a root CA issuer. Without `--signer-key-name`, the command generates the signer key and its self-signed CA certificate in one step. With `--signer-key-name`, the issuer uses an existing key that already holds a CA certificate. With `--import`, the command imports an RSA key and its CA certificate.

#### Usage

```shell
akeyless clm create root-ca-issuer \
--name /pki/issuers/root-ca \
--signer-key-name /pki/keys/root-ca \
--ttl 1825d \
--allow-any-name \
--not-enforce-hostnames \
--basic-constraints critical,CA:true,pathlen:0 \
--key-usage digital-signature,cert-sign,crl-sign \
--destination-path /pki/certificates/intermediates \
--create-public-crl \
--gw-cluster-url 'https://<Your-Akeyless-GW-URL>:8000'
```

#### Flags

`-n, --name`: **Required**, pKI certificate issuer name.

`-s, --signer-key-name`: A key to sign the certificate with, required in Private CA mode.

`--gw-cluster-url`: The GW cluster URL to issue the certificate from. Required in Public CA mode, to allow CRLs on private CA, or to enable ACME.

`-t, --ttl`: The maximum requested Time To Live for issued certificate by default in seconds, supported formats are s,m,h,d. In case of Public CA, this is based on the CA target's supported maximum TTLs. Not supported for Let's Encrypt, which always uses the CA default lifetime (about 90 days).

`--allowed-domains`: A list of the allowed domains that clients can request to be included in the certificate (in a comma-delimited list).

`--allowed-uri-sans`: A list of the allowed URIs that clients can request to be included in the certificate as part of the URI Subject Alternative Names (in a comma-delimited list).

`--allow-subdomains`: If set, clients can request certificates for subdomains of the allowed domains.

`--not-enforce-hostnames`: If set, any names are allowed for CN and SANs in the certificate and not only a valid host name.

`--allow-any-name`: If set, clients can request certificates for any CN.

`--allowed-ip-sans`: A list of the allowed CIDRs for ips that clients can request to be included in the certificate as part of the IP Subject Alternative Names (in a comma-delimited list).

`--not-require-cn`: If set, clients can request certificates without a CN.

`--server-flag`: If set, certificates will be flagged for server auth use.

`--client-flag`: If set, certificates will be flagged for client auth use.

`--code-signing-flag`: If set, certificates will be flagged for code signing use.

`--extended-key-usage`: A comma-separated list of extended key usages (server-auth, client-auth, code-signing). Sets the matching `--server-flag`, `--client-flag` and `--code-signing-flag`.

`--key-usage`: A comma-separated list of key usages, for example `digital-signature,key-agreement,key-encipherment`. The legacy names (`DigitalSignature,KeyAgreement,KeyEncipherment`) are also accepted. Default: `DigitalSignature,KeyAgreement,KeyEncipherment`.

`--critical-extended-key-usage`: Mark the extended key usage of issued certificates as critical [true/false].

`--critical-key-usage[=true]`: Mark key usage as critical [true/false].

`--organization-units`: A comma-separated list of organizational units (OU) that will be set in the issued certificate.

`--organizations`: A comma-separated list of organizations (O) that will be set in the issued certificate.

`--country`: A comma-separated list of countries that will be set in the issued certificate.

`--locality`: A comma-separated list of localities that will be set in the issued certificate.

`--province`: A comma-separated list of provinces that will be set in the issued certificate.

`--street-address`: A comma-separated list of street addresses that will be set in the issued certificate.

`--postal-code`: A comma-separated list of postal codes that will be set in the issued certificate.

`--destination-path`: A path in Akeyless which to save generated certificates. SCEP-issued certificates are never stored.

`--protect-certificates`: Whether to protect generated certificates from deletion.

`--basic-constraints`: Defines the X.509 Basic Constraints extension for certificates issued by this PKI issuer template. Format: [critical,]CA:true|false[,pathlen:N] (pathlen is ignored when CA:false).

`--max-path-len[=-1]`: The maximum path length for the generated certificate. -1, means unlimited.

`--enable-acme`: If set, the cert issuer will support the acme protocol.

`--enable-scep`: Enable SCEP enrollment [true/false]. Disabled by default.

`--scep-challenge-type`: SCEP challenge type: static or dynamic. Set at issuer creation and cannot be changed later. Defaults to static if SCEP is enabled at creation without a challenge type.

`--scep-ra-key-name`: Name of an existing RSA RA key for dynamic SCEP. If omitted at creation, a new RA key is generated.

`--scep-target`: Existing target for dynamic SCEP. Required when enabling dynamic SCEP at creation.

`--scep-password`: Challenge password for static SCEP only. If omitted when enabling static SCEP at creation, you are prompted for it.

`-e, --expiration-event-in`: How many days before the expiration of the certificate would you like to be notified. To specify multiple events, use argument multiple times: `--expiration-event-in` 1 `--expiration-event-in` 5.

`--allowed-extra-extensions`: A json string that defines the allowed extra extensions for the pki cert issuer.

`--allowed-extra-extensions-file-path`: A path to a file containing a json string that defines the allowed extra extensions for the pki cert issuer.

`--allow-copy-ext-from-csr`: If set, will allow copying the extra extensions from the csr file (if given).

`--create-public-crl`: Set this to allow the cert issuer will expose a public CRL endpoint.

`--create-private-crl`: Set this to allow the issuer will expose a CRL endpoint in the Gateway.

`--create-private-ocsp`: Set this to enable an OCSP endpoint in the Gateway and include its URL in AIA.

`--create-public-ocsp`: Set this to enable a public OCSP endpoint and include its URL in AIA (served by UAM and includes account id).

`--ocsp-ttl`: OCSP NextUpdate window for OCSP responses (min 10m). Supports s,m,h,d suffix.

`--auto-renew`: Automatically renew certificates before expiration.

`--scheduled-renew`: Number of days before expiration to renew certificates.

`--disable-wildcards[=false]`: If set, generation of wildcard certificates will be disabled.

`--split-certificate-chain[=false]`: When enabled, separates the leaf certificate from the certificate chain.

`--description`: Description of the object.

`--item-custom-fields`: Additional custom fields to associate with the item, to specify multiple fields repeat the argument: `--item-custom-fields` fieldName1=value1 `--item-custom-fields` fieldName2=value2.

`--delete-protection`: Protection from accidental deletion of this object, [true/false].

`--tag`: List of the tags attached to this key. To specify multiple tags use argument multiple times: `--tag` Tag1 `--tag` Tag2.

`--key-type[=dfc]`: The type of the key to generate (dfc/classic-key). Used when the key is generated by the command.

`-a, --alg[=RSA4096]`: The algorithm to use for generating the new key (RSA2048/RSA3072/RSA4096; a classic key also accepts the elliptic-curve algorithms and MLDSA44/MLDSA65/MLDSA87).

`--split-level[=3]`: The number of fragments that the DFC key will be split into.

`-k, --protection-key-name`: The name of a key that is used to encrypt the secret values of a generated classic key (if empty, the account default protection key is used).

`--import`: Import the key and the CA certificate that you provide (`--key-file-path`/--key-data-base64 and `--cert-file-path`/--cert-data-base64) instead of generating them.

`--key-file-path`: Path to the RSA private key file to import (with `--import`).

`--key-data-base64`: The RSA private key to import (PEM or OpenSSH), base64 encoded (with `--import`).

`--cert-file-path`: Path to the CA certificate file (PEM) to import (with `--import`).

`--cert-data-base64`: The CA certificate to import (PEM), base64 encoded (with `--import`).

> ℹ️ **ML-DSA signer key:**
>
> The command can generate an ML-DSA signer key with `--key-type classic-key`, `--alg MLDSA65`, and a `--gateway-url`. An existing ML-DSA Classic Key is passed with `--signer-key-name`. An ML-DSA signer key cannot be combined with `--create-private-ocsp` or `--create-public-ocsp`, and every Gateway that signs with the key must run version `5.9.0` or later.
>
> **Basic Constraints:**
>
> With `--signer-key-name`, `--basic-constraints` and `--max-path-len` set the policy for the certificates that the issuer signs. Use `CA:true` on an issuer that signs intermediate CA certificates from a CSR. When the command generates or imports the key, the two flags describe the CA certificate of the root itself instead. The default is `CA:true` with a path length of `1`, and `CA:false` is refused.

#### Related Commands

[clm create signer-key](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-signer-key), [clm create intermediate-ca-issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-intermediate-ca-issuer), [clm create chain-of-trust](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-chain-of-trust), [clm link issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-link-issuer)

### `clm create intermediate-ca-issuer`

Creates an intermediate CA issuer under an existing parent CA issuer. The parent signs the CA certificate of the intermediate. Without `--signer-key-name`, the command generates a DFC RSA signer key.

#### Usage

```shell
akeyless clm create intermediate-ca-issuer \
--name /pki/intermediate-ca \
--parent-ca-issuer /pki/issuers/root-ca \
--allowed-domains example.com \
--ttl 90d \
--gw-cluster-url 'https://<Your-Akeyless-GW-URL>:8000'
```

#### Flags

`-n, --name`: **Required**, base path for derived intermediate CA resources.

`--parent-ca-issuer`: Parent PKI certificate issuer name.

`--key-type[=dfc]`: The type of the key to generate (dfc/classic-key). Used when the key is generated by the command.

`-a, --alg[=RSA4096]`: The algorithm to use for generating the new key (RSA2048 or RSA4096). The command creates a DFC key.

`--split-level[=3]`: The number of fragments that the DFC key will be split into.

`-k, --protection-key-name`: The name of a key that is used to encrypt the secret values of a generated classic key (if empty, the account default protection key is used).

`--import`: Import the key and the CA certificate that you provide (`--key-file-path`/--key-data-base64 and `--cert-file-path`/--cert-data-base64) instead of generating them.

`--key-file-path`: Path to the RSA private key file to import (with `--import`).

`--key-data-base64`: The RSA private key to import (PEM or OpenSSH), base64 encoded (with `--import`).

`--cert-file-path`: Path to the CA certificate file (PEM) to import (with `--import`).

`--cert-data-base64`: The CA certificate to import (PEM), base64 encoded (with `--import`).

`--common-name`: Optional Common Name for the intermediate CA certificate.

`-s, --signer-key-name`: A key to sign the certificate with, required in Private CA mode.

`--gw-cluster-url`: The GW cluster URL to issue the certificate from. Required in Public CA mode, to allow CRLs on private CA, or to enable ACME.

`-t, --ttl`: The maximum requested Time To Live for issued certificate by default in seconds, supported formats are s,m,h,d. In case of Public CA, this is based on the CA target's supported maximum TTLs. Not supported for Let's Encrypt, which always uses the CA default lifetime (about 90 days).

`--allowed-domains`: A list of the allowed domains that clients can request to be included in the certificate (in a comma-delimited list).

`--allowed-uri-sans`: A list of the allowed URIs that clients can request to be included in the certificate as part of the URI Subject Alternative Names (in a comma-delimited list).

`--allow-subdomains`: If set, clients can request certificates for subdomains of the allowed domains.

`--not-enforce-hostnames`: If set, any names are allowed for CN and SANs in the certificate and not only a valid host name.

`--allow-any-name`: If set, clients can request certificates for any CN.

`--allowed-ip-sans`: A list of the allowed CIDRs for ips that clients can request to be included in the certificate as part of the IP Subject Alternative Names (in a comma-delimited list).

`--not-require-cn`: If set, clients can request certificates without a CN.

`--server-flag`: If set, certificates will be flagged for server auth use.

`--client-flag`: If set, certificates will be flagged for client auth use.

`--code-signing-flag`: If set, certificates will be flagged for code signing use.

`--extended-key-usage`: A comma-separated list of extended key usages (server-auth, client-auth, code-signing). Sets the matching `--server-flag`, `--client-flag` and `--code-signing-flag`.

`--key-usage`: A comma-separated list of key usages, for example `digital-signature,key-agreement,key-encipherment`. The legacy names (`DigitalSignature,KeyAgreement,KeyEncipherment`) are also accepted. Default: `DigitalSignature,KeyAgreement,KeyEncipherment`.

`--critical-extended-key-usage`: Mark the extended key usage of issued certificates as critical [true/false].

`--critical-key-usage[=true]`: Mark key usage as critical [true/false].

`--organization-units`: A comma-separated list of organizational units (OU) that will be set in the issued certificate.

`--organizations`: A comma-separated list of organizations (O) that will be set in the issued certificate.

`--country`: A comma-separated list of countries that will be set in the issued certificate.

`--locality`: A comma-separated list of localities that will be set in the issued certificate.

`--province`: A comma-separated list of provinces that will be set in the issued certificate.

`--street-address`: A comma-separated list of street addresses that will be set in the issued certificate.

`--postal-code`: A comma-separated list of postal codes that will be set in the issued certificate.

`--destination-path`: A path in Akeyless which to save generated certificates. SCEP-issued certificates are never stored.

`--protect-certificates`: Whether to protect generated certificates from deletion.

`--basic-constraints`: Defines the X.509 Basic Constraints extension for certificates issued by this PKI issuer template. Format: [critical,]CA:true|false[,pathlen:N] (pathlen is ignored when CA:false).

`--max-path-len[=-1]`: The maximum path length for the generated certificate. -1, means unlimited.

`--enable-acme`: If set, the cert issuer will support the acme protocol.

`--enable-scep`: Enable SCEP enrollment [true/false]. Disabled by default.

`--scep-challenge-type`: SCEP challenge type: static or dynamic. Set at issuer creation and cannot be changed later. Defaults to static if SCEP is enabled at creation without a challenge type.

`--scep-ra-key-name`: Name of an existing RSA RA key for dynamic SCEP. If omitted at creation, a new RA key is generated.

`--scep-target`: Existing target for dynamic SCEP. Required when enabling dynamic SCEP at creation.

`--scep-password`: Challenge password for static SCEP only. If omitted when enabling static SCEP at creation, you are prompted for it.

`-e, --expiration-event-in`: How many days before the expiration of the certificate would you like to be notified. To specify multiple events, use argument multiple times: `--expiration-event-in` 1 `--expiration-event-in` 5.

`--allowed-extra-extensions`: A json string that defines the allowed extra extensions for the pki cert issuer.

`--allowed-extra-extensions-file-path`: A path to a file containing a json string that defines the allowed extra extensions for the pki cert issuer.

`--allow-copy-ext-from-csr`: If set, will allow copying the extra extensions from the csr file (if given).

`--create-public-crl`: Set this to allow the cert issuer will expose a public CRL endpoint.

`--create-private-crl`: Set this to allow the issuer will expose a CRL endpoint in the Gateway.

`--create-private-ocsp`: Set this to enable an OCSP endpoint in the Gateway and include its URL in AIA.

`--create-public-ocsp`: Set this to enable a public OCSP endpoint and include its URL in AIA (served by UAM and includes account id).

`--ocsp-ttl`: OCSP NextUpdate window for OCSP responses (min 10m). Supports s,m,h,d suffix.

`--auto-renew`: Automatically renew certificates before expiration.

`--scheduled-renew`: Number of days before expiration to renew certificates.

`--disable-wildcards[=false]`: If set, generation of wildcard certificates will be disabled.

`--split-certificate-chain[=false]`: When enabled, separates the leaf certificate from the certificate chain.

`--description`: Description of the object.

`--item-custom-fields`: Additional custom fields to associate with the item, to specify multiple fields repeat the argument: `--item-custom-fields` fieldName1=value1 `--item-custom-fields` fieldName2=value2.

`--delete-protection`: Protection from accidental deletion of this object, [true/false].

`-u, --gateway-url[=http://localhost:8000]`: Gateway URL (Configuration Management port).

`--tag`: List of the tags attached to the issuer. To specify multiple tags use argument multiple times: `--tag` Tag1 `--tag` Tag2.

> ℹ️ **Key types:**
>
> The parent must be a private CA issuer with a DFC RSA signer key, and the intermediate key must be a DFC RSA 2048 or RSA 4096 key. For an ML-DSA root and intermediate CA, use [clm create chain-of-trust](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-chain-of-trust) with `--key-type classic-key` and `--alg MLDSA65`, or follow the manual flow in [Build a Chain of Trust Manually](https://docs.akeyless.io/docs/ca-chain-of-trust-manually).
>
> **SCEP:**
>
> SCEP options cannot be combined with `--signer-key-name` or `--import`. SCEP and ACME cannot both be enabled on the same issuer.

#### Related Commands

[clm create root-ca-issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-root-ca-issuer), [clm link issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-link-issuer), [clm create certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-certificate)

### `clm create external-ca-issuer`

Creates an issuer that is backed by a public CA target, for example Let's Encrypt, DigiCert, or GlobalSign.

#### Usage

```shell
akeyless clm create external-ca-issuer \
--name /pki/issuers/public-ca \
--ca-target /targets/lets-encrypt \
--allowed-domains example.com \
--destination-path /pki/certificates/public \
--ttl 90d \
--gw-cluster-url 'https://<Your-Akeyless-GW-URL>:8000'
```

#### Flags

`-n, --name`: **Required**, pKI certificate issuer name.

`-s, --signer-key-name`: A key to sign the certificate with, required in Private CA mode.

`--gw-cluster-url`: The GW cluster URL to issue the certificate from. Required in Public CA mode, to allow CRLs on private CA, or to enable ACME.

`-t, --ttl`: The maximum requested Time To Live for issued certificate by default in seconds, supported formats are s,m,h,d. In case of Public CA, this is based on the CA target's supported maximum TTLs. Not supported for Let's Encrypt, which always uses the CA default lifetime (about 90 days).

`--allowed-domains`: A list of the allowed domains that clients can request to be included in the certificate (in a comma-delimited list).

`--allowed-uri-sans`: A list of the allowed URIs that clients can request to be included in the certificate as part of the URI Subject Alternative Names (in a comma-delimited list).

`--allow-subdomains`: If set, clients can request certificates for subdomains of the allowed domains.

`--not-enforce-hostnames`: If set, any names are allowed for CN and SANs in the certificate and not only a valid host name.

`--allow-any-name`: If set, clients can request certificates for any CN.

`--allowed-ip-sans`: A list of the allowed CIDRs for ips that clients can request to be included in the certificate as part of the IP Subject Alternative Names (in a comma-delimited list).

`--not-require-cn`: If set, clients can request certificates without a CN.

`--server-flag`: If set, certificates will be flagged for server auth use.

`--client-flag`: If set, certificates will be flagged for client auth use.

`--code-signing-flag`: If set, certificates will be flagged for code signing use.

`--extended-key-usage`: A comma-separated list of extended key usages (server-auth, client-auth, code-signing). Sets the matching `--server-flag`, `--client-flag` and `--code-signing-flag`.

`--key-usage`: A comma-separated list of key usages, for example `digital-signature,key-agreement,key-encipherment`. The legacy names (`DigitalSignature,KeyAgreement,KeyEncipherment`) are also accepted. Default: `DigitalSignature,KeyAgreement,KeyEncipherment`.

`--critical-extended-key-usage`: Mark the extended key usage of issued certificates as critical [true/false].

`--critical-key-usage[=true]`: Mark key usage as critical [true/false].

`--organization-units`: A comma-separated list of organizational units (OU) that will be set in the issued certificate.

`--organizations`: A comma-separated list of organizations (O) that will be set in the issued certificate.

`--country`: A comma-separated list of countries that will be set in the issued certificate.

`--locality`: A comma-separated list of localities that will be set in the issued certificate.

`--province`: A comma-separated list of provinces that will be set in the issued certificate.

`--street-address`: A comma-separated list of street addresses that will be set in the issued certificate.

`--postal-code`: A comma-separated list of postal codes that will be set in the issued certificate.

`--destination-path`: A path in Akeyless which to save generated certificates. SCEP-issued certificates are never stored.

`--protect-certificates`: Whether to protect generated certificates from deletion.

`--basic-constraints`: Defines the X.509 Basic Constraints extension for certificates issued by this PKI issuer template. Format: [critical,]CA:true|false[,pathlen:N] (pathlen is ignored when CA:false).

`--max-path-len[=-1]`: The maximum path length for the generated certificate. -1, means unlimited.

`--enable-acme`: If set, the cert issuer will support the acme protocol.

`--enable-scep`: Enable SCEP enrollment [true/false]. Disabled by default.

`--scep-challenge-type`: SCEP challenge type: static or dynamic. Set at issuer creation and cannot be changed later. Defaults to static if SCEP is enabled at creation without a challenge type.

`--scep-ra-key-name`: Name of an existing RSA RA key for dynamic SCEP. If omitted at creation, a new RA key is generated.

`--scep-target`: Existing target for dynamic SCEP. Required when enabling dynamic SCEP at creation.

`--scep-password`: Challenge password for static SCEP only. If omitted when enabling static SCEP at creation, you are prompted for it.

`-e, --expiration-event-in`: How many days before the expiration of the certificate would you like to be notified. To specify multiple events, use argument multiple times: `--expiration-event-in` 1 `--expiration-event-in` 5.

`--allowed-extra-extensions`: A json string that defines the allowed extra extensions for the pki cert issuer.

`--allowed-extra-extensions-file-path`: A path to a file containing a json string that defines the allowed extra extensions for the pki cert issuer.

`--allow-copy-ext-from-csr`: If set, will allow copying the extra extensions from the csr file (if given).

`--create-public-crl`: Set this to allow the cert issuer will expose a public CRL endpoint.

`--create-private-crl`: Set this to allow the issuer will expose a CRL endpoint in the Gateway.

`--create-private-ocsp`: Set this to enable an OCSP endpoint in the Gateway and include its URL in AIA.

`--create-public-ocsp`: Set this to enable a public OCSP endpoint and include its URL in AIA (served by UAM and includes account id).

`--ocsp-ttl`: OCSP NextUpdate window for OCSP responses (min 10m). Supports s,m,h,d suffix.

`--auto-renew`: Automatically renew certificates before expiration.

`--scheduled-renew`: Number of days before expiration to renew certificates.

`--disable-wildcards[=false]`: If set, generation of wildcard certificates will be disabled.

`--split-certificate-chain[=false]`: When enabled, separates the leaf certificate from the certificate chain.

`--description`: Description of the object.

`--item-custom-fields`: Additional custom fields to associate with the item, to specify multiple fields repeat the argument: `--item-custom-fields` fieldName1=value1 `--item-custom-fields` fieldName2=value2.

`--delete-protection`: Protection from accidental deletion of this object, [true/false].

`--tag`: List of the tags attached to this key. To specify multiple tags use argument multiple times: `--tag` Tag1 `--tag` Tag2.

`--ca-target`: The name of an existing public CA target to attach this issuer to.

`--eab-required[=true]`: The Akeyless ACME server always requires External Account Binding, so only true is accepted.

> ℹ️ **External Account Binding:**
>
> `--eab-required` accepts only `true`. The Akeyless ACME server always requires External Account Binding.
>
> **ML-DSA keys:**
>
> Public CA issuers refuse certificate requests for ML-DSA keys.

#### Related Commands

[clm create certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-certificate), [clm get certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-get-certificate)

### `clm create chain-of-trust`

Creates a root CA issuer and an intermediate CA issuer in one command. If a later step fails, the command removes the items it created.

#### Usage

```shell
akeyless clm create chain-of-trust \
--pki-chain-name /pki/my-chain \
--key-type classic-key \
--alg MLDSA65 \
--allowed-domains example.com \
--extended-key-usage server-auth,client-auth \
--ttl-intermediate 90d \
--gateway-url 'https://<Your-Akeyless-GW-URL>:8000'
```

#### Flags

`-n, --pki-chain-name`: **Required**, pKI certificate issuer name.

`--allowed-domains`: A list of the allowed domains that clients can request to be included in the certificate (in a comma-delimited list).

`--common-name-root`: Common name of the root CA certificate (default: `<chain name>` Root CA).

`--common-name-intermediate`: Common name of the intermediate CA certificate (default: `<chain name>` Intermediate CA).

`--extended-key-usage[=server-auth,client-auth]`: A comma separated list of extended key usage for the intermediate (server-auth / client-auth / code-signing).

`--key-type[=dfc]`: The type of the key to generate (dfc/classic-key).

`-a, --alg[=RSA4096]`: The algorithm (RSA/Elliptic-curve/MLDSA44/MLDSA65/MLDSA87) to use for generating the new key.

`--max-path-len[=1]`: The maximum number of intermediate certificates that can appear in a certification path.

`--basic-constraints`: The X.509 Basic Constraints of the root CA certificate. Format: [critical,]CA:true[,pathlen:N]. pathlen sets `--max-path-len`.

`-t, --ttl-intermediate`: The maximum requested Time To Live for issued certificate by default in seconds, supported formats are s,m,h,d. For the intermediate CA certificate and its issuer.

`--ttl-root`: The Time To Live of the root CA certificate and its issuer. Supported formats are `s`, `m`, `h`, `d`. Default: the value of `--ttl-intermediate`.

`-u, --gateway-url[=http://localhost:8000]`: Gateway URL (Configuration Management port).

`--gw-cluster-url`: The GW cluster URL of both issuers. Required to create CRL or OCSP endpoints, enable ACME or auto renewal.

`--create-public-crl`: Set this to allow both issuers to expose a public CRL endpoint.

`--create-private-ocsp`: Set this to enable an OCSP endpoint in the Gateway for both issuers and include its URL in AIA.

`--enable-acme`: If set, the intermediate issuer will support the acme protocol.

`-e, --expiration-event-in`: How many days before the expiration of a certificate would you like to be notified (intermediate issuer). To specify multiple events, use argument multiple times: `--expiration-event-in` 1 `--expiration-event-in` 5.

`--auto-renew`: Automatically renew certificates of the intermediate issuer before expiration.

`-k, --protection-key-name`: The name of a key that used to encrypt the secrets values (if empty, the account default protectionKey key will be used).

`-s, --split-level[=3]`: The number of fragments that the item will be split into.

`--delete-protection`: Protection from accidental deletion of this object, [true/false].

> ℹ️ **Key algorithms:**
>
> `--alg` accepts RSA algorithms for `--key-type dfc`. For `--key-type classic-key`, it accepts RSA, elliptic-curve, and ML-DSA (`MLDSA44`, `MLDSA65`, `MLDSA87`) algorithms. The default is a DFC `RSA4096` key, so a post-quantum chain needs both `--key-type classic-key` and `--alg`. OCSP is not available with ML-DSA keys.

#### Related Commands

[clm create root-ca-issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-root-ca-issuer), [clm create intermediate-ca-issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-intermediate-ca-issuer), [clm create certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-certificate)

### `clm create csr`

Generates a Certificate Signing Request (CSR) from an existing key, or from a new key that the command generates.

#### Usage

```shell
akeyless clm create csr \
--name /pki/keys/app-1 \
--alg MLDSA65 \
--common-name app-1.example.com \
--gateway-url 'https://<Your-Akeyless-GW-URL>:8000' > app-1.csr
```

#### Flags

`-n, --name`: **Required**, the key name.

`-g, --generate-key`: Generate a new key for the csr [true/false]. Default true; when omitted, a key is generated only if `--alg` is given, so an existing key can be used without it.

`-k, --key-type[=classic-key]`: **Required**, the type of the key to generate (classic-key/dfc).

`--export-private-key[=false]`: If set the private key will be provided.

`-a, --alg`: The algorithm (RSA/Elliptic-curve/MLDSA44/MLDSA65/MLDSA87) to use for generating the new key.

`--hash-algorithm[=SHA256]`: Specifies the hash algorithm used for the encryption key's operations, available options: [SHA256, SHA384, SHA512] (only for RSA and EC keys).

`-c, --common-name`: **Required**, the common name to be included in the CSR certificate.

`--certificate-type`: A comma-separated list of certificate types to include in the CSR (ssl-client/ssl-server/certificate-signing). Default ssl-server when neither `--certificate-type` nor `--key-usage` is given.

`--key-usage`: A comma-separated list of key usages to include in the CSR (digital-signature/non-repudiation/key-encipherment/data-encipherment/key-agreement/cert-sign/crl-sign/encipher-only/decipher-only; the legacy names are accepted).

`--extended-key-usage`: A comma-separated list of extended key usages to include in the CSR (client-auth/server-auth/code-signing; the legacy names are accepted).

`--critical`: Add critical to the key usage extension (will be false if not added).

`--organizations`: The organization to be included in the CSR.

`--organization-units`: The organizational unit to be included in the CSR.

`--locality`: The locality to be included in the CSR.

`--province`: The province to be included in the CSR.

`--country`: The country to be included in the CSR.

`--alt-names`: A comma-separated list of dns alternative names.

`--email-addresses`: A comma-separated list of email addresses alternative names.

`--ip-addresses`: A comma-separated list of ip addresses alternative names.

`--uri-sans`: A comma-separated list of uri alternative names.

`-u, --gateway-url[=http://localhost:8000]`: Gateway URL (Configuration Management port).

`-s, --split-level[=3]`: The number of fragments that the item will be split into (not includes customer fragment, relevant only for dfc keys).

`-f, --customer-frg-id`: The customer fragment ID that will be used to create the key (if empty, the key will be created independently of a customer fragment, relevant only for dfc keys).

> ℹ️ **Key generation:**
>
> A new key is generated only when `--alg` is passed. Without `--alg`, the command uses the existing key in `--name`.
>
> **ML-DSA keys:**
>
> `--alg` can generate an ML-DSA Classic Key (`MLDSA44`, `MLDSA65`, `MLDSA87`), which needs a `--gateway-url`. For a new ML-DSA key without `--certificate-type` or `--key-usage`, the certificate type is `ssl-client`, because an ML-DSA key cannot be used for encryption. DFC keys support RSA only. `--export-private-key` is refused for an ML-DSA key and for DFC keys.

#### Related Commands

[clm create signer-key](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-signer-key), [clm create certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-certificate)

### `clm create certificate`

Creates a certificate that is signed by a PKI issuer, from a public key, a private key, or a CSR.

#### Usage

```shell
akeyless clm create certificate \
--issuer-name /pki/issuers/intermediate-ca \
--csr-file-path ./app-1.csr \
--ttl 30d \
--outfile ./app-1.crt
```

#### Flags

`--issuer-name`: The name of the PKI certificate issuer.

`-k, --key-file-path`: The client public or private key file path (in case of a private key, it will be used to extract the public key).

`--key-data-base64`: Pki key file contents encoded using base64. If this option is used, the certificate will be printed to stdout.

`--csr-file-path`: Path to Certificate Signing Request file to generate the certificate with.

`--csr-data-base64`: Certificate Signing Request contents encoded in base64 to generate the certificate with (if csr-file-path is provided this flag is ignored).

`-c, --common-name`: The common name to be included in the PKI certificate (if CSR is supplied this flag is ignored).

`--alt-names`: The Subject Alternative Names to be included in the PKI certificate (if CSR is supplied this flag is ignored).

`--uri-sans`: The URI Subject Alternative Names to be included in the PKI certificate (if CSR is supplied this flag is ignored).

`-t, --ttl`: Updated certificate lifetime (must be less than the Certificate Issuer default TTL). Default in seconds, supported formats are s,m,h,d. Ignored for Let's Encrypt public CA issuers, which always use the CA default lifetime (about 90 days).

`--max-path-len[=-1]`: The maximum path length for the generated certificate. -1, means unlimited unless the signing certificate has a maximum path length set.

`--is-ca`: Request a CA certificate (subordinate CA). The issuer must be a private CA issuer that may issue subordinate CA certificates; the certificate is limited by the issuer's CA certificate (path length, validity).

`--basic-constraints`: The X.509 Basic Constraints of the requested certificate. Format: [critical,]CA:true|false[,pathlen:N]. CA:true is the same as `--is-ca` and pathlen sets `--max-path-len`; the default is CA:false.

`--extended-key-usage`: A comma-separated list of extended key usage requests which will be used for certificate issuance. Supported values: 'server-auth', 'client-auth', 'code-signing', 'email-protection', 'time-stamping', 'ocsp-signing', 'any'. They must be allowed by the issuer. If critical is present the extension will be marked as critical.

`--critical-extended-key-usage`: Mark the extended key usage of the certificate as critical [true/false].

`--key-usage`: A comma-separated list of key usages of the certificate (digital-signature, non-repudiation, key-encipherment, data-encipherment, key-agreement, cert-sign, crl-sign, encipher-only, decipher-only). They must be a subset of the issuer's key usages.

`--critical-key-usage`: Mark the key usage of the certificate as critical [true/false]. The key usage of the certificate is critical when the issuer's is, or when this is true.

`--allow-copy-ext-from-csr`: Copy the extensions of the CSR into the certificate. The extensions of a CSR are copied whenever the issuer allows it (`--allow-copy-ext-from-csr` on the issuer), so this flag only states the intent.

`-e, --expiration-event-in`: How many days before the expiration of the certificate would you like to be notified. To specify multiple events, use argument multiple times: `--expiration-event-in` 1 `--expiration-event-in` 5.

`--destination-path`: The path to save the certificate in, instead of the issuer's destination path (needs Create permission on the path).

`--extra-extensions`: A json string that defines the requested extra extensions for the certificate.

`--extra-extensions-file-path`: A path to a file containing a json string that defines the requested extra extensions for the certificate.

`--signing-mode[=issuer]`: The signing mode: issuer (sign with the PKI issuer) or classic-key (sign with the classic key `--signer-key-name`, checked against the policy of `--issuer-name`).

`--signer-key-name`: The classic key to sign the certificate with (classic-key signing mode).

`--signer-key-version`: The version of the classic key to sign with (classic-key signing mode).

`--unconstrained`: Sign without checking the certificate against the policy of `--issuer-name` (classic-key signing mode).

`--output-mode[=files]`: The output: files (the certificate, written to `--outfile` or printed) or kube-exec-creds (an ExecCredential for kubectl; needs an RSA private key).

`-a, --api-version[=v1]`: Client authentication API version (kube-exec-creds output mode).

`-o, --outfile`: Output file path with the certificate. If not provided, the file with the certificate will be created in the same location of the provided public key with the -cert extension.

> ℹ️ **ML-DSA keys:**
>
> A private CA issuer can issue a certificate for an ML-DSA (`MLDSA44`, `MLDSA65`, `MLDSA87`) key that is supplied as a public key, a PKCS#8 private key, or a CSR. The Key Usage of the certificate is limited to `digitalSignature`, `contentCommitment`, `keyCertSign`, and `cRLSign`. Public CA issuers refuse ML-DSA keys. `--is-ca` needs an RSA 2048 or RSA 4096 key and a parent issuer with a DFC RSA signer key.
>
> **Other modes:**
>
> `--signing-mode classic-key` signs with the Classic Key in `--signer-key-name` instead of the signer key of the issuer. `--output-mode kube-exec-creds` returns an `ExecCredential` for `kubectl` and needs an RSA private key.
>
> **Public CA validation:**
>
> For an HTTP-01 challenge, the second step still uses [validate-certificate-challenge](https://docs.akeyless.io/docs/cli-reference-certificates#validate-certificate-challenge).

#### Related Commands

[clm create csr](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-csr), [clm get certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-get-certificate), [clm renew certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-renew-certificate), [clm revoke certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-revoke-certificate)

## Import

Commands that import existing certificates.

### `clm import certificate`

Imports a certificate, and optionally its private key, as a certificate item. Supported formats are PEM, CER, CRT, PFX, and P12.

#### Usage

```shell
akeyless clm import certificate \
--name /pki/certificates/imported/app-2 \
--cert-file-path ./app-2.pem \
--key-file-path ./app-2-key.pem \
--expiration-event-in 30
```

#### Flags

`-n, --name`: **Required**, certificate name.

`-c, --cert-file-path`: Path to a file that contain the certificate. Supported formats are: pem,cer,crt,pfx,p12.

`--cert-data-base64`: Content of the certificate in a Base64 format.

`--format[=pem]`: Format of the certificate and private key, possible values: cer,crt,pem,pfx,p12. Required when passing inline certificate content with `--cert-data-base64` or `--key-data-base64`, otherwise format is derived from the file extension.

`--passphrase`: Passphrase to decrypt pkcs12/pks certificate data.

`-p, --key-file-path`: Path to the file with the certificate's private key. The format should be the same as provided for the certificate.

`--key-data-base64`: Content of the certificate's private key in a Base64 format.

`-e, --expiration-event-in`: How many days before the expiration of the certificate would you like to be notified. To specify multiple events, use argument multiple times: `--expiration-event-in` 1 `--expiration-event-in` 5.

`-k, --key`: The name of a key to use to encrypt the certificate's key' (if empty, the account default protectionKey key will be used).

`-t, --tag`: Add tags attached to this object. To specify multiple tags use argument multiple times: `--tag` Tag1 -t Tag2.

`--item-custom-fields`: Additional custom fields to associate with the item, to specify multiple fields repeat the argument: `--item-custom-fields` fieldName1=value1 `--item-custom-fields` fieldName2=value2.

`-m, --metadata`: Deprecated. Use `--description` instead.

`--description`: Description of the object.

`--delete-protection`: Protection from accidental deletion of this object, [true/false].

#### Related Commands

[clm get certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-get-certificate), [clm update certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-update-certificate), [clm provision target](https://docs.akeyless.io/docs/cli-reference-certificates#clm-provision-target)

## Get and List

Commands that read issuers and certificates.

### `clm get issuer`

Gets the details of a PKI certificate issuer. The command refuses items that are not issuers.

#### Usage

```shell
akeyless clm get issuer \
--name /pki/issuers/intermediate-ca \
--show-endpoints \
--include-chain
```

#### Flags

`-n, --name`: Issuer name.

`-d, --display-id`: The display id of the issuer.

`-I, --item-id`: Item id of the issuer.

`--show-versions[=false]`: Include all issuer versions in reply.

`--gateway-details[=false]`: Output will include additional gateway details (for example cluster URL).

`--bastion-details[=false]`: Output will include additional bastion details.

`--services-details[=false]`: Include all associated services details.

`--der-certificate-format[=false]`: The certificate will be displayed in DER format.

`--item-custom-fields-details[=false]`: Include all item custom fields details.

`--show-endpoints[=false]`: Print the CRL URL(s), the OCSP URL(s) and the ACME directory URL (when ACME is enabled) of the issuer.

`--output-format[=pem]`: The format of the issuer certificate: pem or der.

`--include-chain[=false]`: Add the PEM certificate chain of the issuer (its certificate, then its parent issuers' up to the root) to the output.

`--accessibility[=regular]`: In case of an item in a user's personal folder [regular/personal].

#### Related Commands

[clm list issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-list-issuer), [clm update root-ca-issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-update-root-ca-issuer)

### `clm get certificate`

Gets the value of a certificate item: the certificate, and optionally its chain and private key.

#### Usage

```shell
akeyless clm get certificate \
--name /pki/certificates/app-1.example.com \
--certificate-file-output ./app-1.crt
```

#### Flags

`-n, --name`: Certificate name.

`-d, --display-id`: Certificate display ID.

`--version`: Certificate version.

`-c, --issuer-name`: The parent PKI Certificate Issuer's name of the certificate, required when used with display-id and token.

`--certificate-file-output`: File to write the certificates to.

`--private-key-file-output`: File to write the private key to.

`--issuance-token`: Token for getting the issued certificate.

`--output-format[=pem]`: Format to download the certificate in [pem/pfx/jks], jks requires a password, and so does pfx unless the certificate was imported as pfx and `--include-private-key` is set (then it is downloaded as it is, with its private key).

`--password`: Password to protect the pfx/jks file, required when format is jks, and when format is pfx unless the certificate was imported as pfx and `--include-private-key` is set (then it is downloaded as it is, with its private key).

`--include-private-key`: If set, includes the private key in the pfx/jks file, only relevant when format is pfx or jks. For a certificate imported as pfx, it also lets format pfx without a password return the stored file as it is.

`--extract-pem`: If set, a certificate stored as pfx/p12 is returned as a PEM chain and a PEM private key instead of the stored file (needs a certificate imported with a version that keeps its PEM, otherwise import it again).

`--leaf-only`: If set, downloads only the leaf certificate instead of the full chain, only available for certificates issued with split certificate chain enabled.

`--include-chain`: Whether to download the full chain [true/false]. false downloads only the leaf certificate (same as `--leaf-only`), only available for certificates issued with split certificate chain enabled. Cannot be used together with `--leaf-only`.

`--verify`: Verify the certificate: its signature chain up to the top certificate of the chain returned with it, and its validity period. Fails when the certificate does not verify. Needs the full chain in PEM format.

`--signer-key-name`: With `--verify`: the classic key to verify the PKI certificate with (the legacy verify-pki-cert-with-classic-key); needs `--signer-key-version` and `--pki-cert`, and no certificate name.

`--signer-key-version`: With `--verify` and `--signer-key-name`: the version of the classic key.

`--pki-cert`: With `--verify` and `--signer-key-name`: the PKI certificate that will be verified, in Base64 format.

`--ignore-cache[=false]`: Retrieve the Secret value without checking the Gateway's cache [true/false]. This flag is only relevant when using the REST API.

> ℹ️ **ML-DSA certificates:**
>
> `--output-format pfx` and `--output-format jks` are not supported for a certificate with an ML-DSA private key. Use `pem`.

#### Related Commands

[clm list certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-list-certificate), [clm create certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-certificate)

### `clm list issuer`

Lists the PKI certificate issuers that the caller can access.

#### Usage

```shell
akeyless clm list issuer \
--path /pki/issuers \
--filter-ca-level intermediate
```

#### Flags

`--filter`: Filter by item name or part of it.

`--advanced-filter`: Filter by item name/username/website or part of it.

`--tag`: Filter by item tag.

`--path`: Path to folder.

`--current-folder[=false]`: List only items in the current folder (excludes subfolders).

`--minimal-view`: Show only basic information of the items.

`--modified-after`: List only items modified after specified date (in unix time).

`--accessibility[=regular]`: In case of an item in a user's personal folder [regular/personal].

`--pagination-token`: Next page reference.

`--auto-pagination[=enabled]`: Retrieve all items using pagination, when disabled retrieving only first 1000 items.

`--filter-ca-level`: Keep only the issuers of this ca-level: root, intermediate, external or all.

#### Related Commands

[clm get issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-get-issuer)

### `clm list certificate`

Lists the certificates that the caller can access.

#### Usage

```shell
akeyless clm list certificate \
--path /pki/certificates \
--filter-issuer /pki/issuers/intermediate-ca
```

#### Flags

`--filter`: Filter by item name or part of it.

`--advanced-filter`: Filter by item name/username/website or part of it.

`--tag`: Filter by item tag.

`--path`: Path to folder.

`--current-folder[=false]`: List only items in the current folder (excludes subfolders).

`--minimal-view`: Show only basic information of the items.

`--modified-after`: List only items modified after specified date (in unix time).

`--accessibility[=regular]`: In case of an item in a user's personal folder [regular/personal].

`--pagination-token`: Next page reference.

`--auto-pagination[=enabled]`: Retrieve all items using pagination, when disabled retrieving only first 1000 items.

`--filter-issuer`: Keep only the certificates issued by this issuer.

#### Related Commands

[clm get certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-get-certificate)

## Update

Commands that update issuers and certificates. Issuer updates change only the flags that are passed. Every other setting keeps its stored value.

### `clm update root-ca-issuer`

Updates a root CA issuer. Only the flags that are passed are changed.

#### Usage

```shell
akeyless clm update root-ca-issuer \
--name /pki/issuers/root-ca \
--ttl 1095d \
--expiration-event-in 60
```

#### Flags

`-n, --name`: **Required**, pKI certificate issuer name.

`--new-name`: New item name.

`-s, --signer-key-name`: A key to sign the certificate with, required in Private CA mode.

`--gw-cluster-url`: The GW cluster URL to issue the certificate from. Required in Public CA mode, to allow CRLs on private CA, or to enable ACME.

`-t, --ttl`: The maximum requested Time To Live for issued certificate by default in seconds, supported formats are s,m,h,d. When omitted the stored value is kept. In case of Public CA, this is based on the CA target's supported maximum TTLs. Not supported for Let's Encrypt, which always uses the CA default lifetime (about 90 days).

`--allowed-domains`: A list of the allowed domains that clients can request to be included in the certificate (in a comma-delimited list).

`--allowed-uri-sans`: A list of the allowed URIs that clients can request to be included in the certificate as part of the URI Subject Alternative Names (in a comma-delimited list).

`--allow-subdomains`: If set, clients can request certificates for subdomains of the allowed domains.

`--not-enforce-hostnames`: If set, any names are allowed for CN and SANs in the certificate and not only a valid host name.

`--allow-any-name`: If set, clients can request certificates for any CN.

`--allowed-ip-sans`: A list of the allowed CIDRs for ips that clients can request to be included in the certificate as part of the IP Subject Alternative Names (in a comma-delimited list).

`--not-require-cn`: If set, clients can request certificates without a CN.

`--server-flag`: If set, certificates will be flagged for server auth use.

`--client-flag`: If set, certificates will be flagged for client auth use.

`--code-signing-flag`: If set, certificates will be flagged for code signing use.

`--extended-key-usage`: A comma-separated list of extended key usages (server-auth, client-auth, code-signing). Sets the matching `--server-flag`, `--client-flag` and `--code-signing-flag`.

`--key-usage`: A comma-separated list of key usages, for example `digital-signature,key-agreement,key-encipherment`. The legacy names (`DigitalSignature,KeyAgreement,KeyEncipherment`) are also accepted. Default: `DigitalSignature,KeyAgreement,KeyEncipherment`.

`--critical-extended-key-usage`: Mark the extended key usage of issued certificates as critical [true/false].

`--critical-key-usage`: Mark key usage as critical [true/false].

`--organization-units`: A comma-separated list of organizational units (OU) that will be set in the issued certificate.

`--organizations`: A comma-separated list of organizations (O) that will be set in the issued certificate.

`--country`: A comma-separated list of countries that will be set in the issued certificate.

`--locality`: A comma-separated list of localities that will be set in the issued certificate.

`--province`: A comma-separated list of provinces that will be set in the issued certificate.

`--street-address`: A comma-separated list of street addresses that will be set in the issued certificate.

`--postal-code`: A comma-separated list of postal codes that will be set in the issued certificate.

`--destination-path`: A path in Akeyless which to save generated certificates. SCEP-issued certificates are never stored.

`--protect-certificates`: Whether to protect generated certificates from deletion.

`--basic-constraints`: Defines the X.509 Basic Constraints extension for certificates issued by this PKI issuer template. Format: [critical,]CA:true|false[,pathlen:N] (pathlen is ignored when CA:false).

`--max-path-len`: The maximum path length for the generated certificate. -1, means unlimited.

`--enable-acme`: If set, the cert issuer will support the acme protocol.

`--enable-scep`: Enable SCEP enrollment [true/false]. When omitted the current setting is kept.

`--scep-password`: Challenge password for static SCEP only. Required when enabling a disabled static SCEP issuer. If SCEP stays enabled, omit to keep the current password.

`-e, --expiration-event-in`: How many days before the expiration of the certificate would you like to be notified. To specify multiple events, use argument multiple times: `--expiration-event-in` 1 `--expiration-event-in` 5.

`--allowed-extra-extensions`: A json string that defines the allowed extra extensions for the pki cert issuer.

`--allowed-extra-extensions-file-path`: A path to a file containing a json string that defines the allowed extra extensions for the pki cert issuer.

`--allow-copy-ext-from-csr`: If set, will allow copying the extra extensions from the csr file (if given).

`--create-public-crl`: Set this to allow the cert issuer will expose a public CRL endpoint.

`--create-private-crl`: Set this to allow the issuer will expose a CRL endpoint in the Gateway.

`--create-private-ocsp`: Set this to enable an OCSP endpoint in the Gateway and include its URL in AIA.

`--create-public-ocsp`: Set this to enable a public OCSP endpoint and include its URL in AIA (served by UAM and includes account id).

`--ocsp-ttl`: OCSP NextUpdate window for OCSP responses (min 10m). Supports s,m,h,d suffix.

`--auto-renew`: Automatically renew certificates before expiration.

`--scheduled-renew`: Number of days before expiration to renew certificates.

`--disable-wildcards`: If set, generation of wildcard certificates will be disabled.

`--split-certificate-chain`: When enabled, separates the leaf certificate from the certificate chain.

`--description`: Description of the object.

`--item-custom-fields`: Additional custom fields to associate with the item, to specify multiple fields repeat the argument: `--item-custom-fields` fieldName1=value1 `--item-custom-fields` fieldName2=value2.

`--delete-protection`: Protection from accidental deletion of this object, [true/false].

`--add-tag`: List of the new tags that will be attached to this item. To specify multiple tags use argument multiple times: `--add-tag` Tag1 `--add-tag` Tag2.

`--rm-tag`: List of the existent tags that will be removed from this item. To specify multiple tags use argument multiple times: `--rm-tag` Tag1 `--rm-tag` Tag2.

`--clear-fields`: Fields to clear (set to empty), as a comma-separated list or by repeating the flag. Possible fields: description, allowed-domains, allowed-uri-sans, allowed-ip-sans, organization-units, organizations, country, locality, province, street-address, postal-code, destination-path, gw-cluster-url. A field that is cleared cannot be given a value in the same command.

> ℹ️ **ML-DSA signer key:**
>
> An issuer with OCSP enabled cannot be updated to an ML-DSA signer key, and an issuer with an ML-DSA signer key cannot be updated to enable OCSP.

#### Related Commands

[clm get issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-get-issuer), [clm create root-ca-issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-root-ca-issuer)

### `clm update intermediate-ca-issuer`

Updates an intermediate CA issuer. Only the flags that are passed are changed.

#### Usage

```shell
akeyless clm update intermediate-ca-issuer \
--name /pki/issuers/intermediate-ca \
--allowed-domains example.com,example.org \
--auto-renew \
--scheduled-renew 14
```

#### Flags

`-n, --name`: **Required**, pKI certificate issuer name.

`--new-name`: New item name.

`-s, --signer-key-name`: A key to sign the certificate with, required in Private CA mode.

`--gw-cluster-url`: The GW cluster URL to issue the certificate from. Required in Public CA mode, to allow CRLs on private CA, or to enable ACME.

`-t, --ttl`: The maximum requested Time To Live for issued certificate by default in seconds, supported formats are s,m,h,d. When omitted the stored value is kept. In case of Public CA, this is based on the CA target's supported maximum TTLs. Not supported for Let's Encrypt, which always uses the CA default lifetime (about 90 days).

`--allowed-domains`: A list of the allowed domains that clients can request to be included in the certificate (in a comma-delimited list).

`--allowed-uri-sans`: A list of the allowed URIs that clients can request to be included in the certificate as part of the URI Subject Alternative Names (in a comma-delimited list).

`--allow-subdomains`: If set, clients can request certificates for subdomains of the allowed domains.

`--not-enforce-hostnames`: If set, any names are allowed for CN and SANs in the certificate and not only a valid host name.

`--allow-any-name`: If set, clients can request certificates for any CN.

`--allowed-ip-sans`: A list of the allowed CIDRs for ips that clients can request to be included in the certificate as part of the IP Subject Alternative Names (in a comma-delimited list).

`--not-require-cn`: If set, clients can request certificates without a CN.

`--server-flag`: If set, certificates will be flagged for server auth use.

`--client-flag`: If set, certificates will be flagged for client auth use.

`--code-signing-flag`: If set, certificates will be flagged for code signing use.

`--extended-key-usage`: A comma-separated list of extended key usages (server-auth, client-auth, code-signing). Sets the matching `--server-flag`, `--client-flag` and `--code-signing-flag`.

`--key-usage`: A comma-separated list of key usages, for example `digital-signature,key-agreement,key-encipherment`. The legacy names (`DigitalSignature,KeyAgreement,KeyEncipherment`) are also accepted. Default: `DigitalSignature,KeyAgreement,KeyEncipherment`.

`--critical-extended-key-usage`: Mark the extended key usage of issued certificates as critical [true/false].

`--critical-key-usage`: Mark key usage as critical [true/false].

`--organization-units`: A comma-separated list of organizational units (OU) that will be set in the issued certificate.

`--organizations`: A comma-separated list of organizations (O) that will be set in the issued certificate.

`--country`: A comma-separated list of countries that will be set in the issued certificate.

`--locality`: A comma-separated list of localities that will be set in the issued certificate.

`--province`: A comma-separated list of provinces that will be set in the issued certificate.

`--street-address`: A comma-separated list of street addresses that will be set in the issued certificate.

`--postal-code`: A comma-separated list of postal codes that will be set in the issued certificate.

`--destination-path`: A path in Akeyless which to save generated certificates. SCEP-issued certificates are never stored.

`--protect-certificates`: Whether to protect generated certificates from deletion.

`--basic-constraints`: Defines the X.509 Basic Constraints extension for certificates issued by this PKI issuer template. Format: [critical,]CA:true|false[,pathlen:N] (pathlen is ignored when CA:false).

`--max-path-len`: The maximum path length for the generated certificate. -1, means unlimited.

`--enable-acme`: If set, the cert issuer will support the acme protocol.

`--enable-scep`: Enable SCEP enrollment [true/false]. When omitted the current setting is kept.

`--scep-password`: Challenge password for static SCEP only. Required when enabling a disabled static SCEP issuer. If SCEP stays enabled, omit to keep the current password.

`-e, --expiration-event-in`: How many days before the expiration of the certificate would you like to be notified. To specify multiple events, use argument multiple times: `--expiration-event-in` 1 `--expiration-event-in` 5.

`--allowed-extra-extensions`: A json string that defines the allowed extra extensions for the pki cert issuer.

`--allowed-extra-extensions-file-path`: A path to a file containing a json string that defines the allowed extra extensions for the pki cert issuer.

`--allow-copy-ext-from-csr`: If set, will allow copying the extra extensions from the csr file (if given).

`--create-public-crl`: Set this to allow the cert issuer will expose a public CRL endpoint.

`--create-private-crl`: Set this to allow the issuer will expose a CRL endpoint in the Gateway.

`--create-private-ocsp`: Set this to enable an OCSP endpoint in the Gateway and include its URL in AIA.

`--create-public-ocsp`: Set this to enable a public OCSP endpoint and include its URL in AIA (served by UAM and includes account id).

`--ocsp-ttl`: OCSP NextUpdate window for OCSP responses (min 10m). Supports s,m,h,d suffix.

`--auto-renew`: Automatically renew certificates before expiration.

`--scheduled-renew`: Number of days before expiration to renew certificates.

`--disable-wildcards`: If set, generation of wildcard certificates will be disabled.

`--split-certificate-chain`: When enabled, separates the leaf certificate from the certificate chain.

`--description`: Description of the object.

`--item-custom-fields`: Additional custom fields to associate with the item, to specify multiple fields repeat the argument: `--item-custom-fields` fieldName1=value1 `--item-custom-fields` fieldName2=value2.

`--delete-protection`: Protection from accidental deletion of this object, [true/false].

`--add-tag`: List of the new tags that will be attached to this item. To specify multiple tags use argument multiple times: `--add-tag` Tag1 `--add-tag` Tag2.

`--rm-tag`: List of the existent tags that will be removed from this item. To specify multiple tags use argument multiple times: `--rm-tag` Tag1 `--rm-tag` Tag2.

`--clear-fields`: Fields to clear (set to empty), as a comma-separated list or by repeating the flag. Possible fields: description, allowed-domains, allowed-uri-sans, allowed-ip-sans, organization-units, organizations, country, locality, province, street-address, postal-code, destination-path, gw-cluster-url. A field that is cleared cannot be given a value in the same command.

#### Related Commands

[clm get issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-get-issuer), [clm create intermediate-ca-issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-intermediate-ca-issuer)

### `clm update external-ca-issuer`

Updates an external CA issuer that is backed by a public CA target. Only the flags that are passed are changed.

#### Usage

```shell
akeyless clm update external-ca-issuer \
--name /pki/issuers/public-ca \
--allowed-domains example.com,www.example.com
```

#### Flags

`-n, --name`: **Required**, pKI certificate issuer name.

`--new-name`: New item name.

`-s, --signer-key-name`: A key to sign the certificate with, required in Private CA mode.

`--gw-cluster-url`: The GW cluster URL to issue the certificate from. Required in Public CA mode, to allow CRLs on private CA, or to enable ACME.

`-t, --ttl`: The maximum requested Time To Live for issued certificate by default in seconds, supported formats are s,m,h,d. When omitted the stored value is kept. In case of Public CA, this is based on the CA target's supported maximum TTLs. Not supported for Let's Encrypt, which always uses the CA default lifetime (about 90 days).

`--allowed-domains`: A list of the allowed domains that clients can request to be included in the certificate (in a comma-delimited list).

`--allowed-uri-sans`: A list of the allowed URIs that clients can request to be included in the certificate as part of the URI Subject Alternative Names (in a comma-delimited list).

`--allow-subdomains`: If set, clients can request certificates for subdomains of the allowed domains.

`--not-enforce-hostnames`: If set, any names are allowed for CN and SANs in the certificate and not only a valid host name.

`--allow-any-name`: If set, clients can request certificates for any CN.

`--allowed-ip-sans`: A list of the allowed CIDRs for ips that clients can request to be included in the certificate as part of the IP Subject Alternative Names (in a comma-delimited list).

`--not-require-cn`: If set, clients can request certificates without a CN.

`--server-flag`: If set, certificates will be flagged for server auth use.

`--client-flag`: If set, certificates will be flagged for client auth use.

`--code-signing-flag`: If set, certificates will be flagged for code signing use.

`--extended-key-usage`: A comma-separated list of extended key usages (server-auth, client-auth, code-signing). Sets the matching `--server-flag`, `--client-flag` and `--code-signing-flag`.

`--key-usage`: A comma-separated list of key usages, for example `digital-signature,key-agreement,key-encipherment`. The legacy names (`DigitalSignature,KeyAgreement,KeyEncipherment`) are also accepted. Default: `DigitalSignature,KeyAgreement,KeyEncipherment`.

`--critical-extended-key-usage`: Mark the extended key usage of issued certificates as critical [true/false].

`--critical-key-usage`: Mark key usage as critical [true/false].

`--organization-units`: A comma-separated list of organizational units (OU) that will be set in the issued certificate.

`--organizations`: A comma-separated list of organizations (O) that will be set in the issued certificate.

`--country`: A comma-separated list of countries that will be set in the issued certificate.

`--locality`: A comma-separated list of localities that will be set in the issued certificate.

`--province`: A comma-separated list of provinces that will be set in the issued certificate.

`--street-address`: A comma-separated list of street addresses that will be set in the issued certificate.

`--postal-code`: A comma-separated list of postal codes that will be set in the issued certificate.

`--destination-path`: A path in Akeyless which to save generated certificates. SCEP-issued certificates are never stored.

`--protect-certificates`: Whether to protect generated certificates from deletion.

`--basic-constraints`: Defines the X.509 Basic Constraints extension for certificates issued by this PKI issuer template. Format: [critical,]CA:true|false[,pathlen:N] (pathlen is ignored when CA:false).

`--max-path-len`: The maximum path length for the generated certificate. -1, means unlimited.

`--enable-acme`: If set, the cert issuer will support the acme protocol.

`--enable-scep`: Enable SCEP enrollment [true/false]. When omitted the current setting is kept.

`--scep-password`: Challenge password for static SCEP only. Required when enabling a disabled static SCEP issuer. If SCEP stays enabled, omit to keep the current password.

`-e, --expiration-event-in`: How many days before the expiration of the certificate would you like to be notified. To specify multiple events, use argument multiple times: `--expiration-event-in` 1 `--expiration-event-in` 5.

`--allowed-extra-extensions`: A json string that defines the allowed extra extensions for the pki cert issuer.

`--allowed-extra-extensions-file-path`: A path to a file containing a json string that defines the allowed extra extensions for the pki cert issuer.

`--allow-copy-ext-from-csr`: If set, will allow copying the extra extensions from the csr file (if given).

`--create-public-crl`: Set this to allow the cert issuer will expose a public CRL endpoint.

`--create-private-crl`: Set this to allow the issuer will expose a CRL endpoint in the Gateway.

`--create-private-ocsp`: Set this to enable an OCSP endpoint in the Gateway and include its URL in AIA.

`--create-public-ocsp`: Set this to enable a public OCSP endpoint and include its URL in AIA (served by UAM and includes account id).

`--ocsp-ttl`: OCSP NextUpdate window for OCSP responses (min 10m). Supports s,m,h,d suffix.

`--auto-renew`: Automatically renew certificates before expiration.

`--scheduled-renew`: Number of days before expiration to renew certificates.

`--disable-wildcards`: If set, generation of wildcard certificates will be disabled.

`--split-certificate-chain`: When enabled, separates the leaf certificate from the certificate chain.

`--description`: Description of the object.

`--item-custom-fields`: Additional custom fields to associate with the item, to specify multiple fields repeat the argument: `--item-custom-fields` fieldName1=value1 `--item-custom-fields` fieldName2=value2.

`--delete-protection`: Protection from accidental deletion of this object, [true/false].

`--add-tag`: List of the new tags that will be attached to this item. To specify multiple tags use argument multiple times: `--add-tag` Tag1 `--add-tag` Tag2.

`--rm-tag`: List of the existent tags that will be removed from this item. To specify multiple tags use argument multiple times: `--rm-tag` Tag1 `--rm-tag` Tag2.

`--clear-fields`: Fields to clear (set to empty), as a comma-separated list or by repeating the flag. Possible fields: description, allowed-domains, allowed-uri-sans, allowed-ip-sans, organization-units, organizations, country, locality, province, street-address, postal-code, destination-path, gw-cluster-url. A field that is cleared cannot be given a value in the same command.

`--eab-required`: The Akeyless ACME server always requires External Account Binding, so only true is accepted.

> ℹ️ **External Account Binding:**
>
> `--eab-required` accepts only `true`.

#### Related Commands

[clm get issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-get-issuer), [clm create external-ca-issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-external-ca-issuer)

### `clm update certificate`

Updates a certificate item (value, name, or tags), or the certificate that is attached to a Classic Key when `--signer-key-name` is passed.

#### Usage

```shell
akeyless clm update certificate \
--signer-key-name /pki/keys/intermediate-ca \
--cert-file-path ./intermediate-ca.crt \
--gateway-url 'https://<Your-Akeyless-GW-URL>:8000'
```

#### Flags

`-n, --name`: Certificate name (required unless `--signer-key-name` is given).

`--new-name`: New certificate name (applied after the certificate value is updated).

`-c, --certificate`: Path to a file that contain the certificate. Supported formats are: pem,cer,crt,pfx,p12.

`--value`: Content of the certificate in a Base64 format (`--value` is the short spelling).

`--format[=pem]`: CertificateFormat of the certificate and private key, possible values: cer,crt,pem,pfx,p12. Required when passing inline certificate content with `--value` or `--key-data`, otherwise format is derived from the file extension.

`--passphrase`: Passphrase to decrypt pkcs12/pks certificate data.

`-p, --private-key`: Path to the file with the certificate's private key. CertificateFormat should be the same as provided for the certificate.

`--key-data`: Content of the certificate's private key in a Base64 format.

`-e, --expiration-event-in`: How many days before the expiration of the certificate would you like to be notified. To specify multiple events, use argument multiple times: `--expiration-event-in` 1 `--expiration-event-in` 5.

`-k, --key`: The name of a key to use to encrypt the certificate's key (if empty, the account default protectionKey key will be used).

`--add-tag`: List of the new tags that will be attached to this item. To specify multiple tags use argument multiple times: `--add-tag` Tag1 `--add-tag` Tag2.

`--rm-tag`: List of the existent tags that will be removed from this item. To specify multiple tags use argument multiple times: `--rm-tag` Tag1 `--rm-tag` Tag2.

`--signer-key-name`: Update the certificate of this classic key instead of a certificate item (use with `--cert-file-path` or `--cert-file-data`).

`-u, --gateway-url[=http://localhost:8000]`: Gateway URL (Configuration Management port).

`--cert-file-path`: Path to a file that contains the certificate in a PEM format (classic-key mode).

`--cert-file-data`: PEM Certificate in a Base64 format (classic-key mode).

`--certificate-format`: The format of the returned certificate [pem/der] (classic-key mode).

`-m, --metadata`: Deprecated. Use `--description` instead.

`--description`: Description of the object.

`--keep-prev-version`: Whether to keep previous version, options:[true, false]. If not set, use default according to account settings.

`--delete-protection`: Protection from accidental deletion of this object, [true/false].

#### Related Commands

[clm create csr](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-csr), [clm create certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-certificate), [clm import certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-import-certificate)

## Link

Commands that build an issuer hierarchy from existing issuers.

### `clm link issuer`

Links a child issuer under a parent issuer. By default, the parent signs a new CA certificate for the signer key of the child before linking.

#### Usage

```shell
akeyless clm link issuer \
--child /pki/issuers/intermediate-ca \
--parent /pki/issuers/root-ca \
--re-sign false
```

#### Flags

`--child`: The issuer that becomes the child. Needs Update on it.

`--parent`: The issuer that becomes the parent. Needs Read on it.

`--re-sign`: Have the parent sign a new CA certificate for the child's signer key before linking [true/false]. Default true. With false the child's CA certificate is kept as it is.

> ℹ️ **Re-signing:**
>
> `--re-sign true` needs a child issuer with a DFC signer key that already holds a CA certificate. Use `--re-sign false` when the CA certificate of the child is already signed by the parent, for example for an ML-DSA intermediate CA. An external CA issuer cannot be linked as a child or as a parent.

#### Related Commands

[clm create root-ca-issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-root-ca-issuer), [clm create intermediate-ca-issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-intermediate-ca-issuer), [clm get issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-get-issuer)

## Renew and Revoke

Commands that renew and revoke certificates.

### `clm renew certificate`

Renews a PKI certificate.

#### Usage

```shell
akeyless clm renew certificate \
--name /pki/certificates/app-1.example.com \
--generate-key
```

#### Flags

`-n, --name`: Certificate name.

`-i, --item-id`: Certificate item id.

`--generate-key`: Generate a new key as part of the certificate renewal.

`-c, --issuer-name`: The name of the PKI certificate issuer.

`-t, --ttl`: The lifetime of the renewed certificate (must not be longer than the issuer's TTL). Default in seconds, supported formats are s,m,h,d. For a public CA issuer the Gateway that handles the renewal must support it, an older Gateway ignores it.

> ℹ️ **ML-DSA certificates:**
>
> A certificate with an ML-DSA key can be renewed with its stored key, or with `--generate-key`, which generates a new ML-DSA key with the same parameter set.

#### Related Commands

[clm create certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-certificate), [clm provision target](https://docs.akeyless.io/docs/cli-reference-certificates#clm-provision-target)

### `clm revoke certificate`

Revokes a certificate and adds it to the Certificate Revocation List (CRL) of its issuer.

#### Usage

```shell
akeyless clm revoke certificate \
--name /pki/certificates/app-1.example.com \
--version 1
```

#### Flags

`-n, --name`: Certificate item name to revoke.

`-I, --item-id`: The item id of the certificate to revoke.

`-s, --serial-number`: The serial number of the certificate to revoke, in base10 or hex format.

`--version`: Certificate version to revoke. Required if item-id or name are used.

> ℹ️ **CRL:**
>
> The CRL of the issuer is updated automatically. No manual refresh is needed.

#### Related Commands

[clm get issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-get-issuer), [clm create certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-certificate)

## Provision

Commands that deliver certificates to targets.

### `clm provision target`

Provisions a certificate to a target, provisions it again, or removes the link between the certificate and the target.

#### Usage

```shell
akeyless clm provision target \
--certificate-name /pki/certificates/app-1.example.com \
--target-name /targets/web-server-1 \
--type ssh \
--certificate-path /etc/ssl/certs/app-1.pem \
--private-key-path /etc/ssl/private/app-1.key \
--chain-path /etc/ssl/certs/app-1-chain.pem
```

#### Flags

`-n, --name`: The certificate to provision (the same as `--certificate-name`).

`--certificate-name`: The certificate to provision (the same as `--name`). For the name of the certificate object in the cloud provider use `--cloud-certificate-name`.

`-t, --target-name`: The target to provision to. Required to link a certificate. With `--reprovision`: provision only to this target (default: all targets associated with the certificate). With `--unlink`: the target whose association is deleted.

`--type`: The type of the target, checked against the target: `ssh`, `windows`, `aws`, `gcp`, `azure`, `f5`, `k8s-secret`, `generic-webhook`.

`--reprovision[=false]`: Provision a certificate that is already associated with its target(s) again, instead of linking it.

`--unlink[=false]`: Delete the association between the certificate and the target instead of linking it.

`--assoc-id`: The association id to be deleted. Not required if target name specified (relevant only with `--unlink`).

`-I, --item-id`: Certificate item ID (relevant only with `--reprovision`).

`-d, --display-id`: Certificate display ID (relevant only with `--reprovision`).

`--private-key-path`: A path on the target to store the private key.

`--certificate-path`: A path on the target to store the certificate pem file.

`--chain-path`: A path on the target to store the full chain pem file.

`--certificate-format`: The format the certificate will be provisioned with, available options: pem,pfx,jks (default pem; jks uses `--jks-password`); pfx requires gateway version 5.5.0 or higher, and jks and pfx for Azure Key Vault require 5.8.0 or higher, or the association is rejected.

`--pfx-password`: PFX file password; required when certificate-format is pfx.

`--jks-password`: JKS file password; required when certificate-format is jks.

`--key-alias`: Alias the entry is stored under in the JKS file, default certificate (max 128 characters). Only relevant when `--certificate-format=jks`.

`--post-provision-command`: A custom command to run on the remote target after successful provisioning (relevant only for SSH and Windows certificate provisioning, not supported for F5 BIG-IP).

`--bind-ssl-profiles`: Bind the provisioned certificate to an existing client-ssl/server-ssl profile, in the format `<type>`:`<partition>`:`<name>` (relevant only for F5 BIG-IP certificate provisioning). Leave the partition empty to use the certificate's partition, or add a folder to it for a profile under an Application folder: client-ssl:Common/Shared:my-profile. To specify multiple profiles use argument multiple times: `--bind-ssl-profiles` client-ssl:Common:my-profile `--bind-ssl-profiles` client-ssl:Common:my-other-profile.

`--f5-save-config[=false]`: Save the F5 running configuration after each successful provisioning, so the certificate survives a reboot. This also saves any other unsaved change on the device (relevant only for F5 BIG-IP certificate provisioning).

`--f5-sync-device-group`: Sync the F5 configuration to this device group after each successful provisioning, so the HA peer serves the same certificate. This overwrites unsynced changes on the other members of the group. Implies f5-save-config (relevant only for F5 BIG-IP certificate provisioning).

`--iis-website-name`: The IIS website to bind the provisioned certificate to. Requires Gateway version 5.8.0 or later, `--certificate-format pfx`, and a `--certificate-path` of the form `Cert:\LocalMachine\<store>`, for example `Cert:\LocalMachine\My`. Relevant only for Windows certificate provisioning.

`--iis-create-binding[=false]`: Create the IIS https binding if the website has none matching the given IP addresses, port and host name. Without it, the run fails when such a binding does not exist, before anything is changed. An existing binding is always updated (relevant only for Windows certificate provisioning, requires `--iis-website-name`).

`--iis-binding-ip-address`: Comma-separated IP addresses of the IIS bindings to update (or create with `--iis-create-binding`), one binding per address, or * for all unassigned addresses. Required with `--iis-website-name` (relevant only for Windows certificate provisioning).

`--iis-binding-port`: The port of the IIS binding, 443 when omitted (relevant only for Windows certificate provisioning).

`--iis-binding-hostname`: The optional host name of the IIS binding, which enables SNI for a binding that is created (relevant only for Windows certificate provisioning).

`--iis-restart-website[=false]`: Restart the IIS website after the certificate is bound (relevant only for Windows certificate provisioning).

`--gateway-url[=http://localhost:8000]`: Gateway URL for the certificate provisioning.

`--cloud-certificate-name`: The name of the certificate object in the cloud provider (relevant only for AWS, Azure, and GCP certificate provisioning).

`--key-vault`: The Azure Key Vault name to provision the certificate to (relevant only for Azure certificate provisioning).

`--certificate-arn`: The ARN of an existing imported ACM certificate to re-import into, which replaces its certificate and key; if empty, a new ACM certificate is created on every provisioning, including after renewal (relevant only for AWS certificate provisioning).

`--location-scope`: The GCP Certificate Manager location to provision the certificate to: global or a region such as us-central1 (relevant only for GCP certificate provisioning).

`--project-id`: Project id of the GCP KMS. Accepted as in the legacy association command; certificate provisioning to GCP Certificate Manager does not use it (use `--location-scope` and `--cloud-certificate-name`).

`--purpose`: Purpose of the key in GCP KMS. Accepted as in the legacy association command; certificate provisioning to GCP Certificate Manager does not use it.

`--provisioning-schedule-days`: Comma-separated UTC weekdays (sun,mon,tue,wed,thu,fri,sat) on which the certificate is provisioned after a renewal, together with provisioning-schedule-time. Provisioning is not run when the association is created. Without a schedule, provisioning runs right away.

`--provisioning-schedule-time`: The UTC time of day, as HH:MM, at which the certificate is provisioned on the scheduled days. A renewed certificate waits for the first such time.

`--k8s-secret-name`: The name of the Kubernetes Secret (kubernetes.io/tls) to write. Relevant only for a k8s target (`--type` k8s-secret).

`--k8s-namespace`: The Kubernetes namespace of the Secret (default: default). Relevant only for `--type` k8s-secret.

`--webhook-url`: The URL to POST the certificate, its chain and the private key to, as JSON. Relevant only for `--type` generic-webhook (the target is a web target).

`--webhook-headers`: The headers of the webhook request: a JSON object, or Name=Value pairs separated by commas (for example Authorization=Bearer ...). Relevant only for `--type` generic-webhook.

> ℹ️ **Legacy flag name:**
>
> The legacy `--certificate-name` flag of `assoc-target-item`, which set the name of the certificate object in the cloud provider, is now `--cloud-certificate-name`. In this command, `--certificate-name` is the certificate item in Akeyless.
>
> **ML-DSA certificates:**
>
> `--certificate-format pfx` and `--certificate-format jks` are not supported for a certificate with an ML-DSA private key.

#### Related Commands

[clm renew certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-renew-certificate), [clm import certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-import-certificate)

## Discover

Commands that find certificates on the network.

### `clm discover run`

Starts a certificate discovery scan.

#### Usage

```shell
akeyless clm discover run \
--targets 10.0.0.0/24,app.example.com \
--ports 443,8443 \
--destination-path /pki/discovered \
--expiration-event-in 30
```

#### Flags

`-o, --targets`: A comma separated list of IPs, CIDR ranges, or DNS names to scan.

`--scope`: The kind of the targets: cidr, ip-range (start-end) or dns-list. If empty, a mix of IPs, CIDRs and DNS names is accepted.

`--tag`: A tag to add to every discovered certificate. To specify multiple tags, use argument multiple times: `--tag` a `--tag` b.

`-x, --exclude-hosts`: A comma-separated list of IP addresses, CIDR ranges, or DNS names to exclude from the scan.

`-p, --ports[=443]`: A comma separated list of port ranges. Example: 80,8080-8085.

`-f, --destination-path`: The results will be saved in this folder.

`-e, --expiration-event-in`: How many days before the expiration of the certificate would you like to be notified. To specify multiple events, use argument multiple times: `--expiration-event-in` 1 `--expiration-event-in` 5.

`-k, --protection-key`: The name of the key that protects the certificate value (if empty, the account default key will be used).

`-d, --debug`: Debug mode.

> ℹ️ **Where the scan runs:**
>
> This command has no `--gateway-url` flag. By default, the scan runs from the machine that runs the CLI, so the targets must be reachable from that machine. When the CLI sends its requests through a Gateway (the `AKEYLESS_GATEWAY_URL` environment variable, or `akeyless configure --force-gateway-routing`), the scan runs on that Gateway.

#### Related Commands

[clm discover schedule](https://docs.akeyless.io/docs/cli-reference-certificates#clm-discover-schedule), [clm list certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-list-certificate)

### `clm discover schedule`

Runs a certificate discovery scan on a schedule, at most once every 24 hours.

#### Usage

```shell
akeyless clm discover schedule \
--name weekly-scan \
--targets 10.0.0.0/24 \
--ports 443 \
--destination-path /pki/discovered \
--frequency weekly \
--gateway-url 'https://<Your-Akeyless-GW-URL>:8000'
```

#### Flags

`-n, --name`: **Required**, the name of the scheduled discovery.

`-o, --targets`: A comma separated list of IPs, CIDR ranges, or DNS names to scan.

`--scope`: The kind of the targets: cidr, ip-range (start-end) or dns-list. If empty, a mix of IPs, CIDRs and DNS names is accepted.

`-x, --exclude-hosts`: A comma-separated list of IP addresses, CIDR ranges, or DNS names to exclude from the scan.

`-p, --ports[=443]`: A comma separated list of port ranges. Example: 80,8080-8085.

`-f, --destination-path`: The results will be saved in this folder.

`-e, --expiration-event-in`: How many days before the expiration of the certificate would you like to be notified. To specify multiple events, use argument multiple times: `--expiration-event-in` 1 `--expiration-event-in` 5.

`-k, --protection-key`: The name of the key that protects the certificate value (if empty, the account default key will be used).

`--cron-expression`: Runs the discovery automatically on the specified schedule in UTC. Accepts standard cron syntax. Limited to at most once every 24 hours. Use this or `--frequency`.

`--frequency`: How often the discovery runs, at 00:00 UTC: daily, weekly (Sunday) or monthly (the 1st). Use this or `--cron-expression`.

`-u, --gateway-url[=http://localhost:8000]`: Gateway URL (Configuration Management port).

#### Related Commands

[clm discover run](https://docs.akeyless.io/docs/cli-reference-certificates#clm-discover-run)

## ACME

Commands that manage accounts and external account bindings of the Akeyless ACME server.

### `clm acme eab generate`

Generates an External Account Binding (EAB) for a certificate issuer.

#### Usage

```shell
akeyless clm acme eab generate \
--issuer-name /pki/issuers/acme
```

#### Flags

`-c, --issuer-name`: **Required**, the name of the PKI certificate issuer.

#### Related Commands

[clm acme account list](https://docs.akeyless.io/docs/cli-reference-certificates#clm-acme-account-list), [clm create root-ca-issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-create-root-ca-issuer)

### `clm acme account list`

Lists the ACME accounts of a certificate issuer.

#### Usage

```shell
akeyless clm acme account list \
--issuer-name /pki/issuers/acme
```

#### Flags

`-c, --issuer-name`: **Required**, the name of the PKI certificate issuer.

#### Related Commands

[clm acme account deactivate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-acme-account-deactivate), [clm acme eab generate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-acme-eab-generate)

### `clm acme account deactivate`

Deactivates or deletes an ACME account of a certificate issuer.

#### Usage

```shell
akeyless clm acme account deactivate \
--issuer-name /pki/issuers/acme \
--account-id <ACME account ID>
```

#### Flags

`-c, --issuer-name`: **Required**, the name of the PKI certificate issuer.

`-a, --account-id`: **Required**, the acme account id to deactivate.

`--delete`: Delete the account instead of deactivating it.

#### Related Commands

[clm acme account list](https://docs.akeyless.io/docs/cli-reference-certificates#clm-acme-account-list)

## Delete

Commands that delete issuers and certificates.

### `clm delete issuer`

Deletes a PKI certificate issuer. Signer keys and certificates are not deleted.

#### Usage

```shell
akeyless clm delete issuer \
--name /pki/issuers/intermediate-ca
```

#### Flags

`--cascade[=false]`: Also delete the child issuers of this issuer (the issuers linked under it, recursively), children first. Signer keys and certificates are not deleted.

`-n, --name`: **Required**, item name.

`--version[=-1]`: The specific version you want to delete - 0=last version, -1=entire item with all versions (default).

`--delete-in-days[=7]`: The number of days to wait before deleting the item (relevant for keys only).

`--delete-immediately[=false]`: When delete-in-days=-1, must be set.

`--accessibility[=regular]`: In case of an item in a user's personal folder [regular/personal].

> ⚠️ **Cascade:**
>
> `--cascade` deletes the child issuers first. If one of them is protected from deletion, the command stops before it deletes anything.

#### Related Commands

[clm list issuer](https://docs.akeyless.io/docs/cli-reference-certificates#clm-list-issuer), [clm delete certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-delete-certificate)

### `clm delete certificate`

Deletes a certificate item.

#### Usage

```shell
akeyless clm delete certificate \
--name /pki/certificates/app-1.example.com
```

#### Flags

`-n, --name`: **Required**, item name.

`--version[=-1]`: The specific version you want to delete - 0=last version, -1=entire item with all versions (default).

`--delete-in-days[=7]`: The number of days to wait before deleting the item (relevant for keys only).

`--delete-immediately[=false]`: When delete-in-days=-1, must be set.

`--accessibility[=regular]`: In case of an item in a user's personal folder [regular/personal].

#### Related Commands

[clm revoke certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-revoke-certificate), [clm list certificate](https://docs.akeyless.io/docs/cli-reference-certificates#clm-list-certificate)

## Legacy Command Mapping

The earlier certificate commands keep working. The commands in the first table no longer appear in `akeyless --help`, and their help text names the `clm` command that replaces them.

| Legacy command | Replacement |
| --- | --- |
| `create-pki-cert-issuer` | `clm create root-ca-issuer`, `clm create intermediate-ca-issuer`, or `clm create external-ca-issuer` |
| `update-pki-cert-issuer` | `clm update root-ca-issuer`, `clm update intermediate-ca-issuer`, or `clm update external-ca-issuer` |
| `generate-ca` | `clm create chain-of-trust` |
| `generate-intermediate-ca` | `clm create intermediate-ca-issuer` |
| `generate-csr` | `clm create csr` |
| `get-pki-certificate` | `clm create certificate` |
| `get-kube-exec-creds` | `clm create certificate --output-mode kube-exec-creds` |
| `create-certificate` | `clm import certificate` |
| `get-certificate-value` | `clm get certificate` |
| `update-certificate-value` | `clm update certificate` |
| `update-classic-key-certificate` | `clm update certificate --signer-key-name` |
| `renew-certificate` | `clm renew certificate` |
| `revoke-certificate` | `clm revoke certificate` |
| `provision-certificate` | `clm provision target --reprovision` |
| `certificate-discovery` | `clm discover run` |
| `generate-acme-eab` | `clm acme eab generate` |
| `list-acme-accounts` | `clm acme account list` |
| `deactivate-acme-account` | `clm acme account deactivate` |

The following commands also serve other item types, so they stay visible. For certificates and issuers, the `clm` commands are preferred.

| General command | CLM command |
| --- | --- |
| `create-dfc-key` | `clm create signer-key` |
| `create-classic-key` | `clm create signer-key --key-type classic-key` |
| `upload-rsa` | `clm create signer-key --import` |
| `describe-item` | `clm get issuer` |
| `list-items` | `clm list issuer` and `clm list certificate` |
| `delete-item` | `clm delete issuer` and `clm delete certificate` |
| `assoc-target-item` | `clm provision target` |
| `delete-assoc-target-item` | `clm provision target --unlink` |

The following commands have no `clm` replacement and are used as before:

* [validate-certificate-challenge](https://docs.akeyless.io/docs/cli-reference-certificates#validate-certificate-challenge): The second step of an HTTP-01 challenge for a public CA.
* [get-cert-challenge](https://docs.akeyless.io/docs/cli-reference-certificates#get-cert-challenge): Part of the certificate authentication flow.
* `target create` and `target update`: Public CA, DNS, and F5 BIG-IP targets. See [CLI Reference - Targets](https://docs.akeyless.io/docs/cli-ref-targets).
* `auth-method create cert`: The Certificate Authentication Method. See [CLI Reference - Authentication](https://docs.akeyless.io/docs/cli-ref-auth).

## Certificate Challenges

### `validate-certificate-challenge`

Validates an ACME HTTP-01 challenge and finalizes the certificate issuance. This is the second step of a public CA request that uses HTTP-01 validation.

#### Usage

```shell
akeyless validate-certificate-challenge \
--name <Certificate name> \
--timeout 120
```

#### Flags

`-n, --name`: Certificate name (alternative to `--cert-display-id`).

`-d, --cert-display-id`: Certificate display ID that `clm create certificate` returned (alternative to `--name`).

`--timeout[=120]`: Validation timeout in seconds.

### `get-cert-challenge`

Gets a challenge for certificate authentication.

#### Usage

```shell
akeyless get-cert-challenge \
--access-id <Access ID> \
--cert-data 'Certificate data encoded in Base64'
```

## SSH Certificates

### `create-ssh-cert-issuer`

Creates a new SSH certificate issuer

#### Usage

```shell
akeyless create-ssh-cert-issuer \
--name <SSH certificate issuer name> \
--signer-key-name <A key to sign the certificate with> \
--allowed-users <Users allowed to fetch the certificate> \
--ttl <Time To Live for the certificate>
```

#### Flags

`-n, --name`: **Required**, SSH certificate issuer name

`-s, --signer-key-name`: **Required**, A key to sign the certificate with

`-a, --allowed-users`: **Required**, List of allowed users who can use the certificate, for example, ubuntu

`-t, --ttl`: **Required**, The requested Time To Live for the certificate, in seconds

`-p, --principals`: Signed certificates with principal, for example, example_role1,example_role2

`-x, --extensions`: Signed certificates with extensions, for example, permit-port-forwarding="true"

`--host-provider[=explicit]`: Host provider type [explicit/target]

`-m, --metadata`: A metadata about the issuer

`--secure-access-enable`: Enable/Disable Secure Remote Access, [true/false]

`--secure-access-bastion-api`: Bastion's SSH control API endpoint. For example, `https://my.bastion:9900`

`--secure-access-bastion-ssh`: Bastion's SSH server. For example, `my.bastion:22`

`--secure-access-ssh-creds-user`: SSH username to connect to target server, must be in 'Allowed Users' list

`--secure-access-host`: Target servers for connections. For multiple values repeat this flag.

`--secure-access-enforce-hosts-restriction[=false]`: Enforce the allowed hosts restriction during Secure Remote Access sessions

`--external-username[=false]`: Use externally provided username mode for Secure Remote Access.

`--fixed-user-claim-keyname[=ext_username]`: For externally provided users, the IdP claim key name to extract the username from. Relevant only when `--external-username=true`.

`--secure-access-use-internal-bastion`: Use internal SSH Bastion - Relevant only for Secure Remote Access Deployment, mostly when using Dockers. Set the relevant IP address of the SSH Bastion for internal communication between ZT and SSH bastions.

`--delete-protection`: Protection from accidental deletion of this item, [true/false]

### `get-ssh-certificate`

Generate SSH certificate using Akeyless certificate issuer

#### Usage

<!-- secret-stdout-scan:ok -->
```shell
akeyless get-ssh-certificate \
--cert-username <Username to sign> \
--cert-issuer-name <The name of the SSH certificate issuer> \
--public-key-file-path <path/to/SSH public key> \
--public-key-data <key file contents>
```

#### Flags

`-s, --cert-username`: **Required**, The username to sign in the SSH certificate (use a comma-separated list for more than one username)

`-c, --cert-issuer-name`: **Required**, The name of the SSH certificate issuer

`-p, --public-key-file-path`: SSH public key

`-o, --outfile`: Output file path with the certificate. If not provided, and public-key-file-path used, the file with the certificate will be created in the same location of the provided public key with the -cert extension

`--public-key-data`: SSH public key file contents. If this option is used, the certificate will be printed to stdout

`-t, --ttl`: Updated certificate lifetime in seconds (must be less than the Certificate Issuer default TTL)

`--legacy-signing-alg-name[=false]`: Set this option to use the legacy signing algorithm `ssh-rsa-cert-v01@openssh.com`.

### `update-ssh-cert-issuer`

Updates an existing SSH certificate issuer

#### Usage

```shell
akeyless update-ssh-cert-issuer \
--name <SSH cert issuer name> \
--signer-key-name <A key to sign the certificate with> \
--allowed-users <Users allowed to fetch the certificate> \
--ttl <Time To Live for the certificate>
```

#### Flags

`-n, --name`: **Required**, SSH certificate issuer name

`--new-name`: New item name

`-s, --signer-key-name`: **Required**, A key to sign the certificate with

`-a, --allowed-users`: **Required**, List of allowed users who can use the certificate, for example, ubuntu

`-t, --ttl`: **Required**, The requested Time To Live for the certificate, in seconds.

`-p, --principals`: Signed certificates with principal, for example, example_role1,example_role2

`-x, --extensions`: Signed certificates with extensions, for example, permit-port-forwarding="true"

`--host-provider[=explicit]`: Host provider type [explicit/target]

`-m, --metadata`: A metadata about the issuer

`--add-tag`: List of the new tags that will be attached to this item. To specify multiple tags use argument multiple times: `--add-tag Tag1 --add-tag Tag2`

`--rm-tag`: List of the existent tags that will be removed from this item. To specify multiple tags use argument multiple times: `--rm-tag Tag1 --rm-tag Tag2`

`--secure-access-enable`: Enable/Disable Secure Remote Access, [true/false]

`--secure-access-bastion-api`: Bastion's SSH control API endpoint. For example, `https://my.bastion:9900`

`--secure-access-bastion-ssh`: Bastion's SSH server. For example, `my.bastion:22`

`--secure-access-ssh-creds-user`: SSH username to connect to target server, must be in 'Allowed Users' list

`--secure-access-host`: Target servers for connections. For multiple values repeat this flag

`--secure-access-enforce-hosts-restriction[=false]`: Enforce the allowed hosts restriction during Secure Remote Access sessions

`--external-username[=false]`: Use externally provided username mode for Secure Remote Access.

`--fixed-user-claim-keyname[=ext_username]`: For externally provided users, the IdP claim key name to extract the username from. Relevant only when `--external-username=true`.

`--secure-access-use-internal-bastion`: Use internal SSH Bastion
