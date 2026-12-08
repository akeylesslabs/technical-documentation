---
title: Use Akeyless OTP
hidden: false
---
Share a password in Slack without leaving it in the conversation. You type `/akeyless` and the password. The other person gets a private link, confirms who they are with Slack, sees the password once, and then it is deleted.

Your workspace admin installs Akeyless OTP once for everyone. You use it from any DM or channel. This page is for sending a password and for opening one that was sent to you. Installing and approving the app is covered in [Install Akeyless OTP for your workspace](slack-otp-for-admins).

## If Slack says the app is not allowed

Opening the install link can show:

> **This app is not allowed to be installed on this workspace.**
> Please ask a Workspace Admin to approve this app.

You may also see **Only certain users are allowed to add and edit integrations.**

Send that message to a Workspace Owner or Admin and ask them to approve **Akeyless OTP**. The steps are in the [admin guide](slack-otp-for-admins#this-app-is-not-allowed). After they approve it, **Akeyless OTP** shows under **Apps**, and `/akeyless` works in your chats. You do not install a separate copy for yourself.

## Send a password

1. Open a DM with the person you want to send it to. You can also start from a group DM or a channel.
2. Type `/akeyless`, a space, and the password, then press Enter.

   ```
   /akeyless Demo-Password-123!
   ```

3. The first time, and again after 12 hours, Slack opens **Sign in to send your password**. Click **Sign in with Akeyless**. The password you already typed stays encrypted for up to 20 minutes and is sent when sign-in finishes.

Slack does not post your command or the password. A one-time link appears in the chat. The first person who opens it, other than you, sees the password. You get a message saying who opened it.

To send it only to specific people, name them at the end. This works in any conversation, up to 10 people. Each person gets their own links, so one person opening theirs leaves the others’ links working:
```
/akeyless Demo-Password-123! @dana @omer
```

Named people receive the link from the **Akeyless OTP** app, under **Apps** in their sidebar.

![Typing /akeyless in a DM. Slack lists each Akeyless OTP command on its own row.](https://slack-akeyless-272976565430.us-central1.run.app/assets/shot-1.jpg?v=20261208)

### Sign in the first time

1. In the Slack window, click **Sign in with Akeyless**. Leave Slack open. The page should show your Slack name.
2. Click **Continue with company sign-in** when your admin has set one up. Otherwise choose **SAML** or **OIDC** and enter your auth method’s access ID. It starts with `p-`.
3. Sign in on your company’s page (Okta, Microsoft Entra ID, Google Workspace, Ping, OneLogin, or whichever provider your company uses with Akeyless).

Your Akeyless email must be the same as your Slack email. You stay signed in for 12 hours. The app never asks for your Akeyless password inside Slack, and it does not keep the Akeyless token.

If sign-in takes too long to post the link, Slack opens the share form with the password already filled in. Choose the people and click **Encrypt & share**.

![The sign-in window. The password is held encrypted for 20 minutes while you sign in with Akeyless.](https://slack-akeyless-272976565430.us-central1.run.app/assets/shot-3.jpg?v=20261208)

## Add a note or a shorter expiry

Run `/akeyless-share` when you want a label or a shorter lifetime. You can name people in the command so the form opens with them selected:

```
/akeyless-share @dana @omer
```

| Field | What to enter |
| --- | --- |
| **Send to** | Up to 10 people. Each person gets their own one-time link. |
| **Password** | The secret, up to 3,000 characters. |
| **Note** | Optional label such as `Staging DB admin`, up to 150 characters. The note is visible and is not encrypted, so keep the secret in **Password** only. |
| **Delete after** | How long an *unopened* link lasts: 1, 8, or 24 hours. The password is still deleted the moment someone reveals it. |

Click **Encrypt & share**.

A password sent with `/akeyless` and the password on the same line lasts 24 hours if nobody opens it.

![The share form: people, password, note, and how long an unopened link lasts.](https://slack-akeyless-272976565430.us-central1.run.app/assets/shot-4.jpg?v=20261208)

### Where the messages go

| Who | What they get |
| --- | --- |
| Each person you named | A message from **Akeyless OTP** with **Open password link**, the note, and when it expires. |
| You | A confirmation in your own **Akeyless OTP** messages, then another message when someone views the password. |
| The DM or channel where you ran the command | A short notice such as “Dana shared a password with @Omer”, with **Open in Akeyless**. The notice has no password and no link, because other people can see that conversation. |

The link itself stays in the recipient’s **Akeyless OTP** messages. Type the password only in `/akeyless` or in the form, never in the normal message box.

![The recipient gets Open password link. After they open it, you get a message that they viewed it and it was deleted.](https://slack-akeyless-272976565430.us-central1.run.app/assets/shot-2.jpg?v=20261208)

## Open a password someone sent you

1. Open **Akeyless OTP** under **Apps**, or click **Open in Akeyless** on the notice in your DM with the sender.
2. Click **Open password link**.
3. Click **Continue with Slack**. This checks that you are the Slack user the password was sent to.
4. Click **Reveal password**.
5. Copy it. The page clears the password after 30 seconds, and when you close the tab.

The password is deleted from storage the moment you reveal it. The sender is told that you viewed it. The same link will not open again. Ask the sender to share it again if you need it.

A link posted in a chat with `/akeyless` and no names opens for the first person in the workspace who reveals it, other than the sender. A link sent with `@someone` opens only for that person. Forwarding either link does not let someone else read the password.

![The reveal page. The password is shown once, then the page clears it.](https://slack-akeyless-272976565430.us-central1.run.app/assets/shot-5.jpg?v=20261208)

## Commands

Type `/akeyless` and Slack lists each command on its own row. Older commands with a space, such as `/akeyless share`, still work.

| Command | What it does |
| --- | --- |
| `/akeyless <password>` | Posts a one-time link in this conversation. The first person to open it, other than you, sees the password. |
| `/akeyless <password> @person …` | Sends each named person their own private link. Up to 10 people. |
| `/akeyless-share [@person …]` | Opens the form: people, password, note, and expiry. |
| `/akeyless-login` | Opens Akeyless sign-in before you share. Sharing also opens it when your 12 hours are up. |
| `/akeyless-logout` | Unlinks your Akeyless sign-in from Slack. Passwords you already sent keep working until they expire or are viewed. |
| `/akeyless-help` | Lists these commands in Slack. |

`/akeyless-setup` is for workspace admins. It is described in the [admin guide](slack-otp-for-admins#set-a-one-click-company-sign-in).

## When something else appears

| Message | What it means |
| --- | --- |
| **This link is no longer valid** or **Already viewed or expired** | Someone already opened it, or nobody opened it before the expiry. Ask the sender to share it again. |
| **This link isn’t for you** or **Shared with a different Slack user** | You are signed in to Slack as someone else, or the link was forwarded. Only the intended person can open it. Your attempt does not use up their one view. |
| **You shared this password** | You opened your own link. It stays available for the recipient. You get a message when they view it. |
| **The Akeyless OTP app isn’t installed in this workspace** | An admin still needs to install or approve it. Send them the [admin guide](slack-otp-for-admins). |
| A form opened instead of sending | The link could not be posted in that conversation, often because sign-in took longer than the hold time. Pick the recipients in the form. The password is already filled in. |
| Sign-in fails | Use the Akeyless account whose email matches Slack. If company sign-in fails for the whole team, an admin needs to allow the app’s redirect URI. That step is in the [admin guide](slack-otp-for-admins#set-a-one-click-company-sign-in). |
| Someone you named got no link | They may have turned off messages from apps. Your confirmation lists anyone who could not be reached. |

## What happens to the password

- It is encrypted before it is stored. A key that exists only in the recipient’s link is required to read it, together with a key protected by a hardware security module.
- It is deleted the moment it is revealed. If nobody opens it, it is deleted after the time you chose: 1, 8, or 24 hours. A quick `/akeyless` share uses 24 hours.
- Slack never posts the command or the password into the conversation history.
- You cannot open a password you sent, so an accidental click cannot use up the recipient’s one view. To try the flow, send one to a colleague.
- If you sent it to the wrong person, they can open it until it expires. Share a new password with the right person, and change the original password if that matters.

The same steps are available in Slack from the welcome message, and on the [user guide](https://slack-akeyless-272976565430.us-central1.run.app/guide) linked from the app. For install approval, use the [admin guide](slack-otp-for-admins).