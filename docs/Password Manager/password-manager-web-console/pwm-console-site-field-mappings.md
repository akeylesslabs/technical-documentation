---
title: Site field mappings
---
Account administrators set this in the web console. It tells the browser extension which fields to fill on a login page that automatic detection gets wrong, such as a member number or a user ID. Every signed-in user of the account receives the mapping. They do not set it up themselves.

Open **Settings → Web extension configuration → Manage site field mappings**. Only account administrators see that card.

The same list is in the browser extension under **Settings → Site field mappings**. An edit or a delete in either place shows up in the other. See also [Site field mappings in the extension](https://docs.akeyless.io/docs/web-extension-site-field-mappings).

A mapping overrides automatic detection only for the fields you name. Leave a field blank, or use a selector that matches nothing on the page, and that field stays on automatic detection. Sites with no mapping still fill as before.

Sites that set `autocomplete="off"` are already filled without a mapping.

The desktop app and the mobile app do not have this screen. Filling there stays on automatic detection. A mapping is for the site, not for one password item.

## Create a mapping

Select **New mapping**. The editor is titled **New site mapping**.

| Field | Required | What to enter |
|---|---|---|
| **Mapping name** | No | A label for the list, such as `COCC banking` |
| **Domain or URL** | Yes | Where the mapping applies |
| **Username** | At least one of these four | CSS selector for the user ID or username field, such as `#userId` |
| **Password** | | CSS selector for the password field, such as `input[type='password']` |
| **One-time code** | | CSS selector for the one-time-password field, such as `input[name='otp']` |
| **Submit** | | CSS selector for the button the extension presses after filling, such as `button[type='submit']` |

Select **Create mapping**. The extension picks up a new or changed mapping shortly after it is saved, and again the next time the browser starts. Users do not install anything.

An account can hold up to 100 mappings.

## Domain or URL

| Pattern | Matches |
|---|---|
| `bank.example.com` | That host only |
| `*.example.com` | Subdomains, such as `login.example.com`. It does not match `example.com` itself |
| `https://bank.example.com/app/login` | That host, on that path and on paths under it |
| `localhost` or `127.0.0.1` | Local testing. `http://` is accepted only for these two hosts |

When more than one mapping matches a page, the extension uses the most specific one. A URL prefix wins over an exact host, and an exact host wins over a wildcard.

## What users see

On a matching page, the Akeyless icon appears on the fields the mapping found. Choosing a credential fills those fields. Hidden decoy fields are still skipped, even if a selector would otherwise land on one.

## Edit or delete

Open the mapping from the list.

- **Save changes** stores the change for every signed-in user of the account.
- **Delete** removes it. That site goes back to automatic detection.

## Related

- [Settings](https://docs.akeyless.io/docs/pwm-console-settings)
- [Site field mappings in the extension](https://docs.akeyless.io/docs/web-extension-site-field-mappings)
- [Using Autofill / Password Injection](https://docs.akeyless.io/docs/using-autofillpassword-injection-functionality-1)
