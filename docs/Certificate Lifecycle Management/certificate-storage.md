---
title: Certificate Storage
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
      slug: event-center
      title: Event Center
---
## Overview

Akeyless Certificate storage allows you to securely store, sort, and browse through your certificates in one secure location, as well as set expiration notifications so you are always prepared.

The certificates are treated as their own type of item inside the Akeyless Platform with their parsed information saved in the form of a JSON array to represent the certificate chain. The item will include both the certificate itself and the private key (if it exists), which will be stored completely encrypted.

## Managing a Certificate with the CLI

### Creating a New Certificate

To create a new certificate, use the following command:

```shell create certificate
akeyless clm import certificate \
--name <certificate-name> \
--cert-file-path <path-to-certificate>
```

The main parameters for the command are as follows:

* `name`: A unique name for the Certificate. The name can include the path to the virtual folder in which you want to create it, using slash `/` separators. If the folder does not exist, it will be created together with the Certificate.

* `cert-file-path`: Path to a file that contains the certificate in one of the following formats: `pem,cer,crt,pfx,p12`.

* `cert-data-base64`: The content of the certificate in Base64 format. When this parameter is provided, the `cert-file-path` parameter is not required.

* `key-file-path`: Optional, path to the file with the certificate's private key.

* `key-data-base64`: The content of the certificate’s private key in Base64 format. When this parameter is provided, the `key-file-path` parameter is not required.

* `expiration-event-in`: How many days before the expiration of the certificate would you like to be notified, this parameter can be added multiple times for multiple notifications.

You can find the complete list of parameters for this command in the [CLI Reference - Certificates](https://docs.akeyless.io/docs/cli-reference-certificates#clm-import-certificate) section.

> ℹ️ **Note:**
>
> A certificate with an ML-DSA key, a post-quantum cryptography (PQC) algorithm, can be stored the same way in PEM format, together with its ML-DSA private key. The PFX and JKS formats are not available for a certificate with an ML-DSA private key. For more information, see [Post-Quantum Cryptography in CLM](https://docs.akeyless.io/docs/clm-post-quantum-cryptography).

### Getting a Certificate

To view a certificate's value, use the following command:

```shell get certificates
akeyless clm get certificate \
--name <certificate-name>
```

This command will return the certificates with the chain if it exists, as well as the private key if it exists.

You can find the complete list of parameters for this command in the [CLI Reference - Certificates](https://docs.akeyless.io/docs/cli-reference-certificates#clm-get-certificate) section.

### Updating a Certificate

This command is similar to the creation command, but instead of creating a new item it will update the data in the existing item and overwrite the expiration notifications. The command is as follows:

```shell update-certificate
akeyless clm update certificate \
--name <certificate-name> \
--certificate <path-to-certificate>
```

The parameters work the same way as in the creation command, but some of them have different names:

* `certificate`: Path to a file that contains the certificate (`cert-file-path` in the creation command).

* `value`: The content of the certificate in Base64 format (`cert-data-base64` in the creation command).

* `private-key`: Optional, path to the file with the certificate's private key (`key-file-path` in the creation command).

* `key-data`: The content of the certificate's private key in Base64 format (`key-data-base64` in the creation command).

You can find the complete list of parameters for this command in the [CLI Reference - Certificates](https://docs.akeyless.io/docs/cli-reference-certificates#clm-update-certificate) section.

## Managing a Certificate in the Console

1. Select **Items**, then **New**, then **Certificate**.

2. Basic Configuration (fill in the following parameters):

   * **Name (mandatory):** A unique Certificate name.

   * **Location:** Location within your Akeyless account.

   * **Description:** General description of the Certificate (optional).

   * **Tags:** Assign tags to the Certificate (optional).

   * **Delete Protection:** When enabled, protects the Certificate from accidental deletion.

   * **Protection key:** If you wish to protect a certificate with one of your keys other than the default you can select it here.

   * Click on **Next**.

3. Certificate Configuration (fill in the following parameters):

   * **Certificate (Mandatory):** Upload the certificate itself from a file.

   * **Private Key:** If exists, you may also upload the certificate's private key from a file.

   * **Expiration Notification:** If you wish to get notified when the certificate's expiration date comes near, click on **⊕ Add Notification** and adjust the day count from the default 30 to any number you desire. This can be done multiple times to receive more than one notification.

<Callout icon="✅" theme="okay">
  ### **Tip:**

  To view the entire certificate hierarchy simply click on the **View Certificate Details** to get a the decoded information of your certificate.
</Callout>

## Downloading a Certificate

You can download a stored certificate in the format required by your target environment, without converting it manually.

### Supported Formats

| Format        | Extension | Common Use                                |
| --- | --- | --- |
| PEM (default) | `.pem`    | Linux, NGINX, Apache, most cloud services |
| PFX (PKCS#12) | `.pfx`    | Windows, IIS, Azure                       |
| JKS           | `.jks`    | Java applications, Tomcat, Kafka          |

PFX and JKS files are always password-protected. The private key is not included by default and must be explicitly requested.

By default, the full certificate chain is downloaded. For certificates issued with a split certificate chain, you can download only the leaf certificate instead.

### Download a Certificate with the CLI

Use the `clm get certificate` command with the `--output-format` flag:

```shell PEM
akeyless clm get certificate \
--name <certificate-name> \
--certificate-file-output cert.pem \
--private-key-file-output key.pem
```

```shell PFX
akeyless clm get certificate \
--name <certificate-name> \
--output-format pfx \
--password <file-password> \
--include-private-key \
--certificate-file-output cert.pfx
```

```shell JKS
akeyless clm get certificate \
--name <certificate-name> \
--output-format jks \
--password <file-password> \
--include-private-key \
--certificate-file-output cert.jks
```

Where:

* `name`: The certificate name.

* `output-format`: The download format: `pem` (default), `pfx`, or `jks`.

* `password`: Password to protect the PFX or JKS file. Required when `output-format` is `pfx` or `jks`.

* `include-private-key`: Includes the private key in the PFX or JKS file. Relevant only when `output-format` is `pfx` or `jks`.

* `leaf-only`: Downloads only the leaf certificate instead of the full chain. Available only for certificates issued with split certificate chain enabled.

* `certificate-file-output`: File to write the certificate to.

* `private-key-file-output`: File to write the private key to (PEM format).

You can find the complete list of parameters for this command in the [CLI Reference - Certificates](https://docs.akeyless.io/docs/cli-reference-certificates#clm-get-certificate) section.

### Download a Certificate in the Console

1. Select **Items** and open the relevant **Certificate** item.

2. Click **Download** and select the desired format: **PEM**, **PFX**, or **JKS**.

3. For **PFX** and **JKS**, set a **Password** to protect the file, and select **Include Private Key** if the private key should be part of the file.

4. Click **Download** to save the file.
