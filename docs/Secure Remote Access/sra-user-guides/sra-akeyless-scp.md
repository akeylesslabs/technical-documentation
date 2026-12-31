---
title: 'Akeyless File Transfer '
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
Use this page to transfer files securely through Akeyless Secure Remote Access (SRA), including both upload and download operations through the SRA bastion.

For interactive SSH, database access, and generic tunnel workflows, use [Akeyless Connect](https://docs.akeyless.io/docs/sra-akeyless-connect).

For current deployments, use `akeyless file upload` and `akeyless file download`, which are built into the Akeyless CLI.

These commands use SFTP as the transfer protocol, for improved reliability and transfer performance.

## CLI Path Selection

Use the command family that matches your access goal:

1. `akeyless connect` for interactive sessions and tunnel-oriented workflows.
2. `akeyless file upload` and `akeyless file download` for secure file transfer through SRA.

Effective access is controlled by SRA permissions, issuer policy, and target configuration.

## File Transfer

The `akeyless file` command enables secure file transfer to and from remote targets through the SRA bastion. It is built into the Akeyless CLI and supports both upload and download operations without requiring additional scripts.

These commands run on the client machine. The CLI reads connection settings from command flags or the CLI profile and requests short-lived access by way of the configured SSH certificate issuer. The SRA bastion then transfers the file to the target over SFTP.

Without `--name`, the CLI opens an SRA tunnel and runs SFTP through it if you pass `--tunnel`, if the remote path is not absolute, or if the bastion does not support relayed transfers. The target server must support SFTP.

SRA does not enforce a fixed file size limit for uploads or downloads. However, because transfers are routed through the Akeyless Gateway rather than directly to the target server, larger files may experience longer transfer times.

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  `akeyless file` currently supports only Unix-like operating systems. On Windows, use [Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/windows/wsl/) and run the command from your Linux shell.
</Callout>

### Prerequisites

- Akeyless [CLI](https://docs.akeyless.io/docs/cli) (latest version recommended; run `akeyless update` to upgrade).
- An [SSH certificate issuer](https://docs.akeyless.io/docs/sra-ssh-certificates).
- An [Akeyless Gateway](https://docs.akeyless.io/docs/gateway-overview) with Remote Access enabled.
- A local `ssh` client (for example, OpenSSH). Tunnel mode requires it.
- The SRA bastion host key in your `known_hosts` file. Connect to the bastion with `ssh` once and confirm the fingerprint.
- OpenSSH v7.3 or higher on target servers.
- An [SRA access rule](https://docs.akeyless.io/docs/sra-rbac-model) with the required file capability:
  - **Upload**: `upload_files`.
  - **Download**: `download_files`.
- To use `--name`, CLI v1.156.0 or later and SRA bastion v3.7.0 or later.

### Permission Model

The item on which the `upload_files` or `download_files` capability is checked depends on how you run the command:

- With `-n, --name`, the capability is checked on the destination SSH item. The bastion performs the transfer itself.
- Without `--name`, the capability is checked on the [SSH certificate issuer](https://docs.akeyless.io/docs/sra-ssh-certificates) item.

For relayed transfers, the SRA bastion enforces the capability. The same two capabilities also control file transfer in browser-based RDP and SSH sessions.

### Usage

Upload a local file to a remote target:

```shell
akeyless file upload \
  --target <user@ssh-server[:port]> \
  --name </path/to/ssh-item> \
  --source-path </local/path/to/file> \
  --destination-path </remote/path/to/file> \
  --gateway-url <gateway-url> \
  --cert-issuer-name </path/to/cert-issuer>
```

Download a remote file to a local destination:

```shell
akeyless file download \
  --target <user@ssh-server[:port]> \
  --name </path/to/ssh-item> \
  --source-path </remote/path/to/file> \
  --destination-path </local/path/to/file> \
  --gateway-url <gateway-url> \
  --cert-issuer-name </path/to/cert-issuer>
```

The destination SSH item can be an SSH certificate issuer, or an SSH static or rotated secret. Dynamic secrets are not supported for file transfer. The `--name` flag cannot be combined with `--tunnel`.

When you use `--name`, the remote path must be absolute, for example `/home/<user>/file.txt`. An upload to an existing file overwrites it. The target accepts the `user@host[:port]` format only; IPv6 addresses are not supported.

If the destination requires a justification, add `--justification "<reason>"`.

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  `akeyless file upload` and `akeyless file download` are also available as the aliases `akeyless file-upload` and `akeyless file-download`.
</Callout>

### Options

```shell
akeyless file upload -h
Uploads a local file to a remote target through SRA

Options:

  -t, --target             Target resource, example format user@ssh-server[:port]  (required)
  -u, --gateway-url        The Gateway URL (configuration management) address, e.g. http://localhost:8000.
  -c, --cert-issuer-name   Akeyless Certificate Issuer Name. If not specified, the value is taken from the CLI profile.
  -v, --via-sra            SRA host, which the connection will go through. e.g.: sra-host:port.
      --source-path        Source file path  (required)
      --destination-path   Destination file path  (required)
  -n, --name               Path to the destination SSH item. The bastion performs the transfer itself, so the user needs the Upload Files or Download Files rule on this item.
  -J, --justification      User connection justification, for a destination that requires one
  -T, --tunnel             Optional SSH tunnel override (IPv4 only). e.g. -T='-L 26879:host:22'.
      --debug              Print debug output
  -h, --help               display help information
```

```shell
akeyless file download -h
Downloads a file from a remote target through SRA

Options:

  -t, --target             Target resource, example format user@ssh-server[:port]  (required)
  -u, --gateway-url        The Gateway URL (configuration management) address, e.g. http://localhost:8000.
  -c, --cert-issuer-name   Akeyless Certificate Issuer Name. If not specified, the value is taken from the CLI profile.
  -v, --via-sra            SRA host, which the connection will go through. e.g.: sra-host:port.
      --source-path        Source file path  (required)
      --destination-path   Destination file path  (required)
  -n, --name               Path to the destination SSH item. The bastion performs the transfer itself, so the user needs the Upload Files or Download Files rule on this item.
  -J, --justification      User connection justification, for a destination that requires one
  -T, --tunnel             Optional SSH tunnel override (IPv4 only). e.g. -T='-L 26879:host:22'.
      --debug              Print debug output
  -h, --help               display help information
```

## Legacy Script

`akeyless-scp` was a standalone script used before the CLI-based commands above. Its installer has been removed from the Akeyless download center, so it can no longer be installed; existing installations may continue to run. See [Akeyless SCP Script (Legacy)](https://docs.akeyless.io/docs/akeyless-scp-script) for reference.
