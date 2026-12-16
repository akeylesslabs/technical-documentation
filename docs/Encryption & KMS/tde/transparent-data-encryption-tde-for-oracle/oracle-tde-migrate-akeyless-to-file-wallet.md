---
title: Migrate Oracle TDE from Akeyless Back to a FILE Wallet
excerpt: >-
  Reverse migration of Oracle TDE master keys from Akeyless to a software
  keystore, including databases where PDBs were added or keys were rotated after
  the forward migration.
deprecated: false
hidden: false
metadata:
  robots: index
---
This procedure moves the TDE master keys of an Oracle Database from Akeyless back to its software keystore (FILE wallet). It is the supported way to return to a FILE wallet after a completed [forward migration](https://docs.akeyless.io/docs/oracle-tde-migrate-file-wallet-to-akeyless), and the only way when PDBs were created or master keys were rotated while the database used Akeyless.

Oracle creates a new software master key for every container, unwraps each tablespace key with its key in Akeyless, and wraps it again with the new software key. Data is not re-encrypted.

Read the pages that match your environment first:

* [Topologies and Variations](https://docs.akeyless.io/docs/oracle-tde-migration-topologies) for Oracle RAC, isolated mode PDBs, and wallet storage.
* [Data Guard](https://docs.akeyless.io/docs/oracle-tde-migration-data-guard) when the database has standbys. This page is the **primary** part of that procedure, and the order of the standby steps is critical.

<Callout icon="⚠️" theme="warn">
  ### **Warning:**

  Akeyless must be reachable from start to finish. If it is not, a reverse migration cannot run. See [Fallback and Rollback](https://docs.akeyless.io/docs/oracle-tde-migration-rollback#stage-f5-akeyless-is-unavailable-after-a-completed-migration). Do not restore a wallet backup from before the forward migration instead of running this procedure.
</Callout>

## Rules for This Procedure

* **Akeyless stays reachable** until step 6 is verified.
* **Every PDB is open.** A closed PDB receives no software key and cannot open its data after the switch to `FILE`.
* `ewallet.p12`**&#x20;is updated in place.** Do not move, replace, or delete it.
* `cwallet.sso`**&#x20;stays as it is until&#x20;**`FILE`**&#x20;is set,** because it keeps the Akeyless keystore open. Replace it afterwards and before any restart.
* **Standbys are never reverse-migrated.** They keep Akeyless open until they have applied the redo of the reverse migration. Only then do they receive the new wallet.

## Before You Begin

| Requirement                                                                             | Reference                                                                                                     |
| --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `tde_configuration` is `KEYSTORE_CONFIGURATION=HSM\|FILE` and the `HSM` rows are `OPEN` | Step 1                                                                                                        |
| Software keystore password and HSM credential known                                     | [The HSM Credential](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#the-hsm-credential)     |
| A maintenance window for the restart in step 9                                          | Steps 1 to 8 run online                                                                                       |
| With Data Guard: every standby is applying redo with no gap                             | [Data Guard](https://docs.akeyless.io/docs/oracle-tde-migration-data-guard#reverse-migration-with-data-guard) |

Run all SQL in `CDB$ROOT` as `SYSDBA` or `SYSKM`, on **one** instance of the **primary** database.

## Summary of Steps

| Step | Action                                       | Changes keys | Fallback if it fails                                                                     |
| ---- | -------------------------------------------- | ------------ | ---------------------------------------------------------------------------------------- |
| 1    | Pre-checks                                   | No           | Nothing to undo                                                                          |
| 2    | Back up                                      | No           | Nothing to undo                                                                          |
| 3    | Open every PDB and record the start time     | No           | Nothing to undo                                                                          |
| 4    | Open the password-protected keystore         | No           | Nothing to undo                                                                          |
| 5    | Set `FILE\|HSM`                              | No           | Set `HSM\|FILE` again                                                                    |
| 6    | `REVERSE MIGRATE` and verify every container | **Yes**      | Before success: set `HSM\|FILE`. After success: complete the procedure                   |
| 7    | Set `FILE`                                   | No           | Set `FILE\|HSM` again                                                                    |
| 8    | Replace the auto-login keystore              | No           | Repeat the step. Do not restart until it succeeds                                        |
| 9    | Restart, open all PDBs, validate             | No           | See [Fallback and Rollback](https://docs.akeyless.io/docs/oracle-tde-migration-rollback) |
| 10   | Back up the new wallet                       | No           |                                                                                          |

## Step 1: Pre-Checks

```sql
SHOW PARAMETER wallet_root
SHOW PARAMETER tde_configuration

SELECT con_id, name, open_mode FROM v$containers ORDER BY con_id;

SELECT con_id, wrl_type, wrl_parameter, status, wallet_type, wallet_order, keystore_mode
  FROM v$encryption_wallet
 ORDER BY con_id, wrl_type;

SELECT con_id, key_id, keystore_type, creation_time, activating_pdbname
  FROM v$encryption_keys
 ORDER BY con_id, creation_time;
```

| Check                            | Expected                                                                                                                                      |
| -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `tde_configuration`              | `KEYSTORE_CONFIGURATION=HSM\|FILE`                                                                                                            |
| `HSM` row of every container     | `STATUS` `OPEN`                                                                                                                               |
| `KEYSTORE_MODE` of every PDB     | `UNITED`. For `ISOLATED`, see [Isolated Keystore Mode](https://docs.akeyless.io/docs/oracle-tde-migration-topologies#isolated-keystore-mode). |
| Akeyless                         | Reachable. `/logs/pkcs11.log` shows no errors.                                                                                                |
| Reference data and decrypt check | `PASS` in every PDB                                                                                                                           |

## Step 2: Back Up

A full database backup is the only clean way back once keys are wrapped again.

```shell
rman target /
```

```text
BACKUP DATABASE PLUS ARCHIVELOG TAG 'PRE_REVERSE_MIGRATE';
```

Copy the current wallet pair with the commands in [Wallet Files](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#1-wallet-files), into a directory such as `<BACKUP_DIR>/pre_reverse_<YYYYMMDD>`. Leave the originals in place. Label this set as the Akeyless-period wallet. Do not confuse it with the set taken before the forward migration.

## Step 3: Open Every PDB and Record the Start Time

```sql
ALTER PLUGGABLE DATABASE ALL OPEN;
-- Oracle RAC: ALTER PLUGGABLE DATABASE ALL OPEN INSTANCES=ALL;

SELECT con_id, name, open_mode FROM v$containers ORDER BY con_id;

SELECT TO_CHAR(SYSTIMESTAMP, 'YYYY-MM-DD HH24:MI:SS TZH:TZM') AS t0 FROM dual;
```

Note the timestamp as `<T0>`.

**Expected:** every PDB except `PDB$SEED` is `READ WRITE`.

## Step 4: Open the Password-Protected Keystore

```sql
ADMINISTER KEY MANAGEMENT SET KEYSTORE OPEN
  FORCE KEYSTORE
  IDENTIFIED BY "<TDE_WALLET_PASSWORD>"
  CONTAINER = ALL;
```

If Oracle reports that the keystore is already open, continue.

## Step 5: Set the Keystore Configuration to FILE|HSM

The destination keystore comes first. With `FILE|HSM`, new master keys are created in the software keystore while Akeyless stays available to unwrap the existing keys.

```sql
ALTER SYSTEM SET TDE_CONFIGURATION="KEYSTORE_CONFIGURATION=FILE|HSM" SCOPE=BOTH SID='*';

SHOW PARAMETER tde_configuration
```

Do **not** set `FILE` alone at this point. `REVERSE MIGRATE` then fails with `ORA-28416`.

## Step 6: Reverse Migrate and Verify Every Container

```sql
ADMINISTER KEY MANAGEMENT SET ENCRYPTION KEY
  IDENTIFIED BY "<TDE_WALLET_PASSWORD>"
  FORCE KEYSTORE
  REVERSE MIGRATE USING "<HSM_CREDENTIAL>"
  WITH BACKUP;
```

**Expected:** `keystore altered.`

Now confirm that **every** container received a new software key. This is the go or no-go check before Akeyless leaves the configuration.

```sql
SELECT con_id, key_id, keystore_type, creation_time, activating_pdbname
  FROM v$encryption_keys
 WHERE creation_time >= TO_TIMESTAMP_TZ('<T0>', 'YYYY-MM-DD HH24:MI:SS TZH:TZM')
 ORDER BY con_id;

SELECT c.con_id, c.name
  FROM v$containers c
 WHERE c.name <> 'PDB$SEED'
   AND NOT EXISTS (
       SELECT 1 FROM v$encryption_keys k
        WHERE k.con_id = c.con_id
          AND k.creation_time >= TO_TIMESTAMP_TZ('<T0>', 'YYYY-MM-DD HH24:MI:SS TZH:TZM'));
```

**Expected:** the first query returns one new software keystore key per container. The second query returns **no rows**.

**If the second query lists a container,** stay on `FILE|HSM`, keep Akeyless reachable, open that PDB, and set its key:

```sql
ALTER PLUGGABLE DATABASE <PDB_NAME> OPEN;
ALTER SESSION SET CONTAINER = <PDB_NAME>;

ADMINISTER KEY MANAGEMENT SET KEY
  FORCE KEYSTORE
  IDENTIFIED BY "<TDE_WALLET_PASSWORD>"
  WITH BACKUP;

ALTER SESSION SET CONTAINER = CDB$ROOT;
```

Run both queries again until the second one returns no rows.

## Step 7: Set the Keystore Configuration to FILE

Continue only after step 6 passes.

```sql
ALTER SYSTEM SET TDE_CONFIGURATION="KEYSTORE_CONFIGURATION=FILE" SCOPE=BOTH SID='*';

SHOW PARAMETER tde_configuration
```

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  Oracle also supports leaving the configuration at `FILE|HSM`, with the software keystore as the primary and Akeyless as the secondary keystore. Choose `FILE` when the database must start without any dependency on Akeyless. Whichever you choose, keep the keys in Akeyless. See [After the Reverse Migration](#after-the-reverse-migration).
</Callout>

## Step 8: Replace the Auto-Login Keystore

The existing `cwallet.sso` was created before the reverse migration. It does not contain the new software keys. Under `FILE`, the instance needs an auto-login keystore built from the updated `ewallet.p12`, and it needs it before the next restart.

Copy the existing file aside and remove it, using the commands in [Replace the Auto-Login Keystore](https://docs.akeyless.io/docs/oracle-tde-migrate-file-wallet-to-akeyless#step-7-replace-the-auto-login-keystore) with a target name such as `cwallet.sso.pre_reverse`. Then create the new one:

```sql
ADMINISTER KEY MANAGEMENT CREATE AUTO_LOGIN KEYSTORE
  FROM KEYSTORE '<WALLET_ROOT>/tde'
  IDENTIFIED BY "<TDE_WALLET_PASSWORD>";
```

**Expected:** `keystore altered.` The wallet directory contains `ewallet.p12`, a new `cwallet.sso`, and the `ewallet_<timestamp>.p12` backup from step 6.

## Step 9: Restart, Open All PDBs, and Validate

**Oracle Restart and Oracle RAC**

```shell
srvctl stop database -db <DB_UNIQUE_NAME> -stopoption immediate
srvctl start database -db <DB_UNIQUE_NAME>
```

**Single instance without Oracle Restart**

```sql
SHUTDOWN IMMEDIATE;
STARTUP;
```

```sql
ALTER PLUGGABLE DATABASE ALL OPEN;

SELECT name, value FROM v$parameter
 WHERE name IN ('wallet_root', 'tde_configuration');

SELECT con_id, wrl_type, wrl_parameter, status, wallet_type, wallet_order, keystore_mode
  FROM v$encryption_wallet
 ORDER BY con_id, wrl_type;
```

| Check                                  | Expected                                                                                                           |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `tde_configuration`                    | `KEYSTORE_CONFIGURATION=FILE`                                                                                      |
| `FILE` or `ASM` row of every container | `STATUS` `OPEN`, `WALLET_TYPE` `AUTOLOGIN`                                                                         |
| `HSM` rows                             | May remain as `CLOSED`, `UNKNOWN`, `SECONDARY`. They are a leftover of the earlier configuration and are expected. |
| Reference data and decrypt check       | `PASS` in **every** PDB, including PDBs created while the database used Akeyless                                   |

Example for a database named `ORCL` with its wallet on ASM and one PDB (`CON_ID` 3). `CON_ID` 2 is `PDB$SEED`.

```text
CON_ID WRL_TYPE WRL_PARAMETER           STATUS  WALLET_TYPE WALLET_ORDER KEYSTORE_MODE
------ -------- ----------------------- ------- ----------- ------------ -------------
     1 ASM      +DATA/ORCL/WALLET/tde/  OPEN    AUTOLOGIN   PRIMARY      NONE
     1 HSM                              CLOSED  UNKNOWN     SECONDARY    NONE
     2 ASM                              OPEN    AUTOLOGIN   SINGLE       UNITED
     3 ASM                              OPEN    AUTOLOGIN   PRIMARY      UNITED
     3 HSM                              CLOSED  UNKNOWN     SECONDARY    UNITED
```

An open wallet does not prove that every tablespace key was wrapped again. Reading encrypted data does. Run the [Decrypt Check](https://docs.akeyless.io/docs/oracle-tde-migration-validation-troubleshooting#decrypt-check) in every PDB. `ORA-28365` or `ORA-28374` means a container has no usable key. Go to [Fallback and Rollback](https://docs.akeyless.io/docs/oracle-tde-migration-rollback#reverse-migration-stages).

## Step 10: Back Up the New Wallet

The new wallet pair is now the only wallet that can open the database. Copy it with the commands in [Wallet Files](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#1-wallet-files) into a directory such as `<BACKUP_DIR>/post_reverse_<YYYYMMDD>`, move the copy off the host, and take a new RMAN backup.

## Next Steps

* **Data Guard:** continue with [Reverse Migration with Data Guard](https://docs.akeyless.io/docs/oracle-tde-migration-data-guard#reverse-migration-with-data-guard). Do not touch a standby before it has applied the redo of step 6.
* **Isolated mode PDBs:** reverse migrate each one separately. See [Isolated Keystore Mode](https://docs.akeyless.io/docs/oracle-tde-migration-topologies#isolated-keystore-mode).

## After the Reverse Migration

| Topic                                       | What to do                                                                                                                                                                                 |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Keys in Akeyless                            | Keep them. Database backups, archived redo, and Data Pump exports created while the database used Akeyless still need them. Delete nothing until all of those have expired.                |
| Restoring a backup from the Akeyless period | Set `KEYSTORE_CONFIGURATION=FILE\|HSM` with Akeyless reachable, restore and recover, then set `FILE` again.                                                                                |
| Earlier wallet backups                      | Mark the pre-migration and Akeyless-period wallet sets as superseded so that nobody restores them onto the current database.                                                               |
| New wallet backup                           | Protect it like the HSM credentials. It opens the database without Akeyless.                                                                                                               |
| Library and `pkcs11.conf`                   | They can stay installed. With `FILE` they are not used at startup.                                                                                                                         |
| Migrating again later                       | Start again from [Prerequisites and Preparation](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites) with new backups. The leftover `HSM` rows do not block a new migration. |
