---
title: Install Akeyless OTP for your workspace
hidden: false
---
This page is for Workspace Owners, Workspace Admins, and the person who installs Akeyless OTP. It covers installing the app once for everyone in the workspace, approving it when Slack blocks members with an “app not allowed” error, and setting the company’s one-click Akeyless sign-in.

Members who only send or open passwords should follow [Use Akeyless OTP](slack-otp-for-users).

## What one install does

Akeyless OTP is installed on the Slack workspace, once. After it is approved and installed:

- **Akeyless OTP** appears under **Apps** in the sidebar for every member.
- Anyone can run `/akeyless` in a DM, group DM, or channel.
- Each person who *sends* a password signs in with Akeyless the first time. That sign-in is personal and lasts 12 hours. It is separate from installing the app.
- People who only *receive* a password never sign in to Akeyless. They confirm the link with Sign in with Slack.

You do not install the app again for each person, and members do not each click **Add to Slack**.

## Before you install

- You can approve apps for the workspace. If Slack limits installs to Owners and Admins, sign in as one of those roles before you start.
- Your company has an Akeyless **SAML** or **OIDC** auth method (Okta, Microsoft Entra ID, Google Workspace, Ping, OneLogin, or another provider you already use with Akeyless).
- The email on each sender’s Akeyless account is the same email as their Slack account. Sign-in is refused when the two emails differ.

Recipients do not need an Akeyless account.

## Install the app

1. Open the install page: [https://slack-akeyless-272976565430.us-central1.run.app/install](https://slack-akeyless-272976565430.us-central1.run.app/install)
2. Click **Add to Slack**.
3. Choose the workspace. Install it in a single workspace. An organization-wide Enterprise Grid install is refused, with the message **Install the app in a single workspace, not across an Enterprise Grid organization.**
4. Review the permissions Slack lists, then click **Allow**.

Slack returns you to a page titled **Installed in *your workspace***. From that moment the slash commands work for every member.

The page under the button also says: if the workspace requires app approval, Slack sends the request to the admins instead of installing immediately. That case is the next section.

### Permissions you are approving

| Slack asks to | Why |
| --- | --- |
| Add slash commands | The `/akeyless` commands. |
| Send messages as **@Akeyless OTP** | Private links to named people, confirmations to the sender, and the “password viewed” notice. The password itself is never posted. |
| View people in the workspace | So only admins, owners, and the installer can change the company sign-in. |
| View email addresses | So a sender’s Akeyless email must match their Slack email. |
| Sign in with Slack, when someone opens a link | Proves the link was opened by the person it was sent to. No Slack user token is stored. |

Akeyless OTP cannot read messages in channels or DMs.

## This app is not allowed

Some workspaces only let Owners and Admins install apps, or they require an admin to approve each app. A member who opens the install link then sees a Slack error like:

> **This app is not allowed to be installed on this workspace.**
> Please ask a Workspace Admin to approve this app.

A related message is **Only certain users are allowed to add and edit integrations.**

The app is not broken. Slack stopped the install because of a workspace policy. Until an admin approves it, that person cannot finish **Allow**, and the `/akeyless` commands are not available.

### Approve it so the workspace can use it

The reliable path is for an Owner or Admin to install it themselves:

1. Sign in to Slack as a Workspace Owner or Admin.
2. Open [the install page](https://slack-akeyless-272976565430.us-central1.run.app/install) and click **Add to Slack**.
3. Select the workspace and click **Allow**.

Everyone in that workspace can then use the app. Members do not repeat the install.

If a member already submitted a request, approve that request instead:

1. In the Slack desktop app, click the workspace name at the top of the sidebar.
2. Open **Tools & settings**, then **Manage apps**. On some plans the menu is **Settings & administration**, then **Manage apps**. Slack opens the app-management page in the browser.
3. Open **Requests** (you may also get a Slackbot message when someone asks to install Akeyless OTP).
4. Open the **Akeyless OTP** request, review the permissions in the table above, and click **Approve**.
5. Tell the person who requested it to open the install link again and click **Allow**. Slack notifies them when the request is approved.

If Akeyless OTP was previously set to **Restricted**, find it in **Manage apps**, and change it to **Approved**. A restricted app keeps showing the “not allowed” error.

Slack’s own steps for this setting are in [Manage app approval for your workspace](https://slack.com/help/articles/222386767-Manage-app-approval-for-your-workspace).

### A different message: “App not approved by Slack”

**App not approved by Slack** is Slack’s label on apps that are not yet listed in the Slack Marketplace. It is separate from your workspace’s “not allowed” policy.

Akeyless OTP is installed from the link above. Sharing a password does not open that Slack screen. If a member reports “not allowed to be installed,” use the approval steps in this section. Marketplace listing does not replace workspace approval when your workspace requires it.

## What members see after it is installed

- **Akeyless OTP** is listed under **Apps**. The first time someone opens its **Messages** tab, they get a one-time welcome with the `/akeyless` command and a link to the user guide.
- Typing `/akeyless` in any conversation shows each command on its own autocomplete row.
- Passwords people send, and notices when a password is viewed, arrive in that person’s **Akeyless OTP** messages.
- Point the team at [Use Akeyless OTP](slack-otp-for-users). Senders need the company Akeyless sign-in. Recipients only need Slack.

![Akeyless OTP in the Slack sidebar, and the /akeyless commands in a DM](https://slack-akeyless-272976565430.us-central1.run.app/assets/shot-1.jpg?v=20261208)

## Set a one-click company sign-in

Without this step, each sender picks **SAML** or **OIDC** on the sign-in page and pastes an access ID. You can make your company’s auth method the **Continue with company sign-in** button.

1. In the Akeyless console, open the SAML or OIDC auth method your team already uses.
2. Add this allowed redirect URI:

   `https://slack-akeyless-272976565430.us-central1.run.app/auth/callback`

3. Copy the auth method’s access ID. It starts with `p-`.
4. In any Slack channel, run one of these. Only a Workspace Admin, a Workspace Owner, or the person who installed the app can run it:

   ```
   /akeyless-setup p-xxxxxxxxxx saml
   ```

   Use `oidc` when the auth method is OIDC.

5. Optional. Add `strict` when senders must use only that auth method:

   ```
   /akeyless-setup p-xxxxxxxxxx saml strict
   ```

   Without `strict`, a sender can still enter a different SAML or OIDC access ID.

Slack replies with the access ID you set and reminds you to add the redirect URI. If sign-in fails for the team, the redirect URI is missing or the Akeyless email does not match the Slack email.

## Remove the app

In Slack, open **Manage apps**, find **Akeyless OTP**, and remove it from the workspace.

Uninstalling deletes that workspace’s Slack token, linked Akeyless sign-ins, unopened passwords, and passwords that were waiting while someone signed in. A password that was already viewed is already gone. Audit records, which never contain passwords, expire on their own.

## Troubleshooting for admins

| What people report | What to do |
| --- | --- |
| **This app is not allowed to be installed on this workspace** | Approve the request or install it yourself as an Owner or Admin. See [This app is not allowed](#this-app-is-not-allowed). |
| **Install the app in a single workspace** | The Slack prompt was an Enterprise Grid organization. Go back and choose one workspace. |
| **Only workspace admins, owners, or the person who installed the app can change the sign-in method** | Run `/akeyless-setup` from an admin, owner, or the original installer account. |
| Sign-in fails for everyone | Add `https://slack-akeyless-272976565430.us-central1.run.app/auth/callback` to the auth method’s allowed redirect URIs. Confirm `/akeyless-setup` used that method’s access ID and the right type, `saml` or `oidc`. |
| One person cannot sign in | Their Akeyless email and Slack email must be the same address. |
| A recipient never got a link | They may have turned off messages from apps. The sender’s confirmation names anyone who could not be reached. |
| **The Akeyless OTP app isn’t installed in this workspace** | The install did not finish, or the app was removed. Install it again from the link above. |

Questions about the install: [support@akeyless.io](mailto:support@akeyless.io).