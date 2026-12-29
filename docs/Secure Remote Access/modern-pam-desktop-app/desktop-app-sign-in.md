---
title: Desktop App Sign-In
deprecated: false
hidden: false
metadata:
  robots: index
---
On the sign-in screen, choose how your account authenticates:

| Method                 | What you enter                          | Notes                                                                                                                                                                     |
| :--------------------- | :-------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Email**              | Email and password                      | If your account requires MFA, the app then asks for the one-time code.                                                                                                     |
| **Access ID** (API key)| Access ID and access key                | The API key's auth method must allow the **SDK** client type, or allow all client types. See below.                                                                      |
| **Alias**              | Alias name                              | The identity provider opens in the system browser and returns to the app.                                                                                                 |
| **SAML**               | Access ID of the SAML auth method       | The identity provider opens in the system browser and returns to the app.                                                                                                 |
| **OIDC**               | Access ID of the OIDC auth method       | The identity provider opens in the system browser and returns to the app.                                                                                                 |
| **LDAP**               | Access ID, username, and password       | Sign-in goes through your Gateway (**Advanced Settings** → **Gateway URL**). The password is never stored or logged.                                                      |
| **Certificate**        | Access ID                               | Opens the system browser so it can present a certificate from your keychain or smart card.                                                                                |

> 📘 Access ID sign-in and the SDK client type
>
> The app signs in through the Akeyless REST API, which reports the client type as `sdk`. In the Akeyless Console, open **Users & Auth Methods** → the API key auth method → **Allowed Client Types**, and either add **SDK** or leave the list empty. Otherwise sign-in fails with `client is not authorized to use sdk`.

SAML, OIDC, alias, and certificate sign-in open in your **system browser**, so an existing session with your identity provider is reused. The browser returns you to the app on `127.0.0.1` (port 17891); you can close the browser tab afterward.

Your organization can also lock the sign-in screen to a single SAML, OIDC, or alias sign-in, so users only click **Sign In**. See [Preconfigured Sign-In with MDM](doc:preconfigured-sign-in-with-mdm).

## Can't reach Akeyless at sign-in

If the app cannot reach Akeyless, the sign-in screen shows a card that names the cause: SSL inspection or an untrusted certificate, DNS, a timeout, or a refused connection. It says what to ask IT for (for example, excluding `*.akeyless.io` from SSL inspection) and offers a report to copy into a ticket, with the raw error under **Technical details**. The check only contacts `*.akeyless.io` hosts and sends nothing else.

## Signing out

Use **Sign out** in the account menu. If your organization deployed a preconfigured sign-in, it applies the next time the sign-in screen opens.
