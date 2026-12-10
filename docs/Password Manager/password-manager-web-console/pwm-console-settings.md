---
title: Settings
---
![The Settings area](https://files.readme.io/ef7e0f1f11fec40c54abc1e6f6741c20d9dbcb89985627303d11a6f1d2880b55-settings.webp)
*Account, extension, storage, theme and links*

## Account

The card header shows the account you are signed in as — display name and email. The same
identity appears at the bottom of the sidebar on every screen.

---

## Browser launch extension

The console detects whether the Akeyless browser extension is installed and can talk to it.

| Reading | Meaning |
|---|---|
| **Extension ID** | The ID of the extension the console is talking to |
| **Installed version** | The extension's version, shown only when detected |

This pairing is what makes **Launch** and
[extension sign-in](https://docs.akeyless.io/docs/pwm-console-extension-sign-in) work: selecting the launch button on an
item hands the credential to the extension, which opens the site and signs in.

<Callout icon="ℹ️" theme="info">
  If no version is shown, the console could not reach the extension. Install it from
  [Downloads](https://docs.akeyless.io/docs/pwm-console-downloads), confirm it is enabled, and reload the console.
</Callout>

---

## Web extension configuration

Shown only to account administrators.

| Link | Opens |
|---|---|
| **Manage extension configurations** | Install links for a [preconfigured extension](https://docs.akeyless.io/docs/web-extension-preconfigured-install) |
| **Manage site field mappings** | The fields the extension fills on a chosen site |

Site field mappings are the same records as **Settings → Site field mappings** in the browser extension. See [Site field mappings](https://docs.akeyless.io/docs/web-extension-site-field-mappings).

---

## File storage

How much of your account's file quota is used by file items.

| Reading | Meaning |
|---|---|
| *N used* | Consumed by file items |
| *N remaining* | What is left |
| Progress bar | The same figure visually |
| *N of N account quota (N%)* | Used against the total |

The quota is **shared across the account**, not allocated per user. Individual files are
capped at **10 MB** each.

---

## Dark Mode

Switches the interface between the light and dark themes.

| Property | Value |
|---|---|
| **Default** | Off |
| **Scope** | This browser |
| **Persists** | Yes, including across sign-out |
| **Hidden when** | Your organization has custom branding (set up by Akeyless support), which locks the theme |

---

## Links

| Link | Goes to |
|---|---|
| **Contact Support** | Your organization's support channel when configured, otherwise Akeyless support |
| **Privacy Policy** | Your organization's policy when configured, otherwise the Akeyless policy |

---

## Version and Sign out

The footer shows the console version with its build hash — for example *0.3.117 (58c9a0b)*.
Quote it when contacting support; it identifies the exact build.

**Sign out** ends the session. Your theme choice and favorites survive it.

## Related

- [Signing In Through the Browser Extension](https://docs.akeyless.io/docs/pwm-console-extension-sign-in)
- [Downloads: Extension and Desktop App](https://docs.akeyless.io/docs/pwm-console-downloads)
- [Creating Items](https://docs.akeyless.io/docs/pwm-console-creating-items)
