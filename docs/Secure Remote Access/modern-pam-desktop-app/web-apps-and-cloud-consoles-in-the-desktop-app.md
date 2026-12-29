---
title: Web Apps and Cloud Consoles in the Desktop App
deprecated: false
hidden: false
metadata:
  robots: index
---
## Browser sessions

Web sessions open through the Gateway's Web Access gate. The app posts the launch form instead of putting credentials in a URL:

* **Akeyless Secure Window:** an incognito in-app window loads a one-time page that submits the form.
* **A browser:** a one-time page on `127.0.0.1`, served once and valid for 60 seconds, submits the same form in the browser you chose.

Before launching, the app checks that the gate answers, and says so if it does not. When the access rule requires a justification, the app asks for it first and sends it with the session.

### Which Web Access URL

The first of:

1. one entered in the Web Access prompt for this connect;
2. the item's Gateway **Desktop App** → **Secure Web Access URL**;
3. the Gateway's own web client (`<gateway>/sra/web-client`) on a unified Gateway;
4. the item's only published web bastion (if there are several, the app asks which);
5. the sign-in portal's Web Access URL, only when the item publishes no web bastion.

## Web applications

Web application items open like the Modern PAM portal's links, through the Akeyless browser extension:

| Mode                     | Set on the item                      | What happens                                                                                       |
| :----------------------- | :----------------------------------- | :------------------------------------------------------------------------------------------------- |
| **Direct** (default)     | —                                    | The browser extension signs in and opens the web app. No bastion is in the path, so these sessions are not recorded. |
| **Web proxy**            | Web proxy enabled                    | The extension routes the browser through the Secure Web Proxy published for the item.             |
| **Isolated**             | Web browsing enabled, `isolated` tag | The app runs in the web bastion's own browser.                                                     |

The page that opens is the item's `url:` tag, else its Secure Remote Access URL, with `https://` added when there is no scheme. Add the `saml-sso` tag for web apps that sign in with SAML.

Direct and web proxy modes need the **Akeyless browser extension** in the browser you choose, as in the Modern PAM portal.

## Cloud consoles

Cloud dynamic secrets open the same way as web applications (direct, proxy, or isolated), at:

| Item           | Page                                                                                                                            |
| :------------- | :------------------------------------------------------------------------------------------------------------------------------ |
| **AWS**        | The item's Secure Remote Access URL, else its `url:` tag, else `https://<account id>.signin.aws.amazon.com/console/`           |
| **Azure**, **Google Workspace** | The item's Secure Remote Access URL                                                                            |
| **Google Cloud** | The item's Secure Remote Access URL, else its `url:` tag                                                                     |
| **RabbitMQ**, **Snowflake** | The `url:` tag or Secure Remote Access URL                                                                          |

An item without the URL it needs stops and says so. The app has no built-in console addresses.

### AWS CLI

An AWS item that allows both web and CLI shows **Open as: AWS console / AWS CLI** under **Connection options**. An item offered only as CLI opens the bastion's AWS CLI terminal, in the item's region. An item with no region stops and says so.

## Azure CLI in a terminal

The SSH bastion has no Azure CLI shell, so for **Azure AD dynamic secrets** the app signs in the Azure CLI on your computer, for users who can **read** the item.

1. Connect checks that `az` is installed. If not, it stops and shows how to install it:

   ```shell
   brew install azure-cli
   ```

   ```powershell
   winget install -e --id Microsoft.AzureCLI
   ```

2. The app reads the item's service principal (app ID, client secret, tenant) with the user's token.
3. A terminal opens with a start script that removes itself first, sets `AZURE_CONFIG_DIR` to a folder of its own, runs `az login --service-principal`, lists the subscriptions, and starts your shell. When the shell exits, it runs `az logout` and deletes the folder. Your `~/.azure` folder is never touched.

Limits:

* **Read on the item** is required. Without it, terminals are greyed out for the item ("Needs read on the item"), and the browser still opens the Azure portal.
* **Service-principal secrets only.** A secret that creates an Azure AD user is refused, because `az` cannot sign a user in without a browser when MFA applies.
* The session runs on your computer, so it is not recorded by the bastion.
* The Mac App Store build has no terminals, so no Azure CLI.
