---
title: Connect from the Desktop App
deprecated: false
hidden: false
metadata:
  robots: index
---
## Connect to an item

1. Find the item with search, filters, or favorites, and click it.
2. If the item has more than one permission profile, choose one.
3. Under **Connection options**, set any options the item needs (see below).
4. Under **Open with**, choose an app. The app you last used for that kind of item is preselected.
5. Click **Connect**.

If your access rule requires a justification, the app asks for one first. If your rule only lets you request access, Connect sends a request instead (see [Justification and access requests](#justification-and-access-requests)).

## Apps you can open

Under **Open with**, the app offers the apps that fit the item.

<Cards columns={2}>
  <Card title="Akeyless Secure Window" icon="fa-window-maximize">
    An in-app, incognito window. Databases also offer **Web console** and **SQL terminal**; Kubernetes clusters open a `kubectl` console.

    **Needs:** access to the item
  </Card>

  <Card title="Browser" icon="fa-globe" href="/docs/web-apps-and-cloud-consoles-in-the-desktop-app">
    Chrome, Edge, Firefox, Brave, Safari, Arc, Vivaldi, Opera, Opera GX, Zen, LibreWolf

    **Needs:** access to the item
  </Card>

  <Card title="Terminals" icon="fa-terminal" href="/docs/ssh-and-vs-code-in-the-desktop-app">
    macOS: Terminal, iTerm, Warp, Ghostty, kitty, WezTerm, Alacritty. Windows: Windows Terminal, Command Prompt, WezTerm, Alacritty

    **Needs:** access, plus **Read** on an SSH certificate issuer
  </Card>

  <Card title="Database apps" icon="fa-database" href="/docs/databases-in-the-desktop-app">
    DBeaver, TablePlus, Sequel Ace, Postico, MongoDB Compass, HeidiSQL, SQL Server Management Studio, and `mysql`, `psql`, `pgcli`, `mongosh`, `sqlcmd`

    **Needs:** access, plus **Read** on an SSH certificate issuer
  </Card>

  <Card title="Kubernetes apps" icon="fa-dharmachakra" href="/docs/kubernetes-in-the-desktop-app">
    Lens, OpenLens, Freelens, Headlamp, and `k9s` and `kubectl` in a terminal

    **Needs:** access, plus **Read** on an SSH certificate issuer
  </Card>

  <Card title="Code editors" icon="fa-code" href="/docs/ssh-and-vs-code-in-the-desktop-app">
    Visual Studio Code, Cursor, Windsurf, VSCodium, with Remote - SSH to the host

    **Needs:** access, plus **Read** on the item's SSH certificate issuer
  </Card>

  <Card title="Remote desktop apps" icon="fa-desktop" href="/docs/rdp-in-the-desktop-app">
    Windows App (macOS and Windows), Remote Desktop Connection (Windows)

    **Needs:** access, plus **Read** on the RDP item
  </Card>
</Cards>

Browsers and the Secure Window open through the web bastion. Every other app opens already connected, through the SSH bastion. Click a card for details on that item type.

An app shown greyed out says why under its name:

* **Needs read on the certificate issuer**: ask your admin for Read on the SSH certificate issuer. The browser still works.
* **Needs read on the item**: remote desktop apps and the Azure CLI need Read on the item. The browser still works.

## Connection options

The connect drawer shows **Connection options** only when an option applies to the chosen profile. The options match the Modern PAM portal.

| Option | What it does |
| :----- | :----------- |
| **Host** and **Add custom target** | *SSH and RDP.* Choose one of the profile's hosts, or add a host of your own with an optional user. Custom targets are kept on this computer. Profiles with a host restriction offer only their allowed hosts. |
| **SSH user** | *SSH.* Pre-filled from the profile or its issuer. Required, unless the issuer takes the user from your sign-in. |
| **Extra SSH arguments** | *SSH.* Optional arguments for the connection to the target. |
| **Namespace** | *Kubernetes.* Choose an allowed namespace, or type one when any namespace is allowed. |
| **Open as** | *AWS.* **AWS console** in a browser, or **AWS CLI** in a terminal with the item's region. |
| **Certificate issuer for apps and terminals** | *When you can read more than one issuer.* Shows the issuer in use, with **Change** to pick another. |

**Connect** is disabled, with the reason under the profile's details, when the profile is **locked by another user**, its producer or rotator is in a **failed or warning** state, or it is an **Azure profile that blocks concurrent connections** while it is in use.

## Justification and access requests

What **Connect** does depends on your Secure Remote Access rules on the item, the same as in the Modern PAM portal:

| Your rules on the item | What **Connect** does |
| :--------------------- | :-------------------- |
| **Allow access** | Connects |
| **Justify access only** | Asks for a reason, then connects |
| **Request access** | Sends an access request (see below) |
| **Request access** and **Allow access** | Connects |

Rules from all your roles add up. **Justify access only** asks for a reason even when another role allows access.

**Justification.** The reason is saved with the session's audit record. The app asks on every Connect.

**Access requests.** The request appears in the Akeyless Console under **Access Requests**. After an approver approves it, **Connect** opens the item as usual for the approved time. While a request is pending, the item shows **Pending approval · requested** with the time, and the button reads **Resend request**. Connecting again while a request waits says so.

## Choosing a certificate issuer

Installed apps need an SSH certificate issuer the user can read. If the user can read more than one, the app asks once per item and remembers the choice. To change it, use **Change** next to **Certificate issuer for apps and terminals** in the connect drawer.

## Live sessions and the menu bar panel

Open sessions appear in the menu bar (macOS) or system tray (Windows) panel, and under **Live sessions** in the app's sidebar while any session is live.

* **Elapsed / Time left**: switch the session clock. **Time left** counts down to each session's time limit and turns amber under 5 minutes.
* **Click a session** to bring up the window it runs in.
* **Disconnect** ends a session. Sessions also end on their own shortly after the client closes.
* **Open app** opens the main window on **Live sessions**.

Closing the main window keeps the app and its sessions running in the menu bar or tray. Quitting ends the sessions the app holds.

