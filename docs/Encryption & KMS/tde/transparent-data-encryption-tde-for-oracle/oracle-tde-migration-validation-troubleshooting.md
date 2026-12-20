---
title: Validation and Troubleshooting
excerpt: >-
  Validation queries with expected output for every stage of an Oracle TDE
  migration with Akeyless, a decrypt check for every PDB, and the most common
  errors with their resolution.
deprecated: false
hidden: false
metadata:
  robots: index
---
Use this page with the [forward migration](https://docs.akeyless.io/docs/oracle-tde-migrate-file-wallet-to-akeyless), the [reverse migration](https://docs.akeyless.io/docs/oracle-tde-migrate-akeyless-to-file-wallet), and the [Data Guard](https://docs.akeyless.io/docs/oracle-tde-migration-data-guard) procedure. All queries on this page are read-only and can be run at any time, on a primary or on a standby.

## Status Queries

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

SELECT name, db_unique_name, database_role, open_mode FROM v$database;

SELECT name, value FROM v$parameter
 WHERE name IN ('wallet_root', 'tde_configuration');

SELECT con_id, name, open_mode FROM v$containers ORDER BY con_id;

SELECT con_id, wrl_type, wrl_parameter, status, wallet_type, wallet_order, keystore_mode
  FROM v$encryption_wallet
 ORDER BY con_id, wrl_type;

SELECT con_id, key_id, keystore_type, creation_time, activating_pdbname
  FROM v$encryption_keys
 ORDER BY con_id, creation_time;

SELECT client, keystore_type, con_id FROM v$client_secrets;
```

On Oracle RAC, query `GV$ENCRYPTION_WALLET` and add `INST_ID` to see every instance.

> ℹ️ **Note:**
>
> `V$ENCRYPTION_KEYS` and `V$CLIENT_SECRETS` can return no rows while `tde_configuration` is `HSM|FILE` and the Akeyless keystore is open. This is not an error. In that state, validate with `V$ENCRYPTION_WALLET`, the [Decrypt Check](#decrypt-check), and the [Akeyless Checks](#akeyless-checks).

## Expected Output by State

`WRL_TYPE` is `FILE` for a wallet on a file system and `ASM` for a wallet on ASM. The table uses `FILE` for both.

| State                                       | `tde_configuration` | `FILE` row                       | `HSM` row                                 |
| ------------------------------------------- | ------------------- | -------------------------------- | ----------------------------------------- |
| FILE wallet, before any change              | `FILE`              | `OPEN`, `AUTOLOGIN`, `SINGLE`    | None                                      |
| `HSM\|FILE` set, before `MIGRATE` | `HSM\|FILE` | `OPEN` | `CLOSED` or `OPEN_NO_MASTER_KEY`. Oracle has not called the library yet. |
| After `MIGRATE`, before the restart         | `HSM\|FILE`         | `OPEN`, `SECONDARY`              | `OPEN`, `PRIMARY`                         |
| Forward migration complete, database open   | `HSM\|FILE`         | `OPEN`, `AUTOLOGIN`, `SECONDARY` | `OPEN`, `PRIMARY`                         |
| Forward migration complete, standby mounted | `HSM\|FILE`         | `OPEN`, `AUTOLOGIN`              | `OPEN_UNKNOWN_MASTER_KEY_STATUS`          |
| `FILE\|HSM` set, during a reverse migration | `FILE\|HSM`         | `OPEN`, `PRIMARY`                | `OPEN`, `SECONDARY`                       |
| Reverse migration complete                  | `FILE`              | `OPEN`, `AUTOLOGIN`              | None, or `CLOSED`, `UNKNOWN`, `SECONDARY` |

In every state:

* `wallet_root` has the value it had before the migration.
* `KEYSTORE_MODE` is `NONE` for `CDB$ROOT` (`CON_ID` 1) and `UNITED` or `ISOLATED` for PDBs.
* Every PDB except `PDB$SEED` is `READ WRITE` on an open primary.

### Wallet Status Values

| `STATUS`                         | Meaning                                                                                                                                                                         |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `OPEN`                           | The keystore is open and a master key is available.                                                                                                                             |
| `OPEN_NO_MASTER_KEY`             | The keystore is open and holds no master key for this container. Normal for the `HSM` row before `MIGRATE`. After a migration, it identifies a container that was not migrated. |
| `OPEN_UNKNOWN_MASTER_KEY_STATUS` | The keystore is open, and Oracle cannot verify the master key because the database is mounted. Normal on a mounted standby.                                                     |
| `CLOSED` | The keystore is not open. Normal for the `HSM` row before `MIGRATE` and for leftover `HSM` rows after a reverse migration. For the active keystore, it means auto-login did not work, or the keystore heartbeat failed. |
| `NOT_AVAILABLE`                  | No keystore is configured or found for this container.                                                                                                                          |

## Decrypt Check

An open keystore does not prove that every tablespace key can be unwrapped. Reading encrypted data does. The following block reads up to 1000 rows from one table in each encrypted tablespace of a PDB. It changes nothing.

Run it in every PDB, before the migration and after each restart. `SET SERVEROUTPUT ON` must be run again after each `ALTER SESSION SET CONTAINER`. Without it the block prints nothing in the next PDB.

```sql
ALTER SESSION SET CONTAINER = <PDB_NAME>;
SET SERVEROUTPUT ON SIZE UNLIMITED

DECLARE
  v_n        NUMBER;
  v_ts       NUMBER := 0;
  v_checked  NUMBER := 0;
  v_fail     NUMBER := 0;
  v_found    BOOLEAN;
BEGIN
  FOR ts IN (SELECT tablespace_name FROM dba_tablespaces
              WHERE encrypted = 'YES' ORDER BY tablespace_name) LOOP
    v_ts := v_ts + 1;
    v_found := FALSE;
    FOR seg IN (SELECT owner, segment_name
                  FROM dba_segments
                 WHERE tablespace_name = ts.tablespace_name
                   AND segment_type IN ('TABLE', 'TABLE PARTITION', 'TABLE SUBPARTITION')
                   AND segment_name NOT LIKE 'BIN$%'
                   AND ROWNUM = 1) LOOP
      v_found := TRUE;
      v_checked := v_checked + 1;
      BEGIN
        EXECUTE IMMEDIATE
          'SELECT COUNT(*) FROM (SELECT /*+ FULL(x) */ 1 FROM "' || seg.owner || '"."' ||
          seg.segment_name || '" x WHERE ROWNUM <= 1000)' INTO v_n;
        DBMS_OUTPUT.PUT_LINE('OK    ' || ts.tablespace_name || '  ' || seg.owner || '.' ||
                             seg.segment_name || '  rows read: ' || v_n);
      EXCEPTION
        WHEN OTHERS THEN
          v_fail := v_fail + 1;
          DBMS_OUTPUT.PUT_LINE('FAIL  ' || ts.tablespace_name || '  ' || seg.owner || '.' ||
                               seg.segment_name || '  ' || SQLERRM);
      END;
    END LOOP;
    IF NOT v_found THEN
      DBMS_OUTPUT.PUT_LINE('SKIP  ' || ts.tablespace_name || '  (no table segment to read)');
    END IF;
  END LOOP;

  IF v_fail > 0 THEN
    DBMS_OUTPUT.PUT_LINE('RESULT: FAIL - ' || v_fail || ' of ' || v_checked || ' encrypted tablespace reads failed');
  ELSIF v_ts = 0 THEN
    DBMS_OUTPUT.PUT_LINE('RESULT: PASS - no encrypted tablespaces');
  ELSE
    DBMS_OUTPUT.PUT_LINE('RESULT: PASS - ' || v_checked || ' of ' || v_ts || ' encrypted tablespaces read');
  END IF;
END;
/

ALTER SESSION SET CONTAINER = CDB$ROOT;
```

**Expected:** one `OK` line per encrypted tablespace and `RESULT: PASS`.

```text
OK    USERS_ENC  APP.ORDERS  rows read: 1000
OK    HR_ENC     HR.EMPLOYEES  rows read: 107
RESULT: PASS - 2 of 2 encrypted tablespaces read
```

A `FAIL` line with `ORA-28365` or `ORA-28374` means the database cannot reach the master key for that tablespace. Stop and go to [Fallback and Rollback](https://docs.akeyless.io/docs/oracle-tde-migration-rollback).

Also read the reference table created in [Create Reference Data](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#create-reference-data), and compare the rows with the output saved before the migration.

To inspect which objects are encrypted:

```sql
SELECT tablespace_name, encrypted FROM dba_tablespaces ORDER BY tablespace_name;
SELECT owner, table_name, column_name, encryption_alg FROM dba_encrypted_columns;
SELECT ts#, encryptionalg, encryptedts, status FROM v$encrypted_tablespaces;
```

## Akeyless Checks

After a forward migration, the folder set as `base_item_path` contains one key item for every master key Oracle created. The item names are generated by the library. Each item carries tags that hold the Oracle key label and identifier, which is how the library finds a key again.

| Check                                                  | Expected                                                                                                                                                                                    |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Items under `base_item_path`                           | At least one key per container, created at the time of `MIGRATE`                                                                                                                            |
| Key type                                               | AES, in the mode set by `default_aes_mechanism` (`CBC`), DFC or Classic according to `use_classic_keys`                                                                                     |
| Access Role                                            | `create`, `read`, and `list` on the folder for the Authentication Method in `pkcs11.conf`                                                                                                   |
| [Audit Logs](https://docs.akeyless.io/docs/audit-logs) | Key creation at the time of `MIGRATE`, and key use at each keystore open, recorded with the Access ID from `pkcs11.conf`. Activity on these keys by any other identity needs investigation. |
| After key rotation or a new PDB                        | Additional items. Earlier items remain and must stay.                                                                                                                                       |
| After a PDB is dropped | The key item of that PDB remains and stays `Enabled`. Keep it while backups of the PDB exist. |
| After a reverse migration | All items remain. The database no longer needs them to open its current data. Do not delete them while backups from the Akeyless period exist. |

## PKCS#11 Log

The library writes to the file set as `log_path` in `pkcs11.conf`, `/logs/pkcs11.log` in the examples. Each database host has its own log. The file is created the first time Oracle calls the library, which in a forward migration is the `MIGRATE` statement. When `pkcs11.conf` is missing or not read, the library has no `log_path` and writes no log file at all.

```shell
tail -n 100 /logs/pkcs11.log
grep -E 'GO_Login|Error|error|failed' /logs/pkcs11.log | tail -n 40
```

| Log content                                            | Meaning                                                                                                                                                                     |
| ------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GO_Login Done`                                        | The library authenticated to Akeyless. Expected after each keystore open and after each startup.                                                                            |
| `GO_Login: Error: auth failed: ...`                    | Authentication to Akeyless failed. The text after `auth failed` is the reason returned by Akeyless or by the network layer.                                                 |
| `GO_Login: missing access id` or `missing access type` | The `[auth]` section of `pkcs11.conf` is incomplete, or the file was not read.                                                                                              |
| `config file not found`                                | `pkcs11.conf` is not in `/var/akeyless/conf/`, or not in the directory set by `AKEYLESS_PKCS11_CONFIG_PATH` for the database instance. The library continues with defaults. |
| `user has no access to path`                           | The Access Role does not allow creating keys under `base_item_path`.                                                                                                        |
| `listItems failed` or `gateway error`                  | A request to Akeyless failed. Check the network path and the Gateway.                                                                                                       |
| `no such host`, `connection refused`, `i/o timeout`    | Name resolution or network problem between this host and `akeyless_url`.                                                                                                    |
| `x509: certificate signed by unknown authority`        | The certificate of the Gateway is not trusted by this host. Add the issuing CA to the operating system trust store.                                                         |
| `unimplemented function GO_CreateObject` | Oracle called a PKCS#11 function that the library does not provide. On a supported Oracle release this line is harmless and the statement succeeds. On Oracle Database 19c below Release Update 19.5 it comes with `ORA-46623`. |
| Successful logins and no error, while Oracle reports `ORA-28353` or `CKR_FUNCTION_FAILED` | The library reached Akeyless and did not find the key. The usual cause is a `base_item_path` that differs from the one used when the keys were created. |

While the keystore is open, the log shows `GO_EncryptInit` and `GO_Encrypt` entries every few seconds. They come from the Oracle keystore heartbeat and are normal. They are also the reason the log must be rotated. A gap in that activity, followed by errors, marks the moment the database lost its connection to Akeyless.

Oracle writes its own view of the same events to the database trace directory, not to the alert log. A heartbeat failure appears in the trace file of the `GEN0` background process. A trace line with `ORA-28407` and PKCS#11 error code 84 (`CKR_FUNCTION_NOT_SUPPORTED`) on each keystore open is harmless.

For more detail, set `log_level="debug"` in `pkcs11.conf`. The setting is read when the library is loaded. Set it back to `info` afterwards.

## Completion Checklists

### Forward Migration

- [ ] The `HSM_PASSWORD` secret was stored and the auto-login keystore was recreated **before** `MIGRATE`.
- [ ] `tde_configuration` is `KEYSTORE_CONFIGURATION=HSM|FILE` on every member, and `wallet_root` is unchanged.
- [ ] After a restart, the `HSM` row of every container is `OPEN` on the primary, without a manual keystore open.
- [ ] The reference data is unchanged and the decrypt check returns `PASS` in every PDB.
- [ ] Akeyless shows the key items under `base_item_path`.
- [ ] `/logs/pkcs11.log` on every host shows successful logins and no authentication or load errors.
- [ ] Oracle RAC: every instance reports the same wallet status in `GV$ENCRYPTION_WALLET`.
- [ ] Data Guard: every standby has the new wallet pair, `HSM|FILE`, `MRP0` running, and no gap. The broker reports `SUCCESS`.
- [ ] The post-migration wallet copy and a new RMAN backup exist and are stored off the host.

### Reverse Migration

- [ ] The verification query of step 6 returned no rows before `FILE` was set.
- [ ] `tde_configuration` is `KEYSTORE_CONFIGURATION=FILE` on every member.
- [ ] After a restart, the `FILE` or `ASM` row of every container is `OPEN` with `WALLET_TYPE` `AUTOLOGIN`.
- [ ] The decrypt check returns `PASS` in every PDB, including PDBs created while the database used Akeyless.
- [ ] Data Guard: every standby received the new wallet pair, applied the redo of the reverse migration on `HSM|FILE`, was then set to `FILE`, and is applying redo.
- [ ] The post-reverse wallet copy and a new RMAN backup exist. Earlier wallet sets are marked as superseded.
- [ ] The key items in Akeyless are still in place.

## ORA-28353: Find the Cause

`ORA-28353: failed to open wallet` is the error Oracle returns for almost every problem between the database and the Akeyless keystore, including authentication failures that the library reports as `CKR_PIN_INCORRECT`. The credential string in the SQL statement is never the cause. Use `/logs/pkcs11.log` on the database host to tell the causes apart.

| `/logs/pkcs11.log` | Cause | Action |
|---|---|---|
| The file does not exist, or nothing was written at the time of the statement | `pkcs11.conf` was not found or not read, so the library has no `log_path`. Or Oracle did not load the library at all. | Check that `pkcs11.conf` is in `/var/akeyless/conf/`, or in the directory set by `AKEYLESS_PKCS11_CONFIG_PATH` for the database instance, and that the Oracle software owner can read it. Check the alert log for `ORA-28376`, run `ldd` on the library, and check its location, ownership, and modes. |
| `GO_Login: Error: auth failed: ...` | Akeyless rejected the credentials in `pkcs11.conf`. The library reports this to Oracle as `CKR_PIN_INCORRECT`. | Check `access_type`, `access_id`, and `access_key`, the Authentication Method, and its Access Role. |
| `GO_Login: missing access id` or `missing access type` | The `[auth]` section is incomplete. | Complete `pkcs11.conf`. |
| `no such host`, `connection refused`, `i/o timeout`, or an `x509` error | The host cannot reach `akeyless_url`, or does not trust its certificate. | Repeat [Verify Connectivity](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#verify-connectivity). |
| `gateway error` or `listItems failed` | The Gateway answered with an error. | Check the Gateway and its connection to Akeyless. |
| `user has no access to path` | The Access Role does not cover `base_item_path`. | Grant `create`, `read`, and `list` on `<base_item_path>/*`. |
| Successful logins and no error | The library found no key under `base_item_path`. Oracle may also report `CKR_FUNCTION_FAILED`. | Compare `base_item_path` with the folder that holds the key items in Akeyless. Confirm that the key items exist and are `Enabled`. |

After you correct the cause, run the statement again. If the database is already migrated and the keystore is closed, restart the database.

## Troubleshooting

| Symptom                                                                                                                                | Likely cause                                                                                                                                                                                                     | Action                                                                                                                                                                                                                                                                                                         |
| -------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ORA-28353: failed to open wallet`, or Oracle reports an incorrect HSM password or PIN | The library could not authenticate to Akeyless, could not reach it, or could not find the key. | See [ORA-28353: Find the Cause](#ora-28353-find-the-cause). |
| `ORA-28407` with `CKR_FUNCTION_FAILED` | A request to Akeyless failed, or a key was not found under `base_item_path`. A wrong `base_item_path` leaves no error in the log. | Check the log. Confirm the Gateway, the Access Role, and that `base_item_path` has not changed. |
| `ORA-28376` in the alert log, or no `HSM` row in `V$ENCRYPTION_WALLET` | Oracle did not find a PKCS#11 library. The session does not receive this error. It appears only in the alert log. | Check that `libakeyless.so` is under `/opt/oracle/extapi/64/hsm/akeyless/<version>/` and readable by the Oracle software owner. See [Install the Akeyless PKCS#11 Library](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#install-the-akeyless-pkcs11-library). |
| `ORA-46627` on `ADD SECRET` | The statement was run after `MIGRATE`. | Do not repeat it. See [Stage F3](https://docs.akeyless.io/docs/oracle-tde-migration-rollback#stage-f3-migrate-succeeded-a-later-step-failed). |
| `ORA-46623` on `MIGRATE` | Oracle Database 19c below Release Update 19.5. | Apply a current Release Update. See [Requirements](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#requirements). |
| The `HSM` row is `OPEN` in `CDB$ROOT` and `CLOSED` in every PDB, and data in the PDBs returns `ORA-28365` | Oracle Database 19c below Release Update 19.5 (Oracle bug 29530515, fixed in 19.4, and bug 29869404, fixed in 19.5). | Apply a current Release Update. |
| `ORA-46706` on `SWITCHOVER TO LIBRARY`                                                                                                 | The database loaded the library from the standard location under `extapi/64/hsm`. Online switchover is available only when the library was loaded through `PKCS11_LIBRARY_LOCATION`. This is not a load failure. | Upgrade the library with a restart, or move to the optional location first. See [Upgrade the Library](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#upgrade-the-library).                                                                                                                   |
| `ORA-02097` or `ORA-32017` when setting `PKCS11_LIBRARY_LOCATION`, or `ORA-46702`, `ORA-46707`, or `ORA-32017` on `SWITCHOVER TO LIBRARY` | The library path fails Oracle's validation. The database trace file names the failing check, for example `library location [/opt/oracle] is not owned by root`. | The path must start with `/opt/oracle/extapi/64/pkcs11/`. Every directory in it, including `/opt` and `/opt/oracle`, must be owned by root and not writable by group or others, and no component may be a symbolic link. When `/opt/oracle` is the Oracle base directory, this option is not available. Use the standard location under `extapi/64/hsm`, which does not need this parameter. |
| `ORA-28416`                                                                                                                            | `TDE_CONFIGURATION` does not match the statement.                                                                                                                                                                | Set `HSM\|FILE` before `MIGRATE`, and `FILE\|HSM` before `REVERSE MIGRATE`.                                                                                                                                                                                                                                    |
| `ORA-28414` or `ORA-28415` on a key operation | The active master key is in the other keystore than the one `TDE_CONFIGURATION` names first. `ORA-28415` is also the result of `SET KEY` in a PDB that `MIGRATE` skipped. | Correct `TDE_CONFIGURATION` to match where the keys are. Do not set a new key to work around it. For a skipped PDB, open it and run `MIGRATE` again from `CDB$ROOT`. |
| `ORA-46630` on `CREATE AUTO_LOGIN KEYSTORE`                                                                                            | A `cwallet.sso` already exists in the directory.                                                                                                                                                                 | Copy it aside, remove it, and run the statement again.                                                                                                                                                                                                                                                         |
| `ORA-28354` when opening the keystore | A keystore is already open. With `HSM\|FILE`, an open FILE keystore is enough to raise it, even when the `HSM` rows are `CLOSED`. | Check `V$ENCRYPTION_WALLET`. Continue only if the `HSM` rows are `OPEN`. If they are `CLOSED`, restart the database. |
| `ORA-28365: wallet is not open` when reading data | The active keystore is closed: auto-login does not hold the HSM credential, or the keystore heartbeat failed. | Check `V$ENCRYPTION_WALLET`. After a restart, see [Stage F3](https://docs.akeyless.io/docs/oracle-tde-migration-rollback#stage-f3-migrate-succeeded-a-later-step-failed). On a running database, see [Stage F5](https://docs.akeyless.io/docs/oracle-tde-migration-rollback#stage-f5-akeyless-is-unavailable-after-a-completed-migration). |
| `ORA-28374: typed master key not found in wallet` when reading data or during `RECOVER` | No open keystore holds the master key for this data: a wallet of the wrong generation, a PDB that was not migrated, or `TDE_CONFIGURATION` names `FILE` first while the key is in Akeyless. | Do not restore older wallets. Identify the stage in [Fallback and Rollback](https://docs.akeyless.io/docs/oracle-tde-migration-rollback). For a restore after a reverse migration, see [Restore a Backup from the Akeyless Period](https://docs.akeyless.io/docs/oracle-tde-migrate-akeyless-to-file-wallet#restore-a-backup-from-the-akeyless-period). |
| `ORA-28374` on a standby, `MRP0` stops | The standby cannot reach a key needed for the redo it applies. Forward migration: the standby is still on `FILE`, or has not received the wallet pair of the primary. Reverse migration: the standby has only the old wallet (alert log: `kzekmreload_auto: Rekey apply on standby`), or it was set to `FILE` before it applied the redo. | Give it the current wallet pair of the primary, set `HSM\|FILE`, restart it, and start redo apply. See [Data Guard](https://docs.akeyless.io/docs/oracle-tde-migration-data-guard). If redo apply still fails, refresh the standby from the primary. |
| `ORA-28361: master key not yet set` in a PDB                                                                                           | The PDB has no master key, for example a PDB created after the migration.                                                                                                                                        | Open the PDB and run `SET KEY` in it.                                                                                                                                                                                                                                                                          |
| A key operation with `CONTAINER = ALL` returns `keystore altered.`, and a PDB shows `OPEN_NO_MASTER_KEY` or has no new key | The PDB was not open. Oracle skips a closed PDB without an error. Some releases report `ORA-46665` instead. | After `MIGRATE`: open the PDB and run `MIGRATE` again from `CDB$ROOT`. Do not run `SET KEY` or `MIGRATE` inside the PDB (`ORA-28415`, `ORA-65040`). See [Step 7](https://docs.akeyless.io/docs/oracle-tde-migrate-file-wallet-to-akeyless#step-7-migrate-the-master-keys). Before `FILE` is set in a reverse migration, run the verification query of [Step 6](https://docs.akeyless.io/docs/oracle-tde-migrate-akeyless-to-file-wallet#step-6-reverse-migrate-and-verify-every-container). |
| The keystore closes while the database is running: `ORA-28365` on encrypted data, heartbeat errors in the `GEN0` trace file | The keystore heartbeat failed. Oracle checks the external keystore every three seconds and closes it when the check fails. The usual cause is a network interruption, an unavailable Gateway, or a Gateway that lost its connection to Akeyless. The alert log does not show it. | Restore the connection. The keystore normally reopens by itself within seconds. If an `HSM` row stays `CLOSED` for more than a minute, restart the database. See [Stage F5](https://docs.akeyless.io/docs/oracle-tde-migration-rollback#stage-f5-akeyless-is-unavailable-after-a-completed-migration) and [Plan for Availability](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#plan-for-availability). |
| After a restart every row in `V$ENCRYPTION_WALLET` is `CLOSED`, including the `FILE` or `ASM` rows, and a manual keystore open succeeds | The auto-login keystore does not hold the HSM credential: the `HSM_PASSWORD` secret was added after `MIGRATE`, or `cwallet.sso` was not recreated after the secret was added. | Open the keystore manually: `ADMINISTER KEY MANAGEMENT SET KEYSTORE OPEN IDENTIFIED BY "<HSM_CREDENTIAL>" CONTAINER = ALL;` See [Stage F3](https://docs.akeyless.io/docs/oracle-tde-migration-rollback#stage-f3-migrate-succeeded-a-later-step-failed). If the manual open fails with `ORA-28353`, see [ORA-28353: Find the Cause](#ora-28353-find-the-cause). |
| The `HSM` row is `OPEN` on one Oracle RAC instance and not on another                                                                  | The library, `pkcs11.conf`, or the network path differs on that node.                                                                                                                                            | Compare the files and test connectivity on that node.                                                                                                                                                                                                                                                          |
| Key items appear under `/pkcs11` in Akeyless | `pkcs11.conf` was not read, so the library used its default `base_item_path`. | Check the location and permissions of `pkcs11.conf`. In this case the library also writes no log file. |
| Data Pump exports fail while Akeyless is unreachable, including exports of data that is not encrypted | The keystore is closed. | Restore access to Akeyless. RMAN backups keep working in the meantime. |
| A standby shows `OPEN_UNKNOWN_MASTER_KEY_STATUS`                                                                                       | Normal on a mounted database.                                                                                                                                                                                    | None.                                                                                                                                                                                                                                                                                                          |
| `HSM` rows show `CLOSED` and `SECONDARY` after a reverse migration                                                                     | Leftover of the earlier configuration.                                                                                                                                                                           | None.                                                                                                                                                                                                                                                                                                          |

For errors that are not specific to the migration, see the Oracle documentation on [V$ENCRYPTION_WALLET](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-ENCRYPTION_WALLET.html) and the Oracle Database error help for the reported code.