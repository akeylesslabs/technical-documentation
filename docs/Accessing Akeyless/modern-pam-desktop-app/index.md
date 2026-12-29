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

![How the Modern PAM Desktop App connects: sign-in to Akeyless SaaS over 443, Gateway settings from the Gateway, installed apps through the SSH bastion, browsers through the web bastion](https://files.readme.io/44da648d9beb55152f1e586cee1b2bd599c7881b0a8d142b66c9c3f9bf95d89e-desktop-app-how-it-works.png)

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

<Cards columns={2}>
  <Card title="Install the Desktop App" href="/docs/install-the-desktop-app" icon="fa-download">
    Download from the Akeyless Artifacts page, and updating
  </Card>

  <Card title="Desktop App Sign-In" href="/docs/desktop-app-sign-in" icon="fa-right-to-bracket">
    Email, access ID, alias, SAML, OIDC, LDAP, and certificate sign-in
  </Card>

  <Card title="Preconfigured Sign-In with MDM" href="/docs/preconfigured-sign-in-with-mdm" icon="fa-laptop-code">
    Lock the sign-in screen to one SAML, OIDC, or alias sign-in with Jamf, Kandji, Intune, or Group Policy
  </Card>

  <Card title="Connect from the Desktop App" href="/docs/connect-from-the-desktop-app" icon="fa-plug">
    Connect, apps per item type, connection options, justification, access requests, and live sessions
  </Card>

  <Card title="Databases in the Desktop App" href="/docs/databases-in-the-desktop-app" icon="fa-database">
    MySQL, PostgreSQL, MongoDB, and SQL Server in desktop and command-line clients
  </Card>

  <Card title="SSH and VS Code in the Desktop App" href="/docs/ssh-and-vs-code-in-the-desktop-app" icon="fa-terminal">
    SSH in a terminal, and Visual Studio Code Remote - SSH
  </Card>

  <Card title="Kubernetes in the Desktop App" href="/docs/kubernetes-in-the-desktop-app" icon="fa-dharmachakra">
    The kubectl shell, Lens and Headlamp, and your own k9s and kubectl
  </Card>

  <Card title="RDP in the Desktop App" href="/docs/rdp-in-the-desktop-app" icon="fa-desktop">
    Windows App and Remote Desktop Connection
  </Card>

  <Card title="Web Apps and Cloud Consoles in the Desktop App" href="/docs/web-apps-and-cloud-consoles-in-the-desktop-app" icon="fa-globe">
    Web applications, AWS, Azure, and Google Cloud consoles, and the Azure CLI
  </Card>

  <Card title="Desktop App Admin Setup" href="/docs/desktop-app-admin-setup" icon="fa-gear">
    Gateway, bastions, certificate issuer, items, roles, and network
  </Card>

  <Card title="Desktop App Troubleshooting" href="/docs/desktop-app-troubleshooting" icon="fa-screwdriver-wrench">
    Symptoms, causes, and fixes
  </Card>
</Cards>
