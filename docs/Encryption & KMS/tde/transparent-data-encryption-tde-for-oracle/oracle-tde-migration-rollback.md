---
title: Fallback and Rollback
excerpt: >-
  How to return to a known good state from any stage of a forward or reverse
  Oracle TDE migration with Akeyless, including restoring from a wallet backup.
deprecated: false
hidden: false
metadata:
  robots: index
---
Use this page when a step of the [forward migration](https://docs.akeyless.io/docs/oracle-tde-migrate-file-wallet-to-akeyless) or the [reverse migration](https://docs.akeyless.io/docs/oracle-tde-migrate-akeyless-to-file-wallet) fails, or when you decide to stop. Find the stage you are in, then follow only the path for that stage. Do not combine paths.

The stage is defined by one question: **did the migration statement succeed?** Before it succeeds, the old keystore still holds the active master keys and a parameter change is enough. After it succeeds, the tablespace keys are wrapped by keys in the new keystore, and only another migration, or a database restore, brings you back.

## Identify the Current Stage

```sql
SELECT name, value FROM v$parameter
 WHERE name IN ('wallet_root', 'tde_configuration');

SELECT con_id, wrl_type, status, wallet_type, wallet_order
  FROM v$encryption_wallet
 ORDER BY con_id, wrl_type;

SELECT con_id, key_id, keystore_type, creation_time
  FROM v$encryption_keys
 ORDER BY con_id, creation_time;
```

| Evidence                                                                                                                         | Meaning                                            |
| -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| `tde_configuration` is `FILE`, no `HSM` key rows, no key items under `base_item_path` in Akeyless                                | No migration has taken place.                      |
| `tde_configuration` is `HSM\|FILE`, `HSM` rows `CLOSED` or `OPEN_NO_MASTER_KEY`, no key items in Akeyless                        | The parameter is set, `MIGRATE` has not succeeded. |
| `HSM` rows `OPEN` and `PRIMARY`, key items exist in Akeyless, `/logs/pkcs11.log` shows key creation at the time of the statement | `MIGRATE` succeeded.                               |
| `tde_configuration` is `FILE\|HSM`, no software key newer than the start of the procedure                                        | `REVERSE MIGRATE` has not succeeded.               |
| A software key newer than the start of the procedure exists for every container                                                  | `REVERSE MIGRATE` succeeded.                       |

When the views and Akeyless disagree, trust Akeyless and the library log. If key items were created under `base_item_path` during the statement, treat the migration as succeeded.

## Summary

| Stage | Situation                                                  | Path                                                                                          |
| ----- | ---------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| F0    | Backups and library installation only                      | Nothing to undo                                                                               |
| F1    | `HSM\|FILE` is set, `MIGRATE` has not succeeded            | Set `FILE`                                                                                    |
| F2    | `MIGRATE` failed or its result is unclear                  | Determine the stage, then F1 or F3                                                            |
| F3    | `MIGRATE` succeeded, a later step failed                   | Complete the procedure, or reverse migrate                                                    |
| F4    | Migration complete, you want to return to FILE             | Reverse migration                                                                             |
| F5    | Akeyless is unavailable after a completed migration        | Restore access to Akeyless. Last resort: restore the database to a point before the migration |
| R1    | `FILE\|HSM` is set, `REVERSE MIGRATE` has not succeeded    | Set `HSM\|FILE`                                                                               |
| R2    | `REVERSE MIGRATE` succeeded, a later step failed           | Complete the procedure                                                                        |
| R3    | Reverse migration complete, you want to return to Akeyless | Forward migration                                                                             |

<Callout icon="⚠️" theme="warn">
  ### **Warning:**

  Setting `KEYSTORE_CONFIGURATION=FILE` and restoring the pre-migration wallet is a valid rollback only in stage F1. After a successful `MIGRATE`, that wallet no longer matches the database.
</Callout>

## Forward Migration Stages

### Stage F0: Before Any TDE Change

Taking backups, installing the library, creating `pkcs11.conf`, and running the pre-checks do not change the database. A `BACKUP KEYSTORE` statement only adds an `ewallet_<timestamp>.p12` file next to the wallet. Leave it there. There is nothing to roll back. The installed library is not used while `tde_configuration` is `FILE`.

### Stage F1: HSM|FILE Is Set, MIGRATE Has Not Succeeded

The master keys are still in the FILE wallet. Set the parameter back.

```sql
ALTER SYSTEM SET TDE_CONFIGURATION="KEYSTORE_CONFIGURATION=FILE" SCOPE=BOTH SID='*';

SELECT name, value FROM v$parameter
 WHERE name IN ('wallet_root', 'tde_configuration');

SELECT con_id, wrl_type, status, wallet_type, wallet_order
  FROM v$encryption_wallet
 ORDER BY con_id, wrl_type;
```

**Expected:** `tde_configuration` is `KEYSTORE_CONFIGURATION=FILE`, `wallet_root` is unchanged, and the `FILE` or `ASM` rows are `OPEN`. Read the reference data in every PDB.

You do not need to restore the wallet, because it was not changed. If the wallet does not reopen, restart the database. If you removed `cwallet.sso` before stopping, put the copy back first. See [Restore a Wallet from Backup](#restore-a-wallet-from-backup).

### Stage F2: MIGRATE Failed or Its Result Is Unclear

1. Read the error and `/logs/pkcs11.log`.
2. Run the queries in [Identify the Current Stage](#identify-the-current-stage) and look for new key items under `base_item_path` in Akeyless.
3. Decide:

   | Finding                                             | Action                                                                                                                                                                                                                |
   | --------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
   | No `HSM` key anywhere, no new key items in Akeyless | You are in stage F1. Fix the cause and run `MIGRATE` again, or set `FILE`.                                                                                                                                            |
   | Every open container has an `HSM` key               | `MIGRATE` succeeded. Continue with the next step of the procedure.                                                                                                                                                    |
   | Some containers have an `HSM` key and others do not | Treat as succeeded. Stay on `HSM\|FILE`, open the missing PDBs, and set their keys as described in [Step 5](https://docs.akeyless.io/docs/oracle-tde-migrate-file-wallet-to-akeyless#step-5-migrate-the-master-keys). |

Typical causes of a failed `MIGRATE` are an authentication failure against Akeyless, which Oracle reports as an incorrect HSM password, a missing permission on `base_item_path`, and a `TDE_CONFIGURATION` that is not `HSM|FILE` (`ORA-28416`). None of them changes any key.

### Stage F3: MIGRATE Succeeded, a Later Step Failed

The master keys are in Akeyless. Do not restore the pre-migration wallet and do not set `FILE`. Complete the procedure.

| Problem                                                   | Action                                                                                                                                                                                                |
| --------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ADD SECRET` failed                                       | Run it again. If the client already exists, use `UPDATE SECRET`.                                                                                                                                      |
| `CREATE AUTO_LOGIN KEYSTORE` fails with `ORA-46630`       | A `cwallet.sso` still exists in the wallet directory. Copy it aside, remove it, and run the statement again.                                                                                          |
| The database was restarted without an auto-login keystore | Open the Akeyless keystore manually, then create the auto-login keystore and restart again. See below.                                                                                                |
| After the restart the `HSM` row is not `OPEN`             | Check `/logs/pkcs11.log` for authentication and connection errors, confirm that `pkcs11.conf` and the library are unchanged, and confirm that the `HSM_PASSWORD` secret exists in `V$CLIENT_SECRETS`. |
| Encrypted data cannot be read (`ORA-28365`)               | The keystore is not open. Resolve the `HSM` row first.                                                                                                                                                |

To open the Akeyless keystore manually:

```sql
ADMINISTER KEY MANAGEMENT SET KEYSTORE OPEN
  IDENTIFIED BY "<HSM_CREDENTIAL>"
  CONTAINER = ALL;
```

If the database does not open because it cannot reach a key during startup, start it in mount state, open the keystore, and then open the database:

```sql
STARTUP MOUNT;
ADMINISTER KEY MANAGEMENT SET KEYSTORE OPEN IDENTIFIED BY "<HSM_CREDENTIAL>" CONTAINER = ALL;
ALTER DATABASE OPEN;
ALTER PLUGGABLE DATABASE ALL OPEN;
```

A manual open that succeeds shows that the library and Akeyless work, and that the problem is in the `HSM_PASSWORD` secret or the auto-login keystore. Repeat [Step 6](https://docs.akeyless.io/docs/oracle-tde-migrate-file-wallet-to-akeyless#step-6-store-the-hsm-credential-in-the-file-wallet) and [Step 7](https://docs.akeyless.io/docs/oracle-tde-migrate-file-wallet-to-akeyless#step-7-replace-the-auto-login-keystore). A manual open that fails shows that the problem is in the library, its configuration, or the connection to Akeyless.

If you decide not to complete the migration, and Akeyless is reachable, run the [reverse migration](https://docs.akeyless.io/docs/oracle-tde-migrate-akeyless-to-file-wallet).

### Stage F4: Migration Complete, You Want to Return to FILE

Run the [reverse migration](https://docs.akeyless.io/docs/oracle-tde-migrate-akeyless-to-file-wallet). It works at any time after the forward migration, and it is required when PDBs were created or master keys were rotated in the meantime.

### Stage F5: Akeyless Is Unavailable After a Completed Migration

Oracle checks the external keystore with a heartbeat every three seconds. When Akeyless cannot be reached, the heartbeat fails and Oracle closes the keystore. The database stays up, but encrypted data cannot be read or written (`ORA-28365`), and the alert log reports the heartbeat failure. Restarting the database does not help while Akeyless is unavailable, and restoring an older wallet makes the situation worse.

1. Restore access to Akeyless. Check, in this order: name resolution and network path from the database host to `akeyless_url`, the Gateway, the validity of the credentials in `pkcs11.conf`, the Access Role on `base_item_path`, and the presence of the key items. The library log names the failing call.

2. If a standby can reach Akeyless and the primary cannot, a [switchover](https://docs.akeyless.io/docs/oracle-tde-migration-data-guard#switchover) or failover to that standby restores service.

3. When access is back, check `V$ENCRYPTION_WALLET`. If the `HSM` row is not `OPEN`, open the keystore, or restart the database so that auto-login opens it.

   ```sql
   ADMINISTER KEY MANAGEMENT SET KEYSTORE OPEN
     IDENTIFIED BY "<HSM_CREDENTIAL>"
     CONTAINER = ALL;
   ```

4. Read the reference data in every PDB. If you then want to remove the dependency, run the reverse migration.

A reverse migration cannot run without Akeyless, and no wallet backup contains the keys that are held in Akeyless. If access cannot be restored, the only remaining option is to [restore the database to a point before the migration](#restore-the-database-to-a-point-before-the-migration). That option discards every change made since then, including PDBs created after the migration.

## Reverse Migration Stages

### Stage R1: FILE|HSM Is Set, REVERSE MIGRATE Has Not Succeeded

The master keys are still in Akeyless. Set the parameter back.

```sql
ALTER SYSTEM SET TDE_CONFIGURATION="KEYSTORE_CONFIGURATION=HSM|FILE" SCOPE=BOTH SID='*';
```

**Expected:** `HSM` rows `OPEN`, reference data readable. `cwallet.sso` was not changed at this stage, so the database still opens both keystores at startup.

If `REVERSE MIGRATE` failed with `ORA-28416`, the configuration was `FILE` or `HSM|FILE` instead of `FILE|HSM`. Correct it and run the statement again.

### Stage R2: REVERSE MIGRATE Succeeded, a Later Step Failed

The active master keys are in `ewallet.p12`. Complete the procedure.

| Problem                                                             | Action                                                                                                                                                                                                                            |
| ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The verification query lists a container without a new software key | Stay on `FILE\|HSM`, keep Akeyless reachable, open the PDB, and set its key as described in [Step 6](https://docs.akeyless.io/docs/oracle-tde-migrate-akeyless-to-file-wallet#step-6-reverse-migrate-and-verify-every-container). |
| `FILE` was set before every container had a software key            | Set `FILE\|HSM` again, then handle the missing containers as above.                                                                                                                                                               |
| `CREATE AUTO_LOGIN KEYSTORE` fails with `ORA-46630`                 | Copy the existing `cwallet.sso` aside, remove it, and run the statement again.                                                                                                                                                    |
| The database was restarted with the old `cwallet.sso`               | Open the software keystore with its password, then replace the auto-login keystore and restart again. See below.                                                                                                                  |

```sql
ADMINISTER KEY MANAGEMENT SET KEYSTORE OPEN
  FORCE KEYSTORE
  IDENTIFIED BY "<TDE_WALLET_PASSWORD>"
  CONTAINER = ALL;
```

To abandon a reverse migration after `REVERSE MIGRATE` succeeded, complete it first, validate, and then run a new forward migration. Alternatively, restore the database from the `PRE_REVERSE_MIGRATE` backup together with the Akeyless-period wallet set and `HSM|FILE`.

### Stage R3: Reverse Migration Complete, You Want to Return to Akeyless

Run a new [forward migration](https://docs.akeyless.io/docs/oracle-tde-migrate-file-wallet-to-akeyless), starting with new backups. It creates new master keys in Akeyless. The earlier keys stay in place and are not reused.

## Restore a Wallet from Backup

Restore a wallet copy when a wallet file was deleted, damaged, or replaced by mistake. A restored wallet must belong to the same generation as the database.

| Backup set                       | Contains                                            | Matches the database                                                                   |
| -------------------------------- | --------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Pre-migration                    | Software master keys                                | Until `MIGRATE` succeeds, and after a database restore to a point before the migration |
| Post-migration (Akeyless period) | Retired software keys and the `HSM_PASSWORD` secret | From the completed forward migration until `REVERSE MIGRATE` succeeds                  |
| Post-reverse                     | New software master keys                            | After `REVERSE MIGRATE` succeeds                                                       |

1. Keep a copy of the files that are currently in the wallet directory, even if you believe they are wrong.

2. Copy the wallet pair from the backup set into `<WALLET_ROOT>/tde`.

   **Wallet on a file system**

   ```shell
   mkdir -p <BACKUP_DIR>/replaced_<YYYYMMDD_HHMM>
   cp -p <WALLET_ROOT>/tde/*.p12 <WALLET_ROOT>/tde/*.sso <BACKUP_DIR>/replaced_<YYYYMMDD_HHMM>/

   cp -p <BACKUP_DIR>/<SET>/ewallet.p12 <WALLET_ROOT>/tde/ewallet.p12
   cp -p <BACKUP_DIR>/<SET>/cwallet.sso <WALLET_ROOT>/tde/cwallet.sso
   chown oracle:oinstall <WALLET_ROOT>/tde/ewallet.p12 <WALLET_ROOT>/tde/cwallet.sso
   chmod 600 <WALLET_ROOT>/tde/ewallet.p12 <WALLET_ROOT>/tde/cwallet.sso
   ```

   **Wallet on ASM**

   ```shell
   export ORACLE_SID=+ASM
   export ORACLE_HOME=<GRID_HOME>
   export PATH=$ORACLE_HOME/bin:$PATH

   mkdir -p <BACKUP_DIR>/replaced_<YYYYMMDD_HHMM>
   asmcmd cp <WALLET_ROOT>/tde/ewallet.p12 <BACKUP_DIR>/replaced_<YYYYMMDD_HHMM>/ewallet.p12
   asmcmd cp <WALLET_ROOT>/tde/cwallet.sso <BACKUP_DIR>/replaced_<YYYYMMDD_HHMM>/cwallet.sso

   asmcmd cp <BACKUP_DIR>/<SET>/ewallet.p12 <WALLET_ROOT>/tde/ewallet.p12
   asmcmd cp <BACKUP_DIR>/<SET>/cwallet.sso <WALLET_ROOT>/tde/cwallet.sso
   asmcmd ls -l <WALLET_ROOT>/tde/
   ```

   If `asmcmd cp` reports that the target already exists, remove the target with `asmcmd rm` after you have confirmed the copy in `<BACKUP_DIR>`, then copy again.

3. Set `TDE_CONFIGURATION` to the value that matches the backup set: `FILE` for the pre-migration and post-reverse sets, `HSM|FILE` for the Akeyless-period set.

4. Restart the database so that the instance loads the restored wallet, open all PDBs, and validate with the reference data and the [Decrypt Check](https://docs.akeyless.io/docs/oracle-tde-migration-validation-troubleshooting#decrypt-check).

Repeat on every standby with a copy of the same wallet pair. On Oracle RAC the wallet is shared, so you restore it once.

## Restore the Database to a Point Before the Migration

Use this path only when the master keys in Akeyless cannot be reached again, or when you must discard everything that happened since the migration started. It needs three things from [Take Backups](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#take-backups): the pre-migration wallet set, the RMAN backup taken before the migration, and the SCN recorded with them.

<Callout icon="⚠️" theme="warn">
  ### **Warning:**

  This is a database point-in-time recovery. All changes after the chosen SCN are lost, and the database is opened with `RESETLOGS`. Every standby must be reinstated or created again afterwards.
</Callout>

1. Stop the database.

2. Restore the pre-migration wallet pair into `<WALLET_ROOT>/tde`. See [Restore a Wallet from Backup](#restore-a-wallet-from-backup).

3. Mount the database and set the configuration that matches the wallet.

   ```sql
   STARTUP MOUNT;
   ALTER SYSTEM SET TDE_CONFIGURATION="KEYSTORE_CONFIGURATION=FILE" SCOPE=BOTH SID='*';

   SELECT con_id, wrl_type, status, wallet_type FROM v$encryption_wallet ORDER BY con_id;
   ```

4. Restore and recover to the recorded SCN.

   ```text
   RUN {
     SET UNTIL SCN <PRE_MIGRATE_SCN>;
     RESTORE DATABASE;
     RECOVER DATABASE;
   }
   ALTER DATABASE OPEN RESETLOGS;
   ```

5. Open all PDBs, validate, and take a new backup.

Adapt the RMAN commands to your backup strategy and follow the Oracle Database Backup and Recovery documentation for your release.

## Standbys

A standby follows the state of its primary.

| Primary rolled back to               | Standby action                                                                                                        |
| ------------------------------------ | --------------------------------------------------------------------------------------------------------------------- |
| `FILE`, stage F1                     | If the standby was already set to `HSM\|FILE`, set it to `FILE` again. Its wallet was not changed. Resume redo apply. |
| Akeyless (`HSM\|FILE`), stage R1     | Nothing. The standby was not changed.                                                                                 |
| A point in time before the migration | Reinstate or re-create the standby, then give it the wallet pair that matches the restored primary.                   |

For the regular standby steps of each migration, see [Data Guard](https://docs.akeyless.io/docs/oracle-tde-migration-data-guard).