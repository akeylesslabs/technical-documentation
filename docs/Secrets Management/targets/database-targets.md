---
title: Database Targets
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
You can define a database target to be used with [Database Dynamic Secrets](https://docs.akeyless.io/docs/create-dynamic-secret-to-sql-db) and [Database Rotated Secrets](https://docs.akeyless.io/docs/create-a-database-rotated-secret).

Available database targets:

* [Cassandra](https://docs.akeyless.io/docs/database-targets#cassandra)

* [Microsoft SQL Server (MSSQL)](https://docs.akeyless.io/docs/database-targets#microsoft-sql-server-mssql)

* [MongoDB](https://docs.akeyless.io/docs/database-targets#mongodb)

* [MongoDB Atlas](https://docs.akeyless.io/docs/database-targets#mongodb-atlas)

* [MySQL (and MariaDB)](https://docs.akeyless.io/docs/database-targets#mysql-and-mariadb)

* [Oracle](https://docs.akeyless.io/docs/database-targets#oracle)

* [PostgreSQL](https://docs.akeyless.io/docs/database-targets#postgresql)

* [Amazon Redshift](https://docs.akeyless.io/docs/database-targets#amazon-redshift)

* [Redis](https://docs.akeyless.io/docs/database-targets#redis)

* [Snowflake](https://docs.akeyless.io/docs/database-targets#snowflake)

* [SAP HANA database](https://docs.akeyless.io/docs/database-targets#sap-hana-database)

## Create a Database Target with the CLI

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  To create a database target from Akeyless CLI, choose the database type within the `create-db-target` command

  `create-db-target` command includes all available databases targets, please follow the relevant database section for the relevant fields.
</Callout>

You can find the complete list of parameters for this command in the [CLI Reference - Akeyless Database Targets](https://docs.akeyless.io/docs/cli-ref-targets#db) section.

To create database targets, you can define the following fields in the [Akeyless CLI](https://docs.akeyless.io/docs/cli):

```shell Cassandra
akeyless target create db \
--name <Target name> \
--db-type cassandra \
--pwd <Database password> \
--host <Database host> \
--port <Database port> \
--user-name <Database user name>
```
```shell MSSQL
akeyless target create db \
--name <Target name> \
--db-type mssql \
--user-name <Database user name> \
--pwd <Database password> \
--host <Database host> \
--port <Database port> \
--db-name <Database name>
```
```shell MongoDB
akeyless target create db \
--name <Target name> \
--db-type mongodb \
--db-name <Database name> \
--pwd <Database password> \
--host <Database host> \
--port <Database port> \
--user-name <Database user name>
```
```shell MongoDB Atlas
akeyless target create db \
--name <Target name> \
--db-type mongodb \
--mongodb-atlas true \
--db-name <Database name> \
--mongodb-atlas-project-id <MongoDB Atlas project ID> \
--mongodb-atlas-api-public-key <MongoDB Atlas public key> \
--mongodb-atlas-api-private-key <MongoDB Atlas private key>
```
```shell MySQL (and MariaDB)
akeyless target create db \
--name <Target name> \
--db-type mysql \
--pwd <Database password> \
--host <Database host> \
--port <Database port> \
--user-name <Database user name> \
--db-name <Database name> \
--ssl[=true] \
--enable-mtls[=true] \
--client-certificate <Client certificate in Base64> \
--client-private-key <Client private key in Base64>
```
```shell Oracle
akeyless target create db \
--name <Target name> \
--db-type oracle \
--pwd <Database password> \
--host <Database host> \
--port <Database port> \
--user-name <Database user name> \
--oracle-service-name <oracle db service name> \
--oracle-standby-host <standby db host> \
--oracle-standby-port <standby db port> \
--oracle-failover-timeout <connection timeout per host, in seconds (1-60, default 3)>
```
```shell PostgreSQL
akeyless target create db \
--name <Target name> \
--db-type postgres \
--pwd <Database password> \
--host <Database host> \
--port <Database port> \
--user-name <Database user name> \
--db-name <Database name> \
--ssl[=true] \
--enable-mtls[=true] \
--client-certificate <Client certificate in Base64> \
--client-private-key <Client private key in Base64>
```
```shell Redshift
akeyless target create db \
--name <Target name> \
--db-type redshift \
--pwd <Database password> \
--host <Database host> \
--port <Database port> \
--user-name <Database user name> \
--db-name <Database name>
```
```shell Redis
akeyless target create db \
--name <Target name> \
--db-type redis \
--pwd <Database password> \
--user-name <Database user name>
```
```shell Snowflake
akeyless target create db \
--name <Target name> \
--db-type snowflake \
--user-name <Database user name> \
--pwd <Database password> \ #relevent for User-Password Authentication
--snowflake-api-private-key <RSA Private key (base64-encoded)> \ #relevent for "RSA Private Key" Authentication
--snowflake-api-private-key-passphrase <The Private key passphrase> \ #relevent for "RSA Private Key" Authentication
--db-name <Database name> \
--snowflake-account <Snowflake account name>
```
```shell SAP HANA database
akeyless target create db \
--name <Target name> \
--db-type hanadb \
--pwd <Database password> \
--host <Database host> \
--port <Database port> \
--user-name <Database user name> \
--db-name <Database name>
```

## Create a Database Target in the Console

### Cassandra

Log in to the Akeyless Console, and go to **Targets > New > Database (Cassandra)**.

**Name:** A unique name for the target. The name can include the path to the virtual folder in which you want to create the new target, using slash `/` separators. If the folder does not exist, it will be created together with the target.

Select a **Protection key** with a Customer Fragment to enable Zero-Knowledge and click **Next**.
For more information, [read here](https://docs.akeyless.io/docs/gateway-zero-knowledge).

**DB Username:** Privilege database user name with sufficient rights to create users.

**DB Hostname:** Target database hostname or IP address.

**DB Password:** Password of the database privilege user name.

**DB Port:** Target database port.

**SSL:** Check to enable SSL, requires SSL certificate.

Click **Finish**.

### Microsoft SQL Server (MSSQL)

Log in to the Akeyless Console, and go to **Targets > New > Database (MSSQL)**.

**Name:** A unique name for the target. The name can include the path to the virtual folder in which you want to create the new target, using slash `/` separators. If the folder does not exist, it will be created together with the target.

Select a **Protection key** with a Customer Fragment to enable Zero-Knowledge and click **Next**.
For more information, [read here](https://docs.akeyless.io/docs/gateway-zero-knowledge).

Choose the desired mode of authenticating either **Use Credentials**, **Use Cloud Identity**, or **Target** to use a domain credentials from an existing [LDAP Target](https://docs.akeyless.io/docs/ldap-target)

**DB Username:** Privilege database username with sufficient rights to create users.
(Relevant only when using **Credentials** authenticating)

**DB Password:** Password of the database privilege username.
(Relevant only when using **Credentials** authenticating)

**DB Hostname:** Target database hostname or IP address.

**DB Port:** Target database port.

**DB Name:** Target database name.

**Cluster Mode** Set when working with Cluster.

**Client ID (Application ID):** Azure Client ID. (Relevant only when using **Cloud Identity** authenticating)

**Tenant ID:** Azure Tenant ID. (Relevant only when using **Cloud Identity** authenticating)

**Client Secret:** Azure Client Secret. (Relevant only when using **Cloud Identity** authenticating)

Click **Finish**.

### MongoDB

Log in to the Akeyless Console, and go to **Targets > New > Database (MongoDB)**.

**Name:** A unique name for the target. The name can include the path to the virtual folder in which you want to create the new target, using slash `/` separators. If the folder does not exist, it will be created together with the target.

Select a **Protection key** with a Customer Fragment to enable Zero-Knowledge and click **Next**.
For more information, [read here](https://docs.akeyless.io/docs/gateway-zero-knowledge).

Select **MongoDB** radio button.

**DB Name:** Target database name.

**Username:** Privilege database user name with sufficient rights to create users.

**Password:** Password of the database privilege user name.

**Host and Port:** Target database hostname or IP address with port.

**Default Authentication DB:** MongoDB default authentication database.

**Options:** URI options (for example, `replicaSet=mySet&authSource=authDB`)

Click **Finish**.

### MongoDB Atlas

Log in to the Akeyless Console, and go to **Targets > New > Database (MongoDB)**.

**Name:** A unique name for the target. The name can include the path to the virtual folder in which you want to create the new target, using slash `/` separators. If the folder does not exist, it will be created together with the target.

Select a **Protection key** with a Customer Fragment to enable Zero-Knowledge and click **Next**.
For more information, [read here](https://docs.akeyless.io/docs/gateway-zero-knowledge).

Select **MongoDB Atlas** radio button.

**DB Name:** Users DB name, the default should be `admin`

**Project ID:** MongoDB Atlas project ID.

**API public key:** MongoDB Atlas public key.

**API private key:** MongoDB Atlas private key.

Click **Finish**.

### MySQL (and MariaDB)

Log in to the Akeyless Console, and go to **Targets > New > Database (MySQL)**.

**Name:** A unique name for the target. The name can include the path to the virtual folder in which you want to create the new target, using slash `/` separators. If the folder does not exist, it will be created together with the target.

Select a **Protection key** with a Customer Fragment to enable Zero-Knowledge and click **Next**.
For more information, [read here](https://docs.akeyless.io/docs/gateway-zero-knowledge).

**DB Username:** Privilege database user name with sufficient rights to create users.

**DB Password:** Password of the database privilege user name.

**DB Hostname:** Target database hostname or IP address.

**DB Port:** Target database port.

**DB Name:** Target database name.

**SSL:** Check to enable SSL.

**DB Server Certificate:** Optional. Set of root certificate authorities in Base64 encoding used by clients to verify server certificates.

**mTLS:** Enable mTLS to present a client certificate and key during authentication.

**Client Certificate:** Client certificate in Base64 format. Relevant only when **mTLS** is enabled.

**Client Private Key:** Client private key in Base64 format. Relevant only when **mTLS** is enabled.

**Client Private Key Passphrase:** Optional passphrase for the client private key. Relevant only when **mTLS** is enabled.

**DB Server Name:** The server name is used to verify the hostname on the returned certificates unless InsecureSkipVerify is provided. It is also included in the client's handshake to support virtual hosting unless it is an IP address

Click **Finish**.

### Oracle

Log in to the Akeyless Console, and go to **Targets > New > Database (Oracle)**.

**Name:** A unique name for the target. The name can include the path to the virtual folder in which you want to create the new target, using slash `/` separators. If the folder does not exist, it will be created together with the target.

Select a **Protection key** with a Customer Fragment to enable Zero-Knowledge and click **Next**.
For more information, [read here](https://docs.akeyless.io/docs/gateway-zero-knowledge).

**Connect Using:** Select how to connect to Oracle DB either using **Explicit Credentials**, or using **Wallet**.

For **Explicit Credentials** provide the following:

**DB Username:** Privilege database user name with sufficient rights to create users

**DB Hostname:** Target database hostname or IP address.

**DB Password:** Password of the database privilege user name.

**DB Port:** Target database port.

**Service Name:** Target database name.

**TLS:** Select to connect over TLS

**Host Mode:** Select **Single Host** (default) to connect to one database, or **Primary + Standby** to add a standby database for failover. In **Primary + Standby** mode, Akeyless connects to the primary first and tries the standby only if the primary fails. Dynamic secrets and rotation work only on the primary, because the standby is read-only.

**Standby DB Hostname:** Standby database hostname or IP address. Required for **Primary + Standby** mode.

**Standby DB Port:** Standby database port. If you leave it empty, it uses the primary **DB Port**.

**Standby Service Name:** Standby database service name. If you leave it empty, it uses the primary **Service Name**.

**Connection Timeout per Host (seconds):** How many seconds to wait for each host before trying the next one. Default is `3`.

To connect using **Wallet** provide the following:

**P12 File :** Wallet P12 file contains the key in PKCS12 format

**SSO File:** Wallet SSO file

**Wallet Login Type:** Select how to use the Wallet, either using **Password** or with **mTLS**.

**DB Username:** Privilege database user name with sufficient rights to create users, relevant only for **Wallet Login Type** of Password.

**DB Hostname:** Target database hostname or IP address..

**DB Port:** Target database port.

**Service Name:** Target database name.

**TLS:** Select to connect over TLS

**Host Mode:** Select **Single Host** (default) to connect to one database, or **Primary + Standby** to add a standby database for failover. In **Primary + Standby** mode, Akeyless connects to the primary first and tries the standby only if the primary fails. Dynamic secrets and rotation work only on the primary, because the standby is read-only.

**Standby DB Hostname:** Standby database hostname or IP address. Required for **Primary + Standby** mode.

**Standby DB Port:** Standby database port. If you leave it empty, it uses the primary **DB Port**.

**Standby Service Name:** Standby database service name. If you leave it empty, it uses the primary **Service Name**.

**Connection Timeout per Host (seconds):** How many seconds to wait for each host before trying the next one. Default is `3`.

Click **Finish**.

<Callout icon="ℹ️" theme="info">
  ### **Wallet with Password:**

  To use your Wallet with login type of Password ensure to add the relevant username to your wallet using the following format: `mkstore -wrl ~/mywallet2 -createCredential "(HOST=<host>)(PORT=1521)(SERVICE_NAME=<SN Name>)" <Username> <Password>`
</Callout>

### PostgreSQL

Log in to the Akeyless Console, and go to **Targets > New > Database (PostgreSQL)**.

**Name:** A unique name for the target. The name can include the path to the virtual folder in which you want to create the new target, using slash `/` separators. If the folder does not exist, it will be created together with the target.

Select a **Protection key** with a Customer Fragment to enable Zero-Knowledge and click **Next**.
For more information, [read here](https://docs.akeyless.io/docs/gateway-zero-knowledge).

**DB Username:** Privilege database user name with sufficient rights to create users.

**DB Hostname:** Target database hostname or IP address.

**DB Password:** Password of the database privilege user name.

**DB Port:** Target database port.

**DB Name:** Target database name.

**SSL:** Check to enable SSL.

**DB Server Certificate:** Optional. Set of root certificate authorities in Base64 encoding used by clients to verify server certificates.

**mTLS:** Enable mTLS to present a client certificate and key during authentication.

**Client Certificate:** Client certificate in Base64 format. Relevant only when **mTLS** is enabled.

**Client Private Key:** Client private key in Base64 format. Relevant only when **mTLS** is enabled.

**Client Private Key Passphrase:** Optional passphrase for the client private key. Relevant only when **mTLS** is enabled.

Click **Finish**.

### Amazon Redshift

Log in to the Akeyless Console, and go to **Targets > New > Database (Redshift)**.

**Name:** A unique name for the target. The name can include the path to the virtual folder where you want to create the new target, using slash `/` separators. If the folder does not exist, it will be created together with the target.

Select a **Protection key** with a Customer Fragment to enable Zero-Knowledge and click **Next**.
For more information, [read here](https://docs.akeyless.io/docs/gateway-zero-knowledge).

**DB Username:** Privilege database user name with sufficient rights to create users.

**DB Hostname:** Target database hostname or IP address.

**DB Password:** Password of the database privilege user name.

**DB Port:** Target database port.

**DB Name:** Target database name.

**SSL:** Check to enable SSL, requires SSL certificate.

Click **Finish**.

### Redis

Log in to the Akeyless Console, and go to **Targets > New > Database (Redis)**.

**Name:** A unique name for the target. The name can include the path to the virtual folder in which you want to create the new target, using slash `/` separators. If the folder does not exist, it will be created together with the target.

Select a **Protection key** with a Customer Fragment to enable Zero-Knowledge and click **Next**.
For more information, [read here](https://docs.akeyless.io/docs/gateway-zero-knowledge).

**DB Username:** Privilege database user name with sufficient rights to create users.

**DB Password:** Password of the database privilege user name.

**DB Hostname:** Target database hostname or IP address.

**DB Port:** Target database port.

**SSL:** To enable SSL, requires an SSL certificate.

Click **Finish**.

### Snowflake

Log in to the Akeyless Console, and go to **Targets > New > Database (Snowflake)**.

**Name:** A unique name for the target. The name can include the path to the virtual folder in which you want to create the new target, using slash `/` separators. If the folder does not exist, it will be created together with the target.

Select a **Protection key** with a Customer Fragment to enable Zero-Knowledge and click **Next**.
For more information, [read here](https://docs.akeyless.io/docs/gateway-zero-knowledge).

**Account Username:** Username for a Snowflake user administrator (with the `USERADMIN` role or higher).

**Authentication Type:** Select your authentication type, either **User-Password** or **RSA Private Key**.

**Account Password:** Password for the Snowflake user administrator account.
(Relevant only when using **User-Password** authenticating)

**Private Key:** RSA Private key (Base64-encoded), associated with the public key defined in Snowflake connection.
(Relevant only when using **RSA Private Key** authenticating).
For more information on how to get this key, check this [guide](https://docs.snowflake.com/en/user-guide/key-pair-auth).

**Private Key Passphrase:** The Private key passphrase.
(Relevant only when using **RSA Private Key** authenticating)

**DB Name:** Target database name within your Snowflake account.

**Account Name:** Snowflake account name in `xy12345.region.cloud_provider` format.
Note: You can find this string in your Snowflake URL.

Click **Finish**.

### SAP HANA database

Log in to the Akeyless Console, and go to **Targets > New > Database (SAP HanaDB)**.

**Name:** A unique name for the target. The name can include the path to the virtual folder in which you want to create the new target, using slash `/` separators. If the folder does not exist, it will be created together with the target.

Select a **Protection key** with a Customer Fragment to enable Zero-Knowledge and click **Next**.
For more information, [read here](https://docs.akeyless.io/docs/gateway-zero-knowledge).

**DB Username:** Privilege database user name with sufficient rights to create users.

**DB Hostname:** Target database hostname or IP address.

**DB Password:** Password of the database privilege user name.

**DB Port:** Target database port.

**DB Name:** Target database name.

**SSL:** To enable SSL, requires SSL certificate.

Click **Finish**.

## Tutorial

Check out our tutorial video on [Creating and Configuring MySQL Targets](https://tutorials.akeyless.io/docs/creating-targets).