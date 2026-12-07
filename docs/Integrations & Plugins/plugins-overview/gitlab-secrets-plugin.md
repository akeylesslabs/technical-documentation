---
title: GitLab Secrets Plugin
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
Akeyless integrates with GitLab CI/CD pipelines by way of GitLab's native [HashiCorp Vault integration](https://docs.gitlab.com/ci/secrets/hashicorp_vault/), using the Akeyless [HashiCorp Vault Proxy (HVP)](https://docs.akeyless.io/docs/hashicorp-vault-proxy) as the Vault server. GitLab authenticates to HVP and reads secrets from it using the same `vault` configuration it would use against a real HashiCorp Vault server, while HVP transparently exchanges GitLab's token for an Akeyless token and fetches the secret from Akeyless.

## Prerequisites

* A GitLab tier that includes the Vault integration. GitLab lists this as available on **Premium** and **Ultimate**; check [GitLab's documentation](https://docs.gitlab.com/ci/secrets/hashicorp_vault/) to confirm this applies to your plan.
* The [`id_tokens`](https://docs.gitlab.com/ci/yaml/#id_tokens) keyword in your `.gitlab-ci.yml`.
* An Akeyless account.

## Configure Akeyless

### 1. Create an OAuth2.0/JWT Auth Method

Create an [OAuth2.0/JWT Auth Method](https://docs.akeyless.io/docs/auth-with-oauth-jwt) that trusts GitLab's JSON Web Key Set (JWKS):

* GitLab.com: `https://gitlab.com/oauth/discovery/keys`
* Self-managed: `https://<your-gitlab-host>/oauth/discovery/keys`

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

Create an [Access Role](https://docs.akeyless.io/docs/rbac) with **read** permission on the secret(s) the pipeline needs, and associate it with the Auth Method using [Sub-Claims](https://docs.akeyless.io/docs/sub-claims) to restrict which GitLab jobs can authenticate. Sub-Claims are the Akeyless equivalent of Vault's `bound_claims`. Use the claims GitLab includes in its [ID token payload](https://docs.gitlab.com/ci/secrets/id_token_authentication/#token-payload), such as `project_id` or `namespace_id`, `ref`, `ref_type`, and `ref_protected`.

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
--sub-claims project_id=42 \
--sub-claims ref=main \
--sub-claims ref_type=branch \
--sub-claims ref_protected=true
```

**Console:** Create the role under **Access Roles**, add a rule granting **Read** on the relevant path(s), then associate it with the `/GitLab/JWT` Auth Method and add the Sub-Claims.

### 3. Create a Static Secret

Create a [Static Secret](https://docs.akeyless.io/docs/static-secrets) with a JSON value. Each key in the JSON becomes a `field` your job can read.

**CLI:**

```shell
akeyless create-secret \
--name /secret/production/db \
--format json \
--value '{"password": "s3cr3t"}'
```

**Console:** Create a new static secret at the chosen path, and set its value to a JSON object whose keys are the fields your jobs will reference.

## Set CI/CD Variables

In your GitLab project, go to **Settings > CI/CD > Variables** and add:

| Variable | Required | Description |
| --- | --- | --- |
| `VAULT_SERVER_URL` | Yes | The HVP endpoint: `https://hvp.akeyless.io` for Akeyless SaaS, or `https://<Your-Gateway-URL>:8000/hvp` for a Gateway. |
| `VAULT_AUTH_ROLE` | Yes | The **Access ID** of the OAuth2.0/JWT Auth Method created above. |
| `VAULT_AUTH_PATH` | No | The auth mount path. HVP only serves logins at `jwt`, which is also GitLab's default, so you can leave this unset. |

<Callout icon="ℹ️" theme="info">
  ### **No Vault Namespaces:**

  Don't set `VAULT_NAMESPACE`. HVP does not implement Vault namespaces.
</Callout>

<Callout icon="⚠️" theme="warn">
  ### **`VAULT_AUTH_ROLE` is required:**

  In Vault, a role is optional at login. Against HVP it is **required** — HVP uses it as the Access ID of the Akeyless Auth Method to authenticate against, and rejects the login if it's missing.
</Callout>

## Use Secrets in a CI/CD Job

In a job, declare an `id_tokens` entry whose `aud` matches the Auth Method's audience, then reference secrets with the `secrets:` keyword's `vault:` field and pass the token with `token: $VAULT_ID_TOKEN`.

For a KV v2-style secret, `vault:` can use the short form `<path>/<field>@<mount>`, or the long form with `engine`, `path`, and `field`. HVP resolves the secret by first looking for the Akeyless item at `/<mount>/<path>`, and if that doesn't exist, at `/<path>`. The `field` selects a key from the secret's JSON value.

By default, GitLab writes the fetched secret to a temporary file and points the CI/CD variable at that file's path. Set `file: false` to have GitLab put the secret value directly into the variable instead.

**Example — Akeyless SaaS HVP:**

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

**Example — Gateway HVP:**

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
* `secret` is the mount used in this example — Akeyless item `/secret/production/db` (or `/production/db`) must exist and the Access Role must grant read on it.
* `password` is a key in that item's JSON value.

## Troubleshooting

* **TLS error for a self-signed Gateway certificate:** Set the `VAULT_CACERT` CI/CD variable to the Gateway's CA certificate, or trust that CA on the GitLab Runner.
* **`secret not found`:** Confirm the mount and path resolve to an existing Akeyless item (`/<mount>/<path>` or `/<path>`), and that the Access Role associated with the Auth Method grants read on that path.
* **Login fails:** Confirm `VAULT_AUTH_ROLE` is set to the Auth Method's Access ID, the `aud` in `id_tokens` matches the Auth Method's configured audience, and the job's claims (`project_id`/`namespace_id`, `ref`, `ref_type`, `ref_protected`) match the Sub-Claims on the role association.

## Legacy: `secrets:akeyless` Keyword

<Callout icon="ℹ️" theme="info">
  ### **Legacy Method:**

  This keyword was Akeyless's earlier integration with GitLab, predating the native HashiCorp Vault integration described above. New setups should use the HVP method above instead.

  > 🚧 **\[OPEN QUESTION]**
  >
  > Confirm with GitLab/product whether the `secrets:akeyless` keyword is still supported in current GitLab versions.
</Callout>

The Akeyless [Official plugin](https://archives.docs.gitlab.com/18.0/ci/secrets/akeyless/) for GitLab securely and easily fetches secrets into GitLab pipelines.

Using GitLab [ID tokens](https://docs.gitlab.com/ci/yaml/#id_tokens) when a pipeline runs, GitLab generates a unique token for the job. This token is valid only for the duration of the job and expires once the job is complete. Each job is assigned a [JSON Web Token (JWT)](https://docs.gitlab.com/ci/secrets/id_token_authentication/#id-tokens) as a `CI/CD` variable called `ID_TOKEN` which can be used to authenticate to Akeyless.

### Prerequisites

* GitLab Version **17.4** or higher.

<Callout icon="ℹ️" theme="info">
  ### **Enable Akeyless CI Secret Plugin:**

  This plugin availability is currently controlled by GitLab Feature Flag, to enable this on your GitLab environment you might need to contact your GitLab Account Manager
</Callout>

### Authentication

This plugin supports the following Authentication Methods:

* [JWT](https://docs.akeyless.io/docs/auth-with-oauth-jwt)
* [AWS IAM](https://docs.akeyless.io/docs/auth-with-aws)
* [Azure AD](https://docs.akeyless.io/docs/auth-with-azure)
* [GCP](https://docs.akeyless.io/docs/auth-with-gcp)
* [K8s](https://docs.akeyless.io/docs/auth-with-kubernetes)
* [Universal Identity](https://docs.akeyless.io/docs/auth-with-universal-identity)
* [Access Key](https://docs.akeyless.io/docs/auth-with-api-key)
* [Certificate](https://docs.akeyless.io/docs/auth-with-certificate)

To use the plugin, you need to use the `secrets:akeyless` keyword to authenticate and retrieve secrets from Akeyless.

By default, when using `ID_TOKEN` the `akeyless_access_type` will be set to `jwt`. Where the Auth Method `Access ID` should be stored inside a GitLab **CI/CD** variable.

For example:

* In your GitLab project, navigate to **Settings > CI/CD > Variables** and click the **Add Variable** button.
* Enter the Key for the variable, for example, `AKEYLESS_ACCESS_ID` with your Auth Method's **Access ID**.
* Click **Add Variable**.

The following examples demonstrate the declaration format of different Auth methods:

```yaml JWT
secrets:
    AKEYLESS_SECRET:
      token: $AKEYLESS_JWT
      akeyless:
        akeyless_api_url: 'https://Your-Gateway-URL:8080/v2'
        name: '</SecretName>'
```
```yaml API Key
secrets:
    AKEYLESS_SECRET:
      akeyless:
        name: '</SecretName>'
        akeyless_access_type: 'api_key'
        access_key: $AKEYLESS_ACCESS_KEY
```
```yaml AWS IAM
secrets:
    AKEYLESS_SECRET:
      akeyless:
        name: '</SecretName>'
        akeyless_access_type: 'aws_iam'
```
```yaml Azure
secrets:
    AKEYLESS_SECRET:
      akeyless:
        name: '</SecretName>'
        akeyless_access_type: 'azure_ad'
        azure_object_id: 'azure_object_id'
```
```yaml GCP
secrets:
    AKEYLESS_SECRET:
      akeyless:
        name: '</SecretName>'
        akeyless_access_type: 'gcp'
        gcp_audience: 'gcp_audience'
```
```yaml Kubernetes
secrets:
    AKEYLESS_SECRET:
      akeyless:
        name: '</SecretName>'
        akeyless_access_type: 'k8s'
        k8s_service_account_token: 'k8s_service_account_token'
        k8s_auth_config_name: 'k8s_auth_config_name'
        akeyless_api_url: 'https://Your-Gateway-URL:8080/v2'
```
```yaml Universal Identity
secrets:
    AKEYLESS_SECRET:
      akeyless:
        name: '</SecretName>'
        akeyless_access_type: 'universal_identity'
        uid_token: 'uid_token'
```
```yaml Akeyless Token
secrets:
    AKEYLESS_SECRET:
      akeyless:
        name: '</SecretName>'
        akeyless_token: '<t-token>'
```

Make sure to set the relevant `access_type` according to the Auth Method type you are using. For example, the [API Key](https://docs.akeyless.io/docs/auth-with-api-key) example demonstrates using a **CI/CD** variable to store the Access Key: `access_key: $AKEYLESS_ACCESS_KEY`.

<Callout icon="⚠️" theme="warn">
  ### **Warning:**

  For JWT authentication, it is required to add appropriate [Sub-Claims](https://docs.akeyless.io/docs/sub-claims) based on the [claims available in the JWT](https://docs.gitlab.com/ci/secrets/id_token_authentication/#token-payload) to prevent access by unauthorized users.

  Sub-Claim configuration allows Akeyless to grant access to specific workflows, based on the claims that GitLab provides in the JWT.
</Callout>

### Usage

Open your GitLab project and make sure you have a `yaml` file named `.gitlab-ci.yml` and edit the Job according to your use case. All examples below will use the GitLab [ID tokens](https://docs.gitlab.com/ee/ci/yaml/index.html#id_tokens) to authenticate using [OAuth2.0/JWT](https://docs.akeyless.io/docs/auth-with-oauth-jwt) Auth Method.

<Callout icon="✅" theme="okay">
  ### **Tip:**

  Working with GitLab Token payload can be used with Access Roles [path templates](https://docs.gitlab.com/ee/ci/secrets/id_token_authentication.html#token-payload) for easier management of your CI/CD project access using the `sub (subject)` field from your token.
</Callout>

#### Secret Example

In the following example, we will fetch a [Static Secret](https://docs.akeyless.io/docs/static-secrets), this example will also work with [Rotated](https://docs.akeyless.io/docs/rotated-secrets) or [Dynamic](https://docs.akeyless.io/docs/how-to-create-dynamic-secret) Secrets:

```yaml .gitlab-ci.yml
job:
  id_tokens:
    AKEYLESS_JWT:
      aud: 'https://gitlab.com'
  secrets:
    AKEYLESS_SECRET:
      akeyless:
        name: '/MyFirstSecret'
  script:
    - "echo 'Fetching secrets from akeyless'"
```

Where:

* `AKEYLESS_JWT`: An environment variable to store the JWT to authenticate with Akeyless. It's configured with an `audience` field set to `https://gitlab.com`, if you are running your instance, make sure to adjust it accordingly

* `AKEYLESS_SECRET`: An environment variable that will store the fetched secret.

* `name`: The full name of the secret in Akeyless, for example, `/MyFirstSecret`

* `akeyless_api_url`: **Optional** Your Gateway URL **API** endpoint that is `https://Your_GW_URL:8080/v2`, by default works with the public API: `https://api.akeyless.io`.

* `gateway_ca_certificate`: **Optional**, Gateway CA Certificate when your Gateway TLS is set with **Private CA** .

<Callout icon="ℹ️" theme="info">
  ### **Working with Gateway:**

  To fetch **Dynamic** and **Rotated** Secrets make sure your **GitLab Runner** has network access to the relevant Akeyless Gateway.
</Callout>

#### JSON Example

The following examples fetch a static secret named `/JSON/Secret` with a JSON key named: `imp`:

```yaml
job:
  id_tokens:
    AKEYLESS_JWT:
      aud: 'https://gitlab.com'
  secrets:
    AKEYLESS_SECRET:
      akeyless:
        name: '/JSON/Secret'
        data_key: 'imp'
  script:
    - "echo 'Fetching secrets from akeyless'"
```

#### JWT Reuse

When reusing the same token for multiple use the following format:

```yaml
job:  # This job fetches the Akeyless Token  
  id_tokens:  
    AKEYLESS_JWT:  
      aud: 'https://gitlab.com'  
  secrets:  
    AKEYLESS_TOKEN:  
      token: $AKEYLESS_JWT  
      akeyless:
        name: '/MyFirstSecret'
```

Where the `token` should hold the pre-existing **JWT token**

> 🚧 **\[OPEN QUESTION]**
>
> Confirm the intended content of the `akeyless:` block for the JWT Reuse example — specifically, which secret `name` (or other fields) this example should reference.

#### Issue SSH Certificate

```yaml
job:
  id_tokens:
    AKEYLESS_JWT:
      aud: 'https://gitlab.com'
  secrets:
    SSH_CERT:
      akeyless:
        name: '/SSH_Issuer_Name'
        cert_user_name: 'cert_user_name'
        public_key_data: 'public_key_data'
```

Where the `cert_user_name` value should match the [SSH Issuer](https://docs.akeyless.io/docs/sra-ssh) allowed username list. Should be provided with a `public_key_data` to issue the certificate.

#### Issue a PKI Certificate

```yaml
job:
  id_tokens:
    AKEYLESS_JWT:
      aud: 'https://gitlab.com'
  secrets:
    PKI_CERT:
      akeyless:
        name: '/PKI_Issuer_Name'
        csr_data: 'public_key_data'
```

Where the `csr_data` should contain the **CSR**, alternatively you can provide the `public_key_data` with a public key.
