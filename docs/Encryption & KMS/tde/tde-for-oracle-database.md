---
title: TDE for Oracle Database
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
<Callout icon="ℹ️" theme="info">
  ### **Note:**

  This page has been replaced. Its content is now maintained in the guides below. Update your bookmarks.
</Callout>

| Topic                                                                                                                           | Current guide                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Introduction to TDE, key concepts, and benefits                                                                                 | [TDE](https://docs.akeyless.io/docs/tde)                                                                          |
| Installing the Akeyless PKCS#11 library and creating `pkcs11.conf`                                                              | [Prerequisites and Preparation](https://docs.akeyless.io/docs/oracle-tde-migration-prerequisites)                 |
| Configuring TDE with Akeyless on a database that does not use TDE yet, auto-login, and testing column and tablespace encryption | [TDE for Oracle](https://docs.akeyless.io/docs/transparent-data-encryption-tde-for-oracle)                        |
| Migrating a database with an existing file-based wallet                                                                         | [Oracle TDE Keystore Migration](https://docs.akeyless.io/docs/oracle-tde-migration-overview)                      |
| Key rotation and restoring backups                                                                                              | [TDE for Oracle, Operations](https://docs.akeyless.io/docs/transparent-data-encryption-tde-for-oracle#operations) |
| Troubleshooting                                                                                                                 | [Validation and Troubleshooting](https://docs.akeyless.io/docs/oracle-tde-migration-validation-troubleshooting)   |

<Callout icon="⚠️" theme="warn">
  ### **Warning:**

  Earlier versions of this page configured the wallet through `ENCRYPTION_WALLET_LOCATION` in `sqlnet.ora` and described migrating an existing wallet in two statements. Do not use those steps. `ENCRYPTION_WALLET_LOCATION` is deprecated from Oracle Database 19c, and an existing TDE wallet must be migrated with the full procedure in [Oracle TDE Keystore Migration](https://docs.akeyless.io/docs/oracle-tde-migration-overview).
</Callout>
