---
title: Universal Identity
excerpt: Universal Identity (UID)
deprecated: false
hidden: false
metadata:
  title: Universal Identity
  description: ''
  robots: index
slug: auth-with-universal-identity
---
## Introduction

The Akeyless Universal Identity (UID) authentication method enables you to identify your machines without the need for an initial secret. This authentication method solves the **secret zero** problem by providing an inherited identity derived from the parent system together with a temporary token for continuous authentication.

The following diagram describes the flow of credentials when using UID tokens, demonstrating the elimination of the secret zero problem:

![The flow of credentials when using UID tokens with Akeyless.](https://files.readme.io/e362078-image_1.png)

While the process has an initiation phase where the Admin creates the original authentication method, the secret zero problem is avoided by repeatedly rotating the UID, to the point where the original credentials are unusable, and constant rotation protects any vulnerability.

## Create a Universal Identity Authentication Method with the CLI

Let's create a new Universal Identity authentication method using the Akeyless CLI. (You can also do this from the [Akeyless Console](https://docs.akeyless.io/docs/auth-with-universal-identity#create-a-universal-identity-authentication-method-in-the-console).)

To create a new Universal Identity authentication method with the CLI, run the following command:

```shell
akeyless auth-method create universal-identity \
--name <UID Name>
```

Where:

- **name:** A unique name for the authentication method. The name can include the path to the virtual folder where you want to create the new authentication method, using slash `/` separators. If the folder does not exist, it will be created together with the authentication method.

- **ttl:** (Optional) The root token time-to-live in minutes. The TTL is renewed with every rotation. The default value is 60 minutes.

You can find the complete list of additional parameters for this command in the [CLI Reference - Authentication](https://docs.akeyless.io/docs/cli-reference-universal-identity#create) section.

### Generate a Token

The UID authentication functions by way of tokens that can be used to access the assigned permissions. To generate a new token, use the following command:

```shell
akeyless uid-generate-token --auth-method-name <UID Name>
```

### Using Universal Identity Tokens

To use a Universal Identity token, it must be associated with a Role.

To use it with the Akeyless CLI, add it to your Akeyless commands in one of the following ways:

{/* secret-stdout-scan:ok */}

```shell
akeyless list-items --uid-token u-XXXXXXXX
akeyless get-secret-value -n MyFirstSecret --uid-token u-XXXXXXXX
```

```shell
curl https://<Gateway-URL>:8080 -d "cmd=get-secret-value&name=MyFirstSecret&&uid-token=u-XXXXX"
curl https://<Gateway-URL>:8080 -d "cmd=list-items&&uid-token=u-XXXXX"
```

### Revoke a Token

To disable the permissions of a certain token, use the following command:

```shell
akeyless uid-revoke-token --revoke-token <u-XXXX> --revoke-type revokeSelf --auth-method-name <UID Name>
```

You can find the complete list of additional parameters for this command in the [CLI Reference - Authentication](https://docs.akeyless.io/docs/cli-reference-universal-identity#uid-revoke-token) section.

### Rotate a Token

Like with secrets and encryption keys, tokens can also be rotated. Once the token has been rotated its TTL will reset, but other than that the new version of the token retains all assigned functions and permissions.

To rotate a token use the following command:

```shell
akeyless uid-rotate-token --uid-token u-XXXXXXXX
```
```shell
curl https://<Gateway-URL>:8080 -d "cmd=uid-rotate-token&&uid-token=u-XXXXX"
```

#### Rotation Flow

Frequent token rotation is a best practice. To automate UID token rotation, use the built-in `uid-auto-rotate` command set.

The command set includes:

- `init`: Installs and initializes automatic rotation.
- `rotate`: Runs a manual rotation immediately.
- `status`: Shows the current auto-rotation status.
- `uninstall`: Removes the auto-rotation setup.

Example:

```shell
akeyless uid-auto-rotate init --uid-token u-XXXXXXXX
```

For command details and available flags, see [CLI Reference - Universal Identity: uid-auto-rotate](https://docs.akeyless.io/docs/cli-reference-universal-identity#uid-auto-rotate).

#### Troubleshooting Auto-Rotation

Run `akeyless uid-auto-rotate status` to see the token file in use and whether a rotation schedule is installed (`[active]` / `[inactive]`).

Scheduled rotations run in the background, so their errors are written to a log file next to the token file: `<token-file-path>.log` (by default `~/.akeyless/uid_rotator/uid-token.log`, or `%PROGRAMDATA%\akeyless\uid_rotator\uid-token.log` on Windows). Monitor this file for `level=WARN` and `level=ERROR` entries.

Common causes of failure:

- **Authentication error (not retrying)**: the UID token expired, was revoked, or rotation is denied for it. Make sure the rotation interval is shorter than the token TTL, then re-run `init` with a valid token.
- **Rotation failed after 2 retries**: the Gateway set with `--gateway-api-url` (or `AKEYLESS_GATEWAY_URL`) is unreachable. If neither is set, Akeyless SaaS is unreachable.
- **Token file not found, empty, or not writable**: check the path given with `--token-file-path` (or the default location) and its file permissions.
- **Scheduler is not available** (on `init`): the selected `--scheduling-mode` (`cron`, `systemd`, or `windows-task`) isn't installed or running. `--cron-mode system` requires root.
- **Invalid rotation interval**: `--rotation-interval` must be `1`, `15`, `60`, `240`, or `1440`.
- **Legacy entry detected**: run `akeyless uid-auto-rotate uninstall`, then re-run `init`.

If custom automation is required, use `uid-rotate-token` in your own script.

If you wish to write your own script, here are some useful parts you might want to include:

To read a token from a file or to write a token to a file:

```shell
echo u-XXXXXXXX > /tmp/token
akeyless uid-rotate-token -i /tmp/token -o /tmp/token
```

To rotate a token with backward compatibility:

```shell
akeyless rotate-token --token u-XXXXXXXX
```
```shell
curl https://<Gateway-URL>:8080 -d "cmd=rotate-token&&token=u-XXXXX"
```

### Create a Child Token

Child tokens are not mandatory. They are optional and meant for users who want to use the token with a tree structure to control and monitor multiple services.

When using the following command:

```shell
akeyless uid-create-child-token --uid-token u-XXXXXXXX
```

You will get the following result with the child token:

```shell
"Child Token: u-XXXXXXXX2"
```

You can find the complete list of additional parameters for this command in the [CLI Reference - Authentication](https://docs.akeyless.io/docs/cli-reference-universal-identity#uid-create-child-token) section.

### Get the Token Tree

If you use child tokens and want to see the structure of your token tree, use the following command:

```shell
akeyless uid-list-children --uid-token u-XXXXXXXX
```
```shell Result
akeyless uid-list-children --uid-token u-XXXXXXXX
Universal Identity Details:
 {
  "number_of_tokens": 2,
  "max_depth": 1,
  "root": {
    "id": "ywzsub3u4tbu",
    "comment": "root token",
    "ttl": 1000,
    "last_rotate": "2020-10-13 13:36:47 UTC",
    "expired_date": "2020-10-14 06:16:47 UTC",
    "children": {
      "ywzsub3u4tbunVCo": {
        "depth": 1,
        "id": "ywzsub3u4tbunVCo",
        "ttl": 1000,
        "last_rotate": "2020-10-13 13:41:00 UTC",
        "expired_date": "2020-10-14 06:21:00 UTC"
      }
    }
  }
}
```

## Create a Universal Identity Authentication Method in the Console

1. Log in to the Akeyless Console and go to **Users & Auth Methods** > **⊕ New** > **Akeyless (Universal Identity)**.

2. Define a **Name** for the authentication method, and specify the **Location** as a path to the virtual folder where you want to create the new authentication method, using slash `/` separators. If the folder does not exist, it will be created together with the authentication method.

3. Define the remaining parameters as follows:

   - **Expiration Date:** Select the access expiration date. This parameter is optional. Leave it empty for access to continue without an expiration date.

   - **Allowed Client IPs:** Enter a comma-separated list of CIDR blocks from which the client can issue calls to the proxy. By "client," we mean cURL, SDK, and so on. This parameter is optional. Leave it empty for unrestricted access.

   - **Allowed Trusted Gateway IPs:** Enter a comma-separated list of CIDR blocks. When specified, the Gateway with the IP from this range will be trusted to forward original client IPs (so they will be visible in the logs).
     If empty, the Gateway's IP will be used in the logs.

   - **Audit Log Sub Claims:** Enter a comma-separated list of sub-claims keys to be included in the Audit Logs.

   - **Allowed Client Type:** Select the allowed client type that will be authorized to use this authentication method. For example, `CLI`, `Web UI`, `SDK`.

   - Check **Deny Rotate** if you want to forbid token rotation.

   - Check **Deny Inheritance** if you want to forbid creating child tokens.

   - **TTL (minutes):** Specify token TTL.

   - **Tree Length:** Set the number of child tokens that can be created.

   - **Limit Child TTL:** Set the limitation for the child tokens max TTL.

   - **Notify when remaining Token TTL reaches:&#x20;**&#x53;et a notification that triggers when a token’s remaining lifetime reaches a defined percentage threshold. Supported only for tokens with a TTL of `10` minutes or longer, and with thresholds of `50%` or higher.

4. Click **Finish**.

### Generate a Token

To generate a token in the Console:

1. Open the corresponding authentication method.
2. Go to **UID Tree** tab and then click **Generate**.

<Callout icon="⚠️" theme="warn">
  ### **Warning:**

  If a UID token already exists, generating a new UID token resets the existing token.
</Callout>

### Revoke a Token

To revoke a token in the Console:

1. Open the corresponding authentication method.
2. Go to **UID Tree** tab.
3. Right-click the node and click **Revoke token**.
4. Select **Revoke self** if you want to revoke the selected node only, or select **Revoke self and children** if you want to revoke the selected node and its child nodes.
5. Click **Save**.

### Create a Child Token

To create a child token in the Console:

1. Open the corresponding authentication method.

2. Go to **UID Tree** tab.

3. Right-click the root node and click **Create child token**.

4. Define the parameters as follows:

   - Check **Deny Rotate** if you want to forbid child token rotation.

   - Check **Deny Inheritance** if you want to forbid creating child tokens.

   - **Child TTL (minutes):** Specify child token TTL.

5. Click **Save**.

### Get the Token Tree

To get the token tree in the Console:

1. Open the corresponding authentication method.
2. Go to **UID Tree** tab.

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  When your Token Tree becomes complex, you can use your mouse to **zoom in** to see a specific token better, or **zoom out** to see the whole Token Tree.
</Callout>

## Best Practices

A UID token is initially used to authenticate a client with Akeyless. The UID token includes essential authentication information, ensuring that the client's identity has been verified.

Once authenticated, the best practice is to exchange the UID token for a **t-token** (temporary token). The **t-token** is a short-lived token used for subsequent API requests. Using it for subsequent requests minimizes repeated authentication processes and reduces the opportunity for potential misuse.