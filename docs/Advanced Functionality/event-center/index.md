---
title: Event Center
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
slug: event-center
---
## Overview

The Akeyless Event Center is your hub for everything event-related. This document will detail where you can access the Event Center, what it does, and how you can benefit from using it.

The Event Center can be accessed, by default, by **Admins** only, as well as users with explicit [permissions](https://docs.akeyless.io/docs/rbac), by clicking the bell icon at the top right-hand corner of the console screen, next to your user icon. Selecting the bell will also show you any pending notifications you might have from the Event Center, based on your settings. Setting up notification triggers will also be explained later in this guide.

## Using the Event Center

The Akeyless Event Center shows your event logs in the form of a table and allows you to monitor, filter, and search through the different events that occur in your Akeyless account.

On the upper left-hand side of the table, you will see a few interactive buttons, including a refresh button, a filter button, and a forwarder button, which allow you to use your event data to your benefit or to search through it.

## Event Types

Akeyless events are defined by object types, supporting:

- **Items** events, for all items types, for example, [Static Secrets](https://docs.akeyless.io/docs/static-secrets), [Dynamic](https://docs.akeyless.io/docs/how-to-create-dynamic-secret) and [Rotated Secrets](https://docs.akeyless.io/docs/rotated-secrets), [Certificates](https://docs.akeyless.io/docs/certificate-storage)
- [Authentication Methods](https://docs.akeyless.io/docs/access-and-authentication-methods)
- [Targets](https://docs.akeyless.io/docs/targets)
- [Gateway](doc:gateway-overview)

For each object type, a **Forwarder** can be set to forward all events for a folder, path, and even a specific item inside Akeyless.

The following Events are currently supported:

For `event-source-type = items | target`:

- `certificate-pending-expiration`: When a certificate is about to expire, the user sets and controls this event directly from the [PKI Issuer](https://docs.akeyless.io/docs/ssh-and-pkitls-certificates) or from the [Certificate](https://docs.akeyless.io/docs/certificate-storage) item.

- `certificate-expired`: When a certificate is expired.

- `certificate-error`: When an error occurs during certificate issuance.

- `certificate-provisioning-success`: When a certificate is successfully provisioned

- `certificate-provisioning-failure`: Upon **certificate provisioning** failure

- `certificate-renewal-success`: When a certificate is successfully renewed. The event includes the new expiration date.

- `certificate-renewal-failure`: Upon **certificate renewal** failure. The event includes the error message.

- `ssh-keys-provisioning-success`: When an [SSH Rotated Secret's](https://docs.akeyless.io/docs/create-an-ssh-rotated-secret#provisioning) fresh key(s) are successfully provisioned to a target.

- `ssh-keys-provisioning-failure`: Upon **SSH key provisioning** failure.

- `certificate-scanning-success`: When a Certificate Discovery scan completes, reporting how many certificates were added and updated across the scanned hosts and ports.

- `certificate-scanning-failure`: When a Certificate Discovery scan fails, or completes with at least one failed target.

- `next-automatic-rotation`: When a [Rotated Secret](https://docs.akeyless.io/docs/rotated-secrets) or an [Encryption Key](https://docs.akeyless.io/docs/encryption-keys) is about to rotate automatically, the user sets and controls this event directly from the items.

- `rotated-secret-success`: Upon successful **automatic** rotation.

- `rotated-secret-failure`: Upon **automatic** rotation failure, including the error details.

- `rotated-secret-partial-failure`: When an automatic rotation partially succeeds, some targets rotate successfully but at least one fails.

- `secret-sync`: Upon **automatic** sync failure, including the error details.

- `dynamic-secret-failure`: On general failure of a [Dynamic Secret](https://docs.akeyless.io/docs/how-to-create-dynamic-secret).

- `static-secret-updated`: When a [Static Secret](https://docs.akeyless.io/docs/static-secrets) is set to trigger events on value changes.

- `usage-unused`: When a global event is set in the Account settings, for secrets that have not been used or changed within the defined interval.

- `usage-unrotated`: When a global event is set in the Account settings, for [Rotated Secrets](https://docs.akeyless.io/docs/rotated-secrets) that have not been rotated within the defined interval.

- `request-access`: When a user requests access, either for privilege permission or for a Secure Remote Access session. **Note**: Relevant also for `targets-event-source-locations`.

- `apply-justification`: When the user provides a connection justification as part of the Secure Remote Access session.

- `resource-accessed`: When an item with the **Automatically lock this secret after read&#x20;**&#x6F;ption set is accessed.&#x20;

- `secret-unlocked`: When a locked secret or target is unlocked.

- `access-request-expired`: When a pending access request reaches the end of its validity window without being **approved** or **denied.**

For `event-source-type = auth_method ` :

- `uid-rotation-failure`: On [Universal Identity](https://docs.akeyless.io/docs/auth-with-universal-identity) rotation failure, to track the automatic rotation.

- `uid-token-about-to-expire`: When a Universal Identity token passes a configured percentage of its lifetime. Up to two thresholds (1–99%) can be set per auth method.

- `auth-method-pending-expiration`: by default **30 days** in advance before an [Authentication Methods](https://docs.akeyless.io/docs/access-and-authentication-methods) is about to expire can be customized.

- `auth-method-expired`: When an [Authentication Methods](https://docs.akeyless.io/docs/access-and-authentication-methods) is expired.

- `email-auth-method-approved`: When the invite of user based on [Email](https://docs.akeyless.io/docs/auth-with-email) Auth Method is approved.

- `multi-auth-failure`: When an auth attempt keeps failing, once blocked (after 5 consecutive attempts)

- `rate-limiting`: When a client reaches the rate-limiting threshold.

- `usage-report`: When the number of clients reaches the threshold (can be set by way of **Usage Report** screen)

- `locked-user`: When an [email](doc:auth-with-email) user is locked after multiple failed authentication attempts.

- `unlocked-user` : When a locked [email](doc:auth-with-email) user is unlocked.

- `password-reset` : When an [email](doc:auth-with-email) user resets their password.

For `event-source-type = gateways`:

- `gateway-inactive`: When a Gateway changes its state to inactive, it must be set on the Gateway.

- `gateway-cert-pending-expiration`: When a Gateway certificate (Gateway Certificate Store) is about to expire, it must be set on the Gateway.

- `gateway-cert-expired`: When a Gateway certificate (Gateway Certificate Store) is expired, it must be set on the Gateway.

### KMIP Certificate Expiry Coverage

Certificate expiration events also apply to certificates used by the [KMIP Server](https://docs.akeyless.io/docs/kmip-server), including KMIP server and KMIP client certificates. These events are emitted by the Gateway.

Use the following event types to monitor KMIP certificate lifecycle:

- `kmip-cert-pending-expiration`: When a KMIP certificate is about to expire, it must be set on the Gateway.
- `kmip-cert-expired`: When a KMIP certificate has expired, it must be set on the Gateway.

To notify operations teams, configure forwarding rules in [Event Forwarders](https://docs.akeyless.io/docs/event-center#event-forwarders).

## Event Forwarders

Event forwarders are tools you can configure through the Event Center to get notified on other platforms (For example, email) when a certain event type happens. For example, one might want to be notified every time a certain [Certificate](https://docs.akeyless.io/docs/certificate-storage) is about to expire or when a user requests to access an item you have in your Akeyless Platform.

Event Forwarders can only be managed by **Admins** or by users with explicit [permissions](https://docs.akeyless.io/docs/rbac).

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  Event Forwarders require a running [Gateway](https://docs.akeyless.io/docs/gateway-overview). Both **Admins** and authorized users need to have [Access Permissions](https://docs.akeyless.io/docs/gateway-authentication-and-access) on at least one [Gateway](https://docs.akeyless.io/docs/gateway-overview) to create and manage Event Forwarders.
</Callout>

### Forwarded Events Format

The following JSON structure describes the forwarded event's format:

```json Akeyless Events Format
{
    "Akeyless_Events": {
        "Certificate_Expired": [{
                "name": "<cert A name>"
            },
            {
                "name": "<cert b name>"
            }
        ],
        "certificate_pending_expiration": [{
                "name": "<cert c name>"
            },
            {
                "name": "<cert D name>"
            }
        ],
        "Request_Access": [{...}]
    }
}
```
```json Certificate Event Format
{
  "Certificate_Expired": [
    {
      "name": "<Item Full Name>",
      "item_id": "<Item ID>",
      "payload": {
        "certificate_details": {
          "expires_at": "<Full Date>",
          "description": "<Item Description>"
        }
      }
    }
  ]
}
```

For more information about creating and configuring event forwarders, refer to:

[Email Event Forwarder](https://docs.akeyless.io/docs/email-event-forwarder)

[Webhook Event Forwarder](https://docs.akeyless.io/docs/webhook-event-forwarder)

[ServiceNow Event Forwarder](https://docs.akeyless.io/docs/servicenow-event-forwarder)

[Slack Event Forwarder](https://docs.akeyless.io/docs/slack-event-forwarder)