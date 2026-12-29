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

If your access rule requires a justification, the app asks for one first. If your rule only lets you request access, Connect sends a request instead (see [Justification and access requests](#justification-and-access-requests)). Nothing else is asked: the first time you reach a bastion, the app trusts and saves the bastion's SSH host key.

## Apps you can open

| Route                     | Apps                                                                                                                                                                                                                                                           | How it works                                                                                                                                                  | What the user needs                                                                                                               |
| :------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------------------------------------------- |
| **Akeyless Secure Window** | An in-app, incognito window                                                                                                                                                                                                                                   | Opens the web session inside the app. For databases it offers **Web console** and **SQL terminal**; a Kubernetes cluster opens its `kubectl` console             | **Allow access** on the item                                                                                                      |
| **Browser**               | Chrome, Edge, Firefox, Brave, Safari, Arc, Vivaldi, Opera, Opera GX, Zen, LibreWolf                                                                                                                                                                            | The Gateway's web bastion opens the session, as in the Modern PAM portal                                                                                      | **Allow access** on the item                                                                                                      |
| **Terminals**             | macOS: Terminal, iTerm, Warp, Ghostty, kitty, WezTerm, Alacritty. Windows: Windows Terminal, Command Prompt, WezTerm, Alacritty                                                                                                                                 | The bundled Akeyless CLI (`akeyless connect`) opens an SSH session through the SSH bastion                                                                    | **Allow access**, plus **Read** on an SSH certificate issuer the bastion trusts                                                   |
| **Database apps**         | DBeaver, TablePlus, Sequel Ace, Postico, MongoDB Compass, HeidiSQL, SQL Server Management Studio, and your own `mysql`, `psql`, `pgcli`, `mongosh`, and `sqlcmd` in a terminal                                                                                    | A local tunnel through the SSH bastion; the client opens already connected                                                                                    | Same as terminals                                                                                                                 |
| **Kubernetes apps**       | Lens, OpenLens, Freelens, Headlamp, and your own `k9s` and `kubectl` in a terminal                                                                                                                                                                             | A local tunnel to a `kubectl proxy` that the bastion runs with the item's credentials                                                                         | Same as terminals                                                                                                                 |
| **Code editors**          | Visual Studio Code, Cursor, Windsurf, VSCodium                                                                                                                                                                                                                  | Remote - SSH through a bastion tunnel to the host                                                                                                             | Same as terminals, on the item's own issuer                                                                                       |
| **Remote desktop apps**   | Windows App (macOS and Windows), Remote Desktop Connection (Windows)                                                                                                                                                                                            | The app reads the item's RDP credentials and hands them to the RDP app for the session                                                                       | **Allow access**, plus **Read** on the RDP item                                                                                   |

An app shown greyed out says why under its name:

* **Needs read on the certificate issuer**: Akeyless issues the SSH certificate these apps sign in with only to users who can read an issuer. The browser still works.
* **Needs read on the item**: remote desktop apps (and the Azure CLI) need the item's own credentials, which Akeyless releases only with Read on the item. The browser still works.

Details per item type:

* [Databases in the Desktop App](doc:databases-in-the-desktop-app)
* [SSH and VS Code in the Desktop App](doc:ssh-and-vs-code-in-the-desktop-app)
* [Kubernetes in the Desktop App](doc:kubernetes-in-the-desktop-app)
* [RDP in the Desktop App](doc:rdp-in-the-desktop-app)
* [Web Apps and Cloud Consoles in the Desktop App](doc:web-apps-and-cloud-consoles-in-the-desktop-app)

## Connection options

The connect drawer shows a **Connection options** section between the profile's details and **Open with**, only when an option applies to the chosen profile. The options match the Modern PAM portal.

| Option                                  | Applies to                                                                 | Description                                                                                                                                                                      |
| :-------------------------------------- | :------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Host** and **Add custom target**      | SSH and RDP profiles                                                       | Choose one of the profile's hosts, or add a custom target: a host of your own, with an optional user. Custom targets are kept on this computer per account and profile. Profiles that enforce a host restriction offer only their allowed hosts. |
| **SSH user**                            | SSH profiles, unless the issuer takes the user from the login              | Pre-filled from the profile, then its issuer, then a custom target's user. Required.                                                                                             |
| **Extra SSH arguments**                 | SSH profiles                                                               | Optional arguments for the SSH connection to the target.                                                                                                                         |
| **Namespace**                           | Kubernetes profiles in dynamic mode with allowed namespaces                | Choose from the list, or type one when any namespace (`*`) is allowed. A single namespace is used without asking.                                                               |
| **Open as: AWS console / AWS CLI**      | AWS profiles that allow both web and CLI and name a bastion issuer         | The AWS console in a browser, or the bastion's AWS CLI terminal with the item's region.                                                                                         |
| **Certificate issuer for apps and terminals** | Users who can read more than one SSH certificate issuer              | Shows the issuer the app signs in to the bastion with, and a **Change** button to pick another.                                                                                  |

**Connect** is disabled, with the reason under the profile's details, when the profile is **locked by another user**, its producer or rotator is in a **failed or warning** state, or it is an **Azure profile that blocks concurrent connections** while it is in use.

## Justification and access requests

Secure Remote Access rules add up across all of a user's roles. The app applies them the same way as the Modern PAM portal and the Akeyless CLI:

| The user's Secure Remote Access rules on the item (all roles combined) | What **Connect** does                                                                                                         |
| :--------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------- |
| **Allow access** only                                                  | Connects with no prompt                                                                                                       |
| **Justify access only**, with or without **Allow access**, and no **Request access** | Asks for a reason, then connects                                                                               |
| **Request access** without **Allow access**                            | Shows **Approval needed**: asks for a reason and a duration (15 minutes to 24 hours), sends a request, and opens nothing yet |
| **Request access** and **Allow access** (with or without **Justify access only**) | Connects with no prompt                                                                                            |

**Justification.** The reason is saved with the session's audit record. Each Connect opens a new session with its own reason, so the app asks every time; it does not save the reason between connects. Opening another client into a database session that is already open does not ask again.

**Access requests.** The request appears in the Akeyless Console under **Access Requests**. After an approver approves it, **Connect** opens the item as usual for the approved time. While a request is pending, the item shows **Pending approval · requested** with the time, and the button reads **Resend request**. Connecting again while a request waits says so.

## Choosing a certificate issuer

Installed apps sign in to the SSH bastion with a short-lived certificate from an SSH certificate issuer the user can read.

* If the user can read the item's own issuer, the app uses it.
* If not, the app looks for another SSH certificate issuer the user can read, account-wide. This supports the **two-issuer** setup, where users read an issuer that only the SSH bastion trusts, and the bastion signs in to the target with the item's issuer ([Desktop App Admin Setup](doc:desktop-app-admin-setup)).
* If the user can read more than one, the app asks once per item and remembers the choice. To change it, use **Change** next to **Certificate issuer for apps and terminals** in the connect drawer.
* If the user can read none, installed apps are greyed out and the browser still works.

## Live sessions and the menu bar panel

Open sessions appear in the menu bar (macOS) or system tray (Windows) panel, and under **Live sessions** in the app's sidebar while any session is live.

* **Elapsed / Time left**: switch the session clock. **Time left** counts down to each session's time limit and turns amber under 5 minutes.
* **Click a session** to bring up where it runs: the desktop client (DBeaver, TablePlus, Lens, Windows App, Remote Desktop, VS Code), the Akeyless Secure Window, the browser, or the terminal. If that window is gone, the app opens on the session's item.
* **Disconnect** ends a session the app holds open. Database, Kubernetes, and remote desktop tunnels also end on their own 30 seconds after the last client disconnects.
* **Open app** opens the main window on **Live sessions**.

Closing the main window keeps the app and its sessions running in the menu bar or tray. Quitting ends the sessions the app holds.

## Remembered addresses

When the app has to ask for an address (an older Gateway, or an item without one), the Web Access, Gateway, and SSH bastion addresses you enter are kept on this computer per account. They are only fallbacks: an address the item publishes always wins.
