---
title: Apple Watch
deprecated: false
hidden: false
metadata:
  robots: index
---
Keep chosen **Personal** passwords on your Apple Watch and view them, with their 2FA codes,
even when your iPhone isn't nearby.

## Requirements

| What | Requirement |
|---|---|
| **iPhone app** | Version 1.0.38 or later, on iOS 15.0 or later |
| **Apple Watch** | watchOS 10.0 or later, paired with your iPhone |
| **Watch passcode** | Required. Without a passcode, the watch can't save logins |

Apple Watch is not available with the Android app.

## Install the watch app

1. Install or update [Akeyless Password Manager](https://apps.apple.com/app/akeyless-password-manager/id6821884962) on your iPhone.
2. Open the **Watch** app on your iPhone and go to **My Watch**.
3. Under **Available Apps**, tap **Install** next to Akeyless. If it's already listed as
   installed, skip this step.

You don't sign in on the watch. It receives only the logins you choose on your iPhone.

## Add a password to your watch

1. On your iPhone, go to your **Personal** passwords.
2. Swipe a password and tap **Watch**.

Changes to that password reach the watch after your iPhone syncs.

The **Watch** option appears only when a watch is paired and the Akeyless watch app is
installed on it. Corporate items and other item types can't be added.

## Use Akeyless on your watch

The home screen shows your passwords, up to five favorites, recently added logins,
**Security Health** and **Settings**.

| To | Do this |
|---|---|
| Find a login | Tap **Passwords**, then search by name, username or website |
| See a password | Open the login and tap **Show password** |
| Type a password elsewhere | On the password screen, tap **Spell it out** to see it one character at a time |
| Get a 2FA code | Open the login. The current code appears under **2FA code** |

A shown password hides after 10 seconds, or when you lower your wrist. To change the time to
5, 20 or 30 seconds, go to **Settings** → **Hide password** on the watch.

The watch is for viewing only. To create or edit a login, use your iPhone.

## Security Health

**Security Health** on the watch covers the logins stored on the watch. It shows a protection
score and the number of logins that:

- Use the same password as another login in your Personal vault
- Haven't changed in more than 90 days
- Have a leaked password
- Have a one-time password (OTP)

## Remove passwords from your watch

| To remove | Do this |
|---|---|
| One password | On your iPhone, swipe the password and tap **Unwatch** |
| All passwords, from the iPhone | Go to **More** → **Settings** → **Apple Watch** and tap **Remove all** |
| All passwords, from the watch | On the watch, go to **Settings** → **Sign out**, with your iPhone nearby |

Removing a password from your watch doesn't delete it from your vault.

<Callout icon="🚧" theme="warn">
  **Before you lend or give away your watch or iPhone**

  Signing out of the iPhone app is not a way to remove passwords from your watch. Use
  **Remove all** on your iPhone, and check that the watch list is empty.

  If you sign out on the watch while your iPhone isn't reachable, the passwords can be sent to
  the watch again later. Use **Remove all** on your iPhone too.
</Callout>

## How your passwords are protected

- Passwords and 2FA secrets are stored in the watch keychain.
- They can be read only while the watch is unlocked.
- They aren't backed up or moved to another device.
- If you turn off the watch passcode, watchOS deletes them.

Anyone who can use your unlocked watch can see the passwords stored on it.

## Related

- [Password Manager Mobile Application](https://docs.akeyless.io/docs/password-manager-mobile)
- [Mobile Settings](https://docs.akeyless.io/docs/pwm-mobile-settings)
- [Security and Privacy](https://docs.akeyless.io/docs/pwm-mobile-security)
