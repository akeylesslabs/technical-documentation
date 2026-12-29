---
title: Preconfigured Sign-In with MDM
deprecated: false
hidden: false
metadata:
  robots: index
---
Your organization can preconfigure the sign-in for every user through **MDM** (mobile device management), for example **Jamf**, **Kandji**, **Microsoft Intune**, or **Group Policy**. MDM writes a policy on the computer, and the app reads it every time the sign-in screen opens.

This is the only supported way to preconfigure sign-in. Every customer downloads the same signed app, so the settings cannot be built into the download. They live on the computer:

* **macOS**: a configuration profile for the preference domain `com.akeyless.sra.desktop`
* **Windows**: string values under `HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Akeyless\ModernPAM`

The order does not matter. You can deploy the policy before or after the app is installed. After the policy arrives, quit the app (from the menu bar or tray, not only the window) and open it again.

> 📘 Version
>
> Preconfigured sign-in requires app version **0.1.50** or later. On Windows, the `Akeyless\ModernPAM` registry key is read from version **0.1.54**; earlier versions read `Akeyless\SRA`, which newer versions still read as a fallback when `ModernPAM` is absent.

## What the user sees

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

## Policy keys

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

## When the normal sign-in form is shown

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

## Examples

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

## macOS: configuration profile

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

### Jamf Pro

1. Go to **Computers** → **Configuration Profiles** → **New**.
2. Add the **Application & Custom Settings** payload and choose **Upload**.
3. Set **Preference Domain** to `com.akeyless.sra.desktop` and upload the keys-only property list.
4. Scope the profile to the target computers and save.

Keep `allowedAuthMethods` as an array of strings, not one comma-separated string.

### Kandji

Go to **Library** → **Custom Profiles**, add the `.mobileconfig` file, and assign it to the blueprint.

### Microsoft Intune (macOS)

1. Go to **Devices** → **macOS** → **Configuration** → **Create** → **Templates** → **Preference file**.
2. Set **Preference domain name** to `com.akeyless.sra.desktop`.
3. Upload the keys-only property list.
4. Assign the profile to the Macs.

### Install a profile manually (test Mac)

Double-click the `.mobileconfig` file, then open **System Settings** → **General** → **Device Management** and install it (admin approval required). Quit the app from the menu bar and open it again.

To remove it, select the profile in **System Settings** and remove it, then quit and reopen the app.

> 🚧 Change the profile, not the generated file
>
> Do not edit `/Library/Managed Preferences/com.akeyless.sra.desktop.plist` in place. Change the profile in your MDM and let it reinstall.

## Windows: registry policy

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

### Microsoft Intune (Windows)

Go to **Devices** → **Windows** → **Configuration** → **Create** → **Templates** → **Custom**, and add one OMA-URI row per value, with data type **String**:

| OMA-URI                                                                                       | Value              |
| :-------------------------------------------------------------------------------------------- | :----------------- |
| `./Device/Vendor/MSFT/Registry/HKLM/SOFTWARE/Policies/Akeyless/ModernPAM/preferredAuthMethod`        | `saml`             |
| `./Device/Vendor/MSFT/Registry/HKLM/SOFTWARE/Policies/Akeyless/ModernPAM/allowedAuthMethods`         | `saml`             |
| `./Device/Vendor/MSFT/Registry/HKLM/SOFTWARE/Policies/Akeyless/ModernPAM/prefillAccessId`            | `p-your-access-id` |
| `./Device/Vendor/MSFT/Registry/HKLM/SOFTWARE/Policies/Akeyless/ModernPAM/preconfiguredSignInTitle`   | `Ready to Sign In` |
| `./Device/Vendor/MSFT/Registry/HKLM/SOFTWARE/Policies/Akeyless/ModernPAM/preconfiguredSignInMessage` | Your message       |

Assign the profile to the devices. After it reports success, quit the app and open it again.

### Group Policy

1. Go to **Computer Configuration** → **Preferences** → **Windows Settings** → **Registry**.
2. Create a registry item for each value: hive `HKEY_LOCAL_MACHINE`, key path `SOFTWARE\Policies\Akeyless\ModernPAM`, value type `REG_SZ`.
3. Link the GPO to the computers and wait for the policy refresh, or run `gpupdate /force`.
4. Quit the app and open it again.

### Registry file (test PC)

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

## Verify the policy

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

## Troubleshooting preconfigured sign-in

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

