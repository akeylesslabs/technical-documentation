---
title: Databases in the Desktop App
deprecated: false
hidden: false
metadata:
  robots: index
---
The desktop app opens database items in a desktop client or a command-line client that is already connected, through a tunnel to the SSH bastion. The bastion logs in to the database with the dynamic secret, so the user never sees it.

## Supported databases

| Database                     | Desktop and command-line clients | Browser / Akeyless Secure Window |
| :--------------------------- | :------------------------------: | :------------------------------: |
| MySQL and MariaDB            | ✓                                | ✓                                |
| PostgreSQL                   | ✓                                | ✓                                |
| MongoDB                      | ✓                                | ✓                                |
| Microsoft SQL Server         | ✓ (needs a helper procedure)     | ✓                                |
| Oracle, Redshift, Snowflake  | —                                | ✓                                |

Desktop and command-line clients work with **dynamic secret** items only. Rotated and static database secrets, and Oracle, open in a browser.

## Clients

| Client                                    | MySQL | PostgreSQL | MongoDB | SQL Server |
| :---------------------------------------- | :---: | :--------: | :-----: | :--------: |
| DBeaver                                   | ✓     | ✓          |         | ✓          |
| TablePlus                                 | ✓     | ✓          | ✓       | ✓          |
| Sequel Ace (macOS)                        | ✓     |            |         |            |
| Postico (macOS)                           |       | ✓          |         |            |
| MongoDB Compass                           |       |            | ✓       |            |
| HeidiSQL (Windows)                        | ✓     | ✓          |         | ✓          |
| SQL Server Management Studio (Windows)    |       |            |         | ✓          |
| `mysql` / `mariadb` in a terminal         | ✓     |            |         |            |
| `psql`, `pgcli` in a terminal             |       | ✓          |         |            |
| `mongosh` in a terminal                   |       |            | ✓       |            |
| `sqlcmd` in a terminal                    |       |            |         | ✓          |
| Any browser, or the Akeyless Secure Window | ✓    | ✓          | ✓       | ✓          |

## What the user sees

The client opens already connected and signed in, except SQL Server Management Studio (see below). It shows the server as `127.0.0.1`, because it connects through a local tunnel on the user's computer. The session ends when the client disconnects, or on **Disconnect**.

Command-line clients open in a terminal window, signed in the same way.

## SQL Server Management Studio

The app opens SSMS's **Connect** window with the user filled in, and puts the session password on the clipboard. Paste the password, select **Trust server certificate**, and click **Connect**. **Copy password** on the open session copies the password again.

## Database requirements

Set these up once per database. See [Desktop App Admin Setup](doc:desktop-app-admin-setup) for creating the targets and dynamic secrets.

* **MySQL and PostgreSQL:** no extra setup. Session users can change their own password by default.
* **MongoDB:** the dynamic secret's roles must include a role with the `changeOwnPassword` action. For example, create `changeOwnPasswordRole` in `admin` and add it to the roles:

  ```json
  [{"role":"readWrite","db":"test"},{"role":"changeOwnPasswordRole","db":"admin"}]
  ```

* **SQL Server:** install a helper procedure once per server (below).
* **The SSH certificate issuer** must allow port forwarding ([Desktop App Admin Setup](doc:desktop-app-admin-setup)).

### SQL Server helper procedure

SQL Server desktop and command-line clients need the helper procedure `master.dbo.akeyless_set_session_password`, installed once per server. It lets each Akeyless session login set its own session password, and nothing else. The procedure accepts only logins whose names start with `tmp_`, as default dynamic secret usernames do. If you set a custom username template, keep that prefix.

Run this as a sysadmin:

```sql
USE master;
DECLARE @cert_pw nvarchar(100) = CONVERT(nvarchar(36), NEWID()) + N'-Aa9';
EXEC (N'CREATE CERTIFICATE akeyless_session_password ENCRYPTION BY PASSWORD = ''' + @cert_pw
      + N''' WITH SUBJECT = ''Akeyless session logins set their own one-time password''');
CREATE LOGIN akeyless_session_password_signer FROM CERTIFICATE akeyless_session_password;
GRANT ALTER ANY LOGIN TO akeyless_session_password_signer;
EXEC (N'
CREATE PROCEDURE dbo.akeyless_set_session_password @password nvarchar(128)
AS
BEGIN
    SET NOCOUNT ON;
    DECLARE @login sysname = ORIGINAL_LOGIN();
    IF @login NOT LIKE N''tmp[_]%'' OR IS_SRVROLEMEMBER(N''sysadmin'', @login) = 1
        THROW 50001, N''Only Akeyless session logins can set their password this way.'', 1;
    DECLARE @sql nvarchar(max) = N''ALTER LOGIN '' + QUOTENAME(@login) + N'' WITH PASSWORD = ''
        + QUOTENAME(@password, N'''''''');
    EXEC sys.sp_executesql @sql;
    SELECT N''AKPWD='' + N''set'';
END');
EXEC (N'ADD SIGNATURE TO dbo.akeyless_set_session_password BY CERTIFICATE akeyless_session_password WITH PASSWORD = '''
      + @cert_pw + N'''');
```

Then set the dynamic secret's creation and revocation statements so each session login gets a user in `master` that may run it:

```text
creation:   CREATE LOGIN [{{name}}] WITH PASSWORD = '{{password}}'; CREATE USER [{{name}}] FOR LOGIN [{{name}}];
            GRANT EXECUTE ON dbo.akeyless_set_session_password TO [{{name}}];
revocation: DROP USER IF EXISTS [{{name}}]; DROP LOGIN [{{name}}];
```

Without the helper, the app says so, and the browser still works.

## Oracle in a browser

Oracle dynamic secrets take no database name. Tag the item with its service name, for example `db:FREEPDB1`. Without it, the browser session ends with `missing db name`.
