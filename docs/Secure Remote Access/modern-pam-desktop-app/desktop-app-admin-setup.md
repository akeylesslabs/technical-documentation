---
title: Desktop App Admin Setup
deprecated: false
hidden: false
metadata:
  robots: index
---
Do these steps once per Gateway. After that, the desktop app finds every address by itself, and users only sign in and click **Connect**.

The examples use these placeholders. Replace them with your own values:

| Placeholder                | Meaning                                                    |
| :------------------------- | :--------------------------------------------------------- |
| `https://gw.example.com`   | The address users reach the Gateway on (`CLUSTER_URL`)     |
| `bastion.example.com:2222` | The SSH bastion's public `host:port`                       |
| `https://gw.example.com/sra/web-client` | The web bastion, served by a unified Gateway  |
| `/team/...`                | The folder for your items, issuer, and role               |

## Summary

| #  | What                                                                                           | Why                                                                                                                                        |
| :- | :--------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------- |
| 1  | Gateway **5.6.0** or later, unified, with `CLUSTER_URL` set to the address clients use          | Items name their Gateway by this URL. On 5.6.0 and later, every user allowed to connect can read the SSH bastion's address.                |
| 2  | An SSH bastion published on a port clients reach, with `EXTERNAL_SSH_PORT` set to that port     | This is what `ssh` connects to                                                                                                              |
| 3  | A web bastion for browsers (served by a unified Gateway at `/sra/web-client`)                   | Browser and Secure Window sessions                                                                                                          |
| 4  | An SSH certificate issuer whose CA the bastion (and certificate-based SSH targets) trust        | Signs the short-lived certificates installed apps use                                                                                       |
| 5  | Gateway **Allowed SSH URL** = the bastion's public `host:port`, no scheme                       | How the app finds the bastion                                                                                                               |
| 6  | Gateway **Allowed URLs** = the Gateway's own URL, **not** the web bastion                       | The CLI posts its session setup to `<allowed URL>/sra/ssh-config`                                                                          |
| 7  | Gateway **Desktop App** settings: Secure Web Access URL and default SSH certificate issuer      | Browser sessions; items without an issuer of their own use the default                                                                      |
| 8  | Items with Secure Remote Access enabled, the Gateway, a host, and a certificate issuer          | Gives the app the Gateway, target, and issuer                                                                                              |
| 9  | A role with a Secure Remote Access rule on the items (and Read on an issuer for installed apps) | Access                                                                                                                                      |
| 10 | Network: clients reach the Gateway, SSH bastion, and web bastion ports                         | Connectivity                                                                                                                                |

## 1. Gateway

Deploy Gateway **5.6.0 or later** as a unified Gateway with Secure Remote Access. Older Gateways show the SSH bastion's address only to Gateway admins, so other users get a prompt asking for it.

| Variable                                   | Example                              | Required          | Meaning                                                                                       |
| :----------------------------------------- | :----------------------------------- | :---------------: | :-------------------------------------------------------------------------------------------- |
| `GATEWAY_ACCESS_ID`, `GATEWAY_ACCESS_TYPE` | `p-xxxxxxxx`, `access_key`           | ✓                 | How the Gateway authenticates to Akeyless                                                    |
| `CLUSTER_NAME`                             | `pam-gateway`                        | ✓                 | Cluster name                                                                                 |
| `CLUSTER_URL`                              | `https://gw.example.com`             | ✓                 | The URL clients and items use for this Gateway. **Must match the URL items are created with.** |
| `UNIFIED_GATEWAY`                          | `true`                               | ✓                 | Unified Gateway and Secure Remote Access mode                                                |
| `REMOTE_ACCESS_SSH_SERVICE_INTERNAL_URL`   | `http://akeyless-sra-ssh:9900`       | ✓ for SSH and databases | The SSH bastion's control API on the internal network                                  |
| `REMOTE_ACCESS_WEB_SERVICE_INTERNAL_URL`   | `http://akeyless-sra-web:8888`       | For browsers      | Where the Gateway proxies `/sra/web-client`                                                  |
| `ALLOWED_ACCESS_PERMISSIONS`               | your admin auth methods              | ✓                 | Who may manage the Gateway. Users who only connect do not need to be listed.                |

Without `CLUSTER_URL`, creating an item with that Gateway fails with `invalid gateway url`, and items carry no Gateway.

## 2. SSH bastion

* Image `akeyless/zero-trust-bastion`, `REMOTE_ACCESS_TYPE=ssh-proxy`.
* Run it as **root** and **privileged**: SSH mode writes `/etc/ssh/ca.pub`, edits `/etc/passwd` for session users, and mounts `/dev/pts`.
* Mount the CA public key of **every issuer users sign in to the bastion with** at `/var/akeyless/creds/ca.pub`, one key per line. The bastion reads it when it starts, so restart it after a change.
* Publish its SSH port to users (for example `22` on a load balancer, or `2222`), and set **`EXTERNAL_SSH_PORT`** to that same published port.
* Its SSH banner is `SSH-2.0-Go`, which tells it apart from a host's OpenSSH.

Example environment:

```text
UNIFIED_GATEWAY="true"
USE_CLUSTER_CACHE="true"
GATEWAY_URL="http://akeyless-gateway:8000"
INTERNAL_GATEWAY_API="http://akeyless-gateway:8080"
REMOTE_ACCESS_SSH_SERVICE_INTERNAL_URL="http://akeyless-sra-ssh:9900"
REDIS_ADDR="akeyless-cache:6379"
```

## 3. Web bastion

A unified Gateway serves the web bastion at `/sra/web-client`. If you deploy it separately:

* Same image, `REMOTE_ACCESS_TYPE=web`, with its port published.
* Run it as the **image's own user** (UID 1001), not root. As root, its embedded Postgres fails with `peer authentication failed for user "akeyless"`.
* Do not run one container with no `REMOTE_ACCESS_TYPE`: that combined mode needs root for SSH and non-root for web, so it fails either way.

## 4. SSH certificate issuer

Create a CA key and an SSH certificate issuer, and mount the CA's public key into the SSH bastion. SSH servers that accept certificate logins must trust the same CA key (`TrustedUserCAKeys` in `sshd_config`).

```shell
akeyless create-key --name /team/ssh-ca --alg RSA2048
akeyless get-rsa-public --name /team/ssh-ca        # the "ssh" field is the CA public key

akeyless create-ssh-cert-issuer --name /team/ssh-issuer --signer-key-name /team/ssh-ca \
  --allowed-users 'ubuntu,session_*' --ttl 3600 \
  -x 'permit-pty=' -x 'permit-port-forwarding=' \
  --secure-access-enable true --secure-access-host web-server-01 \
  --secure-access-ssh-creds-user ubuntu --secure-access-use-internal-ssh-access true \
  --secure-access-gateway https://gw.example.com
```

The issuer must allow the bastion's per-session users (`session_*`) and port forwarding, which database, Kubernetes, and RDP tunnels use.

## 5. Gateway remote access settings

In the Console (**Gateway** → **Remote Access**) or with the CLI:

```shell
GW=https://gw.example.com
akeyless gateway update remote-access -u $GW \
  --allowed-ssh-url bastion.example.com:2222 --allowed-urls $GW
akeyless gateway update remote-access-desktop-app -u $GW \
  --desktop-app-secure-web-access-url https://gw.example.com/sra/web-client \
  --desktop-app-ssh-cert-issuer /team/ssh-issuer
akeyless gateway get remote-access -u $GW --json
```

* **Allowed SSH URL:** the SSH bastion's public `host:port`, exactly as users reach it, with **no scheme**. On Gateway 5.6.0 and later, every user allowed to connect to an item can read it.
* **Allowed URLs:** the **Gateway's own URL**. Akeyless turns it into `<url>/sra/ssh-config` (where the CLI posts session setup) and `<url>/sra/web-client`. If you set the web bastion here, every installed-app connect fails with `invalid character 'p' after top-level value`.
* **Desktop App:** the Secure Web Access URL (for browsers) and the default SSH certificate issuer.

## 6. Items

Create items with Secure Remote Access enabled, the Gateway, the target host, and the certificate issuer. Leave out a per-item bastion so Connect uses the Gateway's Allowed SSH URL. The Gateway's own identity must be able to read the items and the issuer (a standard Gateway setup already does this).

### Databases

```shell
GW=https://gw.example.com
ISSUER=/team/ssh-issuer
COMMON="--gateway-url $GW --user-ttl 60m --secure-access-enable true --secure-access-web true \
  --secure-access-certificate-issuer $ISSUER"

# Targets: the database's own admin login
akeyless target create db --name /team/mysql-target    --db-type mysql    --host mysql.internal    --port 3306  --user-name root     --pwd '<admin password>' --db-name mysql
akeyless target create db --name /team/postgres-target --db-type postgres --host postgres.internal --port 5432  --user-name postgres --pwd '<admin password>' --db-name postgres
akeyless target create db --name /team/mongo-target    --db-type mongodb  --host mongo.internal    --port 27017 --user-name root     --pwd '<admin password>' --db-name admin --mongodb-default-auth-db admin
akeyless target create db --name /team/mssql-target    --db-type mssql    --host mssql.internal    --port 1433  --user-name sa       --pwd '<admin password>' --db-name master

# Dynamic secrets
akeyless dynamic-secret create mysql      --name /team/mysql-dynamic    --target-name /team/mysql-target    --secure-access-host mysql.internal:3306    --secure-access-db-name mysql    $COMMON
akeyless dynamic-secret create postgresql --name /team/postgres-dynamic --target-name /team/postgres-target --secure-access-host postgres.internal:5432 --secure-access-db-name postgres $COMMON
akeyless dynamic-secret create mongodb    --name /team/mongo-dynamic    --target-name /team/mongo-target    --secure-access-host mongo.internal:27017   --secure-access-db-name admin    $COMMON \
  --mongodb-name test --mongodb-roles '[{"role":"readWrite","db":"test"},{"role":"changeOwnPasswordRole","db":"admin"}]'
akeyless dynamic-secret create mssql      --name /team/mssql-dynamic    --target-name /team/mssql-target    --secure-access-host mssql.internal:1433    --secure-access-db-name master   $COMMON \
  --mssql-creation-statements "CREATE LOGIN [{{name}}] WITH PASSWORD = '{{password}}'; CREATE USER [{{name}}] FOR LOGIN [{{name}}]; GRANT EXECUTE ON dbo.akeyless_set_session_password TO [{{name}}];" \
  --mssql-revocation-statements "DROP USER IF EXISTS [{{name}}]; DROP LOGIN [{{name}}];"
```

MongoDB needs a role with `changeOwnPassword`, and SQL Server needs a helper procedure. See [Databases in the Desktop App](doc:databases-in-the-desktop-app).

For Oracle, leave out `--secure-access-db-name` and tag the item with its service name (`--add-tag 'db:FREEPDB1'`). Oracle opens in a browser only.

### Kubernetes

```shell
akeyless target create k8s --name /team/k8s-target --k8s-cluster-endpoint https://k8s.internal:6443 \
  --k8s-cluster-ca-cert '<base64 CA certificate>' --k8s-cluster-token '<service account token>'
akeyless dynamic-secret create k8s --name /team/k8s-dynamic --target-name /team/k8s-target \
  --k8s-service-account-type fixed --k8s-service-account pam-user --k8s-namespace demo \
  --gateway-url $GW --user-ttl 60m --secure-access-enable true --secure-access-web true \
  --secure-access-cluster-endpoint https://k8s.internal:6443 \
  --secure-access-dashboard-url http://k8s-dashboard.internal \
  --secure-access-allow-port-forwading true --secure-access-certificate-issuer $ISSUER
```

Port forwarding must be allowed for Kubernetes apps (Lens, Headlamp, k9s, kubectl). Web access needs a dashboard URL.

### SSH

* **Certificate login:** the SSH certificate issuer itself is the item (host and SSH user, as in step 4).
* **Password login:** a static secret whose value is the SSH password:

  ```shell
  akeyless create-secret --name /team/ssh-password --value '<ssh password>' \
    --secure-access-enable true --secure-access-ssh-creds password \
    --secure-access-host legacy-server-01 --secure-access-ssh-user admin \
    --secure-access-certificate-issuer $ISSUER --secure-access-gateway $GW
  ```

### RDP

```shell
akeyless create-secret --name /team/rdp-desktop --value '<desktop password>' \
  --secure-access-enable true --secure-access-host win-desktop-01 \
  --secure-access-rdp-user administrator --secure-access-gateway $GW
```

To open RDP items in remote desktop apps, users also need Read on the item. See [RDP in the Desktop App](doc:rdp-in-the-desktop-app).

### Rules for creating items

* `gateway_details` appears only with `describe-item --gateway-details`. A plain `describe-item` returns it empty; that is not a fault.
* `dynamic-secret update` resets any setting left out. In particular, `--gateway-url` falls back to `http://localhost:8000`, so pass every setting again on update.

## 7. Roles and access

```shell
R=/team/pam-users
akeyless create-role --name $R
akeyless set-role-rule --role-name $R --path '/team/*' -c allow_access --rule-type pam-rule   # browsers
akeyless set-role-rule --role-name $R --path '/team/ssh-issuer' -c read --rule-type item-rule  # installed apps
akeyless assoc-role-am --role-name $R --am-name '/SAML/okta' --sub-claims groups=engineering
```

* **Browser and Secure Window:** a **Secure Remote Access** rule on the items, with **Allow access**, **Justify access only** (users give a reason, recorded with the session), or **Request access** (an approver approves under **Access Requests**). No Read permission is needed.
* **Installed apps** (terminals, database apps, Kubernetes apps, code editors): also an **Items** rule with **Read** on the issuer's **exact path** (for example `/team/ssh-issuer`), with **Apply recursively** off. A path ending in `/*` covers the folder's contents, not the issuer itself. Users never need Read on the database, Kubernetes, or SSH secret itself.
* **Remote desktop apps** and the **Azure CLI:** also **Read** on the item itself.
* **API keys:** the auth method's **Allowed Client Types** must include **SDK**, or be empty.

### Optional: two issuers

When users must not read the issuer that signs in to the targets:

1. Create a second SSH certificate issuer with its own CA key.
2. Mount that CA public key into the **SSH bastion only**. Do not add it to the targets' `TrustedUserCAKeys`, or the second issuer would protect nothing.
3. Give users **Read** on the second issuer instead of the first.

The items keep the first issuer. The app signs users in to the bastion with the second issuer, and the bastion signs in to the target with the item's issuer. Give users Read on only one such issuer to avoid the issuer prompt.

### Optional: issuers protected by a customer fragment

If the issuer's key is protected by a customer fragment (zero knowledge), only a Gateway holding the fragment can sign with it. The app detects this and asks the issuer's Gateway (or the item's Gateway) to sign the certificate. Make sure that Gateway holds the fragment.

## 8. Network

| From                    | To                                                 | Port                         | Purpose                                                |
| :---------------------- | :------------------------------------------------- | :--------------------------- | :----------------------------------------------------- |
| Users' computers        | Akeyless SaaS (`*.akeyless.io`)                    | 443                          | Sign-in, item list, certificates                       |
| Users' computers        | Gateway                                            | Gateway port (for example 443 or 8000) | Gateway settings, session setup, web client  |
| Users' computers        | SSH bastion                                        | Published SSH port (for example 22 or 2222) | SSH sessions and tunnels               |
| Users' computers        | Web bastion (if the Gateway does not serve it)     | Its published port           | Browser sessions                                       |
| SSH bastion             | Gateway's public `CLUSTER_URL`                     | Gateway port                 | The bastion calls the Gateway at its public URL       |
| Gateway                 | Akeyless SaaS                                      | 443 outbound                 | Registration, items, dynamic secrets                   |
| Bastions                | Targets                                            | 22, 3306, 5432, 27017, 1433, 1521, 3389, 6443, … | The sessions themselves           |
| Gateway                 | Windows hosts (RDP dynamic secrets)                | 5985 (WinRM)                 | Creating temporary Windows users                       |

Database, Kubernetes, and server ports stay internal: only the bastions connect to them. The SSH bastion's control port (9900) does not need to be reachable from users' computers.

## 9. Optional: preconfigured sign-in

To lock the sign-in screen to your SAML, OIDC, or alias sign-in, deploy a policy with MDM. See [Preconfigured Sign-In with MDM](doc:preconfigured-sign-in-with-mdm).
