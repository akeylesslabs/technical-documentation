---
title: Install the Desktop App
deprecated: false
hidden: false
metadata:
  robots: index
---
Download the app from the **Akeyless Artifacts** page: [artifacts.akeyless.io → Modern PAM desktop app](https://artifacts.akeyless.io/#sra-desktop).

1. Open [https://artifacts.akeyless.io/#sra-desktop](https://artifacts.akeyless.io/#sra-desktop). You can also open [artifacts.akeyless.io](https://artifacts.akeyless.io) and choose **Modern PAM desktop** under **Jump to**.
2. The latest release is selected. To install an older version, pick it from the release list.
3. Under **Downloads**, choose your platform:
   * **macOS**: click **Download** to get `modern-pam-desktop-macos-<version>.pkg`, then open the `.pkg` and follow the installer.
   * **Windows**: click **Open Store** to open the app in the [Microsoft Store](https://apps.microsoft.com/detail/9PP5DG009TMW), then click **Get** or **Install**.

| Platform    | Package                                   | Notes                                                                                                                                                                 |
| :---------- | :---------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **macOS**   | `modern-pam-desktop-macos-<version>.pkg`  | Apple Silicon. Includes the bundled Akeyless CLI.                                                                                                                     |
| **Windows** | Microsoft Store                           | Windows x64. Includes the bundled Akeyless CLI. Published only on the Microsoft Store: the Store version is signed, so SmartScreen and Smart App Control do not block it, and the Store keeps it up to date. |

Each release on the Artifacts page also lists what changed, the minimum Gateway version (currently **5.6.0**), and the version of the bundled Akeyless CLI.

Both builds open every kind of item (see [Connect from the Desktop App](doc:connect-from-the-desktop-app)): browsers, installed terminals (Terminal, iTerm, Warp, Ghostty, kitty, WezTerm, Alacritty on macOS; Windows Terminal, Command Prompt, WezTerm, Alacritty on Windows), database and Kubernetes apps, code editors, and remote desktop apps (Windows App on macOS, Remote Desktop Connection or Windows App on Windows). The app always uses its own bundled Akeyless CLI, never a CLI you installed yourself.

> 📘 Mac App Store build
>
> A build distributed through the Mac App Store opens items in **browsers only**. The App Sandbox does not allow the Akeyless CLI, so terminals, database apps, Kubernetes apps, and remote desktop apps are not listed. To use them, install the `.pkg` from the Artifacts page.

Closing the main window keeps the app running in the menu bar (macOS) or system tray (Windows), together with its open sessions. Use **Quit** to exit and end the sessions.


## Updating

Install a newer version the same way: download the latest `.pkg` from the Artifacts page on macOS, or let the Microsoft Store update the app on Windows. Quit the app first (from the menu bar or tray), because only one copy runs at a time.

## Running in the background

Closing the main window keeps the app running in the menu bar (macOS) or system tray (Windows), together with its open sessions. Use **Quit** to exit; quitting ends the sessions the app holds open.

## Light and dark appearance

The app starts in **Light**. Choose **Light**, **Dark**, or **System** with the switch in the header (next to your name) or on the sign-in page, or under **Appearance** in the account menu. **System** follows macOS or Windows, including automatic switching. The choice is kept on this computer.
