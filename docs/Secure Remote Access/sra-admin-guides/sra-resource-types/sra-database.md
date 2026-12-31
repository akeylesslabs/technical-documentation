---
title: Database Access
excerpt: >-
  Secure Remote Access to a MySQL, MSSQL, MongoDB, Redshift, Oracle, PostgreSQL
  or Snowflake Database
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
You can enable Secure Remote Access to a database using a [Dynamic Secret](https://docs.akeyless.io/docs/how-to-create-dynamic-secret) item that generates temporary credentials for that database or using a [Rotated Secret](https://docs.akeyless.io/docs/rotated-secrets). Users can then access the database from the Secure Remote Access Portal either over the web (using Adminer) or using the native database CLI, depending on the database engine:

| Database | Web | CLI |
| --- | --- | --- |
| MySQL, MSSQL, PostgreSQL, MongoDB | Yes | Yes |
| Oracle, Redshift | Yes | No |
| Snowflake | Yes, from a separate Snowflake tile in the Portal | No |

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  Use the `akeyless connect` command from Akeyless CLI to access databases from any Unix terminal to work with your database native CLI.
</Callout>

## Prerequisites

To enable Secure Remote Access to a database you need:

* The [Secure Remote Access](https://docs.akeyless.io/docs/sra-setup-overview) deployed.

* An [SRA access rule](https://docs.akeyless.io/docs/sra-rbac-model) for each user on the database secret, with the `allow_access`, `request_access`, or `justify_access_only` capability. For example, `akeyless set-role-rule --role-name <role-name> --path </path/to/item> --rule-type sra-rule --capability allow_access`.

In addition, for users to access the database using native CLI, you need:

* An [SSH Certificate Issuer](https://docs.akeyless.io/docs/sra-ssh-certificates) for certificate authentication.

## Create a Database Secret

If you don't already have a database secret, see the following docs to either create a [Dynamic Secret](https://docs.akeyless.io/docs/create-dynamic-secret-to-sql-db) or [Rotated Secret](https://docs.akeyless.io/docs/create-a-database-rotated-secret) that specifies the database details and access credentials.

If you already have a database secret, continue below.

## Set Up Remote Access to a Database from the Akeyless CLI

Let's set up remote access to a database using the Akeyless CLI. If you’d prefer, see how to do this from the [Akeyless Console](https://docs.akeyless.io/docs/sra-database#set-up-remote-access-to-a-database-from-the-akeyless-console) instead.

Run the relevant command to define the following fields to the secret that specifies the database details and access credentials:

#### MSSQL and PostgreSQL

```shell Dynamic Secret
akeyless dynamic-secret update <mssql/postgresql> \
--name <dynamic secret name> \
--secure-access-enable true \
--secure-access-db-name <database name> \
--secure-access-host <database host:port> \
--secure-access-db-schema <schema-name> \
--secure-access-certificate-issuer </Path/to/SSH/Cert/Issuer>
```
```shell Rotated Secret
akeyless rotated-secret update <mssql/postgresql> \
--name <rotated secret name> \
--secure-access-enable true \
--secure-access-db-name <database name> \
--secure-access-host <database host:port> \
--secure-access-db-schema <schema-name> \
--secure-access-certificate-issuer </Path/to/SSH/Cert/Issuer> \
--rotate-after-disconnect <true|false>
```

#### MySQL and MongoDB

```shell Dynamic Secret
akeyless dynamic-secret update <mysql/mongodb> \
--name <dynamic secret name> \
--secure-access-enable true \
--secure-access-db-name <database name> \
--secure-access-host <database host:port> \
--secure-access-certificate-issuer </Path/to/SSH/Cert/Issuer>
```
```shell Rotated Secret
akeyless rotated-secret update <mysql/mongodb> \
--name <rotated secret name> \
--secure-access-enable true \
--secure-access-db-name <database name> \
--secure-access-host <database host:port> \
--secure-access-certificate-issuer </Path/to/SSH/Cert/Issuer> \
--rotate-after-disconnect <true|false>
```

#### Oracle

```shell Dynamic Secret
akeyless dynamic-secret update oracledb \
--name <dynamic secret name> \
--secure-access-enable true \
--secure-access-host <database host:port>
```
```shell Rotated Secret
akeyless rotated-secret update oracledb \
--name <rotated secret name> \
--secure-access-enable true \
--secure-access-db-name <database name> \
--secure-access-host <database host:port> \
--rotate-after-disconnect <true|false>
```

#### Redshift

```shell Dynamic Secret
akeyless dynamic-secret update redshift \
--name <dynamic secret name> \
--secure-access-enable true \
--secure-access-host <database host:port>
```
```shell Rotated Secret
akeyless rotated-secret update redshift \
--name <rotated secret name> \
--secure-access-enable true \
--secure-access-db-name <database name> \
--secure-access-host <database host:port> \
--rotate-after-disconnect <true|false>
```

The `dynamic-secret update snowflake` and `rotated-secret update snowflake` commands have no `--secure-access-*` flags.

where:

* **secure-access-db-name:** The database name as defined in the dynamic secret.
* **secure-access-host:** The hostname (or IP address) and port for accessing the database as defined in the dynamic secret.
* **secure-access-db-schema:** Optional, only supported for MSSQL and PostgreSQL.
* **secure-access-certificate-issuer:** Optional, only required to enable CLI access to the database. The path to the SSH Certificate Issuer that should be used for certificate authentication for CLI access.
* **rotate-after-disconnect:** Optional for Rotated Secret. Controls post-session rotation. Supported values are `false`, `true`, `0` (immediate), or a positive number of minutes to delay rotation.
* **secure-access-delay:** The delay duration, in seconds, to wait after generating just-in-time credentials. Accepted range: 0-120 seconds

## Set Up Remote Access to a Database from the Akeyless Console

Let's set up remote access to a database from the Akeyless Console. If you'd prefer, see how to do this from [Akeyless CLI](https://docs.akeyless.io/docs/sra-database#set-up-remote-access-to-a-database-from-the-akeyless-cli) instead.

1. Log in to the Akeyless Console and go to **Items**.

2. Select the Dynamic Secret or Rotated Secret that specifies the database details and access credentials.

3. Click on the **Secure Remote Access** tab, select the pencil icon, and enable **Secure Remote Access**, then fill in the following fields:

   * `Host(s)`: The hostname (or IP address) and port for accessing the database as defined in the dynamic secret.

   * `Rotate after disconnection`: Optional for Rotated Secret. Rotate immediately or set a delayed rotation schedule after the session ends.

   * For **Web Access**, define the following fields:

     * `DB Name`: The name of the database as defined in the dynamic secret.
     * `Schema`: Optional, only supported for MSSQL and PostgreSQL database Dynamic Secrets.

   * For **CLI Access**, define the following field:

     * `SSH Cert Issuer`: The path to the SSH Certificate Issuer that should be used for certificate authentication.

4. To the right of the **Enable Secure Remote Access** field, select the tick mark icon to save your changes.

<Callout icon="ℹ️" theme="info">
  ### **Custom Delay:**

  You can specify a custom delay, measured in seconds \[0 - 120], before a newly generated dynamic secret becomes usable. This additional wait time helps target systems complete their sync process with the updated credentials
</Callout>

## Access a Database Over the Web from the Secure Remote Access Portal

1. [Log in](https://docs.akeyless.io/docs/sra-portal#connect-from-the-secure-remote-access-portal) to the Secure Remote Access Portal and select the database type to which you want to connect.

2. Select the database hostname or IP address, then select **Web**. Adminer opens in a new tab, from which you can interact with the database according to your permissions.

## Access a Database Using CLI from the Secure Remote Access Portal

1. [Log in](https://docs.akeyless.io/docs/sra-portal#connect-from-the-secure-remote-access-portal) to the Secure Remote Access Portal and select the database type to which you want to connect.

2. Select the database hostname or IP address, then select **CLI**. A new tab opens, showing that you are connected to the database.

## Access a Database Using Akeyless Connect Command

[Akeyless Connect](https://docs.akeyless.io/docs/sra-akeyless-connect) command enables application native CLI access:

```shell
akeyless connect -t <mysql-server>:3306 -g <your-gateway-ip[:port]> -n "Path/to/Secret"
```

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  Make sure your **Access ID** is specified in the `Allowed Access IDs` field of your SRA settings, to get access. **Access IDs** that are not listed, will not be authorized to get access.
</Callout>
