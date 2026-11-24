The ShoutingToad SEO Spider is a website crawler that audits your site for over 300 SEO issues to help improve both SEO, and UX and more. It is free and open source (AGPL-3.0), and runs on Windows, macOS and Linux. This page explains how to install it on each system, what every installer option does, how to update it, how to remove it and how to build it yourself.

## Download

Every release is published on the GitHub releases page:
**https://github.com/NDcompany/ShoutingToad/releases/latest**

| System | File to download | Notes |
| --- | --- | --- |
| Windows 10/11 (64-bit) | `ShoutingToad-Setup-x64.exe` | Standard installer. No administrator rights needed. Recommended for most Windows users. |
| Windows, portable | `shouting-toad-x86_64-pc-windows-msvc.zip` | Unzip and run. Nothing is installed. |
| macOS (Apple Silicon: M1, M2, M3…) | `ShoutingToad-aarch64-apple-darwin.app.zip` | Unzip and drag into Applications. |
| macOS (Intel) | `ShoutingToad-x86_64-apple-darwin.app.zip` | Same as above. |
| Linux (x86-64) | `shouting-toad-x86_64-unknown-linux-gnu.tar.gz` | Extract, then run `./install_linux.sh`. |

The same program file is both the desktop app and the [command-line tool](Command-Line): run it with no arguments to open the window, or with a command such as `crawl` to use it in a terminal.

## System requirements

| | Requirement |
| --- | --- |
| Windows | Windows 10 or 11, 64-bit (x64). The installer refuses to run on older Windows versions or 32-bit systems. |
| macOS | macOS 11 (Big Sur) or newer, on Apple Silicon or Intel. |
| Linux | 64-bit x86 with a graphical desktop (X11 or Wayland) for the app. The command line works without a desktop. Other CPU types: build from source. |
| Disk space | About 20 MB for the program. Saved crawls are compressed, but large crawls (tens of thousands of URLs) can take tens of megabytes each. |
| Memory | Grows with the crawl size. A few thousand URLs need little; very large crawls (hundreds of thousands of URLs) need several GB. |
| Network | Access to the sites you crawl. ShoutingToad has no account, no licence server and no telemetry. |
| Optional | Google Chrome, Chromium or Microsoft Edge, only if you want [JavaScript rendering](JavaScript-Rendering). Nothing is downloaded for it; ShoutingToad uses the browser already on your computer. |

## Windows: the installer

### Before you start: the SmartScreen warning

The installer is not code-signed, so the first time you run it Windows SmartScreen may show a blue window saying **Windows protected your PC** because it does not recognise the app. This warning is about the missing signature, not about anything the installer does.

1. Click **More info**.
2. Click **Run anyway**.

If your organisation blocks unsigned programs, use the portable zip or ask your IT team to allow the file. You can check the file came from the official project by downloading it only from the GitHub releases page above.

### Step 1: choose who to install for

Double-click `ShoutingToad-Setup-x64.exe`. The first window asks whether to install for you only or for everyone who uses the computer.

![Select Setup Install Mode window with the two choices](images/installation-01-install-mode.png)

1. **Install for me only (recommended)**: installs into your own user profile. No administrator rights are needed, and only your Windows account gets the shortcuts and the file association.
2. **Install for all users**: installs into `C:\Program Files\ShoutingToad` for every account on the computer. The shield icon means Windows will ask for an administrator password.

Pick **Install for me only** unless several people share the computer and all need ShoutingToad. Both choices install exactly the same program.

| Choice | Default folder | Shortcuts and file association | PATH entry (if chosen) | Needs admin |
| --- | --- | --- | --- | --- |
| Install for me only | `%LOCALAPPDATA%\Programs\ShoutingToad` (in your user profile) | Your account only | Your user PATH | No |
| Install for all users | `C:\Program Files\ShoutingToad` | Every account | The system PATH | Yes |

> **Tip for IT teams:** the installer accepts the standard Inno Setup switches. `/CURRENTUSER` or `/ALLUSERS` skips this question, `/DIR="…"` sets the folder, and `/SILENT` or `/VERYSILENT` installs without the wizard.

### Step 2: choose the installation folder

![Select Destination Location page with the folder box and Browse button](images/installation-02-destination.png)

1. The folder ShoutingToad will be installed into. The default (described in the table above) is fine for almost everyone. (The folder is blurred in this screenshot because it was a test folder.)
2. **Browse…** lets you pick another folder.

The page also shows how much disk space is needed (about 20 MB). Click **Next**.

### Step 3: choose the additional tasks

![Select Additional Tasks page with three checkboxes](images/installation-03-tasks.png)

| # | Option | What it does | Default |
| --- | --- | --- | --- |
| 1 | **Create a desktop shortcut** | Puts a ShoutingToad icon on your desktop. A Start-menu shortcut is always created, whether or not you tick this. | Ticked |
| 2 | **Add shouting-toad to PATH (use the command line and CI mode from any terminal)** | Adds the installation folder to your PATH so you can type `shouting-toad crawl https://example.com` in any Command Prompt, PowerShell or Windows Terminal window. For a per-user install it changes your user PATH; for an all-users install it changes the system PATH. The uninstaller removes the entry again. Open a new terminal window after installing for the change to take effect. | Not ticked |
| 3 | **Open .shoutingtoad crawl files with ShoutingToad** | Registers the `.shoutingtoad` file type, so double-clicking a saved crawl opens it in the app (see [Saving, opening and exporting](Saving-Opening-and-Exporting)). | Ticked |

Tick **Add shouting-toad to PATH** if you plan to use the [command line](Command-Line) or run ShoutingToad in scripts. You can still use the command line without it by typing the full path to the program, for example `"%LOCALAPPDATA%\Programs\ShoutingToad\shouting-toad" --version`. Click **Next**.

### Step 4: check and install

![Ready to Install page listing the folder and the chosen tasks](images/installation-04-ready.png)

The **Ready to Install** page summarises the folder and the tasks you chose. Click **Back** to change anything, or **Install** to copy the files. Installing takes a few seconds. The installer copies four files: `shouting-toad.exe` (the desktop app), `shouting-toad.com` (the same program built for terminals; see [The command-line build](#windows-the-command-line-build-shouting-toadcom)), `README.md` and `LICENSE.txt`, plus its own uninstaller.

If an older version of ShoutingToad is running, the installer offers to close it first so the program file can be replaced.

### Step 5: finish

![Completing the Setup Wizard page with the Launch ShoutingToad checkbox](images/installation-05-finish-launch.png)

The last page has a **Launch ShoutingToad** checkbox, ticked by default. Leave it ticked to open the app straight away, or untick it to just close the installer.

![Finish page with Launch unticked and the Finish button](images/installation-06-finish.png)

Click **Finish**. You can now start ShoutingToad from the Start menu (type "ShoutingToad") or from the desktop shortcut. Continue with the [Quick start](Quick-Start).

## Windows: the portable zip

The portable zip contains `shouting-toad.exe` (the desktop app) and `shouting-toad.com` (the terminal build, see below). Keep both in the same folder. Nothing is installed, so it is handy on locked-down computers or a USB stick.

1. Download `shouting-toad-x86_64-pc-windows-msvc.zip`.
2. Right-click the zip and choose **Extract All…**.
3. Double-click `shouting-toad.exe`. SmartScreen may show the same "More info → Run anyway" warning as the installer.
4. For the command line, open a terminal in that folder and type `.\shouting-toad --help` (PowerShell) or `shouting-toad --help` (Command Prompt).

The portable version creates no shortcuts, does not open `.shoutingtoad` files on double-click and is not on your PATH. Settings you change in the app are still remembered for your Windows account. To remove it, delete the folder.

## Windows: the command-line build (shouting-toad.com)

On Windows, ShoutingToad ships as two files side by side in the same folder:

| File | What it is | Used when |
| --- | --- | --- |
| `shouting-toad.exe` | The desktop build. It opens the window and never shows a console window. | Start menu, desktop shortcut, double-clicking the file or a `.shoutingtoad` crawl. |
| `shouting-toad.com` | The console build of the same program (same version, same commands). | Typing `shouting-toad …` in Command Prompt, PowerShell or Windows Terminal. |

**Why two files?** A Windows program is either a windowed program or a console program. A windowed program started from a terminal returns immediately: the terminal does not wait for it, its output is not shown reliably and its exit code is lost. That would break scripts and CI quality gates. The `.com` file is the console build, so the terminal waits for it, shows its progress and output, and receives its [exit code](Command-Line) (for example `2` when `--fail-on high` finds high-priority Issues).

**You don't need to type `.com`.** When you type `shouting-toad` without an extension, Windows tries `.com` before `.exe` (that order comes from the `PATHEXT` setting), so terminals automatically run the console build while shortcuts keep opening the desktop app. With **Add shouting-toad to PATH** ticked, this works in any folder:

```powershell
shouting-toad --version
shouting-toad crawl https://example.com --out report --fail-on high
echo $LASTEXITCODE        # PowerShell; in Command Prompt use: echo %ERRORLEVEL%
```

Running `shouting-toad` with no arguments (or with just a `.shoutingtoad` file) from a terminal opens the desktop window; the terminal then waits until you close it. In a folder that is not on your PATH, PowerShell needs `.\shouting-toad` (PowerShell does not run programs from the current folder by name).

## macOS

1. Download the zip for your Mac: `ShoutingToad-aarch64-apple-darwin.app.zip` for Apple Silicon (M1 and newer) or `ShoutingToad-x86_64-apple-darwin.app.zip` for Intel Macs. (Apple menu → **About This Mac** shows which chip you have.)
2. Double-click the zip to unpack **ShoutingToad.app**.
3. Drag **ShoutingToad.app** into your **Applications** folder.
4. The first time only: **right-click** (or Control-click) ShoutingToad in Applications and choose **Open**, then click **Open** again in the dialog.

Step 4 is needed because the app is not notarised by Apple, so Gatekeeper refuses to open it with a normal double-click the first time. After you have opened it once this way, it opens normally. If macOS still refuses, open **System Settings → Privacy & Security** and click **Open Anyway** next to the message about ShoutingToad.

To use the command line on a Mac, call the program inside the app bundle, for example:

```bash
/Applications/ShoutingToad.app/Contents/MacOS/shouting-toad crawl https://example.com --out report
```

To remove it, drag ShoutingToad from Applications to the Bin.

## Linux

### From the release archive

```bash
tar -xzf shouting-toad-x86_64-unknown-linux-gnu.tar.gz
./install_linux.sh
```

The install script:

| Run as | Program installed to | Menu entry and icon |
| --- | --- | --- |
| Your normal user | `~/.local/bin/shouting-toad` | `~/.local/share/applications` and `~/.local/share/icons` |
| root (`sudo ./install_linux.sh`) | `/usr/local/bin/shouting-toad` (all users) | `/usr/share/applications` and `/usr/share/icons` |

It adds a **ShoutingToad** entry (with the toad icon) to your desktop's application menu. It does not register the `.shoutingtoad` file type, so open saved crawls with **File → Open crawl…** or your file manager's **Open With** menu. If `~/.local/bin` is not on your PATH, the script tells you so; add it to your shell profile to run `shouting-toad` from a terminal.

### Straight from GitHub

This downloads the latest release and installs it in one go (x86-64 only):

```bash
curl -fsSL https://raw.githubusercontent.com/NDcompany/ShoutingToad/main/installer/install_linux.sh | bash
```

### Uninstalling on Linux

Run `uninstall_linux.sh` from the archive (or from the `installer` folder of the source code) as the same user you installed with, or as root for a system-wide install. It removes the program, the menu entry and the icon. Saved settings, if any, are left in `~/.local/share/ShoutingToad`; delete that folder too if you want a completely clean removal.

## Building from source

You need the stable [Rust toolchain](https://rustup.rs), version 1.87 or newer.

```bash
git clone https://github.com/NDcompany/ShoutingToad.git
cd ShoutingToad
cargo build --release      # the program is written to target/release/
cargo test                 # optional: runs the unit and end-to-end tests
```

On Linux, install the windowing libraries first:

```bash
sudo apt install libxcb-render0-dev libxcb-shape0-dev libxcb-xfixes0-dev libxkbcommon-dev libgl1-mesa-dev
```

After building you can install your own build with the same scripts:

- Linux: `./installer/install_linux.sh` (it picks up `target/release/shouting-toad`).
- Windows: `powershell -ExecutionPolicy Bypass -File installer\install_windows.ps1`. This script installs for the current user into `%LOCALAPPDATA%\Programs\ShoutingToad`, creates Start-menu and desktop shortcuts, adds the folder to your user PATH (add `-NoPath` to skip that) and registers an uninstaller under *Settings → Apps*. If a `shouting-toad.com` sits next to the program it installs (as in the release zip), it is copied too.
- macOS: `installer/package_macos.sh` builds `dist/ShoutingToad.app`, which you then drag into Applications.

## Updating

ShoutingToad does not update itself and never checks for updates in the background. To update:

- **Windows installer:** download the new `ShoutingToad-Setup-x64.exe` and run it. It recognises the existing installation and replaces the program in place; your settings and saved crawls are kept. You do not need to uninstall first.
- **Portable zip:** replace `shouting-toad.exe` with the new one.
- **macOS:** replace ShoutingToad.app in Applications with the new one.
- **Linux:** run the new archive's `install_linux.sh`, or the `curl … | bash` line again.

The version number is shown at the top right of the window (for example `v1.0.0`) and in **Help → About ShoutingToad**. In a terminal, `shouting-toad --version` prints it. Release notes are on the releases page.

Updating never touches your saved `.shoutingtoad` crawl files or exported reports.

## Uninstalling on Windows

1. Open **Settings → Apps** (on Windows 10: **Settings → Apps → Apps & features**).
2. Type **ShoutingToad** in the search box.
3. Click **ShoutingToad SEO Spider**, then **Uninstall**, and confirm.

![Windows Settings, Apps & features filtered to ShoutingToad SEO Spider with the Uninstall button](images/installation-07-settings-apps.png)

The uninstaller asks you to confirm:

![Uninstall confirmation dialog with Yes and No](images/installation-08-uninstall-confirm.png)

Click **Yes**. When it has finished it says so:

![Message saying ShoutingToad SEO Spider was successfully removed](images/installation-09-uninstall-done.png)

The uninstaller removes the program, the Start-menu and desktop shortcuts, the `.shoutingtoad` file association and the PATH entry (if you added one). It does **not** delete your saved crawls or exported reports, wherever you saved them, and it leaves the app's remembered settings in your user profile.

You can also run the uninstaller directly: it is `unins000.exe` in the installation folder (add `/VERYSILENT` to remove ShoutingToad without any windows).

## Common questions

**Do I need administrator rights?** No, not for **Install for me only**, the portable zip, macOS or a per-user Linux install.

**Is it safe that SmartScreen or Gatekeeper warns me?** The warnings appear because the builds are not code-signed or notarised, which costs money and is not done for this free project. Download only from the official GitHub releases page. The source code is public, so you can also [build it yourself](#building-from-source).

**Can I install it on a server without a desktop?** Yes. Use the Linux archive or the portable Windows zip and run the [command line](Command-Line) commands; the window is never opened.

**Where are my settings stored?** In your user account's application data (a `ShoutingToad` folder). They include your Spider settings, theme, last URL and the URL list from List mode. API keys for AI providers and the Chrome UX Report are never written to disk.

**What does the `.shoutingtoad` file association do?** Double-clicking a saved crawl file opens it in ShoutingToad, the same as **File → Open crawl…**.

## Next steps

- [Quick start](Quick-Start): your first crawl in a few minutes.
- [The interface](The-Interface): a tour of the window.
- [Command line](Command-Line): use ShoutingToad from a terminal or in CI.
