---
title: CLI Commands and Flags
slug: sra-cli-commands-and-flags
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
Use this page as a quick index of the SRA-related CLI command families. This page is intentionally concise and links to the full command reference.

For complete syntax and flag behavior, use the Gateway CLI reference area and the SRA command page:

* [CLI Reference - Gateway](https://docs.akeyless.io/docs/cli-reference-gateway)
* [CLI Reference - Gateway Secure Remote Access](https://docs.akeyless.io/docs/cli-reference-sra)

## Command Families

* `gateway-update-remote-access`: Configure core SRA bastion behavior, such as allowed URLs, session TTL, username claim mapping, SSH key exchange settings, and SSH session recording content (output, keystrokes, and masking).
* `gateway-update-remote-access-rdp-recording`: Configure RDP session recording storage, quality, compression, and encryption.
* `gateway-update-remote-access-desktop-app`: Configure Secure Remote Access Desktop Application defaults and control-path settings.
* `gateway-update-remote-access-session-forwarding-*`: Configure session log forwarding providers.
* `gateway-get-remote-access`: View the current SRA configuration of a Gateway.
* `list-sra-sessions`: List SRA sessions. By default, only active sessions are returned. Your permissions determine which sessions you can see.
* `list-sra-bastions`: List bastion clusters for operational inventory and health-oriented review.
* `list-sra-access-requests`: List the SRA access requests raised by your Access ID (CLI v1.159.0 or later).
* `connect`: Open SRA sessions and tunnels. See [Akeyless Connect](https://docs.akeyless.io/docs/sra-akeyless-connect).
* `file upload` and `file download`: Transfer files through SRA. See [Akeyless File Transfer](https://docs.akeyless.io/docs/sra-akeyless-scp).

## Notes

* Include closed session states (`failed`, `completed`, `terminated`) by applying `list-sra-sessions` filters when needed. Sessions ended by revocation have the status `revoked`.
* `list-sra-sessions` returns up to 1,000 sessions per response. Use `--pagination-token` to get the next page.
* When reviewing bastion URL hardening configuration, run `list-sra-bastions --allowed-urls-only true`.
* The CLI reference page is the source of truth for accepted aliases and parameter names.
