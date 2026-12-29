---
title: Web Apps and Cloud Consoles in the Desktop App
deprecated: false
hidden: false
metadata:
  robots: index
---
## Browser sessions

Web sessions open through the Gateway's web bastion, the same way as in the Modern PAM portal, either in the **Akeyless Secure Window** inside the app or in the browser you choose. When the access rule requires a justification, the app asks for it first.

## Web applications

Web application items open like the Modern PAM portal's links:

| Mode                     | Set on the item                      | What happens                                                                       |
| :----------------------- | :----------------------------------- | :--------------------------------------------------------------------------------- |
| **Direct** (default)     | —                                    | The Akeyless browser extension signs in and opens the web app.                    |
| **Web proxy**            | Web proxy enabled                    | The browser extension routes the browser through the item's Secure Web Proxy.     |
| **Isolated**             | Web browsing enabled, `isolated` tag | The app runs in the web bastion's own browser.                                     |

Direct and web proxy modes need the **Akeyless browser extension** in the browser you choose.

## Cloud consoles

AWS, Azure, Google Cloud, and Google Workspace dynamic secrets open their console the same way, at the item's Secure Remote Access URL.

### AWS CLI

An AWS item that allows both web and CLI shows **Open as: AWS console / AWS CLI** under **Connection options**. The CLI opens in a terminal, in the item's region.

## Azure CLI in a terminal

For **Azure AD dynamic secrets**, users who can **read** the item can open a terminal signed in to the Azure CLI on their computer. The Azure CLI must be installed:

```shell
brew install azure-cli
```

```powershell
winget install -e --id Microsoft.AzureCLI
```

The session signs out when the terminal closes. Your own Azure CLI sign-in is not touched. Only service-principal secrets are supported.
