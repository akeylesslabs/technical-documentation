---
title: RDP in the Desktop App
deprecated: false
hidden: false
metadata:
  robots: index
---
RDP items open in a browser (or the Akeyless Secure Window) for every user with access. Users who can **read** the RDP item can also open it in an installed remote desktop app:

| Platform | Apps                                       |
| :------- | :----------------------------------------- |
| macOS    | Windows App                                |
| Windows  | Remote Desktop Connection, Windows App     |

Users without **Read** on the item see these apps greyed out with **Needs read on the item**, and keep the browser.

## Signing in to the remote desktop

* **macOS, Windows App:** if you allow the Modern PAM App under **System Settings** → **Privacy & Security** → **Accessibility**, the app signs in to Windows App for you. Otherwise, the password is on the clipboard: paste it when Windows App asks.
* **Windows, Remote Desktop Connection:** signs in without asking.
* **Windows, Windows App:** File Explorer opens with the connection file selected for you to import into Windows App. The password is on the clipboard.

The session ends when the remote desktop app disconnects, or on **Disconnect**.

## RDP dynamic secrets on Windows hosts

To create the temporary Windows user, the Gateway connects to the host with **WinRM** (TCP 5985). Make sure that:

* The Gateway can reach the host on **TCP 5985**, and the SSH bastion can reach it on **TCP 3389**.
* WinRM is running and Windows Firewall allows it. On the host, in PowerShell as administrator:

  ```powershell
  Enable-PSRemoting -SkipNetworkProfileCheck -Force
  Set-NetFirewallRule -Name 'WINRM-HTTP-In-TCP-PUBLIC' -RemoteAddress Any
  ```

  In production, restrict `-RemoteAddress` to your Gateway's addresses.

If WinRM is unreachable, the item's status shows `Failed to connect to WinRM server`.
