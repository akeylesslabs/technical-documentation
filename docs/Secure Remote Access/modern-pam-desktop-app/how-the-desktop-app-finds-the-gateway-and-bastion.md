---
title: How the Desktop App Finds the Gateway and Bastion
deprecated: false
hidden: false
metadata:
  robots: index
---
On every **Connect**, the desktop app works out four values from the item and its Gateway: the **Gateway** (`-g`), the **SSH certificate issuer** (`-c`), the **SSH bastion** (`-v`), and the **target** (`-t`). Nothing detected is stored: every connect reads it again.

For a database item, the resulting command looks like this:

```shell
akeyless connect --generate-key -t mysql.internal:3306 -n /team/mysql-dynamic \
  -c /team/ssh-issuer -v bastion.example.com:2222 -g https://gw.example.com \
  --source desktop-app "--tunnel=-L 127.0.0.1:<port>:mysql.internal:3306" --token ***
```

## Gateway

1. **The item's Gateway**: the first Gateway URL in the item's Gateway details that is not an Akeyless SaaS host. Items get it from `--gateway-url` (dynamic secrets) or `--secure-access-gateway` (SSH certificate issuers), which must match a registered `CLUSTER_URL`. If the item names its Gateway only by cluster ID, the app looks it up in the account's Gateway list.
2. **A Gateway entered in the prompt**, for database items that name none.
3. **The certificate issuer's Gateway**, for an item that names none itself (for example, a rotated SSH secret).
4. **The Gateway the bastion came from** (below) takes precedence, because the session setup must go to the Gateway that owns that bastion.

A Gateway typed into the prompt is checked first. An SSH port or wrong port gets: `… doesn't answer as a gateway. Use its configuration port, usually 8000.`

## Certificate issuer

The first of:

1. the item itself, when it is an SSH certificate issuer;
2. the item's Secure Remote Access bastion issuer;
3. a `bastion-issuer:` tag;
4. the Gateway's **Desktop App** default SSH certificate issuer.

With none, Connect stops with `Certificate issuer is not configured for this item`.

**When the user cannot read that issuer**, the app lists the SSH certificate issuers the user can read, account-wide. With one, it signs in to the bastion with that issuer and names the item (`-c <readable issuer> -n <item>`). With several, it asks once per item. With none, installed apps are greyed out.

**Customer fragments.** When the issuer's key is protected by a customer fragment, the app asks a Gateway to sign the certificate (`--gateway-rest-endpoint <gateway>/api`): the issuer's own Gateway, else the item's. Issuers without a fragment sign through Akeyless SaaS.

## SSH bastion

Sources are tried in this order until a candidate **answers on TCP**:

| # | Source                                       | What is read                                                                                                                                  |
| - | :------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------- |
| 1 | The item                                     | `bastion-ssh:` tag, the item's bastion setting, its SSH connector, and the bastion clusters Akeyless publishes for it                         |
| 2 | The item's Gateway                           | The **Allowed SSH URL**, readable by every user allowed to connect to the item on Gateway 5.6.0 and later (older Gateways: Gateway admins only) |
| 3 | The certificate issuer                       | The same fields as source 1                                                                                                                   |
| 4 | The Gateway's host on port 22                | Only if something answers there within 2 seconds                                                                                              |
| 5 | The account's bastion list                   | Only for an item that names no Gateway                                                                                                        |

Rules applied to every candidate:

* **A unified URL names a Gateway, not a bastion.** A value containing `/sra/ssh-config` names the Gateway, which becomes `-g`; the app then asks that Gateway for its Allowed SSH URL.
* **Web ports are not SSH ports.** Ports 80, 443, 8000, 8080, 8443, and 8888 are dropped, except in an address stated as SSH (the Allowed SSH URL, or one you type), which keeps its port, for example a bastion behind a TCP load balancer on 443.
* **The bastion's published port counts only alongside a published SSH URL.** Gateways report port 22 even when nothing is published.
* **Hosts ending in `.local` or containing `.internal.` are not probed.**
* **The first candidate that answers wins.** If none answers, Connect reports, for example, `Cannot reach the Modern PAM bastion at host:port … connect to the VPN`.
* **Nothing found means a prompt** for the SSH bastion address (`host:port`), for this connect only.

## Target

* **Databases:** the item's Secure Remote Access host (`host:port`).
* **SSH:** `user@host`, from the item's host and SSH user, tags, or **Connection options**. With no host, the app stops with an error; it never connects to the bastion itself.
* **Kubernetes:** `namespace@cluster-endpoint`. See [Kubernetes in the Desktop App](doc:kubernetes-in-the-desktop-app).

## When a prompt appears

| Prompt                         | Appears when                                                                                         | Asks for                                                                      |
| :----------------------------- | :--------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------- |
| **Connect details**            | A database item names no Gateway, or the user's rules require a justification                        | Gateway URL (configuration port, usually 8000); justification                 |
| **SSH bastion address**        | No source produced a usable bastion: usually a Gateway older than 5.6.0 and a user without Gateway admin | `host:port`                                                                |
| **Gateway URL**                | A typed Gateway does not answer, or nothing gives a bastion and no Gateway is known                  | Gateway URL                                                                   |
| **Web Access URL**             | A browser connect with no Secure Web Access URL and several published web bastions                   | One of the listed URLs, or your own                                           |
| **Choose a certificate issuer** | The user cannot read the item's issuer and can read several other SSH issuers                        | Which issuer signs in to the bastion; remembered for the item                 |
| **Approval needed**            | The user's rule on the item is **Request access** only                                               | A reason and a duration (15 minutes to 24 hours); sends the request           |

With Gateway 5.6.0 or later and the [admin setup](doc:desktop-app-admin-setup) complete, users see only the justification and approval prompts their rules call for.

## Ports used on the user's computer

| Port                       | Purpose                                                                              |
| :------------------------- | :----------------------------------------------------------------------------------- |
| `127.0.0.1:20000–39999`    | Local relays for database, Kubernetes, VS Code, and RDP sessions                     |
| `127.0.0.1` (one-time)     | A one-time page that launches a browser web session (60 seconds)                     |
| `127.0.0.1:17891`          | SAML, OIDC, alias, and certificate sign-in return to the app here from the browser   |
