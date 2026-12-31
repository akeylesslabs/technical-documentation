---
title: SSH Session Recording Settings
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
SSH Session Recording Settings control what the SSH bastion writes to the session logs it forwards: whether the target's output is captured, whether every keystroke is recorded, whether known secret formats are masked, and any custom masking patterns.

These four settings are part of the Gateway's Remote Access configuration, so a value you set from the Console, the CLI, or the API/SDK is stored once and applies the same way everywhere. The Gateway pushes the saved values to every running SSH bastion on that gateway, with no bastion restart required. Changes apply to new sessions. Sessions that are already running keep their settings.

> ℹ️ **Note:**
>
> For what an SSH session log actually contains (input, hidden input, output, full-screen applications, and built-in masking formats), see **Session Log Forwarding** in [Docker Compose Advanced Configuration](https://docs.akeyless.io/docs/sra-advanced-configuration-docker#session-log-forwarding) or [Kubernetes Advanced Configuration](https://docs.akeyless.io/docs/sra-advanced-configuration-k8s#session-log-forwarding).

## Settings

| Setting | Default | Description |
| --- | --- | --- |
| Capture Output | On | Includes the target's terminal output in SSH session logs. Turn it off to record only the commands that were run, without their output. |
| Capture Keystrokes | Off | Records every keystroke exactly as entered in SSH session logs, including input typed at hidden prompts such as password prompts. |
| Mask Secrets | On | Redacts values that match known secret formats in SSH session logs, replacing them with `[masked]`. Masking is best effort: a secret that doesn't match a known format isn't masked. |
| Custom Masking Patterns | Empty | Up to 50 patterns, each up to 1,024 characters. Additional [RE2](https://github.com/google/re2/wiki/Syntax) regular expressions. Text that matches a pattern is replaced with `[masked]` in session logs, even when Mask Secrets is off. |

A setting that was never saved on the gateway reads back as its default above, not as off or missing. Leaving a setting out of an update keeps its last saved value — updating one setting (or an unrelated Remote Access setting, such as the key exchange algorithm) doesn't change the others.

<Callout icon="⚠️" theme="warn">
  ### Keystroke capture

  Keystroke capture records every keystroke as entered. Secret masking does not apply to input typed at prompts that hide it, such as `sudo`, `su`, or SSH password prompts, so those passwords are recorded in plain text. Enable it only when compliance requires keystroke-level evidence, and restrict access to the log destination.
</Callout>

## Console

Open the gateway's management UI, then go to **Remote Access -> Session Recording -> Session Log Forwarding**. The page shows a "What gets recorded" summary, followed by the four Recording Content controls described above.

* Turning **Capture Keystrokes** on shows the keystroke warning, and saving the change asks for confirmation before it takes effect.
* Turning **Mask Secrets** off shows a warning that known secret formats will reach the log destination in clear text.
* **Custom Masking Patterns** is a multi-line field, one RE2 pattern per line. Blank lines are ignored. An invalid pattern blocks Save and the error names the failing line, since browser regex isn't RE2 and can't validate this client-side.

If Remote Access isn't enabled in the gateway's Helm chart, the Recording Content controls are read-only, the same as the rest of the Remote Access settings. If an individual setting is instead fixed by a deployment environment variable (`SRA_RECORDING_CAPTURE_OUTPUT`, `SRA_RECORDING_CAPTURE_KEYSTROKES`, `SRA_RECORDING_MASKING`, or `SRA_RECORDING_MASK_PATTERNS`, for example in `sra.env`), that control is read-only and shows "Set in deployment configuration". A variable that is set to an empty value also fixes the setting.

## CLI

The four settings are flags on the existing `gateway update remote-access` command, alongside the other SSH bastion settings such as `--hide-session-recording` and `--kexalgs`:

* `--capture-output[=true|false]`
* `--capture-keystrokes[=true|false]`
* `--mask-secrets[=true|false]`
* `--mask-patterns=<RE2 pattern>`: repeat the flag to add several patterns; pass an empty value to clear all custom patterns.

```shell
akeyless gateway update remote-access \
  --capture-output=false \
  --mask-patterns='ticket-[0-9]{6}' \
  --mask-patterns='corp-token-[A-Za-z0-9]{32}' \
  --gateway-url https://<Your-Akeyless-GW-URL>:8000
```

A flag left out of the command keeps its saved value. An invalid boolean value, or a custom pattern that fails RE2 validation, fails the command with an error (naming the failing pattern, for `--mask-patterns`) and saves nothing. Passing `--capture-keystrokes=true` prints the keystroke warning text to the terminal; it doesn't prompt for confirmation, so scripted usage keeps working.

`akeyless gateway get remote-access` returns the current values in the `ssh_bastion` section, next to `hide_session_recording` and `kexalgs`. On a gateway that never saved them, it returns the defaults (`true`, `false`, `true`, and an empty pattern list), not `false` or missing values.

For the full flag reference, see [CLI Reference - Gateway Secure Remote Access](https://docs.akeyless.io/docs/cli-reference-sra).

## API / SDK

The `GatewayUpdateRemoteAccess` request (endpoint `gateway-update-remote-access`) accepts four optional fields:

| Field | Type | Description |
| --- | --- | --- |
| `CaptureOutput` | string, `"true"`/`"false"` | Same as `--capture-output` |
| `CaptureKeystrokes` | string, `"true"`/`"false"` | Same as `--capture-keystrokes` |
| `MaskSecrets` | string, `"true"`/`"false"` | Same as `--mask-secrets` |
| `MaskPatterns` | list of strings | Same as `--mask-patterns`. An empty list clears all custom patterns. |

A field left unset keeps its saved value, the same as `HideSessionRecording` today. `GatewayGetRemoteAccess` returns the four values in the `ssh_bastion` section of the response, including the defaults on a gateway that never saved them.

* [Update Gateway Remote Access](https://docs.akeyless.io/reference/gatewayupdateremoteaccess)
* [Get Gateway Remote Access](https://docs.akeyless.io/reference/gatewaygetremoteaccess)

## Requirements

Configuring these settings requires Gateway `5.9.0` or later and SRA `3.8.0` or later. An older gateway rejects the update with an error instead of silently dropping the values; upgrade the gateway first.

## Related Pages

* [Session Log Forwarding - Docker Compose Advanced Configuration](https://docs.akeyless.io/docs/sra-advanced-configuration-docker#session-log-forwarding)
* [Session Log Forwarding - Kubernetes Advanced Configuration](https://docs.akeyless.io/docs/sra-advanced-configuration-k8s#session-log-forwarding)
* [Session Forwarding Destinations](https://docs.akeyless.io/docs/sra-session-forwarding-destinations)
* [CLI Reference - Gateway Secure Remote Access](https://docs.akeyless.io/docs/cli-reference-sra)
* [Session Management](https://docs.akeyless.io/docs/sra-session-management)
