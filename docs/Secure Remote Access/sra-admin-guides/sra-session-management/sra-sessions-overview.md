---
title: Sessions Overview
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
The Sessions Overview provides administrators and authorized users with the ability to view and track the status of SRA sessions. This view helps ensure that all session activities are visible, auditable, and managed effectively over a specified timeframe (default: last 30 days).

For CLI-driven monitoring and automation, use `list-sra-sessions` to query the same operational inventory by status and resource type.

## Session Overview Grid

The Session Overview page displays detailed information for each session. The following key details are provided:

* **Interface**: How the session was initiated. Options include Portal CLI, Portal Web, CLI, and Desktop App.
* **User**: The username of the individual who initiated the session.
* **Gateway**: The name of the gateway through which the session is managed.
* **Target**: The target of the session.
* **Secret Name**: The identifier for the secret used during the session.
* **Status**: The current state of the session: Connecting, Connected, Completed, Failed, Terminated, or Revoked.
* **Date**: The date the session started.
* **Actions**: Includes **View Session Details**, which shows the session ID and timing, **View Error**, and **Revoke Session**.

For Secure Remote Access sessions, the same session ID is used in Session Overview and Audit Log entries.

## Real-Time Updates

* **Auto-Refresh**: The sessions list automatically updates every 20 seconds to ensure the displayed information is current.
* **Manual Refresh**: Users have the option to manually refresh the list by clicking the Refresh button.

## Session Revocation

Starting with SRA `v3.5.0`, an account administrator, or a user holding the **Approval Authority** capability on a resource, can revoke an active session to that resource. The session status changes to `revoked`. Revocation is not immediate and can take several seconds.

This gives approvers a way to withdraw access they granted, without waiting for the session TTL to expire.

### Revocation Requirements

* The SRA bastion that holds the session runs `v3.5.0` or later.
* All running Gateway pods in the cluster run a version that supports session revocation.
* Cluster cache is enabled on the Gateway.

If these requirements are not met, the revoke request fails with an error that states the reason.

### Revoke a Session

Session revocation is available in the Console:

1. Open the Secure Remote Access sessions view.
2. On the session row, open **Actions** and select **Revoke Session**.
3. Confirm that the session status changes to `Revoked`.

Currently, session revocation is not supported for sessions opened through a [Linked Target](https://docs.akeyless.io/docs/linked-target).

## Filtering Options

Users can filter the session list based on the following criteria to quickly locate specific sessions:

* Client Interface
* Resource Type
* Gateway Name
* Status

## CLI Session Inventory

Use `list-sra-sessions` to retrieve session inventory from the command line:

```shell
akeyless list-sra-sessions
```

By default, this command returns active statuses only (`connecting`, `connected`).

To include closed or ended sessions, specify status filters explicitly:

```shell
akeyless list-sra-sessions --status-type completed
```

Filter by resource type as needed:

```shell
akeyless list-sra-sessions --status-type connected --resource-type ssh
```

Supported status filters include `connecting`, `connected`, `failed`, `completed`, `terminated`, and `revoked`. Each filter returns only that status. For example, `completed` does not include failed, terminated, or revoked sessions. Repeat `--status-type` to include several statuses.

Supported resource types are `mysql`, `k8s`, `ssh`, `mongodb`, `mssql`, `postgres`, `aws`, `eks`, `gke`, and `rdp`.

Each response contains up to 1,000 sessions. To retrieve the next page, pass the `next_page` value from the response to `--pagination-token`, and keep the same filters.

For API details, see [List SRA Sessions](https://docs.akeyless.io/reference/listsrasessions).

## Audit Logging

Every session update is captured in the Audit Log, including the Secure Remote Access Session ID. This ensures that any changes (such as status updates or modifications) are recorded for compliance and troubleshooting purposes.

For Secure Remote Access session events, user identity is recorded in `sra_unique_identifier`.

Starting with SRA `v3.5.0`, rejected session-start attempts are also recorded in the Sessions Audit, along with the reason for the rejection. This makes failed access attempts visible alongside successful ones, rather than leaving a silent gap.

## Permissions

* **Self-Session Visibility**: Any user who initiates a session is permitted to view their own session details (there is no need to specify any permission for that).
* **Extended Visibility for SRA Application Servers**: If a user has permissions to access one or more SRA application servers, they can view all sessions managed by those servers.
* **Admin Access**: Administrators have full visibility of all sessions within the selected timeframe.

<Callout icon="ℹ️" theme="info">
  ### **Permission Configuration:**

  To configure access to SRA Application servers, go to **Access Roles** -> **Administrative Rules** -> **Secure Remote Access.**

  Choose **Own** for allowing access to specific SRA servers (also known as Extended Visibility) or **All** for all SRA servers (also known as Admin Access)
</Callout>

## Accessing Session Monitoring

To access the Session Monitoring feature:

1. Log in to the Console UI.
2. Open the Secure Remote Access sessions view in the Console UI. From this interface, you can view all SRA sessions within the selected timeframe, apply filters, refresh session data, and review Audit Logs.
