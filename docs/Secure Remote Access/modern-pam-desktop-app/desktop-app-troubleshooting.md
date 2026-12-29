---
title: Desktop App Troubleshooting
deprecated: false
hidden: false
metadata:
  robots: index
---
## Users

| Symptom                                                                  | Cause                                                                                           | Fix                                                                                                                       |
| :----------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------ |
| An installed app is greyed out: **Needs read on the certificate issuer** | The user's role cannot read the item's SSH certificate issuer, or another issuer the bastion trusts | Use a browser, or have an admin add Read on the issuer ([Desktop App Admin Setup](doc:desktop-app-admin-setup))          |
| A remote desktop app or the Azure CLI is greyed out: **Needs read on the item** | The user's role cannot read the item                                                     | Use a browser, or have an admin add Read on the item                                                                      |
| VS Code is greyed out: **Opens SSH certificate items only**              | The item signs in with a password or key the bastion holds                                       | Use a terminal or a browser                                                                                               |
| **Approval needed**, or "already waiting for approval"                   | The user's rule allows only access requests, and the request is not approved yet                 | Send the request; an approver approves it under **Access Requests**; then click **Connect** again                       |
| The app asks which certificate issuer to use                             | The user can read more than one SSH issuer                                                       | Choose the one your admin set up for the bastion. To change it later, use **Change** in the connect drawer.             |
| A prompt asks for an **SSH bastion address**                             | The Gateway is older than 5.6.0, or has no Allowed SSH URL                                       | Upgrade the Gateway and set its Allowed SSH URL. Meanwhile, enter `host:port`.                                            |
| `Failed to get ssh cert issuer access creds … 401`                       | The user's role has no Read on the issuer                                                        | Add Read on the issuer's exact path                                                                                       |
| `client is not authorized to use sdk` at sign-in                         | The API key's auth method does not allow the SDK client type                                     | Allow **SDK** in the auth method's **Allowed Client Types**, or leave the list empty                                      |
| A card says the app cannot reach Akeyless                                | SSL inspection, DNS, a timeout, or a firewall                                                    | Follow the card. Ask IT to exclude `*.akeyless.io` from SSL inspection; copy the card's report into the ticket.          |
| A browser page says "static credentials have expired"                    | An access ID sign-in from an older app version                                                   | Sign out and sign in again                                                                                                |
| Only browsers are listed                                                 | The Mac App Store build has no Akeyless CLI                                                       | Install the `.pkg` from [artifacts.akeyless.io](https://artifacts.akeyless.io/#sra-desktop)                              |
| **Connect** times out                                                    | A port between the computer and the Gateway or SSH bastion is closed                             | Check the VPN or firewall; test with `nc -vz host port`                                                                   |
| `Cannot reach the Modern PAM bastion at host:port from this machine`     | A bastion is published, but nothing answers from here                                            | VPN or firewall                                                                                                           |
| `No SSH bastion is published for this target`                            | Nothing published an SSH port, often a Gateway behind an HTTP(S) load balancer                   | Set the Gateway's Allowed SSH URL, or use a browser                                                                       |
| `The bastion's SSH host key ([host]:port) is not the one this computer saved…` | The bastion presents a different host key: it was rebuilt, or something else answers at that address | If the bastion was rebuilt, run `ssh-keygen -R '[host]:port'` and connect again. Otherwise, find out why first.  |
| A Kubernetes app does not show the new cluster                           | The app reads new kubeconfig files only when it starts                                           | Quit the Kubernetes app and click **Connect** again                                                                       |
| Windows App asks for the password (macOS)                                | Accessibility is not allowed for the Modern PAM App                                               | Paste the password from the clipboard, or allow the app in **System Settings** → **Privacy & Security** → **Accessibility** |
| VS Code Connect stops at the first step                                  | The Remote - SSH extension is not installed                                                       | Install `ms-vscode-remote.remote-ssh` and connect again                                                                   |
| A browser session shows "Your session is terminated" right after it connects | The page opened in a hidden or zero-size window                                              | Open it in a visible browser window                                                                                       |

## Admins

| Symptom                                                                                          | Cause                                                                                                         | Fix                                                                                                          |
| :----------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------ | :----------------------------------------------------------------------------------------------------------- |
| `Failed to configure remote server: invalid character 'p' after top-level value`                 | Gateway **Allowed URLs** points at the web bastion, so session setup is posted there                           | Set Allowed URLs to the Gateway's own URL, and set `REMOTE_ACCESS_WEB_SERVICE_INTERNAL_URL` so the Gateway serves `/sra/web-client` |
| Database connect waits, then `The bastion tunnel did not come up on 127.0.0.1:<port> within 60s` | The bastion address is wrong (for example, the Gateway host's own sshd), or the bastion cannot reach the Gateway's public URL | Check the Allowed SSH URL. Make sure the bastion can reach `CLUSTER_URL` (allow the Gateway host's own IP in the firewall). |
| `invalid gateway url` when creating an issuer or dynamic secret                                  | The Gateway has no `CLUSTER_URL`, or the URL does not match it                                                | Set `CLUSTER_URL`, restart, and check that `akeyless list-gateways` shows the cluster with its URL         |
| The app asks for a Gateway URL on every database connect                                         | The item has no Gateway                                                                                       | Create or update the item with `--gateway-url <CLUSTER_URL>`                                                 |
| Bastion container restarting: `peer authentication failed for user "akeyless"`                   | One bastion container in combined mode, as root                                                               | Two containers: `ssh-proxy` as root and privileged, `web` as the image user                                 |
| SSH connects to the bastion instead of the target, or `connection refused` on port 9900          | The issuer has no host                                                                                        | Give the item a Secure Remote Access host                                                                    |
| MongoDB session ends with a `changeOwnPassword` message                                          | The dynamic secret's roles cannot change their own password                                                    | Add a role with the `changeOwnPassword` action                                                               |
| `This SQL Server has no master.dbo.akeyless_set_session_password procedure…`                     | The helper procedure is not installed                                                                         | Install it once as a sysadmin ([Databases in the Desktop App](doc:databases-in-the-desktop-app))            |
| `This item's session logins may not run master.dbo.akeyless_set_session_password`                | The creation statements do not `GRANT EXECUTE`                                                                 | Update the statements, passing every other setting too                                                       |
| `MySQL target: missing db name`                                                                  | `target create db --db-type mysql` needs a database                                                            | Add `--db-name mysql`                                                                                        |
| `undefined option --secure-access-db-name` for Oracle                                            | Oracle dynamic secrets take no database name                                                                  | Leave it out; tag the item `db:<service name>`                                                               |
| `unsupported producer type "oracle"` from `akeyless connect`                                     | The bastion has no command-line support for Oracle                                                            | Open Oracle items in a browser                                                                               |
| Oracle in a browser: "Your session is terminated", `missing db name`                             | The item names no Oracle service                                                                              | Tag the item `db:<service name>`                                                                             |
| RDP dynamic secret: `Failed to connect to WinRM server … timed out`                              | The Gateway cannot reach the Windows host on TCP 5985                                                         | Open 5985 from the Gateway and 3389 from the bastion; check WinRM ([RDP in the Desktop App](doc:rdp-in-the-desktop-app)) |
| `customer fragment … is required for this operation but not available`                           | The issuer's key uses a customer fragment and no Gateway with it could sign                                    | Make sure the issuer's or item's Gateway holds the fragment                                                  |

## Useful checks

```shell
GW=https://gw.example.com
for u in /status /config/sra /sra/ssh-config /sra/web-client/; do
  printf "%-18s %s\n" $u "$(curl -s -m 8 -o /dev/null -w '%{http_code}' $GW$u)"
done
# Expected: /status 200   /config/sra 401   /sra/ssh-config 405   /sra/web-client/ 400

printf '' | nc -w 3 bastion.example.com 2222 | head -c 20; echo   # SSH-2.0-Go means the Akeyless bastion
akeyless gateway get remote-access -u $GW --json
akeyless list-sra-bastions --json
```

`401` from `/config/sra` and `405` from `/sra/ssh-config` are normal from `curl`: the first needs a token, and the second accepts only the CLI's `POST`.
