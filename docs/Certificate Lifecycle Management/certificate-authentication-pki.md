---
title: Certificate Authentication PKI
excerpt: 'Build a private CA hierarchy for workloads that log in to Akeyless with a certificate.'
deprecated: false
hidden: false
metadata:
  title: 'Certificate Authentication PKI | Akeyless'
  description: 'Build a root CA and a certificate authentication CA in Akeyless, configure a Certificate Authentication Method, issue identity certificates, and use them from Gateways, SDKs, virtual machines, and Kubernetes.'
  robots: index
next:
  description: ''
---
This guide builds a private Public Key Infrastructure (PKI) for [Certificate authentication](https://docs.akeyless.io/docs/auth-with-certificate). Akeyless acts as the certificate authority (CA) for identities that log in by presenting an X.509 certificate and proving that they hold its private key.

Typical identities are:

* Akeyless Gateways
* Applications that use an Akeyless SDK
* Virtual machines
* The Akeyless Kubernetes Secrets Injector
* CI/CD runners and other automation
* Internal services and custom applications

The hierarchy is built step by step, which gives full control over the CA subjects, the certificate lifetimes, the path length, the key usage, and the rules of each issuer. Both CA private keys are [DFC Keys](https://docs.akeyless.io/docs/encryption-keys) and never leave Akeyless.

> ℹ️ **Key types in this guide:**
>
> Certificate authentication accepts client certificates with RSA or ECDSA keys. Post-quantum ML-DSA keys are not available for this flow today, so this guide uses RSA 4096 keys. For the post-quantum options in Certificate Lifecycle Management, see [Post-Quantum Cryptography in CLM](https://docs.akeyless.io/docs/clm-post-quantum-cryptography).

## When to Use This Guide

Use this guide when:

* Several identities each need their own authentication certificate.
* Authentication should rely on a certificate identity and not on a static credential.
* A dedicated CA should issue the identity certificates, separate from the root CA.
* The issuer rules must be set by hand, beyond what the one-command flow offers.

For other needs, a simpler flow is a better fit:

| Requirement | Recommended Approach |
| --- | --- |
| Issue internal TLS certificates | [PKI Certificate Issuer](https://docs.akeyless.io/docs/ssh-and-pkitls-certificates) |
| A standard root and intermediate CA with default settings | [Build Your Chain of Trust](https://docs.akeyless.io/docs/build-your-chain-of-trust) |
| A post-quantum CA hierarchy | [Build Your Chain of Trust - Manual Guide](https://docs.akeyless.io/docs/ca-chain-of-trust-manually) |
| Public certificates | [Public CA](https://docs.akeyless.io/docs/public-ca) |

## Architecture

The hierarchy has two CAs:

```text
        Certificate Authentication Root CA
              (DFC key, stays in Akeyless)
                        |
                        | signs
                        v
          Certificate Authentication CA
              (DFC key, stays in Akeyless)
                        |
        +---------------+---------------+
        |               |               |
     Gateway         VM / SDK        Injector
  identity cert    identity cert   identity cert
```

* **Certificate Authentication Root CA**: The trust anchor. Its key is used only to sign the certificate of the Certificate Authentication CA, so it stays out of day-to-day work.
* **Certificate Authentication CA**: Issues the identity certificates. It can be replaced without a change to the root CA.
* **Identity certificates**: Each workload has its own private key and its own certificate, which can be rotated or revoked on its own.

The Authentication Method trusts the certificate of the Certificate Authentication CA. It does not list single identity certificates, so a new or renewed identity certificate works without a change to the Authentication Method.

The examples use these names. Change them to match the naming rules of the organization.

| Object | Example Name |
| --- | --- |
| Root CA key | `/Cert-Authentication/pki/keys/root/key` |
| Root PKI issuer | `/Cert-Authentication/pki/issuers/root/issuer` |
| Certificate Authentication CA key | `/Cert-Authentication/pki/keys/auth-ca/key` |
| Certificate Authentication CA issuer | `/Cert-Authentication/pki/issuers/auth-ca/issuer` |
| Identity certificate | `gateway-1.example.com` |

## Phase 1: Build the PKI

This phase creates both CAs. No identity is created yet.

### Step 1.1: Create the Root CA Configuration

Create the file `auth-root-ca.cnf`, and replace `<Organization>` with the name of the organization:

```shell
cat > auth-root-ca.cnf <<'EOF'
countryName=US
organizationName=<Organization>
organizationalUnitName=Security
commonName=Certificate Authentication Root CA

[ v3_req ]
basicConstraints=critical,CA:TRUE,pathlen:1
keyUsage=critical,digitalSignature,cRLSign,keyCertSign
EOF
```

### Step 1.2: Create the Root CA Key and Certificate

Create an RSA 4096 DFC key with a self-signed root CA certificate that is valid for ten years:

```shell
akeyless clm create signer-key \
--name /Cert-Authentication/pki/keys/root/key \
--alg RSA4096 \
--self-signed true \
--certificate-ttl 3650 \
--certificate-format pem \
--conf-file-path auth-root-ca.cnf \
--hash-algorithm SHA256 \
--delete-protection true \
--description "Certificate Authentication Root CA signer"
```

### Step 1.3: Create the Root PKI Issuer

The issuer sets what the root CA is allowed to sign: CA certificates only, with a path length of `0`.

```shell
akeyless clm create root-ca-issuer \
--name /Cert-Authentication/pki/issuers/root/issuer \
--signer-key-name /Cert-Authentication/pki/keys/root/key \
--ttl 3650d \
--allow-any-name \
--not-enforce-hostnames \
--organizations "<Organization>" \
--organization-units Security \
--country US \
--basic-constraints critical,CA:true,pathlen:0 \
--key-usage digital-signature,cert-sign,crl-sign \
--critical-key-usage true \
--description "Certificate Authentication Root CA issuer"
```

### Step 1.4: Create the Certificate Authentication CA Key

```shell
akeyless clm create signer-key \
--name /Cert-Authentication/pki/keys/auth-ca/key \
--alg RSA4096 \
--hash-algorithm SHA256 \
--delete-protection true \
--description "Certificate Authentication CA signer"
```

### Step 1.5: Create the Signing Request of the Certificate Authentication CA

Create a certificate signing request (CSR) from the key. The command uses the existing key because `--alg` is not set.

```shell
akeyless clm create csr \
--name /Cert-Authentication/pki/keys/auth-ca/key \
--common-name "Certificate Authentication CA" \
--certificate-type certificate-signing \
--critical \
--organizations "<Organization>" \
--organization-units Security \
--country US > auth-ca.csr
```

To inspect the CSR, run `openssl req -in auth-ca.csr -noout -subject -text`.

### Step 1.6: Issue the Certificate Authentication CA Certificate

Sign the CSR with the root issuer, for five years:

```shell
akeyless clm create certificate \
--issuer-name /Cert-Authentication/pki/issuers/root/issuer \
--csr-file-path auth-ca.csr \
--ttl 1825d \
--max-path-len 0 \
--outfile auth-ca.crt
```

Check the result:

```shell
openssl x509 -in auth-ca.crt -noout -subject -issuer -dates -text
```

The output must show:

* A subject with `CN = Certificate Authentication CA`.
* An issuer with `CN = Certificate Authentication Root CA`.
* Basic Constraints of `CA:TRUE, pathlen:0`.
* A Key Usage of Digital Signature, Certificate Sign, and CRL Sign.

### Step 1.7: Attach the Certificate to the Key

A key needs its signed certificate before it can be the signer key of an issuer:

```shell
akeyless update-item \
--name /Cert-Authentication/pki/keys/auth-ca/key \
--cert-file-path auth-ca.crt \
--certificate-format pem
```

### Step 1.8: Create the Certificate Authentication CA Issuer

This issuer signs the identity certificates. They are not CA certificates, and they are marked for client authentication.

```shell
akeyless clm create root-ca-issuer \
--name /Cert-Authentication/pki/issuers/auth-ca/issuer \
--signer-key-name /Cert-Authentication/pki/keys/auth-ca/key \
--ttl 365d \
--allow-any-name \
--client-flag \
--basic-constraints critical,CA:false \
--key-usage digital-signature,key-encipherment \
--critical-key-usage true \
--country US \
--organizations "<Organization>" \
--organization-units Authentication \
--description "Authentication certificate issuer"
```

Record the root issuer as the parent of this issuer. `--re-sign false` keeps the certificate that the root already signed.

```shell
akeyless clm link issuer \
--child /Cert-Authentication/pki/issuers/auth-ca/issuer \
--parent /Cert-Authentication/pki/issuers/root/issuer \
--re-sign false
```

> ℹ️ **Note:**
>
> With `--signer-key-name`, `clm create root-ca-issuer` creates an issuer on a key that already holds a CA certificate, at any level of the hierarchy. A shorter way to create this level is `clm create intermediate-ca-issuer --parent-ca-issuer`, which creates the key, the certificate, and the issuer in one command. The steps above are used here because they give control over the subject of the CA certificate.

### Phase 1 Checklist

* The root CA key exists, with a self-signed certificate.
* The root PKI issuer exists.
* The Certificate Authentication CA key exists, with a certificate that the root CA signed.
* The Certificate Authentication CA issuer exists, and its parent is the root issuer.

## Phase 2: Configure Certificate Authentication

This phase makes Akeyless trust certificates from the Certificate Authentication CA.

### Step 2.1: Get the CA Certificate

The Authentication Method needs the public certificate of the Certificate Authentication CA. Use the file `auth-ca.crt` from Step 1.6. If the file is no longer available, read the certificate from the issuer:

```shell
akeyless clm get issuer \
--name /Cert-Authentication/pki/issuers/auth-ca/issuer \
--output-format pem
```

Only this public certificate is needed. No CA private key leaves Akeyless.

### Step 2.2: Create the Authentication Method

```shell
akeyless auth-method create cert \
--name Authentication-Certificate-Auth \
--certificate-file-name auth-ca.crt \
--unique-identifier common_name
```

The command returns an Access ID. Keep it, because every workload uses it to log in.

A separate Authentication Method for each kind of identity, for example `Gateway-Certificate-Auth` and `SDK-Certificate-Auth`, makes management and auditing easier.

### Step 2.3: Limit the Client Types (Optional)

By default, any Akeyless client can use the Authentication Method. `--allowed-client-type` limits it to some clients:

| Client | Value |
| --- | --- |
| Gateway | `gateway-admin` |
| CLI | `cli` |
| SDK | `sdk` |
| Console | `ui` |

```shell
akeyless auth-method create cert \
--name Gateway-Certificate-Auth \
--certificate-file-name auth-ca.crt \
--unique-identifier common_name \
--allowed-client-type gateway-admin
```

This setting limits which clients can log in. It does not limit which certificates the CA can issue.

### Step 2.4: Limit the Trusted Identities (Optional)

The Authentication Method can also require that a certificate matches certain values:

| Requirement | Flag | Example |
| --- | --- | --- |
| Common Name | `--bound-common-names` | `gateway-*.example.com` |
| DNS Subject Alternative Name (SAN) | `--bound-dns-sans` | `*.example.com` |
| Organizational Unit | `--bound-organizational-units` | `Gateway` |
| URI SAN | `--bound-uri-sans` | `spiffe://prod/*` |
| Certificate extension | `--bound-extensions` | A custom OID and value |

The limits can be combined. For example, an Authentication Method for production Gateways can require a Common Name that matches `gateway-*.example.com`, the Organizational Unit `Gateway`, and the Gateway client type. Use these limits where possible, so that trust in the CA is not the only control.

## Phase 3: Issue Identity Certificates

Each identity gets its own private key and its own certificate. The example issues a certificate for a Gateway. The same steps apply to every other workload.

### Step 3.1: Create the Identity Configuration

Create the file `gateway-1.cnf`:

```shell
cat > gateway-1.cnf <<'EOF'
[ req ]
distinguished_name=req_dn
prompt=no

[ req_dn ]
C=US
O=<Organization>
OU=Gateway
CN=gateway-1.example.com
EOF
```

Use a Common Name that names one workload only:

| Workload | Example Common Name | Example Organizational Unit |
| --- | --- | --- |
| Gateway | `gateway-1.example.com` | Gateway |
| SDK application | `sdk-prod.example.com` | SDK |
| Virtual machine | `vm-001.example.com` | Infrastructure |
| Kubernetes Secrets Injector | `injector-prod.example.com` | Kubernetes |
| Custom application | `payments-api.example.com` | Applications |

### Step 3.2: Create the Identity Key and CSR

```shell
openssl req \
-new \
-newkey rsa:4096 \
-nodes \
-config gateway-1.cnf \
-keyout gateway-1.key \
-out gateway-1.csr
```

The private key stays with the workload. It is not uploaded to Akeyless.

### Step 3.3: Issue the Identity Certificate

```shell
akeyless clm create certificate \
--issuer-name /Cert-Authentication/pki/issuers/auth-ca/issuer \
--csr-file-path gateway-1.csr \
--ttl 365d \
--extended-key-usage client-auth \
--outfile gateway-1.crt
```

> ⚠️ **Warning:**
>
> An identity certificate must include the Client Authentication Extended Key Usage. Without it, the certificate may not be accepted for certificate authentication.

### Step 3.4: Check the Certificate

```shell
openssl x509 -in gateway-1.crt -noout -subject -issuer -dates -text
```

The output must show the subject of the identity, an issuer with `CN = Certificate Authentication CA`, an Extended Key Usage of Client Authentication, a Key Usage of Digital Signature and Key Encipherment, and Basic Constraints of `CA:FALSE`.

Check that the certificate chains to the trusted CA:

```shell
openssl verify -CAfile auth-ca.crt gateway-1.crt
```

The expected output is `gateway-1.crt: OK`.

### Step 3.5: Log In with the Certificate

<!-- secret-stdout-scan:ok -->
```shell
akeyless auth \
--access-id <access-id> \
--access-type cert \
--key-file-name gateway-1.key \
--cert-file-name gateway-1.crt
```

A token in the output confirms that the Authentication Method trusts the CA, that the certificate chains to it, that the workload holds the private key, and that the certificate meets the limits of the Authentication Method.

## Phase 4: Use the Identity Certificates

Every client uses the same three things: its identity certificate, its private key, and the Access ID of the Authentication Method. The PKI is the same for all of them.

### Akeyless Gateway

A Gateway on Kubernetes reads its identity from a Kubernetes Secret with the keys `gateway-certificate` and `gateway-certificate-key`. Each value is the Base64-encoded file:

```shell
kubectl create secret generic certificate-auth \
--from-literal=gateway-certificate=$(base64 < gateway-1.crt | tr -d '\n') \
--from-literal=gateway-certificate-key=$(base64 < gateway-1.key | tr -d '\n')
```

Set the Access ID of the Authentication Method as the Gateway Access ID. See [Kubernetes with Helm Deployment](https://docs.akeyless.io/docs/gateway-deploy-kubernetes-helm#certificates) for the Helm values. Only the identity certificate and its key are deployed to the Gateway. No CA private key is needed there.

### SDK Applications

Configure the [SDK](https://docs.akeyless.io/docs/sdks) with the identity certificate, the private key, and the Access ID. The SDK presents the certificate at login and proves that it holds the key. Test the login before the application goes to production.

### Virtual Machines

Deploy the identity certificate and the private key to the virtual machine, and protect the key with what the operating system offers, for example the certificate store, an encrypted file system, or storage that is backed by a Trusted Platform Module (TPM). Test the login before automated secret retrieval is enabled.

### Kubernetes Secrets Injector

Store the identity certificate and the private key of the Injector in a Kubernetes Secret, and mount it as the [Akeyless Kubernetes Secrets Injector](https://docs.akeyless.io/docs/akeyless-kubernetes-secrets-injector) documentation describes. Test the login before workloads depend on secret injection.

## Certificate Rotation

Rotate identity certificates on a regular schedule. Because the Authentication Method trusts the CA and not single certificates, a rotation needs no change to the Authentication Method:

1. Create a new private key and CSR for the workload.
2. Issue a new identity certificate from the Certificate Authentication CA issuer.
3. Deploy the new certificate and key.
4. Remove the old certificate and key.

Give every workload its own certificate. A certificate or key that is shared between systems makes auditing, rotation, and revocation harder.

## Certificate Revocation

If a workload is compromised:

1. Revoke its certificate with `clm revoke certificate`, as [Certificate Revocation](https://docs.akeyless.io/docs/certificate-revocation-list) describes.
2. Issue a new certificate with a new key.
3. Deploy the new identity.
4. Remove the compromised key.

Other workloads are not affected, because every identity has its own certificate.

## Design Principles

* **Protect the CA keys**: Create the CA keys as DFC Keys, do not export them, and use them only to sign certificates.
* **Separate trust from identity**: The root CA sets trust, the Certificate Authentication CA issues identities, and each workload logs in with its own certificate.
* **One certificate for each identity**: Do not share certificates or keys between workloads.
* **Do not issue identity certificates from the root CA**: The root signs CA certificates only.
* **Limit what can be issued**: Use the issuer rules, such as allowed domains, allowed SANs, and Organizational Units, so that only expected identities can get a certificate.
* **Limit who can log in**: The limits of the Authentication Method are a second control, next to the issuer rules. Use both.
* **Trust the CA, not single certificates**: Certificates can then be renewed, rotated, and revoked without a change to the Authentication Method.
* **Rotate identity certificates often**: Identity certificates have a shorter life than CA certificates.
* **Plan for growth**: One root CA can sign several Certificate Authentication CAs, for example one for Gateways and one for workloads.
* **Plan the whole lifecycle**: Set up issuance, renewal, rotation, revocation, expiration events, and audit logs from the start.

## Deployment Patterns

| Pattern | Fits | Structure |
| --- | --- | --- |
| One Certificate Authentication CA | Proofs of concept, development, small setups | One CA and one Authentication Method for all identities |
| Enterprise PKI (this guide) | Production with several kinds of workloads | A root CA, one Certificate Authentication CA, and a certificate for each identity |
| Several Certificate Authentication CAs | Large organizations, separate trust domains | One root CA, and a CA and an Authentication Method for each domain, for example Gateways, workloads, partners, and automation |
| A CA for each environment | Separate development, test, and production | One root CA, and a CA and an Authentication Method for each environment |
| High availability Gateways | Several Gateway clusters or regions | One CA, and a separate key and certificate for each Gateway |

The patterns can be combined. For example, one root CA can sign a Gateway CA for all Gateway clusters and a workload CA for each environment.

## Related Resources

* [Certificate Authentication Method](https://docs.akeyless.io/docs/auth-with-certificate)
* [Certificate Authorities](https://docs.akeyless.io/docs/certificate-authorities)
* [PKI Certificate Issuer](https://docs.akeyless.io/docs/ssh-and-pkitls-certificates)
* [CLI Reference - Certificates](https://docs.akeyless.io/docs/cli-reference-certificates)
