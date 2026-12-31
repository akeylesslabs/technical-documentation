---
title: Desktop App Troubleshooting
deprecated: false
hidden: false
metadata:
  robots: index
---
## Users

| Symptom | Cause and fix |
| :------ | :------------ |
| An installed app is greyed out: **Needs read on the certificate issuer** | The user's role cannot read the item's SSH certificate issuer, or another issuer the bastion trusts. **Fix:** Use a browser, or have an admin add Read on the issuer ([Desktop App Admin Setup](doc:desktop-app-admin-setup)). |
| A remote desktop app or the Azure CLI is greyed out: **Needs read on the item** | The user's role cannot read the item. **Fix:** Use a browser, or have an admin add Read on the item. |
| VS Code is greyed out: **Opens SSH certificate items only** | The item signs in with a password or key the bastion holds. **Fix:** Use a terminal or a browser. |
| **Approval needed**, or "already waiting for approval" | The user's rule allows only access requests, and the request is not approved yet. **Fix:** Send the request; an approver approves it under **Access Requests**; then click **Connect** again. |
| The app asks which certificate issuer to use | The user can read more than one SSH issuer. **Fix:** Choose the one your admin set up for the bastion. To change it later, use **Change** in the connect drawer. |
| A prompt asks for an **SSH bastion address** | The Gateway is older than 5.6.0, or has no Allowed SSH URL. **Fix:** Upgrade the Gateway and set its Allowed SSH URL. Meanwhile, enter `host:port`. |
| `Failed to get ssh cert issuer access creds … 401` | The user's role has no Read on the issuer. **Fix:** Add Read on the issuer's exact path. |
| `client is not authorized to use sdk` at sign-in | The API key's auth method does not allow the SDK client type. **Fix:** Allow **SDK** in the auth method's **Allowed Client Types**, or leave the list empty. |
| A card says the app cannot reach Akeyless | SSL inspection, DNS, a timeout, or a firewall. **Fix:** Follow the card. Ask IT to exclude `*.akeyless.io` from SSL inspection; copy the card's report into the ticket. |
| **Connect** times out | A port between the computer and the Gateway or SSH bastion is closed. **Fix:** Check the VPN or firewall; test with `nc -vz host port`. |
| `Cannot reach the Modern PAM bastion at host:port from this machine` | A bastion is published, but nothing answers from here. **Fix:** VPN or firewall. |
| `No SSH bastion is published for this target` | Nothing published an SSH port, often a Gateway behind an HTTP(S) load balancer. **Fix:** Set the Gateway's Allowed SSH URL, or use a browser. |
| `The bastion's SSH host key ([host]:port) is not the one this computer saved…` | The bastion presents a different host key: it was rebuilt, or something else answers at that address. **Fix:** If the bastion was rebuilt, run `ssh-keygen -R '[host]:port'` and connect again. Otherwise, find out why first. |
| A Kubernetes app does not show the new cluster | The app reads new kubeconfig files only when it starts. **Fix:** Quit the Kubernetes app and click **Connect** again. |
| Windows App asks for the password (macOS) | Accessibility is not allowed for the Modern PAM App. **Fix:** Paste the password from the clipboard, or allow the app in **System Settings** → **Privacy & Security** → **Accessibility**. |
| VS Code Connect stops at the first step | The Remote - SSH extension is not installed. **Fix:** Install `ms-vscode-remote.remote-ssh` and connect again. |

## Admins

| Symptom | Cause and fix |
| :------ | :------------ |
| `Failed to configure remote server: invalid character 'p' after top-level value` | Gateway **Allowed URLs** points at the web bastion. **Fix:** Set Allowed URLs to the Gateway's own URL ([Desktop App Admin Setup](doc:desktop-app-admin-setup)). |
| `invalid gateway url` when creating an issuer or dynamic secret | The Gateway has no `CLUSTER_URL`, or the URL does not match it. **Fix:** Set `CLUSTER_URL`, restart, and check that `akeyless list-gateways` shows the cluster with its URL. |
| The app asks for a Gateway URL on every database connect | The item has no Gateway. **Fix:** Create or update the item with `--gateway-url <CLUSTER_URL>`. |
| MongoDB session ends with a `changeOwnPassword` message | The dynamic secret's roles cannot change their own password. **Fix:** Add a role with the `changeOwnPassword` action. |
| `This SQL Server has no master.dbo.akeyless_set_session_password procedure…` | The helper procedure is not installed. **Fix:** Install it once as a sysadmin ([Databases in the Desktop App](doc:databases-in-the-desktop-app)). |
| `This item's session logins may not run master.dbo.akeyless_set_session_password` | The creation statements do not `GRANT EXECUTE`. **Fix:** Update the statements, passing every other setting too. |
| Oracle in a browser: "Your session is terminated", `missing db name` | The item names no Oracle service. **Fix:** Tag the item `db:<service name>`. |
| RDP dynamic secret: `Failed to connect to WinRM server … timed out` | The Gateway cannot reach the Windows host on the WinRM port of the target: TCP 5986 (HTTPS, default) or 5985 (HTTP). **Fix:** Open that port from the Gateway and 3389 from the bastion; check the WinRM listener ([RDP in the Desktop App](doc:rdp-in-the-desktop-app)). |
