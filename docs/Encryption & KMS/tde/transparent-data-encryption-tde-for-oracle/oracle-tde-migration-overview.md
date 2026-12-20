---
title: Oracle TDE Keystore Migration
excerpt: >-
  Move the TDE master keys of an existing Oracle Database between a FILE wallet
  and Akeyless, in either direction, with a rollback path at every stage.
deprecated: false
hidden: false
metadata:
  robots: index
---
This guide set explains how to move the Transparent Data Encryption (TDE) master encryption keys of an **existing, already encrypted** Oracle Database between a software keystore (the FILE wallet, `ewallet.p12`) and Akeyless, which Oracle addresses as an external keystore (`HSM`) through the Akeyless PKCS#11 library `libakeyless.so`.

The procedures use only SQL and operating system commands. They do not depend on any script, tool, or environment-specific helper.

> ℹ️ **Note:**
>
> To configure TDE with Akeyless on a database that does **not** use TDE yet, see [TDE for Oracle](https://docs.akeyless.io/docs/transparent-data-encryption-tde-for-oracle). Do not run the steps of that guide on a database that already has a TDE wallet. See [Do Not Run](#do-not-run).

## Guides in This Set

| Guide | Use it to |
|---|---|
| [Prerequisites and Preparation](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites) | Configure Akeyless, install the PKCS#11 library, set permissions, run the pre-checks, and take the backups that every procedure relies on. |
| [Migrate a FILE Wallet to Akeyless](https://docs.akeyless.io/docs/oracle-tde-migrate-file-wallet-to-akeyless) | Forward migration: FILE wallet to Akeyless HSM. |
| [Migrate from Akeyless Back to a FILE Wallet](https://docs.akeyless.io/docs/oracle-tde-migrate-akeyless-to-file-wallet) | Reverse migration: Akeyless HSM to FILE wallet. |
| [Fallback and Rollback](https://docs.akeyless.io/docs/oracle-tde-migration-rollback) | Return to a known good state from any stage of either migration, including restoring from a wallet backup. |
| [Topologies and Variations](https://docs.akeyless.io/docs/oracle-tde-migration-topologies) | Apply the procedures to single instance, Oracle Restart, and Oracle RAC; to wallets on ASM or on a file system; to united and isolated keystore mode; and handle the auto-login keystore. |
| [Data Guard](https://docs.akeyless.io/docs/oracle-tde-migration-data-guard) | Decide what runs on the primary and on each standby, move the key files to the standbys, and plan switchovers. |
| [Validation and Troubleshooting](https://docs.akeyless.io/docs/oracle-tde-migration-validation-troubleshooting) | Validation queries with expected output for every state, and the errors you are most likely to meet. |

## Supported Environments

| Item              | Supported                                                                                                               |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Oracle Database | 19c and later (19c, 21c, 23ai, 26ai), with TDE already in use. Oracle Database 19c requires Release Update 19.5 or later. Akeyless recommends the current Release Update. |
| Platform          | Linux x86-64                                                                                                            |
| Deployment        | Single instance, Oracle Restart, Oracle RAC                                                                             |
| Disaster recovery | Oracle Data Guard, one or more physical standbys, with or without the broker                                            |
| Architecture      | Multitenant (CDB with one or more PDBs) in united or isolated keystore mode; non-CDB on 19c                             |
| Wallet storage    | Oracle ASM or a file system                                                                                             |
| Akeyless keys     | Distributed Fragments Cryptography (DFC) keys by default, or [Classic Keys](https://docs.akeyless.io/docs/classic-keys) |

The procedures use the `WALLET_ROOT` and `TDE_CONFIGURATION` parameters. `ENCRYPTION_WALLET_LOCATION` in `sqlnet.ora` is deprecated from Oracle Database 19c and is not used here.

## How the Integration Works

Oracle TDE uses a two-tier key hierarchy. Data is encrypted with tablespace keys and table keys, the data encryption keys (DEKs), that are stored inside the database. Those keys are wrapped by a **TDE master encryption key** (MEK), and each container (`CDB$ROOT` and every PDB) has its own master key. Only the master keys live outside the database, in a keystore.

|                      | FILE wallet                                | Akeyless HSM                                                                             |
| -------------------- | ------------------------------------------ | ---------------------------------------------------------------------------------------- |
| `TDE_CONFIGURATION`  | `KEYSTORE_CONFIGURATION=FILE`              | `KEYSTORE_CONFIGURATION=HSM\|FILE`                                                       |
| Master keys          | In `ewallet.p12` under `<WALLET_ROOT>/tde` | In Akeyless, under the `base_item_path` set in `pkcs11.conf`                             |
| Opened at startup by | `cwallet.sso` (auto-login keystore)        | `cwallet.sso`, which holds the HSM credential as the `HSM_PASSWORD` secret               |
| Runtime dependency   | Wallet files only                          | Wallet files, `libakeyless.so`, `pkcs11.conf`, and continuous network access to Akeyless |

A migration **does not re-encrypt data**. Oracle creates a new master key for each container in the target keystore, then unwraps every tablespace key and table key with the old master key and wraps it again with the new one. Both keystores must therefore be reachable while the migration statement runs.

Moving the master keys to Akeyless separates the keys from the data they protect. A copy of the data files, of a backup, or of the wallet directory no longer contains what is needed to read the data. Key access is granted by an Akeyless Access Role and every key operation is recorded in the [Audit Logs](https://docs.akeyless.io/docs/audit-logs). See [Why Manage TDE Keys Outside the Database](https://docs.akeyless.io/docs/tde#why-manage-tde-keys-outside-the-database).

After a forward migration the FILE wallet is still required. It keeps the retired software keys, which are needed to restore backups taken before the migration, and it carries the secret that lets the database open the Akeyless keystore without a prompt.

### When the Database Calls Akeyless

The database encrypts and decrypts data itself, with tablespace keys and table keys that it holds in memory once they are unwrapped. It calls Akeyless to wrap or unwrap those keys with a master key:

* When a keystore is opened, which includes every instance startup and every PDB open
* When a master key is created or rotated, and during `MIGRATE` and `REVERSE MIGRATE`
* When a new encrypted tablespace or a new encrypted column key is created
* Every three seconds, for the keystore heartbeat that Oracle runs against an external keystore

The speed of bulk encryption therefore does not depend on Akeyless, but the availability of the database does. When the heartbeat fails, Oracle closes the keystore, and encrypted data cannot be read or written until the keystore is open again. Plan the availability of the Akeyless endpoint before you migrate. See [Plan for Availability](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#plan-for-availability).

### How the Keys and Files Change

The table follows one database through a forward migration, the creation of a new PDB, and a reverse migration. `K` is a software master key, `H` is a master key in Akeyless, the number is the container, and `'` marks a key created by the reverse migration.

| Stage | `TDE_CONFIGURATION` | `ewallet.p12` | `cwallet.sso` | Akeyless |
|---|---|---|---|---|
| 1. FILE wallet | `FILE` | **v1**: K1, K2 active | **s1**: auto-login of v1 | No keys |
| 2. After forward migration | `HSM\|FILE` | **v2**: K1, K2 retired, plus the `HSM_PASSWORD` secret, which is stored before `MIGRATE` | **s2**: auto-login of v2, opens Akeyless | H1, H2 active |
| 3. New PDB created | `HSM\|FILE` | v2 unchanged | s2 unchanged | H1, H2, **H3** active |
| 4. During reverse migration | `FILE\|HSM` | **v3**: v2 plus K1', K2', K3' active | s2, now out of date | H1 to H3 used to unwrap, then retired |
| 5. After reverse migration | `FILE` | v3 | **s3**: auto-login of v3 | H1 to H3 retained. Needed only to restore backups from stages 2 to 4. |

Three wallet generations exist over the life of this database. A wallet backup can only open the database state of its own generation: v1 cannot decrypt a database that has been migrated, and v2 cannot open the database without Akeyless. Label every backup with the stage it belongs to.

## Rules That Apply to Every Procedure

1. **Keep `WALLET_ROOT` unchanged.** The existing wallet is the source of the migration. Changing the parameter hides it.
2. **Use `MIGRATE` and `REVERSE MIGRATE`, never a plain `SET KEY`,** to change keystore type.
3. **Set the keystore order first.** `HSM|FILE` before `MIGRATE`. `FILE|HSM` before `REVERSE MIGRATE`. The first value is the destination.
4. **Open every PDB** in `READ WRITE` before either migration statement. A closed PDB is not migrated.
5. **Run the migration statement once, on one instance, on the primary database.** Never on a standby. Other Oracle RAC instances and standbys follow through the shared wallet, redo, and file copies.
6. **Back up before each stage, and label the backup with its stage.** Copy the wallet files and take an RMAN backup. RMAN does not back up the wallet.
7. **Store the HSM credential and recreate `cwallet.sso` before `MIGRATE`.** Oracle rejects `ADD SECRET` after `MIGRATE`, and a database migrated without the secret cannot open its keystores unattended. After `REVERSE MIGRATE`, recreate `cwallet.sso` once `FILE` is set and before the next restart.
8. **Never delete keys in Akeyless or wallet files** while any backup that depends on them still exists.

## Do Not Run

The following actions orphan existing master keys or leave the database unable to open its encrypted data. None of them is part of any procedure in this guide set.

| Do not | Why |
|---|---|
| `ALTER SYSTEM SET WALLET_ROOT=...` to a new or empty location on a database that already uses TDE | The next startup looks for the wallet in the new location and no longer finds the existing master keys. |
| `ADMINISTER KEY MANAGEMENT CREATE KEYSTORE` in a new location | Creates an empty wallet that contains none of the existing keys. |
| Set `KEYSTORE_CONFIGURATION=HSM` and run `ADMINISTER KEY MANAGEMENT SET KEY` without `MIGRATE` | The FILE wallet is no longer part of the configuration, so the new master key in Akeyless is not linked to the existing tablespace keys. |
| Set `KEYSTORE_CONFIGURATION=FILE` alone to "go back" after a successful `MIGRATE` | This changes a parameter only. The tablespace keys are still wrapped by the master keys in Akeyless. Use [reverse migration](https://docs.akeyless.io/docs/oracle-tde-migrate-akeyless-to-file-wallet). |
| Run `MIGRATE` before the `HSM_PASSWORD` secret is stored and the auto-login keystore is recreated, or run `ADD SECRET` for `HSM_PASSWORD` after `MIGRATE` | After `MIGRATE` the statement fails with `ORA-46627`. With the HSM credential in place of the wallet password it returns `keystore altered.` and stores nothing. After the next restart every keystore is `CLOSED` until it is opened manually. |
| Set `KEYSTORE_CONFIGURATION=FILE` before `REVERSE MIGRATE` | The statement fails with `ORA-28416`. Set `FILE\|HSM` first. |
| Run `MIGRATE` or `REVERSE MIGRATE` on a standby database | A standby receives the result through redo and wallet copies. Running the statement there creates keys the primary does not know. |
| Set `KEYSTORE_CONFIGURATION=FILE\|HSM` to restore a backup from the Akeyless period after a reverse migration | The `HSM` rows stay `CLOSED` and `RECOVER` fails with `ORA-28374`. Use `HSM\|FILE`. See [Restore a Backup from the Akeyless Period](https://docs.akeyless.io/docs/oracle-tde-migrate-akeyless-to-file-wallet#restore-a-backup-from-the-akeyless-period). |
| Restore a pre-migration wallet onto a migrated database, or a post-migration wallet onto a reverse-migrated database | A wallet only matches the database state of its own generation. See [How the Keys and Files Change](#how-the-keys-and-files-change). |
| Move, rename, or delete `ewallet.p12`, or delete the `ewallet_<timestamp>.p12` backups Oracle writes next to it | `ewallet.p12` is updated in place by both migrations and stays in use afterwards. |
| Remove the live `cwallet.sso` without first copying it aside, or restart between removing it and recreating it | The database cannot open its keystores at startup without it. |
| Switch a standby to `FILE` before it has applied the redo of a reverse migration, or leave it on the old wallet | A standby needs both Akeyless and the new wallet to apply that redo. Otherwise redo apply stops with `ORA-28374`. See [Reverse Migration with Data Guard](https://docs.akeyless.io/docs/oracle-tde-migration-data-guard#reverse-migration-with-data-guard). |
| Delete the TDE key items in Akeyless, change `base_item_path`, or change the Akeyless account in `pkcs11.conf` after a migration | The library finds the master keys by path and tag. Without them the data cannot be decrypted. This also applies after a reverse migration, for as long as backups from the Akeyless period exist. |
| Perform a switchover or failover while a migration is in progress, or while redo apply is paused for it | The members are not in the same keystore state until the procedure is complete. |
| Run `chown -R` on the Oracle base or home directory when installing the library | Change ownership of the PKCS#11 library directory only. |
| Follow the [TDE for Oracle](https://docs.akeyless.io/docs/transparent-data-encryption-tde-for-oracle) setup guide on a database that already has a TDE wallet | It sets a new `WALLET_ROOT` and creates a new keystore. |

## Placeholders

Replace these placeholders in every command. Do not write real passwords into runbooks, tickets, or shell history.

| Placeholder | Meaning |
|---|---|
| `<WALLET_ROOT>` | Current value of the `wallet_root` parameter, for example `+DATA/<DB_UNIQUE_NAME>/WALLET` on ASM or `/u01/app/oracle/admin/<DB_UNIQUE_NAME>/wallet` on a file system. |
| `<WALLET_ROOT>/tde` | Directory that holds `ewallet.p12` and `cwallet.sso` for `CDB$ROOT` and united mode PDBs. |
| `<TDE_WALLET_PASSWORD>` | Password of the software keystore `ewallet.p12`. |
| `<HSM_CREDENTIAL>` | The value Oracle passes to the Akeyless PKCS#11 library when it opens the HSM keystore. See [The HSM Credential](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites#the-hsm-credential). |
| `<DB_UNIQUE_NAME>` | `db_unique_name` of the database you are working on. It differs between a primary and its standbys. |
| `<PDB_NAME>`, `<PDB_GUID>` | A pluggable database and its GUID from `V$PDBS`. |
| `<BACKUP_DIR>` | A protected local directory for wallet copies, outside the wallet location. |
| `<GRID_HOME>` | Grid Infrastructure home, used for `asmcmd`. |

## Oracle References

* [Managing the Keystore and the Master Encryption Key (19c)](https://docs.oracle.com/en/database/oracle/oracle-database/19/asoag/managing-keystore-and-tde-master-encryption-key.html)
* [Managing Keystores and TDE Master Encryption Keys in United Mode (19c)](https://docs.oracle.com/en/database/oracle/oracle-database/19/asoag/managing-keystores-encryption-keys-in-united-mode.html)
* [Managing Keystores and TDE Master Encryption Keys in Isolated Mode (19c)](https://docs.oracle.com/en/database/oracle/oracle-database/19/asoag/managing-keystores-encryption-keys-in-isolated-mode.html)
* [Using Transparent Data Encryption with Other Oracle Features (19c)](https://docs.oracle.com/en/database/oracle/oracle-database/19/asoag/using-transparent-data-encryption-with-other-oracle-features.html)
* [ADMINISTER KEY MANAGEMENT (19c SQL Language Reference)](https://docs.oracle.com/en/database/oracle/oracle-database/19/sqlrf/ADMINISTER-KEY-MANAGEMENT.html)