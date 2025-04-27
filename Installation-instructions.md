# Installation instructions

TigerSafe is not directly provided as an executable for security reasons. It must be installed from its source code, following the instructions provided in this page.

## Videos

The following videos show how to install TigerSafe depending on the OS (Operating System).\
Only one video is currently available, showing instructions for installing TigerSafe in Windows from scratch.

### Windows

[![Video showing how to install TigerSafe in Windows](https://github.com/user-attachments/assets/01d998fb-bfef-4447-9595-32f61daa5473)](https://www.youtube.com/watch?v=EX0UdMvTijw)

## Requirements

Before installing TigerSafe, the following dependencies must be installed:

 - JDK 17 or higher (Java Development Kit)
   <details>
   <summary>How to install JDK 17</summary>
   
   There are various ways of installing JDK 17. This section explains one way that is free.\
   You can download JDK 17 from:
    - Adoptium: https://adoptium.net/temurin/releases/?version=17&os=any&package=jdk
    - Oracle: https://www.oracle.com/java/technologies/downloads/#java17
   <br>

   After executing the downloaded installer, or just extracting and putting the JDK directory in a proper location, the `JAVA_HOME` and `Path` environment variables of the **System (not the current OS user)** must be set to point to it.
    - `JAVA_HOME` must be set to the JDK root directory path
    - `Path` must contain the JDK "bin" directory path (preferably at the beginning)
   <br>
   
   For example, in Windows, for JDK 17.0.13+11 downloaded from Adoptium, installed in `C:\Program Files\Eclipse Adoptium`:
    - `JAVA_HOME` must be set to `C:\Program Files\Eclipse Adoptium\jdk-17.0.13+11`
    - `Path` must contain `C:\Program Files\Eclipse Adoptium\jdk-17.0.13+11\bin` (preferably at the beginning)
   <br>
   
   Environment variables can be configured in your OS settings.\
   For example, in Windows 10, they can be modified by following these steps:
    - In the Windows search bar (in the task bar, usually at the bottom of the screen), type "envir" or "environment variables", and select `Edit the system environment variables`
    - Click `Environment Variables...` button at the bottom of the previously opened window
    - In the second section `System Variables`, find or add `JAVA_HOME` and `Path`
    - Edit them as explained before
    - Do not forget to save before closing all previously opened windows
   <br>
   
   You can check that the JDK is correctly installed by opening a Terminal (in Windows, search for "cmd" and select `Command Prompt`) and executing `java -version` command.\
   It should print something like:
   ```
   openjdk version "17.0.13" 2024-10-15
   OpenJDK Runtime Environment Temurin-17.0.13+11 (build 17.0.13+11)
   OpenJDK 64-Bit Server VM Temurin-17.0.13+11 (build 17.0.13+11, mixed mode, sharing)
   ```
   </details>
<br>

 - Maven 3.9 or higher
   <details>
   <summary>How to install Maven 3.9 or higher</summary>
   
   You can download it from: https://maven.apache.org/download.cgi
   
   Installation steps are provided in: https://maven.apache.org/install.html
   
   NB: In Windows, the `bin` directory path of Maven should be configured in the `Path` environment variable of the **System**, not of the current Windows user (like previously explained for JDK installation).
   </details>
<br>

 - In Windows, PowerShell 5.1 or higher (should already be installed on most modern Windows environments)
   <details>
   <summary>How to install PowerShell 5.1 or higher in Windows</summary>

   You can check your current PowerShell installed version by following these steps:
    - Type "cmd" in the Windows search bar (in the task bar, usually at the bottom of the screen), and select `Command Prompt`
    - In the opened terminal, type "powershell.exe", then press Enter
    - Type "$PSVersionTable", then press Enter
    - It should print something like:
   <br>

   ```
   Name           Value
   ----           -----
   PSVersion      5.1.19041.5247
   [...]
   ```
   In this example, the `PSVersion` starts with "5.1", PowerShell 5.1 is already installed.

   If you have an older PowerShell version, then you need to install a newer version (you are not forced to exactly install the version 5.1, for example you can install the version 6.0) of PowerShell.\
   To do so, you can follow the instructions provided in this page: https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-windows?view=powershell-5.1
   </details>

## Installation

To install TigerSafe, you first need to download its source code, then compile and install it.

### Download TigerSafe source code

It is recommended to use the `git` software to download the TigerSafe source code, because it allows to check the authenticity (and therefore security) of the downloaded source code. However, it is also possible to download TigerSafe from the GitHub website (if you decide to blindly trust GitHub).

<details>
<summary>How to download with Git (recommended)</summary>

If you don't already have `git` installed, you can download and install it following the official instructions on this page: https://git-scm.com/downloads

When `git` is installed, you can follow these instructions to download TigerSafe source code:
 - Create a directory where you want to install TigerSafe source code
 - Open a terminal in this directory.
   
   For example in Windows:\
   After installing `Git for Windows` (as you should have done from https://git-scm.com/downloads/win), you should be able to right click in your previously created directory and click `Open Git Bash here`.\
   If it's not the case, then you can do:
    - Type "cmd" in the Windows search bar (in the task bar, usually at the bottom of the screen), and select `Command Prompt`
    - Type `cd "<path to your previously created directory>"`, for example: `cd "C:\Users\tigeriodev\Desktop\TigerSafe"`, then press `Enter`
 - Type `git clone https://github.com/tigeriodev/tigersafe.git` (this command will download the source code), then press `Enter`
 - Type `cd tigersafe`, then press `Enter`
 - Type `git fsck` (this command will check the integrity (but not the digital signatures) of the downloaded source code), then press `Enter`.\
   It should print something similar to:
   ```
   Checking object directories: 100% (256/256), done.
   Checking objects: 100% (233/233), done.
   ```
   If you have any error, then the source code you downloaded is **potentially dangerous**, you should identify the issue and resolve it.
 - Optional: you can check the authenticity of the downloaded source code.

   If you installed `Git for Windows`, you should have `gpg` already installed and accessible from the Git Bash terminal (previously opened). You can check it by typing `gpg --version` in this terminal, then press `Enter`. It should print something similar to:
   ```
   gpg (GnuPG) 2.4.5-unknown
   libgcrypt 1.9.4-unknown
   Copyright (C) 2024 g10 Code GmbH
   License GNU GPL-3.0-or-later <https://gnu.org/licenses/gpl.html>
   This is free software: you are free to change and redistribute it.
   There is NO WARRANTY, to the extent permitted by law.
   [...]
   ```

   If you don't have `gpg` installed, you can download it from the "GnuPG binary releases" section in https://www.gnupg.org/download/

   You can then import the public keys of the author of TigerSafe (tigeriodev), to make `git` able to check (with `gpg`) that the commits (containing the source code) are signed by the real author of TigerSafe.\
   In order to find the public keys of the real author of TigerSafe, you can decide to trust one or several independent authorities, among:
    - GitHub: https://github.com/tigeriodev/tigersafe/blob/main/authenticity/tigeriodev-public-keys.asc
    - WebArchive:
      - https://web.archive.org/web/20250116173036/https://github.com/tigeriodev/tigersafe/blob/main/authenticity/tigeriodev-public-keys.asc
      - https://web.archive.org/web/20250116173317/https://raw.githubusercontent.com/tigeriodev/tigersafe/refs/heads/main/authenticity/tigeriodev-public-keys.asc
      - https://web.archive.org/web/20250116173007/https://github.com/tigeriodev/tigersafe
      - https://web.archive.org/web/20250116173228/https://github.com/tigeriodev/tigersafe/tree/main/authenticity
      - https://web.archive.org/web/20250116175308/https://github.com/tigeriodev/tigersafe/releases/tag/v1.0.0
    - archive.ph:
      - https://archive.ph/HRwh7
      - https://archive.ph/roIjW
    - timestamps of the hash of the signed (with gpg) commits (in the `authenticity/timestamps` directory of the project) of the author by several independent authorities (these hashes and the datetime of timestamp should match with the commits data that you can see with `git log` command).

   All these independent sources give you the possibility to check that:
    - TigerSafe was indeed released on 16/01/2025 by tigeriodev (no other project with similar source code can be timestamped by independent authorities before this datetime)
    - The file `tigeriodev-public-keys.asc` in the `authenticity` directory that is on your computer (that you downloaded following the previous steps) contains (only) the public keys of the real author of TigerSafe (if it's not the case, there is an issue that you need to identify and resolve).
  
   After checking that the file `authenticity/tigeriodev-public-keys.asc` contains (only) the public keys of the real author of TigerSafe, you can import it in `gpg` by typing: `gpg --import ./authenticity/tigeriodev-public-keys.asc`, then press `Enter`.\
   You should see something similar to:
   ```
   gpg: key 12A18D09B9DBC290: public key "tigeriodev (TigerSafe) <tigeriodev@tutamail.com>" imported
   gpg: Total number processed: 1
   gpg:               imported: 1
   ```

   You can now check at any time that the commits that are on your computer are signed by the author of TigerSafe:\
   Type `git log --show-signature`, then press `Enter`.
   It should print something similar to:
   ```
   commit 8bc2f4ff160a03576dcab514ba9687f64959939d (HEAD -> main, tag: v1.0.0)
   gpg: Signature made Thu Jan 16 17:03:28 2025
   gpg:                using RSA key 3A5CFE0110DD839D5FB559E09D34EDE4588F0DC5
   gpg: Good signature from "tigeriodev (TigerSafe) <tigeriodev@tutamail.com>" [ultimate]
   Primary key fingerprint: 4ED5 8B60 BA1D 1E0C 9219  0CCB 12A1 8D09 B9DB C290
        Subkey fingerprint: 3A5C FE01 10DD 839D 5FB5  59E0 9D34 EDE4 588F 0DC5
   ```
   All the commits should have a `Good signature from "tigeriodev (TigerSafe) <tigeriodev@tutamail.com>"` `using RSA key 3A5CFE0110DD839D5FB559E09D34EDE4588F0DC5`.\
   If it's not the case, the source code on your computer is **potentially dangerous**, you should identify the issue and resolve it.
</details>

<details>
<summary>How to download with GitHub (not recommended)</summary>

This download method is **not recommended**.\
You can download TigerSafe project from the GitHub website following these instructions:
 - Open this webpage: https://github.com/tigeriodev/tigersafe/releases
 - Find the latest release, which has both its tag ("v.X.Y.Z") and commit hash (just below) marked with a green signed checkmark, and click one of the `Source code` link.\
  For example, for the version 1.0.0, the tag "v1.0.0" and the commit hash "8bc2f4f" are followed by a green signed checkmark as you can see in this screenshot:
  
  ![download-from-github-release](https://github.com/user-attachments/assets/09fe930a-9213-4e6a-81df-92fe811616ea)

 - Extract the downloaded archive file in a directory (you can place this archive file where you want, then right click on it and click `"Extract here`")
</details>

### Install in Windows

For security reasons, TigerSafe needs a special installation to be correctly installed and securely used in Windows, which requires **admin privileges** (only during the installation, when TigerSafe is installed it can be executed by any Windows user, even non admin).

You just need to execute (double click) the `install.bat` file in the `install\windows` directory of TigerSafe source code (downloaded following the previous instructions).\
A window will be opened, giving you interactive instructions.\
When you are requested to provide a custom path (of a file/directory), you should not type any and press `Enter` (except if you have a special environment).\
The interactive questions are made in a way that dangerous decisions require to type something, and therefore most of the time you can just press `Enter` without typing anything.

The installation can take some minutes to complete, and will open a lot of windows (**you should not close these windows manually**, and you should follow the eventual instructions that will appear in them).\
At the end, a green successful message should appear if TigerSafe has been correctly installed and can be used, followed by an explanation of what has been installed and how to use TigerSafe.\
You can then start using TigerSafe, following the [User tutorial](https://github.com/tigeriodev/tigersafe/wiki/User-tutorial).

**If you encounter any error**, you **should not close the installer (or the several windows that it will open) manually**, it should automatically close by itself. You can just answer the eventual questions that will appear, and press `Enter` when you are invited to do so. If you don't know how to resolve an issue, you can ask for help here: https://github.com/tigeriodev/tigersafe/issues.

<details>
<summary>Explanation of the TigerSafe installation for Windows</summary>

TigerSafe is installed at the chosen `<installPath>` path, usually `C:\Program Files\TigerSafe` (this installation is valid for 5 years, after that period it must be reinstalled, but the stored data can be kept for life).\
It can be launched by any Windows user by executing: `<installPath>\win\launcher.bat` or `<installPath>\win\launcher.ps1` or eventually the chosen shortcut file (but cannot be launched simultaneously several times).

When TigerSafe is launched, it is effectively executed by the special `TigerSafeUser` Windows user (who can have a different name), who has his own files and Windows environment. Therefore, you cannot see and use your own Windows files and directories (of your Windows user) in TigerSafe, but instead you can see and use the files and directories of `TigerSafeUser` Windows user.

**WARNING:** For security reasons, TigerSafe can automatically close itself, and unfortunately it can happen when opening `This PC` section of Windows file browser through TigerSafe. But it should not happen when just unfolding this section (to see and open its contents on the left), without clicking on it (without opening it directly).\
Therefore, you should use the following directory to store files and directories used in TigerSafe: `C:\Users\<name of TigerSafeUser>\.tigersafe` which should be available in `Quick Access` on the left of Windows file browser when opening a file/directory through TigerSafe.\
If this automatic closing mechanism prevents the use of TigerSafe, you can try disabling it by executing as administrator: `<installPath>\win\disable-monitoring.ps1` (right click on this file, then click `Execute with PowerShell`).\
However, this is not recommended, the underlying issue should be identified and resolved instead.

For security reasons, TigerSafe installation directory (`<installPath>`) is "locked" (its Windows permissions should prevent anyone, including Administrators and SYSTEM, to modify it). When needed (typically when needing to change some execution arguments of TigerSafe), it can be unlocked by executing as administrator: `<installPath>\win\unlock-install.ps1` (right click on this file, then click `Execute with PowerShell`) and then can be locked back with: `<installPath>\win\lock-install.ps1`

TigerSafe can be uninstalled by executing as administrator: `<installPath>\win\uninstall.ps1` (right click on this file, then click `Execute with PowerShell`)
</details>

### Install in Unix (Linux, MacOS...)

In order to install TigerSafe in a Unix operating system (Linux, MacOS...), you just need to open a terminal in the `install/unix` directory of the TigerSafe source code.\
Then type the following commands:
```
chmod +x install.sh
./install.sh
```

The `install.sh` script will require superuser (sudo) permission in order to protect the installed TigerSafe files.\
At the end, a successful message should appear if TigerSafe has been correctly installed and can be used, followed by an explanation of what has been installed and how to use TigerSafe.\
You can then start using TigerSafe, following the [User tutorial](https://github.com/tigeriodev/tigersafe/wiki/User-tutorial).

If you encounter a problem and don't know how to resolve it, you can ask for help here: https://github.com/tigeriodev/tigersafe/issues.

## Update TigerSafe to a new version

If an old version of TigerSafe is already installed on your computer and you want to install a new version, then **you should first make a backup of all your safe files** (see how to do so in the [User tutorial](https://github.com/tigeriodev/tigersafe/wiki/User-tutorial#backup)).\
After having created a backup of all your safe files, you must **check if there is a modification of the safe data encryption mechanism** between the old version of TigerSafe you have and the new one you want to install. This information should be written in at least one of the description of the versions listed here: https://github.com/tigeriodev/tigersafe/releases \
If there is a modification of the safe data encryption mechanism and you want to keep your data (stored passwords), you need to follow the instructions provided in the [User tutorial](https://github.com/tigeriodev/tigersafe/wiki/User-tutorial#update-tigersafe).

In any case, to replace your old installation of TigerSafe with a new version, you just need to follow the same instructions that are provided in this page, in the previous `Installation` section. In other words, you need to download the source code of the new version of TigerSafe you want to install, then execute its installation script and answer the questions it will ask.\
The installation script will ask you if TigerSafe is already installed and where, you need to answer the location of your current (old) installation of TigerSafe (if you installed TigerSafe with default settings just press `Enter` key).\
It will then ask you if you want to uninstall TigerSafe, you need to answer yes (only if you have made a backup of your safe files as previously explained, otherwise stop the script).

If you are in Windows, it will also ask you if you want to keep (or delete) the specific Windows user used by your (old) TigerSafe installation, you **should** answer yes to easily keep your old data (passwords...). If you do not keep this Windows user, then you will have to manually copy files from this user to the new Windows user of the new installation of TigerSafe.\
The installer will later ask you if you want to use the already existing specific Windows user (that you should have kept as previously explained) for your new installation of TigerSafe, you should answer yes.

At the end of the installation script, the new version of TigerSafe should be installed and replacing your old version.

