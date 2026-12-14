---
title: Migrate an Oracle TDE FILE Wallet to Akeyless
excerpt: >-
  Forward migration of existing Oracle TDE master keys from a software keystore
  to Akeyless, with pre-checks, validation, and fallback at each step.
deprecated: false
hidden: false
metadata:
  robots: index
---
This procedure moves the TDE master keys of an existing Oracle Database from its software keystore (FILE wallet) to Akeyless. Existing data is not re-encrypted, `WALLET_ROOT` does not change, and the FILE wallet stays in place as the auto-login companion of the Akeyless keystore.

The steps are written for a multitenant database in united keystore mode and apply unchanged to a single instance, Oracle Restart, and Oracle RAC. Read the pages that match your environment first:

* [Topologies and Variations](https://docs.akeyless.io/docs/oracle-tde-migration-topologies) for Oracle RAC, isolated mode PDBs, non-CDB databases, and wallet storage.
* [Data Guard](https://docs.akeyless.io/docs/oracle-tde-migration-data-guard) when the database has one or more standbys. This page is the **primary** part of that procedure.

<Callout icon="⚠️" theme="warn">
  ### **Warning:**

  Step 5 (`MIGRATE`) is the point of no return for a wallet-only rollback. After it succeeds, the way back is a [reverse migration](https://docs.akeyless.io/docs/oracle-tde-migrate-akeyless-to-file-wallet), which needs Akeyless to be reachable. Review [Do Not Run](https://docs.akeyless.io/docs/oracle-tde-migration-overview#do-not-run) before you start.
</Callout>

## Before You Begin

| Requirement                                                                                        | Reference                                                                                                       |
| -------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Library, `pkcs11.conf`, log directory, and connectivity in place on every database host            | [Prerequisites and Preparation](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites)               |
| Pre-check output saved and matching the expected values                                            | [Pre-Checks](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#pre-checks)                       |
| Wallet copies, keystore backup, PFILE, and RMAN backup taken and moved off the host                | [Take Backups](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#take-backups)                   |
| Every PDB open in `READ WRITE`                                                                     | Step 1                                                                                                          |
| A maintenance window for the restart in step 8                                                     | Steps 1 to 7 run online                                                                                         |
| A highly available Akeyless endpoint in `akeyless_url`                                             | [Plan for Availability](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#plan-for-availability) |
| With Data Guard: configuration healthy, redo apply paused on each standby for the migration window | [Data Guard](https://docs.akeyless.io/docs/oracle-tde-migration-data-guard#forward-migration-with-data-guard)   |

Run all SQL in `CDB$ROOT` as `SYSDBA` or `SYSKM`, on **one** instance of the **primary** database.

## Summary of Steps

| Step | Action                                      | Changes keys | Fallback if it fails                                                                     |
| ---- | ------------------------------------------- | ------------ | ---------------------------------------------------------------------------------------- |
| 1    | Record the starting state                   | No           | Nothing to undo                                                                          |
| 2    | Open the password-protected keystore        | No           | Nothing to undo                                                                          |
| 3    | Set `HSM\|FILE`                             | No           | Set `FILE` again                                                                         |
| 4    | Confirm that Oracle can reach Akeyless      | No           | Set `FILE` again                                                                         |
| 5    | `MIGRATE`                                   | **Yes**      | Before success: set `FILE`. After success: complete the procedure or reverse migrate     |
| 6    | Store the HSM credential in the FILE wallet | No           | Repeat the step                                                                          |
| 7    | Replace the auto-login keystore             | No           | Repeat the step. Do not restart until it succeeds                                        |
| 8    | Restart and open all PDBs                   | No           | See [Fallback and Rollback](https://docs.akeyless.io/docs/oracle-tde-migration-rollback) |
| 9    | Validate                                    | No           |                                                                                          |
| 10   | Back up the new state                       | No           |                                                                                          |

## Step 1: Record the Starting State

```sql
ALTER PLUGGABLE DATABASE ALL OPEN;
-- Oracle RAC: ALTER PLUGGABLE DATABASE ALL OPEN INSTANCES=ALL;

SELECT con_id, name, open_mode FROM v$containers ORDER BY con_id;

SELECT TO_CHAR(SYSTIMESTAMP, 'YYYY-MM-DD HH24:MI:SS TZH:TZM') AS t0 FROM dual;
```

Note the timestamp as `<T0>`. It identifies the keys this migration creates.

**Expected:** every PDB except `PDB$SEED` is `READ WRITE`. A PDB that stays closed is not migrated.

## Step 2: Open the Password-Protected Keystore

An auto-login keystore cannot be used for a migration. Open the password-protected keystore in all containers.

```sql
ADMINISTER KEY MANAGEMENT SET KEYSTORE OPEN
  FORCE KEYSTORE
  IDENTIFIED BY "<TDE_WALLET_PASSWORD>"
  CONTAINER = ALL;

SELECT con_id, wrl_type, status, wallet_type
  FROM v$encryption_wallet
 ORDER BY con_id;
```

**Expected:** `keystore altered.` and `STATUS` `OPEN` for every container. If Oracle reports that the keystore is already open, continue.

## Step 3: Set the Keystore Configuration to HSM|FILE

```sql
ALTER SYSTEM SET TDE_CONFIGURATION="KEYSTORE_CONFIGURATION=HSM|FILE" SCOPE=BOTH SID='*';

SELECT name, value FROM v$parameter
 WHERE name IN ('wallet_root', 'tde_configuration');
```

**Expected:**

* `tde_configuration` is `KEYSTORE_CONFIGURATION=HSM|FILE`.
* `wallet_root` is unchanged. **Stop** if it differs from the value you recorded in the pre-checks.

This step changes a parameter only. No key has moved. To go back from here, see [Stage F1](https://docs.akeyless.io/docs/oracle-tde-migration-rollback#stage-f1-hsmfile-is-set-migrate-has-not-succeeded).

## Step 4: Confirm That Oracle Can Reach Akeyless

Query the wallet view. With `HSM|FILE` set, Oracle loads the PKCS#11 library and adds an `HSM` row for each container.

```sql
SELECT con_id, wrl_type, status, wallet_type, wallet_order
  FROM v$encryption_wallet
 ORDER BY con_id, wrl_type;
```

**Expected:** two rows per container. The `FILE` or `ASM` row is `OPEN`. The `HSM` row is `CLOSED` or `OPEN_NO_MASTER_KEY`, because Akeyless does not hold a master key for this database yet.

Check the library log on the host:

```shell
tail -n 50 /logs/pkcs11.log
```

The log must not contain library load errors or connection errors. If the `HSM` row is missing, Oracle did not find the PKCS#11 library. Resolve this before you continue. See [Validation and Troubleshooting](https://docs.akeyless.io/docs/oracle-tde-migration-validation-troubleshooting#troubleshooting).

## Step 5: Migrate the Master Keys

```sql
ADMINISTER KEY MANAGEMENT SET ENCRYPTION KEY
  IDENTIFIED BY "<HSM_CREDENTIAL>"
  FORCE KEYSTORE
  MIGRATE USING "<TDE_WALLET_PASSWORD>"
  WITH BACKUP;
```

Oracle creates a new master key in Akeyless, unwraps the tablespace keys and table keys with the software master key, and wraps them again with the new key. `WITH BACKUP` writes an `ewallet_<timestamp>.p12` copy next to `ewallet.p12` first. No restart is needed for the statement to take effect.

**Expected:** `keystore altered.`

Run the go or no-go checks:

```sql
SELECT con_id, wrl_type, status, wallet_type, wallet_order
  FROM v$encryption_wallet
 ORDER BY con_id, wrl_type;

SELECT con_id, key_id, keystore_type, creation_time, activating_pdbname
  FROM v$encryption_keys
 WHERE creation_time >= TO_TIMESTAMP_TZ('<T0>', 'YYYY-MM-DD HH24:MI:SS TZH:TZM')
 ORDER BY con_id;
```

| Check                                  | Expected                                                                                |
| -------------------------------------- | --------------------------------------------------------------------------------------- |
| `HSM` row of every container           | `STATUS` `OPEN`, `WALLET_ORDER` `PRIMARY`                                               |
| `FILE` or `ASM` row of every container | `STATUS` `OPEN`, `WALLET_ORDER` `SECONDARY`                                             |
| Keys created since `<T0>`              | When the view returns rows, the newest key of each container has an HSM `KEYSTORE_TYPE` |
| Akeyless                               | New key items exist under `base_item_path`, created at the time of the statement        |
| `/logs/pkcs11.log`                     | `GO_Login Done`, no errors                                                              |

**If a container shows&#x20;**`OPEN_NO_MASTER_KEY`**&#x20;on its&#x20;**`HSM`**&#x20;row,** it was not open during the migration and has no master key in Akeyless. Stay on `HSM|FILE`, open the PDB, and set its key. Oracle unwraps with the software key from the secondary keystore and wraps with a new key in Akeyless.

```sql
ALTER PLUGGABLE DATABASE <PDB_NAME> OPEN;
ALTER SESSION SET CONTAINER = <PDB_NAME>;

ADMINISTER KEY MANAGEMENT SET KEY
  FORCE KEYSTORE
  IDENTIFIED BY "<HSM_CREDENTIAL>";

ALTER SESSION SET CONTAINER = CDB$ROOT;
```

**If the statement fails:**

* An incorrect password or PIN error for the HSM means that the library could not authenticate to Akeyless. Check `/logs/pkcs11.log`, `pkcs11.conf`, and the Access Role, then run the same statement again.
* `ORA-28416` means that `TDE_CONFIGURATION` is not `HSM|FILE`. Repeat step 3.
* For any other error, determine whether keys were created before you decide how to continue. See [Stage F2](https://docs.akeyless.io/docs/oracle-tde-migration-rollback#stage-f2-migrate-failed-or-its-result-is-unclear).

## Step 6: Store the HSM Credential in the FILE Wallet

At startup nobody types the HSM credential. Oracle reads it from the secret `HSM_PASSWORD` in the software keystore.

```sql
ADMINISTER KEY MANAGEMENT ADD SECRET '<HSM_CREDENTIAL>'
  FOR CLIENT 'HSM_PASSWORD'
  FORCE KEYSTORE
  IDENTIFIED BY "<TDE_WALLET_PASSWORD>"
  WITH BACKUP;

SELECT client, keystore_type, con_id FROM v$client_secrets;
```

**Expected:** `keystore altered.` and a row for client `HSM_PASSWORD`.

If the wallet already contains this secret from an earlier migration, `ADD SECRET` fails because the client exists. Run the same statement with `UPDATE SECRET` instead of `ADD SECRET`.

## Step 7: Replace the Auto-Login Keystore

The existing `cwallet.sso` was created from the wallet as it was before the migration. It does not contain the `HSM_PASSWORD` secret, and Oracle does not overwrite an existing auto-login keystore (`ORA-46630`). Copy the file aside, remove it, and create a new one.

**Wallet on a file system**

```shell
mkdir -p <BACKUP_DIR>/sso_replaced && chmod 700 <BACKUP_DIR>/sso_replaced
cp -p <WALLET_ROOT>/tde/cwallet.sso <BACKUP_DIR>/sso_replaced/cwallet.sso.pre_migrate
ls -l <BACKUP_DIR>/sso_replaced/cwallet.sso.pre_migrate
rm <WALLET_ROOT>/tde/cwallet.sso
```

**Wallet on ASM**

```shell
export ORACLE_SID=+ASM
export ORACLE_HOME=<GRID_HOME>
export PATH=$ORACLE_HOME/bin:$PATH

mkdir -p <BACKUP_DIR>/sso_replaced && chmod 700 <BACKUP_DIR>/sso_replaced
asmcmd cp <WALLET_ROOT>/tde/cwallet.sso <BACKUP_DIR>/sso_replaced/cwallet.sso.pre_migrate
ls -l <BACKUP_DIR>/sso_replaced/cwallet.sso.pre_migrate
asmcmd rm <WALLET_ROOT>/tde/cwallet.sso
```

ASM has no rename command. Copy the file out, confirm the copy exists and is not empty, then remove the original.

Create the new auto-login keystore:

```sql
ADMINISTER KEY MANAGEMENT CREATE AUTO_LOGIN KEYSTORE
  FROM KEYSTORE '<WALLET_ROOT>/tde'
  IDENTIFIED BY "<TDE_WALLET_PASSWORD>";
```

**Expected:** `keystore altered.` and a new `cwallet.sso` in `<WALLET_ROOT>/tde`.

<Callout icon="⚠️" theme="warn">
  ### **Warning:**

  Do not restart the database between removing `cwallet.sso` and creating the new one. Do not repeat step 5 or step 6 to fix an auto-login error. Do not use `CREATE LOCAL AUTO_LOGIN KEYSTORE` when the wallet is shared by Oracle RAC instances or copied to standby hosts.
</Callout>

If the database did not use auto-login before the migration, the directory has no `cwallet.sso` to remove. Create the auto-login keystore anyway. Without it, the HSM keystore must be opened manually after every startup.

## Step 8: Restart and Open All PDBs

Oracle does not require a restart to complete the migration. Restart anyway: it is the only proof that the database opens both keystores unattended.

Review `/logs/pkcs11.log` for errors first. Then restart.

**Oracle Restart and Oracle RAC**

```shell
srvctl stop database -db <DB_UNIQUE_NAME> -stopoption immediate
srvctl start database -db <DB_UNIQUE_NAME>
srvctl status database -db <DB_UNIQUE_NAME>
```

On Oracle RAC you can restart one instance at a time instead. See [Oracle RAC](https://docs.akeyless.io/docs/oracle-tde-migration-topologies#oracle-rac).

**Single instance without Oracle Restart**

```sql
SHUTDOWN IMMEDIATE;
STARTUP;
```

Then open the PDBs, unless their state is saved:

```sql
ALTER PLUGGABLE DATABASE ALL OPEN;
SELECT con_id, name, open_mode FROM v$containers ORDER BY con_id;
```

## Step 9: Validate

```sql
SELECT name, value FROM v$parameter
 WHERE name IN ('wallet_root', 'tde_configuration');

SELECT con_id, wrl_type, wrl_parameter, status, wallet_type, wallet_order, keystore_mode
  FROM v$encryption_wallet
 ORDER BY con_id, wrl_type;
```

| Check                        | Expected                                                                        |
| ---------------------------- | ------------------------------------------------------------------------------- |
| `wallet_root`                | Unchanged                                                                       |
| `tde_configuration`          | `KEYSTORE_CONFIGURATION=HSM\|FILE`                                              |
| `HSM` row of every container | `STATUS` `OPEN`, opened without a password prompt                               |
| `FILE` or `ASM` row          | `STATUS` `OPEN`, `WALLET_TYPE` `AUTOLOGIN`                                      |
| Every PDB                    | `READ WRITE`                                                                    |
| Reference data in every PDB  | Same rows as before the migration                                               |
| Decrypt check in every PDB   | `PASS`                                                                          |
| `/logs/pkcs11.log`           | New `GO_Login Done` entries after the restart, no authentication or load errors |

Read the reference data and run the decrypt check in every PDB. See [Decrypt Check](https://docs.akeyless.io/docs/oracle-tde-migration-validation-troubleshooting#decrypt-check).

```sql
ALTER SESSION SET CONTAINER = <PDB_NAME>;
SELECT * FROM system.tde_migration_check ORDER BY id;
ALTER SESSION SET CONTAINER = CDB$ROOT;
```

`ORA-28365` or `ORA-28374` at this point means the database cannot reach a master key. Do not copy wallets to any standby. Go to [Fallback and Rollback](https://docs.akeyless.io/docs/oracle-tde-migration-rollback#stage-f3-migrate-succeeded-a-later-step-failed).

## Step 10: Back Up the New State

The wallet pair changed in steps 5 to 7. Take a new copy and label it as the post-migration set. Use the commands in [Wallet Files](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#1-wallet-files) with a directory such as `<BACKUP_DIR>/post_migrate_<YYYYMMDD>`, then take a new RMAN backup.

Keep the pre-migration set. Mark it clearly as valid only together with a database backup from before the migration.

## Next Steps

* **Data Guard:** continue with [Configure Each Standby](https://docs.akeyless.io/docs/oracle-tde-migration-data-guard#step-3-configure-each-standby). The standbys cannot apply redo correctly until they have the new wallet pair.
* **Oracle RAC:** confirm the result on every instance. See [Oracle RAC](https://docs.akeyless.io/docs/oracle-tde-migration-topologies#oracle-rac).
* **Isolated mode PDBs:** migrate each one separately. See [Isolated Keystore Mode](https://docs.akeyless.io/docs/oracle-tde-migration-topologies#isolated-keystore-mode).

## After the Migration

| Topic                              | What to do                                                                                                                                                                                                                                                                                                                                                                                  |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Wallet files                       | Keep `ewallet.p12` and `cwallet.sso` in `<WALLET_ROOT>/tde`. They are required at every startup. Include them in your regular wallet backup.                                                                                                                                                                                                                                                |
| Akeyless availability              | The database needs Akeyless when it starts, when it opens a keystore, and for a heartbeat every three seconds. If the heartbeat fails, Oracle closes the keystore. See [Plan for Availability](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#plan-for-availability).                                                                                                     |
| Auditing                           | Review key usage in the Akeyless [Audit Logs](https://docs.akeyless.io/docs/audit-logs), filtered by the Access ID in `pkcs11.conf`.                                                                                                                                                                                                                                                        |
| New PDBs                           | A PDB created after the migration needs its own master key. Open it, switch to it, and run `ADMINISTER KEY MANAGEMENT SET KEY FORCE KEYSTORE IDENTIFIED BY "<HSM_CREDENTIAL>";`.                                                                                                                                                                                                            |
| Key rotation                       | `ADMINISTER KEY MANAGEMENT SET KEY FORCE KEYSTORE IDENTIFIED BY "<HSM_CREDENTIAL>" CONTAINER = ALL;` creates new master keys in Akeyless. Earlier keys stay in Akeyless and must not be deleted. See [Oracle: Setting or Rotating the TDE Master Encryption Key](https://docs.oracle.com/en/database/oracle/oracle-database/19/asoag/managing-keystore-and-tde-master-encryption-key.html). |
| Backups taken before the migration | Restoring them needs the software keys in `ewallet.p12`. This is one more reason never to delete the wallet.                                                                                                                                                                                                                                                                                |
| Going back                         | Follow [Migrate from Akeyless Back to a FILE Wallet](https://docs.akeyless.io/docs/oracle-tde-migrate-akeyless-to-file-wallet).                                                                                                                                                                                                                                                             |
