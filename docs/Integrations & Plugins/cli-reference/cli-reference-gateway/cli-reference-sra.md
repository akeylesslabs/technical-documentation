---
title: CLI Reference - Gateway Secure Remote Access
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
This page lists Secure Remote Access (SRA) commands for gateway configuration and SRA file transfer flows.

<CLIGeneralFlags />

## Command Families

SRA CLI commands in this page are grouped into four families:

* [**Gateway configuration**](#gateway-configuration-family) commands under `gateway update` (also available as alias commands)
* [**File transfer**](#file-transfer-commands) commands under `file` for upload and download through SRA
* [**Gateway get**](#gateway-sra-get-command) commands for retrieving current SRA gateway configuration
* [**Session and bastion inventory**](#session-and-bastion-inventory-commands) commands for operational visibility

### Gateway Configuration Family

Gateway SRA configuration commands are available under the `gateway update` command group and by alias commands.

Example:

```shell Command group
akeyless gateway update remote-access
```
```shell Alias
akeyless gateway-update-remote-access
```

To open SRA sessions from the CLI, use `akeyless connect`. See [Akeyless Connect](https://docs.akeyless.io/docs/sra-akeyless-connect) and [CLI Reference - Connect](https://docs.akeyless.io/docs/cli-reference-connect).

## Core SRA Commands

### `gateway update remote-access`

Configures global SRA behavior for the gateway: which bastion redirect URLs and SSH tunnel URLs are allowed, the default session time-to-live, SSH certificate signing settings (legacy algorithm and key exchange algorithms), the RDP/SSH username sub-claim mapping used for externally provided usernames, keyboard layout for web sessions, whether the session recording indicator is shown to users, SSH session recording content (capture output, capture keystrokes, mask secrets, mask patterns), SSH port and agent forwarding, and access ID allow and block lists for Remote Access sessions. See [SSH Session Recording Settings](https://docs.akeyless.io/docs/sra-ssh-session-recording-settings) for the recording-related flags.
Accepted alias: `gateway-update-remote-access`.

```shell
akeyless gateway update remote-access
```

#### Key flags

`--allowed-urls[=use-existing]`: Comma-separated list of allowed bastion redirect URLs

`--allowed-ssh-url[=use-existing]`: Allowed SSH tunnel URL

`--default-session-ttl-minutes[=use-existing]`: Default session time to live in minutes

`--legacy-ssh-algorithm`: Use legacy SSH signing algorithm (`true` or `false`)

`--rdp-target-configuration[=use-existing]`: RDP username sub-claim mapping

`--ssh-target-configuration[=use-existing]`: SSH username sub-claim mapping

`--kexalgs[=use-existing]`: SSH key exchange algorithm configuration

`--hide-session-recording`: Show or hide session recording indication (`true` or `false`)

`--keyboard-layout[=use-existing]`: Keyboard layout for web bastion sessions

`--capture-output[=true]`: Record the target's output. When `false`, only commands are recorded.

`--capture-keystrokes[=false]`: Also record every key as typed, including keys at hidden prompts (passwords); setting this to `true` prints a keystroke-capture warning

`--mask-secrets[=true]`: Replace known secret formats with `[masked]`

`--mask-patterns[=use-existing]`: Extra RE2 regular expression to mask, one per flag (repeat the flag to add more than one); `--mask-patterns=''` clears all custom patterns

`--allow-port-forwarding[=false]`: Allow SSH port forwarding through the bastion

`--allow-agent-forwarding[=false]`: Allow SSH agent forwarding through the bastion

`--allowed-access-ids[=use-existing]`: Access IDs allowed to open Remote Access sessions (repeat the flag to list several; empty clears the list)

`--blocked-access-ids[=use-existing]`: Access IDs refused for Remote Access sessions (repeat the flag to list several; empty clears the list)

`-u, --gateway-url[=http://localhost:8000]`: Gateway URL (Configuration Management port)

#### Example

```shell
akeyless gateway update remote-access \
  --allowed-urls https://bastion.example.com \
  --default-session-ttl-minutes 60 \
  --gateway-url https://my-gw.example.com:8000
```

> ℹ️ **Note:** The `--allowed-urls` value replaces the existing list. Include every URL that you want to keep.

### `gateway update remote-access-rdp-recording`

Configures video recording of RDP sessions on this gateway. Controls whether recording is enabled, the storage backend (local gateway storage, AWS S3, or Azure Blob Storage), recording quality, optional compression, and optional encryption of uploaded recordings.
Accepted alias: `gateway-update-remote-access-rdp-recording`.

```shell
akeyless gateway update remote-access-rdp-recording
```

#### Key flags

`--rdp-session-recording`: Required. Enable or disable RDP recording (`true` or `false`)

`--rdp-session-storage`: Required when recording is enabled. Supported values: `local`, `aws`, `azure`

`--rdp-session-recording-quality[=medium]`: Recording quality (`low`, `medium`, `high`)

`--rdp-session-recording-compress`: Compress recordings before upload

`--rdp-session-recording-encryption-key`: Encryption key item name for uploaded recordings

`--aws-storage-region`: AWS region where the S3 bucket is located

`--aws-storage-bucket-name`: S3 bucket name

`--aws-storage-bucket-prefix`: Folder path inside the S3 bucket

`--aws-storage-access-key-id`: AWS access key ID (explicit credentials)

`--aws-storage-secret-access-key`: AWS secret access key (explicit credentials)

`--azure-storage-account-name`: Azure Storage account name

`--azure-storage-container-name`: Azure Storage container name

`--azure-storage-client-id`: Azure client ID (explicit credentials)

`--azure-storage-client-secret`: Azure client secret (explicit credentials)

`--azure-storage-tenant-id`: Azure tenant ID (explicit credentials)

`-u, --gateway-url[=http://localhost:8000]`: Gateway URL (Configuration Management port)

#### Example

```shell
akeyless gateway update remote-access-rdp-recording \
  --rdp-session-recording true \
  --rdp-session-storage aws \
  --aws-storage-region us-east-1 \
  --aws-storage-bucket-name <your-s3-bucket-name> \
  --gateway-url https://my-gw.example.com:8000
```

### `gateway update remote-access-desktop-app`

Configures the Akeyless Desktop App's connection settings for this gateway. Sets the default SSH certificate issuer used when the desktop app initiates sessions, the secure web access URL users are directed to, and the secure web proxy URL.
Accepted alias: `gateway-update-remote-access-desktop-app`.

```shell
akeyless gateway update remote-access-desktop-app
```

#### Key flags

`--desktop-app-ssh-cert-issuer`: Default SSH certificate issuer name (resolved to issuer ID)

`--desktop-app-secure-web-access-url`: Secure web access URL for desktop application

`--desktop-app-secure-web-proxy`: Secure web proxy URL for desktop application

`-u, --gateway-url[=http://localhost:8000]`: Gateway URL (Configuration Management port)

#### Example

```shell
akeyless gateway update remote-access-desktop-app \
  --desktop-app-ssh-cert-issuer </path/to/ssh-cert-issuer> \
  --desktop-app-secure-web-access-url <secure-web-access-url> \
  --desktop-app-secure-web-proxy <secure-web-proxy-url> \
  --gateway-url https://my-gw.example.com:8000
```

> ⚠️ **Warning:** Each update replaces all desktop application settings. A setting that you omit is cleared. Run `akeyless gateway get remote-access` to view the current values, and pass every value that you want to keep. The certificate issuer is shown as an ID, so pass its name.

### `gateway update remote-access-session-forwarding <provider>`

Configures forwarding of SRA session logs to an external logging system. Session logs capture CLI input and output from SSH and database sessions. Each provider variant targets a specific logging backend. Settings include connection credentials for the target system, the log format, and a pull interval. Changes apply per-gateway and per-provider.
Accepted alias: `gateway-update-remote-access-session-forwarding-<provider>`.

```shell
akeyless gateway update remote-access-session-forwarding <provider>
```

#### Common flags (all providers)

`--enable[=true]`: Enable or disable forwarding

`--output-format[=text]`: Log format (`text` or `json`)

`--pull-interval[=10]`: Pull interval in seconds

`-u, --gateway-url[=http://localhost:8000]`: Gateway URL (Configuration Management port)

#### Example

```shell
akeyless gateway update remote-access-session-forwarding splunk \
  --splunk-url https://splunk.example.com:8088 \
  --splunk-token <your-splunk-hec-token> \
  --index main \
  --gateway-url https://my-gw.example.com:8000
```

##### `aws-s3`

`--bucket-name`: Required. Target S3 bucket name

`--auth-type`: Required. AWS auth type (`access_key`, `cloud_id`, `assume_role`)

`--region`: AWS region

`--log-folder[=use-existing]`: Destination folder in the S3 bucket

`--access-id`: Required when `--auth-type access_key`

`--access-key`: Required when `--auth-type access_key`

`--role-arn`: Required when `--auth-type assume_role`

##### `azure-analytics`

`--workspace-id`: Required. Azure workspace ID

`--workspace-key`: Required. Azure workspace key

`--enable-batch[=true]`: Enable or disable batch forwarding

##### `datadog`

`--host`: Required. Datadog host

`--api-key`: Required. Datadog API key

`--log-source[=use-existing]`: Datadog source field

`--log-tags[=use-existing]`: Comma-separated tags (`key:value`)

`--log-service[=use-existing]`: Datadog service field

##### `elasticsearch`

`--index`: Required. Elasticsearch index

`--server-type`: Required. Server type (`nodes` or `cloud`)

`--auth-type`: Required. Auth type (`api_key` or `password`)

`--nodes`: Required when `--server-type nodes`

`--cloud-id`: Required when `--server-type cloud`

`--api-key`: Required when `--auth-type api_key`

`--user-name`: Required when `--auth-type password`

`--password`: Required when `--auth-type password`

`--enable-tls`: Enable or disable TLS

`--certificate-file`: Path to a PEM certificate file

`--tls-certificate[=use-existing]`: Base64 PEM certificate value

##### `google-chronicle`

`--customer-id`: Required. Google Chronicle customer ID

`--region`: Required. Region (`eu_multi_region`, `london`, `us_multi_region`, `singapore`, `tel_aviv`)

`--log-type`: Required. Chronicle log type

`--gcp-key-file-path`: Path to a GCP service-account private key file (alternative to `--gcp-key`)

`--gcp-key`: Required. Base64-encoded GCP service-account private key text (or supply via `--gcp-key-file-path`)

##### `logstash`

`--dns`: Required. Logstash DNS or host endpoint

`--protocol`: Required. Protocol (`tcp` or `udp`)

`--enable-tls`: Enable or disable TLS

`--certificate-file`: Path to a PEM certificate file

`--tls-certificate[=use-existing]`: Base64 PEM certificate value

##### `logz-io`

`--logz-io-token`: Required. Logz.io token

`--protocol`: Required. Protocol (`tcp` or `https`)

##### `splunk`

`--splunk-url`: Required. Splunk server URL

`--splunk-token`: Required. Splunk token

`--index`: Required. Splunk index

`--source[=use-existing]`: Splunk source

`--source-type[=use-existing]`: Splunk source type

`--enable-batch[=true]`: Enable or disable batch forwarding

`--enable-tls`: Enable or disable TLS

`--certificate-file`: Path to a PEM certificate file

`--tls-certificate[=use-existing]`: Base64 PEM certificate value

##### `stdout`

The `stdout` provider writes session logs directly to the gateway process standard output. It requires no provider-specific connection or credential flags; only the common flags (`--enable`, `--output-format`, `--pull-interval`, `--gateway-url`) apply.

##### `sumologic`

`--endpoint`: Required. Sumo Logic endpoint URL

`--sumologic-tags[=use-existing]`: Comma-separated Sumo Logic tags

`--host[=use-existing]`: Sumo Logic host

##### `syslog`

`--host`: Syslog host

`--network[=tcp]`: Network (`tcp` or `udp`)

`--formatter[=text]`: Formatter (`text` or `cef`)

`--target-tag[=use-existing]`: Syslog target tag

`--enable-tls`: Enable or disable TLS (TCP only)

`--certificate-file`: Path to a PEM certificate file

`--tls-certificate[=use-existing]`: Base64 PEM certificate value

## Gateway SRA Get Command

### `gateway get remote-access`

Returns the current SRA configuration for the gateway as a JSON object with four sub-objects: `global` (allowed URLs, session TTL, keyboard layout, legacy SSH settings, and the `allowed_access_ids`/`blocked_access_ids` lists), `ssh_bastion` (SSH-specific settings, including `capture_output`, `capture_keystrokes`, `mask_secrets`, `mask_patterns`, `allow_port_forwarding`, and `allow_agent_forwarding`; see [SSH Session Recording Settings](https://docs.akeyless.io/docs/sra-ssh-session-recording-settings)), `web_bastion` (web access and RDP recording settings), and `desktop_app` (desktop application settings).
Accepted alias: `gateway-get-remote-access`.

```shell
akeyless gateway get remote-access
```

#### Key flags

`-u, --gateway-url[=http://localhost:8000]`: Gateway URL (Configuration Management port)

#### Example

```shell
akeyless gateway get remote-access --gateway-url https://my-gw.example.com:8000
```

## Session and Bastion Inventory Commands

The following commands are top-level CLI commands and are not under `gateway update`.

### `list-sra-sessions`

Lists the SRA connection sessions that the caller is allowed to see. Visibility depends on your permissions, for example an `sra-reports-rule` role rule or [SRA access rules](https://docs.akeyless.io/docs/sra-rbac-model) on an item. Returns session metadata including resource type, connection status, and session identifiers. Useful for auditing active or recent connections. Results can be filtered by connection status and resource type.

#### Usage

```shell
akeyless list-sra-sessions
```

#### Key flags

`--status-type`: Session status types. If omitted, defaults to active statuses only (`connecting`, `connected`). Options: `connecting`, `connected`, `failed`, `completed`, `terminated`. Sessions ended by revocation have the status `revoked`

`--resource-type`: Connection type filter. Options: `aws`, `eks`, `gke`, `k8s`, `mongodb`, `mssql`, `mysql`, `postgres`, `rdp`, `ssh`

`--pagination-token`: Token for the next page. Pass the `next_page` value from the previous response. Each response contains up to 1,000 sessions

#### Example

```shell
akeyless list-sra-sessions --status-type connected --resource-type ssh
```

#### Behavior notes

Without `--status-type`, only active sessions are returned. To review ended sessions, request each ended status that you need. For example, `completed` does not include failed or terminated sessions.

This command does not appear in `akeyless --help` output; invoke it directly by name.

### `list-sra-bastions`

Lists gateway clusters registered to serve SRA connections (bastions), including their allowed URL configuration. The output has one entry per cluster and does not list individual instances or their versions.

#### Usage

```shell
akeyless list-sra-bastions
```

#### Key flags

`--allowed-urls-only[=false]`: Show only bastion allowed URL configuration

#### Example

```shell
akeyless list-sra-bastions --allowed-urls-only true
```

#### Behavior notes

`--allowed-urls-only` defaults to `false`.

### `list-sra-access-requests`

Lists the SRA access requests raised by the Access ID of the current CLI profile. This command is available from CLI v1.159.0.

```shell
akeyless list-sra-access-requests
```

## Related API Reference

For HTTP endpoint details that map to these commands, see:

* [Get Gateway Remote Access](https://docs.akeyless.io/reference/gatewaygetremoteaccess)
* [Update Gateway Remote Access](https://docs.akeyless.io/reference/gatewayupdateremoteaccess)
* [Update Gateway Remote Access RDP Recordings](https://docs.akeyless.io/reference/gatewayupdateremoteaccessrdprecordings)
* [Update Gateway Remote Access Desktop App](https://docs.akeyless.io/reference/gatewayupdateremoteaccessdesktopapp)
* [List SRA Sessions](https://docs.akeyless.io/reference/listsrasessions)
* [List SRA Bastions](https://docs.akeyless.io/reference/listsrabastions)
* For `gateway-update-remote-access-session-forwarding-<provider>` REST endpoints, see the [Akeyless API Reference](https://docs.akeyless.io/reference) and search for `gateway-update-remote-access-session-forwarding`.

## File Transfer Commands

The Akeyless CLI supports SRA file transfer with `file upload` and `file download` when using version 1.146 or later. The `--name` flag requires version 1.156.0 or later.

These commands run on the client machine. The CLI reads connection settings from command flags or the CLI profile and requests short-lived access by way of the configured SSH certificate issuer. The SRA bastion then transfers the file to the target over SFTP.

Without `--name`, the CLI opens an SRA tunnel and runs SFTP through it if you pass `--tunnel`, if the remote path is not absolute, or if the bastion does not support relayed transfers. The target server must support SFTP.

For prerequisites and the permission model, see [Akeyless File Transfer](https://docs.akeyless.io/docs/sra-akeyless-scp).

```shell Command group
akeyless file upload
```
```shell Alias
akeyless file-upload
```

### `file upload`

Uploads a local file to a remote target through SRA.

```shell
akeyless file upload \
  --target <user@remote-server[:port]> \
  --name </path/to/ssh-item> \
  --source-path </full/local/path/file> \
  --destination-path </remote/path/file> \
  --cert-issuer-name </path/to/cert-issuer> \
  --gateway-url <gateway-url>
```

#### Key flags

`-t, --target`: Required. Target resource in the format `user@ssh-server[:port]`

`--source-path`: Required. Local source file path

`--destination-path`: Required. Remote destination file path

`-n, --name`: Path to the destination SSH item. The bastion performs the transfer itself, and the `upload_files` capability is checked on this item. Cannot be combined with `--tunnel`

`-J, --justification`: Justification, for a destination that requires one

`-T, --tunnel`: Optional. SSH tunnel override (IPv4 only), for example `-L 26879:<remote-host>:22`

`-c, --cert-issuer-name`: Certificate issuer name. If omitted, the CLI profile value is used

`-v, --via-sra`: SRA bastion host and port. If omitted, the CLI profile value is used

`-u, --gateway-url`: Gateway configuration-management URL

`--debug`: Print debug output

> ℹ️ **RBAC capability:** `upload_files` (rule type `sra-rule`)
> ℹ️ **Alias:** `akeyless file-upload`

### `file download`

Downloads a remote file to the local machine through SRA.

```shell
akeyless file download \
  --target <user@remote-server[:port]> \
  --name </path/to/ssh-item> \
  --source-path </remote/path/file> \
  --destination-path </full/local/path/file> \
  --cert-issuer-name </path/to/cert-issuer> \
  --gateway-url <gateway-url>
```

#### Key flags

`-t, --target`: Required. Target resource in the format `user@ssh-server[:port]`

`--source-path`: Required. Remote source file path

`--destination-path`: Required. Local destination file path

`-n, --name`: Path to the destination SSH item. The bastion performs the transfer itself, and the `download_files` capability is checked on this item. Cannot be combined with `--tunnel`

`-J, --justification`: Justification, for a destination that requires one

`-T, --tunnel`: Optional. SSH tunnel override (IPv4 only), for example `-L 26879:<remote-host>:22`

`-c, --cert-issuer-name`: Certificate issuer name. If omitted, the CLI profile value is used

`-v, --via-sra`: SRA bastion host and port. If omitted, the CLI profile value is used

`-u, --gateway-url`: Gateway configuration-management URL

`--debug`: Print debug output

> ℹ️ **RBAC capability:** `download_files` (rule type `sra-rule`)
> ℹ️ **Alias:** `akeyless file-download`
