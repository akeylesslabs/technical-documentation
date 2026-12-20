---
title: Topologies and Variations
excerpt: >-
  How the Oracle TDE migration procedures with Akeyless apply to single
  instance, Oracle Restart, Oracle RAC, ASM and file system wallets, united and
  isolated keystore mode, and auto-login keystores.
deprecated: false
hidden: false
metadata:
  robots: index
---
The [forward migration](https://docs.akeyless.io/docs/oracle-tde-migrate-file-wallet-to-akeyless) and the [reverse migration](https://docs.akeyless.io/docs/oracle-tde-migrate-akeyless-to-file-wallet) use the same SQL in every topology. This page describes what differs: where each step runs, how wallet files are handled, and how the database is restarted. For standby databases, see [Data Guard](https://docs.akeyless.io/docs/oracle-tde-migration-data-guard).

## At a Glance

| Topology        | Run the SQL on | Wallet files                                  | Library and `pkcs11.conf` | Restart with                                       |
| --------------- | -------------- | --------------------------------------------- | ------------------------- | -------------------------------------------------- |
| Single instance | The instance   | Local file system or ASM                      | The host                  | SQL\*Plus                                          |
| Oracle Restart  | The instance   | Usually ASM                                   | The host                  | `srvctl`                                           |
| Oracle RAC      | One instance   | Shared: ASM or Oracle ACFS                    | Every node                | `srvctl`, whole database or one instance at a time |
| Data Guard      | The primary    | One copy per database, copied to each standby | Every host                | Each database separately                           |

## Single Instance

Follow the procedures as written. The wallet is usually on a local file system under `<WALLET_ROOT>/tde`. Use the file system commands for wallet copies and for replacing `cwallet.sso`, and restart with SQL\*Plus:

```sql
SHUTDOWN IMMEDIATE;
STARTUP;
ALTER PLUGGABLE DATABASE ALL OPEN;
```

## Oracle Restart

Follow the procedures as written. The differences from a plain single instance are:

* Restart the database with `srvctl`, so that Oracle Restart keeps the correct state.

  ```shell
  srvctl stop database -db <DB_UNIQUE_NAME> -stopoption immediate
  srvctl start database -db <DB_UNIQUE_NAME>
  ```

* When the wallet is on ASM, use `asmcmd` with the Grid Infrastructure environment for every file operation. See [Wallet on ASM or on a File System](#wallet-on-asm-or-on-a-file-system).

* The instance is started by Oracle Restart and does not inherit your shell environment. If you use `AKEYLESS_PKCS11_CONFIG_PATH`, set it with `srvctl setenv database`.

## Oracle RAC

Oracle requires that all instances of an Oracle RAC database share one software keystore. Wallets that are local to each node are not supported. The shared location is an ASM disk group or Oracle ACFS, and `WALLET_ROOT` and `TDE_CONFIGURATION` have the same value on every instance.

### Preparation

* Confirm that the wallet is shared and that every instance reports it open.

  ```sql
  SELECT inst_id, con_id, wrl_type, wrl_parameter, status, wallet_type
    FROM gv$encryption_wallet
   ORDER BY inst_id, con_id, wrl_type;
  ```

  If the nodes use separate local wallets, move to a shared wallet by following the Oracle documentation before you migrate.

* Install `libakeyless.so`, `pkcs11.conf`, and the log directory on **every node**, at the same paths, with the same library version and the same `base_item_path`. See [Prerequisites and Preparation](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites). Verify connectivity to Akeyless from every node.

* Confirm that the auto-login keystore is not a local auto-login keystore. `WALLET_TYPE` must be `AUTOLOGIN`, not `LOCAL_AUTOLOGIN`. A local auto-login keystore opens only on the node where it was created.

### Migration

* Run each `ALTER SYSTEM` statement with `SID='*'`, as shown in the procedures.
* Run each `ADMINISTER KEY MANAGEMENT` statement **once, on one instance**. Oracle synchronizes the keystore state to the other instances. Do not repeat `MIGRATE`, `REVERSE MIGRATE`, or `ADD SECRET` on another instance.
* Open the PDBs on all instances before the migration statement: `ALTER PLUGGABLE DATABASE ALL OPEN INSTANCES=ALL;`.
* Because the wallet is shared, replace `cwallet.sso` once. There is nothing to copy between nodes.
* Create the new auto-login keystore with `CREATE AUTO_LOGIN KEYSTORE`, never with `CREATE LOCAL AUTO_LOGIN KEYSTORE`.

> ℹ️ **Note:**
>
> If you prefer to change the keystore with a single instance running, stop the other instances before step 2 of the procedure and start them again with the restart that follows the migration statement: step 8 of the forward migration, step 9 of the reverse migration. The steps themselves do not change.

### Restart and Validation

Restart the whole database, or restart one instance at a time to keep the service available:

```shell
srvctl stop instance -db <DB_UNIQUE_NAME> -instance <INSTANCE_NAME> -stopoption immediate
srvctl start instance -db <DB_UNIQUE_NAME> -instance <INSTANCE_NAME>
```

After each instance starts, confirm that it opened the keystores on its own:

```sql
SELECT inst_id, con_id, wrl_type, status, wallet_type, wallet_order
  FROM gv$encryption_wallet
 ORDER BY inst_id, con_id, wrl_type;
```

**Expected after a forward migration:** on every `INST_ID`, the `HSM` rows are `OPEN` and the `FILE` or `ASM` rows are `OPEN` with `WALLET_TYPE` `AUTOLOGIN`. Check `/logs/pkcs11.log` on every node. An instance that cannot open the `HSM` keystore usually has a missing library, a different `pkcs11.conf`, or no network path to Akeyless on that node.

## Wallet on ASM or on a File System

The SQL is identical. Only the path syntax and the file commands differ.

| Task                                | File system                                     | ASM                                                                                  |
| ----------------------------------- | ----------------------------------------------- | ------------------------------------------------------------------------------------ |
| `WALLET_ROOT` example               | `/u01/app/oracle/admin/<DB_UNIQUE_NAME>/wallet` | `+DATA/<DB_UNIQUE_NAME>/WALLET`                                                      |
| `WRL_TYPE` in `V$ENCRYPTION_WALLET` | `FILE`                                          | `ASM`                                                                                |
| List the wallet                     | `ls -l <WALLET_ROOT>/tde/`                      | `asmcmd ls -l <WALLET_ROOT>/tde/`                                                    |
| Copy for backup                     | `cp -p`                                         | `asmcmd cp <ASM path> <OS path>`                                                     |
| Move `cwallet.sso` aside            | `cp -p`, verify, then `rm`                      | `asmcmd cp` to an OS path, verify, then `asmcmd rm`                                  |
| Copy to another host                | `scp` directly                                  | `asmcmd cp` to a staging directory, `scp`, then `asmcmd cp` into the target ASM path |
| Path in `FROM KEYSTORE '...'`       | The directory path                              | The ASM path, for example `'+DATA/<DB_UNIQUE_NAME>/WALLET/tde'`                      |

Points to remember for ASM:

* An ASM path starts with `+`. It is not visible to `ls`, `cp`, `mv`, or `scp`. Run `asmcmd` with the Grid Infrastructure environment:

  ```shell
  export ORACLE_SID=+ASM          # +ASM1, +ASM2, ... on Oracle RAC
  export ORACLE_HOME=<GRID_HOME>
  export PATH=$ORACLE_HOME/bin:$PATH
  ```

* ASM has no rename. To replace a file, copy it out, confirm the copy, and remove the original.

* Each database in a Data Guard configuration has its own ASM storage and its own wallet path, which contains its own `db_unique_name`. Never assume the path of the primary on a standby.

* Only the wallet can be on ASM. `libakeyless.so`, `pkcs11.conf`, and the library log are always on the local file system of each host.

### Changing WALLET_ROOT

A migration does not require a new wallet location, and changing `WALLET_ROOT` is not part of any procedure. If you must move the wallet for another reason, do it as a separate change, before the migration, and **copy** the existing wallet:

1. Create `<NEW_WALLET_ROOT>/tde` and copy `ewallet.p12` and `cwallet.sso` into it. Do not run `CREATE KEYSTORE`.

2. Set the parameter and restart. `WALLET_ROOT` is a static parameter.

   ```sql
   ALTER SYSTEM SET WALLET_ROOT='<NEW_WALLET_ROOT>' SCOPE=SPFILE SID='*';
   ```

3. After the restart, confirm that `V$ENCRYPTION_WALLET` shows the new location with `STATUS` `OPEN` and that encrypted data is readable. Only then start the migration.

## Multitenant: United Keystore Mode

United mode is the default. `CDB$ROOT` and all united mode PDBs share one keystore in `<WALLET_ROOT>/tde`, and each container has its own master key inside it.

* Run `MIGRATE`, `REVERSE MIGRATE`, `ADD SECRET`, keystore backups, and auto-login creation in `CDB$ROOT`. Oracle does not allow these operations from inside a united mode PDB.
* Open every PDB in `READ WRITE` first. A PDB that is closed during the statement keeps its old master key and must be handled individually, as described in the go or no-go check of each procedure.
* `PDB$SEED` is not migrated and does not need a key.
* Use `CONTAINER = ALL` when you open the keystore.

After a forward migration:

| Operation                                         | What is needed                                                                                                                                                                                           |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Create a new PDB                                  | Open it, switch to it, and run `ADMINISTER KEY MANAGEMENT SET KEY FORCE KEYSTORE IDENTIFIED BY "<HSM_CREDENTIAL>";`. Its master key is created in Akeyless.                                              |
| Clone a PDB in the same CDB                       | The clone can read its data with the source key. Give it its own key with the same `SET KEY` statement.                                                                                                  |
| Unplug and plug into another CDB, or remote clone | The target CDB must use Akeyless with the same `base_item_path` and an Access Role that can read the keys. Follow the Oracle documentation for plugging in a PDB whose keys are in an external keystore. |

A PDB that was created while the database used Akeyless has no software key at all. To bring such a database back to a FILE wallet, always use the [reverse migration](https://docs.akeyless.io/docs/oracle-tde-migrate-akeyless-to-file-wallet).

## Isolated Keystore Mode

A PDB in isolated mode has its own keystore, its own keystore password, and its own `TDE_CONFIGURATION`. Its wallet is in `<WALLET_ROOT>/<PDB_GUID>/tde`.

```sql
SELECT p.con_id, p.name, p.guid, w.keystore_mode, w.wrl_type, w.status
  FROM v$pdbs p
  JOIN v$encryption_wallet w ON w.con_id = p.con_id
 ORDER BY p.con_id, w.wrl_type;
```

Rules for isolated mode:

* A database loads one PKCS#11 library, so every container that uses an external keystore uses Akeyless with the same `pkcs11.conf`.
* The migration of `CDB$ROOT` does not migrate an isolated mode PDB. Migrate each isolated PDB separately, from inside that PDB.
* Migrate `CDB$ROOT` and the united mode PDBs first. For a reverse migration, handle the isolated PDBs first and `CDB$ROOT` last.
* An isolated PDB can stay on its FILE wallet while `CDB$ROOT` uses Akeyless.
* Back up the wallet directory of each isolated PDB in addition to `<WALLET_ROOT>/tde`.

### Forward Migration of an Isolated PDB

The order is the same as for `CDB$ROOT`: store the HSM credential and recreate the auto-login keystore first, while the configuration of the PDB is still `FILE`, then migrate.

```sql
ALTER SESSION SET CONTAINER = <PDB_NAME>;

ADMINISTER KEY MANAGEMENT SET KEYSTORE OPEN
  FORCE KEYSTORE
  IDENTIFIED BY "<PDB_WALLET_PASSWORD>";

ADMINISTER KEY MANAGEMENT ADD SECRET '<HSM_CREDENTIAL>'
  FOR CLIENT 'HSM_PASSWORD'
  FORCE KEYSTORE
  IDENTIFIED BY "<PDB_WALLET_PASSWORD>"
  WITH BACKUP;
```

Copy `<WALLET_ROOT>/<PDB_GUID>/tde/cwallet.sso` aside and remove it, then:

```sql
ADMINISTER KEY MANAGEMENT CREATE AUTO_LOGIN KEYSTORE
  FROM KEYSTORE '<WALLET_ROOT>/<PDB_GUID>/tde'
  IDENTIFIED BY "<PDB_WALLET_PASSWORD>";

ALTER SYSTEM SET TDE_CONFIGURATION="KEYSTORE_CONFIGURATION=HSM|FILE" SCOPE=BOTH;

ADMINISTER KEY MANAGEMENT SET ENCRYPTION KEY
  IDENTIFIED BY "<HSM_CREDENTIAL>"
  FORCE KEYSTORE
  MIGRATE USING "<PDB_WALLET_PASSWORD>"
  WITH BACKUP;

ALTER SESSION SET CONTAINER = CDB$ROOT;
ALTER PLUGGABLE DATABASE <PDB_NAME> CLOSE IMMEDIATE;
ALTER PLUGGABLE DATABASE <PDB_NAME> OPEN;
```

**Expected:** inside the PDB, the `HSM` row is `OPEN` after the PDB reopens, and the reference data is readable.

### Reverse Migration of an Isolated PDB

```sql
ALTER SESSION SET CONTAINER = <PDB_NAME>;

ADMINISTER KEY MANAGEMENT SET KEYSTORE OPEN
  FORCE KEYSTORE
  IDENTIFIED BY "<PDB_WALLET_PASSWORD>";

ALTER SYSTEM SET TDE_CONFIGURATION="KEYSTORE_CONFIGURATION=FILE|HSM" SCOPE=BOTH;

ADMINISTER KEY MANAGEMENT SET ENCRYPTION KEY
  IDENTIFIED BY "<PDB_WALLET_PASSWORD>"
  FORCE KEYSTORE
  REVERSE MIGRATE USING "<HSM_CREDENTIAL>"
  WITH BACKUP;

SELECT key_id, keystore_type, creation_time FROM v$encryption_keys ORDER BY creation_time;

ALTER SYSTEM SET TDE_CONFIGURATION="KEYSTORE_CONFIGURATION=FILE" SCOPE=BOTH;
```

Replace the auto-login keystore of the PDB in `<WALLET_ROOT>/<PDB_GUID>/tde` as above, close and reopen the PDB, and validate.

### Uniting a PDB Before the Migration

To avoid per-PDB handling, you can move an isolated PDB back to united mode before the migration. Run the statement inside the PDB:

```sql
ADMINISTER KEY MANAGEMENT UNITE KEYSTORE
  IDENTIFIED BY "<PDB_WALLET_PASSWORD>"
  WITH ROOT KEYSTORE
  FORCE KEYSTORE
  IDENTIFIED BY "<TDE_WALLET_PASSWORD>"
  WITH BACKUP;

SELECT keystore_mode FROM v$encryption_wallet;
```

**Expected:** `UNITED`. Oracle moves the master keys of the PDB into the keystore of `CDB$ROOT`. Client secrets are not moved. Take a new wallet backup afterwards.

With Data Guard, an isolated PDB needs its wallet directory and its `TDE_CONFIGURATION` on every standby as well. See [Isolated Mode PDBs on a Standby](https://docs.akeyless.io/docs/oracle-tde-migration-data-guard#isolated-mode-pdbs-on-a-standby).

## Non-CDB Databases

Oracle Database 19c supports the non-CDB architecture. The procedures apply with two changes:

* Omit the `CONTAINER` clause from every statement.
* There is one master key, so the per-container checks reduce to a single row.

## Auto-Login Keystore Handling

`cwallet.sso` is the auto-login keystore. It is created from `ewallet.p12` and lets the instance open its keystores at startup without a password.

| State                              | What `cwallet.sso` does                                                                       |
| ---------------------------------- | --------------------------------------------------------------------------------------------- |
| FILE wallet                        | Opens the software master keys.                                                               |
| Akeyless (`HSM\|FILE`)             | Supplies the `HSM_PASSWORD` secret, so that Oracle can open the Akeyless keystore unattended. |
| After a reverse migration (`FILE`) | Opens the new software master keys.                                                           |

### The HSM Credential Secret

Oracle reads the credential for the external keystore from a client secret named `HSM_PASSWORD` in the software keystore. Add the secret once, **before** `MIGRATE`, while `TDE_CONFIGURATION` is still `FILE`:

```sql
ADMINISTER KEY MANAGEMENT ADD SECRET '<HSM_CREDENTIAL>'
  FOR CLIENT 'HSM_PASSWORD'
  FORCE KEYSTORE
  IDENTIFIED BY "<TDE_WALLET_PASSWORD>"
  WITH BACKUP;
```

After `MIGRATE`, the same statement fails with `ORA-46627`, and the database cannot open its keystores unattended. See [Stage F3](https://docs.akeyless.io/docs/oracle-tde-migration-rollback#stage-f3-migrate-succeeded-a-later-step-failed).

To list the secrets in the keystore while the configuration is `FILE`:

```sql
SELECT client, keystore_type, con_id FROM v$client_secrets;
```

The view returns no rows while the Akeyless keystore is open. The value itself is not validated by the Akeyless library. See [The HSM Credential](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#the-hsm-credential).

### When to Replace cwallet.sso

Replace the auto-login keystore at these points, and before the next restart:

* After `ADD SECRET`, before `MIGRATE`
* After `REVERSE MIGRATE`, once `FILE` is set
* After a change of the software keystore password

Oracle does not overwrite an existing auto-login keystore with `CREATE AUTO_LOGIN KEYSTORE`. The statement fails with `ORA-46630` while a `cwallet.sso` is present. Always copy the existing file aside first, confirm the copy, remove the original, and then create the new one. The commands are in [Replace the Auto-Login Keystore](https://docs.akeyless.io/docs/oracle-tde-migrate-file-wallet-to-akeyless#step-4-replace-the-auto-login-keystore).

Oracle itself rewrites `cwallet.sso` during `MIGRATE` and `REVERSE MIGRATE` and keeps a `cwallet_<timestamp>.sso` copy next to it. You do not need to recreate the file after `MIGRATE`.

### Auto-Login or Local Auto-Login

| Type             | `WALLET_TYPE`     | Use                                                                                                             |
| ---------------- | ----------------- | --------------------------------------------------------------------------------------------------------------- |
| Auto-login       | `AUTOLOGIN`       | Opens on any host. Required when the wallet is shared by Oracle RAC instances or copied to Data Guard standbys. |
| Local auto-login | `LOCAL_AUTOLOGIN` | Opens only on the host where it was created. Suitable for a single host only.                                   |

If the database currently uses a local auto-login keystore and has Oracle RAC instances or standbys, create a regular auto-login keystore during the migration.

### Databases Without Auto-Login

A database that opens its software keystore manually can be migrated in the same way. Without an auto-login keystore, the Akeyless keystore must be opened after every startup:

```sql
ADMINISTER KEY MANAGEMENT SET KEYSTORE OPEN
  IDENTIFIED BY "<HSM_CREDENTIAL>"
  CONTAINER = ALL;
```

For unattended restarts, which Oracle RAC and Data Guard need, create the auto-login keystore as described in the procedure.