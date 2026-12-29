---
title: SSH and VS Code in the Desktop App
deprecated: false
hidden: false
metadata:
  robots: index
---
## SSH in a terminal

Choose a terminal under **Open with** and click **Connect**. The terminal opens an SSH session to the target through the SSH bastion.

* **macOS terminals:** Terminal, iTerm, Warp, Ghostty, kitty, WezTerm, Alacritty
* **Windows terminals:** Windows Terminal, Command Prompt, WezTerm, Alacritty

The app runs the bundled Akeyless CLI with a command like this (the values are found automatically):

```shell
akeyless connect --generate-key -t ubuntu@web-server-01 -c /team/ssh-issuer \
  -v bastion.example.com:2222 -g https://gw.example.com --source desktop-app \
  --ssh-legacy-signing-alg=true "--tunnel=-o StrictHostKeyChecking=accept-new" \
  --token ***
```

| Flag | Value                                                                                                     |
| :--- | :-------------------------------------------------------------------------------------------------------- |
| `-t` | `user@host`: the host is the item's Secure Remote Access host (or a `host:` tag); the user is the item's SSH user (or an `ssh-user:` tag), or the user you chose under **Connection options** |
| `-n` | The item, for SSH items other than a certificate issuer (for example, a static secret with a password)   |
| `-c` | The SSH certificate issuer                                                                                |
| `-v` | The SSH bastion (the Gateway's **Allowed SSH URL**)                                                       |
| `-g` | The item's Gateway                                                                                        |

* **Certificate items:** there is no password. The CLI signs a short-lived certificate, and the target trusts the issuer's CA (`TrustedUserCAKeys`).
* **Password items:** a static secret whose value is the SSH password. The bastion logs in with the password stored in Akeyless; the user signs in to the bastion with the certificate.
* **Requirement:** **Read** on the SSH certificate issuer. Without it, the CLI fails with `Failed to get ssh cert issuer access creds … 401`, and the app greys out terminals.
* **Host key:** on the first connection to a bastion, `ssh` trusts and saves its host key to `~/.ssh/known_hosts`. If the key later changes, `ssh` refuses the bastion and the app shows the command to remove the old key.
* If `akeyless connect` exits with an error within 8 seconds, the connect is reported as failed. The CLI's output stays in the terminal window.

## SSH in Visual Studio Code (Remote - SSH)

Visual Studio Code, and editors based on it (Cursor, Windsurf, VSCodium), open an SSH item through a bastion tunnel to the **host's own sshd**, signed in with the session's certificate. Nothing reads a secret.

### What happens

1. The app creates a key for the session, and the CLI signs it with the item's issuer for the SSH user.
2. The app opens a tunnel through the bastion to the host's port 22, on `127.0.0.1`.
3. It adds a `Host akeyless-<item>` block for the session to `~/.ssh/akeyless_pam_config`, with its own known-hosts file. The first time, it adds an `Include` line to the top of `~/.ssh/config` and keeps a copy of the previous file as `~/.ssh/config.before-akeyless-pam`.
4. It opens a new editor window connected to the host (`code --new-window --remote ssh-remote+akeyless-<item>`).

The session ends 30 seconds after the last editor connection closes, or on **Disconnect**. The `Host` block, key, and certificate are removed then.

### Requirements

* **SSH certificate issuer items only.** The host must trust the issuer's CA. Items where the bastion signs in with a password or key are greyed out ("Opens SSH certificate items only").
* **Read on the item's own issuer.** In two-issuer setups the certificate comes from another issuer, which the host does not trust, so the editor is greyed out.
* **The Remote - SSH extension** from Microsoft (`ms-vscode-remote.remote-ssh`). Install it once: in VS Code, open **Extensions**, search **Remote - SSH**, and install the one by Microsoft, or run:

  ```shell
  code --install-extension ms-vscode-remote.remote-ssh
  ```

  Without it, Connect stops before opening anything and shows these steps.
* **On the host:** `AllowTcpForwarding yes` in `sshd_config` (the OpenSSH default). The editor installs its server under the user's home directory, so the host needs internet access, or set `remote.SSH.localServerDownload` to `always`. Alpine hosts also need `libstdc++`.
* **Certificate lifetime:** the issuer's TTL. An open connection outlives it, but a reconnect after it expires fails; click **Connect** again.

The Mac App Store build does not offer code editors, because it has no Akeyless CLI.
