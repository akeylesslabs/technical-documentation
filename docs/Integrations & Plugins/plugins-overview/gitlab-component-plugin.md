---
title: GitLab Component Plugin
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
The Akeyless GitLab Component brings Akeyless secrets into GitLab CI/CD jobs on any GitLab tier. It is a small program, `akeylessci`, that runs inside the job: it authenticates to Akeyless with the job's GitLab ID token, fetches the secrets the job asks for, and runs the job's command with each secret as an environment variable. Everything the command writes to the job log passes through a filter that replaces every secret with `[MASKED]`.

Akeyless develops, maintains, and supports this component. It ships as a GitLab CI/CD template, `akeyless-secrets.yml`, and as signed container images. The template defines a hidden job, `.akeyless`. Jobs that need secrets extend it and wrap their command with `akeylessci -- <command>`.

When a job runs, GitLab issues it an ID token. `akeylessci` uses that token to authenticate to Akeyless directly at `https://api.akeyless.io`, or through your Akeyless Gateway. It fetches the secrets, starts the command with them, masks its output, and exits with the command's exit code, so the job passes or fails as the command does.

This component can serve Static Secrets, Dynamic Secrets, Rotated Secrets, SSH Certificates, and PKI Certificates to GitLab jobs.

#### **Component or Secrets Plugin?**

GitLab masks only the values it knows when a job starts. A secret fetched while the job runs is unknown to GitLab, so the component masks the command's output itself. If you have GitLab Premium or Ultimate and an Akeyless Gateway, you can also use GitLab's native `secrets:` keyword through the [GitLab Secrets Plugin](/docs/gitlab-secret-8200). This "component" solution works on GitLab Free tier.

## Prerequisites

- GitLab 17.0 or later (GitLab.com or self-managed), any tier, to use the template. The template's `integrity:` check needs GitLab 17.9 or later. Without the template, GitLab 16 or later works.
- A GitLab Runner on `linux/amd64` or `linux/arm64` that can pull images from `akeyless.jfrog.io`, or a job image of your own that contains `akeylessci` (see [Use Your Own Image](#use-your-own-image)).
- Network access from your GitLab Runners to Akeyless (`https://api.akeyless.io`), or to your Akeyless Gateway (port 8000 using the API endpoint https\://\<GW_URL>:8000/api/v2).
- An Akeyless OAuth2.0/JWT Auth Method, created in the next section.

## 1. Create an OAuth2.0/JWT Auth Method

Create an OAuth2.0/JWT Auth Method that trusts GitLab's JSON Web Key Set (JWKS):

- GitLab.com: `https://gitlab.com/oauth/discovery/keys`
- Self-managed: `https://<Your-GitLab-URL>/oauth/discovery/keys`

Set the **Issuer** to your GitLab URL, exactly as GitLab writes it in the token's `iss` claim. For GitLab.com, that is `https://gitlab.com`.

Set the **Audience** to any value you choose, for example `https://akeyless.example.com`. The job must request the same value in its ID token, so a token issued for another system can't be used here. The audience isn't used to connect.

Set the **Unique Identifier** to a claim that identifies the project rather than a person, such as `project_path`. GitLab jobs authenticate as automation, so a project-level claim is a more accurate identity than `user_login`, which holds the user who triggered the pipeline.

The component authenticates as an `sdk` client, so the Auth Method must allow Client Type: `sdk`. Otherwise, authentication fails with `ForbiddenClientType`.

**CLI:**

```shell
akeyless auth-method create oauth2 \
--name /GitLab/JWT \
--jwks-uri https://gitlab.com/oauth/discovery/keys \
--issuer https://gitlab.com \
--audience https://akeyless.example.com \
--unique-identifier project_path \
--allowed-client-type sdk
```

The command prints the Auth Method's Access ID (`p-...`). The pipeline needs it.

#### **Self-managed GitLab on a private network:**

If Akeyless SaaS can't reach your GitLab instance's JWKS URL, either let an Akeyless Gateway on your network fetch the keys, or upload them:
**Through a Gateway:** add `--gateway-url https://<Your-Gateway-URL>:8000`, using the Gateway's Cluster URL exactly as configured on the Gateway. If GitLab's certificate comes from a private CA, also add `--cert internal-ca.pem`. Nothing needs updating when GitLab rotates its signing key.
**Upload the keys:** download `https://<Your-GitLab-URL>/oauth/discovery/keys` to `jwks.json`, and use `--jwks-json-file jwks.json` instead of `--jwks-uri`. Upload the keys again whenever GitLab rotates its signing key.

**Console:**

1. Log in to the Akeyless Console, and go to **Users & Auth Methods > ⊕ New > OAuth2.0/JWT**, then click **Next →**.
2. Set the **JWKS URL** to GitLab's discovery endpoint.
3. Set the **Unique Identifier** to `project_path`.
4. Set the **Issuer** to your GitLab URL, and the **Audience** to the value your jobs will request.
5. Make sure the Auth Method's allowed client types include `sdk`.
6. If your GitLab instance is on a private network, select your Gateway.
7. Click **Finish**, and copy the Access ID.

## 2. Create an Access Role and Associate Sub-Claims

Create an Access Role with `read` permission on the secrets the pipeline needs. Associate the role with the Auth Method, using Sub-Claims to restrict which GitLab jobs can use it. Use the claims GitLab includes in its [ID token payload](https://docs.gitlab.com/ci/secrets/id_token_authentication/#token-payload), such as `project_path` or `project_id`, `namespace_path`, `ref`, `ref_type`, `ref_protected`, and `environment`.

### **Important Note**

Always bind your Access Role to the project (for example- `project_path` or `project_id`) in the Sub-Claims. Without one of these, any job on the GitLab instance that presents a valid ID token could authenticate with this Auth Method.

```shell
akeyless create-role --name /GitLab/CI-Role

akeyless set-role-rule \
--role-name /GitLab/CI-Role \
--path '/prod/payments-app/*' \
--capability read

akeyless assoc-role-am \
--role-name /GitLab/CI-Role \
--am-name /GitLab/JWT \
--sub-claims project_path=my-group/payments-app \
--sub-claims ref_protected=true
```

`ref_protected=true` limits the role to pipelines of protected branches and tags. Without it, anyone with Developer access can push a branch with a modified `.gitlab-ci.yml` that reads the secrets. We recommend it for every role that grants access to production secrets.

A job of any other project gets `401 Unauthorized`, and its command never runs.

**Console:** Create the role under **Access Roles**, add a rule that grants **Read** on the relevant paths, then associate it with the `/GitLab/JWT` Auth Method and add the Sub-Claims.

## 3. Create a Secret

**Static Secret:** Create a Static Secret. The job can read the whole value, or, for a JSON value, a single key.

```shell
akeyless create-secret \
--name /prod/payments-app/db \
--format json \
--value '{"password": "s3cr3t"}'
```

**Dynamic Secret, Rotated Secret, SSH Certificate, or PKI Certificate:** Create the item as usual, for example a Database Dynamic Secret or a Database Rotated Secret. No extra settings are needed. Make sure the Access Role grants `read` on the item's path.

## Add the Component to Your Pipeline

Include the template of the version you want in your `.gitlab-ci.yml`, and pass it the following inputs:

| Input                                                                                          | Required     | Description                                                                                                                       |
| ---------------------------------------------------------------------------------------------- | ------------ | --------------------------------------------------------------------------------------------------------------------------------- |
| `access-id`                                                                                    | Yes          | The Access ID of the OAuth2.0/JWT Auth Method created above (`p-...`).                                                            |
| `audience`                                                                                     | Yes          | The audience of the job's ID token. Must match the Auth Method's audience.                                                        |
| `static-secrets`, `dynamic-secrets`, `rotated-secrets`, `ssh-certificates`, `pki-certificates` | At least one | The secrets to fetch, as YAML lists. See [Use Secrets in a CI/CD Job](#use-secrets-in-a-cicd-job).                                |
| `api-url`                                                                                      | No           | The Akeyless API or Gateway address. Default: `https://api.akeyless.io`. See [Use an Akeyless Gateway](#use-an-akeyless-gateway). |
| `ca-cert-file`                                                                                 | No           | A file of extra certificate authorities to trust, for a Gateway with a private CA, for example `$GATEWAY_CA`.                     |
| `access-type`                                                                                  | No           | The authentication type. Default: `jwt`. See [Other Authentication Types](#other-authentication-types).                           |
| `job-name`                                                                                     | No           | The name of the hidden job the template defines. Default: `.akeyless`.                                                            |
| `image`                                                                                        | No           | The image with `akeylessci`. Default: the release's Alpine image. For Red Hat UBI 9 minimal, use the same tag with `-ubi`.        |
| `pass-token`                                                                                   | No           | Also give the Akeyless token to the command as `AKEYLESS_TOKEN`, masked. Default: `false`.                                        |
| `timeout`                                                                                      | No           | The time limit of each request to Akeyless, including retries. Default: `60s`.                                                    |
| `parallel`                                                                                     | No           | The number of secrets fetched at the same time, from 1 to 32. Default: `4`.                                                       |

Configuration example:

```yaml
include:
  - remote: https://akeyless.jfrog.io/artifactory/akeyless-gitlab-component/2.1.0/akeyless-secrets.yml
    integrity: sha256-<from the release notes>
    inputs:
      access-id: p-xxxxxxxxxxxx
      audience: https://akeyless.example.com
      api-url: https://<GW_URL>:8000/api/v2
      static-secrets:
        - name: /prod/payments-app/db
          output-name: DB_PASSWORD
          key: password
```

`integrity` makes GitLab refuse the template if its content isn't exactly the published one. Each release lists its value in the release notes.

GitLab checks the inputs before the pipeline starts. An unknown `access-type`, an `api-url` that isn't an `http(s)` address, or a misspelled input name stops the pipeline with a clear error.

## Use Secrets in a CI/CD Job

In a job, extend `.akeyless` and run the command that needs the secrets after `akeylessci --`:

```yaml
deploy:
  extends: .akeyless
  script:
    - akeylessci -- ./deploy.sh
```

Each entry in a secrets list has these fields:

| Field         | Required | Description                                                                                                                                                               |
| ------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`        | Yes      | The full path of the item in Akeyless, for example `/prod/payments-app/db`.                                                                                               |
| `output-name` | Yes      | The name of the environment variable the command gets. Letters, digits, and `_`, not starting with a digit. Each name may be used once, and `AKEYLESS_TOKEN` is reserved. |
| `key`         | No       | For an item whose value is a JSON object, the key to return instead of the whole value.                                                                                   |

A secret is available, and masked, only inside the command after `--`. Run every step that needs a secret through the component. To run several commands, put them in a script (`akeylessci -- sh ci/deploy.sh`) or pass them to a shell:

```yaml
  script:
    - akeylessci -- sh -c 'echo "connecting"; ./migrate.sh && ./deploy.sh'
```

The secrets exist only in the environment of that command. They aren't printed, written to files, or passed to other jobs.

To give different jobs different secrets, include the template once per set of secrets, each with its own `job-name`, such as `.akeyless-deploy` and `.akeyless-migrate`.

## Job Log Masking

Because the component fetches secrets while the job runs, GitLab can't mask them, so the component masks them itself. Both `stdout` and `stderr` of the command pass through a filter that replaces every secret with `[MASKED]`, including the trace of `set -x`. The filter hides not only the exact value but also the forms a script commonly prints it in:

- Each line of a multi-line value, such as a private key or a certificate.
- Each string inside a JSON value, so printing only the password field still shows `[MASKED]`.
- Its base64 forms, including inside a longer base64 string, such as `user:password` in an HTTP Basic header.
- Its JSON-escaped, URL-encoded, hex, and shell-quoted forms.
- The Akeyless token and the credentials passed to the component.

For example, a script that runs:

```shell
echo "DB_PASSWORD=$DB_PASSWORD"
echo "Authorization: Basic $(printf 'deploy:%s' "$DB_PASSWORD" | base64)"
```

shows:

```text
DB_PASSWORD=[MASKED]
Authorization: Basic ZGVwbG95[MASKED]
```

After the command exits, the component also scans the files it wrote under the project directory and the temp directories, including inside zip, tar, gzip, xz, zstd, and lz4 archives, and replaces any secret before GitLab saves artifacts. The job log names each file it changed.

**Masking protects against mistakes, not against a malicious job:**
Masking doesn't stop a job that deliberately sends a secret elsewhere, for example over the network or encrypted with a key.
Restrict which jobs can read each secret with the Access Role's Sub-Claims, and protect the branches and tags that deploy.

### Static Secret

The command gets the secret's value, or, with `key`, one key of a JSON value.

```yaml
include:
  - remote: https://akeyless.jfrog.io/artifactory/akeyless-gitlab-component/2.1.0/akeyless-secrets.yml
    integrity: sha256-<from the release notes>
    inputs:
      access-id: p-xxxxxxxxxxxx
      audience: https://akeyless.example.com
      static-secrets:
        - name: /prod/payments-app/db
          output-name: DB_PASSWORD
          key: password
        - name: /prod/payments-app/api-key
          output-name: API_KEY

deploy:
  extends: .akeyless
  script:
    - akeylessci -- ./deploy.sh
```

- `/prod/payments-app/db` and `/prod/payments-app/api-key` are the full Akeyless item paths. The items must exist, and the Access Role must grant `read` on them.
- `password` is a key in the first item's JSON value. The second item has no `key`, so the command gets its whole value.
- `./deploy.sh` gets `$DB_PASSWORD` and `$API_KEY`.

### Rotated Secret

The command gets the current credentials as a JSON object, for example `{"username":"...","password":"..."}`, or, with `key`, one of its keys.

```yaml
include:
  - remote: https://akeyless.jfrog.io/artifactory/akeyless-gitlab-component/2.1.0/akeyless-secrets.yml
    integrity: sha256-<from the release notes>
    inputs:
      access-id: p-xxxxxxxxxxxx
      audience: https://akeyless.example.com
      rotated-secrets:
        - {name: /prod/payments-app/db-rotated, output-name: DB_USERNAME, key: username}
        - {name: /prod/payments-app/db-rotated, output-name: DB_PASSWORD, key: password}

deploy:
  extends: .akeyless
  script:
    - akeylessci -- ./deploy.sh
```

- `/prod/payments-app/db-rotated` is the full Akeyless item path. The item must exist, and the Access Role must grant `read` on it.
- `username` and `password` are the keys the Rotated Secret returns.

### Dynamic Secret

Each job generates a new credential, which expires at the end of the Dynamic Secret's TTL. The command gets the credential as a JSON object, or, with `key`, one of its keys.

```yaml
include:
  - remote: https://akeyless.jfrog.io/artifactory/akeyless-gitlab-component/2.1.0/akeyless-secrets.yml
    integrity: sha256-<from the release notes>
    inputs:
      access-id: p-xxxxxxxxxxxx
      audience: https://akeyless.example.com
      dynamic-secrets:
        - {name: /prod/payments-app/pg-dynamic, output-name: PG_USER, key: user}
        - {name: /prod/payments-app/pg-dynamic, output-name: PG_PASSWORD, key: password}

migrate:
  extends: .akeyless
  script:
    - akeylessci -- ./migrate.sh
```

**Matching username and password:**
When a job reads several keys of the same Dynamic Secret, the component makes a single request, so the keys belong to the same credential.

- `/prod/payments-app/pg-dynamic` is the full Akeyless item path. The item must exist, and the Access Role must grant `read` on it.
- `user` and `password` are keys the Dynamic Secret returns. The available keys depend on the Dynamic Secret's type.

### SSH Certificate

The command gets a signed SSH certificate. Give the user name and the public key to sign, and optionally a lifetime in seconds:

```yaml
      ssh-certificates:
        - name: /prod/ssh-issuer
          output-name: SSH_CERT
          cert-user-name: deploy
          public-key-data: ssh-ed25519 AAAA... deploy
          ttl: 600
```

### PKI Certificate

The command gets a signed X.509 certificate. Give a base64-encoded certificate signing request (`csr-data`) or public key (`public-key-data`), and optionally the lifetime and names:

```yaml
      pki-certificates:
        - name: /prod/pki-issuer
          output-name: TLS_CERT
          csr-data: <base64 of the PEM CSR>
          ttl: 3600
          common-name: app.example.com
          alt-names: app.example.com,www.example.com
```

`ttl` can't be longer than the issuer's own TTL.

## Use an Akeyless Gateway

By default, the component connects to `https://api.akeyless.io`. To go through your Akeyless Gateway, set `api-url` to the Gateway's API address, on port `8000` under `/api/v2`:

```yaml
    inputs:
      api-url: https://<Your-Gateway-URL>:8000/api/v2
```

If the Gateway's certificate is issued by a private or internal CA, the connection fails with `x509: certificate signed by unknown authority`. In **Settings > CI/CD > Variables**, add a variable of type **File**, for example `GATEWAY_CA`, whose value is the PEM certificate of your CA, and pass it to the template:

```yaml
    inputs:
      api-url: https://<Your-Gateway-URL>:8000/api/v2
      ca-cert-file: $GATEWAY_CA
```

The certificate is added to the system ones, so public addresses are still trusted. To trust it in every job without changing their configuration, name the File variable `AKEYLESS_TRUSTED_TLS_CERTIFICATE_FILE` in the project or group settings. There is no option to skip the certificate check.

## Other Authentication Types

`jwt` is recommended: it uses the job's GitLab ID token, so there is nothing to store or rotate. To use another type, set `access-type`, and store any credential as a masked, protected CI/CD variable with the name the component reads.

| `access-type`        | Settings                                                                                                               |
| -------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| `jwt`                | `access-id`, `audience`.                                                                                               |
| `api_key`            | `access-id`, and the access key in `AKEYLESSCI_KEY`.                                                                   |
| `universal_identity` | `access-id`, and the token in `AKEYLESSCI_UID_TOKEN`.                                                                  |
| `aws_iam`            | `access-id`. Uses the Runner's AWS identity, for example an EC2 instance role.                                         |
| `azure_ad`           | `access-id`, and optionally `AKEYLESSCI_AZURE_OBJECT_ID`. Uses the Runner's Azure managed identity.                    |
| `gcp`                | `access-id`, and optionally `AKEYLESSCI_GCP_AUDIENCE`. Uses the Runner's Google Cloud service account.                 |
| `k8s`                | `access-id`, `AKEYLESSCI_K8S_SERVICE_ACCOUNT`, and `AKEYLESSCI_K8S_AUTH_CONFIG_NAME`. Requires a Gateway in `api-url`. |

Every Auth Method the component uses must allow the `sdk` client type. To add it to an existing Auth Method, for example an API Key:

```shell
akeyless auth-method update api-key --name <Auth Method name> --allowed-client-type sdk
```

## Use Your Own Image

The job doesn't have to use the component's image. `akeylessci` is a single static program with no dependencies, so you can copy it into the image that has your tools, and set the template's `image` input to that image:

```dockerfile
FROM postgres:17-alpine
COPY --from=akeyless.jfrog.io/akeyless-gitlab-component-docker/akeyless-gitlab-component:2.1.0 /app/akeylessci /usr/local/bin/akeylessci
```

The images and binaries for Linux, macOS, and Windows are published at `https://akeyless.jfrog.io/artifactory/akeyless-gitlab-component/<version>/`, readable without an account. Every release is signed with [Sigstore](https://www.sigstore.dev/), and its release notes explain how to verify it with `cosign`.

## Troubleshooting

| Message                                         | Cause and fix                                                                                                                                                                                  |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `no command given`                              | The call has no `-- <command>`. Add the command that needs the secrets.                                                                                                                        |
| `ForbiddenClientType`                           | The Auth Method doesn't allow the `sdk` client type. Add `--allowed-client-type sdk`.                                                                                                          |
| `can't log in ... 401 Unauthorized`             | The ID token was refused. Check that `audience` and the issuer match the Auth Method.                                                                                                          |
| `can't fetch ... 401 Unauthorized`              | Authentication worked, but no role association allows this secret for this job. Check the project and the Sub-Claims. With `ref_protected=true`, only protected branches and tags get secrets. |
| `key ... not found in the secret ...`           | The secret's JSON value has no such key. Check `key`.                                                                                                                                          |
| `x509: certificate signed by unknown authority` | The Gateway's certificate is issued by a CA the image doesn't trust. See [Use an Akeyless Gateway](#use-an-akeyless-gateway).                                                                  |
| `exec format error`                             | The image is for another architecture. Use a Runner on `linux/amd64` or `linux/arm64`.                                                                                                         |
