---
title: Akeyless OTP for Slack
deprecated: false
hidden: false
metadata:
  robots: index
---
Akeyless OTP lets people in a Slack workspace share a password, API key, or other secret without leaving it in the channel history. The recipient gets a private link, confirms who they are with Sign in with Slack, sees the secret once, and then it is deleted.

One install covers the whole workspace. After that, every member can use the `/akeyless` commands. Senders sign in with the company’s Akeyless account (SAML or OIDC). Recipients only need Slack.

Use the guide for your role:

| You are | Start here |
| --- | --- |
| A Workspace Owner, Admin, or the person installing the app | [Install Akeyless OTP for your workspace](slack-otp-for-admins) |
| Anyone sending or opening a password | [Use Akeyless OTP](slack-otp-for-users) |

If a teammate sees **“This app is not allowed to be installed on this workspace”**, that is a Slack approval setting. The [admin guide](slack-otp-for-admins#this-app-is-not-allowed) explains how to approve the app so the rest of the workspace can use it.
