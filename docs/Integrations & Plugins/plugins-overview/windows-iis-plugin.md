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

> ⚠️ **Warning:** These steps are for version 2.0.0 or later. Earlier versions let any process on the server read every secret the agent can read. If you use one, see [Upgrade to 2.0.0](#upgrade-to-200).

### Requirements

* An Akeyless Gateway that the IIS machine can reach.
* An [Auth Method](https://docs.akeyless.io/docs/auth-overview) of one of the supported types: [API Key](https://docs.akeyless.io/docs/auth-with-api-key), [AWS IAM](https://docs.akeyless.io/docs/auth-with-aws), [Azure AD](https://docs.akeyless.io/docs/auth-with-azure), [GCP](https://docs.akeyless.io/docs/auth-with-gcp), [Certificate](https://docs.akeyless.io/docs/auth-with-certificate), or [Universal Identity](https://docs.akeyless.io/docs/auth-with-universal-identity). The Auth Method must be associated with a role that has read permission on the secrets you want to use.
* Windows Server with IIS.
* .NET 8 SDK, to build and publish the agent.
* An app on .NET Framework 4.7.2 or later, or on .NET 8.

### Step 1: Create the secrets in Akeyless

Create the secrets your app needs, for example `/prod/myapp/api-key` and `/prod/myapp/sql-connection-string`, and give the Auth Method's role read access to them.

### Step 2: Publish and install the agent

The agent is a Windows service that runs on the IIS machine. It signs in to the Gateway on behalf of your apps, so app pools do not need credentials. Each app pool can read only the secrets you allow for its Windows account.

1. Publish the agent:

   ```powershell
   git clone https://github.com/akeyless-community/akeyless-dotnet-integration.git
   cd akeyless-dotnet-integration
   dotnet publish src/Akeyless.IIS.Agent/Akeyless.IIS.Agent.csproj -c Release -o "C:\Program Files\Akeyless\IIS-Agent"
   ```

2. Edit `appsettings.json` next to the agent executable. `Clients` lists which secrets each app pool can read; replace `MyAppPool` with the name of your app pool. `AccessType` sets how the agent signs in to the Gateway. This example uses an API key; for the other types, see [Agent authentication types](#agent-authentication-types).

   ```json
   {
     "AkeylessAgent": {
       "GatewayUrl": "https://api.akeyless.io",
       "AccessType": "access_key",
       "AccessId": "<your-access-id>",
       "AccessKey": "<your-access-key>",
       "ListenUrl": "http://127.0.0.1:17890",
       "Clients": [
         {
           "Account": "IIS APPPOOL\\MyAppPool",
           "AllowedPaths": ["/prod/myapp/*"]
         }
       ]
     }
   }
   ```

   | Setting      | Description                                                                                                                                                                                  |
   | --- | --- |
   | `GatewayUrl` | The address of your Akeyless Gateway.                                                                                                                                                        |
   | `AccessType` | How the agent signs in to the Gateway: `access_key`, `aws_iam`, `azure_ad`, `gcp`, `cert`, or `universal_identity`. Default: `access_key`.                                                   |
   | `AccessId`   | The Access ID of the Auth Method the agent signs in with.                                                                                                                                    |
   | `AccessKey`  | The access key of the API key. Used with `access_key` only. Each other type has its own settings, listed in [Agent authentication types](#agent-authentication-types).                       |
   | `Clients`    | Required. Which Windows accounts can read which secrets. If it is empty, every request is denied. See [Control which secrets each site can read](#control-which-secrets-each-site-can-read). |
   | `PipeName`   | The Windows named pipe that serves secrets to your apps. Default: `akeyless-iis-agent`.                                                                                                      |
   | `ListenUrl`  | The address for health checks only. Must be a loopback address. Default: `http://127.0.0.1:17890`.                                                                                           |

   By default, other accounts on the server can read this file. A site that reads `AccessKey` or `UidToken` from it can bypass `Clients`. In an elevated PowerShell window, restrict the file to LocalSystem and administrators:

   ```powershell
   icacls "C:\Program Files\Akeyless\IIS-Agent\appsettings.json" /inheritance:r /grant:r "*S-1-5-18:F" "*S-1-5-32-544:F"
   ```

   If the service runs under another account, also give that account read access. If the file held a credential while other accounts could read it, rotate the credential.

   You can also set environment variables on the service, using a double underscore for nested settings, for example `AkeylessAgent__GatewayUrl`. Other accounts can read these from the registry by default, so do not use them for `AccessKey` or `UidToken`.

3. In an elevated PowerShell window, create and start the service:

   ```powershell
   $bin = "C:\Program Files\Akeyless\IIS-Agent\Akeyless.IIS.Agent.exe"
   New-Service -Name AkeylessIISAgent -DisplayName "Akeyless IIS Agent" -BinaryPathName "`"$bin`"" -StartupType Automatic
   Start-Service AkeylessIISAgent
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
   | --- | --- |
   | `unreachable`          | The agent could not reach the Gateway. Check `GatewayUrl` and the network path.                      |
   | `missing_credentials`  | A setting that the selected `AccessType` needs is not set.                                           |
   | `auth_failed`          | The Gateway refused the sign-in. Check the Access ID and the settings for the selected `AccessType`. |
   | `identity_unavailable` | The cloud metadata service gave no identity. Applies to `aws_iam`, `azure_ad`, and `gcp`.            |

### Step 3: Point the app pool to the agent

For each app pool that runs an app using Akeyless secrets:

1. In IIS Manager, open **Application Pools**, select the pool, and open **Advanced Settings**.
2. Under **Environment Variables**, add `AKEYLESS_AGENT_URL` with the value `pipe://akeyless-iis-agent`.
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

### Control which secrets each site can read

The agent identifies an app by the Windows account of its app pool and checks that account against `AkeylessAgent:Clients`. Everything that is not listed is denied.

```json
{
  "AkeylessAgent": {
    "Clients": [
      {
        "Account": "IIS APPPOOL\\SiteA",
        "AllowedPaths": ["/prod/siteA/*", "/prod/shared/smtp"]
      },
      {
        "Account": "IIS APPPOOL\\SiteB",
        "AllowedPaths": ["/prod/siteB/*"]
      }
    ]
  }
}
```

* **`Account`:** `IIS APPPOOL\<pool name>` for an app pool that uses the default `ApplicationPoolIdentity`. For other pools, use the Windows user, group, or SID.
* **`AllowedPaths`:** the exact path of a secret, or a folder that ends in `/*` to include everything below it. Paths are case-sensitive.
* If a request includes one path that is not allowed, the agent denies the whole request.
* After you change `Clients`, restart the service.

Limits:

* The agent cannot separate app pools that run under the same Windows account. Give each site its own app pool with `ApplicationPoolIdentity`.
* Administrators of the server, the agent's service account, and any account that can read the agent's credentials can bypass the agent.
* Give the agent's role in Akeyless read access only to the secrets its sites need.

The agent records each allowed or denied read in the Windows **Application** event log, under the source `Akeyless IIS Agent`. Records include the account and the secret paths, never the secret values. If an app asks the agent to read a `web.config` file and is denied, the record shows the file and the number of denied paths instead. Look for the `akeyless://` references in that file.

If the service runs under an account other than LocalSystem or `NT SERVICE\<name>`, add the SID of that account to the address on each app pool: `pipe://akeyless-iis-agent?owner=<service-account-sid>`. Without it, apps refuse to connect, because another process could be posing as the agent.

### Upgrade to 2.0.0

Version 2.0.0 does not serve secrets to apps built with an earlier version, so upgrade the agent and the apps together in a maintenance window. An app that restarts before both are upgraded cannot load its secrets.

1. Add `Clients` to the agent's `appsettings.json`, and keep a copy of the file.
2. Rebuild each app with the 2.0.0 library.
3. Stop the service, publish the new agent to the same folder, restore your `appsettings.json`, restrict the file again as in [Step 2](#step-2-publish-and-install-the-agent), including access for a custom service account, and start the service.
4. Deploy the apps, set `AKEYLESS_AGENT_URL` to `pipe://akeyless-iis-agent` on each app pool, and recycle the pools.
5. Check the event log for denied reads.

If untrusted code may have run on the server with an earlier version, rotate the secrets the agent could read.

### Troubleshooting

| Error in the app                                     | What to do                                                                                                                                   |
| --- | --- |
| `403`, "is not allowed to read"                      | Add the account and path from the message to `Clients`, then restart the service.                                                            |
| `403`, "is not allowed to read every secret referenced by this file" | Add the account and every `akeyless://` path in that file to `Clients`, then restart the service. |
| `403`, "served only over the agent's named pipe"     | Set `AKEYLESS_AGENT_URL` to `pipe://akeyless-iis-agent` and rebuild the app with the 2.0.0 library.                                          |
| "The Akeyless agent is not listening on pipe"        | Check that the service is running, is version 2.0.0 or later, and uses the same `PipeName`.                                                  |
| "which is not trusted to run the Akeyless agent"     | Check that the SID in the message is the agent's service account. If it is, add `?owner=<service-account-sid>` to `AKEYLESS_AGENT_URL`.       |

### Agent authentication types

`AkeylessAgent:AccessType` in the agent's `appsettings.json`, or `AkeylessAgent__AccessType` as an environment variable on the service, selects how the agent signs in to the Gateway. If it is not set, the agent uses `access_key`, so existing configurations keep working. The Auth Method must already exist in Akeyless and be associated with a role that can read the secrets.

All settings below go under `AkeylessAgent`. The examples show only the sign-in settings; keep your `Clients` setting next to them.

| `AccessType`           | Auth Method                                                                      | Required settings                                              | Optional settings                                |
| --- | --- | --- | --- |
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

Rotation and storage:

* Set `UidRotationMinutes` well below the token TTL. If the agent is stopped for longer than the TTL, the token expires and you need a new one.
* Give each server its own token, for example a child token. After a rotation the previous token stops working, so two agents cannot share one token.
* `UidToken` is only the starting token. To replace the token, set a new `UidToken` and restart the service.
* On Windows, the token file is encrypted with DPAPI for the service account. If you change the service account, delete the file and set a new `UidToken`.
* If another process rotates the token, set `UidRotationMinutes` to `0`. The agent then only reads the token from `UidTokenFile`.

### Notes

* **Cache time:** `AkeylessAgent:CacheTtlSeconds` sets how long the agent keeps a secret before it asks the Gateway again.
* **Refresh (.NET Framework only):** set `AKEYLESS_CACHE_TTL_SECONDS` on the app pool to a number above 0 to fetch secrets again on that interval. Otherwise secrets load again when the app pool recycles. In .NET 8, secrets load once at startup.
* **Secret paths without references:** set `AKEYLESS_SECRET_NAMES` to a list such as `/path/one;/path/two`.
* **Config file discovery:** `AkeylessAgent:AllowedConfigurationRoots` lists the folders the agent may read `web.config` files from when it discovers references on its own. The app's account still needs access to every secret the file refers to.
* **Direct mode:** leave out `AKEYLESS_AGENT_URL` and set `AKEYLESS_ACCESS_ID` and `AKEYLESS_ACCESS_KEY` on the app process. `AKEYLESS_GW_URL` defaults to `https://api.akeyless.io`. Direct mode supports an API key only; the other authentication types apply to the agent. This places credentials on every app, so the agent is recommended for production.
* **No references:** if the config has no `akeyless://` references, the Gateway is not called.
* **Logging:** do not write secret values, connection strings, or raw API error messages to logs.
* **Sample code:** the repository is a reference sample, not a ready-made package.
* **Remove the service:** run `sc.exe stop AkeylessIISAgent`, then `sc.exe delete AkeylessIISAgent`.
