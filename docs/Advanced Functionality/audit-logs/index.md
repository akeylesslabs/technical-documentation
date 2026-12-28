---
title: Audit Logs
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
  pages:
    - type: basic
      slug: log-forwarding
      title: Log Forwarding
slug: audit-logs
---
Akeyless collects detailed Audit Logs per secret type, operation, user, time, and so on.

Akeyless Audit Logs take note of just about every change/action within the Akeyless system, providing a complete track record of your Akeyless system operations. Therefore, Akeyless Audit Logs are a valuable resource for Akeyless admins and auditors who want to examine suspicious activity on Akeyless or diagnose and troubleshoot issues.

These Audit Logs can give an Akeyless administrator invaluable insight into what behavior is normal and what behavior isn’t. A log event, for example, will show what activity was attempted and whether it succeeded. This can be useful when identifying whether a system component is misconfigured or likely to fail.

Akeyless log auditing is important for cybersecurity because it provides records that can serve as evidence. A comprehensive and in-depth log audit can make all the difference in the event of a legal battle and can protect your business from liability.

## Viewing Logs in the Console

When using the console, you can navigate to the **Audit Logs** tab to view logs in the following format:

![Audit Logs view in the Akeyless Console.](https://files.readme.io/7ec054a7174c4de9426983fab4b975d5eeee76db3c232f68c249ee7beea90113-Screenshot_2026-06-11_at_12.21.37.png)

These logs show you the time of the described action, what it was, whether it was successful or unsuccessful (status codes in the four hundreds means error), the client performing it, what IP it was performed from, and additional parameter tags such as access type or product type.

You can filter your logs based on any of these rubrics or tags inside the Akeyless SaaS platform to get insights or clarifications.

##

## Reading the Raw Logs

Another way to view your logs is to forward them in their raw form to tools such as Splunk, Logz.io, and so on.

With [Gateway Log Forwarding](https://docs.akeyless.io/docs/gateway-log-forwarding), you can choose the `Text` or `JSON` format.

In `Text` format, each log is a line of text, from which you can read the following information:

| Log Line             | Description                                                                                                                                                                                                                                                                                                |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Timestamp`          | The time of the action. Each entry includes it, but its name and place depend on the log destination. For example, stdout and Syslog show `time="..."` before the log line, and Elasticsearch and Logstash use the `@timestamp` field. The log line itself starts with the host name and `audit[number]:`. |
| `account_id`         | Account ID.                                                                                                                                                                                                                                                                                                |
| `access_id`          | Access ID.                                                                                                                                                                                                                                                                                                 |
| `component`          | Service that created the log (for example, `akeyless-uam`). Not included in `JSON` format.                                                                                                                                                                                                                 |
| `action`             | Type of action performed, such as list items, create item, or get item. For common actions, see [Log Actions](https://docs.akeyless.io/docs/log-actions).                                                                                                                                                  |
| `item_type`          | If the action is item-specific (for example, create item), the item type is listed.                                                                                                                                                                                                                        |
| `status`             | Standard HTTP status code: informational (`100`-`199`), success (`200`-`299`), redirection (`300`-`399`), client error (`400`-`499`), or server error (`500`-`599`).                                                                                                                                       |
| `remote_addr`        | IP address from which the action was performed. Can include more than one address, separated by commas.                                                                                                                                                                                                    |
| `duration`           | Duration of the action in milliseconds.                                                                                                                                                                                                                                                                    |
| `request_parameters` | Additional details about the action.                                                                                                                                                                                                                                                                       |

For example, a log in stdout looks like this:

```text
time="2026-09-16T14:55:46Z" level=info msg="host-1 audit[1]: account_id=acc-x, access_id=p-x, component=akeyless-uam, action=list_shared_items, item_type=, status=200, remote_addr=13.58.197.237:443, duration=11, request_parameters=[ access_type: saml2 email: user@example.com product: Secrets Management unique_id: user@example.com]"
```

### Request Parameters

The values inside `request_parameters` depend on the action. They can include:

| Parameter                                          | Description                                                                                                                     |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| `unique_id`                                        | Identifier for the specific user under the account (mostly relevant for human-to-machine auth methods).                         |
| `access_type`                                      | [Authentication Method](https://docs.akeyless.io/docs/access-and-authentication-methods) type used for the action.              |
| `product`                                          | Akeyless product associated with the log, such as **Secrets Management**, **Secure Remote Access**, or **Password Management**. |
| Sub-claim names (for example, `email`, `username`) | Each sub-claim set in **Audit Log Sub-Claims** on the authentication method appears under its own name.                         |
| `client_uid_comment`                               | For UID token clients, the comment of the token.                                                                                |
| `sub_claims`                                       | On requests rejected with status `401`, may list the client's sub-claims as `name - value`.                                     |

To enrich Audit Logs with additional token parameters, configure **Audit Log Sub-Claims** on the relevant authentication method. For UID tokens, `comment` is available as a sub-claim key.

### JSON Format

In `JSON` format, the log is sent as a JSON object. The log destination can place this object inside its own entry, for example in a `message` field. These are the differences from `Text` format:

* `component` is not included.
* `duration` is named `duration_in_ms`.
* `request_parameters` is a nested object.
* `remote_addr` does not include the port.
* Values separated by commas, such as more than one IP address, are sent as a list.
* The time of the action is also in the `timestamp` field of the object.

```json
{
  "timestamp": "2026-09-16T14:55:46.570863+00:00",
  "account_id": "acc-x",
  "access_id": "p-x",
  "action": "list_shared_items",
  "item_type": "",
  "status": 200,
  "remote_addr": "13.58.197.237",
  "duration_in_ms": 11,
  "request_parameters": {
    "access_type": "saml2",
    "email": "user@example.com",
    "product": "Secrets Management",
    "unique_id": "user@example.com"
  }
}
```

## Tutorial

Check out our tutorial video on [Audit Logs, Analytics, and Usage Reports](https://tutorials.akeyless.io/docs/audit-logs-analytics-and-usage-reports).