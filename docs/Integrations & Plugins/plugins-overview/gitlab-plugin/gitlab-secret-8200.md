---
title: GitLab Secrets Plugin
deprecated: false
hidden: false
metadata:
  robots: index
---
Akeyless integrates with GitLab CI/CD pipelines through GitLab's native [external secrets integration](https://docs.gitlab.com/ci/secrets/), using the Akeyless [Gateway](https://docs.akeyless.io/docs/gateway-overview) on port `8200` as the backend server. GitLab authenticates to Akeyless and reads secrets from it using its standard configuration.

Akeyless develops, maintains, and supports this integration. The Gateway serves, on port `8200`, the API that GitLab's secrets integration expects. The `id_tokens`, `secrets`, `vault`, `engine`, `path`, and `field` keywords and the `VAULT_*` variables used throughout this page belong to GitLab's own syntax; Akeyless implements only the server side those keywords talk to.

When a job runs, GitLab uses the `vault:` keyword and the `VAULT_*` variables to request the secret from `https://<Your-Gateway-URL>:8200`, and the Akeyless Gateway returns it.

This integration can serve [Static Secrets](https://docs.akeyless.io/docs/static-secrets), [Dynamic Secrets](https://docs.akeyless.io/docs/how-to-create-dynamic-secret), and [Rotated Secrets](https://docs.akeyless.io/docs/rotated-secrets) to GitLab jobs.

## Prerequisites

* A GitLab **Premium** or **Ultimate** account (GitLab.com or self-managed). The `secrets:` keyword isn't available on GitLab Free.
* These sections are required in the job: `id_tokens`, `secrets`.
* An Akeyless [OAuth2.0/JWT Auth Method](https://docs.akeyless.io/docs/auth-with-oauth-jwt), created in the next section.
* An Akeyless **Gateway**.
* Network access from your GitLab Runners to the Akeyless **Gateway** at `https://<Your-Gateway-URL>:8200`.
* A TLS certificate on port 8200 that matches `<Your-Gateway-URL>` and that your GitLab Runners trust. If the certificate is issued by a private or internal CA, add that CA certificate to the trust store of every Runner host; otherwise the Runner can't connect to the Gateway and the job fails before it fetches any secret.
* Port 8200 enabled on the Gateway: turn on the [Vault Proxy service](https://github.com/akeylesslabs/helm-charts/blob/c8619bd7e7129cd129843bf60595fef75f4665a4/charts/akeyless-gateway/values.yaml#L393) in the Gateway Helm chart values.
* The Gateway default route version set to `2` using the Akeyless CLI. See the [CLI reference](https://docs.akeyless.io/docs/cli-reference-gateway#gateway-update-defaults).

## Configure Akeyless

### 1. Create an OAuth2.0/JWT Auth Method

Create an [OAuth2.0/JWT Auth Method](https://docs.akeyless.io/docs/auth-with-oauth-jwt) that trusts GitLab's JSON Web Key Set (JWKS):

* **GitLab.com**: `https://gitlab.com/oauth/discovery/keys`
* **Self-managed**: `https://<your-gitlab-host>/oauth/discovery/keys`

Set the Auth Method's **Audience** to the same value you will use as the `aud` of the `id_tokens` entry in your job, for example `https://<Your-Gateway-URL>:8000`. The Audience is only compared with the job's `aud` claim and isn't used to connect, so it doesn't need to match `VAULT_SERVER_URL`.

Set the **Unique Identifier** to a claim that identifies the project rather than a person, such as `project_path`. GitLab jobs authenticate as automation, so a project-level claim is a more accurate identity than `user_login`, which holds the user who triggered the pipeline.

**CLI:**

```shell
akeyless auth-method create oauth2 \
--name /GitLab/JWT \
--jwks-uri https://gitlab.com/oauth/discovery/keys \
--unique-identifier project_path \
--audience https://<Your-Gateway-URL>:8000
```

<Callout icon="ℹ️" theme="info">
  ### **Self-managed GitLab on a private network:**

  If your GitLab instance's JWKS URL can't be reached from Akeyless SaaS, use the Gateway option so your Gateway fetches the keys instead. In the CLI, add `--gateway-url https://<Your-Gateway-URL>:8000`. For details, see [OAuth2.0/JWT Auth Method](https://docs.akeyless.io/docs/auth-with-oauth-jwt).
</Callout>

**Console:**

1. Log in to the Akeyless Console and go to **Users & Auth Methods > ⊕ New > OAuth2.0/JWT**, then click **Next →**.
2. Set the **JWKS URL** to GitLab's discovery endpoint.
3. Set the **Unique Identifier** to `project_path`.
4. Set the **Audience URL** to match the `aud` your job will send, for example `https://<Your-Gateway-URL>:8000`.
5. If your GitLab instance is on a private network, select your Gateway.
6. Click **Finish**.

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
--path '/secret/production/*' \
--capability read

akeyless assoc-role-am \
--role-name /GitLab/CI-Role \
--am-name /GitLab/JWT \
--sub-claims project_id=42
```

To restrict access further, for example to jobs on a protected `main` branch only, add more Sub-Claims such as `ref=main`, `ref_type=branch`, and `ref_protected=true`.

**Console:** Create the role under **Access Roles**, add a rule granting **Read** on the relevant path(s), then associate it with the `/GitLab/JWT` Auth Method and add the Sub-Claims.

### 3. Create a Secret

**Static Secret:** Create a [Static Secret](https://docs.akeyless.io/docs/static-secrets) with a JSON value. Each key in the JSON becomes a field your job can read.

```shell
akeyless create-secret \
--name /secret/production/db \
--format json \
--value '{"password": "s3cr3t"}'
```

**Dynamic Secret or Rotated Secret:** Create the secret as usual, for example a [Database Dynamic Secret](https://docs.akeyless.io/docs/database-dynamic-secrets) or a [Database Rotated Secret](https://docs.akeyless.io/docs/database-rotated-secret). No extra settings are needed. Akeyless detects the item type and returns the credentials. Make sure the Access Role grants `read` on the secret's path.

## Set CI/CD Variables

In your GitLab project, go to **Settings > CI/CD > Variables** and add the following variables, which GitLab's secrets integration uses:

| Variable           | Required | Description                                                                                                                |
| :----------------- | :------- | :------------------------------------------------------------------------------------------------------------------------- |
| `VAULT_SERVER_URL` | Yes      | The Akeyless Gateway endpoint: `https://<Your-Gateway-URL>:8200`. Don't add a path; GitLab appends `/v1/...` itself.       |
| `VAULT_AUTH_ROLE`  | Yes      | The Akeyless Access ID of the OAuth2.0/JWT Auth Method created above.                                                      |
| `VAULT_AUTH_PATH`  | No       | The auth mount path. The Gateway only serves logins at `jwt`, which is also GitLab's default, so you can leave this unset. |

## Use Secrets in a CI/CD Job

In a job, declare an `id_tokens` entry whose `aud` matches the Auth Method's audience, then reference secrets with the `secrets:` keyword's `vault:` field and pass the token with `token: $VAULT_ID_TOKEN`.

`vault:` can use the short form `<path>/<field>@<mount>`, or the long form with `engine`, `path`, and `field`. Akeyless resolves the secret by first looking for the Akeyless item `/<mount>/<path>`, and if that doesn't exist, `/<path>`. The `field` selects a key from the secret's value.

Paths in the job never start with a slash. Write the mount as `secret` and the path as `production/db`, not `/secret` or `/production/db`. Akeyless adds the leading slash when it looks up the Akeyless item, so the job path `production/db` under the mount `secret` resolves to the Akeyless item `/secret/production/db`. Paths are case-sensitive and must match the Akeyless item name exactly.

By default, GitLab writes the fetched secret to a temporary file and points the CI/CD variable at that file's path. Set `file: false` to have GitLab put the secret value directly into the variable instead.

### Job Log Masking

GitLab's native secrets integration treats a secret fetched through it the same as any other GitLab-managed CI/CD secret: GitLab automatically masks the exact value wherever it would otherwise be printed in the job log, with no Akeyless-specific setup required. Because masking is a string match on the value GitLab received, it hides only that exact value, not a derived or re-encoded form of it (for example, a value a script transforms before printing it).

<Callout icon="⚠️" theme="warn">
  ### **Choose the engine by secret type:**

  The Gateway returns the fields of Dynamic Secrets and Rotated Secrets at the top level of the response (KV v1 format). Use `kv-v1` for them; a `kv-v2` reference, including the short form `<path>/<field>@<mount>`, won't find the field. Static Secrets work with both `kv-v1` and `kv-v2`. In all cases, set the Gateway route version to `2` (see [Prerequisites](#prerequisites)).
</Callout>

### Static Secret

The job gets the secret's value.

```yaml KV v2
job:
  id_tokens:
    VAULT_ID_TOKEN:
      aud: https://<Your-Gateway-URL>:8000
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
```yaml KV v2, short form
job:
  id_tokens:
    VAULT_ID_TOKEN:
      aud: https://<Your-Gateway-URL>:8000
  secrets:
    DATABASE_PASSWORD:
      vault: production/db/password@secret
      file: false
      token: $VAULT_ID_TOKEN
  script:
    - echo "Fetching secrets from Akeyless"
```
```yaml KV v1
job:
  id_tokens:
    VAULT_ID_TOKEN:
      aud: https://<Your-Gateway-URL>:8000
  secrets:
    DATABASE_PASSWORD:
      vault:
        engine:
          name: kv-v1
          path: secret
        path: production/db
        field: password
      file: false
      token: $VAULT_ID_TOKEN
  script:
    - echo "Fetching secrets from Akeyless"
```

<Callout icon="ℹ️" theme="info">
  ### **Mount names with KV v1:**

  Don't use `database` or `aws` as the KV v1 mount (`engine.path`). The Gateway rejects KV v1 reads on these mount names.
</Callout>

Where:

* `VAULT_SERVER_URL` is set as a CI/CD variable, not in the YAML; the `aud` above should match the Auth Method's audience.
* `secret` is the mount and `production/db` is the path, both without a leading slash. Together they resolve to the Akeyless item `/secret/production/db`, or `/production/db` if the first doesn't exist. The item must exist, and the Access Role must grant `read` on it.
* `password` is a key in that item's JSON value.

### Rotated Secret

The Gateway returns its credentials as `username` and `password`.

```yaml KV v1
job:
  id_tokens:
    VAULT_ID_TOKEN:
      aud: https://<Your-Gateway-URL>:8000
  secrets:
    DB_USERNAME:
      vault:
        engine:
          name: kv-v1
          path: secret
        path: production/db-rotated
        field: username
      file: false
      token: $VAULT_ID_TOKEN
    DB_PASSWORD:
      vault:
        engine:
          name: kv-v1
          path: secret
        path: production/db-rotated
        field: password
      file: false
      token: $VAULT_ID_TOKEN
  script:
    - echo "Fetching rotated credentials from Akeyless"
```

Where:

* `secret` is the mount and `production/db-rotated` is the path, both without a leading slash. Together they resolve to the Akeyless item `/secret/production/db-rotated`, or `/production/db-rotated` if the first doesn't exist. The item must exist, and the Access Role must grant `read` on it.
* `username` and `password` are the keys the Rotated Secret returns.

### Dynamic Secret

Each read generates a new credential, which expires at the end of the Dynamic Secret's TTL. The Gateway returns the credential's keys at the top level, with `user` renamed to `username`.

```yaml KV v1
job:
  id_tokens:
    VAULT_ID_TOKEN:
      aud: https://<Your-Gateway-URL>:8000
  secrets:
    DB_PASSWORD:
      vault:
        engine:
          name: kv-v1
          path: secret
        path: production/mysql-dynamic
        field: password
      file: false
      token: $VAULT_ID_TOKEN
  script:
    - echo "Fetching a dynamic credential from Akeyless"
```

<Callout icon="⚠️" theme="warn">
  ### **One credential per&#x20;**`secrets:`**&#x20;entry:**

  GitLab fetches each `secrets:` entry with a separate request, and each request to a Dynamic Secret generates a new credential. If a job reads `username` and `password` as two entries, they come from two different credentials. When a job needs a matching username and password, use a Rotated Secret.
</Callout>

Where:

* `secret` is the mount and `production/mysql-dynamic` is the path, both without a leading slash. Together they resolve to the Akeyless item `/secret/production/mysql-dynamic`, or `/production/mysql-dynamic` if the first doesn't exist. The item must exist, and the Access Role must grant `read` on it.
* `password` is one of the keys the Dynamic Secret returns. The available keys depend on the Dynamic Secret's type.
