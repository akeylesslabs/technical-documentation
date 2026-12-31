---
title: SRA RBAC Model
deprecated: false
hidden: false
metadata:
  robots: index
---
Secure Remote Access (SRA) has its own authorization model. It is evaluated independently from the **SM** RBAC model that governs `list`, `read`, `create`, `update`, and `delete` on items, targets, auth methods, and access roles. This page defines that boundary and the rules for combining SRA capabilities on the same path.

<Callout icon="⚠️" theme="warn">
  ### **Breaking change in SRA v3.5.0:**

  `read` and `list` permissions on a secret no longer grant access to SRA targets. To connect to a target, a user must hold **Allow Access**, **Justify Access Only**, or an approved **Request Access** capability on its path.

  SSH Certificate Issuers are the exception. The item `read` permission on an issuer still admits a user who holds no SRA capability on that issuer. The `list` permission does not.

  Portal sessions that use a target secret require no permission on the certificate issuer. `akeyless connect` and native SSH clients also need `read` on an SSH Certificate Issuer to get a certificate.

  The version number refers to the SRA image, `akeyless/zero-trust-bastion`.
</Callout>

## SRA RBAC Is Independent of SM RBAC

An Access Role rule written against a secret or target path can grant SM capabilities (for example `list` or `read`) without granting any SRA capability, and it can grant an SRA capability without granting any SM capability. The two rule types are set independently:

```shell
# SM capability on a path (does not grant SRA access)
akeyless set-role-rule --role-name role1 --path "/infra/db-prod" --capability read

# SRA capability on the same path (independent grant)
akeyless set-role-rule --role-name role1 --path "/infra/db-prod" --rule-type sra-rule --capability allow_access
```

This separation exists because SM permissions and SRA permissions answer different questions. SM RBAC governs whether a client can see or manage a secret/target object. SRA RBAC governs whether a human can open a live, credentialed session to the resource that object represents.

## SRA Permission Capabilities

SRA capabilities are set with `rule-type sra-rule`:

| Capability          | CLI value             | Description                                                                                                                                                                                                                           |
| ------------------- | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Allow Access        | `allow_access`        | Full access to log in to the remote resource, no request or justification step required.                                                                                             |
| Request Access      | `request_access`      | The user must request access and wait for an approver to grant a time-bounded access window before connecting.                                                                                |
| Justify Access Only | `justify_access_only` | The user can connect immediately, but must first enter a reason for access (no approval step).                                                                                                |
| Approval Authority  | `approval_authority`  | The user is an eligible approver for SRA access requests on the specified path. The user can also [revoke active sessions](https://docs.akeyless.io/docs/sra-sessions-overview#session-revocation). |
| Upload Files        | `upload_files`        | Allows uploading local files into a remote target. Granted on the item used to connect, such as an [SSH Cert Issuer](https://docs.akeyless.io/docs/sra-ssh-certificates) or an SSH or RDP secret.                                     |
| Download Files      | `download_files`      | Allows downloading files from a remote target to a local machine. Granted on the item used to connect, such as an [SSH Cert Issuer](https://docs.akeyless.io/docs/sra-ssh-certificates) or an SSH or RDP secret.                      |

Which sessions a user sees also depends on the role's SRA reports access (`--sra-reports-access`). With `scoped`, users with **Allow Access** or **Approval Authority** see all sessions on the item, and users with **Request Access** or **Justify Access Only** see only their own. With `all`, users see all sessions.

For file transfers with `akeyless file` and the `--name` flag, Akeyless checks **Upload Files** and **Download Files** on the destination SSH item.

## How Capabilities Combine

Akeyless combines SRA capabilities from all of the user's Access Roles. For connect capabilities on the same path:

- **Allow Access** takes precedence over **Request Access**. The user connects without a request.
- **Request Access** takes precedence over **Justify Access Only**. The user must request access and wait for approval.

A `deny` rule on the path (an item rule) removes all SRA capabilities on that path. Account administrators hold all SRA capabilities.

## Approval Authority vs. Request Access

"Who can approve a request" and "who can use/connect to the target" are two separate authorizations. An approver does not need- and, by default should not automatically have the same standing access to the target they are approving. Approval Authority is a review/gatekeeping capability; Request Access (and Allow Access, and Justify Access Only) are connect capabilities.

Because these are separate axes, a single user can legitimately hold both on the same path, for two different reasons:

- They need to approve other people's requests to that resource (Approval Authority), and
- They also, occasionally, need to connect to that same resource themselves (Request Access), so they need a way to request access for themselves rather than being permanently provisioned with standing access.

### Can an Approver Be Forced to Request Approval From Themselves?

No. If a user holds both **Approval Authority** and **Request Access** on the same path, their own request must be approved by a _different_ eligible approver. A user is never allowed to approve their own SRA access request.

This is the rule set:

- **Approval Authority + Request Access, same resource:** supported. When this user submits a request on that resource, only another user who also holds Approval Authority on that resource can approve it. The requester cannot approve their own request.
- **Approval Authority + Justify Access Only, same resource:** supported, and self-service. Since Justify Access Only does not require approval, there is no approver/requester conflict to resolve - the user justifies access and connects.
- If a user needs the ability to connect to a resource without waiting on another approver, **Justify Access Only** is the correct capability to pair with Approval Authority, not Request Access. Make sure that no other role grants the user **Request Access** on that path, because Request Access takes precedence.

## Related Pages

- [RBAC](https://docs.akeyless.io/docs/rbac)
- [Sub-Claims](https://docs.akeyless.io/docs/sub-claims)
- [Request Access and Approval Flow](https://docs.akeyless.io/docs/sra-request-access-and-approval-flow)
