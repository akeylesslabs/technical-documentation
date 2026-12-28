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

- Push a certificate from Akeyless to a Windows server running IIS, in PEM, PFX, or JKS format.
- Bind the certificate to an existing website's HTTPS binding, or create a new binding if none exists.
- Restart the IIS website after provisioning so the new certificate takes effect.
- Run the integration from the Akeyless CLI or the Akeyless Console.
- Load secrets into a .NET web app hosted on IIS when it starts.

For full configuration details, including CLI parameters and Console steps, see [Certificate Provisioning to Windows Servers](https://docs.akeyless.io/docs/certificate-provisioning-to-windows).

## Load secrets into a .NET app

Your app's config holds references to secrets instead of the secret values. When the app starts, the integration gets the real values from the Akeyless Gateway and keeps them in memory only.

Repository: [akeyless-dotnet-integration](https://github.com/akeyless-community/akeyless-dotnet-integration)

### Requirements

- An Akeyless Gateway that the IIS machine can reach.
- An [API Key](/docs/auth-with-api-key) , [Certificates](/docs/auth-with-certificate) , [AWS IAM](/docs/auth-with-aws), [Azure AD](/docs/auth-with-azure) , [GCP](/docs/auth-with-gcp)  or a [Universal Identity](/docs/auth-with-universal-identity) [Auth Method](/docs/auth-overview) with read permission on the secrets you want to use.
- Windows Server with IIS.
- .NET 8 SDK, to build and publish the agent.
- An app on .NET Framework 4.7.2 or later, or on .NET 8.

### Step 1: Create the secrets in Akeyless

Create the secrets your app needs, for example `/prod/myapp/api-key` and `/prod/myapp/sql-connection-string`, and give the API key read access to them.

### Step 2: Publish and install the agent

The agent is a Windows service that runs on the IIS machine. It signs in to the Gateway on behalf of your apps, so app pools do not need credentials.

1. Publish the agent:

```powershell
git clone https://github.com/akeyless-community/akeyless-dotnet-integration.git
cd akeyless-dotnet-integration
dotnet publish src/Akeyless.IIS.Agent/Akeyless.IIS.Agent.csproj -c Release -o "C:\Program Files\Akeyless\IIS-Agent"
```

2. In an elevated PowerShell window, create and start the service:

```powershell
sc.exe create AkeylessIISAgent binPath= "\"C:\Program Files\Akeyless\IIS-Agent\Akeyless.IIS.Agent.exe\""
sc.exe start AkeylessIISAgent
```

3. Create `appsettings.json` next to the agent executable (in this example we will use API Key):

```json
{
  "AkeylessAgent": {
    "GatewayUrl": "https://api.akeyless.io",
    "AccessId": "<your-access-id>",
    "AccessKey": "<your-access-key>",
    "ListenUrl": "http://127.0.0.1:17890"
  }
}
```

| Setting                    | Description                                                    |
| -------------------------- | -------------------------------------------------------------- |
| `GatewayUrl`               | The address of your Akeyless Gateway.                          |
| `AccessId` and `AccessKey` | The API key the agent uses to sign in.                         |
| `ListenUrl`                | Must be a loopback address. Default: `http://127.0.0.1:17890`. |

To keep the key out of files, set environment variables on the service instead, using a double underscore for nested settings: `AkeylessAgent__GatewayUrl`, `AkeylessAgent__AccessId`, `AkeylessAgent__AccessKey`.

4. Check the agent. Open `http://127.0.0.1:17890/health/ready` on the server. A `200` response means the agent reached the Gateway and signed in.

### Step 3: Point the app pool to the agent

For each app pool that runs an app using Akeyless secrets:

1. In IIS Manager, open **Application Pools**, select the pool, and open **Advanced Settings**.
2. Under **Environment Variables**, add `AKEYLESS_AGENT_URL` with the value `http://127.0.0.1:17890`.
3. Recycle the pool.

Do not set `AKEYLESS_ACCESS_ID` or `AKEYLESS_ACCESS_KEY` on the pool when you use the agent.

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

.NET Framework: reference `Akeyless.Bootstrap.Net472`, or add the `akeyless` 2.20.1 NuGet package and copy the source files. Call this first in `Application_Start` in `Global.asax.cs`:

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

### Notes

- **Cache time:** `AkeylessAgent:CacheTtlSeconds` sets how long the agent keeps a secret before it asks the Gateway again.
- **Refresh (.NET Framework only):** set `AKEYLESS_CACHE_TTL_SECONDS` on the app pool to a number above 0 to fetch secrets again on that interval. Otherwise secrets load again when the app pool recycles. In .NET 8, secrets load once at startup.
- **Secret paths without references:** set `AKEYLESS_SECRET_NAMES` to a list such as `/path/one;/path/two`.
- **Config file discovery:** `AkeylessAgent:AllowedConfigurationRoots` lists the folders the agent may read `web.config` files from when it discovers references on its own.
- **Direct mode:** leave out `AKEYLESS_AGENT_URL` and set `AKEYLESS_ACCESS_ID` and `AKEYLESS_ACCESS_KEY` on the app process. `AKEYLESS_GW_URL` defaults to `https://api.akeyless.io`. This places credentials on every app, so the agent is recommended for production.
- **No references:** if the config has no `akeyless://` references, the Gateway is not called.
- **Logging:** do not write secret values, connection strings, or raw API error messages to logs.
- **Sample code:** the repository is a reference sample, not a ready-made package.
- **Remove the service:** run `sc.exe stop AkeylessIISAgent`, then `sc.exe delete AkeylessIISAgent`.