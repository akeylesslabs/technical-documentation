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

Both certificate-based and password-based SSH items are supported. The user never sees a password: the bastion signs in to the target.

**Requirement:** **Read** on the SSH certificate issuer. Without it, terminals are greyed out and the browser still works.

## SSH in Visual Studio Code (Remote - SSH)

Visual Studio Code, and editors based on it (Cursor, Windsurf, VSCodium), can open an SSH item. Choose the editor under **Open with** and click **Connect**: a new editor window opens, connected to the host. The session ends when the last editor window for it closes, or on **Disconnect**.

### Requirements

* **SSH certificate issuer items only.** The host must trust the issuer's CA. Other SSH items show the editor greyed out ("Opens SSH certificate items only").
* **Read on the item's own issuer.**
* **The Remote - SSH extension** from Microsoft. Install it once: in VS Code, open **Extensions**, search **Remote - SSH**, and install the one by Microsoft, or run:

  ```shell
  code --install-extension ms-vscode-remote.remote-ssh
  ```

* **On the host:** TCP forwarding allowed in `sshd_config` (the OpenSSH default), and internet access so the editor can install its server.
