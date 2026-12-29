---
title: Desktop App Security
deprecated: false
hidden: false
metadata:
  robots: index
---
## What the app never sees

* **Browser, terminal, database, Kubernetes, and VS Code sessions never fetch a secret.** The bastion signs in to the target; the app works with the Secure Remote Access permission alone. The app's web interface never reads a secret value.
* **Database one-time passwords** exist only in the app's native process, the bastion's console, and the client they are handed to. Command-line clients get them through an environment variable, a pipe, or a self-deleting file readable only by the user, never as a command-line argument.
* **Kubernetes kubeconfig files** written by the app point at a local relay and hold no credentials.
* **Web sessions** are launched by posting a form from a one-time page, not by putting credentials in a URL.

## When the app reads credentials

Two routes need the item's own credentials, and both require **Read** on the item, which already lets the user see the secret in the Console:

* **RDP in a remote desktop app.** The password is handed to the RDP app for the session. For Windows App it goes on the clipboard, cleared after 90 seconds unless something else was copied (on macOS, the app can type it in through Accessibility instead). For Remote Desktop Connection it goes into Credential Manager, deleted after 90 seconds and when the session ends. The `.rdp` file never holds it.
* **Azure CLI.** The app signs in `az` with the service principal's secret, using a configuration folder of its own. When the shell exits, the app runs `az logout` and deletes that folder.

## Certificates and host keys

* Installed apps sign in to the SSH bastion with a **short-lived certificate** (the issuer's TTL), issued only to users with Read on the issuer.
* The bastion's host key is trusted on first use and saved to `~/.ssh/known_hosts`. A key that later changes is **refused**, never silently accepted.

## Preconfigured sign-in

* MDM policies contain identifiers (access IDs and alias names), not passwords or keys.
* On macOS, the app uses only values forced by a configuration profile. On Windows, it reads only `HKEY_LOCAL_MACHINE`, which a standard user cannot write.
* The preconfigured message is shown as plain text, never as HTML or a link.

## Recommended production settings

* **Least privilege.** Connecting needs only a Secure Remote Access rule (plus Read on one SSH issuer for installed apps). Do not grant Read, Create, Update, or Delete on items to users who only connect.
* **Two issuers.** If users must not read the issuer that signs in to the targets, give them Read on a bastion-only issuer instead ([Desktop App Admin Setup](doc:desktop-app-admin-setup)).
* **Gateway admins.** In `ALLOWED_ACCESS_PERMISSIONS`, list only the auth methods that manage the Gateway, with sub-claims and the narrowest permissions. Users who only connect do not need to be listed on Gateway 5.6.0 and later.
* **TLS.** Put the Gateway and web bastion behind TLS. Over plain HTTP, the sign-in token the app sends to the Gateway can be read on the networks it crosses.
* **Network exposure.** Publish only the Gateway, SSH bastion, and web bastion ports to users. Keep targets, the cache, the Gateway's internal API, and the bastion's control port (9900) internal.
* **SQL Server helper.** The helper procedure changes only the caller's own password, refuses anything but non-sysadmin `tmp_…` logins, and gets its power from a certificate signature rather than from the session logins.
