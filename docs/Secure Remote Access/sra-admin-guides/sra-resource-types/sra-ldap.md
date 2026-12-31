---
title: LDAP Access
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
You can enable Secure Remote Access with LDAP or Active Directory credentials, using a Dynamic Secret that generates temporary credentials or a Rotated Secret:

* **Remote Desktop**: Users sign in to a Windows host over RDP with the LDAP credentials. The item appears under Remote Desktop in the Secure Remote Access Portal, and the host is the Windows machine, not the LDAP server.
* **Web applications**: A Rotated Secret can also inject its credentials into a web application.

## Prerequisites

To enable Secure Remote Access with LDAP credentials you need:

* The [Secure Remote Access](https://docs.akeyless.io/docs/sra-setup-overview) deployed.

* An [SRA access rule](https://docs.akeyless.io/docs/sra-rbac-model) for each user on the LDAP secret, with the `allow_access`, `request_access`, or `justify_access_only` capability. For example, `akeyless set-role-rule --role-name <role-name> --path </path/to/item> --rule-type sra-rule --capability allow_access`.

## Create an LDAP Secret

If you don't already have an LDAP secret, see the following docs to either create a [Dynamic Secret](https://docs.akeyless.io/docs/ldap-dynamic-secret) or [Rotated Secret](https://docs.akeyless.io/docs/create-an-ldap-rotated-secret) that specifies the server details and access credentials.

If you already have a relevant secret, continue below.

## Set Up Remote Access to an LDAP Server from the Akeyless CLI

Let's set up remote access to an LDAP server using the Akeyless CLI. If you’d prefer, see how to do this from the [Akeyless Console](https://docs.akeyless.io/docs/sra-ldap#set-up-remote-access-to-an-ldap-server-from-the-akeyless-console) instead.

Run the relevant command to define the following fields to the secret that specifies the LDAP server details and access credentials:

```shell Dynamic Secret
akeyless dynamic-secret update ldap \
--name <dynamic secret name> \
--secure-access-enable true \
--secure-access-host <hostname or IP>
```
```shell Rotated Secret
akeyless rotated-secret update ldap \
--name <rotated secret name> \
--secure-access-enable true \
--secure-access-rdp-domain <domain> \
--secure-access-host <hostname or IP> \
--rotate-after-disconnect <true|false>
```

where:

* **secure-access-host:** The hostname (or IP address) of the Windows host that users connect to. For multiple values repeat this flag.

Optional:

* **external-username:** Dynamic Secret only. Allow providing external user for a domain user \[true/false].
* **secure-access-rdp-domain:** Required for a Rotated Secret. For a Dynamic Secret, required when `external-username` is true and the secret creates credentials for a fixed user. The domain of the LDAP user.
* **rotate-after-disconnect:** Optional for Rotated Secret. Controls post-session rotation. Supported values are `false`, `true`, `0` (immediate), or a positive number of minutes to delay rotation.

To inject a Rotated Secret into a web application, set the application URL:

```shell
akeyless rotated-secret update ldap \
--name <rotated secret name> \
--secure-access-enable true \
--secure-access-rdp-domain <domain> \
--secure-access-web true \
--secure-access-url <Web Application URL>
```

## Set Up Remote Access to an LDAP Server from the Akeyless Console

Let's set up remote access to a LDAP server from the Akeyless Console. If you'd prefer, see how to do this from the [Akeyless CLI](https://docs.akeyless.io/docs/sra-ldap#set-up-remote-access-to-an-ldap-server-from-the-akeyless-cli) instead.

1. Log in to the Akeyless Console and go to **Items**.

2. Select the Dynamic Secret or the Rotated Secret that specifies the LDAP server details and access credentials.

3. Click on the **Secure Remote Access** tab, select the pencil icon, and enable **Secure Remote Access**, then fill in the following fields:

    * `Host(s)`: The hostname (or IP address) of the Windows host that users connect to.
    * `Externally Provided Username`: Optional for Dynamic Secret. Select to enable an external username to log into the target host.
    * `Override User`: Optional for Dynamic Secret. Override the RDP Domain username.
    * `Domain`: Optional for Dynamic Secret, required only when `Externally Provided Username` is ticked. Only required when the dynamic secret is configured to create credentials for a fixed user. This option defines the domain to which the LDAP user for whom credentials are created belongs.
    * `Rotate after disconnection`: Optional for Rotated Secret. Rotate immediately or set a delayed rotation schedule after the session ends.

4. To the right of the **Enable Secure Remote Access** field, select the tick mark icon to save your changes.
