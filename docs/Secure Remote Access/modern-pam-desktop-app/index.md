---
title: Modern PAM Desktop App
deprecated: false
hidden: false
metadata:
  robots: index
---
The **Modern PAM Desktop App** lists the Modern PAM items you are allowed to connect to and opens each one in an app on your computer: a browser, a terminal, a database client, a Kubernetes app, a code editor, or a remote desktop app. The user never sees the target's secret: the bastion signs in to the target on the user's behalf.

The app runs on **macOS (Apple Silicon)** and **Windows**.

This page covers:

* [Install the app](#install-the-app)
* [Sign in](#sign-in)
* [Preconfigured sign-in with MDM](#preconfigured-sign-in-with-mdm) (macOS configuration profile and Windows registry policy, with examples)
* [Connect to an item](#connect-to-an-item)
* [Admin setup](#admin-setup)
* [Troubleshooting](#troubleshooting)
* [Security notes](#security-notes)

***

## Install the app

Download the app from the **Akeyless Artifacts** page: [artifacts.akeyless.io → Modern PAM desktop app](https://artifacts.akeyless.io/#sra-desktop).

1. Open [https://artifacts.akeyless.io/#sra-desktop](https://artifacts.akeyless.io/#sra-desktop). You can also open [artifacts.akeyless.io](https://artifacts.akeyless.io) and choose **Modern PAM desktop** under **Jump to**.
2. The latest release is selected. To install an older version, pick it from the release list.
3. Under **Downloads**, choose your platform:
   * **macOS**: click **Download** to get `modern-pam-desktop-macos-<version>.pkg`, then open the `.pkg` and follow the installer.
   * **Windows**: click **Open Store** to open the app in the [Microsoft Store](https://apps.microsoft.com/detail/9PP5DG009TMW), then click **Get** or **Install**.

| Platform    | Package                                   | Notes                                                                                                                                                                 |
| :---------- | :---------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **macOS**   | `modern-pam-desktop-macos-<version>.pkg`  | Apple Silicon. Includes the bundled Akeyless CLI.                                                                                                                     |
| **Windows** | Microsoft Store                           | Windows x64. Includes the bundled Akeyless CLI. Published only on the Microsoft Store: the Store version is signed, so SmartScreen and Smart App Control do not block it, and the Store keeps it up to date. |

Each release on the Artifacts page also lists what changed, the minimum Gateway version (currently **5.6.0**), and the version of the bundled Akeyless CLI.

Both builds open every kind of item: browsers, installed terminals (Terminal, iTerm, Warp, Ghostty, kitty, WezTerm, Alacritty on macOS; Windows Terminal, Command Prompt, WezTerm, Alacritty on Windows), database and Kubernetes apps, code editors, and remote desktop apps (Windows App on macOS, Remote Desktop Connection or Windows App on Windows). The app always uses its own bundled Akeyless CLI, never a CLI you installed yourself.

> 📘 Mac App Store build
>
> A build distributed through the Mac App Store opens items in **browsers only**. The App Sandbox does not allow the Akeyless CLI, so terminals, database apps, Kubernetes apps, and remote desktop apps are not listed. To use them, install the `.pkg` from the Artifacts page.

Closing the main window keeps the app running in the menu bar (macOS) or system tray (Windows), together with its open sessions. Use **Quit** to exit and end the sessions.

***

## Sign in

On the sign-in screen, choose how your account authenticates:

| Method                 | What you enter                          | Notes                                                                                                                                                                     |
| :--------------------- | :-------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Email**              | Email and password                      |                                                                                                                                                                           |
| **Access ID** (API key)| Access ID and access key                | The API key's auth method must allow the **SDK** client type, or allow all client types. See below.                                                                      |
| **Alias**              | Alias name                              |                                                                                                                                                                           |
| **SAML**               | Access ID of the SAML auth method       | The identity provider opens in the system browser and returns to the app.                                                                                                 |
| **OIDC**               | Access ID of the OIDC auth method       | The identity provider opens in the system browser and returns to the app.                                                                                                 |
| **LDAP**               | Access ID, username, and password       | Sign-in goes through your Gateway (**Advanced Settings** → **Gateway URL**). The password is never stored or logged.                                                      |
| **Certificate**        | Access ID                               | Opens the system browser so it can present a certificate from your keychain or smart card.                                                                                |

> 📘 Access ID sign-in and the SDK client type
>
> The app signs in through the Akeyless REST API, which reports the client type as `sdk`. In the Akeyless Console, open **Users & Auth Methods** → the API key auth method → **Allowed Client Types**, and either add **SDK** or leave the list empty. Otherwise sign-in fails with `client is not authorized to use sdk`.

Your organization can also lock the sign-in screen to a single SAML, OIDC, or alias sign-in, so users only click **Sign In**. See the next section.

***

## Preconfigured sign-in with MDM

Your organization can preconfigure the sign-in for every user through **MDM** (mobile device management), for example **Jamf**, **Kandji**, **Microsoft Intune**, or **Group Policy**. MDM writes a policy on the computer, and the app reads it every time the sign-in screen opens.

This is the only supported way to preconfigure sign-in. Every customer downloads the same signed app, so the settings cannot be built into the download. They live on the computer:

* **macOS**: a configuration profile for the preference domain `com.akeyless.sra.desktop`
* **Windows**: string values under `HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Akeyless\ModernPAM`

The order does not matter. You can deploy the policy before or after the app is installed. After the policy arrives, quit the app (from the menu bar or tray, not only the window) and open it again.

> 📘 Version
>
> Preconfigured sign-in requires app version **0.1.50** or later. On Windows, the `Akeyless\ModernPAM` registry key is read from version **0.1.54**; earlier versions read `Akeyless\SRA`, which newer versions still read as a fallback when `ModernPAM` is absent.

### What the user sees

When the app accepts the policy, the sign-in screen shows:

1. **Sign in to your account**
2. **Your organization configured this sign-in**
3. A box with your **title** and **message**. A blank line in the message starts a new paragraph. The text is shown as plain text; HTML is not rendered.
4. One **Sign In** button.

The method list, the access ID and other fields, recent sign-ins, and the environment control are hidden, so the user cannot type a different access ID.

**Sign In** runs the matching login with the identifier from the policy:

| Policy method | Login that runs | Identifier used                                              |
| :------------ | :-------------- | :----------------------------------------------------------- |
| `saml`        | SAML            | `prefillAccessId`                                            |
| `oidc`        | OIDC            | `prefillAccessId`                                            |
| `alias`       | Alias           | `prefillAccessId` if set, otherwise `prefillAlias`           |

The identity provider opens in the **system browser**, so an existing company session in that browser is reused. After sign-in, the user can close the browser tab; the app continues to its home screen.

A user who is already signed in stays signed in. The policy applies the next time the sign-in screen opens, for example after sign-out.

### Policy keys

The key names are the same on macOS and Windows.

| Key                          | macOS type       | Windows type                 | Description                                                                                                         |
| :--------------------------- | :--------------- | :--------------------------- | :------------------------------------------------------------------------------------------------------------------ |
| `preferredAuthMethod`        | String           | `REG_SZ`                     | `saml`, `oidc`, or `alias`. Used only when `allowedAuthMethods` is not set.                                         |
| `allowedAuthMethods`         | Array of strings | `REG_SZ` (comma-separated)   | When set, this key decides. It must contain exactly one of `saml`, `oidc`, or `alias`.                              |
| `prefillAccessId`            | String           | `REG_SZ`                     | Access ID of the auth method. Required for `saml` and `oidc`. For `alias`, this or `prefillAlias`.                  |
| `prefillAlias`               | String           | `REG_SZ`                     | Alias name. Used only with `alias`, and only when `prefillAccessId` is empty.                                       |
| `preconfiguredSignInTitle`   | String           | `REG_SZ`                     | Optional. Box title.                                                                                                |
| `preconfiguredSignInMessage` | String           | `REG_SZ`                     | Optional. Box message. Line breaks are kept.                                                                        |

Method names are trimmed and case-insensitive (`SAML` and `saml` are the same).

The app checks the values before showing anything:

| Field              | Rule                                                                                                                                            |
| :----------------- | :---------------------------------------------------------------------------------------------------------------------------------------------- |
| Access ID or alias | Required, trimmed, at most 512 characters, no control characters. An invalid identifier keeps the normal sign-in form.                         |
| Title              | Control characters removed, at most 120 characters. Empty uses the default `Ready to Sign In`.                                                  |
| Message            | At most 2000 characters. Newlines and tabs are kept; other control characters, including carriage returns, are removed. Empty uses the default. |

Default title: `Ready to Sign In`

Default message:

```text
Your sign-in was configured by your organization.

Click Sign In to continue.
```

### When the normal sign-in form is shown

The screen locks only for a single SAML, OIDC, or alias sign-in. In every other case the app shows its normal sign-in form, so a broken policy never leaves users stuck.

| What the computer has                                                                  | Result      |
| :------------------------------------------------------------------------------------- | :---------- |
| No MDM policy                                                                          | Normal form |
| macOS values that are not forced by a profile (for example, `defaults write` by the user) | Normal form |
| Windows values under `HKEY_CURRENT_USER`                                               | Normal form |
| `allowedAuthMethods` lists two or more methods                                         | Normal form |
| Method is `email`, `accessId`, `ldap`, `cert`, or any other value                      | Normal form |
| `saml` or `oidc` with an empty `prefillAccessId`                                       | Normal form |
| `alias` with both `prefillAccessId` and `prefillAlias` empty                           | Normal form |
| Identifier longer than 512 characters or containing a control character                | Normal form |
| Linux                                                                                  | Normal form |

On macOS, `allowedAuthMethods` must be an **array**. A single string is ignored and `preferredAuthMethod` is used instead. On Windows it is one string, such as `saml`; a comma means more than one method (`saml,oidc`), which keeps the normal form.

### Examples

Replace `p-your-access-id` with the access ID of your auth method from the Akeyless Console (**Users & Auth Methods**). Access IDs and aliases are identifiers, not secrets.

**SAML**

| Key                          | Value                                          |
| :--------------------------- | :--------------------------------------------- |
| `preferredAuthMethod`        | `saml`                                         |
| `allowedAuthMethods`         | `saml`                                         |
| `prefillAccessId`            | `p-your-saml-access-id`                        |
| `preconfiguredSignInTitle`   | `Sign in with Okta`                            |
| `preconfiguredSignInMessage` | `Use your company account.` + blank line + `Click Sign In to continue.` |

**OIDC**

| Key                   | Value                    |
| :-------------------- | :----------------------- |
| `preferredAuthMethod` | `oidc`                   |
| `allowedAuthMethods`  | `oidc`                   |
| `prefillAccessId`     | `p-your-oidc-access-id`  |

Title and message are omitted, so the defaults are shown.

**Alias**

| Key                   | Value        |
| :-------------------- | :----------- |
| `preferredAuthMethod` | `alias`      |
| `allowedAuthMethods`  | `alias`      |
| `prefillAlias`        | `corp/saml`  |

To use the alias's access ID instead, set `prefillAccessId`. If both are set, `prefillAccessId` is used.

### macOS: configuration profile

The app reads **forced** preferences for the domain `com.akeyless.sra.desktop`. macOS marks preferences as forced when they are installed by a configuration profile with the payload type `com.apple.ManagedClient.preferences`. Scope the profile to the **computer** (system scope) so it applies to every user of the Mac.

Full example profile (SAML). Replace the access ID, and generate your own `PayloadUUID` values (for example, with `uuidgen`) before you deploy it:

```xml akeyless-pam-managed-sign-in.mobileconfig
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>PayloadContent</key>
  <array>
    <dict>
      <key>PayloadContent</key>
      <dict>
        <key>com.akeyless.sra.desktop</key>
        <dict>
          <key>Forced</key>
          <array>
            <dict>
              <key>mcx_preference_settings</key>
              <dict>
                <key>preferredAuthMethod</key>
                <string>saml</string>
                <key>allowedAuthMethods</key>
                <array>
                  <string>saml</string>
                </array>
                <key>prefillAccessId</key>
                <string>p-your-access-id</string>
                <key>preconfiguredSignInTitle</key>
                <string>Ready to Sign In</string>
                <key>preconfiguredSignInMessage</key>
                <string>Your sign-in was configured by your organization.

Click Sign In to continue.</string>
              </dict>
            </dict>
          </array>
        </dict>
      </dict>
      <key>PayloadDisplayName</key>
      <string>Modern PAM sign-in</string>
      <key>PayloadIdentifier</key>
      <string>com.akeyless.sra.desktop.signin</string>
      <key>PayloadType</key>
      <string>com.apple.ManagedClient.preferences</string>
      <key>PayloadUUID</key>
      <string>3E91B6C2-8A47-4F05-B1D6-9C0E5A7F2D84</string>
      <key>PayloadVersion</key>
      <integer>1</integer>
    </dict>
  </array>
  <key>PayloadDisplayName</key>
  <string>Modern PAM App preconfigured sign-in</string>
  <key>PayloadIdentifier</key>
  <string>com.akeyless.sra.desktop.signin.profile</string>
  <key>PayloadScope</key>
  <string>System</string>
  <key>PayloadType</key>
  <string>Configuration</string>
  <key>PayloadUUID</key>
  <string>7C2A9E14-6B0F-4D3A-9E51-2F8B6C0D4A17</string>
  <key>PayloadVersion</key>
  <integer>1</integer>
</dict>
</plist>
```

Keys-only property list, for Jamf **Application & Custom Settings** and the Intune **Preference file** template:

```xml com.akeyless.sra.desktop.plist
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>preferredAuthMethod</key>
  <string>saml</string>
  <key>allowedAuthMethods</key>
  <array>
    <string>saml</string>
  </array>
  <key>prefillAccessId</key>
  <string>p-your-access-id</string>
  <key>preconfiguredSignInTitle</key>
  <string>Ready to Sign In</string>
  <key>preconfiguredSignInMessage</key>
  <string>Your sign-in was configured by your organization.

Click Sign In to continue.</string>
</dict>
</plist>
```

For OIDC, change both `saml` strings to `oidc` and use the OIDC access ID. For an alias, use `alias` and replace the `prefillAccessId` entry with:

```xml
<key>prefillAlias</key>
<string>corp/saml</string>
```

#### Jamf Pro

1. Go to **Computers** → **Configuration Profiles** → **New**.
2. Add the **Application & Custom Settings** payload and choose **Upload**.
3. Set **Preference Domain** to `com.akeyless.sra.desktop` and upload the keys-only property list.
4. Scope the profile to the target computers and save.

Keep `allowedAuthMethods` as an array of strings, not one comma-separated string.

#### Kandji

Go to **Library** → **Custom Profiles**, add the `.mobileconfig` file, and assign it to the blueprint.

#### Microsoft Intune (macOS)

1. Go to **Devices** → **macOS** → **Configuration** → **Create** → **Templates** → **Preference file**.
2. Set **Preference domain name** to `com.akeyless.sra.desktop`.
3. Upload the keys-only property list.
4. Assign the profile to the Macs.

#### Install a profile manually (test Mac)

Double-click the `.mobileconfig` file, then open **System Settings** → **General** → **Device Management** and install it (admin approval required). Quit the app from the menu bar and open it again.

To remove it, select the profile in **System Settings** and remove it, then quit and reopen the app.

> 🚧 Change the profile, not the generated file
>
> Do not edit `/Library/Managed Preferences/com.akeyless.sra.desktop.plist` in place. Change the profile in your MDM and let it reinstall.

### Windows: registry policy

The app reads only this key, with read access:

```text
HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Akeyless\ModernPAM
```

All values are `REG_SZ` strings. Write the native 64-bit hive: do not use `Wow6432Node` or `HKEY_CURRENT_USER`. A standard user cannot create keys under `HKEY_LOCAL_MACHINE`, which is why this policy has to come from MDM or an administrator.

| Value name                   | Example                                             |
| :--------------------------- | :-------------------------------------------------- |
| `preferredAuthMethod`        | `saml`                                              |
| `allowedAuthMethods`         | `saml`                                              |
| `prefillAccessId`            | `p-your-access-id`                                  |
| `prefillAlias`               | Empty, or an alias name when the method is `alias`  |
| `preconfiguredSignInTitle`   | `Ready to Sign In`                                  |
| `preconfiguredSignInMessage` | The default message, or your own                    |

#### Microsoft Intune (Windows)

Go to **Devices** → **Windows** → **Configuration** → **Create** → **Templates** → **Custom**, and add one OMA-URI row per value, with data type **String**:

| OMA-URI                                                                                       | Value              |
| :-------------------------------------------------------------------------------------------- | :----------------- |
| `./Device/Vendor/MSFT/Registry/HKLM/SOFTWARE/Policies/Akeyless/ModernPAM/preferredAuthMethod`        | `saml`             |
| `./Device/Vendor/MSFT/Registry/HKLM/SOFTWARE/Policies/Akeyless/ModernPAM/allowedAuthMethods`         | `saml`             |
| `./Device/Vendor/MSFT/Registry/HKLM/SOFTWARE/Policies/Akeyless/ModernPAM/prefillAccessId`            | `p-your-access-id` |
| `./Device/Vendor/MSFT/Registry/HKLM/SOFTWARE/Policies/Akeyless/ModernPAM/preconfiguredSignInTitle`   | `Ready to Sign In` |
| `./Device/Vendor/MSFT/Registry/HKLM/SOFTWARE/Policies/Akeyless/ModernPAM/preconfiguredSignInMessage` | Your message       |

Assign the profile to the devices. After it reports success, quit the app and open it again.

#### Group Policy

1. Go to **Computer Configuration** → **Preferences** → **Windows Settings** → **Registry**.
2. Create a registry item for each value: hive `HKEY_LOCAL_MACHINE`, key path `SOFTWARE\Policies\Akeyless\ModernPAM`, value type `REG_SZ`.
3. Link the GPO to the computers and wait for the policy refresh, or run `gpupdate /force`.
4. Quit the app and open it again.

#### Registry file (test PC)

Import from an elevated prompt:

```text akeyless-pam-managed-sign-in.reg
Windows Registry Editor Version 5.00

[HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Akeyless\ModernPAM]
"preferredAuthMethod"="saml"
"allowedAuthMethods"="saml"
"prefillAccessId"="p-your-access-id"
"preconfiguredSignInTitle"="Ready to Sign In"
"preconfiguredSignInMessage"="Your sign-in was configured by your organization. Click Sign In to continue."
```

A `.reg` string cannot hold a real line break, so this message is one paragraph. Intune and Group Policy can store a blank line, which the app shows as a new paragraph.

Or with PowerShell, as administrator (OIDC example):

```powershell
$key = 'HKLM:\SOFTWARE\Policies\Akeyless\ModernPAM'
New-Item -Path $key -Force | Out-Null
Set-ItemProperty -Path $key -Name preferredAuthMethod -Value 'oidc'
Set-ItemProperty -Path $key -Name allowedAuthMethods  -Value 'oidc'
Set-ItemProperty -Path $key -Name prefillAccessId     -Value 'p-your-oidc-access-id'
Set-ItemProperty -Path $key -Name preconfiguredSignInMessage -Value "Use your company account.`n`nClick Sign In to continue."
```

### Verify the policy

**macOS**

```shell
defaults read "/Library/Managed Preferences/com.akeyless.sra.desktop"
```

The output lists `preferredAuthMethod`, `allowedAuthMethods`, and `prefillAccessId`. The app is stricter than `defaults read`: it uses a value only when macOS reports it as forced by a profile.

**Windows**

```shell
reg query HKLM\SOFTWARE\Policies\Akeyless\ModernPAM
```

Each value is listed as `REG_SZ`.

Then quit and reopen the app. The sign-in screen shows your title, message, and a single **Sign In** button.

To remove the policy, remove the profile or delete the registry values, then quit and reopen the app. The normal sign-in form returns. An existing session stays signed in until sign-out.

### Troubleshooting preconfigured sign-in

| Symptom                                                   | Cause                                                                                   | Fix                                                                                                                  |
| :-------------------------------------------------------- | :-------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------- |
| The normal method list is shown                           | The app did not accept a single SAML, OIDC, or alias policy                             | Check [When the normal sign-in form is shown](#when-the-normal-sign-in-form-is-shown). On macOS the keys must be forced by a profile; on Windows they must be `REG_SZ` under `HKLM`. |
| **Sign In** stays disabled                                | The app is still reading the local policy                                               | Quit from the menu bar or tray and reopen. A failed read shows the normal form.                                     |
| The default title and message are shown                   | The title or message key is missing or empty                                            | Set `preconfiguredSignInTitle` and `preconfiguredSignInMessage`.                                                     |
| The message is one block                                  | No blank line between paragraphs                                                        | Separate paragraphs with a blank line. A single line break stays in the same paragraph.                              |
| The identity provider reports an authentication failure   | The access ID does not exist, or its type does not match the method                     | Use the SAML access ID with `saml`, the OIDC access ID with `oidc`, and the alias with `alias`.                      |
| The old access ID is still shown after changing the profile | The profile was not replaced, or macOS still serves the previous forced value          | Update the profile in your MDM and reinstall it, then quit and reopen the app.                                       |
| A correct policy is ignored                               | The installed app is older than version 0.1.50                                          | Install the latest version from [artifacts.akeyless.io](https://artifacts.akeyless.io/#sra-desktop), then reopen it. |
| The Windows values exist only under `HKCU`                | The app never reads `HKEY_CURRENT_USER`                                                 | Write the values under `HKLM\SOFTWARE\Policies\Akeyless\ModernPAM`.                                                  |

***

## Connect to an item

1. Find the item (search, filters, or favorites) and click it.
2. Under **Connection options**, set any options the item needs (see below).
3. Under **Open with**, choose an app. The app you last used for that kind of item is preselected.
4. Click **Connect**.

The first time you reach a bastion, the app trusts and saves its SSH host key, without a prompt.

### How each app connects

| Route                  | Apps                                                                                                                                                                                                                                                                             | How it works                                                                                                                         | What the user needs                                                                                     |
| :--------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------ |
| **Browser**            | Chrome, Edge, Firefox, Brave, Safari, Arc, Vivaldi, Opera, Opera GX, Zen, LibreWolf                                                                                                                                                                                              | The Gateway's web bastion opens the session, as in the Modern PAM portal                                                             | **Allow access** on the item                                                                            |
| **Installed apps**     | Terminals (SSH and the bastion's `kubectl` shell); database apps (DBeaver, TablePlus, Sequel Ace, Postico, MongoDB Compass, HeidiSQL, and mysql, psql, pgcli, mongosh, sqlcmd in a terminal); Kubernetes apps (Lens, OpenLens, Freelens, Headlamp, and k9s, kubectl in a terminal); code editors (Visual Studio Code, Cursor, Windsurf, VSCodium) | The bundled Akeyless CLI opens the session. Database and Kubernetes apps connect through a local tunnel that the app keeps open       | **Allow access** on the item, and **Read** on the item's SSH certificate issuer (or on another SSH issuer the bastion trusts) |
| **Remote desktop apps**| Windows App (macOS and Windows), Remote Desktop Connection (Windows), for RDP items                                                                                                                                                                                                        | The app reads the item's credentials and hands the password to the RDP app: pasted from the clipboard on macOS, saved for the session in Credential Manager on Windows | **Allow access** and **Read** on the item itself                                                        |

An installed app shown greyed out with **Needs read on the certificate issuer** requires a Read rule on the issuer. A remote desktop app shown greyed out with **Needs read on the item** requires Read on the RDP item. The browser works in both cases.

Database, Kubernetes, and remote desktop tunnels close on their own 30 seconds after the last app disconnects. You can also end a session from the item, or from the menu bar or tray panel.

> 📘 Two certificate issuers
>
> Some organizations keep the item's issuer unreadable and give users Read on a second SSH issuer that only the SSH bastion trusts. The app detects this: when you cannot read the item's issuer, it signs you in to the bastion with an SSH issuer you can read. If you can read more than one, it asks which one, once per item.

### Connection options

| Option                                  | Applies to                                                       | Description                                                                                         |
| :-------------------------------------- | :--------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------- |
| **Host** and **Add custom target**      | SSH and RDP items                                                | Choose one of the item's hosts, or add your own host (with an optional user). Items that enforce a host restriction offer only their allowed hosts. |
| **SSH user**                            | SSH items, unless the issuer takes the user from the login       | Pre-filled from the item or its issuer. Required.                                                   |
| **Extra SSH arguments**                 | SSH items                                                        | Optional extra arguments for the SSH connection.                                                    |
| **Namespace**                           | Kubernetes items in dynamic mode with allowed namespaces         | Choose from the list, or type one when any namespace is allowed.                                    |
| **Open as: AWS console / AWS CLI**      | AWS items that allow both                                        | Opens the AWS console in a browser, or the bastion's terminal with the item's region.               |

**Connect** is disabled, with the reason shown, when the item is locked by another user, its producer or rotator is in a failed or warning state, or it is an Azure item that blocks concurrent connections while in use.

### Justification and access requests

The app follows the access rules in the user's roles, as the Modern PAM portal and the Akeyless CLI do:

| User's access on the item                              | What **Connect** does                                                                                                                   |
| :----------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------- |
| **Allow access**                                       | Connects with no prompt.                                                                                                                |
| **Justify access only** (without Allow access)         | Asks for a reason, then connects. The reason is saved with the session's audit record. It is asked on every new session.                |
| **Request access** (without Allow access)              | Asks for a reason and a duration (15 minutes to 24 hours) and sends an access request. Nothing opens yet. After an approver approves it under **Access Requests** in the Akeyless Console, **Connect** opens the item for the approved time. |

While a request is pending, the item shows **Pending approval** and the button reads **Resend request**.

***

## Admin setup

Do these steps once per Gateway. After that, the app discovers every address by itself, and users only sign in and click **Connect**.

1. **Deploy Gateway 5.6.0 or later**, as a unified Gateway with Secure Remote Access enabled. Set `CLUSTER_URL` to the address users reach the Gateway on (for example, `https://gw.company.com`). Older Gateways show the SSH bastion address only to Gateway admins, so other users are asked for it.
2. **Deploy the bastions.**
   * **SSH bastion**: publish its SSH port to users (for example, `22` on a load balancer, or `2222`) and set `EXTERNAL_SSH_PORT` to the same published port.
   * **Web bastion** (for browsers): a unified Gateway serves it at `/sra/web-client`. Otherwise, deploy it and publish its port.
3. **Create an SSH certificate issuer.** Create a CA key and an SSH certificate issuer, and mount the CA public key into the SSH bastion. SSH servers that accept certificate logins must trust that CA key (`TrustedUserCAKeys`).
4. **Configure the Gateway's remote access settings** (**Gateway** → **Remote Access**):
   * **Allowed SSH URL**: the SSH bastion's public `host:port`, exactly as users reach it, with no scheme.
   * **Allowed URLs**: the Gateway's own URL.
   * **Desktop App**: the Secure Web Access URL (for browsers) and the default SSH certificate issuer.
5. **Create the items.**
   * Databases and Kubernetes: dynamic secrets with Secure Remote Access enabled, the Gateway, the target host, and the certificate issuer.
   * SSH servers: the certificate issuer itself (host and SSH user), or a static secret with a password that names the issuer.
   * The Gateway's own identity must be able to read the items and the issuer. A standard Gateway setup already does this.
6. **Give users an access role.**
   * A **Secure Remote Access** rule with **Allow access** on the items (for example, `/team/*`). This is all a browser needs. **Justify access only** and **Request access** also work.
   * For installed apps (terminals, database apps, Kubernetes apps, code editors), also an **Items** rule with **Read** on the issuer's exact path (for example, `/team/ssh-issuer`), with **Apply recursively** off. A path ending in `/*` covers the folder's contents, not the issuer itself.
   * For remote desktop apps, **Read** on the RDP item.
   * Optional, two issuers: when users must not read the issuer that signs in to the targets, create a second SSH certificate issuer with its own CA key, mount that CA public key into the SSH bastion only, and give users Read on the second issuer instead.
   * Associate the role with the users' auth method. For API keys, **Allowed Client Types** must include **SDK** or be empty.
7. **Open the network.** Users' computers must reach the Gateway port and the SSH bastion port, and the web bastion port when the Gateway does not serve it. Database, Kubernetes, and server ports stay internal: only the bastion connects to them.
8. **Optional: preconfigure sign-in** with MDM. See [Preconfigured sign-in with MDM](#preconfigured-sign-in-with-mdm).

Users do not need Gateway admin rights, issuer tags, or any address typed in.

***

## Troubleshooting

| Symptom                                                         | Cause                                                                                      | Fix                                                                                                              |
| :-------------------------------------------------------------- | :----------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------- |
| An installed app is greyed out: **Needs read on the certificate issuer** | The user's role cannot read the item's SSH certificate issuer, or another SSH issuer the bastion trusts | Use a browser, or add the Read rule ([Admin setup](#admin-setup), step 6).                                       |
| A remote desktop app is greyed out: **Needs read on the item**  | The user's role cannot read the RDP item                                                   | Use a browser, or add Read on the item.                                                                          |
| **Approval needed**, or "already waiting for approval"          | The user's rule allows only access requests                                                 | Send the request, and connect again after it is approved.                                                        |
| The app asks which certificate issuer to use                    | The user can read more than one SSH issuer                                                  | Choose the issuer your admin set up for the bastion. The app remembers it for the item.                          |
| A prompt asks for an **SSH bastion address**                    | The Gateway is older than 5.6.0, or has no Allowed SSH URL                                  | Upgrade the Gateway and set its Allowed SSH URL ([Admin setup](#admin-setup), steps 1 and 4). Meanwhile, enter `host:port`. |
| `Failed to get ssh cert issuer access creds … 401`              | The user's role has no Read on the issuer                                                   | Add the Read rule.                                                                                               |
| `client is not authorized to use sdk` at sign-in                | The API key's auth method does not allow the SDK client type                                | Allow **SDK** in the auth method's **Allowed Client Types**.                                                     |
| A browser page says "static credentials have expired"           | An access ID sign-in from an older app version                                              | Sign out and sign in again.                                                                                      |
| Mac App Store build lists only browsers                         | The App Store build has no Akeyless CLI                                                     | Use a browser, or install the macOS `.pkg` from [artifacts.akeyless.io](https://artifacts.akeyless.io/#sra-desktop). |
| **Connect** times out                                           | A port between the computer and the Gateway or SSH bastion is closed                        | Open the network ([Admin setup](#admin-setup), step 7).                                                          |
| The app cannot reach Akeyless                                   | SSL inspection, DNS, or a firewall blocks the connection                                    | Follow the reason the app shows, and allow the Akeyless and Gateway addresses through the proxy or firewall.     |

***

## Security notes

* The app never shows a target secret for browser, terminal, database, or Kubernetes connections: the bastion signs in to the target.
* For remote desktop apps, the password is handed to the RDP app only for the session: on macOS the clipboard is cleared after 90 seconds (unless something else was copied), and on Windows the Credential Manager entry is deleted after 90 seconds and when the session ends. These sessions require Read on the item, which already lets the user see the password in the Console.
* Preconfigured sign-in policies contain identifiers (access IDs and alias names), not passwords or keys. They cannot carry an email password, access key, LDAP password, or certificate.
* On macOS, the app uses only values forced by a configuration profile, so a user's own `defaults write` has no effect. On Windows, it reads only `HKEY_LOCAL_MACHINE`, which a standard user cannot write.
* The preconfigured message is shown as plain text, never as HTML or a link.
