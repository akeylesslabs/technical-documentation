---
title: GitLab Secrets Plugin - deprecated
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
Akeyless integrates with GitLab CI/CD pipelines through GitLab's native Vault Integration, using Akeyless [HVP](https://docs.akeyless.io/docs/hashicorp-vault-proxy) as the backend server. GitLab authenticates to HVP and reads secrets from it using its standard `vault` configuration, with no changes to its built-in Vault Integration, while HVP transparently exchanges GitLab's token for an Akeyless token and fetches the secret from Akeyless.

## Prerequisites

* A GitLab tier that includes the Vault Integration. GitLab lists this as available on Premium and Ultimate; check GitLab's documentation to confirm this applies to your plan.
* The `id_tokens` keyword in your `.gitlab-ci.yml`.
* An Akeyless account.

## Configure Akeyless

### 1. Create an OAuth2.0/JWT Auth Method

Create an [OAuth2.0/JWT Auth Method](https://docs.akeyless.io/docs/oauth20jwt) that trusts GitLab's JSON Web Key Set (JWKS):

* **GitLab.com**: `https://gitlab.com/oauth/discovery/keys`
* **Self-managed**: `https://<your-gitlab-host>/oauth/discovery/keys`

Set the Auth Method's **Audience** to the same value you will use as the `aud` of the `id_tokens` entry in your job (for example, your `VAULT_SERVER_URL`).

**CLI:**

```shell
akeyless auth-method create oauth2 \
--name /GitLab/JWT \
--jwks-uri https://gitlab.com/oauth/discovery/keys \
--unique-identifier user_login \
--audience https://hvp.akeyless.io
```

**Console:**

1. Log in to the Akeyless Console and go to **Users & Auth Methods > ⊕ New > OAuth2.0/JWT**, then click **Next →**.
2. Set the **JWKS URL** to GitLab's discovery endpoint.
3. Set the **Audience URL** to match the `aud` your job will send.
4. Click **Finish**.

### 2. Create an Access Role and Associate Sub-Claims

Create an [Access Role](https://docs.akeyless.io/docs/rbac) with `read` permission on the secret(s) the pipeline needs, and associate it with the Auth Method using [Sub-Claims](https://docs.akeyless.io/docs/sub-claims) to restrict which GitLab jobs can authenticate. Use the claims GitLab includes in its ID token payload, such as `project_id` or `namespace_id`, `ref`, `ref_type`, and `ref_protected`.

<Callout icon="⚠️" theme="warn">
  ### **Warning:**

  Always bind your Access Role to `project_id` or `namespace_id` in the Sub-Claims. Without one of these, any job on the GitLab instance that presents a valid ID token could authenticate with this Auth Method.
</Callout>

**CLI:**

```shell
akeyless create-role --name /GitLab/CI-Role

akeyless set-role-rule \
--role-name /GitLab/CI-Role \
--path '/secret/production/db' \
--capability read

akeyless assoc-role-am \
--role-name /GitLab/CI-Role \
--am-name /GitLab/JWT \
--sub-claims project_id=42
```

To restrict access further, for example to jobs on a protected `main` branch only, add more Sub-Claims such as `ref=main`, `ref_type=branch`, and `ref_protected=true`.

**Console:** Create the role under **Access Roles**, add a rule granting **Read** on the relevant path(s), then associate it with the `/GitLab/JWT` Auth Method and add the Sub-Claims.

### 3. Create a Static Secret

Create a [Static Secret](https://docs.akeyless.io/docs/static-secrets) with a JSON value. Each key in the JSON becomes a field your job can read.

**CLI:**

```shell
akeyless create-secret \
--name /secret/production/db \
--format json \
--value '{"password": "s3cr3t"}'
```

**Console:** Create a new static secret at the chosen path, and set its value to a JSON object whose keys are the fields your jobs will reference.

## Set CI/CD Variables

In your GitLab project, go to **Settings > CI/CD > Variables** and add the following variables, which GitLab's Vault Integration uses:

| Variable           | Required | Description                                                                                                            |
| :----------------- | :------- | :--------------------------------------------------------------------------------------------------------------------- |
| `VAULT_SERVER_URL` | Yes      | The HVP endpoint: `https://hvp.akeyless.io` for Akeyless SaaS, or `https://<Your-Gateway-URL>:8000/hvp` for a Gateway. |
| `VAULT_AUTH_ROLE`  | Yes      | The **Access ID** of the OAuth2.0/JWT Auth Method created above.                                                       |
| `VAULT_AUTH_PATH`  | No       | The auth mount path. HVP only serves logins at `jwt`, which is also GitLab's default, so you can leave this unset.     |

<Callout icon="ℹ️" theme="info">
  ### **No Namespaces:**

  Don't set `VAULT_NAMESPACE`. HVP does not support namespaces.
</Callout>

<Callout icon="⚠️" theme="warn">
  ### **VAULT_AUTH_ROLE is required:**

  GitLab's Vault Integration treats the role as optional, but HVP requires it. HVP uses it as the Access ID of the Akeyless Auth Method to authenticate against, and rejects the login if it's missing.
</Callout>

## Use Secrets in a CI/CD Job

In a job, declare an `id_tokens` entry whose `aud` matches the Auth Method's audience, then reference secrets with the `secrets:` keyword's `vault:` field and pass the token with `token: $VAULT_ID_TOKEN`.

For a KV v2-style secret, `vault:` can use the short form `<path>/<field>@<mount>`, or the long form with `engine`, `path`, and `field`. HVP resolves the secret by first looking for the Akeyless item at `/<mount>/<path>`, and if that doesn't exist, at `/<path>`. The `field` selects a key from the secret's JSON value.

By default, GitLab writes the fetched secret to a temporary file and points the CI/CD variable at that file's path. Set `file: false` to have GitLab put the secret value directly into the variable instead.

**Example: Akeyless SaaS HVP**

```yaml
job:
  id_tokens:
    VAULT_ID_TOKEN:
      aud: https://hvp.akeyless.io
  secrets:
    DATABASE_PASSWORD:
      vault: production/db/password@secret
      file: false
      token: $VAULT_ID_TOKEN
  script:
    - echo "Fetching secrets from Akeyless"
```

**Example: Gateway HVP**

```yaml
job:
  id_tokens:
    VAULT_ID_TOKEN:
      aud: https://<Your-Gateway-URL>:8000/hvp
  secrets:
    DATABASE_PASSWORD:
      vault:
        engine:
          name: kv-v2
          path: secret
        path: production/db
        field: password
      file: false
      token: $VAULT_ID_TOKEN
  script:
    - echo "Fetching secrets from Akeyless"
```

Where:

* `VAULT_SERVER_URL` is set as a CI/CD variable, not in the YAML; the `aud` above should match it.
* `secret` is the mount used in this example. The Akeyless item `/secret/production/db` (or `/production/db`) must exist, and the Access Role must grant `read` on it.
* `password` is a key in that item's JSON value.

## Troubleshooting

* **TLS error for a self-signed Gateway certificate**: Set the `VAULT_CACERT` CI/CD variable to the Gateway's CA certificate, or trust that CA on the GitLab Runner.
* `secret not found`: Confirm the mount and path resolve to an existing Akeyless item (`/<mount>/<path>` or `/<path>`), and that the Access Role associated with the Auth Method grants `read` on that path.
* **Login fails**: Confirm `VAULT_AUTH_ROLE` is set to the Auth Method's Access ID, the `aud` in `id_tokens` matches the Auth Method's configured audience, and the job's claims (`project_id`/`namespace_id`, `ref`, `ref_type`, `ref_protected`) match the Sub-Claims on the role association.