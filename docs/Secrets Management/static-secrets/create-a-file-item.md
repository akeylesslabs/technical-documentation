---
title: Create a File Item
deprecated: false
hidden: false
metadata:
  robots: index
---
A file item stores a file in Akeyless, such as a certificate, a keystore, a private key, a service account `.json` file, or a configuration bundle. A file item can also hold an optional **value**: a short secret kept next to the file, such as the password that opens it. The value is encrypted with the same key as the file and keeps versions, like a static secret.

File items can be created in the shared space, where access is controlled by [Access Roles](https://docs.akeyless.io/docs/add-a-static-secret-to-an-access-role) like any other item, or in your personal space.

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  File items are available to accounts with Password Management. Each file can be up to 10 MB, and all file items in the account share the account's file storage quota.
</Callout>

## Create a File Item from the Akeyless CLI

The CLI command to create a file item in the shared space is:

```shell
akeyless file-item create \
--name <file item name> \
--file-path <path to the local file> \
--accessibility regular \
--value <value>
```

where:

* `name`: A unique name for the file item. The name can include the path to the virtual folder in which you want to create the item, using slash `/` separators.

* `file-path`: The path to the local file to upload. Instead of a file path, you can send the content as Base64 with `--file-data`, together with `--file-name`.

* `accessibility`: `regular` stores the item in the shared space. `personal` stores it in your personal space. The default is `personal`.

* `value`: Optional. A value to store with the file, for example the file's password.

For example, to store a `.pfx` certificate in the **team** folder together with its password:

```shell
akeyless file-item create \
--name /team/web-cert \
--file-path ./web-cert.pfx \
--accessibility regular \
--value 'P@ssw0rd'
```

Other optional parameters: `--description`, `--tag`, `--protection-key`, `--delete-protection`, and `--max-versions` (the number of value versions to keep).

### Work with a File Item

Add `--accessibility regular` to each command when the item is in the shared space.

| Command               | What it does                                                                                         |
| --------------------- | ---------------------------------------------------------------------------------------------------- |
| `file-item download`  | Downloads the file. Use `--out` to set the local path                                                |
| `file-item get-value` | Returns the value. Use `--version` to get an earlier version                                         |
| `file-item update`    | Replaces the file (`--file-path`), changes the value (`--value`), or renames the item (`--new-name`) |
| `file-item describe`  | Shows the item details. Use `--show-versions` to list the value versions                             |
| `file-item delete`    | Deletes the item and its file                                                                        |

For example:

```shell
akeyless file-item download --name /team/web-cert --accessibility regular --out ./web-cert.pfx
akeyless file-item get-value --name /team/web-cert --accessibility regular
akeyless file-item update --name /team/web-cert --accessibility regular --value 'N3wP@ssw0rd'
```

<Callout icon="ℹ️" theme="info">
  ### **Note:**

  Only `file-item get-value` returns the value. `describe-item`, `list-items`, and `get-secret-value` never return it: `get-secret-value` returns an empty value for a file item, so tools that read a whole folder skip file items. To change the value, use `file-item update --value` and not `update-secret-val`.
</Callout>

## Create a File Item from the Akeyless Console

1. Log in to the Akeyless Console and go to **Items > New > File**.

   This opens the **Create File** wizard.

2. Define a **Name** for the file item, and optionally specify the **Location** as a path to the virtual folder in which to create it, using slash `/` separators.

3. Define the remaining parameters as follows:

   * **Description:** Optional, enter a description of the file item.

   * **Tags:** Optional, select one or more tags, or enter the name of a new tag.

   * **Delete Protection:** Prevent accidental deletion.

   * **Protection Key:** Select the encryption key for the file. Otherwise, select `Default`.

   * **Upload file:** Drag and drop a file, or select **click to upload**. The maximum file size is 10 MB.

4. Select **Finish**.

## Permissions

Access to a shared file item is set by the item's Access Role:

| Permission | Allows                                           |
| ---------- | ------------------------------------------------ |
| **Read**   | Download the file and get the value              |
| **Update** | Replace the file, change the value, or rename it |
| **Delete** | Delete the file item                             |

## Value Versions

Only the value has versions. Replacing the file overwrites the previous file, and the previous file can't be restored. Value versions follow the same rules as [static secret versions](https://docs.akeyless.io/docs/staticversions), including `rollback-secret` and `delete-item --version`.

## Audit Logs

File uploads, downloads, and deletions are recorded in the [Audit Logs](https://docs.akeyless.io/docs/audit-logs). Reading the value is logged as `get_secret_value`, and changing it is logged as `update_item`. The value itself is never written to the log.

## Limitations

* The file and its value must use the same protection key.
* Universal Secrets Connector sync, Gateway cache, and Kubernetes injection are not supported for file items.
* File items can be shared by email only. Token shares and view-once shares are not supported.
* Deleting a file item is permanent.

## Related

* [Creating New File Item (Password Manager)](https://docs.akeyless.io/docs/web-extension-file-items)
* [Add a Static Secret to an Access Role](https://docs.akeyless.io/docs/add-a-static-secret-to-an-access-role)
* [Update and Version Static Secrets](https://docs.akeyless.io/docs/staticversions)
