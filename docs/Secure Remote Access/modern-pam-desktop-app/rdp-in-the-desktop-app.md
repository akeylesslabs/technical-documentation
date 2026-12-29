---
title: RDP in the Desktop App
deprecated: false
hidden: false
metadata:
  robots: index
---
RDP items open in a browser (or the Akeyless Secure Window) for every user with access, through the web bastion. Users who can **read** the RDP item can also open it in an installed remote desktop app:

| Platform | Apps                                       |
| :------- | :----------------------------------------- |
| macOS    | Windows App                                |
| Windows  | Remote Desktop Connection, Windows App     |

The remote desktop apps are listed after the browsers, so the browser stays the default until the user picks one.

## Why Read on the item is needed

The SSH bastion cannot sign a remote desktop app in to the host, as it does for database clients. So the app signs in with the item's own credentials, which Akeyless releases only with **Read** on the item. Users without it see the apps greyed out with **Needs read on the item**, and keep the browser, where the web bastion signs in for them.

The item's **Desktop Access** setting (the Console's **Desktop App** toggle) is not required.

## How it connects

* **Through a bastion tunnel**, when the user can read an SSH certificate issuer. The app opens a tunnel through the SSH bastion to the host's RDP port (3389) on `127.0.0.1`, and the bastion records it as a Modern PAM session (with the justification, when the access rule asks for one). With Desktop Access on, the tunnel uses the item's certificate issuer; otherwise the Gateway's default issuer, or an SSH issuer the user can read.
* **Directly**, when there is no tunnel (no issuer the user can read) but the computer reaches the host's port 3389, for example over a VPN.
* Otherwise, Connect says why it cannot open the item.

The session ends 30 seconds after the remote desktop app disconnects, or on **Disconnect**.

## Which credentials

| Item type                        | User and password                                                              |
| :------------------------------- | :----------------------------------------------------------------------------- |
| Static secret                    | The item's RDP user; the secret value is the password                          |
| Rotated secret (Windows, LDAP)   | The account's current user and password                                        |
| RDP dynamic secret               | A temporary Windows user on the item's host, and its password                  |

## How the password reaches the app

The app writes a `.rdp` file with the host and the user, **never the password**, in a folder of its own that is removed when the session ends.

* **macOS, Windows App:** Windows App reads no password from a `.rdp` file. If you allow the Modern PAM App under **System Settings** → **Privacy & Security** → **Accessibility**, the app fills in the password and clicks **Connect** in Windows App for you. Otherwise, the password is on the clipboard and you paste it when Windows App asks. The clipboard is cleared after 90 seconds, unless you copied something else since.
* **Windows, Remote Desktop Connection:** the password is saved in Credential Manager as `TERMSRV/<host>`, which Remote Desktop Connection uses without asking. The entry is deleted after 90 seconds and when the session ends.
* **Windows, Windows App:** Windows App does not open a file it is given, so File Explorer opens with the `.rdp` file selected for you to import. The password is on the clipboard for 90 seconds.

## What the bastion does not apply

The RDP connection itself does not pass through the RDP web bastion, so it is not recorded there, and RDP-only item settings (concurrent-connection limits, rotate after disconnect) are not applied. Users with Read could already copy the password from the Console, which is why Read on the item, not Desktop Access, decides whether these apps are offered.

## RDP dynamic secrets on Windows hosts

To create the temporary Windows user, the Gateway connects to the host with **WinRM** (TCP 5985, HTTP). Make sure that:

* The Gateway can reach the host on **TCP 5985**, and the SSH bastion can reach it on **TCP 3389** (security groups, firewalls, and routing between networks).
* WinRM is running with an HTTP listener and Windows Firewall allows 5985. On the host, in PowerShell as administrator:

  ```powershell
  Enable-PSRemoting -SkipNetworkProfileCheck -Force
  Set-NetFirewallRule -Name 'WINRM-HTTP-In-TCP-PUBLIC' -RemoteAddress Any
  winrm enumerate winrm/config/listener
  ```

  Akeyless signs in with NTLM, so Basic authentication can stay off. Restrict `-RemoteAddress` to your Gateway's addresses in production.

If WinRM is unreachable, every client fails (the app, the CLI, the Console, and the browser), and the item's producer status shows `Failed to connect to WinRM server`.

The Mac App Store build does not offer remote desktop apps.
