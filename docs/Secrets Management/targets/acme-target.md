---
title: Generic ACME Target
deprecated: false
hidden: false
metadata:
  robots: index
---
The Generic ACME Target enables the use of any [ACME (RFC 8555)](https://datatracker.ietf.org/doc/html/rfc8555)-compliant Certificate Authority as a Public Certificate Authority (CA) with an Akeyless [PKI Issuer](https://docs.akeyless.io/docs/ssh-and-pkitls-certificates).

Unlike the [Let's Encrypt](https://docs.akeyless.io/docs/lets-encrypt), [DigiCert](https://docs.akeyless.io/docs/digicert-target), and [Google CA](https://docs.akeyless.io/docs/google-ca-target) targets, which point to a preset ACME environment, the Generic ACME target accepts any ACME directory URL, so it can connect to any ACME server, public or private.

With a public CA, Akeyless cannot access the private key that signs certificates. Akeyless validates certificate issuance requests by connecting to the configured ACME server through the [Akeyless Gateway](https://docs.akeyless.io/docs/gateway-overview).

## Before You Begin

- Ensure an [Akeyless Gateway](https://docs.akeyless.io/docs/gateway-overview) is deployed and reachable.
- Collect the ACME directory URL of the target server.
- For DNS challenge flows, create the DNS provider target before creating the ACME target.
- Confirm that the DNS target has permissions to manage TXT records in the relevant zone.
- If the ACME server requires External Account Binding (EAB), collect the `eab-key-id` and `eab-hmac-key` values from the CA.

## Validation Method

The Generic ACME target supports three challenge types for proving domain ownership:

- `dns` (default): Ownership is proven by adding a DNS TXT record.
- `http`: Ownership is proven by hosting a challenge file at `http://<YOUR_DOMAIN>/.well-known/acme-challenge/`.
- `none`: No challenge is configured. Use this only when every domain in the request is already pre-authorized on the ACME server. If the server requires a challenge for any domain, issuance fails.

## Configure the ACME Target

### Use the CLI

#### DNS challenge examples

```shell DNS with AWS
akeyless target create acme \
--name <Target Name> \
--acme-url <ACME Directory URL> \
--email <ACME Account Email> \
--acme-challenge dns \
--dns-target-creds <AWS DNS Target Name> \
--hosted-zone <Route53 Hosted Zone ID>
```
```shell DNS with GCP
akeyless target create acme \
--name <Target Name> \
--acme-url <ACME Directory URL> \
--email <ACME Account Email> \
--acme-challenge dns \
--dns-target-creds <GCP DNS Target Name> \
--gcp-project <GCP Project ID>
```
```shell DNS with Azure
akeyless target create acme \
--name <Target Name> \
--acme-url <ACME Directory URL> \
--email <ACME Account Email> \
--acme-challenge dns \
--dns-target-creds <Azure DNS Target Name> \
--resource-group <Azure Resource Group Name>
```
```shell DNS with Cloudflare
akeyless target create acme \
--name <Target Name> \
--acme-url <ACME Directory URL> \
--email <ACME Account Email> \
--acme-challenge dns \
--dns-target-creds <Cloudflare DNS Target Name> \
--dns-zone <Cloudflare DNS Zone>
```
```shell DNS with a custom DNS target
akeyless target create acme \
--name <Target Name> \
--acme-url <ACME Directory URL> \
--email <ACME Account Email> \
--acme-challenge dns \
--dns-target-creds <Custom DNS Target Name>
```

#### HTTP challenge example

```shell
akeyless target create acme \
--name <Target Name> \
--acme-url <ACME Directory URL> \
--email <ACME Account Email> \
--acme-challenge http
```

#### No challenge (pre-authorized domains) example

```shell
akeyless target create acme \
--name <Target Name> \
--acme-url <ACME Directory URL> \
--email <ACME Account Email> \
--acme-challenge none
```

#### Key CLI flags

- `name`: A unique name for the target. The name can include a path to a virtual folder by using slash `/` separators. If the folder does not exist, Akeyless creates it with the target.
- `acme-url`: The ACME directory URL of the target server. Required.
- `email`: Email address used for ACME account registration.
- `acme-challenge`: ACME challenge type. Options are `dns` (default), `http`, and `none`.
- `eab-key-id`: External Account Binding (EAB) key identifier. Optional; must be set together with `eab-hmac-key`. This is a create-only value and cannot be changed on update.
- `eab-hmac-key`: External Account Binding (EAB) HMAC key. Optional; must be set together with `eab-key-id`. This is a create-only value and cannot be changed on update.
- `dns-target-creds`: Name of an existing target that holds DNS provider credentials. Required when `--acme-challenge=dns`. Supported target types are AWS, Azure, GCP, Cloudflare, and [Custom DNS](https://docs.akeyless.io/docs/custom-dns-target).
- `hosted-zone`: Amazon Route 53 hosted zone identifier. Required when `--acme-challenge=dns` and `--dns-target-creds` points to an AWS target.
- `dns-zone`: Cloudflare DNS zone identifier. Required when `--acme-challenge=dns` and `--dns-target-creds` points to a Cloudflare target.
- `resource-group`: Azure resource group name. Required when `--acme-challenge=dns` and `--dns-target-creds` points to an Azure target.
- `gcp-project`: GCP project ID. Optional - can be derived from the service account. Relevant only when `--acme-challenge=dns` and `--dns-target-creds` points to a GCP target.
- `dns-resolvers`: Custom DNS resolvers (`ip:port`) to use for DNS-01 propagation lookups. Repeat the flag for multiple resolvers. If omitted, Akeyless uses the system resolver configuration (`/etc/resolv.conf`) or Google Public DNS. Relevant only for DNS challenge.
- `dns-skip-precheck`: Skip the DNS TXT record pre-check before requesting CA validation. Default is `false`. If `--dns-propagation-wait` is not set, the Gateway waits a fixed 30 seconds before requesting validation. Relevant only for DNS challenge.
- `dns-propagation-wait`: Fixed wait time after the TXT record is published and before CA validation is requested (for example, `30s`, `2m`). Relevant only for DNS challenge.
- `dns-timeout`: Per-query DNS lookup timeout used during the pre-check phase (for example, `10s`). Ignored when `--dns-skip-precheck` is set. Relevant only for DNS challenge.
- `key`: Use this when you want to encrypt target secret values with a specific protection key instead of the account default key.

[View the complete list of target command parameters.](https://docs.akeyless.io/docs/cli-ref-targets)

### Use the Console

1. Log in to the Akeyless Console, and go to **Targets**, then **New**, then **Certificate Automation (ACME)**.

2. Define the **Name** of the target, and specify the **Location** as a path to the virtual folder where you want to create the new target, using slash `/` separators. If the folder does not exist, it will be created together with the target.

3. Select a **Protection key** with a Customer Fragment to enable Zero-Knowledge and click **Next**. [Read more about Zero-Knowledge Encryption](https://docs.akeyless.io/docs/gateway-zero-knowledge).

4. Define the remaining parameters as follows:

- **ACME URL**: The ACME directory URL of the target server.
- **Email**: Email address used to register the ACME account.
- **Challenge Type**: **DNS**, **HTTP**, or **None**.
- **EAB Key ID** and **EAB HMAC Key**: Optional External Account Binding values required by some ACME servers. These can only be set when creating the target.
- **DNS Provider**: **AWS**, **GCP**, **Azure**, **Cloudflare**, or **Custom DNS** (relevant only if **Challenge Type** is **DNS**).
- **Target**: Select a target that contains the DNS provider credentials (relevant only if **Challenge Type** is **DNS**).
- **Hosted Zone**: Route 53 hosted zone identifier (relevant only if **Challenge Type** is **DNS** and **DNS Provider** is **AWS**).
- **Resource Group**: Azure resource group name (relevant only if **Challenge Type** is **DNS** and **DNS Provider** is **Azure**).
- **GCP Project**: GCP Cloud DNS project ID. Optional when **DNS Provider** is **GCP**.
- **DNS Zone**: Cloudflare DNS zone name (relevant only if **Challenge Type** is **DNS** and **DNS Provider** is **Cloudflare**).

1. Click **Finish**.

## DNS Propagation Checking

By default, Akeyless performs a DNS TXT record pre-check before asking the Certificate Authority to validate the DNS-01 challenge, reducing validation failures caused by DNS propagation delay. Use `--dns-skip-precheck` to skip the pre-check; in that case, set `--dns-propagation-wait` to control how long the Gateway waits before requesting CA validation (default is 30 seconds). Use `--dns-resolvers` to point the pre-check at specific resolvers instead of the system default or Google Public DNS, and `--dns-timeout` to tune the per-query lookup timeout during the pre-check (ignored when the pre-check is skipped).

## Issue Certificates With HTTP Challenge

When the ACME target is configured with `--acme-challenge=http`, certificate issuance is a two-phase flow:

1. Request the certificate:

```shell
akeyless get-pki-certificate \
--cert-issuer-name <PKI Issuer Name> \
--csr-file-path <path/to/request.csr>
```

2. Deploy the challenge file to the URL path returned in `http_challenge_info.file_path` using the value in `http_challenge_info.file_content`.

3. Finalize validation and issuance:

```shell
akeyless validate-certificate-challenge \
--cert-display-id <Certificate Display ID> \
--timeout 120
```

4. Retrieve the issued certificate value:

```shell
akeyless get-certificate-value \
--cert-issuer-name <PKI Issuer Name> \
--display-id <Certificate Display ID>
```

<Callout icon="ℹ️" theme="info">
  ### Note:

  `validate-certificate-challenge` is required for HTTP challenge flows. DNS and None challenge flows do not require this additional validation command.
</Callout>

## Related Akeyless Capabilities

The ACME target works together with:

- [PKI Issuers and Certificate Issuance](https://docs.akeyless.io/docs/ssh-and-pkitls-certificates)
- [Custom DNS Target](https://docs.akeyless.io/docs/custom-dns-target) for DNS providers beyond AWS, Azure, GCP, and Cloudflare
- [Certificate Storage](https://docs.akeyless.io/docs/certificate-storage)
- [Event Center](https://docs.akeyless.io/docs/event-center) for certificate expiration notifications
