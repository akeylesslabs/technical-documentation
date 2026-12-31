---
title: GCP Portal Access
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
You can enable Secure Remote Access to GCP Portal on a dedicated static secret that stores the credentials for GCP, or on a [GCP Dynamic Secret](https://docs.akeyless.io/docs/gcp-dynamic-secrets) with the `external` access type.

Users can then access the GCP Portal from the Secure Remote Access Portal without being exposed to your GCP credentials in Isolated mode.

## Prerequisites

To enable Secure Remote Access to the GCP Portal you need:

* A [Static Secret](https://docs.akeyless.io/docs/static-secrets) that specifies the GCP login details, with **Web Access** selected.

* The [Secure Remote Access](https://docs.akeyless.io/docs/sra-setup-overview) deployed.

* The [Akeyless Browser Extension](https://docs.akeyless.io/docs/sra-web-extension-sa).

* The [Zero Trust Web Access](https://docs.akeyless.io/docs/sra-web-access-on-k8s).

* The GCP Portal site URL specified in the `values.yaml` file on the Zero Trust Web Access deployment.

* An [SRA access rule](https://docs.akeyless.io/docs/sra-rbac-model) for each user on the secret, with the `allow_access`, `request_access`, or `justify_access_only` capability. For example, `akeyless set-role-rule --role-name <role-name> --path </path/to/item> --rule-type sra-rule --capability allow_access`.

## Set Up Remote Access to GCP Portal from the Akeyless CLI

For a static secret:

```shell
akeyless update-item --name <static secret name> \
--secure-access-enable true \
--secure-access-url https://console.cloud.google.com \
--secure-access-web-browsing <true/false>
```

For a Dynamic Secret:

```shell
akeyless dynamic-secret update gcp \
--name <dynamic secret name> \
--secure-access-enable true \
--secure-access-url https://console.cloud.google.com \
--secure-access-web-browsing <true/false>
```

## Set Up Remote Access to GCP Portal from the Akeyless Console

1. Log in to the Akeyless Console and go to **Items**.

2. Create a new static secret and enter the **Value** specifying the GCP portal login details in the following format:`Username..Password` and click Next.

   <Callout icon="📘" theme="info">
     ### Info

     The **Secret** value is a concatenation of your GCP Username and your GCP Password with double dots as a delimiter.
   </Callout>

3. On the next screen, tick the box to `Enable Secure Remote Access` and fill in the following fields for the `Web Access` option:

   * `Injection URL`: The GCP login URL to inject secrets. For example, `https://console.cloud.google.com`.

   * `Secure Web Browsing`: Optional, secure web browsing over isolated web browser **available only with** [Zero Trust Web Access](https://docs.akeyless.io/docs/sra-web-access-on-k8s).

4. Save your changes.

For a Dynamic Secret, select the item, open the **Secure Remote Access** tab, enable **Secure Remote Access**, and fill in the same web access fields.

## Access the GCP Portal from the Secure Remote Access Portal

Log in to the Secure Remote Access Portal and select the required GCP target.

### Secure Web Browsing (Isolated)

All secrets which have **Secure Web Browsing** option enabled are marked with a badge in the Akeyless Secure Remote Access Portal.

> ℹ️ **Note:**
>
> Make sure that the GCP Portal site URL is specified in the `values.yaml` file on the Web Access Bastion.