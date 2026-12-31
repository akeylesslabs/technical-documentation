---
title: Request Access and Approval Flow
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
Use this page to understand how users request temporary access and how approvers grant time-limited access to targets.

Use this workflow when a target is approval-gated by policy and direct launch is not allowed.

## Flow Overview

1. User signs in to the SRA portal and discovers available targets.
2. User requests access for a target that requires approval.
3. Approver reviews request context and approves or rejects.
4. If approved, the user receives a time-bounded access window.
5. User starts the remote session within the approved window.

## Prerequisites

Before testing this flow, confirm:

1. The user can sign in to the SRA portal.
2. The target is visible to the user but requires approval before launch.
3. The requester and the approver hold the required [SRA capabilities](https://docs.akeyless.io/docs/sra-rbac-model) on the item.
4. Session mode prerequisites are configured for the target type (for example, web, SSH, or RDP).

Grant the capabilities with SRA rules:

```shell
# Requester
akeyless set-role-rule --role-name <REQUESTER_ROLE> --path "<ITEM_PATH>" --rule-type sra-rule --capability request_access

# Approver
akeyless set-role-rule --role-name <APPROVER_ROLE> --path "<ITEM_PATH>" --rule-type sra-rule --capability approval_authority
```

SRA approvals require neither the item `read` permission nor the **Approve Access Request** role permission. SRA access requests apply to items.

To notify approvers, configure an Event Forwarder in the [Event Center](https://docs.akeyless.io/docs/event-center).

For portal access and target discovery, see [Portal Login and Target Discovery](https://docs.akeyless.io/docs/sra-portal).

## Requester Steps (Portal User)

Use this sequence from the requester perspective:

1. Sign in to the SRA portal.
2. Open the relevant application area (for example, web, SSH, or desktop target list).
3. Search and select the target.
4. Choose the request action shown for approval-gated access.
5. Enter the request details:
   - **Comment**: The reason for access, up to 255 characters.
   - **Duration**: 1 hour by default, up to 24 hours. The duration can be set in hours or minutes.
6. Submit the request.
7. Confirm that the portal shows **Pending Approval**. To send the request again, select **Resend**.

> ℹ️ **Note:**
>
> Request comments cannot contain URLs. To reference a ticket, enter the ticket number.

If the request does not appear, refresh the target view and verify you are in the correct target scope.

A useful comment states why access is needed now and which action is planned.

## Request Access from the CLI

Run `akeyless connect` with the `--name` (`-n`) flag for an item that requires approval:

```shell
akeyless connect -n "<ITEM_PATH>" -v <SRA_SSH_HOST>:<SRA_SSH_PORT> -J "<REASON>" --requested-ttl <MINUTES>
```

The `-J` and `--requested-ttl` flags are optional. The duration is 60 minutes by default, up to 1440 minutes. The command sends the request and ends without starting a session. After approval, run the command again to connect.

## Justify Access

A user who holds **Justify Access Only** connects without approval, after entering a reason. In the portal, enter the reason when prompted. In the CLI, enter it at the prompt or pass it with the `-J` flag:

```shell
akeyless connect -n "<ITEM_PATH>" -v <SRA_SSH_HOST>:<SRA_SSH_PORT> -J "<REASON>"
```

## Approver Steps

Use this sequence from the approver perspective:

1. In the Akeyless Console, open the request on the **Access Requests** page or in the [Event Center](https://docs.akeyless.io/docs/event-center).
2. Verify requester identity and target context.
3. Validate the business justification and requested duration.
4. Approve only the duration needed for the task. The approver can shorten or extend the requested duration, up to 24 hours.
5. Deny requests that lack sufficient justification or violate policy.

Approvers cannot approve their own requests.

## Time-Limited Access Grants

The access window starts when the request is approved, not when the session is first launched. A request that gets no decision within 12 hours expires.

After the grant window closes, users must submit a new request unless policy permits direct access.

## Post-Approval User Steps

After approval is granted, requester workflow is:

1. Return to the SRA portal target list.
2. Confirm request status is approved.
3. Launch the session before the approval window expires.
4. Complete the required operation.
5. End the session when work is complete.

If launch fails after approval, verify that:

1. Approval has not expired.
2. The selected target still matches the approved request context.
3. Required runtime endpoints are healthy for that session mode.

## Operational Validation

During rollout, validate:

* Request visibility in the portal.
* Approver notification routing.
* Grant duration behavior.
* Session launch behavior after approval.

Add these validation checks for production readiness:

1. Rejected requests remain blocked and cannot be launched.
2. Expired approvals cannot be reused for new launches.
3. New requests are required after grant expiry where policy requires bounded access.
4. Approval and launch events are visible in your audit and session monitoring surfaces.

For session monitoring after approval, see [Session Management](https://docs.akeyless.io/docs/sra-session-management).

## Audit Events

Account Audit Logs record the following actions for SRA justifications and access requests:

| Audit action | When |
| --- | --- |
| `sra_connection_justified` | User connects with a justification |
| `sra_access_requested` | User requests access |
| `sra_access_request_approved` | Approver approves |
| `sra_access_request_denied` | Approver denies |
| `sra_access_request_expired` | A pending request gets no decision within 12 hours and expires automatically |

Approve and deny entries also include the original requester and the approver. Approve entries include the duration granted.

Event Forwarders use separate event types: `apply-justification`, `request-access`, `access-request-approved`, `access-request-denied`, and `access-request-expired`. Use the audit actions to filter audit logs, for example in a SIEM (Security Information and Event Management) system.

A justification requires the `justify_access_only` capability, and a request requires the `request_access` capability. Approving a request requires the `approval_authority` capability.
