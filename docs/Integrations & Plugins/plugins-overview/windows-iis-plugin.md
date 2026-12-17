---
title: Microsoft IIS Plugin
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
**Microsoft Internet Information Services (IIS)** is Microsoft's web server for Windows Server, widely used to host web applications and APIs that rely on **TLS** certificates for **HTTPS**. The Akeyless integration for Microsoft IIS automates certificate issuance and renewal for IIS websites, so certificates can be delivered and bound without manual intervention, reducing the risk of outages caused by expired certificates.

This integration is powered by Akeyless's built-in [Certificate Provisioning to Windows Servers](https://docs.akeyless.io/docs/certificate-provisioning-to-windows) capability, which pushes a certificate stored in Akeyless to a Windows server over WinRM using a [Windows Target](https://docs.akeyless.io/docs/windows-target), and can automatically bind the certificate to an IIS website.

## Capabilities

- Push a certificate from Akeyless to a Windows server hosting **IIS**, in **PEM**, **PFX**, or **JKS** format.
- Automatically bind the certificate to an existing **IIS** website's **HTTPS** binding, or create a new binding if none exists.
- Restart the IIS website after provisioning so the new certificate takes effect.
- Run the integration from the Akeyless CLI or from the Akeyless Console.

For full configuration details, including CLI parameters and Console steps, see [Certificate Provisioning to Windows Servers](https://docs.akeyless.io/docs/certificate-provisioning-to-windows).

## Source code

The code for this integration is in the [akeyless-dotnet-integration](https://github.com/akeyless-community/akeyless-dotnet-integration) repository on GitHub.