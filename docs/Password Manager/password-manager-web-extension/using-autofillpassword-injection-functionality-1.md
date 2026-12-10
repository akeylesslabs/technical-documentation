---
title: Using Autofill / Password Injection
---
With `Autofill` enabled in **Settings**, the extension offers your vault credentials directly on the pages where you need them.

## The suggestion popup

Select a username, email, password or OTP field and a small Akeyless icon appears inside it. Select the icon to open a popup listing the vault credentials whose `Website URLs` match the current domain.

Choose one and the extension fills the form.

## What the popup can do

| Action | Where it appears |
|---|---|
| **Fill a credential** | Any matching login form |
| **Generate a strong password** | Signup and password-change forms |
| **Fill a one-time code** | When the item has an OTP authenticator configured |
| Launch | Opens the site and signs in — see [Launch](https://docs.akeyless.io/docs/web-extension-launch) |

## Matching

Credentials are matched to the page by domain, using the `Website URLs` on the item. If a credential does not appear, confirm the item has a URL for that site.

## Decoy fields

Some sites plant hidden fields to catch automated form fillers. The extension detects and skips them, so your credentials are not written into a trap field.

## Sites that turn autocomplete off

Some login forms set `autocomplete="off"` on the username or user ID. The extension still shows the icon in that field and can fill it. It looks at the field type, name, id, label, placeholder, and which text field sits immediately before the password.

Hidden fields that a site adds to trap fillers are still skipped. See **Decoy fields** above.

When automatic detection picks the wrong field, an account administrator can name the fields with a [site field mapping](https://docs.akeyless.io/docs/web-extension-site-field-mappings). Every site without a mapping keeps filling on its own.

## Turning it off

Autofill follows your account's default on first sign-in. Changing the toggle in **Settings** overrides the account default from then on, on that browser.

## Related

- [Launch: Open a Site Already Signed In](https://docs.akeyless.io/docs/web-extension-launch)
- [Prompt to Save Password](https://docs.akeyless.io/docs/web-extension-save-prompt)
- [Extension Settings](https://docs.akeyless.io/docs/web-extension-settings)
- [Site field mappings](https://docs.akeyless.io/docs/web-extension-site-field-mappings)
