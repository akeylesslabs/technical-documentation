---
title: Site field mappings
---
Some login pages name their fields in a way automatic detection misses: a member number, a user ID, or a form that does not look like a standard username field. An account administrator can name the fields for that site. Every signed-in user of the account receives the mapping. Nobody sets it up on their own browser.

A mapping overrides automatic detection only for the fields you name. Leave a field blank, or use a selector that matches nothing on the page, and that field stays on automatic detection. Sites with no mapping still fill as before.

Sites that set `autocomplete="off"` are already filled without a mapping. See [Using Autofill / Password Injection](https://docs.akeyless.io/docs/using-autofillpassword-injection-functionality-1).

## Who can edit them

Account administrators. The same list is in the extension and in the web console. An edit or a delete in one place shows up in the other.

| Where | How to open it |
|---|---|
| **Web extension** | **Settings → Site field mappings** |
| **Web console** | **Settings → Web extension configuration → Manage site field mappings** |

The desktop app and the mobile app do not have this screen. Filling there stays on automatic detection.

A mapping is for the site, not for one password item.

## Create a mapping

In the extension, select **New**. In the web console, select **New mapping**. The editor is titled **New site mapping**.

| Field | Required | What to enter |
|---|---|---|
| **Mapping name** | No | A label for the list, such as `COCC banking` |
| **Domain or URL** | Yes | Where the mapping applies |
| **Username** | At least one of these four | CSS selector for the user ID or username field, such as `#userId` |
| **Password** | | CSS selector for the password field, such as `input[type='password']` |
| **One-time code** | | CSS selector for the one-time-password field, such as `input[name='otp']` |
| **Submit** | | CSS selector for the button the extension presses after filling, such as `button[type='submit']` |

Select **Create** in the extension, or **Create mapping** in the console. The extension picks up a new or changed mapping shortly after it is saved, and again the next time the browser starts. Users do not install anything.

An account can hold up to 100 mappings.

## Domain or URL

| Pattern | Matches |
|---|---|
| `bank.example.com` | That host only |
| `*.example.com` | Subdomains, such as `login.example.com`. It does not match `example.com` itself |
| `https://bank.example.com/app/login` | That host, on that path and on paths under it |
| `localhost` or `127.0.0.1` | Local testing. `http://` is accepted only for these two hosts |

When more than one mapping matches a page, the extension uses the most specific one. A URL prefix wins over an exact host, and an exact host wins over a wildcard.

## What changes on the page

On a matching page, the Akeyless icon appears on the fields the mapping found. Choosing a credential fills those fields. Hidden decoy fields are still skipped, even if a selector would otherwise land on one.

## Edit or delete

Open the mapping from the list.

- **Save** in the extension, or **Save changes** in the console, stores the change for every signed-in user of the account.
- **Delete mapping** in the extension, or **Delete** in the console, removes it. That site goes back to automatic detection.

## Related

- [Using Autofill / Password Injection](https://docs.akeyless.io/docs/using-autofillpassword-injection-functionality-1)
- [Extension Settings](https://docs.akeyless.io/docs/web-extension-settings)
- [Site field mappings in the web console](https://docs.akeyless.io/docs/pwm-console-site-field-mappings)
- [Web Console Settings](https://docs.akeyless.io/docs/pwm-console-settings)
