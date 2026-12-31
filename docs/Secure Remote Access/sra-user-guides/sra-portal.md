---
title: Portal Login and Target Discovery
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
Use this page to sign in to the Secure Remote Access (SRA) portal and discover authorized targets by type.

The Secure Remote Access Portal is available through the main console at `http://Your-Akeyless-Gateway-URL:8000/sra/portal` or through the public SaaS console at `https://zerotrust.akeyless.io`.

All Akeyless-supported [resource types](https://docs.akeyless.io/docs/sra-resource-types) can be accessed using the **SRA Portal**, [CLI](https://docs.akeyless.io/docs/cli), or the [Desktop Application](https://docs.akeyless.io/docs/modern-pam-desktop-app).

**Note**: If you are managing multiple Secure Remote Access sessions concurrently, your web browser might suspend background tabs to save system resources. As a result, inactive SRA connections may unexpectedly terminate when you navigate back to them.

Currently, the SRA Portal supports the following authentication methods:

- [SAML](https://docs.akeyless.io/docs/auth-with-saml)
- [OIDC](https://docs.akeyless.io/docs/auth-with-oidc)
- [Certificate](https://docs.akeyless.io/docs/auth-with-certificate)
- [LDAP](https://docs.akeyless.io/docs/auth-with-ldap) (Gateway portal only)

<Callout icon="✅" theme="okay">
  ### **Tip&#x20;**

  **(Allowed redirect URL):** If you are using SAML or OIDC auth methods, ensure your Gateway URL is trusted.
</Callout>

## Connect from the Secure Remote Access Portal

1. Open the SRA Portal: `http://Your-Akeyless-Gateway-URL:8000/sra/portal`
2. Select the relevant authentication method. The default is **SAML**. Enter your SAML **Access ID**, or choose a different method.
3. The **Web Application Dispatcher** and **Web Proxy URL** fields are under **Advanced Settings**. The public portal also shows **Gateway URL (Rest API)**, for the Akeyless API endpoint of your Gateway, and **Web Access URL**, for the address of the SRA web service that serves RDP, database, and SSH sessions.
4. If you are also working with [Zero Trust Web Access](https://docs.akeyless.io/docs/sra-web-access-on-k8s), set the **Web Application Dispatcher** with the external URL of your dispatcher service on port `9000`. If you are working with Secure Proxy, also set the **Web Proxy URL** using port `19414`. For instructions on how to retrieve these URLs from your cluster, see [Get the Dispatcher Service URL](https://docs.akeyless.io/docs/sra-web-access-on-k8s#get-the-dispatcher-service-url).
5. Click the **Generate SAML Bookmark URL** to create a link to the completed form. The link is copied to your clipboard for you to save in a convenient place, such as your browser bookmarks, and use in the future to automatically complete the login details.
6. Click **Sign in**.

The portal shows all [resource types](https://docs.akeyless.io/docs/sra-resource-types) that your identity is authorized to access.

## Target Discovery in the Portal

After login, use the portal list view to discover targets by access mode and resource type.

Recommended discovery workflow:

1. Identify the relevant resource type (for example SSH, database, RDP, or web application).
2. Use portal search and visible filters to narrow large target inventories.
3. Launch directly when policy allows, or move to the request flow when approval is required.

For approval-gated flows, see [Request Access and Approval Flow](https://docs.akeyless.io/docs/sra-request-access-and-approval-flow).

![Secure Remote Access Portal resources view](https://files.readme.io/11ba4ba151caf6160d6f57e98c41057fd75b7415113415cbce25daaf528c4b0c-Screenshot_2026-06-11_at_12.52.16.png)

## Access Request Flow

From Gateway `4.53.0` and later, the portal supports Secure Remote Access request flows, and approvers can process those requests through the Event Center.

Use this flow to track request progress and quickly identify whether an SRA access request still requires approver action.

For setup and permissions, see [SRA RBAC Model](https://docs.akeyless.io/docs/sra-rbac-model) and [Request Access and Approval Flow](https://docs.akeyless.io/docs/sra-request-access-and-approval-flow).

## Switch the Portal Theme

Use the theme switch button on the right side of the portal header to toggle between light and dark mode.

1. Open the Secure Remote Access Portal and sign in.
2. In the portal header, select **Switch to Dark mode** or **Switch to Light mode**.
3. The portal updates immediately after the switch.

## Copy Long Text and Transfer Files

Copy actions in the portal use the browser clipboard. In active sessions, clipboard limits for long text can vary by browser. For large content, use file transfer instead of copy and paste.

Upload and download in a session require the **Upload Files** and **Download Files** [SRA capabilities](https://docs.akeyless.io/docs/sra-rbac-model).

### Add a Custom Target for SSH or RDP

In addition to the hosts already listed, you can add a hostname or IP address as a custom target, using a Permission Profile that can provide access.

> ℹ️ **Note:**
>
> - Custom targets are saved in the browser's local storage for each Access ID.
> - Any custom target that you added can be edited or deleted.
> - If the Permission Profile enforces host restrictions, you can only select one of its allowed hosts.

1. In the SSH or RDP window, choose **Custom Target** and click the **+** button.
2. Select the **Permission Profile**: an [SSH Cert Issuer](https://docs.akeyless.io/docs/sra-ssh) for SSH, or an [RDP dynamic secret](https://docs.akeyless.io/docs/sra-remote-desktop) for RDP.
3. Optionally, enter a username.
4. Enter or select the **Hostname** or **IP Address**.
5. Select **Confirm**.
