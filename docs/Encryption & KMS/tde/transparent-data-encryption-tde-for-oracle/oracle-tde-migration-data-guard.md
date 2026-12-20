---
title: Data Guard
excerpt: >-
  What runs on the primary and on each standby during an Oracle TDE migration
  with Akeyless, how key files reach the standbys, and what to check before a
  switchover.
deprecated: false
hidden: false
metadata:
  robots: index
---
This page extends the [forward migration](https://docs.akeyless.io/docs/oracle-tde-migrate-file-wallet-to-akeyless) and the [reverse migration](https://docs.akeyless.io/docs/oracle-tde-migrate-akeyless-to-file-wallet) to an Oracle Data Guard configuration with one or more physical standbys, with or without the Data Guard broker.

Data Guard requires Oracle Database 19c Release Update 19.5 or later, or a later release, on the primary and on every standby. See [Requirements](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#requirements).

## How Data Guard and TDE Interact

* Data Guard ships **redo only**. It does not copy wallet files, the PKCS#11 library, or `pkcs11.conf`.
* Every standby needs access to the same master keys as the primary: to apply redo, and to open after a role change.
* The migration statement runs on the primary. Its effect on the tablespace keys reaches each standby through redo. The wallet files reach each standby through a manual copy.
* Each member has its own `db_unique_name`, its own `WALLET_ROOT`, and, with ASM, its own storage. The wallet path of a standby is not the wallet path of the primary.
* After a forward migration every member reads its master keys from Akeyless. Every host, including hosts in a disaster recovery site, needs the library, `pkcs11.conf` with the same `base_item_path`, an accepted Akeyless identity, and a network path to Akeyless.

## What Runs Where

| Action                                                 | Primary   | Each standby                                                                |
| ------------------------------------------------------ | --------- | --------------------------------------------------------------------------- |
| Install `libakeyless.so`, `pkcs11.conf`, log directory | Yes       | Yes, before the primary is migrated                                         |
| Back up wallet files                                   | Yes       | Yes                                                                         |
| RMAN backup                                            | Yes       | Optional                                                                    |
| Set `TDE_CONFIGURATION`                                | Yes       | Yes, at the point stated in each procedure                                  |
| `MIGRATE` or `REVERSE MIGRATE`                         | Yes, once | **Never**                                                                   |
| `ADD SECRET` for `HSM_PASSWORD` | Yes, before `MIGRATE` | No. It arrives inside the copied `ewallet.p12` |
| Create the auto-login keystore                         | Yes       | No. `cwallet.sso` is copied from the primary                                |
| Copy `ewallet.p12` and `cwallet.sso`                   | Source    | Target: the standby's own `<WALLET_ROOT>/tde`                               |
| Restart                                                | Yes       | Yes                                                                         |
| Decrypt validation                                     | Yes       | On the next role change, or immediately on a standby that is open read-only |

## Health Check

Run this check before either migration, after each standby step, and before a switchover.

**On the primary**

```sql
SELECT name, db_unique_name, database_role, open_mode, switchover_status FROM v$database;

SELECT s.dest_id, d.destination, s.status, s.database_mode, s.recovery_mode, s.gap_status
  FROM v$archive_dest_status s
  JOIN v$archive_dest d ON d.dest_id = s.dest_id
 WHERE d.destination IS NOT NULL
 ORDER BY s.dest_id;
```

**On each standby**

```sql
SELECT name, db_unique_name, database_role, open_mode, switchover_status FROM v$database;

SELECT process, status, thread#, sequence# FROM v$managed_standby WHERE process LIKE 'MRP%';

SELECT thread#, low_sequence#, high_sequence# FROM v$archive_gap;

SELECT name, value FROM v$dataguard_stats WHERE name IN ('transport lag', 'apply lag');
```

**With the broker**

```text
dgmgrl /
SHOW CONFIGURATION;
SHOW CONFIGURATION LAG;
VALIDATE DATABASE <standby_name>;
```

| Check                             | Expected                                                  |
| --------------------------------- | --------------------------------------------------------- |
| Primary, each standby destination | `STATUS` `VALID`, `GAP_STATUS` `NO GAP`                   |
| Standby, `MRP0`                   | `APPLYING_LOG` or `WAIT_FOR_LOG` on the current sequence  |
| Standby, `V$ARCHIVE_GAP`          | No rows                                                   |
| Standby, `SWITCHOVER_STATUS`      | `NOT ALLOWED` is normal on a standby                      |
| Broker                            | `SUCCESS`, lag close to zero, `Ready for Switchover: Yes` |

Do not start a migration while a destination reports an error or a gap, or while `MRP0` is not running.

## Moving Key Files to a Standby

Copy **both** files, from the primary, **after** the primary has been restarted and validated. Copy them into the wallet directory of the standby, which is `<WALLET_ROOT>/tde` of **that** database.

**Wallet on a file system**

```shell
# On the primary
scp -p <WALLET_ROOT>/tde/ewallet.p12 <WALLET_ROOT>/tde/cwallet.sso \
    oracle@<STANDBY_HOST>:<STANDBY_WALLET_ROOT>/tde/

# On the standby
chmod 600 <STANDBY_WALLET_ROOT>/tde/ewallet.p12 <STANDBY_WALLET_ROOT>/tde/cwallet.sso
sha256sum <STANDBY_WALLET_ROOT>/tde/ewallet.p12 <STANDBY_WALLET_ROOT>/tde/cwallet.sso
```

**Wallet on ASM**

`scp` cannot read or write an ASM path. Stage the files on the file system at both ends.

```shell
# On the primary, with the Grid Infrastructure environment
mkdir -p <STAGE_DIR> && chmod 700 <STAGE_DIR>
asmcmd cp <WALLET_ROOT>/tde/ewallet.p12 <STAGE_DIR>/ewallet.p12
asmcmd cp <WALLET_ROOT>/tde/cwallet.sso <STAGE_DIR>/cwallet.sso
sha256sum <STAGE_DIR>/ewallet.p12 <STAGE_DIR>/cwallet.sso
scp -p <STAGE_DIR>/ewallet.p12 <STAGE_DIR>/cwallet.sso oracle@<STANDBY_HOST>:<STAGE_DIR>/

# On the standby, with the Grid Infrastructure environment
sha256sum <STAGE_DIR>/ewallet.p12 <STAGE_DIR>/cwallet.sso
asmcmd cp <STAGE_DIR>/ewallet.p12 <STANDBY_WALLET_ROOT>/tde/ewallet.p12
asmcmd cp <STAGE_DIR>/cwallet.sso <STANDBY_WALLET_ROOT>/tde/cwallet.sso
asmcmd ls -l <STANDBY_WALLET_ROOT>/tde/
```

* Create `<STAGE_DIR>` on the standby with mode `700` before you copy.
* The checksums on the standby must match the checksums on the primary.
* If `asmcmd cp` reports that the target already exists, remove the target with `asmcmd rm` and copy again. The earlier files of the standby are in its wallet backup.
* Delete the staged files on both hosts when the standby has been verified. A staged `cwallet.sso` opens the keystore without a password.
* A wallet file that `asmcmd cp` copies out of ASM keeps its ASM file format. Use the staged copy only to copy it into ASM again with `asmcmd cp`. It cannot be opened as a wallet on a file system (`ORA-28441`, `ORA-28768`). The commands above do not cover a configuration where one member keeps its wallet on ASM and another on a file system. For that case, see the section on moving a keystore out of Automatic Storage Management in [Oracle: Managing the Keystore and the Master Encryption Key](https://docs.oracle.com/en/database/oracle/oracle-database/19/asoag/managing-keystore-and-tde-master-encryption-key.html).
* The auto-login keystore must be a regular one. A local auto-login keystore created on the primary does not open on a standby host. See [Auto-Login or Local Auto-Login](https://docs.akeyless.io/docs/oracle-tde-migration-topologies#auto-login-or-local-auto-login).

## Forward Migration with Data Guard

### Step 1: Prepare Every Member

1. Complete [Prerequisites and Preparation](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites) on the primary and on **every** standby host, including the Release Update check and the wallet backup of each standby.
2. Run the [Health Check](#health-check).
3. Pause redo apply on each standby for the migration window. Redo transport stays enabled.

   With the broker:

   ```text
   EDIT DATABASE <standby_name> SET STATE='APPLY-OFF';
   ```

   Without the broker, on each standby:

   ```sql
   ALTER DATABASE RECOVER MANAGED STANDBY DATABASE CANCEL;
   ```

### Step 2: Migrate the Primary

Run steps 1 to 10 of [Migrate a FILE Wallet to Akeyless](https://docs.akeyless.io/docs/oracle-tde-migrate-file-wallet-to-akeyless) on the primary. Do not continue until the primary has been restarted and validated. If the validation fails, do not copy any file to a standby.

### Step 3: Configure Each Standby

Repeat for every standby. A standby that is still on `FILE` when it reaches the redo of `MIGRATE` stops applying with `ORA-28374`. Complete the wallet copy, `HSM|FILE`, and the restart on every standby before you resume redo apply.

1. Copy the wallet pair from the primary. See [Moving Key Files to a Standby](#moving-key-files-to-a-standby).

2. Set the keystore configuration. Do **not** run `MIGRATE`.

   ```sql
   ALTER SYSTEM SET TDE_CONFIGURATION="KEYSTORE_CONFIGURATION=HSM|FILE" SCOPE=BOTH SID='*';

   SELECT name, value FROM v$parameter
    WHERE name IN ('wallet_root', 'tde_configuration');
   ```

3. Restart the standby.

   ```shell
   srvctl stop database -db <STANDBY_DB_UNIQUE_NAME> -stopoption immediate
   srvctl start database -db <STANDBY_DB_UNIQUE_NAME>
   ```

   Without Oracle Restart: `SHUTDOWN IMMEDIATE;` followed by `STARTUP MOUNT;`.

4. Check the keystores.

   ```sql
   SELECT database_role, open_mode FROM v$database;

   SELECT con_id, wrl_type, wrl_parameter, status, wallet_type, wallet_order
     FROM v$encryption_wallet
    ORDER BY con_id, wrl_type;

   SELECT con_id, key_id, keystore_type FROM v$encryption_keys ORDER BY con_id;
   ```

   | Check                                  | Expected on a mounted standby                          |
   | -------------------------------------- | ------------------------------------------------------ |
   | `tde_configuration`                    | `KEYSTORE_CONFIGURATION=HSM\|FILE`                     |
   | `FILE` or `ASM` row                    | `STATUS` `OPEN`, `WALLET_TYPE` `AUTOLOGIN`             |
   | `HSM` row                              | `STATUS` `OPEN_UNKNOWN_MASTER_KEY_STATUS`              |
   | `KEY_ID` values                        | The same as on the primary, when the view returns rows |
   | `/logs/pkcs11.log` on the standby host | `GO_Login Done`, no errors                             |

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  `OPEN_UNKNOWN_MASTER_KEY_STATUS` is the normal status of an open keystore on a **mounted** database. Oracle cannot verify the master key because the data dictionary is not available. It is not an error, and it is not `OPEN_NO_MASTER_KEY`. A standby that is open read-only shows `OPEN`.
</Callout>

### Step 4: Resume Redo Apply and Verify

With the broker:

```text
EDIT DATABASE <standby_name> SET STATE='APPLY-ON';
SHOW CONFIGURATION LAG;
VALIDATE DATABASE <standby_name>;
```

Without the broker, on each standby:

```sql
ALTER DATABASE RECOVER MANAGED STANDBY DATABASE DISCONNECT FROM SESSION;
```

On the primary, force a log switch and run the [Health Check](#health-check):

```sql
ALTER SYSTEM ARCHIVE LOG CURRENT;
```

**Expected:** every standby destination `VALID` and `NO GAP` on the primary, `MRP0` applying on every standby, and no `ORA-28374` in the standby alert log.

On a standby that is open read-only with Active Data Guard, read the reference data to prove decryption on the standby itself.

## Reverse Migration with Data Guard

The order is different from the forward migration. A standby applies the redo of the reverse migration with **both** keystores: Akeyless, which still wraps its tablespace keys, and the new software master keys, which are in the new wallet of the primary. Each standby therefore receives the new wallet first, stays on `HSM|FILE` until it has applied the redo, and is switched to `FILE` last.

> ⚠️ **Warning:**
>
> A standby needs **both** Akeyless and the new wallet to apply the redo of a reverse migration. With only the old wallet, redo apply stops with `ORA-28374`, and the alert log shows `kzekmreload_auto: Rekey apply on standby`. If the standby is set to `FILE` before it has applied the redo, redo apply also fails. Copy the new wallet first, stay on `HSM|FILE`, apply the redo, and only then switch to `FILE`.

### Step 1: Check Every Member

Run the [Health Check](#health-check). Every standby must be on `HSM|FILE` with its keystores open and `MRP0` running. Akeyless must stay reachable from every standby until step 5.

### Step 2: Reverse Migrate the Primary

Run steps 1 to 10 of [Migrate from Akeyless Back to a FILE Wallet](https://docs.akeyless.io/docs/oracle-tde-migrate-akeyless-to-file-wallet) on the primary. Do not change `TDE_CONFIGURATION` on any standby during these steps.

Then record the last archived sequence on the primary:

```sql
ALTER SYSTEM ARCHIVE LOG CURRENT;

SELECT thread#, MAX(sequence#) AS last_archived
  FROM v$archived_log
 WHERE resetlogs_change# = (SELECT resetlogs_change# FROM v$database)
 GROUP BY thread#;
```

Until a standby has the new wallet, its redo apply stops with `ORA-28374` when it reaches the redo of the reverse migration. Steps 3 and 4 resolve that.

### Step 3: Copy the New Wallet to Each Standby

Copy the **new** `ewallet.p12` and `cwallet.sso` from the primary to the wallet location of each standby. See [Moving Key Files to a Standby](#moving-key-files-to-a-standby). Keep `KEYSTORE_CONFIGURATION=HSM|FILE` on the standby. Do **not** run `REVERSE MIGRATE` on a standby, and do not restore an older wallet backup.

### Step 4: Restart Each Standby and Apply the Redo

Repeat for every standby.

1. Restart the standby, still on `HSM|FILE`, as in the forward migration.

2. Start redo apply if the broker has not started it.

   ```sql
   ALTER DATABASE RECOVER MANAGED STANDBY DATABASE DISCONNECT FROM SESSION;
   ```

3. Wait until the standby has applied the redo of the reverse migration.

   ```sql
   SELECT thread#, MAX(sequence#) AS last_applied
     FROM v$archived_log
    WHERE applied = 'YES'
      AND resetlogs_change# = (SELECT resetlogs_change# FROM v$database)
    GROUP BY thread#;

   SELECT process, status, thread#, sequence# FROM v$managed_standby WHERE process LIKE 'MRP%';
   ```

   **Expected:** `last_applied` is equal to or higher than the `last_archived` value recorded in step 2, for every thread, and `MRP0` is running.

### Step 5: Switch Each Standby to FILE

Repeat for every standby, only after step 4 passes for that standby.

1. Set the keystore configuration.

   ```sql
   ALTER SYSTEM SET TDE_CONFIGURATION="KEYSTORE_CONFIGURATION=FILE" SCOPE=BOTH SID='*';
   ```

2. Restart the standby, and start redo apply if the broker has not started it.

3. Check the standby.

   | Check               | Expected                                   |
   | ------------------- | ------------------------------------------ |
   | `tde_configuration` | `KEYSTORE_CONFIGURATION=FILE`              |
   | `FILE` or `ASM` row | `STATUS` `OPEN`, `WALLET_TYPE` `AUTOLOGIN` |
   | `HSM` rows          | May remain as `CLOSED`. Expected.          |
   | `MRP0`              | `APPLYING_LOG` or `WAIT_FOR_LOG`           |
   | Primary             | Destination `VALID` and `NO GAP`           |

## Switchover

A switchover works in either keystore state, FILE or Akeyless, when every member is in the **same** state.

### Before a Switchover

| Check                                  | Required                                                                                                                                                                          |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Health Check](#health-check)          | Passes on every member                                                                                                                                                            |
| `tde_configuration`                    | The same value on the primary and the target standby                                                                                                                              |
| Wallet files                           | `ewallet.p12` and `cwallet.sso` present on both, and the standby pair is the current copy from the primary                                                                        |
| `KEY_ID` values in `V$ENCRYPTION_KEYS` | The same on both, when the view returns rows                                                                                                                                      |
| Auto-login                             | The `FILE` or `ASM` row is `OPEN` with `WALLET_TYPE` `AUTOLOGIN` on both                                                                                                          |
| Akeyless state only                    | Library and `pkcs11.conf` present on the target host, Akeyless reachable from it, the `HSM` row `OPEN` on the primary and `OPEN_UNKNOWN_MASTER_KEY_STATUS` on the mounted standby |
| Migration status                       | No forward or reverse migration in progress, and redo apply is on                                                                                                                 |

Do not switch over when one member is on `FILE` and another is on `HSM|FILE`. Complete the standby steps of the migration first.

### Performing the Switchover

Use one method for a role change. Do not mix broker commands and SQL statements in the same switchover.

```text
dgmgrl /
VALIDATE DATABASE <standby_name>;
SWITCHOVER TO <standby_name>;
```

For a switchover with SQL statements, follow the Oracle Data Guard documentation for your release.

### After a Switchover

1. On the new primary, open the PDBs and validate.

   ```sql
   ALTER PLUGGABLE DATABASE ALL OPEN;

   SELECT con_id, wrl_type, status, wallet_type, wallet_order
     FROM v$encryption_wallet
    ORDER BY con_id, wrl_type;
   ```

   **Expected:** the same wallet status as on the former primary. In the Akeyless state the `HSM` rows are now `OPEN`. Read the reference data and run the [Decrypt Check](https://docs.akeyless.io/docs/oracle-tde-migration-validation-troubleshooting#decrypt-check).

2. On the new standby, confirm that `MRP0` is running. In the Akeyless state its `HSM` row now shows `OPEN_UNKNOWN_MASTER_KEY_STATUS`.

3. On the new primary, confirm that every standby destination is `VALID` with `NO GAP`. With several standbys, confirm that the new primary ships redo to each of them.

No wallet files need to be copied for a switchover. The members already hold identical pairs.

### Failover

A failover to a standby that has completed the standby steps behaves like a switchover with respect to TDE. Do not use a failover as a step of a migration, and do not fail over to a standby that has not received the current wallet pair.

## After the Migration

| Event on the primary                                                     | Action on each standby                                                                                                                          |
| ------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Master key rotation, or a new PDB key, while in the Akeyless state       | None. The new keys are in Akeyless and are available to every member.                                                                           |
| Change of the software keystore password | Recreate the auto-login keystore on the primary, then copy the new `ewallet.p12` and `cwallet.sso`. |
| Master key rotation while in the FILE state                              | Copy the wallet pair, as required for any FILE wallet with Data Guard.                                                                          |
| A new standby is added                                                   | Install the library and `pkcs11.conf`, copy the current wallet pair, and set the same `TDE_CONFIGURATION` before the standby starts redo apply. |

## Isolated Mode PDBs on a Standby

An isolated mode PDB has its own wallet directory and its own `TDE_CONFIGURATION`. Oracle does not configure either on a standby automatically.

1. Migrate the isolated PDB on the primary. See [Isolated Keystore Mode](https://docs.akeyless.io/docs/oracle-tde-migration-topologies#isolated-keystore-mode).

2. On each standby, make sure the directory `<STANDBY_WALLET_ROOT>/<PDB_GUID>/tde` exists, and copy the `ewallet.p12` and `cwallet.sso` of that PDB into it.

3. On each standby, set the configuration of the PDB to the same value as on the primary.

   ```sql
   ALTER SESSION SET CONTAINER = <PDB_NAME>;
   ALTER SYSTEM SET TDE_CONFIGURATION="KEYSTORE_CONFIGURATION=HSM|FILE" SCOPE=BOTH;
   ALTER SESSION SET CONTAINER = CDB$ROOT;
   ```

4. Restart the standby and check `V$ENCRYPTION_WALLET` for the `CON_ID` of the PDB.

## Do Not

* Do not run `MIGRATE` or `REVERSE MIGRATE` on a standby.
* Do not disable the broker configuration or the redo transport destinations for a migration. Pause and resume redo apply only.
* Do not copy wallet files to a standby before the primary has been restarted and validated.
* Do not set a standby to `FILE` before it has applied the redo of the reverse migration.
* Do not restore an older wallet backup on a standby in place of the current pair from the primary.
* Do not switch over or fail over while a migration is in progress.

See the complete list in [Do Not Run](https://docs.akeyless.io/docs/oracle-tde-migration-overview#do-not-run).