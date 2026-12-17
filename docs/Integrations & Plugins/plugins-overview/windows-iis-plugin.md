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
**Microsoft Internet Information Services (IIS)** is Windows Server's web server, often used to host web apps and APIs that need TLS certificates. The Akeyless integration automates certificate issuance and renewal for IIS sites, which helps prevent outages from expired certificates.

The integration uses Akeyless's [Certificate Provisioning to Windows Servers](https://docs.akeyless.io/docs/certificate-provisioning-to-windows) capability. It pushes a stored certificate to a Windows server over WinRM through a [Windows Target](https://docs.akeyless.io/docs/windows-target) and can bind the certificate to an IIS website.

## Capabilities

- Push a certificate from Akeyless to a Windows server running IIS, in PEM, PFX, or JKS format.
- Bind the certificate to an existing website's HTTPS binding, or create a new binding if none exists.
- Restart the IIS website after provisioning so the new certificate takes effect.
- Run the integration from the Akeyless CLI or the Akeyless Console.
- Load secrets into your .NET web app when it starts (see below).

For full configuration details, including CLI parameters and Console steps, see [Certificate Provisioning to Windows Servers](https://docs.akeyless.io/docs/certificate-provisioning-to-windows).

## Load secrets into a .NET app

Your config holds references to secrets, not the secret values. When the app starts, the integration gets the real values from the Akeyless Gateway and keeps them in memory only.

The code is in the [akeyless-dotnet-integration](https://github.com/akeyless-community/akeyless-dotnet-integration) repository on GitHub. It is a reference sample, so use it according to your organization's policies.

**Before you start**

- A local agent (recommended): the IIS app reaches the agent, and the agent reaches the Gateway. App pools need no Gateway credentials. Set `AKEYLESS_AGENT_URL`, for example `http://127.0.0.1:17890`.
- Direct mode: the app reaches the Gateway itself. Set `AKEYLESS_GW_URL`, `AKEYLESS_ACCESS_ID`, and `AKEYLESS_ACCESS_KEY`.
- .NET Framework 4.7.2 or later with the `akeyless` 2.20.1 NuGet package, or .NET 8.

**Steps**

1. Install the agent as a Windows service (`Akeyless.IIS.Agent`). The steps are in the repository under `scripts/`.
2. In your config, replace each secret value with a reference:

```shell
akeyless:///prod/myapp/api-key
```

3. Load the secrets at startup.

.NET Framework, in `Global.asax.cs`:

```csharp
protected void Application_Start()
{
    Akeyless.Bootstrap.AkeylessFrameworkBootstrapper.EnrichConfigurationAtStartup();
}
```

.NET 8, in `Program.cs`:

```csharp
builder.Configuration.AddAkeylessResolvedSecrets();
```

4. Read your settings the way you always did, for example with `ConfigurationManager` or `IConfiguration`.

**Good to know**

- Secrets load again each time the app pool recycles. Timed refresh is only available for .NET Framework.
- Do not write secret values or connection strings to logs.