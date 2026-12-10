---
title: Modern PAM (SRA V2) on Docker Compose
deprecated: false
hidden: true
metadata:
  robots: index
---
Modern PAM is the next generation of Akeyless Secure Remote Access (SRA). Users open SSH, database and remote desktop sessions from the Zero Trust Portal or the Akeyless CLI. Modern PAM brokers the credentials just in time, so users never see them.

This page shows how to run Modern PAM with an Akeyless Gateway on one host with Docker Compose. You start from an empty Akeyless account and finish with a working browser and CLI session to an SSH target.

<Callout icon="🚧" theme="warn">
  ### **For evaluation only**

  Modern PAM 0.10.0 is an internal release for testers. This Docker Compose stack is for evaluation and small pilots, not production. For production, use the `akeyless-gateway` Helm chart with `modernPam.enabled: true`.
</Callout>

## How it works

The stack runs three containers on one host:

| Container                   | Image                        | What it does                                                                                                                              |
| --------------------------- | ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `akeyless-gateway`          | `akeyless/gateway:5.8.0`     | Authenticates to Akeyless, serves the Zero Trust Portal and the Gateway API on port 8000, and sends session setup to the bastion.         |
| `akeyless-modern-pam`       | `akeyless/modern-pam:0.10.0` | The bastion. Fetches credentials through the Gateway and opens the connection to each target. Users connect to its SSH gate on port 2222. |
| `akeyless-modern-pam-guacd` | `guacamole/guacd:1.6.0`      | The remote desktop engine for browser RDP sessions.                                                                                       |

A session flows from the user to the Gateway on port 8000, from the Gateway to the bastion over the internal Docker network, and from the bastion to the target. For SSH targets, the bastion asks an Akeyless SSH Certificate Issuer to sign a short-lived certificate and logs in to the target with it.

The bastion uses its own identity, called the **broker**, to authenticate to the Gateway, fetch secrets and request certificates. The Gateway uses a separate identity.

<Callout icon="❗️" theme="error">
  ### **One bastion type per Gateway**

  A Gateway sends session setup to one bastion address. It serves either the current SRA bastion or Modern PAM, not both. If the Gateway already serves the current bastion, stop that stack first.
</Callout>

## Prerequisites

### Host

- A Linux host (for example, an EC2 instance) or a Mac, with outbound internet access to Akeyless.
- [Docker](https://docs.docker.com/engine/install/) and Docker Compose v2 (`docker compose version`).
- `git` and `ssh-keygen`.

### Your workstation

- The [Akeyless CLI](https://docs.akeyless.io/docs/cli), authenticated to the **same** Akeyless account the Gateway will use. A profile for another account returns `401`.
- A web browser for the Zero Trust Portal.

### Akeyless account

- Permission to create items, Authentication Methods and Access Roles, for example an account admin.
- The access ID of the Authentication Method you sign in to the Akeyless Console with, such as your SAML or OIDC method. You need it to manage the Gateway.

### Targets

- At least one Linux SSH target with `sshd`, and root access to it.
- Optional: a database or Windows RDP target, with an Akeyless dynamic or rotated secret for it.

### Network

| From                    | To            | Port                                  | Purpose                                  |
| ----------------------- | ------------- | ------------------------------------- | ---------------------------------------- |
| Users' browsers and CLI | Docker host   | TCP 8000                              | Zero Trust Portal and Gateway API        |
| Users' CLI              | Docker host   | TCP 2222                              | Modern PAM SSH gate (`akeyless connect`) |
| Docker host             | Akeyless SaaS | TCP 443                               | Gateway and bastion authentication       |
| Docker host             | Each target   | Target port (22, 3306, 5432, 3389...) | Sessions to targets                      |

<Callout icon="📘" theme="info">
  ### **Cloud firewalls**

  On AWS, allow the Docker host's IP address in each target's security group. If the bastion cannot reach a target, database sessions fail with `AKL-NET-001-02`, and `ssh-keyscan` in Step 3 returns nothing.
</Callout>

The Gateway proxies browser traffic to the bastion internally. Do not publish ports 8888 or 9900.

## Configuration

### Step 1: Create the Akeyless resources

Create six resources. The names below use the folder `/ModernPAM`; any names work. Run the CLI commands from your workstation, or create the same objects in the Akeyless Console.

| Resource                                | Example name              | Used by                                          |
| --------------------------------------- | ------------------------- | ------------------------------------------------ |
| RSA key (signer key)                    | `/ModernPAM/SignerKey`    | The SSH Certificate Issuer, to sign certificates |
| SSH Certificate Issuer                  | `/ModernPAM/SSH-Issuer`   | The bastion, to log in to SSH targets            |
| API Key Authentication Method (Gateway) | `/ModernPAM/gateway-auth` | The Gateway                                      |
| API Key Authentication Method (broker)  | `/ModernPAM/broker-auth`  | The bastion                                      |
| Access Role (broker)                    | `/ModernPAM/broker-role`  | The broker's permissions                         |
| Access Role (users)                     | `/ModernPAM/users-role`   | The people who open sessions                     |

**1. Create the signer key.** Console: **Items** → **New** → **Encryption Key** → **DFC**, type **RSA2048**.

```bash
akeyless create-dfc-key -n /ModernPAM/SignerKey -a RSA2048
```

**2. Create the SSH Certificate Issuer.** Console: **Items** → **New** → **SSH Cert Issuer**. Set these fields:

- **Signer Key**: `/ModernPAM/SignerKey`.
- **Allowed Users**: the target's login account **and** `session_*`, comma separated with no spaces, for example `ubuntu,session_*`.
- **TTL**: for example, 600 seconds.
- **Secure Remote Access**: enabled. **Default SSH Username**: `ubuntu`. **Hosts**: the address of each SSH target.

```bash
akeyless create-ssh-cert-issuer -n /ModernPAM/SSH-Issuer \
  -s /ModernPAM/SignerKey -a 'ubuntu,session_*' -t 600 \
  --secure-access-enable true \
  --secure-access-ssh-creds-user ubuntu \
  --secure-access-host <target-1> --secure-access-host <target-2>
```

<Callout icon="❗️" theme="error">
  ### **Include&#x20;**`session_*`**&#x20;in Allowed Users**

  The bastion requests each certificate for a per-session user named `session_<digits>`. If `session_*` is missing, the issuer refuses and sessions fail with `AKL-SCRT-003-01`. The Default SSH Username must match an entry in Allowed Users exactly.
</Callout>

**3. Create the Gateway's Authentication Method.** Save the **Access ID** and **Access Key** it returns.

```bash
akeyless create-auth-method -n /ModernPAM/gateway-auth
```

The Gateway can use any Authentication Method type, for example AWS IAM on EC2. For AWS IAM, attach an IAM role to the instance from the AWS account that the method trusts.

**4. Create the broker's Authentication Method.** It must be an **API Key**: Modern PAM 0.10.0 authenticates only with an access key. Do not reuse the Gateway's method. Save the **Access ID** and **Access Key**.

```bash
akeyless create-auth-method -n /ModernPAM/broker-auth
```

If you restrict **Allowed Client Types** on this method, include **sdk**. Otherwise the bastion log shows `403 ForbiddenClientType`.

**5. Create the broker's Access Role.** It needs read access to the issuer and to every secret that Modern PAM serves.

```bash
akeyless create-role -n /ModernPAM/broker-role
akeyless set-role-rule -r /ModernPAM/broker-role -p '/ModernPAM/*' -c read -c list
akeyless set-role-rule -r /ModernPAM/broker-role -p '/ModernPAM/*' -c allow_access --rule-type sra-rule
akeyless assoc-role-am -r /ModernPAM/broker-role -a /ModernPAM/broker-auth
```

If your database or RDP secrets live in another folder, add the same rules for that path.

**6. Create the users' Access Role.** It gives users session access and lets the Portal list the bastion.

```bash
akeyless create-role -n /ModernPAM/users-role --sra-reports-access all
akeyless set-role-rule -r /ModernPAM/users-role -p '/ModernPAM/*' -c allow_access --rule-type sra-rule
akeyless assoc-role-am -r /ModernPAM/users-role -a <your Console Authentication Method>
```

In the Console, `--sra-reports-access` is **Access Roles** → **Administrative Rules** → **Secure Remote Access**, set to **scoped** or **all**. Without it, the Portal cannot list the bastion.

**7. Copy the issuer's CA public key.** This is the public half of the signer key, in SSH format. You use it in Step 2 and Step 5.

```bash
akeyless get-rsa-public -n /ModernPAM/SignerKey | awk -F'- SSH: ' '/- SSH:/{print $2}'
```

The output is one line that starts with `ssh-rsa AAAA...`.

### Step 2: Configure each SSH target to trust the issuer

The bastion logs in to SSH targets with a certificate signed by the issuer. Each target's `sshd` must trust the issuer's CA public key. Run these commands **on each SSH target**, as root, not on the Docker host.

1. Check whether `sshd` already trusts a CA file:

```bash
sudo sshd -T | grep -i trustedusercakeys
```

2. If the command prints a file, for example `trustedusercakeys /etc/ssh/ca.pub`, append the CA public key to **that** file:

```bash
echo '<CA public key from Step 1.7>' | sudo tee -a /etc/ssh/ca.pub
```

3. If the command prints nothing, create a CA file and point `sshd` to it:

```bash
echo '<CA public key from Step 1.7>' | sudo tee /etc/ssh/akeyless_ca.pub
echo 'TrustedUserCAKeys /etc/ssh/akeyless_ca.pub' | sudo tee -a /etc/ssh/sshd_config
```

4. Validate the configuration and reload `sshd`. The service is `ssh` on Ubuntu and Debian, and `sshd` on other distributions:

```bash
sudo sshd -t && sudo systemctl reload ssh
```

5. Confirm that the login account exists:

```bash
id ubuntu
```

<Callout icon="🚧" theme="warn">
  ### **sshd reads only the first TrustedUserCAKeys line**

  If a `TrustedUserCAKeys` line already exists, including one under `/etc/ssh/sshd_config.d/`, `sshd` ignores any line you add after it. Append the key to the existing file instead. A CA file can hold several keys, one per line, so existing logins keep working.
</Callout>

<Callout icon="📘" theme="info">
  ### `authorized_keys`**&#x20;is not enough**

  Adding the CA public key as a normal line in `~/.ssh/authorized_keys` does not let certificates log in. If you must use `authorized_keys`, prefix the line with `cert-authority`.
</Callout>

If the target refuses the login, sessions fail with `AKL-NET-001-13`. Check the target's log with `sudo journalctl -u ssh -n 20 --no-pager`.

### Step 3: Prepare the Docker host

Run every command from here on, on the Docker host, in the `modern-pam/` folder.

1. Download the Compose files and create your configuration files:

```bash
git clone -b feat/modern-pam-compose https://github.com/akeylesslabs/docker-compose.git
cd docker-compose/modern-pam
cp gateway.env.example gateway.env
cp modern-pam.env.example modern-pam.env
```

2. Create the bastion's SSH host key. It must stay the same across restarts, so create it once:

```bash
ssh-keygen -t rsa -b 2048 -m PEM -f ./hostkey -N '' -q && chmod 600 ./hostkey
sudo chown 65532:65532 ./hostkey
```

The bastion runs as user 65532. Skip the `chown` on Docker Desktop for Mac. With rootless Docker, use the first number of your range in `/etc/subuid` plus 65531.

3. Add the host key of every SSH target to `./known_hosts`. The bastion refuses any target that is not listed. Use `-p <port>` for a port other than 22:

```bash
ssh-keyscan -T 5 <target-1> <target-2> > ./known_hosts
ssh-keygen -lf ./known_hosts
```

Compare each fingerprint with the one the target reports, for example with `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` on the target. If the file is empty, the Docker host cannot reach the targets yet; fix the firewall first.

<Callout icon="❗️" theme="error">
  ### **Create&#x20;**`hostkey`**&#x20;and&#x20;**`known_hosts`**&#x20;before the first start**

  If either file is missing when the stack starts, Docker creates an empty directory with that name, and the bastion restarts in a loop with `hostkey: is a directory`. Remove the directory and create the file.
</Callout>

### Step 4: Configure gateway.env

Edit `gateway.env` and replace every `XXXXXX`:

| Variable                                 | Value                                                                                          |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `CLUSTER_NAME`                           | A name for the Gateway, as it appears in the Akeyless Console. For example, `modern-pam-eval`. |
| `UNIFIED_GATEWAY`                        | `true`. Keep as is.                                                                            |
| `GATEWAY_ACCESS_ID`                      | The Gateway's Access ID from Step 1.3.                                                         |
| `GATEWAY_ACCESS_TYPE`                    | `access_key` for an API Key. For other types, use the type name, for example `aws_iam`.        |
| `GATEWAY_ACCESS_KEY`                     | The Gateway's Access Key from Step 1.3. Remove this line for cloud identity types.             |
| `ALLOWED_ACCESS_PERMISSIONS`             | Who can use and manage this Gateway. See the example below.                                    |
| `USE_CLUSTER_CACHE`                      | `false`. Keep as is.                                                                           |
| `REMOTE_ACCESS_SSH_SERVICE_INTERNAL_URL` | `http://akeyless-modern-pam:9900`. Keep as is.                                                 |
| `REMOTE_ACCESS_WEB_SERVICE_INTERNAL_URL` | `http://akeyless-modern-pam:8888`. Keep as is.                                                 |

`ALLOWED_ACCESS_PERMISSIONS` needs three entries, each with its own name:

- The Gateway's Access ID, with `admin`.
- The broker's Access ID, with `sra_config` and `dynamic_secret`. Without `sra_config`, the Gateway refuses the bastion's registration. Without `dynamic_secret`, database, Kubernetes and remote desktop sessions fail.
- The Access ID of each person who manages the Gateway from the Console, with `admin`. For a shared SAML or OIDC method, add `sub_claims` that name the person. Otherwise every user of that method becomes an admin.

```bash
ALLOWED_ACCESS_PERMISSIONS='[{"name":"Gateway","access_id":"p-gateway1234","permissions":["admin"]},{"name":"Modern PAM","access_id":"p-broker5678","permissions":["sra_config","dynamic_secret"]},{"name":"Admin Jane","access_id":"p-saml9012","permissions":["admin"],"sub_claims":{"email":["jane@example.com"]}}]'
```

### Step 5: Configure modern-pam.env

Edit `modern-pam.env`. You change four values; keep the others as shipped.

| Variable                                                                | Value                                                                                                     |
| ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `MODERN_PAM_BROKER_ACCESS_ID`                                           | **Change.** The broker's Access ID from Step 1.4.                                                         |
| `MODERN_PAM_BROKER_ACCESS_KEY`                                          | **Change.** The broker's Access Key from Step 1.4.                                                        |
| `MODERN_PAM_SSH_CA_PUBLIC_KEY`                                          | **Change.** The CA public key from Step 1.7. For several issuers, put one key per line inside the quotes. |
| `MODERN_PAM_WEB_ALLOWED_ORIGINS`                                        | **Change.** The address users open the Portal on, for example `http://203.0.113.10:8000`. See below.      |
| `MODERN_PAM_AUTH_MODE`                                                  | `broker`. Keep as is.                                                                                     |
| `MODERN_PAM_GATEWAY_URL`                                                | `http://akeyless-gateway:8000/api/v2`. Keep as is.                                                        |
| `MODERN_PAM_GATEWAY_CONFIG_URL`                                         | `http://akeyless-gateway:8000`. Keep as is.                                                               |
| `MODERN_PAM_ALLOW_IN_PROCESS_BROKER`                                    | `true`. Required for this release. Keep as is.                                                            |
| `MODERN_PAM_CONTROL_ADDR`, `MODERN_PAM_SSH_ADDR`, `MODERN_PAM_WEB_ADDR` | `0.0.0.0:9900`, `0.0.0.0:2222`, `0.0.0.0:8888`. Keep as is.                                               |
| `MODERN_PAM_SSH_EXTERNAL_PORT`                                          | `2222`. Change only if you change the published port in `docker-compose.yaml`.                            |
| `MODERN_PAM_SSH_HOST_KEY_FILE`, `MODERN_PAM_SSH_KNOWN_HOSTS_FILE`       | Paths inside the container. Keep as is.                                                                   |
| `MODERN_PAM_GUACD_ADDR`                                                 | `akeyless-modern-pam-guacd:4822`. Keep as is.                                                             |

`MODERN_PAM_WEB_ALLOWED_ORIGINS` must match the browser's address bar exactly: the scheme, the host and the port, with no path. Separate several origins with commas. If it is wrong, browser sessions fail with `request Origin ... is not authorized`. Without the scheme, remote desktop sessions never render.

<Callout icon="🚧" theme="warn">
  ### **Keep the Gateway URLs on the Docker service name**

  `akeyless-gateway` is the Gateway's name on the internal Docker network. Do not replace it with the host's public IP or DNS name. From inside the host, that address can time out, and the bastion never registers.
</Callout>

<Callout icon="📘" theme="info">
  ### **Testing on your laptop**

  Do not open the Portal on `localhost`: SAML sign-in does not complete there. Map a name to `127.0.0.1` in `/etc/hosts`, for example `modern-pam.test`, use `http://modern-pam.test:8000` as the origin, and add `http://modern-pam.test:8000/*` to the allowed redirect URIs of your SAML Authentication Method.
</Callout>

### Step 6: Start the stack

```bash
docker compose up -d
```

The bastion starts after the Gateway passes its health check. The bastion may restart a few times while the Gateway finishes authenticating. This is expected.

After you change `modern-pam.env`, recreate the bastion. A plain `restart` does not reload the file:

```bash
docker compose up -d --force-recreate akeyless-modern-pam
```

After you change `known_hosts`, a restart is enough: `docker compose restart akeyless-modern-pam`.

### Step 7: Finish the setup in the Akeyless Console

1. Go to **Gateways** and confirm that the Gateway named in `CLUSTER_NAME` appears.
2. Open the Gateway. Next to **Gateway URL (Configuration)**, click the edit icon and enter the address users reach the Gateway on, for example `http://203.0.113.10:8000`. The Gateway does not set this value itself.
3. Confirm that the **Remote Access** indicator on the Gateway is green. It turns green once the bastion authenticates as the broker and registers with the Gateway.

### Step 8: Verify the deployment

Check the bastion's startup checks:

```bash
docker logs akeyless-modern-pam 2>&1 | grep -iE "GW-REACH|GW-AUTH|listening|preflight check failed" | tail
```

A healthy bastion shows `GW-REACH ... PASS`, `GW-AUTH ... PASS`, `ssh gate listening` and `web gate listening`. `GW-AUTH PASS` proves that the Gateway is up and accepts the broker identity.

Check the Gateway:

```bash
curl http://localhost:8000/health
```

The response is `Health Check Ok`.

### Step 9: Connect to a target

**From the Zero Trust Portal**

1. Open `http://<docker-host>:8000/sra/portal/` and sign in with the Authentication Method associated with `/ModernPAM/users-role`.
2. Select `/ModernPAM/SSH-Issuer`, select a host, and click **Connect**.
3. A terminal opens in the browser, logged in as `ubuntu`.

**From the Akeyless CLI**

```bash
akeyless connect -c /ModernPAM/SSH-Issuer -t ubuntu@<target>:22 \
  -g http://<docker-host>:8000 --via-sra <docker-host>:2222
```

`-c` names the SSH Certificate Issuer. For a database or RDP session, also pass the secret with `-n <secret>`. The first connection asks you to trust the bastion's host key, which stays the same while `./hostkey` is unchanged.

In Modern PAM 0.10.0, `--ssh-extra-args` and `-C` have no effect. To run commands, send them on standard input, for example `printf 'id\nexit\n' | akeyless connect ...`.

If a session fails, the bastion log shows the cause:

```bash
docker logs akeyless-modern-pam 2>&1 | grep "session ended with error" | tail -3
```

## Next steps

- Narrow `/ModernPAM/broker-role` to the issuer and the secrets that Modern PAM serves.
- Add database and remote desktop targets with [Dynamic Secrets](https://docs.akeyless.io/docs/dynamic-secrets) or [Rotated Secrets](https://docs.akeyless.io/docs/rotated-secrets).
- To troubleshoot errors such as `AKL-NET-001-13` or `AKL-SCRT-003-01`, see [Troubleshooting](https://docs.akeyless.io/docs/sra-troubleshooting). \[TODO: confirm the slug once the troubleshooting page is published]
- For production, use the `akeyless-gateway` Helm chart with `modernPam.enabled: true`.
