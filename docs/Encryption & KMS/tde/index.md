---
title: TDE
excerpt: Transparent Data Encryption (TDE)
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
slug: tde
---
Transparent Data Encryption (TDE) is a security feature that provides encryption of sensitive data stored in database tables and tablespaces. This ensures that the data at rest, that is, the data stored on disk, is protected from unauthorized access. The primary purpose of TDE is to prevent data breaches resulting from stolen or improperly accessed storage media.

## Why Manage TDE Keys Outside the Database

Native TDE protects the data files, but by default the database keeps the key that unlocks them close to the data: in a wallet file or a certificate on the same server. Anyone who can copy the storage, a backup, or the server image can often copy that key with it.

Managing the TDE keys in Akeyless separates the keys from the data they protect. It also addresses the problems that appear when the number of encrypted databases grows:

| Without central key management                                              | With Akeyless                                                                                                                                                                                                |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| The key is stored on the database server, next to the encrypted data.       | The key is held in Akeyless. The database server receives only the result of each wrap or unwrap operation.                                                                                                  |
| Every database instance has its own wallet, password, and backup procedure. | All TDE keys are managed in one place, organized by folder, for every database and every database vendor.                                                                                                    |
| Database administrators hold both the data and the keys.                    | Duties are separated. Access to keys is granted by [Role-Based Access Control](https://docs.akeyless.io/docs/rbac), independently of database privileges.                                                    |
| Access cannot be revoked centrally when a person or a server is retired.    | Access is revoked by changing an Access Role or an Authentication Method.                                                                                                                                    |
| Key usage is not recorded.                                                  | Every key operation is recorded in the [Audit Logs](https://docs.akeyless.io/docs/audit-logs) and can be forwarded to your SIEM with [Log Forwarding](https://docs.akeyless.io/docs/gateway-log-forwarding). |

Keeping encryption keys separate from encrypted data is a widely accepted best practice and a common requirement of security standards and regulations.

## How TDE Works

TDE operates by encrypting sensitive data within data files. This encryption process converts the data into an unreadable format using encryption keys. These keys are crucial for both encrypting and decrypting the data, ensuring that only authorized users and applications can access the plaintext information.

To enhance security and manageability, TDE integrates with the Akeyless Platform for key management. Akeyless offers robust key management capabilities, allowing encryption keys to be securely created, stored, and managed within the platform. By leveraging Akeyless, organizations can ensure that their encryption keys are protected from unauthorized access and misuse.

## Key Management and Decryption

Once data is encrypted using TDE, it remains encrypted on disk. However, when authorized users or applications access this data, TDE transparently decrypts it in real-time. This seamless decryption process ensures that users do not experience any difference in data access while maintaining strong security for the data at rest.

The key management capabilities of the Akeyless Platform include:

* **Key Creation:** Generating encryption keys with secure algorithms and appropriate key lengths.
* **Key Storage:** Storing encryption keys in a secure, tamper-proof environment.
* **Key Rotation:** Regularly updating encryption keys to mitigate the risk of key compromise.
* **Access Control:** Defining and enforcing policies to ensure that only authorized personnel can access and manage encryption keys.
* **Auditing:** Recording key creation and key usage, with the identity that performed each operation.
* **Key States and Deletion:** Disabling or deleting keys under control when they are no longer needed. See [Encryption Keys](https://docs.akeyless.io/docs/encryption-keys).
* **Validated Cryptography:** Akeyless cryptographic modules are validated under NIST FIPS 140. See [FIPS Certifications](https://docs.akeyless.io/docs/fips).

## Benefits of Using TDE

Implementing TDE offers several benefits for organizations looking to secure their sensitive data:

* Data Protection: Encrypts sensitive data to protect it from unauthorized access and breaches.
* Compliance: Helps organizations meet regulatory requirements for data security and privacy.
* Transparency: Provides seamless encryption and decryption, ensuring that authorized users experience no disruption in data access.
* Centralized Key Management: Uses the Akeyless Platform to securely manage encryption keys, reducing the risk of key management errors and security vulnerabilities.

## Supported Databases

| Database                                        | Integration                                                                                                            | Platform                                                         | Guide                                                                                      |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Oracle Database 19c and later                   | Akeyless PKCS#11 library, used by Oracle as an external keystore (`HSM`). Single instance, Oracle RAC, and Data Guard. | Linux x86-64                                                     | [TDE for Oracle](https://docs.akeyless.io/docs/transparent-data-encryption-tde-for-oracle) |
| Microsoft SQL Server                            | Akeyless EKM Provider, used through SQL Server Extensible Key Management (EKM)                                         | Windows Server, including SQL Server on an Azure virtual machine | [TDE for MSSQL](https://docs.akeyless.io/docs/tde-for-mssql)                               |
| Databases and storage systems that support KMIP | Akeyless KMIP Server on the Akeyless Gateway                                                                           | As supported by the KMIP client                                  | [KMIP Server](https://docs.akeyless.io/docs/kmip-server)                                   |

## [TDE for Oracle Database](https://docs.akeyless.io/docs/transparent-data-encryption-tde-for-oracle)

To set up TDE for Oracle Database, Akeyless provides a PKCS#11 shared library file. PKCS#11 is a standard that defines a platform-independent API for accessing cryptographic tokens such as hardware security modules (HSMs) and smart cards. By using the Akeyless PKCS#11 shared library, organizations can integrate their Oracle Database with the Akeyless Platform for secure key management and encryption operations.

Oracle TDE uses a two-tier key architecture. Data encryption keys (DEKs), which Oracle calls tablespace keys and table keys, encrypt the data and stay inside the database. A master encryption key (MEK) wraps them. With this integration the master encryption keys are created and held in Akeyless, and the Oracle wallet keeps only what the database needs to open the Akeyless keystore automatically.

| Your Oracle Database                                                                                   | Guide                                                                                        |
| ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- |
| Does not use TDE yet                                                                                   | [TDE for Oracle](https://docs.akeyless.io/docs/transparent-data-encryption-tde-for-oracle)   |
| Already uses TDE with a software keystore (FILE wallet), or must return from Akeyless to a FILE wallet | [Oracle TDE Keystore Migration](https://docs.akeyless.io/docs/oracle-tde-migration-overview) |

<Callout icon="⚠️" theme="warn">
  ### **Warning:**

  Do not follow the new database setup on a database that already has a TDE wallet. It creates a new keystore and hides the existing master keys. Use the migration guides instead.
</Callout>

## [TDE for SQL Server](https://docs.akeyless.io/docs/tde-for-mssql)

TDE is also available for Microsoft SQL Server, providing a robust solution for encrypting data at rest. SQL Server TDE encrypts the entire database, including the log files, using a database encryption key (DEK). This DEK is stored in the database boot record for availability during recovery.

Akeyless integrates with SQL Server through Extensible Key Management (EKM). The Akeyless EKM Provider lets SQL Server protect the DEK with an asymmetric key that is held in Akeyless, so the key that unlocks the database is managed independently of the database server.
