---
title: Modern PAM Desktop App
deprecated: false
hidden: false
metadata:
  robots: index
---
The **Modern PAM Desktop App** lists the Modern PAM items you are allowed to connect to and opens each one in an app on your computer: a browser, a terminal, a database client, a Kubernetes app, a code editor, or a remote desktop app. For browser, terminal, database, and Kubernetes sessions, the user never sees the target's secret: the bastion signs in to the target on the user's behalf.

The app runs on **macOS (Apple Silicon)** and **Windows**, and is available from [artifacts.akeyless.io](https://artifacts.akeyless.io/#sra-desktop).

## How it works

```text
  User's computer                                   Your network
 ┌──────────────────────────────┐                  ┌───────────────────────────────────────────┐
 │ Modern PAM Desktop App       │                  │                                           │
 │  • sign-in, item list ───────┼── 443 ──► Akeyless SaaS ◄── 443 ── Gateway (outbound only)    │
 │  • Gateway settings ─────────┼── Gateway port ──► Gateway                                    │
 │  • terminals and apps ───────┼── SSH port ─────► SSH bastion ──► SSH, databases, Kubernetes  │
 │  • browsers ─────────────────┼── Web port ─────► Web bastion ──► SSH, RDP, databases, web    │
 └──────────────────────────────┘                  └───────────────────────────────────────────┘
```

1. The user signs in with their usual Akeyless auth method (or a sign-in preconfigured by MDM).
2. The app lists the Modern PAM items the user's roles allow.
3. On **Connect**, the app finds the Gateway and bastion from the item's settings, with no addresses typed in.
4. Browser sessions open through the Gateway's web bastion, the same way as in the Modern PAM portal. Terminals, database apps, Kubernetes apps, and code editors open through the SSH bastion.

## What users need

| To open an item in                                   | The user's role needs                                                                                                     |
| :--------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------ |
| A browser or the Akeyless Secure Window              | A Secure Remote Access rule on the item: **Allow access**, **Justify access only**, or **Request access**                 |
| A terminal, database app, Kubernetes app, or code editor | The above, plus **Read** on one SSH certificate issuer the SSH bastion trusts (the item's own, or a bastion-only issuer) |
| A remote desktop app (RDP)                           | The above, plus **Read** on the RDP item itself                                                                           |

The Gateway must be version **5.6.0** or later.

## In this section

| Page                                                                                         | What it covers                                                                                       |
| :------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------- |
| [Install the Desktop App](doc:install-the-desktop-app)                                       | Download from the Akeyless Artifacts page, and updating                                             |
| [Desktop App Sign-In](doc:desktop-app-sign-in)                                               | Email, access ID, alias, SAML, OIDC, LDAP, and certificate sign-in                                   |
| [Preconfigured Sign-In with MDM](doc:preconfigured-sign-in-with-mdm)                         | Lock the sign-in screen to one SAML, OIDC, or alias sign-in with Jamf, Kandji, Intune, or Group Policy |
| [Connect from the Desktop App](doc:connect-from-the-desktop-app)                             | Connect, apps per item type, connection options, justification, access requests, and live sessions   |
| [Databases in the Desktop App](doc:databases-in-the-desktop-app)                             | MySQL, PostgreSQL, MongoDB, and SQL Server in desktop and command-line clients                       |
| [SSH and VS Code in the Desktop App](doc:ssh-and-vs-code-in-the-desktop-app)                 | SSH in a terminal, and Visual Studio Code Remote - SSH                                               |
| [Kubernetes in the Desktop App](doc:kubernetes-in-the-desktop-app)                           | The `kubectl` shell, Lens and Headlamp, and your own k9s and kubectl                                 |
| [RDP in the Desktop App](doc:rdp-in-the-desktop-app)                                         | Windows App and Remote Desktop Connection                                                            |
| [Web Apps and Cloud Consoles in the Desktop App](doc:web-apps-and-cloud-consoles-in-the-desktop-app) | Web applications, AWS, Azure, and Google Cloud consoles, and the Azure CLI                    |
| [Desktop App Admin Setup](doc:desktop-app-admin-setup)                                       | Gateway, bastions, certificate issuer, items, roles, and network                                     |
| [Desktop App Troubleshooting](doc:desktop-app-troubleshooting)                               | Symptoms, causes, and fixes                                                                          |
