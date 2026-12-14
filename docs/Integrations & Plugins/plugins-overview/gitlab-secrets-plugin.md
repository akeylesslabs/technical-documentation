---
title: Gitlab Secrets Plugin
deprecated: false
hidden: true
metadata:
  robots: index
---
Akeyless integrates with GitLab CI/CD pipelines through GitLab's native [Vault Integration](https://docs.gitlab.com/ci/secrets/hashicorp_vault/), using Akeyless [HVP](https://docs.akeyless.io/docs/hashicorp-vault-proxy) as the backend server. GitLab authenticates to Akeyless and reads secrets from it using its standard configuration.

Akeyless develops, maintains, and supports this integration. HVP is an Akeyless component that speaks the API GitLab's Vault Integration expects. The `id_tokens`, `secrets`, `vault`, `engine`, `path`, and `field` keywords used throughout this page belong to GitLab's own Vault Integration syntax,  Akeyless implements only the server side those keywords talk to.

"Vault" is the name of GitLab's feature, not an Akeyless product. GitLab uses the `vault:` keyword and the `VAULT_SERVER_URL`, `VAULT_AUTH_ROLE`, and `VAULT_AUTH_PATH` variables, and the `VAULT_ID_TOKEN` token, to call the plugin, and the Akeyless [Gateway](https://docs.akeyless.io/docs/gateway) (HVP) answers those calls.

This integration can serve [Static Secrets](https://docs.akeyless.io/docs/static-secrets), [Dynamic Secrets](https://docs.akeyless.io/docs/how-to-create-dynamic-secret), and [Rotated Secrets](https://docs.akeyless.io/docs/rotated-secrets) to GitLab jobs.

## Prerequisites

* A GitLab Account
* These sections are required in the job: `id_tokens`, `secrets`.
* An Akeyless [OAuth2.0/JWT Auth Method](https://docs.akeyless.io/docs/auth-with-oauth-jwt)**&#x20;**&#x4D;ethod, created in the next section.
* An Akeyless **Gateway**.
* Network access from your GitLab Runners to the Akeyless **Gateway**:
  * **Gateway**: `https://<Your-Gateway-URL>:8000/hvp`. HVP runs on every Gateway and is served on port 8000 by default, so no extra configuration is needed.
  * **Gateway, direct HVP port (optional)**: `https://<Your-Gateway-URL>:8200`. To expose port 8200, set the following in the Gateway Helm chart values, and allow port 8200 through any firewall or load balancer between the Runners and the Gateway:
* Before running a job, check that the Gateway is set up correctly:
  * The HVP route version is set to `2`:

    ```shell
    akeyless gateway update defaults --hvp-route-version 2
    ```

    <Callout icon="⚠" theme="warn">
      ### **Warning:**

      Changing the HVP route version restarts the Gateway.
    </Callout>
  * The runner can reach `https://<Your-Gateway-URL>:8000/hvp`.
  * For self-managed GitLab on a private network, `gateway-url` is set so the Gateway can fetch the JWKS keys.

  For details on Gateway settings, see the [Gateway CLI reference](https://docs.akeyless.io/docs/cli-reference-gateway).

## Configure Akeyless

### 1. Create an OAuth2.0/JWT Auth Method

Create an [OAuth2.0/JWT Auth Method](https://docs.akeyless.io/docs/auth-with-oauth-jwt) that trusts GitLab's JSON Web Key Set (JWKS):

* **GitLab.com**: `https://gitlab.com/oauth/discovery/keys`
* **Self-managed**: `https://<your-gitlab-host>/oauth/discovery/keys`

Set the Auth Method's **Audience** to the same value you will use as the `aud` of the `id_tokens` entry in your job.

Set the **Unique Identifier** to a claim that identifies the project rather than a person, such as `project_path`. GitLab jobs authenticate as automation, so a project-level claim is a more accurate identity than `user_login`, which holds the user who triggered the pipeline.

**CLI:**

```shell
akeyless auth-method create oauth2 \
--name /GitLab/JWT \
--jwks-uri https://gitlab.com/oauth/discovery/keys \
--unique-identifier project_path \
--audience https://<Your-Gateway-URL>:8000/hvp
```

<Callout icon="ℹ️" theme="info">
  ### **Self-managed GitLab on a private network:**

  If your GitLab instance's JWKS URL can't be reached from Akeyless SaaS, use the Gateway option so your Gateway fetches the keys instead. In the CLI, add `gateway-url https://<Your-Gateway-URL>:8000`. For details, see [OAuth2.0/JWT Auth Method](https://docs.akeyless.io/docs/auth-with-oauth-jwt).
</Callout>

**Console:**

1. Log in to the Akeyless Console and go to **Users & Auth Methods > ⊕ New > OAuth2.0/JWT**, then click **Next →**.
2. Set the **JWKS URL** to GitLab's discovery endpoint.
3. Set the **Unique Identifier** to `project_path`.
4. Set the **Audience URL** to match the `aud` your job will send.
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

In your GitLab project, go to **Settings > CI/CD > Variables** and add the following variables, which GitLab's Vault Integration uses:

| Variable           | Required | Description                                                                                                                                       |
| :----------------- | :------- | :------------------------------------------------------------------------------------------------------------------------------------------------ |
| `VAULT_SERVER_URL` | Yes      | The Akeyless Gateway endpoint:  `https://<Your-Gateway-URL>:8000/hvp` for a Gateway, or `https://<Your-Gateway-URL>:8200` if you exposed the port |
| `VAULT_AUTH_ROLE`  | Yes      | The Akeyless Access ID of the OAuth2.0/JWT Auth Method created above.                                                                             |
| `VAULT_AUTH_PATH`  | No       | The auth mount path. HVP only serves logins at `jwt`, which is also GitLab's default, so you can leave this unset.                                |

## Use Secrets in a CI/CD Job

In a job, declare an `id_tokens` entry whose `aud` matches the Auth Method's audience, then reference secrets with the `secrets:` keyword's `vault:` field and pass the token with `token: $VAULT_ID_TOKEN`.

`vault:` can use the short form `<path>/<field>@<mount>`, or the long form with `engine`, `path`, and `field`. Akelyess resolves the secret by first looking for the Akeyless item `/<mount>/<path>`, and if that doesn't exist, `/<path>`. The `field` selects a key from the secret's value.

Paths in the job never start with a slash. Write the mount as `secret` and the path as `production/db`, not `/secret` or `/production/db`. Akeyless adds the leading slash when it looks up the Akeyless item, so the job path `production/db` under the mount `secret` resolves to the Akeyless item `/secret/production/db`. Paths are case-sensitive and must match the Akeyless item name exactly.

By default, GitLab writes the fetched secret to a temporary file and points the CI/CD variable at that file's path. Set `file: false` to have GitLab put the secret value directly into the variable instead.

### Job Log Masking

GitLab's native Secrets plugin integration treats a secret fetched through the plugin the same as any other GitLab-managed CI/CD secret: GitLab automatically masks the exact value wherever it would otherwise be printed in the job log, with no Akeyless-specific setup required. Because masking is a string match on the value GitLab received, it hides only that exact value, not a derived or re-encoded form of it (for example, a value a script transforms before printing it). Akeyless has validated this masking for Static, Dynamic, and Rotated Secrets retrieved through the Gateway.

### Static Secret,

**Example: Akeyless Gateway&#x20;**

```yaml
job:
  id_tokens:
    VAULT_ID_TOKEN:
      aud: https://<Your-Gateway-URL>:8000/hvp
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

The plugin works with both HVP route versions (see [Prerequisites](#prerequisites)). Akeyless recommends route version 2: with it, the `kv-v2` syntax, in both the short and the long form, returns Static Secrets, Dynamic Secrets, and Rotated Secrets. With route version 1, `kv-v2` works for Static Secrets only; for Dynamic Secrets and Rotated Secrets, use `kv-v1` as shown in [Rotated Secret](#rotated-secret) and [Dynamic Secret](#dynamic-secret) below.

Where:

* `VAULT_SERVER_URL` is set as a CI/CD variable, not in the YAML; the `aud` above should match it.
* `secret` is the mount and `production/db` is the path, both without a leading slash. Together they resolve to the Akeyless item `/secret/production/db`, or `/production/db` if the first doesn't exist. The item must exist, and the Access Role must grant `read` on it.
* `password` is a key in that item's JSON value.

### Static Secret, KV v1

This is the option for route version 1. To read the same secret through a KV v1 engine, set `engine.name` to `kv-v1`:

```yaml
job:
  id_tokens:
    VAULT_ID_TOKEN:
      aud: https://<Your-Gateway-URL>:8000/hvp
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

  Don't use `database` or `aws` as the KV v1 mount (`engine.path`). HVP rejects KV v1 reads on these mount names.
</Callout>

### Rotated Secret

Reference a Rotated Secret with the `kv-v2` engine if your Gateway uses HVP route version 2. HVP returns its credentials as `username` and `password`.

<Callout icon="⚠️" theme="warn">
  ### **Route version matters for Dynamic and Rotated Secrets:**

  With route version 1, HVP returns Dynamic and Rotated Secret values in KV v1 format only. A `kv-v2` reference, including the short form `<path>/<field>@<mount>`, won't find the field. With route version 2, use `kv-v2` as shown below.
</Callout>

```yaml
job:
  id_tokens:
    VAULT_ID_TOKEN:
      aud: https://<Your-Gateway-URL>:8000/hvp
  secrets:
    DB_USERNAME:
      vault:
        engine:
          name: kv-v2
          path: secret
        path: production/db-rotated
        field: username
      file: false
      token: $VAULT_ID_TOKEN
    DB_PASSWORD:
      vault:
        engine:
          name: kv-v2
          path: secret
        path: production/db-rotated
        field: password
      file: false
      token: $VAULT_ID_TOKEN
  script:
    - echo "Fetching rotated credentials from Akeyless"
```

This is the option for route version 1:

```yaml
job:
  id_tokens:
    VAULT_ID_TOKEN:
      aud: https://<Your-Gateway-URL>:8000/hvp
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

### Dynamic Secret

Reference a Dynamic Secret with the `kv-v1` engine. Each read generates a new credential, which expires at the end of the Dynamic Secret's TTL. HVP returns the credential's keys at the top level, with `user` renamed to `username`.

<Callout icon="⚠️" theme="warn">
  ### **One credential per&#x20;**`secrets:`**&#x20;entry:**

  GitLab fetches each `secrets:` entry with a separate request, and each request to a Dynamic Secret generates a new credential. If a job reads `username` and `password` as two entries, they come from two different credentials. When a job needs a matching username and password, use a Rotated Secret.
</Callout>

```yaml
job:
  id_tokens:
    VAULT_ID_TOKEN:
      aud: https://<Your-Gateway-URL>:8000/hvp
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

Where:

* `secret` is the mount and `production/mysql-dynamic` is the path, both without a leading slash. Together they resolve to the Akeyless item `/secret/production/mysql-dynamic`, or `/production/mysql-dynamic` if the first doesn't exist. The item must exist, and the Access Role must grant `read` on it.
* `password` is one of the keys the Dynamic Secret returns. The available keys depend on the Dynamic Secret's type.