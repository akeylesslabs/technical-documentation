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

## Expected Output by State

`WRL_TYPE` is `FILE` for a wallet on a file system and `ASM` for a wallet on ASM. The table uses `FILE` for both.

| State                                       | `tde_configuration` | `FILE` row                       | `HSM` row                                 |
| ------------------------------------------- | ------------------- | -------------------------------- | ----------------------------------------- |
| FILE wallet, before any change              | `FILE`              | `OPEN`, `AUTOLOGIN`, `SINGLE`    | None                                      |
| `HSM\|FILE` set, before `MIGRATE`           | `HSM\|FILE`         | `OPEN`                           | `CLOSED` or `OPEN_NO_MASTER_KEY`          |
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
| `CLOSED`                         | The keystore is not open. Normal for leftover `HSM` rows after a reverse migration. For the active keystore, it means auto-login did not work.                                  |
| `NOT_AVAILABLE`                  | No keystore is configured or found for this container.                                                                                                                          |

## Decrypt Check

An open keystore does not prove that every tablespace key can be unwrapped. Reading encrypted data does. The following block reads up to 1000 rows from one table in each encrypted tablespace of a PDB. It changes nothing.

Run it in every PDB, before the migration and after each restart.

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
| After a reverse migration                              | All items remain. They are not used at startup and must not be deleted while backups from the Akeyless period exist.                                                                        |

## PKCS#11 Log

The library writes to the file set as `log_path` in `pkcs11.conf`, `/logs/pkcs11.log` in the examples. Each database host has its own log.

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

While the keystore is open, the log shows `GO_EncryptInit` and `GO_Encrypt` entries every few seconds. They come from the Oracle keystore heartbeat and are normal. They are also the reason the log must be rotated. A gap in that activity, followed by errors, marks the moment the database lost its connection to Akeyless.

For more detail, set `log_level="debug"` in `pkcs11.conf`. The setting is read when the library is loaded. Set it back to `info` afterwards.

## Completion Checklists

### Forward Migration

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
- [ ] Data Guard: every standby applied the redo of the reverse migration before it was changed, has the new wallet pair, and is applying redo.
- [ ] The post-reverse wallet copy and a new RMAN backup exist. Earlier wallet sets are marked as superseded.
- [ ] The key items in Akeyless are still in place.

## Troubleshooting

| Symptom                                                                                                                                | Likely cause                                                                                                                                                                                                     | Action                                                                                                                                                                                                                                                                                                         |
| -------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Oracle reports an incorrect HSM password or PIN, or `ORA-28407` with `CKR_PIN_INCORRECT`                                               | The library could not authenticate to Akeyless. It reports every authentication failure this way.                                                                                                                | Check the log for `auth failed`, then `pkcs11.conf`, the Authentication Method, and connectivity. The credential string in the SQL statement is not the cause.                                                                                                                                                 |
| `ORA-28407` with `CKR_FUNCTION_FAILED`                                                                                                 | A request to Akeyless failed, or a key was not found under `base_item_path`.                                                                                                                                     | Check the log. Confirm the Gateway, the Access Role, and that `base_item_path` has not changed.                                                                                                                                                                                                                |
| `ORA-28353: failed to open wallet`                                                                                                     | The library cannot be loaded, `pkcs11.conf` is missing or unreadable, or Akeyless is unreachable.                                                                                                                | Run `ldd` on the library, check file ownership and modes, and read the log and the database alert log.                                                                                                                                                                                                         |
| `ORA-28376`, or no `HSM` row in `V$ENCRYPTION_WALLET`                                                                                  | Oracle did not find a PKCS#11 library.                                                                                                                                                                           | Check that `libakeyless.so` is under `/opt/oracle/extapi/64/hsm/akeyless/<version>/` and readable by the Oracle software owner. See [Install the Akeyless PKCS#11 Library](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#install-the-akeyless-pkcs11-library).                              |
| `ORA-46706` on `SWITCHOVER TO LIBRARY`                                                                                                 | The database loaded the library from the standard location under `extapi/64/hsm`. Online switchover is available only when the library was loaded through `PKCS11_LIBRARY_LOCATION`. This is not a load failure. | Upgrade the library with a restart, or move to the optional location first. See [Upgrade the Library](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#upgrade-the-library).                                                                                                                   |
| `ORA-02097` when setting `PKCS11_LIBRARY_LOCATION`, or `ORA-46702` or `ORA-46707` on `SWITCHOVER TO LIBRARY`                           | The library path fails Oracle's validation.                                                                                                                                                                      | The path must start with `/opt/oracle/extapi/64/pkcs11/`, every directory must be owned by root and not writable by group or others, and no component may be a symbolic link. The database trace file names the failing check. With the standard location under `extapi/64/hsm`, this parameter is not needed. |
| `ORA-28416`                                                                                                                            | `TDE_CONFIGURATION` does not match the statement.                                                                                                                                                                | Set `HSM\|FILE` before `MIGRATE`, and `FILE\|HSM` before `REVERSE MIGRATE`.                                                                                                                                                                                                                                    |
| `ORA-28414` or `ORA-28415` on a key operation                                                                                          | The active master key is in the other keystore than the one `TDE_CONFIGURATION` names first.                                                                                                                     | Correct `TDE_CONFIGURATION` to match where the keys are. Do not set a new key to work around it.                                                                                                                                                                                                               |
| `ORA-46630` on `CREATE AUTO_LOGIN KEYSTORE`                                                                                            | A `cwallet.sso` already exists in the directory.                                                                                                                                                                 | Copy it aside, remove it, and run the statement again.                                                                                                                                                                                                                                                         |
| `ORA-28354` when opening the keystore                                                                                                  | The keystore is already open.                                                                                                                                                                                    | Continue.                                                                                                                                                                                                                                                                                                      |
| `ORA-28365: wallet is not open` when reading data                                                                                      | The active keystore is closed: auto-login is missing or out of date, or the `HSM` row is not `OPEN`.                                                                                                             | Check `V$ENCRYPTION_WALLET`. See [Stage F3](https://docs.akeyless.io/docs/oracle-tde-migration-rollback#stage-f3-migrate-succeeded-a-later-step-failed).                                                                                                                                                       |
| `ORA-28374: typed master key not found in wallet` when reading data                                                                    | No open keystore holds the master key for this data: a wallet of the wrong generation, or a PDB that was not migrated.                                                                                           | Do not restore older wallets. Identify the stage in [Fallback and Rollback](https://docs.akeyless.io/docs/oracle-tde-migration-rollback).                                                                                                                                                                      |
| `ORA-28374` on a standby, `MRP0` stops                                                                                                 | The standby cannot reach the key needed for the redo it applies. Usually it was changed before it applied the redo of a reverse migration, or it has not received the current wallet pair.                       | Give it the current wallet pair and the matching `TDE_CONFIGURATION`. If redo apply still fails, refresh the standby from the primary.                                                                                                                                                                         |
| `ORA-28361: master key not yet set` in a PDB                                                                                           | The PDB has no master key, for example a PDB created after the migration.                                                                                                                                        | Open the PDB and run `SET KEY` in it.                                                                                                                                                                                                                                                                          |
| `ORA-46665` on a key operation with `CONTAINER = ALL`                                                                                  | Not all PDBs were open.                                                                                                                                                                                          | Open the PDBs and set the key in each missing PDB.                                                                                                                                                                                                                                                             |
| The keystore closes while the database is running: `ORA-28365` on encrypted data, `HSM heartbeat died` or `ORA-28407` in the alert log | The keystore heartbeat failed. Oracle checks the external keystore every three seconds and closes it when the check fails. The usual cause is a network interruption or an unavailable Gateway.                  | Restore the connection, then open the keystore again or restart the database. Review [Plan for Availability](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#plan-for-availability).                                                                                                          |
| After a restart the `HSM` row is `CLOSED`                                                                                              | The `HSM_PASSWORD` secret is missing, or `cwallet.sso` was not recreated after the secret was added.                                                                                                             | Open the keystore manually, then repeat steps 6 and 7 of the forward migration.                                                                                                                                                                                                                                |
| The `HSM` row is `OPEN` on one Oracle RAC instance and not on another                                                                  | The library, `pkcs11.conf`, or the network path differs on that node.                                                                                                                                            | Compare the files and test connectivity on that node.                                                                                                                                                                                                                                                          |
| Key items appear under `/pkcs11` in Akeyless                                                                                           | `pkcs11.conf` was not read, so the library used its default `base_item_path`.                                                                                                                                    | Check the location and permissions of `pkcs11.conf` and the log for `config file not found`.                                                                                                                                                                                                                   |
| A standby shows `OPEN_UNKNOWN_MASTER_KEY_STATUS`                                                                                       | Normal on a mounted database.                                                                                                                                                                                    | None.                                                                                                                                                                                                                                                                                                          |
| `HSM` rows show `CLOSED` and `SECONDARY` after a reverse migration                                                                     | Leftover of the earlier configuration.                                                                                                                                                                           | None.                                                                                                                                                                                                                                                                                                          |

For errors that are not specific to the migration, see the Oracle documentation on [V$ENCRYPTION_WALLET](https://docs.oracle.com/en/database/oracle/oracle-database/19/refrn/V-ENCRYPTION_WALLET.html) and the Oracle Database error help for the reported code.