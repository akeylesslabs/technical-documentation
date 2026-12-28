---
title: Microsoft IIS Plugin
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
**Microsoft Internet Information Services (IIS)** is Windows Server's web server, often used to host web apps and APIs that need TLS certificates. The Akeyless integration automates certificate issuance and renewal for IIS sites, which helps prevent outages from expired certificates.

The integration uses Akeyless's [Certificate Provisioning to Windows Servers](https://docs.akeyless.io/docs/certificate-provisioning-to-windows) capability. It pushes a stored certificate to a Windows server over WinRM through a [Windows Target](https://docs.akeyless.io/docs/windows-target) and can bind the certificate to an IIS website.

## Capabilities

* Push a certificate from Akeyless to a Windows server running IIS, in PEM, PFX, or JKS format.
* Bind the certificate to an existing website's HTTPS binding, or create a new binding if none exists.
* Restart the IIS website after provisioning so the new certificate takes effect.
* Run the integration from the Akeyless CLI or the Akeyless Console.
* Load secrets into a .NET web app hosted on IIS when it starts.

For full configuration details, including CLI parameters and Console steps, see [Certificate Provisioning to Windows Servers](https://docs.akeyless.io/docs/certificate-provisioning-to-windows).

## Load secrets into a .NET app

Your app's config holds references to secrets instead of the secret values. When the app starts, the integration gets the real values from the Akeyless Gateway and keeps them in memory only.

Repository: [akeyless-dotnet-integration](https://github.com/akeyless-community/akeyless-dotnet-integration)

### Requirements

* An Akeyless Gateway that the IIS machine can reach.
* An [Auth Method](https://docs.akeyless.io/docs/auth-overview) of one of the supported types: [API Key](https://docs.akeyless.io/docs/auth-with-api-key), [AWS IAM](https://docs.akeyless.io/docs/auth-with-aws), [Azure AD](https://docs.akeyless.io/docs/auth-with-azure), [GCP](https://docs.akeyless.io/docs/auth-with-gcp), [Certificate](https://docs.akeyless.io/docs/auth-with-certificate), or [Universal Identity](https://docs.akeyless.io/docs/auth-with-universal-identity). The Auth Method must be associated with a role that has read permission on the secrets you want to use.
* Windows Server with IIS.
* .NET 8 SDK, to build and publish the agent.
* An app on .NET Framework 4.7.2 or later, or on .NET 8.

### Step 1: Create the secrets in Akeyless

Create the secrets your app needs, for example `/prod/myapp/api-key` and `/prod/myapp/sql-connection-string`, and give the Auth Method's role read access to them.

### Step 2: Publish and install the agent

The agent is a Windows service that runs on the IIS machine. It signs in to the Gateway on behalf of your apps, so app pools do not need credentials.

1. Publish the agent:

```powershell
git clone https://github.com/akeyless-community/akeyless-dotnet-integration.git
cd akeyless-dotnet-integration
dotnet publish src/Akeyless.IIS.Agent/Akeyless.IIS.Agent.csproj -c Release -o "C:\Program Files\Akeyless\IIS-Agent"
```

2. Create `appsettings.json` next to the agent executable. `AccessType` sets how the agent signs in to the Gateway. This example uses an API key; for the other types, see [Agent authentication types](#agent-authentication-types).

```json
{
  "AkeylessAgent": {
    "GatewayUrl": "https://api.akeyless.io",
    "AccessType": "access_key",
    "AccessId": "<your-access-id>",
    "AccessKey": "<your-access-key>",
    "ListenUrl": "http://127.0.0.1:17890"
  }
}
```

| Setting      | Description                                                                                                                                                            |
| ------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GatewayUrl` | The address of your Akeyless Gateway.                                                                                                                                  |
| `AccessType` | How the agent signs in to the Gateway: `access_key`, `aws_iam`, `azure_ad`, `gcp`, `cert`, or `universal_identity`. Default: `access_key`.                             |
| `AccessId`   | The Access ID of the Auth Method the agent signs in with.                                                                                                              |
| `AccessKey`  | The access key of the API key. Used with `access_key` only. Each other type has its own settings, listed in [Agent authentication types](#agent-authentication-types). |
| `ListenUrl`  | Must be a loopback address. Default: `http://127.0.0.1:17890`.                                                                                                         |

To keep credentials out of files, set environment variables on the service instead, using a double underscore for nested settings: `AkeylessAgent__GatewayUrl`, `AkeylessAgent__AccessType`, `AkeylessAgent__AccessId`, `AkeylessAgent__AccessKey`.

3. In an elevated PowerShell window, create and start the service:

```powershell
sc.exe create AkeylessIISAgent binPath= "\"C:\Program Files\Akeyless\IIS-Agent\Akeyless.IIS.Agent.exe\""
sc.exe start AkeylessIISAgent
```

4. Check the agent. Open `http://127.0.0.1:17890/health/ready` on the server. A `200` response means the agent reached the Gateway and signed in. The response also shows the active `accessType`:

```json
{
  "status": "healthy",
  "role": "akeyless-iis-agent",
  "accessType": "access_key",
  "gateway": "reachable",
  "detail": "Gateway authentication succeeded."
}
```

A `503` response means the agent could not sign in. The `gateway` field shows why:

| `gateway` value        | Meaning                                                                                              |
| ---------------------- | ---------------------------------------------------------------------------------------------------- |
| `unreachable`          | The agent could not reach the Gateway. Check `GatewayUrl` and the network path.                      |
| `missing_credentials`  | A setting that the selected `AccessType` needs is not set.                                           |
| `auth_failed`          | The Gateway refused the sign-in. Check the Access ID and the settings for the selected `AccessType`. |
| `identity_unavailable` | The cloud metadata service gave no identity. Applies to `aws_iam`, `azure_ad`, and `gcp`.            |

### Step 3: Point the app pool to the agent

For each app pool that runs an app using Akeyless secrets:

1. In IIS Manager, open **Application Pools**, select the pool, and open **Advanced Settings**.
2. Under **Environment Variables**, add `AKEYLESS_AGENT_URL` with the value `http://127.0.0.1:17890`.
3. Recycle the pool.

Do not set `AKEYLESS_ACCESS_ID` or `AKEYLESS_ACCESS_KEY` on the pool when you use the agent. Application pools are set up the same way for every `AccessType`.

### Step 4: Use references in your app config

Replace each secret value with a reference in the format `akeyless:///path/to/secret`.

.NET Framework, in `web.config`:

```xml
<appSettings>
  <add key="MyApiKey" value="akeyless:///prod/myapp/api-key" />
</appSettings>
<connectionStrings>
  <add name="DefaultConnection"
       connectionString="akeyless:///prod/myapp/sql-connection-string"
       providerName="System.Data.SqlClient" />
</connectionStrings>
```

.NET 8, in `appsettings.json`:

```json
{
  "Secrets": {
    "ApiKey": "akeyless:///prod/myapp/api-key"
  },
  "ConnectionStrings": {
    "DefaultConnection": "akeyless:///prod/myapp/sql-connection-string"
  }
}
```

### Step 5: Load the secrets at startup

.NET Framework: reference `Akeyless.Bootstrap.Net472`, or add the `akeyless` 2.20.1 NuGet package and copy the source files. Add the [binding redirects](https://github.com/akeyless-community/akeyless-dotnet-integration/blob/main/src/Akeyless.Bootstrap.Net472/README.md#binding-redirects) to your `web.config`; without them the app fails to load `System.Text.Json` at startup. Then call this first in `Application_Start` in `Global.asax.cs`:

```csharp
protected void Application_Start()
{
    Akeyless.Bootstrap.AkeylessFrameworkBootstrapper.EnrichConfigurationAtStartup();
}
```

.NET 8: call this right after `WebApplication.CreateBuilder` in `Program.cs`:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Configuration.AddAkeylessResolvedSecrets();
```

Read your settings as usual, with `ConfigurationManager` or `IConfiguration`. On .NET Framework, read values through `ConfigurationManager` or `Akeyless.Bootstrap.AppConfiguration`, because some keys are held in memory.

### Agent authentication types

`AkeylessAgent:AccessType` in the agent's `appsettings.json`, or `AkeylessAgent__AccessType` as an environment variable on the service, selects how the agent signs in to the Gateway. If it is not set, the agent uses `access_key`, so existing configurations keep working. The Auth Method must already exist in Akeyless and be associated with a role that can read the secrets.

All settings below go under `AkeylessAgent`.

| `AccessType`           | Auth Method                                                                      | Required settings                                              | Optional settings                                |
| ---------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------- | ------------------------------------------------ |
| `access_key` (default) | [API Key](https://docs.akeyless.io/docs/auth-with-api-key)                       | `AccessId`, `AccessKey`                                        |                                                  |
| `aws_iam`              | [AWS IAM](https://docs.akeyless.io/docs/auth-with-aws)                           | `AccessId`                                                     |                                                  |
| `azure_ad`             | [Azure AD](https://docs.akeyless.io/docs/auth-with-azure)                        | `AccessId`                                                     | `AzureObjectId` or `AzureClientId`, `AzureCloud` |
| `gcp`                  | [GCP](https://docs.akeyless.io/docs/auth-with-gcp)                               | `AccessId`                                                     | `GcpAudience` (default `akeyless.io`)            |
| `cert`                 | [Certificate](https://docs.akeyless.io/docs/auth-with-certificate)               | `AccessId`, and `CertThumbprint` or `CertFile` + `CertKeyFile` | `CertStoreLocation` (default `LocalMachine`)     |
| `universal_identity`   | [Universal Identity](https://docs.akeyless.io/docs/auth-with-universal-identity) | `UidToken`, `UidTokenFile`                                     | `UidRotationMinutes` (default `15`), `AccessId`  |

After you change `AccessType` or its settings, restart the service and check `http://127.0.0.1:17890/health/ready` again.

For all options and limits, see the [agent README](https://github.com/akeyless-community/akeyless-dotnet-integration/blob/main/src/Akeyless.IIS.Agent/README.md#authentication-methods).

#### Cloud IAM: `aws_iam`, `azure_ad`, `gcp`

No secret is stored in the configuration. The agent uses the identity of the VM it runs on.

* **AWS:** the EC2 instance profile, read through IMDSv2. If `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and `AWS_SESSION_TOKEN` are set on the service, the agent uses them instead. Commercial AWS regions only.
* **Azure:** the VM's managed identity. For a user-assigned identity, set `AzureObjectId` or `AzureClientId`. Azure Arc machines are not supported.
* **GCP:** the VM's default service account. Set `GcpAudience` if your Auth Method uses an audience other than `akeyless.io`.

```json
{
  "AkeylessAgent": {
    "GatewayUrl": "https://api.akeyless.io",
    "AccessType": "aws_iam",
    "AccessId": "<your-access-id>"
  }
}
```

For Azure or GCP, change `AccessType` to `azure_ad` or `gcp`.

#### Certificate: `cert`

The agent signs a one-time challenge with the private key, so the key is never sent to the Gateway. RSA and ECDSA keys are supported.

* **Windows certificate store (recommended):** import the certificate into **Personal** (`LocalMachine\My`) and set `CertThumbprint`. The key can be non-exportable. If the service runs under an account other than LocalSystem, give that account read access to the private key: in `certlm.msc`, select the certificate, then **All Tasks** > **Manage Private Keys**.
* **PEM files:** set `CertFile` (leaf certificate first, then any intermediates) and `CertKeyFile` (an unencrypted private key). Restrict both files to the service account.

```json
{
  "AkeylessAgent": {
    "GatewayUrl": "https://api.akeyless.io",
    "AccessType": "cert",
    "AccessId": "<your-access-id>",
    "CertThumbprint": "<certificate-thumbprint>"
  }
}
```

The agent loads the certificate each time it signs in. A PEM file renewed in place needs no restart. A renewed certificate in the store has a new thumbprint, so update `CertThumbprint` and restart the service.

#### Universal Identity: `universal_identity`

The agent rotates the token when it starts and then every `UidRotationMinutes`, and keeps the current token in `UidTokenFile`.

1. Create a folder that only the service can use, so other users cannot replace the token file. This example is for a service that runs as LocalSystem:

```powershell
New-Item -ItemType Directory -Force C:\ProgramData\Akeyless\IIS-Agent
icacls C:\ProgramData\Akeyless\IIS-Agent /inheritance:r /grant:r "*S-1-5-18:(OI)(CI)F" "*S-1-5-32-544:(OI)(CI)F"
```

2. Set the token and the file path:

```json
{
  "AkeylessAgent": {
    "GatewayUrl": "https://api.akeyless.io",
    "AccessType": "universal_identity",
    "UidToken": "<your-uid-token>",
    "UidTokenFile": "C:\\ProgramData\\Akeyless\\IIS-Agent\\uid-token"
  }
}
```

Keep in mind:

* Set `UidRotationMinutes` well below the token TTL. If the agent is stopped for longer than the TTL, the token expires and you need a new one.
* Give each server its own token, for example a child token. After a rotation the previous token stops working, so two agents cannot share one token.
* `UidToken` is only the starting token. To replace the token, set a new `UidToken` and restart the service.
* On Windows, the token file is encrypted with DPAPI for the service account. If you change the service account, delete the file and set a new `UidToken`.
* If another process rotates the token, set `UidRotationMinutes` to `0`. The agent then only reads the token from `UidTokenFile`.

### Notes

* **Cache time:** `AkeylessAgent:CacheTtlSeconds` sets how long the agent keeps a secret before it asks the Gateway again.
* **Refresh (.NET Framework only):** set `AKEYLESS_CACHE_TTL_SECONDS` on the app pool to a number above 0 to fetch secrets again on that interval. Otherwise secrets load again when the app pool recycles. In .NET 8, secrets load once at startup.
* **Secret paths without references:** set `AKEYLESS_SECRET_NAMES` to a list such as `/path/one;/path/two`.
* **Config file discovery:** `AkeylessAgent:AllowedConfigurationRoots` lists the folders the agent may read `web.config` files from when it discovers references on its own.
* **Direct mode:** leave out `AKEYLESS_AGENT_URL` and set `AKEYLESS_ACCESS_ID` and `AKEYLESS_ACCESS_KEY` on the app process. `AKEYLESS_GW_URL` defaults to `https://api.akeyless.io`. Direct mode supports an API key only; the other authentication types apply to the agent. This places credentials on every app, so the agent is recommended for production.
* **No references:** if the config has no `akeyless://` references, the Gateway is not called.
* **Logging:** do not write secret values, connection strings, or raw API error messages to logs.
* **Sample code:** the repository is a reference sample, not a ready-made package.
* **Remove the service:** run `sc.exe stop AkeylessIISAgent`, then `sc.exe delete AkeylessIISAgent`.
