---
title: Certificate Renewal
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
Akeyless provides a simple flow for certificates renewals, without the need to manually regenerate a **CSR**, while maintaining the certificate metadata including any [provisioning](https://docs.akeyless.io/docs/certificate-provisioning) settings.

As part of the renewal, the user can choose either to renew the certificate using a **new key and CSR**, which is considered best practice, or **using the existing key** when the private key is stored in the certificate item. In both modes, all fields will be automatically populated from the expired certificate.

Upon successful renewal, if [provisioning](https://docs.akeyless.io/docs/certificate-provisioning) settings exist, the certificate is provisioned automatically.

> ℹ️ **Post-quantum certificates:**
>
> Certificates with ML-DSA keys are renewed in the same way, by hand or automatically. When a new key is generated, it has the same ML-DSA type as the key of the certificate that is renewed. See [Post-Quantum Cryptography in CLM](https://docs.akeyless.io/docs/clm-post-quantum-cryptography).

## Renew a Certificate Using the Akeyless CLI

Run the following command to renew a certificate with the CLI:

```shell
akeyless clm renew certificate \
--name <Certificate name> \
--generate-key
```

Where:

* `name`: The certificate full name, alternatively can be provided using `item-id` instead.
* `generate-key`: Generate a new key as part of the certificate renewal. If not provided, the certificate private key is used if it exists (stored on the certificate item).
* `issuer-name`: Optional. The name of the PKI certificate issuer that signs the renewed certificate.
* `ttl`: Optional. The lifetime of the renewed certificate. It cannot be longer than the TTL of the issuer.

Upon successful renewal a new version will be created on the certificate item itself, and automatic provisioning will be triggered based on the existing settings.

You can find the complete list of additional parameters for this command in the [CLI Reference - Certificates](https://docs.akeyless.io/docs/cli-reference-certificates#clm-renew-certificate) section.

## Renew Certificates Automatically

A PKI certificate issuer can renew the certificates that it issued before they expire. Set `--auto-renew` and `--scheduled-renew` on the issuer, together with a `--destination-path`, so that the certificates are stored in Akeyless:

```shell
akeyless clm update root-ca-issuer \
--name /pki/pqc/root-issuer \
--auto-renew \
--scheduled-renew 14
```

With this setting, each certificate is renewed 14 days before its own expiration date. Use `clm update intermediate-ca-issuer` or `clm update external-ca-issuer` for the other issuer types.

## Renew a Certificate Using the Akeyless Console

Certificates can be renewed, either from the item or the event itself. the following flow will describe the renewal flow from the certificate item itself:

1. Log in to the Akeyless Console, and go to Items, find the certificate you wish to renew.
2. Click on the **Certificate**, open the **Action Menu**, and click **Certificate Renewal**.
3. You will be asked to either **Generate new CSR and Key** or **Use an existing Key** when applicable.
4. Click **Renew** to renew the certificate, once done, a pop-up with the **Certificate** and **Private Key** will appear.

To renew a certificate from the **Event Center**:

1. Open the **Event Center** and open the **Action Menu** on the event of the certificate that is about to expire.
2. Click **Certificate Renewal**.
3. You will be asked to either **Generate new CSR and Key** or **Use an existing Key** when applicable.
4. Click **Renew** to renew the certificate, once done, a pop-up with the **Certificate** and **Private Key** will appear.

## Viewing the Certificate Versions

In Akeyless Console, select on the **certificate** item and then, select **Versions**. You will find a table listing all the versions of the certificate and keys.
