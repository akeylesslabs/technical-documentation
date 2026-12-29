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

Desktop and command-line clients work with **dynamic secret** items only. Rotated and static database secrets open in a browser, because setting a session password on their account would break them.

Oracle opens in a browser only: the SSH bastion has no command-line support for Oracle (`unsupported producer type "oracle"`).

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

## What happens on Connect

1. The app reads the item and finds the Gateway, the SSH certificate issuer, and the SSH bastion ([How the Desktop App Finds the Gateway and Bastion](doc:how-the-desktop-app-finds-the-gateway-and-bastion)).
2. It checks the bastion answers, so an unreachable bastion fails at once with a message.
3. The bundled Akeyless CLI gets a short-lived certificate, asks the Gateway to set up the session, and opens an SSH tunnel to the bastion. The bastion checks the user's access, reads the dynamic secret, and logs in to the database as a temporary user.
4. The app sets a **one-time password** for that temporary user from the bastion's database console, so the desktop client can sign in without ever seeing the dynamic secret.
5. The app starts a local relay on `127.0.0.1` and opens the client with the host, port, temporary user, one-time password, and database.

**Why the client shows `127.0.0.1`.** The client talks to the relay on the user's computer. The relay goes into the SSH tunnel, and the bastion connects to the database on your network. On the database, the session appears as a `tmp_…` user connecting from the bastion.

### Timers

| Timer                                    | Value | What happens                                         |
| :--------------------------------------- | :---- | :--------------------------------------------------- |
| Tunnel up                                | 60 s  | Connect fails if the tunnel does not come up         |
| Database console ready                   | 30 s  | The password step fails                              |
| First client connection                  | 180 s | A session nobody connects to is closed               |
| Idle after the last client disconnects   | 30 s  | The session ends                                     |

## Command-line clients

The database's own command-line client (`mysql`, `psql`, `pgcli`, `mongosh`, `sqlcmd`) runs on the same kind of session, signed in as the same temporary user.

* **Where they are found:** by file name in common install locations (Homebrew, including keg-only `mysql-client` and `libpq`, Postgres.app, EDB PostgreSQL, Oracle MySQL, `mssql-tools18` on macOS; the standard `%ProgramFiles%` folders on Windows), then `PATH`. The newest version wins.
* **The password is never a command-line argument**, so it does not appear in the process list. It is passed through an option-file pipe (`mysql`), the environment (`psql`, `sqlcmd`), or a connect script readable only by the user that deletes itself first (`mongosh`).
* **The window:** the terminal you last used for SSH (macOS), or a PowerShell console window (Windows). If the tool exits with an error, the window stays open until you press a key, so you can read the message.
* **When it ends:** 30 seconds after the tool exits, or on **Disconnect**.
* **Database names** from the item must contain only letters, digits, spaces, and `_ - . $`, and must not start with `-`.

## SQL Server Management Studio

SSMS 18 and later do not accept a password on the command line. The app opens SSMS's **Connect** window on the tunnel with the session user filled in, and puts the one-time password on the clipboard for 90 seconds. Paste the password, select **Trust server certificate** (SSMS 20 and later encrypt by default, and the certificate does not name `127.0.0.1`), and click **Connect**. **Copy password** on the open session puts the password back on the clipboard.

For SQL Server in other clients, the app trusts the server certificate for the same reason. The connection itself travels inside the SSH tunnel.

## Database requirements

Set these up once per database. See [Desktop App Admin Setup](doc:desktop-app-admin-setup) for creating the targets and dynamic secrets.

* **MySQL and PostgreSQL:** no extra setup. Session users can change their own password by default.
* **MongoDB:** the dynamic secret's roles must include a role with the `changeOwnPassword` action. For example, create `changeOwnPasswordRole` in `admin` and add it to the roles:

  ```json
  [{"role":"readWrite","db":"test"},{"role":"changeOwnPasswordRole","db":"admin"}]
  ```

* **SQL Server:** install a helper procedure once per server (below).
* **The SSH certificate issuer** must allow the `session_*` users and port forwarding (`permit-port-forwarding`).

### SQL Server helper procedure

SQL Server lets a login change its own password only by giving the old one, which only the bastion knows. The helper `master.dbo.akeyless_set_session_password` lets an Akeyless session login set its own one-time password, and nothing else:

* It changes only the **caller's own** password, and only for an Akeyless session login (`tmp_…`, never a sysadmin).
* It is signed with a certificate. Only that certificate's login holds `ALTER ANY LOGIN`; session logins only get permission to run the procedure.

Run this as a sysadmin. The certificate password is random, used only to sign, and never stored:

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

Without the helper or the `GRANT`, the app says so, and the browser still works.

## Oracle in a browser

Oracle dynamic secrets take no database name. Tag the item with its service name, for example `db:FREEPDB1`. Without it, the browser session ends with `missing db name`.
