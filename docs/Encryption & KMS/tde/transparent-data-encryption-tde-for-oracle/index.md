---
title: TDE for Oracle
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
Akeyless integrates with Oracle Transparent Data Encryption (TDE) as an external keystore. Oracle creates and uses its TDE master encryption keys in Akeyless through the Akeyless PKCS#11 library `libakeyless.so`, and a small software keystore lets the database open the Akeyless keystore automatically at startup.

## Choose Your Guide

| Your database                                           | Guide                                                                                                                                                                                                                       |
| ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Does not use TDE yet: no keystore and no encrypted data | This page                                                                                                                                                                                                                   |
| Already uses TDE with a software keystore (FILE wallet) | [Oracle TDE Keystore Migration](https://docs.akeyless.io/docs/oracle-tde-migration-overview)                                                                                                                                |
| Uses TDE with Akeyless and must return to a FILE wallet | [Migrate from Akeyless Back to a FILE Wallet](https://docs.akeyless.io/docs/oracle-tde-migrate-akeyless-to-file-wallet)                                                                                                     |
| Has Oracle RAC instances or Data Guard standbys         | This page or the migration guides, together with [Topologies and Variations](https://docs.akeyless.io/docs/oracle-tde-migration-topologies) and [Data Guard](https://docs.akeyless.io/docs/oracle-tde-migration-data-guard) |

The rest of this page configures TDE with Akeyless on a database that has **no TDE keystore and no encrypted data yet**.

<Callout icon="⚠️" theme="warn">
  ### **Warning:**

  Do not follow this guide on a database that already uses TDE. It sets `WALLET_ROOT` and creates a new keystore, which hides the existing master keys. Check first:

  ```sql
  SELECT con_id, wrl_type, wrl_parameter, status, wallet_type FROM v$encryption_wallet;
  SELECT COUNT(*) FROM v$encryption_keys;
  ```

  If a keystore is `OPEN` or the key count is not zero, use [Oracle TDE Keystore Migration](https://docs.akeyless.io/docs/oracle-tde-migration-overview) instead.
</Callout>

## Key Concepts

* **Tablespace keys and table keys** encrypt the data. They are the data encryption keys (DEKs). They are stored inside the database and are created by Oracle.
* **The TDE master encryption key** (MEK) wraps those keys. Each container, `CDB$ROOT` and every PDB, has its own master key. With this integration the master keys are created and kept in Akeyless.
* **The keystore** is where Oracle finds the master keys. `TDE_CONFIGURATION` names it: `HSM` for Akeyless, `FILE` for a software keystore, `HSM|FILE` for Akeyless with a software keystore that supplies the credential for auto-login.
* Encryption and decryption are transparent to applications. No application or schema change is needed.

Akeyless adds central key management, access control, and auditing for the master keys. If the master keys become unavailable, the encrypted data cannot be read, so the key items in Akeyless and the wallet files must be protected and backed up like the data itself.

The database encrypts and decrypts data itself, with keys it holds in memory, so the speed of bulk encryption does not depend on Akeyless. The database calls Akeyless to wrap or unwrap those keys with a master key: when a keystore is opened, when a master key is created or rotated, and when a new encrypted tablespace or encrypted column key is created. Oracle also checks the external keystore with a heartbeat every three seconds and closes the keystore when the check fails. The availability of the Akeyless endpoint is therefore part of the availability of the database. See [Plan for Availability](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#plan-for-availability).

## Prerequisites

| Requirement                                                                         | Reference                                                                                                                                    |
| ----------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Oracle Database 19c or later on Linux x86-64. Oracle Database 19c requires Release Update 19.5 or later. | [Requirements](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#requirements) |
| Akeyless Authentication Method, Access Role, and key folder                         | [Configure Akeyless](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#configure-akeyless)                                    |
| `libakeyless.so` installed on every database host                                   | [Install the Akeyless PKCS#11 Library](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#install-the-akeyless-pkcs11-library) |
| `pkcs11.conf` created, with `default_aes_mechanism="CBC"`                           | [Create the Library Configuration](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#create-the-library-configuration)        |
| Akeyless reachable from every database host                                         | [Verify Connectivity](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#verify-connectivity)                                  |
| A value for `<HSM_CREDENTIAL>`                                                      | [The HSM Credential](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#the-hsm-credential)                                    |

Run all SQL as `SYSDBA` in `CDB$ROOT`. On a non-CDB database, omit the `CONTAINER` clause.

## Step 1: Set the Wallet Root

1. Create the wallet directory.

   **File system**

   ```shell
   mkdir -p $ORACLE_BASE/admin/<DB_UNIQUE_NAME>/wallet/tde
   chown -R oracle:oinstall $ORACLE_BASE/admin/<DB_UNIQUE_NAME>/wallet
   chmod -R 700 $ORACLE_BASE/admin/<DB_UNIQUE_NAME>/wallet
   ```

   **ASM**, with the Grid Infrastructure environment:

   ```shell
   asmcmd mkdir +DATA/<DB_UNIQUE_NAME>/WALLET
   asmcmd mkdir +DATA/<DB_UNIQUE_NAME>/WALLET/tde
   ```

2. Set `WALLET_ROOT` to the **parent** of the `tde` directory and restart the database. `WALLET_ROOT` is a static parameter.

   ```sql
   ALTER SYSTEM SET WALLET_ROOT='<WALLET_ROOT>' SCOPE=SPFILE SID='*';
   SHUTDOWN IMMEDIATE;
   STARTUP;
   ```

   On Oracle Restart and Oracle RAC, restart with `srvctl stop database` and `srvctl start database`.

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  Do not add `ENCRYPTION_WALLET_LOCATION` to `sqlnet.ora`. The parameter is deprecated from Oracle Database 19c. `WALLET_ROOT` and `TDE_CONFIGURATION` replace it.
</Callout>

## Step 2: Set the Keystore Type

```sql
ALTER SYSTEM SET TDE_CONFIGURATION="KEYSTORE_CONFIGURATION=HSM" SCOPE=BOTH SID='*';

SELECT name, value FROM v$parameter
 WHERE name IN ('wallet_root', 'tde_configuration');
```

## Step 3: Open the Keystore and Create the Master Keys

```sql
ALTER PLUGGABLE DATABASE ALL OPEN;

ADMINISTER KEY MANAGEMENT SET KEYSTORE OPEN
  IDENTIFIED BY "<HSM_CREDENTIAL>"
  CONTAINER = ALL;

ADMINISTER KEY MANAGEMENT SET KEY
  IDENTIFIED BY "<HSM_CREDENTIAL>"
  CONTAINER = ALL;

SELECT con_id, wrl_type, status, wallet_type FROM v$encryption_wallet ORDER BY con_id;
```

**Expected:** `keystore altered.` twice, and an `HSM` row with `STATUS` `OPEN` for every container. In Akeyless, new key items appear under the folder set as `base_item_path`.

If the first statement fails with `ORA-28353`, or with an incorrect password or PIN error, the cause is between the library and Akeyless, not the credential string. See [ORA-28353: Find the Cause](https://docs.akeyless.io/docs/oracle-tde-migration-validation-troubleshooting#ora-28353-find-the-cause).

## Step 4: Configure Auto-Login

Without auto-login, the keystore must be opened manually after every startup. For auto-login, Oracle reads the HSM credential from a secret named `HSM_PASSWORD` in a software keystore under `<WALLET_ROOT>/tde`.

1. Close the Akeyless keystore and switch to the software keystore type for the next statements.

   ```sql
   ADMINISTER KEY MANAGEMENT SET KEYSTORE CLOSE
     IDENTIFIED BY "<HSM_CREDENTIAL>"
     CONTAINER = ALL;

   ALTER SYSTEM SET TDE_CONFIGURATION="KEYSTORE_CONFIGURATION=FILE" SCOPE=BOTH SID='*';
   ```

2. Create and open a software keystore. Choose a strong `<TDE_WALLET_PASSWORD>` and store it safely.

   ```sql
   ADMINISTER KEY MANAGEMENT CREATE KEYSTORE '<WALLET_ROOT>/tde'
     IDENTIFIED BY "<TDE_WALLET_PASSWORD>";

   ADMINISTER KEY MANAGEMENT SET KEYSTORE OPEN
     IDENTIFIED BY "<TDE_WALLET_PASSWORD>"
     CONTAINER = ALL;
   ```

3. Add the HSM credential as a secret, then close the keystore.

   ```sql
   ADMINISTER KEY MANAGEMENT ADD SECRET '<HSM_CREDENTIAL>'
     FOR CLIENT 'HSM_PASSWORD'
     IDENTIFIED BY "<TDE_WALLET_PASSWORD>"
     WITH BACKUP;

   ADMINISTER KEY MANAGEMENT SET KEYSTORE CLOSE
     IDENTIFIED BY "<TDE_WALLET_PASSWORD>"
     CONTAINER = ALL;
   ```

4. Create the auto-login keystore and enable both keystores.

   ```sql
   ADMINISTER KEY MANAGEMENT CREATE AUTO_LOGIN KEYSTORE
     FROM KEYSTORE '<WALLET_ROOT>/tde'
     IDENTIFIED BY "<TDE_WALLET_PASSWORD>";

   ALTER SYSTEM SET TDE_CONFIGURATION="KEYSTORE_CONFIGURATION=HSM|FILE" SCOPE=BOTH SID='*';
   ```

5. Restart the database and verify.

   ```sql
   SHUTDOWN IMMEDIATE;
   STARTUP;
   ALTER PLUGGABLE DATABASE ALL OPEN;

   SELECT con_id, wrl_type, wrl_parameter, status, wallet_type, wallet_order
     FROM v$encryption_wallet
    ORDER BY con_id, wrl_type;
   ```

| Row                    | Expected                                                                                                                          |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `HSM`, every container | `STATUS` `OPEN`, without a manual keystore open                                                                                   |
| `FILE` or `ASM`        | `WALLET_TYPE` `AUTOLOGIN`. `STATUS` is `OPEN_NO_MASTER_KEY`, because this keystore holds the credential secret and no master key. |

`V$ENCRYPTION_WALLET` returns rows for each container. `CON_ID` 1 is `CDB$ROOT`, and higher values are PDBs. For the meaning of each status, see [Wallet Status Values](https://docs.akeyless.io/docs/oracle-tde-migration-validation-troubleshooting#wallet-status-values).

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  **Oracle RAC:** all instances must share one wallet location, on ASM or Oracle ACFS. Install the library and `pkcs11.conf` on every node, run the statements of this guide once on one instance, and use `CREATE AUTO_LOGIN KEYSTORE`, not `CREATE LOCAL AUTO_LOGIN KEYSTORE`. See [Oracle RAC](https://docs.akeyless.io/docs/oracle-tde-migration-topologies#oracle-rac).

  **Data Guard:** install the library and `pkcs11.conf` on every standby host, copy `ewallet.p12` and `cwallet.sso` to each standby, and set the same `WALLET_ROOT` layout and `TDE_CONFIGURATION` there. See [Data Guard](https://docs.akeyless.io/docs/oracle-tde-migration-data-guard).
</Callout>

## Step 5: Encrypt Data

Oracle recommends tablespace encryption. Column encryption is available for individual columns.

### Tablespace Encryption

Run in a PDB, as a user with the required privileges.

```sql
CREATE TABLESPACE encrypted_ts
  DATAFILE '<PATH_TO_DATAFILE>/encrypted_ts01.dbf' SIZE 150M
  AUTOEXTEND ON NEXT 64M
  ENCRYPTION USING 'AES256'
  DEFAULT STORAGE (ENCRYPT);

CREATE TABLE customers (
  id            NUMBER,
  name          VARCHAR2(200),
  credit_limit  NUMBER
) TABLESPACE encrypted_ts;

INSERT INTO customers VALUES (1, 'Bob', 10000);
COMMIT;

SELECT * FROM customers;
```

Verify:

```sql
SELECT tablespace_name, encrypted FROM dba_tablespaces;
SELECT * FROM v$encrypted_tablespaces;
```

```text
TABLESPACE_NAME             ENC
--------------------------- ---
SYSTEM                      NO
SYSAUX                      NO
ENCRYPTED_TS                YES
```

With Oracle Managed Files or ASM, omit the data file path or use the disk group name. The `COMPATIBLE` parameter must be `11.2.0.0` or higher, which is always the case on Oracle Database 19c.

### Column Encryption

```sql
CREATE TABLE employees (
  id      NUMBER,
  name    VARCHAR2(200),
  salary  NUMBER(8) ENCRYPT
);

INSERT INTO employees VALUES (1, 'Bob', 10000);
COMMIT;

SELECT * FROM employees;
```

Verify:

```sql
SELECT owner, table_name, column_name, encryption_alg, salt, integrity_alg
  FROM dba_encrypted_columns;
```

```text
OWNER  TABLE_NAME COLUMN_NAME ENCRYPTION_ALG SALT INTEGRITY_ALG
------ ---------- ----------- -------------- ---- -------------
HR     EMPLOYEES  SALARY      AES 192 bits   YES  SHA-1
```

On Oracle Database 23ai and later, the default column encryption algorithm is AES256, and `ENCRYPTION_ALG` shows `AES 256 bits`.

To prove decryption after any change to the keystore, use the [Decrypt Check](https://docs.akeyless.io/docs/oracle-tde-migration-validation-troubleshooting#decrypt-check).

## Key Lifecycle in Akeyless

| Stage                  | How it works with Oracle TDE                                                                                                                                                                                                                                                                                                                                                                                        |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Generation             | Oracle asks Akeyless to create each master key through the PKCS#11 library. The key item is created under `base_item_path`, as a DFC key by default or as a [Classic Key](https://docs.akeyless.io/docs/classic-keys).                                                                                                                                                                                              |
| Storage                | The key material stays in Akeyless. The database host receives only the result of each wrap or unwrap operation. No master key is written to the Oracle wallet.                                                                                                                                                                                                                                                     |
| Use                    | Controlled by the Access Role of the Authentication Method in `pkcs11.conf`. See [Role-Based Access Control](https://docs.akeyless.io/docs/rbac).                                                                                                                                                                                                                                                                   |
| Rotation               | Started from Oracle with `SET KEY`. Each rotation creates a new key item in Akeyless. Earlier items stay in place, because earlier backups and archived redo still need them.                                                                                                                                                                                                                                       |
| Audit                  | Key creation and key use are recorded in the [Audit Logs](https://docs.akeyless.io/docs/audit-logs) with the Access ID of the database host. Use [Log Forwarding](https://docs.akeyless.io/docs/gateway-log-forwarding) to send them to your SIEM.                                                                                                                                                                  |
| Import and export      | Not used. TDE master keys are created by Oracle in Akeyless and are never exported to the database host. To move a database off Akeyless, use the [reverse migration](https://docs.akeyless.io/docs/oracle-tde-migrate-akeyless-to-file-wallet).                                                                                                                                                                    |
| Disabling and deletion | A key item can be `Enabled`, `Disabled`, or `Pending Deletion`. See [Encryption Keys](https://docs.akeyless.io/docs/encryption-keys). Disable or delete a TDE key item only when the database has been decommissioned, or reverse-migrated, **and** every backup, archived redo log, and export that depends on it has expired. Deletion cannot be undone, and data protected by a deleted key cannot be recovered. |

For the validation status of the Akeyless cryptographic modules, see [FIPS Certifications](https://docs.akeyless.io/docs/fips). To run the Gateway in FIPS mode, see [FIPS Mode](https://docs.akeyless.io/docs/fips-mode).

## Operations

| Topic                    | What to do                                                                                                                                                                                                                                                                                                                                                                          |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| New PDB                  | Open it, switch to it, and run `ADMINISTER KEY MANAGEMENT SET KEY FORCE KEYSTORE IDENTIFIED BY "<HSM_CREDENTIAL>";`. `ORA-28361` in a PDB means it has no master key yet.                                                                                                                                                                                                           |
| Dropping a PDB | No keystore action is needed. The key item of the PDB stays in Akeyless and stays `Enabled`. Keep it while backups of the PDB exist. |
| Key rotation             | `ADMINISTER KEY MANAGEMENT SET KEY FORCE KEYSTORE IDENTIFIED BY "<HSM_CREDENTIAL>" CONTAINER = ALL;` creates new master keys in Akeyless. Earlier keys remain and must not be deleted. See [Oracle: Managing the Keystore and the Master Encryption Key](https://docs.oracle.com/en/database/oracle/oracle-database/19/asoag/managing-keystore-and-tde-master-encryption-key.html). |
| Wallet backup            | Back up `ewallet.p12` and `cwallet.sso` from `<WALLET_ROOT>/tde`. RMAN does not include them.                                                                                                                                                                                                                                                                                       |
| Restoring an RMAN backup | The database being restored needs the wallet files, the library, `pkcs11.conf`, and access to the same key items in Akeyless that were active when the backup was taken.                                                                                                                                                                                                            |
| Moving to a FILE wallet  | See [Migrate from Akeyless Back to a FILE Wallet](https://docs.akeyless.io/docs/oracle-tde-migrate-akeyless-to-file-wallet).                                                                                                                                                                                                                                                        |
| Troubleshooting          | See [Validation and Troubleshooting](https://docs.akeyless.io/docs/oracle-tde-migration-validation-troubleshooting).                                                                                                                                                                                                                                                                |

## Final Checklist

- [ ] `wallet_root` is set and `tde_configuration` is `KEYSTORE_CONFIGURATION=HSM|FILE`.
- [ ] After a restart, the `HSM` row is `OPEN` for every container without manual action.
- [ ] Key items exist in Akeyless under `base_item_path`.
- [ ] An encrypted tablespace or column can be created and read in every PDB.
- [ ] `ewallet.p12` and `cwallet.sso` are backed up and stored off the host.
- [ ] `pkcs11.conf` is readable by the Oracle software owner only.