---
title: CLI
excerpt: Command Line Interface (CLI)
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
slug: cli
---
There are multiple methods to interact with the Akeyless Platform for managing, creating, and fetching multiple types of supported [secrets](https://docs.akeyless.io/docs/manage-your-secrets-overview). One of them is our Command Line Interface (CLI).

The Akeyless CLI has pre-compiled binary versions for **Linux**, **macOS**, and **Windows** that can be installed locally.

## Download

Run the following commands to download and install the CLI binary:

```shell Linux AMD
curl -o akeyless https://akeyless-cli.s3.us-east-2.amazonaws.com/cli/latest/cli-linux-amd64
chmod +x akeyless
./akeyless
```
```shell Linux ARM
curl -o akeyless https://akeyless-cli.s3.us-east-2.amazonaws.com/cli/latest/cli-linux-arm64
chmod +x akeyless
./akeyless
```
```shell macOS Intel
curl -o akeyless https://akeyless-cli.s3.us-east-2.amazonaws.com/cli/latest/cli-darwin-amd64
chmod +x akeyless
./akeyless
```
```shell macOS Apple Silicon
curl -o akeyless https://akeyless-cli.s3.us-east-2.amazonaws.com/cli/latest/cli-darwin-arm64
chmod +x akeyless
./akeyless
```
```powershell Windows
curl -o akeyless.exe https://akeyless-cli.s3.us-east-2.amazonaws.com/cli/latest/cli-windows-amd64.exe
.\akeyless.exe
```

Alternatively, you can install it using a package manager, such as: `brew`, `apt`, `yum`, or `dnf`:

```shell brew
brew tap akeylesslabs/tap
brew trust akeylesslabs/tap
brew install akeyless
```
```shell apt
apt-get update && apt-get install -y curl gnupg

curl -fsSL https://akeyless.jfrog.io/artifactory/api/security/keypair/akeyless_cli_repo/public |
gpg --dearmor -o /usr/share/keyrings/akeyless.gpg

echo "deb [arch=amd64 signed-by=/usr/share/keyrings/akeyless.gpg] https://akeyless.jfrog.io/artifactory/akeyless-cli-debian stable main" |
tee /etc/apt/sources.list.d/akeyless.list

apt-get update
apt-get install -y akeyless
```
```shell yum
yum install -y curl gnupg2

curl -fsSL https://akeyless.jfrog.io/artifactory/api/security/keypair/akeyless_cli_repo/public -o /tmp/akeyless-gpg.key
rpm --import /tmp/akeyless-gpg.key
rm -f /tmp/akeyless-gpg.key

cat > /etc/yum.repos.d/akeyless.repo <<'EOF'
[akeyless]
name=Akeyless CLI Repository
baseurl=https://akeyless.jfrog.io/artifactory/akeyless-cli-rpm
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://akeyless.jfrog.io/artifactory/api/security/keypair/akeyless_cli_repo/public
EOF

yum clean all
yum makecache
yum install -y akeyless
```
```shell dnf
dnf install -y curl gnupg2

curl -fsSL https://akeyless.jfrog.io/artifactory/api/security/keypair/akeyless_cli_repo/public -o /tmp/akeyless-gpg.key
rpm --import /tmp/akeyless-gpg.key
rm -f /tmp/akeyless-gpg.key

cat > /etc/yum.repos.d/akeyless.repo <<'EOF'
[akeyless]
name=Akeyless CLI Repository
baseurl=https://akeyless.jfrog.io/artifactory/akeyless-cli-rpm
enabled=1
gpgcheck=1
repo_gpgcheck=1
gpgkey=https://akeyless.jfrog.io/artifactory/api/security/keypair/akeyless_cli_repo/public
EOF

dnf clean all && dnf makecache && dnf install -y akeyless
```

To download the latest version of the CLI, ensure that the `https://akeyless-cli.s3.*` endpoint is trusted.

### Download from an Akeyless Gateway

If you have an Akeyless Gateway deployed, you can also download the CLI binary directly from it, instead of from the public S3 endpoint. The path varies depending on your OS:

```shell Linux
curl -o akeyless https://<gateway_url>:8000/api/v1/Akeyless_Artifacts/Linux/CLI/akeyless
chmod +x akeyless
./akeyless
```
```shell macOS Intel
curl -o akeyless https://<gateway_url>:8000/api/v1/Akeyless_Artifacts/MacOS/CLI/akeyless
chmod +x akeyless
./akeyless
```
```shell macOS Apple Silicon
curl -o akeyless https://<gateway_url>:8000/api/v1/Akeyless_Artifacts/MacOS/CLI/akeyless-arm
chmod +x akeyless
./akeyless
```
```powershell Windows
curl -o akeyless.exe https://<gateway_url>:8000/api/v1/Akeyless_Artifacts/Windows/CLI/akeyless.exe
.\akeyless.exe
```

Replace `<gateway_url>` with your Gateway's hostname or IP address. `8000` is the Gateway's default port.

<Callout icon="📘" theme="info">
  ### Note

  The Gateway doesn't serve a **Linux ARM64** binary. On Linux ARM64 hosts, download the CLI from the public S3 endpoint instead (the **Linux ARM** tab at the top of this section) or install it with a package manager.
</Callout>

## Configuration

Running the CLI for the first time prompts for basic setup.

```shell
AKEYLESS-CLI, first use detected
For more info please visit: https://docs.akeyless.io/docs/cli
```

At the `Would you like to configure a profile? (Y/n)` prompt, type `Y`. Type a name for the profile or press Enter to leave the name as `default`.

```shell
Would you like to configure a profile? (Y/n) Y
Profile Name: (Default: default)
```

Choose an [Authentication Method](https://docs.akeyless.io/docs/access-and-authentication-methods) from the list to configure the profile with. Press `Enter` to use the default [API Key](https://docs.akeyless.io/docs/auth-with-api-key) method. Set the relevant **Access ID** and **Access Key**:

```shell
Access ID: '<Access-ID>'
access-key '<Access-Key>'
'Profile default successfully configured'
```

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  During first-time setup, the CLI prompts for an Akeyless URL only when the configured Access ID is in legacy form, without an environment tag.
</Callout>

Continue with installing the Akeyless CLI, depending on your operating system.

### Linux and macOS

Once the authentication succeeds, follow the prompt to add the CLI executable to your `$PATH`:

```shell
Would you like to move 'akeyless' binary to: /home/username/.akeyless/bin/akeyless? (Y/n)
The cli was successfully moved to path: /home/username/.akeyless/bin/akeyless
Would you like to add '/home/username/.akeyless/bin' To user PATH environment variable? (Y/n)
Please run the following command to start using Akeyless CLI:
    'source ~/.bash_profile'
```

The CLI tries to locate the user profile file, such as `.bash_profile`, `.zprofile`, or `.profile`, and exports `USER_HOME_DIR/.akeyless/bin/` to the user `$PATH`.

Try running the `create-secret` command to test your installation:

```shell
akeyless create-secret --name MySecret1 --value MySecretPassword
```

### Windows

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  PowerShell ISE does not support interactive input mode. Use the PowerShell cmdlet to set up the Akeyless CLI.
</Callout>

Once the authentication succeeds, the following prompt appears:

```shell
Would you like to move 'akeyless.exe' binary to: C:\Users\username\.akeyless\bin\akeyless.exe? (Y/n)
#after user inputs 'Y'
The cli was successfully moved to path: C:\Users\username\.akeyless\bin\akeyless.exe
```

After the Akeyless CLI binary is moved to `USER_HOME_DIR/.akeyless/bin/akeyless`, another prompt appears:

```shell
Would you like to add 'C:\Users\username\.akeyless\bin' To user PATH environment variable? (Y/n)
#after user inputs 'Y'
Run the following command to start using Akeyless CLI:
set "PATH=%PATH%;C:\Users\username\.akeyless\bin" (Update PATH for current session)
setx PATH "%PATH%;C:\Users\username\.akeyless\bin" (Update PATH permanently)
```

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  The CLI updates the path environment variable for the **current user only**. This change takes effect after the user logs off and logs back on.
</Callout>

Copy and run the relevant command for your purpose, `permanent` or `current session`. After that, the CLI is ready to use.

Try running the `create-secret` command to test your installation:

```shell
akeyless create-secret --name MySecret1 --value MySecretPassword
```

### Non-Interactive Mode

To configure the CLI non-interactively, use the [configure command](https://docs.akeyless.io/docs/cli-reference#configure) with the relevant flags. This also works on a fresh install when no `~/.akeyless` directory exists.

For example, to configure a default profile with an API Key authentication method:

```shell
akeyless configure --access-id '<Access-ID>' --access-key '<Access-Key>'
```

To configure a named profile:

```shell
akeyless configure --profile my-profile --access-id '<Access-ID>' --access-key '<Access-Key>'
```

To route API calls through a [Gateway](https://docs.akeyless.io/docs/gateway-overview), add the `--gateway-url` flag:

```shell
akeyless configure --access-id '<Access-ID>' --access-key '<Access-Key>' --gateway-url 'https://<Gateway-URL>:8000/api/v1'
```

When working with non-interactive platforms without home folders access, simply set the following environment variable `AKEYLESS_CLI_NON_INTERACTIVE=true`

## Authentication

The CLI supports various types of [Authentication Methods](https://docs.akeyless.io/docs/access-and-authentication-methods):

1. [API Key](https://docs.akeyless.io/docs/auth-with-api-key) (`access_key`)
2. [AWS IAM](https://docs.akeyless.io/docs/auth-with-aws) (`aws_iam`)
3. [Azure Active Directory](https://docs.akeyless.io/docs/auth-with-azure) (`azure_ad`)
4. [SAML](https://docs.akeyless.io/docs/auth-with-saml) (`saml`)
5. Password (`email/password`)
6. [Certificate](https://docs.akeyless.io/docs/auth-with-certificate) (`certificate`)
7. [OIDC](https://docs.akeyless.io/docs/auth-with-oidc) (`oidc`)
8. [Kubernetes](https://docs.akeyless.io/docs/auth-with-kubernetes) (`k8s`)
9. [GCP](https://docs.akeyless.io/docs/auth-with-gcp) (`gcp`)
10. [OCI](https://docs.akeyless.io/docs/auth-with-oci) (`oci`)

For security reasons, if the correct credentials are not entered, the Akeyless CLI will not provide an error message immediately. Instead, an error message appears when attempting to run commands.

## CLI Profiles

For profile creation, default profile behavior, settings precedence, and profile-specific commands, see [CLI Profiles](https://docs.akeyless.io/docs/cli-profiles).

## Working With the Gateway

To route CLI API calls through a [Gateway](https://docs.akeyless.io/docs/gateway-overview) in a non-public, air-gapped, or network-isolated environment, set the `AKEYLESS_GATEWAY_URL` environment variable to the relevant Gateway API endpoint. For non-public Gateway API access, include `/api/v1` in the value:

```shell Linux
export AKEYLESS_GATEWAY_URL=https://Your_GW_URL:8000/api/v1
```
```shell Windows
set AKEYLESS_GATEWAY_URL=https://Your_GW_URL:8000/api/v1
```

For this scenario, the profile field `gateway_url` is not used for general CLI API calls.

If your Gateway uses a self-signed certificate that is not trusted by your machine, set the environment variable `AKEYLESS_TRUSTED_TLS_CERTIFICATE_FILE` with the location of your `PEM` file.

### Route all CLI traffic through the Gateway

Starting with CLI version `1.154.0`, you can make the Gateway the CLI's permanent route, so you don't have to set `AKEYLESS_GATEWAY_URL` in every session:

```shell
akeyless configure --access-id <Access-ID> --access-key <Access-Key> --gateway-url 'https://<Gateway-URL>:8000' --force-gateway-routing
```

* Use the Gateway Configuration Manager URL on port 8000.&#x20;
* The setting is saved in `~/.akeyless/settings` and applies to **all profiles**, not only the one being configured.
* If `AKEYLESS_GATEWAY_URL` is set, it takes precedence over this setting.

## Working With Zero-Knowledge Encryption

You can work with items that are protected by [Zero-Knowledge Encryption](https://docs.akeyless.io/docs/zero-knowledge) with the CLI without specifying the Gateway, as Akeyless will automatically detect it based on the **Customer Fragment ID**.

However, if the `AKEYLESS_GATEWAY_URL` environment variable is set, Akeyless will use the Gateway from that variable, and the automatic detection will not work.

## Troubleshooting

For access-denied issues, ensure the following:

- **Permissions**: Make sure the authentication method used to create the profile is associated with the proper role with the authority to perform the action you tried.
- **Profile configuration file**: Make sure the profile configuration file is valid and that all values are spelled correctly and match the chosen authentication method.

## Tutorial

Check out the tutorial video on [Installing and Configuring the CLI](https://tutorials.akeyless.io/docs/installing-and-configuring-akeyless-cli).