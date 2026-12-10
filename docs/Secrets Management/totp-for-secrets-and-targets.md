---
title: TOTP for Secrets and Targets
deprecated: false
hidden: false
metadata:
  robots: index
---
You can store a TOTP (Time-based One-Time Password) seed on a **static secret**, a **rotated secret**, or a **target**. Akeyless then shows the current one-time code next to the credentials, so the account's sign-in details and its MFA code are kept together.

The seed is saved in a custom field named `otpauth`. It is stored inside the item's encrypted value and is protected by the same key as the item.

## Supported Items

| Item | Supported types |
|---|---|
| **Static secrets** | Password items, and secrets in `json` or `key-value` format |
| **Rotated secrets** | All rotated secret types, except rotated secrets that use the **Target** rotator. For those, set the seed on the target instead |
| **Targets** | Targets that store a user sign-in: Alibaba Cloud, AWS, Azure, Docker Hub, F5 BIG-IP, HashiCorp Vault, LDAP, Okta, Splunk, SSH, Web, and Windows |

Targets that authenticate with keys or service accounts, such as GCP or database targets, don't support a TOTP seed.

## Seed Format

The `otpauth` field accepts either of these:

* **A Base32 setup key**, as shown by the service when you set up MFA, for example `JBSWY3DPEHPK3PXP`. Spaces and hyphens are ignored. The code uses the standard TOTP settings: 6 digits, a 30-second period, and SHA-1.
* **A full `otpauth://totp/` URI**, as encoded in the setup QR code, for example `otpauth://totp/Example:alice?secret=JBSWY3DPEHPK3PXP&issuer=Example`. The code uses the digits (6 or 8), period, and algorithm set in the URI.

Counter-based (`otpauth://hotp/`) seeds aren't supported.

## Add a TOTP Seed

### Static Secret

Add `--custom-field otpauth=<seed>` to a password item:

```shell
akeyless create-secret \
--name /prod/github-admin \
--type password \
--username admin \
--password '<password>' \
--custom-field otpauth='<seed>'
```

To a `json` or `key-value` secret, `otpauth` is added as a key in the secret value:

```shell
akeyless create-secret \
--name /prod/vendor-portal \
--format json \
--value '{"username":"admin","password":"<password>"}' \
--custom-field otpauth='<seed>'
```

If the value already has an `otpauth` key, the command fails.

### Rotated Secret

Add `--custom-field otpauth=<seed>` to the `rotated-secret create-<type>` or `rotated-secret update-<type>` command, for example:

```shell
akeyless rotated-secret create-ldap \
--name /prod/ldap-admin \
--target-name /targets/ldap \
--authentication-credentials use-target-creds \
--rotator-type target \
--custom-field otpauth='<seed>'
```

Rotation changes only the credentials. The TOTP seed stays the same after each rotation.

### Target

Add `--custom-field otpauth=<seed>` to the `target create-<type>` or `target update-<type>` command, for example:

```shell
akeyless target create-ldap \
--name /targets/ldap \
--ldap-url 'ldaps://ldap.example.com:636' \
--bind-dn 'cn=admin,dc=example,dc=com' \
--bind-dn-password '<password>' \
--custom-field otpauth='<seed>'
```

> **Note:** For rotated secrets and targets, `--custom-field` on an update **replaces all stored custom fields**. A field you don't send is removed. Always send `otpauth` again when you update other custom fields.

### Console

When you create or edit a static secret, rotated secret, or supported target, add the TOTP seed in the item's **TOTP** field. In edit mode, the seed is shown so you can change it. In view mode, only the current code is shown.

## Get the Current Code

When the CLI returns an item that has a TOTP seed, it shows the current code in an `otp` field instead of the seed:

```shell
akeyless get-secret-value --name /prod/github-admin
akeyless get-rotated-secret-value --name /prod/ldap-admin
akeyless get-target-details --name /targets/ldap
```

Example output:

```json
{
  "username": "admin",
  "password": "<password>",
  "otp": "492039"
}
```

* The CLI generates the code locally from the seed. The code is valid only for its current time step, so make sure the machine's clock is accurate.
* With `--jq-expression`, the CLI works on the stored value, including the `otpauth` seed.
* The API and SDKs return the stored `otpauth` seed, not a code. Generate the code with any standard TOTP library.

## Permissions

The TOTP seed follows the item's existing access rules. Any identity with `read` permission on the item can read the seed. No extra permission is needed or available.

## Universal Secrets Connector

The TOTP seed is never synced to external secret stores:

* **Static secrets and password items:** the `otpauth` key is removed from the synced value. All other keys sync as usual.
* **Rotated secrets:** the item's custom fields are not synced.

If a `jq_secret_filter` returns only the seed, for example `.otpauth`, the result is empty after the seed is removed. The sync then fails, and the remote secret isn't changed.

Seeds that an older Gateway already synced stay in the remote store and its version history. Delete those versions, or replace the seed.