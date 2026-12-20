---
title: Prerequisites and Preparation
excerpt: >-
  Akeyless configuration, PKCS#11 library installation, permissions, pre-checks,
  and backups required before migrating Oracle TDE master keys.
deprecated: false
hidden: false
metadata:
  robots: index
---
Complete every section of this page before you start a [forward migration](https://docs.akeyless.io/docs/oracle-tde-migrate-file-wallet-to-akeyless) or a [reverse migration](https://docs.akeyless.io/docs/oracle-tde-migrate-akeyless-to-file-wallet). Nothing on this page changes the TDE configuration of the database, and the standard library installation does not require a database restart.

Perform the host steps on **every database host**: each Oracle RAC node, the primary, and every Data Guard standby.

## Requirements

| Item            | Requirement                                                                                                                                                                                        |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Oracle Database | 19c or later, with TDE in use and the software keystore password known. Oracle Database 19c requires Release Update 19.5 or later. Akeyless recommends the current Release Update. |
| Parameters      | `WALLET_ROOT` set, `TDE_CONFIGURATION` set to `KEYSTORE_CONFIGURATION=FILE`                                                                                                                        |
| Privileges      | `SYSDBA` or `SYSKM` for `ADMINISTER KEY MANAGEMENT`, `ALTER SYSTEM` for `TDE_CONFIGURATION`, `SYSASM` or the Grid owner for `asmcmd` when the wallet is on ASM, and root for the library directory |
| Akeyless        | An account, an [Authentication Method](https://docs.akeyless.io/docs/access-and-authentication-methods) for the database hosts, and an Access Role on the key path                                 |
| Network         | Every database host can reach the Akeyless API endpoint used in `pkcs11.conf`                                                                                                                      |
| Backups         | A destination for wallet copies outside the wallet location, and a working RMAN backup configuration                                                                                               |

To check the release and Release Update of the database:

```sql
SELECT version_full FROM v$instance;
```

On Oracle Database 19c below Release Update 19.5, the migration fails or leaves the PDBs without access to their keys. Apply a Release Update before you continue.

On Oracle Database 19c, also apply the Data Pump Bundle Patch that matches your Release Update. See My Oracle Support Doc ID 2819284.1. Without it, an encrypted Data Pump export or a transportable tablespace export that uses `ENCRYPTION_PASSWORD` fails with `ORA-39126` and `ORA-01422` while the configuration is `HSM|FILE`.

If the database still uses `ENCRYPTION_WALLET_LOCATION` in `sqlnet.ora` instead of `WALLET_ROOT`, move to `WALLET_ROOT` and `TDE_CONFIGURATION` by following the Oracle documentation before you continue. Point `WALLET_ROOT` at the parent of the existing wallet directory so that the wallet is found in `<WALLET_ROOT>/tde`.

## Configure Akeyless

1. Decide where the database hosts send API requests.

   | Endpoint                          | `akeyless_url` value                 |
   | --------------------------------- | ------------------------------------ |
   | Akeyless Gateway, API endpoint    | `https://<gateway-host>:8000/api/v2` |
   | Akeyless Gateway, legacy API port | `https://<gateway-host>:8081`        |
   | Akeyless SaaS                     | `https://api.akeyless.io`            |

   Use your own [Akeyless Gateway](https://docs.akeyless.io/docs/gateway-overview) when you use Classic Keys or [Zero-Knowledge Encryption](https://docs.akeyless.io/docs/zero-knowledge) with a Customer Fragment. Use `https` for the Gateway address. The library sends its credentials and every key request to this address.

2. Create an Authentication Method for the database hosts. The library supports `access_key`, `aws_iam`, `azure_ad`, and `gcp`. Cloud identity methods avoid storing an access key on the host. When you use one, make sure the identity of **every** host, including standby hosts in another region or account, is accepted by the Authentication Method.

3. Choose the folder that will hold the TDE master keys, for example `/DB/Oracle/<DB_NAME>`. This becomes `base_item_path`. Use one folder per database or per Data Guard configuration. All Oracle RAC nodes and all standbys of the same database must use the same folder.

4. Associate the Authentication Method with an Access Role that grants `create`, `read`, and `list` on `<base_item_path>/*`. Do not grant `delete`.

5. Decide the key type. By default the library creates DFC keys. To create [Classic Keys](https://docs.akeyless.io/docs/classic-keys) instead, set `use_classic_keys="true"` in `pkcs11.conf` and point `akeyless_url` at your Gateway. On that Gateway, add the Authentication Method of the database hosts under **Access Permissions** with the Classic Keys permission (`classic_keys`). See [Gateway Access Permissions Reference](https://docs.akeyless.io/docs/gateway-access-permissions-reference). The Access Role alone is not enough. Without the Gateway permission the Gateway rejects the key creation and `MIGRATE` fails.

<Callout icon="⚠️" theme="warn">
  ### **Warning:**

  After a migration the database cannot open its encrypted data without the key items under `base_item_path`. Protect that folder from deletion, and do not change `base_item_path` or the Akeyless account once keys exist.
</Callout>

### Separate Duties

Managing the master keys in Akeyless lets you separate the people who administer the database from the people who control its keys.

* Let the security team own the key folder, the Access Role, and the Authentication Method. Database administrators do not need any Akeyless permission to run the database.
* Give each database, or each Data Guard configuration, its own Authentication Method and its own folder, so that access can be reviewed and revoked per database.
* Grant only `create`, `read`, and `list`. Keep `delete` and role administration with the security team.
* Prefer a cloud identity Authentication Method (`aws_iam`, `azure_ad`, `gcp`) where the hosts run in a cloud. With `access_key`, the key in `pkcs11.conf` is a credential on the database host: restrict the file as described below and rotate the access key according to your policy.
* Review key usage in the [Audit Logs](https://docs.akeyless.io/docs/audit-logs), filtered by the Access ID used in `pkcs11.conf`, and forward the logs to your SIEM with [Log Forwarding](https://docs.akeyless.io/docs/gateway-log-forwarding).

### Plan for Availability

After a migration the database depends on the Akeyless endpoint continuously, not only at startup.

| The database calls Akeyless | When                                                                                                            |
| --------------------------- | --------------------------------------------------------------------------------------------------------------- |
| To open the keystore        | Every instance startup, PDB open, and Data Guard role change                                                    |
| For key operations          | Creating or rotating a master key, creating an encrypted tablespace or column key, `MIGRATE`, `REVERSE MIGRATE` |
| For the keystore heartbeat  | Every three seconds, from each instance, for as long as the keystore is open                                    |

The heartbeat is an Oracle mechanism for external keystores. Oracle performs a small operation with the master key through the PKCS#11 library every three seconds. **When the heartbeat fails, Oracle closes the keystore.** The database stays up, but encrypted data cannot be read or written (`ORA-28365`) until the keystore is open again. A short network interruption can be enough. When the connection returns, the keystore normally reopens by itself within seconds.

How fast sessions fail depends on how the endpoint becomes unreachable. When the connection is refused, for example because the Gateway is stopped, statements fail at once with `ORA-28365`. When packets are dropped, for example by a firewall or during a network outage, each attempt waits for the TCP timeout of about 30 seconds, and sessions hang for minutes before they fail. Recovery is automatic in both cases.

* Do not point `akeyless_url` at a single Gateway instance for a production database. Run more than one Gateway instance and use the address of the load balancer or service in front of them. See [Choose a Deployment Model](https://docs.akeyless.io/docs/deploy-gateway) and [Gateway Best Practices](https://docs.akeyless.io/docs/gateway-best-practices).
* Place the endpoint close to the database, on a network path with low and stable latency.
* Make sure the endpoint that a standby site uses stays available when the primary site is lost.
* Expect a constant stream of requests from every instance. Size the Gateway and your log forwarding for it.
* Monitor for heartbeat failures. Oracle records them in the trace file of the `GEN0` background process, not in the alert log. Monitor that trace file for `HSM heartbeat died`, `V$ENCRYPTION_WALLET`, and `/logs/pkcs11.log` for `GO_Login: Error` and other request errors. See [Troubleshooting](https://docs.akeyless.io/docs/oracle-tde-migration-validation-troubleshooting#troubleshooting).
* Deploy a fixed Gateway version, not `latest`, and record the version with the migration. Upgrade the Gateway as a planned change.
* Oracle provides events that change how many failed heartbeats are tolerated (event 28420) and how reconnection is attempted with an auto-login keystore (event 28421). Set them only with guidance from Oracle Support.
* Include the Akeyless endpoint in the startup dependencies and in the disaster recovery runbook of the database.
* If your organization requires FIPS-validated cryptography, see [FIPS Certifications](https://docs.akeyless.io/docs/fips) and [FIPS Mode](https://docs.akeyless.io/docs/fips-mode).

#### Gateway Requirements for SaaS Outages

A Gateway can keep serving the TDE master keys while it cannot reach the Akeyless SaaS, if it was prepared for that before the outage. A Gateway without this preparation stops serving the keys within minutes, and the databases behind it lose access to their encrypted data.

| Requirement | Details |
|---|---|
| Key type | Classic Keys, with `akeyless_url` set to the Gateway. |
| More than one Gateway instance | Behind a load balancer or service address. Not available with Docker Compose, which runs a single Gateway on one host. |
| Cluster cache | A cache shared by all Gateway instances, backed by Redis. See [Cluster Cache for Standalone Deployments](https://docs.akeyless.io/docs/cluster-cache-standalone) and [Cluster Cache for High Availability](https://docs.akeyless.io/docs/cluster-cache-ha). |
| Proactive cache | Enabled, so that the Gateway fetches the keys ahead of use. See [Proactive Caching](https://docs.akeyless.io/docs/proactive-caching) and [Gateway Caching](https://docs.akeyless.io/docs/gateway-caching). |
| Gateway deployment | Kubernetes with [Helm](https://docs.akeyless.io/docs/gateway-deploy-kubernetes-helm), which Akeyless recommends for production, or [Docker Compose](https://docs.akeyless.io/docs/gateway-deploy-docker-compose) with its included Redis service. A Docker Compose deployment runs one Gateway and one Redis on one host and has no failover. A standalone Docker container started with `docker run` has no cluster cache and is not supported for this purpose. |
| Warm cache | After a migration, a key rotation, or a new PDB, wait for one full proactive cache cycle before you rely on the cache. A key created after the last cycle is not in it. |

While the SaaS is unreachable:

* Do not restart Gateway instances or the Redis service of the cluster cache.
* Do not restart the database, and do not create or rotate master keys.
* Expect PDB opens to be slow.

Test this behavior in your own environment before you depend on it.

## Install the Akeyless PKCS#11 Library

Run these steps as root on every database host. Replace `oracle:oinstall` with the owner and group of your Oracle software. The steps are the same for Oracle Database 19c, 21c, 23ai, and 26ai.

1. Download the library.

   ```shell
   curl -fL -o /tmp/libakeyless.so https://akeylessservices.s3.us-east-2.amazonaws.com/services/pkcs11/release/linux/amd64/latest/libakeyless.so
   ```

2. Install it in the standard location that Oracle searches.

   ```shell
   mkdir -p /opt/oracle/extapi/64/hsm/akeyless/0.0.1
   install -m 0755 /tmp/libakeyless.so /opt/oracle/extapi/64/hsm/akeyless/0.0.1/libakeyless.so
   chown -R oracle:oinstall /opt/oracle/extapi
   chmod 755 /opt/oracle/extapi /opt/oracle/extapi/64 /opt/oracle/extapi/64/hsm \
             /opt/oracle/extapi/64/hsm/akeyless /opt/oracle/extapi/64/hsm/akeyless/0.0.1
   ```

   Oracle Database loads the PKCS#11 library from `/opt/oracle/extapi/64/hsm/<vendor>/<version>/` by default. The path is fixed and does not depend on `ORACLE_BASE`. The version directory is a label of your choice. No initialization parameter is needed.

3. Confirm that the library resolves all its dependencies.

   ```shell
   ldd /opt/oracle/extapi/64/hsm/akeyless/0.0.1/libakeyless.so
   ```

   No line may show `not found`.

<Callout icon="⚠️" theme="warn">
  ### **Warning:**

  Keep exactly one PKCS#11 library under `/opt/oracle/extapi/64/hsm`. Oracle loads the first library it finds in that tree, and a database can use only one PKCS#11 vendor library. Keep earlier versions of `libakeyless.so` outside `/opt/oracle/extapi`. Do not run `chown -R` on `/opt/oracle` itself. On many systems `/opt/oracle` is the Oracle base directory.
</Callout>

### Upgrade the Library

A running database keeps the library it loaded at startup. To move to a new version of `libakeyless.so`, restart every database on the host that uses it.

1. Download the new library to `/tmp/libakeyless.so` as in step 1 of the installation.

2. Stop every database instance on the host that uses the library.

3. Copy the current library outside `/opt/oracle/extapi`, so that you can go back to it.

   ```shell
   cp -p /opt/oracle/extapi/64/hsm/akeyless/0.0.1/libakeyless.so /root/libakeyless.so.previous
   ```

4. Replace the library, keep its ownership, and check it.

   ```shell
   install -m 0755 -o oracle -g oinstall /tmp/libakeyless.so /opt/oracle/extapi/64/hsm/akeyless/0.0.1/libakeyless.so
   ldd /opt/oracle/extapi/64/hsm/akeyless/0.0.1/libakeyless.so
   ```

5. Start the database instances. Confirm that the `HSM` row of every container is `OPEN` and that `/logs/pkcs11.log` shows `GO_Login Done` with no errors.

On Oracle RAC each node has its own copy of the library. Upgrade one node at a time and restart only the instance on that node. On Data Guard, upgrade each host separately.

### Optional: Library Upgrades Without a Restart (Oracle Database 21c and Later)

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  Use this only if you need to upgrade the library without restarting the database. For every other database, use the standard location above. Use one location per host, not both.
</Callout>

From Oracle Database 21c, the database can also load a PKCS#11 library from a path given in the `PKCS11_LIBRARY_LOCATION` initialization parameter. A database set up this way can later switch to a new library version online with `ADMINISTER KEY MANAGEMENT SWITCHOVER TO LIBRARY`. A database that loaded its library from the standard location cannot use that statement (`ORA-46706`). Oracle validates the path:

* It must start with `/opt/oracle/extapi/64/pkcs11/`.
* Every directory in the path, **including `/opt` and `/opt/oracle`**, must be owned by root and must not be writable by group or others.
* No component of the path may be a symbolic link.

> ⚠️ **Warning:**
>
> This option is not available when `/opt/oracle` is the Oracle base directory, or is owned by the Oracle software owner for any other reason. Do not change the ownership of `/opt/oracle` to make it work. Use the standard location instead.

Check the ownership first:

```shell
ls -ld /opt /opt/oracle
```

Both lines must show `root` as the owner, with no write permission for group or others. Otherwise Oracle rejects the path with `ORA-46707` or `ORA-32017`, and the database trace file shows a line such as `library location [/opt/oracle] is not owned by root`.

1. Install the library in a directory named after its version.

   ```shell
   mkdir -p /opt/oracle/extapi/64/pkcs11/akeyless/lib/<LIBRARY_VERSION>
   install -m 0755 -o root -g root /tmp/libakeyless.so /opt/oracle/extapi/64/pkcs11/akeyless/lib/<LIBRARY_VERSION>/libakeyless.so
   chown root:root /opt/oracle/extapi /opt/oracle/extapi/64 /opt/oracle/extapi/64/pkcs11 \
                   /opt/oracle/extapi/64/pkcs11/akeyless /opt/oracle/extapi/64/pkcs11/akeyless/lib \
                   /opt/oracle/extapi/64/pkcs11/akeyless/lib/<LIBRARY_VERSION>
   chmod 755 /opt/oracle/extapi /opt/oracle/extapi/64 /opt/oracle/extapi/64/pkcs11 \
             /opt/oracle/extapi/64/pkcs11/akeyless /opt/oracle/extapi/64/pkcs11/akeyless/lib \
             /opt/oracle/extapi/64/pkcs11/akeyless/lib/<LIBRARY_VERSION>
   ```

   Do not run the `chown -R oracle:oinstall /opt/oracle/extapi` command of the standard installation on this host afterwards. It would remove the root ownership that Oracle requires for this path.

2. Set the parameter and restart the database once. Oracle reads the library location at startup. On Oracle RAC, install the library at the same path on every node and use the same value on all instances.

   ```sql
   ALTER SYSTEM SET PKCS11_LIBRARY_LOCATION='/opt/oracle/extapi/64/pkcs11/akeyless/lib/<LIBRARY_VERSION>/libakeyless.so' SCOPE=SPFILE SID='*';
   ```

3. After the restart, confirm that the database processes use the new path and that the `HSM` row of every container is `OPEN`.

   ```sql
   SELECT pkcs11_lib_path, COUNT(*) FROM v$pkcs11_path GROUP BY pkcs11_lib_path;
   ```

   Then move any copy of the library that remains under `/opt/oracle/extapi/64/hsm` outside `/opt/oracle/extapi`.

4. For each later upgrade, install the new library in a new version directory with the same ownership and modes, then switch to it from `CDB$ROOT`:

   ```sql
   ADMINISTER KEY MANAGEMENT SWITCHOVER TO LIBRARY
     '/opt/oracle/extapi/64/pkcs11/akeyless/lib/<NEW_LIBRARY_VERSION>/libakeyless.so'
     FOR ALL CONTAINERS;

   SELECT pkcs11_lib_path, COUNT(*) FROM v$pkcs11_path GROUP BY pkcs11_lib_path;
   ```

   Database processes move to the new library gradually. Keep the earlier version directory until `V$PKCS11_PATH` shows that no process uses it.

## Create the Library Configuration

1. Create the configuration directory and the log directory.

   ```shell
   mkdir -p /var/akeyless/conf /logs
   chown oracle:oinstall /logs
   chmod 750 /logs
   ```

2. Create `/var/akeyless/conf/pkcs11.conf`.

   ```text
   log_level="info"
   log_path="/logs/pkcs11.log"
   akeyless_url="https://<gateway-host>:8000/api/v2"
   default_aes_mechanism="CBC"
   base_item_path="/DB/Oracle/<DB_NAME>"
   [auth]
   access_type="access_key"
   access_id="<AKEYLESS_ACCESS_ID>"
   access_key="<AKEYLESS_ACCESS_KEY>"
   ```

3. Restrict the file to the Oracle software owner. It can contain an access key.

   ```shell
   chown oracle:oinstall /var/akeyless/conf/pkcs11.conf
   chmod 600 /var/akeyless/conf/pkcs11.conf
   ```

### Configuration Reference

| Setting                     | Description                                                                        | Default                   |
| --------------------------- | ---------------------------------------------------------------------------------- | ------------------------- |
| `akeyless_url`              | Akeyless API endpoint. See the table in [Configure Akeyless](#configure-akeyless). | `https://api.akeyless.io` |
| `base_item_path`            | Folder in Akeyless where the TDE master keys are created and searched.             | `/pkcs11`                 |
| `default_aes_mechanism`     | AES mode of the keys the library creates. Oracle TDE requires `CBC`.               | `GCM`                     |
| `log_level`                 | `error`, `info`, or `debug`.                                                       | `info`                    |
| `log_path`                  | Full path of the log file. When empty, the library logs to the system log only.    | Empty                     |
| `use_classic_keys`          | `true` to create Classic Keys instead of DFC keys.                                 | `false`                   |
| `customer_fragment_id`      | Customer Fragment ID for Zero-Knowledge Encryption.                                | Empty                     |
| `split_level`               | Number of fragments for DFC keys.                                                  | `2`                       |
| `[syslog]` `network`, `url` | Protocol (`tcp` or `udp`) and address of a syslog server.                          | `udp`, `localhost:514`    |
| `[auth]` `access_type`      | `access_key`, `aws_iam`, `azure_ad`, or `gcp`.                                     | None, required            |
| `[auth]` `access_id`        | Access ID of the Authentication Method.                                            | None, required            |
| `[auth]` `access_key`       | Access key, for `access_type="access_key"` only.                                   | Empty                     |
| `[auth]` `gcp_audience`     | Audience, for `access_type="gcp"` only.                                            | Empty                     |

The library reads `pkcs11.conf` from `/var/akeyless/conf/`. To use another directory, set the environment variable `AKEYLESS_PKCS11_CONFIG_PATH` to that directory in the environment of the database instance. For a database managed by Oracle Restart or Oracle Clusterware, set it with `srvctl setenv database -db <DB_UNIQUE_NAME> -env "AKEYLESS_PKCS11_CONFIG_PATH=<directory>"`, because the instance does not inherit your shell environment.

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  Use the same `base_item_path`, the same Akeyless account, and the same key type on every host that serves the same database. The log file grows continuously. Rotate it with a copy-and-truncate method, such as `logrotate` with `copytruncate`, so that running database processes keep writing to the same file.
</Callout>

## Verify Connectivity

Run these checks as the Oracle software owner on every database host.

```shell
getent hosts <gateway-host>
curl -sS -o /dev/null -w '%{http_code}\n' --connect-timeout 5 https://<gateway-host>:8000/api/v2
```

* The host name must resolve, and `curl` must print an HTTP status code. Gateway 5.9.0 and later return `405`, and earlier versions return `404`. Both are acceptable for this check. A connection error or a TLS error is not.
* If the Gateway certificate is issued by a private certificate authority, add that CA to the operating system trust store of the host. The library validates TLS certificates against the system trust store. On Oracle Linux and Red Hat Enterprise Linux, run as root:

  ```shell
  cp <CA_CERTIFICATE>.pem /etc/pki/ca-trust/source/anchors/
  update-ca-trust extract
  ```

* A standby in a disaster recovery site must reach an Akeyless endpoint that is available when the primary site is not.

The library authenticates the first time Oracle calls it, which in a forward migration is the `MIGRATE` statement. The log file does not exist before that. A successful authentication writes `GO_Login Done` to the log. See [PKCS#11 Log](https://docs.akeyless.io/docs/oracle-tde-migration-validation-troubleshooting#pkcs11-log).

## The HSM Credential

Oracle requires a credential in every statement that addresses the external keystore, for example `IDENTIFIED BY "<HSM_CREDENTIAL>"`, and stores the same value in the FILE wallet as the `HSM_PASSWORD` secret for auto-login.

The Akeyless PKCS#11 library authenticates to Akeyless with the `[auth]` section of `pkcs11.conf`. It does not compare the value that Oracle passes. Because of that:

* Choose one non-empty string and use it in every statement and in the `HSM_PASSWORD` secret. The examples in the Akeyless documentation use `AKEYLESS`.
* Do not use a real password or an Akeyless access key as this value.
* When Oracle reports `ORA-28353` or an incorrect HSM password or PIN, the cause is between the library and Akeyless. Check `pkcs11.conf`, the Access Role, and connectivity. Do not try other credential strings. See [ORA-28353: Find the Cause](https://docs.akeyless.io/docs/oracle-tde-migration-validation-troubleshooting#ora-28353-find-the-cause).
* Store the `HSM_PASSWORD` secret **before** `MIGRATE`. Oracle rejects the statement afterwards. See [Step 3](https://docs.akeyless.io/docs/oracle-tde-migrate-file-wallet-to-akeyless#step-3-store-the-hsm-credential-in-the-file-wallet).

## Pre-Checks

Connect to `CDB$ROOT` as `SYSDBA` and record the output of the following queries. They are read-only.

```sql
SET LINESIZE 220 PAGESIZE 100
COLUMN name FORMAT A24
COLUMN value FORMAT A60
COLUMN wrl_type FORMAT A8
COLUMN wrl_parameter FORMAT A40
COLUMN status FORMAT A30
COLUMN wallet_type FORMAT A14
COLUMN wallet_order FORMAT A10
COLUMN keystore_mode FORMAT A8
COLUMN key_id FORMAT A56
COLUMN activating_pdbname FORMAT A16

SELECT name, db_unique_name, database_role, open_mode, cdb FROM v$database;

SELECT name, value FROM v$parameter
 WHERE name IN ('wallet_root', 'tde_configuration');

SELECT con_id, name, open_mode FROM v$containers ORDER BY con_id;

SELECT con_id, wrl_type, wrl_parameter, status, wallet_type, wallet_order, keystore_mode
  FROM v$encryption_wallet
 ORDER BY con_id, wrl_type;

SELECT con_id, key_id, keystore_type, creation_time, activating_pdbname
  FROM v$encryption_keys
 ORDER BY con_id, creation_time;
```

Expected before a forward migration:

| Check                 | Expected                                                                                                                                                                      |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `wallet_root`         | Set. Note the value. It does not change.                                                                                                                                      |
| `tde_configuration`   | `KEYSTORE_CONFIGURATION=FILE`                                                                                                                                                 |
| Containers            | Every PDB except `PDB$SEED` is `READ WRITE`                                                                                                                                   |
| `V$ENCRYPTION_WALLET` | One row per container, `WRL_TYPE` `FILE` or `ASM`, `STATUS` `OPEN`, `WALLET_ORDER` `SINGLE`                                                                                   |
| `KEYSTORE_MODE`       | `NONE` for `CDB$ROOT`, `UNITED` for PDBs. For `ISOLATED`, see [Isolated Keystore Mode](https://docs.akeyless.io/docs/oracle-tde-migration-topologies#isolated-keystore-mode). |
| `V$ENCRYPTION_KEYS` | At least one key per container, except `PDB$SEED`, which has none. Save the `KEY_ID` values. |

Also confirm the following:

* You can open the software keystore with its password. A wrong password stops the migration at the first step.

  ```sql
  ADMINISTER KEY MANAGEMENT SET KEYSTORE OPEN
    FORCE KEYSTORE
    IDENTIFIED BY "<TDE_WALLET_PASSWORD>"
    CONTAINER = ALL;
  ```

* The wallet directory contains `ewallet.p12` and, when auto-login is used, `cwallet.sso`. Check the auto-login type. `WALLET_TYPE` `LOCAL_AUTOLOGIN` means the file opens only on the host where it was created. See [Auto-Login Keystore Handling](https://docs.akeyless.io/docs/oracle-tde-migration-topologies#auto-login-keystore-handling).

* With Data Guard, the configuration is healthy. See [Health Check](https://docs.akeyless.io/docs/oracle-tde-migration-data-guard#health-check).

## Create Reference Data

Create a small table in an existing encrypted tablespace of each PDB. Reading it back after each stage proves that the database can still decrypt data. Skip this step if you already have a known table in an encrypted tablespace of every PDB.

```sql
ALTER SESSION SET CONTAINER = <PDB_NAME>;

SELECT tablespace_name, encrypted FROM dba_tablespaces WHERE encrypted = 'YES';

CREATE TABLE system.tde_migration_check (
  id    NUMBER PRIMARY KEY,
  note  VARCHAR2(40) NOT NULL
) TABLESPACE <ENCRYPTED_TABLESPACE>;

INSERT INTO system.tde_migration_check VALUES (1, 'before migration');
INSERT INTO system.tde_migration_check VALUES (2, 'before migration');
COMMIT;

SELECT * FROM system.tde_migration_check ORDER BY id;
ALTER SESSION SET CONTAINER = CDB$ROOT;
```

Create the reference data **before** the backups, so that every backup contains it. On a Data Guard configuration the table reaches the standbys through redo.

## Take Backups

Take all of the following before a forward migration, and repeat the wallet and RMAN backups before a reverse migration. Keep each set in its own directory and name the directory after the stage, for example `<BACKUP_DIR>/pre_migrate_<YYYYMMDD>`.

### 1. Wallet Files

Copy every `.p12` and `.sso` file. Leave the originals in place.

**Wallet on a file system**

```shell
mkdir -p <BACKUP_DIR>/pre_migrate_<YYYYMMDD> && chmod 700 <BACKUP_DIR>/pre_migrate_<YYYYMMDD>
cp -p <WALLET_ROOT>/tde/*.p12 <WALLET_ROOT>/tde/*.sso <BACKUP_DIR>/pre_migrate_<YYYYMMDD>/
sha256sum <BACKUP_DIR>/pre_migrate_<YYYYMMDD>/*
```

**Wallet on ASM**

```shell
export ORACLE_SID=+ASM
export ORACLE_HOME=<GRID_HOME>
export PATH=$ORACLE_HOME/bin:$PATH

mkdir -p <BACKUP_DIR>/pre_migrate_<YYYYMMDD> && chmod 700 <BACKUP_DIR>/pre_migrate_<YYYYMMDD>
asmcmd ls -l <WALLET_ROOT>/tde/
asmcmd cp <WALLET_ROOT>/tde/ewallet.p12 <BACKUP_DIR>/pre_migrate_<YYYYMMDD>/ewallet.p12
asmcmd cp <WALLET_ROOT>/tde/cwallet.sso <BACKUP_DIR>/pre_migrate_<YYYYMMDD>/cwallet.sso
sha256sum <BACKUP_DIR>/pre_migrate_<YYYYMMDD>/*
```

On Oracle RAC the ASM instance name carries the node number, for example `+ASM1`. ASM paths are not visible to `ls`, `cp`, or `scp`. Use `asmcmd` to reach them.

On Data Guard, repeat the wallet copy on every standby. Each database has its own wallet location.

### 2. Keystore Backup Inside the Wallet Location

```sql
ADMINISTER KEY MANAGEMENT BACKUP KEYSTORE
  USING 'pre_akeyless_migration'
  FORCE KEYSTORE
  IDENTIFIED BY "<TDE_WALLET_PASSWORD>";
```

Oracle writes `ewallet_<timestamp>_pre_akeyless_migration.p12` next to `ewallet.p12`, and a timestamped copy of `cwallet.sso` when an auto-login keystore exists. This statement requires an open database. On a mounted standby, rely on the file copies from step 1.

### 3. Parameter and Network Files

```sql
CREATE PFILE='<BACKUP_DIR>/pre_migrate_<YYYYMMDD>/init_<DB_UNIQUE_NAME>.ora' FROM SPFILE;
```

Also copy `sqlnet.ora` and `tnsnames.ora` from the database home.

### 4. Database Backup and Restore Point in Time

```sql
SELECT current_scn, TO_CHAR(SYSTIMESTAMP, 'YYYY-MM-DD HH24:MI:SS TZH:TZM') AS taken_at FROM v$database;
```

```shell
rman target /
```

```text
BACKUP DATABASE TAG 'PRE_HSM_TDE' PLUS ARCHIVELOG TAG 'PRE_HSM_TDE';
BACKUP CURRENT CONTROLFILE TAG 'PRE_HSM_CTRL';
LIST BACKUP SUMMARY;
```

The tag is given twice so that the datafile backups and the archived log backups both carry it.

Record the SCN together with the wallet backup. After a successful `MIGRATE`, a database backup from before the migration combined with the wallet from before the migration is the only way back that does not need Akeyless. See [Fallback and Rollback](https://docs.akeyless.io/docs/oracle-tde-migration-rollback).

### 5. Move the Backups Off the Host

Copy each backup directory to protected storage on another system. A wallet backup that includes `cwallet.sso` opens without a password, so protect it like the keys themselves, and store it separately from the database backups.

## Ready to Migrate

| Check                                                                               | Done on                   |
| ----------------------------------------------------------------------------------- | ------------------------- |
| Akeyless Authentication Method, Access Role, and key folder exist                   | Akeyless                  |
| Oracle Database 19c is at Release Update 19.5 or later | Every host |
| `libakeyless.so` installed in the correct path with the correct ownership           | Every host                |
| `pkcs11.conf` present, mode `600`, same `base_item_path` everywhere                 | Every host                |
| Log directory writable by the Oracle software owner                                 | Every host                |
| Akeyless endpoint reachable                                                         | Every host                |
| Pre-check output saved, software keystore password verified                         | Primary                   |
| Reference data created in every PDB                                                 | Primary                   |
| Wallet copies, keystore backup, PFILE, and RMAN backup taken and moved off the host | Primary and every standby |

Continue with [Migrate a FILE Wallet to Akeyless](https://docs.akeyless.io/docs/oracle-tde-migrate-file-wallet-to-akeyless).