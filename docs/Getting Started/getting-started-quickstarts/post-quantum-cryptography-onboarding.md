---
title: Post-Quantum Cryptography Onboarding
excerpt: >-
  Start with post-quantum cryptography (PQC) in Akeyless: discover certificates,
  find what is not quantum ready, issue ML-DSA certificates, create ML-DSA and
  ML-KEM keys, and use hybrid post-quantum TLS.
deprecated: false
hidden: false
metadata:
  robots: index
---
A quantum computer that is large enough can break RSA and elliptic-curve (EC) cryptography. Most certificates and keys use these algorithms today. Post-quantum cryptography (PQC) uses algorithms that are built to stay safe against such computers.

This page is the starting point for PQC in Akeyless. It shows how to find what you have, check what is not quantum ready, and replace it.

1. **Find** your certificates and keys.
2. **Check** which ones are not quantum ready.
3. **Replace** them, starting with the ones that live longest.
4. **Protect** your connections with hybrid post-quantum TLS.

## What Akeyless Supports

| Use | Algorithms | Read More |
| --- | --- | --- |
| CA signing keys, certificates, and certificate revocation lists (CRLs) | ML-DSA: `MLDSA44`, `MLDSA65`, `MLDSA87` | [Post-Quantum Cryptography in CLM](https://docs.akeyless.io/docs/clm-post-quantum-cryptography) |
| Signing data | ML-DSA | [Post-Quantum Classic Keys](https://docs.akeyless.io/docs/post-quantum-classic-keys) |
| Encrypting data | ML-KEM: `MLKEM768`, `MLKEM1024`, `MLKEM768X25519` (hybrid) | [Post-Quantum Classic Keys](https://docs.akeyless.io/docs/post-quantum-classic-keys) |
| TLS connections | Hybrid key exchange `X25519MLKEM768` | [PQC Support Reference](https://docs.akeyless.io/docs/gateway-pqc-support-reference) |

## Before You Start

| To Do This                                      | You Need                                                                                                                                                                |
| ----------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Create ML-DSA or ML-KEM keys                    | [Gateway](https://docs.akeyless.io/docs/gateway-overview) version 5.8.0 or later on the Gateway that creates or uses the key                                            |
| Sign certificates with ML-DSA                   | Gateway version 5.9.0 or later on the Gateways that sign certificates and CRLs, and **Classic** allowed as a **Protection Key Type**                                    |
| Run `akeyless clm` commands                     | Akeyless CLI version 1.159.0 or later                                                                                                                                   |
| Scan with Identity & Secrets Intelligence (ISI) | An ISI license and ISI permissions. See [Identity & Secrets Intelligence](https://docs.akeyless.io/docs/identity-and-secrets-intelligence) and the page of each scanner |

## Step 1: Find Your Certificates

Choose by where the certificates are. You can use more than one way.

**If you know where your certificates are**, and they are managed in a cloud provider, Kubernetes, or Akeyless, run [Identity & Secrets Intelligence (ISI)](https://docs.akeyless.io/docs/identity-and-secrets-intelligence) to see which ones are not quantum ready.&#x20;

| Where the Certificates Are      | What to Use                                                                                                                                                                                                                            | Where the Results Appear                                          |
| ------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| AWS, Azure, GCP, and Kubernetes | ISI scanners: [AWS](https://docs.akeyless.io/docs/aws-scanner), [Azure](https://docs.akeyless.io/docs/azure-scanner), [GCP](https://docs.akeyless.io/docs/gcp-scanner), [Kubernetes](https://docs.akeyless.io/docs/kubernetes-scanner) | ISI findings. The certificates are not copied into Akeyless items |
| Already stored in Akeyless      | [ISI Akeyless scanner](https://docs.akeyless.io/docs/akeyless-scanner)                                                                                                                                                                 | ISI findings                                                      |

Follow the recommended remediation path as described in [here](https://docs.akeyless.io/docs/post-quantum-cryptography-onboarding#step-3-replace-what-is-not-ready).&#x20;

I&#x66;**&#x20;you do not know where your certificates are**, find them first:

| Where to Search                                            | What to Use                                                                                                                    | Where the Results Appear      |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | ----------------------------- |
| Servers and devices that answer TLS on your network        | [Certificate Discovery](https://docs.akeyless.io/docs/certificate-discovery)                                                   | Certificate items in Akeyless |
| Public domains                                             | [Certificate Discovery](https://docs.akeyless.io/docs/certificate-discovery)                                                   | Certificate items in Akeyless |
| Certificate stores and files on Active Directory computers | [Active Directory migration](https://docs.akeyless.io/docs/resource-discovery#set-up-automatic-migration-for-active-directory) | Certificate items in Akeyless |

Then run the [ISI Akeyless scanner](https://docs.akeyless.io/docs/akeyless-scanner) to see which of the found certificates are not quantum ready.

### Certificate Discovery

[Certificate Discovery](https://docs.akeyless.io/docs/certificate-discovery) scans IP addresses, CIDR ranges, and DNS names. It saves the certificates that have a common name, with their chain and where they were found. Certificates with the same common name and issuer are saved as versions of one item, and only the latest version is checked.

```shell
akeyless clm discover run \
--targets <IPs, CIDR ranges, or DNS names> \
--ports 443,8443 \
--destination-path '/pqc-inventory' \
--tag pqc-inventory
```

In the Akeyless Console, go to **Discovery & Migration** > **New** > **Certificate Discovery**. To run it again and again, use `akeyless clm discover schedule`.

What you can do with the results:

* Check the algorithms of a certificate and its chain:

  ```shell
  akeyless describe-item \
  --name '/pqc-inventory/<certificate-name>' \
  --json \
  --jq-expression '.item_general_info.certificate_chain_info.certificate_chain[] | {subject, public_key_algorithm_name, signature_algorithm_name}'
  ```

* Get notified before certificates expire. Add `--expiration-event-in <days>` to the discovery command.

* Check them for quantum readiness with the ISI Akeyless scanner.

* Issue new certificates from an ML-DSA issuer to replace them.

### Active Directory Migration

Active Directory migration can search the computers in your domain for certificates, including certificates that no network port serves. See [Resource Discovery](https://docs.akeyless.io/docs/resource-discovery).

Where it looks:

* **Windows:** the `LocalMachine\My`, `LocalMachine\Root`, and `CurrentUser\My` certificate stores.
* **Linux:** certificate files under `/etc/ssl`, `/etc/pki`, `/opt`, and `/usr/local`.
* **AI Certificate Discovery (optional):** more folders, suggested by AI Insights from the services that run on each computer. Add `--ai-certificate-discovery true`.

What it leaves out: certificate authority (CA) certificates, expired certificates, and files in test and demo folders. Certificates with the same common name on the same computer are saved only once. To see CA certificates that a server presents, use Certificate Discovery.

You need an [LDAP Target](https://docs.akeyless.io/docs/ldap-target) for Active Directory, and SSH or WinRM access from the Gateway to the computers. On Linux computers, the account needs `sudo` without a password, and read access to the certificate and key files.

<Callout icon="⚠️" theme="warn">
  ### **Before you run it:**

  * The `certificates` discovery type works only together with `computers`. With the default target type (`windows`), the migration also creates Targets for Windows computers, and a linked Target for each certificate.
  * On Linux, if a private key is found with a certificate, the key is imported into Akeyless too.
</Callout>

```shell
akeyless gateway-create-migration \
--name pqc-ad-certificates \
--type active_directory \
--target-location '/pqc-inventory/ad' \
--ad-target-name <LDAP Target name> \
--ad-domain-name example.com \
--ad-discovery-types computers \
--ad-discovery-types certificates \
--ad-computer-base-dn 'CN=Computers,DC=example,DC=com' \
--ad-targets-path-template '/pqc-inventory/ad/servers/{{COMPUTER_NAME}}' \
--ad-certificates-path-template '/pqc-inventory/ad/certificates/{{COMPUTER_NAME}}/{{COMMON_NAME}}' \
--gateway-url 'https://<Your-Akeyless-GW-URL>:8000'
```

```shell
akeyless gateway-sync-migration \
--name pqc-ad-certificates \
--gateway-url 'https://<Your-Akeyless-GW-URL>:8000'
```

All parameters are in [CLI Reference - Automatic Migration](https://docs.akeyless.io/docs/cli-reference-automatic-migration).

### ISI Scanners

[ISI scanners](https://docs.akeyless.io/docs/scanners) connect to an environment and list its certificates, without changing them.

| Scanner                                                        | Certificates It Finds                                                                                            | Checked for Quantum Readiness |
| -------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ----------------------------- |
| [Akeyless](https://docs.akeyless.io/docs/akeyless-scanner)     | Certificate items stored in Akeyless, including discovered ones                                                  | Yes                           |
| [AWS](https://docs.akeyless.io/docs/aws-scanner)               | AWS Certificate Manager, one region for each scanner. Some key types, such as EC and RSA 4096, may not be listed | Yes                           |
| [Azure](https://docs.akeyless.io/docs/azure-scanner)           | Key Vault and Application Gateway                                                                                | Yes                           |
| [Azure](https://docs.akeyless.io/docs/azure-scanner)           | App Service, and Entra ID app registration client certificates                                                   | No. Check these by hand       |
| [GCP](https://docs.akeyless.io/docs/gcp-scanner)               | Private CA, Certificate Manager, and Compute Engine SSL certificates                                             | Yes                           |
| [Kubernetes](https://docs.akeyless.io/docs/kubernetes-scanner) | Secrets of type `kubernetes.io/tls`                                                                              | Yes                           |

The GitHub, GitLab, Atlassian, and Claude scanners do not discover certificates.

In the Akeyless Console, go to **Products** > **Identity & Secrets Intelligence** > **Scanners** > **New**. For the Akeyless scanner, include certificates and keys under **Object Type**.

The Akeyless scanner sees only the objects that the Gateway's Admin Access ID can list. It skips the others without a warning. It does not check CA certificates that are attached to signing keys, so check your own CA certificates by hand.

## Step 2: Check What Is Not Quantum Ready

ISI has two [Post-Quantum Readiness Policies](https://docs.akeyless.io/docs/post-quantum-readiness-policies):

| Finding                                                                 | What It Flags                                                                                                  | Severity |
| ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------- |
| [Not Quantum Ready](https://docs.akeyless.io/docs/certificate-policies) | A certificate that is signed with a classical algorithm, such as RSA, ECDSA, or Ed25519                        | Low      |
| [Key Not Quantum Ready](https://docs.akeyless.io/docs/key-policies)     | An RSA, EC (including Ed25519), SM2, or AES-128 key in AWS KMS, Azure Key Vault, Google Cloud KMS, or Akeyless | Low      |

Keep in mind:

* Both findings have Low severity, so look for them by name. They do not show up at the top of the list.
* The certificate check reads the signature algorithm only. A certificate with an RSA key that is signed by an ML-DSA CA is not flagged. Check the public key algorithm too.
* A certificate with an unknown algorithm is not flagged. No finding does not prove that a certificate is quantum ready.
* Keys that the cloud provider manages are not checked.

You can export findings from the **Findings** page as CSV or JSON.

## Step 3: Replace What Is Not Ready

Start with CA certificates, certificates with a long life, and data that must stay secret for many years. RSA and EC keep working next to ML-DSA, so each system can move when it is ready.

For each ISI finding:

1. In the Akeyless Console, open the finding on the **Findings** page.
2. Open the **Remediate** tab. It shows remediation steps, and you can ask AI questions about the finding.
3. Replace the certificate where it is used. ISI does not replace it for you. Some cloud services do not accept post-quantum certificates yet.
4. At the end of the remediation steps, select **Mark as Resolved**. The finding changes to **Pending Close**.
5. Run the scanner again. If the problem is gone, the finding closes. If the scan still finds it, the finding opens again.

If you cannot replace the certificate yet, select **Accept Risk** or **Ignore** on the finding.

Use these guides to replace certificates:

| Goal | Read More |
| --- | --- |
| Create a post-quantum root CA and a first certificate | [CLM Quick Start](https://docs.akeyless.io/docs/clm-quick-start) |
| Add an intermediate CA | [Build Your Chain of Trust - Manual Guide](https://docs.akeyless.io/docs/ca-chain-of-trust-manually) |
| Create a root and intermediate CA in one command | [Build Your Chain of Trust](https://docs.akeyless.io/docs/build-your-chain-of-trust) |
| Let clients request certificates with ACME | [ACME Server](https://docs.akeyless.io/docs/acme-server) |
| Renew certificates | [Certificate Renewal](https://docs.akeyless.io/docs/certificate-renewal) |
| Deliver certificates to servers and cloud services (PEM format) | [Certificate Provisioning](https://docs.akeyless.io/docs/certificate-provisioning) |
| Revoke certificates with an ML-DSA signed CRL | [Certificate Revocation List](https://docs.akeyless.io/docs/certificate-revocation-list) |

Before you replace a certificate, confirm that every server, client, and library that uses it can read ML-DSA certificates.

To create post-quantum keys:

```shell
akeyless create-classic-key \
--name /pqc/signing-key \
--alg MLDSA65 \
--gateway-url 'https://<Your-Akeyless-GW-URL>:8000'
```

```shell
akeyless create-classic-key \
--name /pqc/encryption-key \
--alg MLKEM768X25519 \
--gateway-url 'https://<Your-Akeyless-GW-URL>:8000'
```

`MLKEM768X25519` is not available in [FIPS mode](https://docs.akeyless.io/docs/fips).

### What Still Needs RSA or EC

* [Public CA](https://docs.akeyless.io/docs/public-ca) certificates
* Online Certificate Status Protocol (OCSP)
* [SCEP Server](https://docs.akeyless.io/docs/scep-server) (RSA only)
* [Certificate authentication](https://docs.akeyless.io/docs/certificate-authentication-pki) to Akeyless
* [SSH certificates](https://docs.akeyless.io/docs/sra-ssh-certificates)
* [kubectl Access](https://docs.akeyless.io/docs/kubectl-access) with `kube-exec-creds` (RSA only)
* PFX and JKS formats, when the private key is ML-DSA

See the [full list](https://docs.akeyless.io/docs/clm-post-quantum-cryptography#features-that-need-rsa-or-ec-keys).

## Step 4: Protect Your Connections

<Callout icon="far fa-circle-info" theme="info">
  ### Note

  Protecting your connections does not depend on steps 1 to 3.
</Callout>

Someone can record encrypted traffic today and decrypt it later, when a large enough quantum computer exists. This is called "harvest now, decrypt later". A secret that stays valid for a long time is at risk from the day it is sent.

Akeyless protects connections with hybrid post-quantum TLS, called `X25519MLKEM768`. It combines a classical key exchange (X25519) with a post-quantum one (ML-KEM 768). It is used when both sides support TLS 1.3 and `X25519MLKEM768`.

### What You Need to Do

| Connection                                                                 | What to Do                                                                                                    |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| Client to Akeyless SaaS                                                    | Nothing. It is on by default                                                                                  |
| Gateway to Akeyless SaaS                                                   | Nothing. It is on by default                                                                                  |
| Client to Akeyless Gateway                                                 | Turn on TLS on the Gateway and require TLS 1.3                                                                |
| Client to a load balancer or ingress that ends TLS in front of the Gateway | Turn on `X25519MLKEM768` on the load balancer or ingress. The Gateway settings do not control this connection |

If a proxy inspects TLS traffic between the Gateway and Akeyless SaaS, the proxy decides the key exchange. Check that it supports `X25519MLKEM768`.

### Turn It On for Your Gateway

**1. Turn on TLS.** In the [Gateway Configuration Manager](https://docs.akeyless.io/docs/configure-gateway), under the **General** tab:

* In **Enable TLS for**, select the services that your clients use.
* Add the **TLS Certificate** and the **TLS Private Key**, and save.

On the unified Gateway (the `akeyless-gateway` chart), TLS covers ports `8000` and `8200`. The `akeyless gateway-update-tls-cert` command replaces the certificate, but it does not turn TLS on. On Kubernetes, you can also turn on TLS in `values.yaml`, as shown below. See [TLS Settings](https://docs.akeyless.io/docs/gateway-tls-settings).

<Callout icon="⚠️" theme="warn">
  ### Note

  If the Gateway cannot load the certificate or the key, it starts without TLS and writes an error to its log. Make sure that the Gateway address opens with `https://`.
</Callout>

**2. Require TLS 1.3.** This stops clients from connecting with TLS 1.2, which has no post-quantum protection.

For Docker, add this to your `docker run` command:

```shell
-e MIN_TLS_VERSION=TLSv1.3
```

For Kubernetes, set this in the `values.yaml` file of the `akeyless-gateway` chart:

```yaml
globalConfig:
  TLSConf:
    enabled: true
    minimumTlsVersion: TLSv1.3
    # The Kubernetes Secret with the certificate and key, if you use one
    tlsExistingSecret: <secret-name>
```

To create the Secret, see [Gateway Kubernetes Helm Values Reference](https://docs.akeyless.io/docs/gateway-kubernetes-helm-values-reference).

**3. Restart or redeploy** all Gateway instances in the cluster.

<Callout icon="⚠️" theme="warn">
  ### **Note**

  **Before you require TLS 1.3:** clients that support only TLS 1.2 can no longer connect. Check your clients first.
</Callout>

The minimum TLS version setting does not change the KMIP Server (port `5696`).

### Check That It Works

1. Open your Gateway in a current browser, for example `https://<Your-Akeyless-GW-URL>:8000/console`.
2. Open Developer Tools and go to the security details of the page.
3. Look for `X25519MLKEM768` in the connection details.

If your clients use another port, such as `8200`, check it the same way. If you see only `X25519`, the browser does not support `X25519MLKEM768`, or something in front of the Gateway ends the TLS connection.

### Check Your Clients

A client that does not support `X25519MLKEM768` still connects, with a classical key exchange and no error. Keep your clients up to date. These support it:

* Current major browsers
* Current versions of the Akeyless CLI
* Go programs, including programs that use the Akeyless Go SDK, when they are built with Go 1.24 or later and their `go.mod` file says Go 1.24 or later

For other SDKs and programs, check the TLS library that they use.

For more details, see [PQC Support Reference](https://docs.akeyless.io/docs/gateway-pqc-support-reference).

## All PQC Documentation

| Topic | Pages |
| --- | --- |
| Overview | [What Is Akeyless?](https://docs.akeyless.io/docs/what-is-akeyless), [DFC Deep Dive](https://docs.akeyless.io/docs/dfc-deep-dive) |
| Certificate Lifecycle Management | [Overview](https://docs.akeyless.io/docs/certificate-lifecycle-management), [PQC in CLM](https://docs.akeyless.io/docs/clm-post-quantum-cryptography), [Quick Start](https://docs.akeyless.io/docs/clm-quick-start), [Certificate Authorities](https://docs.akeyless.io/docs/certificate-authorities), [Manual Chain of Trust](https://docs.akeyless.io/docs/ca-chain-of-trust-manually), [Chain of Trust](https://docs.akeyless.io/docs/build-your-chain-of-trust), [PKI Certificate Issuer](https://docs.akeyless.io/docs/ssh-and-pkitls-certificates), [Issuers](https://docs.akeyless.io/docs/issuers), [ACME Server](https://docs.akeyless.io/docs/acme-server) |
| Certificate operations | [Discovery](https://docs.akeyless.io/docs/certificate-discovery), [Storage](https://docs.akeyless.io/docs/certificate-storage), [Provisioning](https://docs.akeyless.io/docs/certificate-provisioning), [Renewal](https://docs.akeyless.io/docs/certificate-renewal), [Revocation](https://docs.akeyless.io/docs/certificate-revocation-list) |
| Limits | [Public CA](https://docs.akeyless.io/docs/public-ca), [SCEP Server](https://docs.akeyless.io/docs/scep-server), [Certificate Authentication](https://docs.akeyless.io/docs/certificate-authentication-pki), [kubectl Access](https://docs.akeyless.io/docs/kubectl-access), [Signing Tools](https://docs.akeyless.io/docs/signing-tools) |
| ISI | [Overview](https://docs.akeyless.io/docs/identity-and-secrets-intelligence), [Policies](https://docs.akeyless.io/docs/policies), [Post-Quantum Readiness Policies](https://docs.akeyless.io/docs/post-quantum-readiness-policies), [Certificate Policies](https://docs.akeyless.io/docs/certificate-policies), [Key Policies](https://docs.akeyless.io/docs/key-policies) |
| Keys | [Post-Quantum Classic Keys](https://docs.akeyless.io/docs/post-quantum-classic-keys), [Classic Keys](https://docs.akeyless.io/docs/classic-keys) |
| TLS | [PQC Support Reference](https://docs.akeyless.io/docs/gateway-pqc-support-reference), [TLS Settings](https://docs.akeyless.io/docs/gateway-tls-settings), [Docker Configuration](https://docs.akeyless.io/docs/gateway-docker-advanced-configuration), [Helm Values](https://docs.akeyless.io/docs/gateway-kubernetes-helm-values-reference), [Configure Gateway](https://docs.akeyless.io/docs/configure-gateway) |
| CLI and API | [CLI Reference - Certificates](https://docs.akeyless.io/docs/cli-reference-certificates), [Create Classic Key API](https://docs.akeyless.io/reference/createclassickey), [Create Signer Key API](https://docs.akeyless.io/reference/clmcreatesignerkey) |