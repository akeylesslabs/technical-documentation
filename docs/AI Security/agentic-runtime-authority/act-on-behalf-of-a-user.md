---
title: Act On Behalf Of A User
deprecated: false
hidden: true
metadata:
  robots: index
---
There are two ways to complete the sign-in. The **Redirect URI** you set on the AI Connector decides which one applies.

### Choose A Sign-In Flow

|                              | Gateway Callback Flow                                                     | Manual Code Flow                                                                                                                         |
| ---------------------------- | ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Use when**                 | The Gateway is version 5.8.0 or later and the user's browser can reach it | The Gateway is older than 5.8.0, the user's browser cannot reach the Gateway, or the provider's Redirect URI cannot point to the Gateway |
| **Redirect URI**             | `https://<your-gateway-address>/config/ara_oauth_callback`                | Any URI registered in the provider's OAuth app                                                                                           |
| **What the user does**       | Opens the link and approves                                               | Opens the link, approves, and copies the `code` and `state` values from the browser address bar                                          |
| **What the agent does next** | Sends the same action again                                               | Sends the same action again with `auth-code` and `state`                                                                                 |

Use the Gateway Callback Flow whenever you can. It needs no copying, and the authorization code never passes through the agent.
