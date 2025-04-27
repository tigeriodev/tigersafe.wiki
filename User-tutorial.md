# User tutorial

This tutorial provides steps to learn how to use TigerSafe, but also tips and tricks to master it.

## Getting started

Firstly, you can **change the language of displayed texts** by clicking the `Config` button in the first interface of TigerSafe.

![safe-selection-ui-config-btn](https://github.com/user-attachments/assets/2bfa29d2-df6f-46ce-b693-09c140d6d879)

In the opened global config interface, you can change the `language` parameter, then save and close the global config.

![global-config-lang](https://github.com/user-attachments/assets/723812a7-f3a5-4849-b368-94e72058085d)

In the first interface of TigerSafe, you can create a new safe file by clicking the `Create new safe` button. A new interface appears, where you must specify the directory in which you want to create the safe file, the name of that safe file, and a strong password.

![safe-creation-ui](https://github.com/user-attachments/assets/a06645c2-140d-451b-bbc1-5fe5b9c71d42)

You can put your mouse on a field to display its description and get more information of its role.\
When a field value is invalid, a red explanation appears.\
The directory and file name defined in this interface are just used for the creation, they can be modified later like any normal file.\
The defined password must be remembered, there is no way to restore the safe file contents if you forget it. It can be modified later in the TigerSafe interface (in the `Config` tab).

After creating the safe file, the first interface of TigerSafe should be automatically opened with the safe file path already filled. You just have to type again the previous password and press `Enter` key to open the safe you just created (if you forgot the password, then you can just delete the safe file you created previously (like you would do for any normal file), and recreate a new safe file following previous instructions).\
If you correctly typed the password, the safe contents interface should appear, with the `Passwords` tab selected.\
Example of this interface when it will be filled:

![safe-contents-example](https://github.com/user-attachments/assets/1d4e86cf-0ec2-4c9f-99ef-3d5e1896aa5e)

Your safe is currently empty, to **add a new password entry** just click the `Add` button at the bottom left of the interface.\
The interface shows you the fields of the password entry you are about to create. The `Name` and `Password` fields are highlighted in red because they are currently invalid because a password entry must have an unique non empty name, and a non empty password (the fields also have a maximum length, defined in function of the type of characters you put, which should never be reached for any normal use of the software).\
You can fill the `Name` and `Password` fields with anything you want. You can show the password value (hidden by default) with the `Show` button (eye icon).\
You can **generate a random password** with the button with a dice icon. A popup appears, allowing you to define the characters and the length of the password to generate.

![generate-random-password-popup](https://github.com/user-attachments/assets/f56078ee-2ef2-4bbb-9a6b-e3c0f22e817e)

The `Custom characters` option, if ticked, allows you to define all characters that are not included by the previous ticked characters sets. The characters must be specified one after each other, without any space or comma separator.\
The maximum and minimum length of the password to generate can be quickly defined with buttons, but can also be set manually by selecting all the digits of the current value and write the new value. You should define the maximum before the minimum, because the minimum value is automatically updated to always be lower than the maximum.\
When the settings are correctly defined, you can press as many times as you want the `Generate random password` button. You can show the generated password with the button next to it that has an eye icon. You can even manually modify it (for example to remove a character unsupported by a certain website).\
When you are satisfied with the generated password, you can click the `Validate password` button. The generated password will be set to the currently selected password entry.

`Site` field is optional and allows you to provide the website of the account associated to the password entry, which can be used to filter password entries.

`Info` field is optional and allows you to provide any additional information you want.

`TOTP` field is optional and allows you to store a TOTP token, used for 2FA (two-factor authentication) by most websites.\
To configure it, you must get the TOTP URI of your account, usually provided as a QR Code and a button to display its secret as a character string in the settings of your account in the website for which you want to configure 2FA.\
If you have the secret as a string of characters, you can directly copy and paste it in TigerSafe.\
Otherwise, to convert the QR Code to text, you can for example use one of these options:
 - a smartphone QR Code decoder application
 - online tools like https://zxing.org/w/decode.jspx
 - Google Lens in Google Chrome browser (right click on the webpage displaying the QR Code, select "Search with Google Lens", select the QR Code in the page, and finally copy its URL)
 - install and execute ZXing software following the instructions for "javase": https://github.com/zxing/zxing/wiki/Getting-Started-Developing#javase

The Edit mode must be enabled in order to click the `Configure TOTP` button.

![totp-configure-btn](https://github.com/user-attachments/assets/fe8e4721-e545-46ea-ba82-3681d3c912ed)

If the provided TOTP URI is valid, you can close the TOTP configuration with the config button at the end of the line, and the current and next authentication codes should be displayed.\
Example of displayed codes:

![totp-codes](https://github.com/user-attachments/assets/27a256c5-1c80-494a-a1be-ae0c7f95c306)

The previously added password entry is **not yet saved**. An orange banner at the bottom of the interface reminds you of it. You can click the `Show changes` button in this banner.

![unsaved-banner](https://github.com/user-attachments/assets/5f698ee5-4e15-4cda-9524-dca4f6096672)

A page is opened, showing you all unsaved modifications in your stored data.
Example of this page:

![review](https://github.com/user-attachments/assets/72b99976-d846-4200-887f-b6ae83875b0e)

There should be 1 folded added password entry in green. You can click it to unfold it. It shows all the fields value of that added password entry, as you previously typed them. You cannot modify them here. If you didn't wanted to add this password entry, you could cancel it with the `Cancel this addition` button.\
Finally, you can click the `Save changes` button to definitely **update your safe file**. A warning popup reminds you that saving is irreversible (it will replace your safe file to make it store the new data), and therefore should be done carefully (you can make a backup (a copy of the safe file) when needed).\
If for any reason, the safe file could not be updated (changes could not be saved), then the original safe file (as it was before opening it in TigerSafe with its password) should remain unchanged (not altered), still containing initial data (before changes).\
The safe file is modified only when TigerSafe could successfully check that it is readable (all data can be decrypted and is correct).

You can open back the `Passwords` tab by clicking its button at the top of the interface.\
You can select your unique password entry (that you created just before) by clicking it in the list on the left of the interface.\
If you want to **modify this password entry**, you first need to enable the `Edit mode` with the checkbox at the bottom of the password entry data. When the `Edit mode` is enabled, the fields can be modified, otherwise they are only readable.\
You can for example modify the name, then click again the `Show changes` button at the bottom of the interface. The review section shows you that the `Name` field was modified, and gives you the possibility to revert this modification with the rollback button (arrow icon) at the end of the line of the `Name` field. If you click this button (and if you only modified the `Name` of the password entry), the password entry disappears from the review section, because there is no longer any unsaved change in the stored data of the safe.

You can return to the `Passwords` tab and select again your unique password entry.\
To **delete this password entry**, you can click the `Delete` button at the bottom of its data. A confirmation popup will appear, and after confirmation, you must save the changes like before to update the safe file. Otherwise this password entry will remain in your safe file, and will be available if you close and reopen your safe with TigerSafe.\
You can also restore this deleted password entry through the review interface (with the `Show changes` button at the bottom of the interface, as seen before) with the `Cancel this deletion` button.

You can now open the `Config` tab with the button at the top of the interface.\
Different operations can be done in this tab, for example you can **change** the current **safe main password** (the one used to open the safe with TigerSafe) by unfolding the `Safe password` section.\
As a reminder, you can hover fields to get a description of their role.\
Because the available operations are dangerous, the current main password of the currently open safe must be provided to execute them (to ensure only the owner of the safe can execute them). They are irreversible in the sense that there is no automatic "backup" to revert them. For example, if you change the main password and then forget the new password, then you won't be able to open again the current safe (and therefore will lose all your stored data).\
Other operations are not explained here because they are for advanced users.

## Tips and tricks

### Global config

The global config can be easily modified by clicking the `Config` button in the first interface of TigerSafe, and the modifications are directly applied without needing to restart TigerSafe.\
The global config contains settings that are applied to the whole TigerSafe software, while each safe has its own config which is accessible in the `Config` tab after opening that safe in TigerSafe.\
Moreover, the global config can also be modified in the global config file (but it is not recommended).

After having started TigerSafe once, the **global config file** should be initialized at the path defined with `-config` argument in the Java execution instruction line of TigerSafe.\
If the global config file is modified while TigerSafe is being executed, its new contents will be used only for next launches of TigerSafe (for security reasons).\
Please note that this file can be modified by TigerSafe during its execution to improve user experience. Therefore, you should only modify the global config file when TigerSafe is not launched.

### Language of displayed texts

You can change the default language used for displayed texts with the `language` parameter of the global config.\
You can also modify some or all displayed texts by configuring the path of a file containing (some) texts in the same format as in `tigersafe-core/src/main/java/resources/languages/language_en.properties` for `customLanguageFile` parameter of the global config (special unicode characters can be written with the format `\uXXXX` as defined in https://docs.oracle.com/javase/specs/jls/se17/html/jls-3.html#jls-3.3). \
Do not forget to save your changes if you change the parameters through the TigerSafe interface, or to restart TigerSafe if you modify the global config file.

### Backup

There is no backup mechanism for the safe file.\
If the safe file is modified outside of TigerSafe, the **stored data** will probably be **lost**.\
If the safe file is lost, its **data is lost** (TigerSafe has no mechanism allowing to upload the safe file to a remote server, it is the responsibility of the user to decide how to backup his safe file).\
**To avoid any data loss**, you should regularly **duplicate your safe file** and store it at least in **2 different storages** (for example, on your computer and on an USB key, an external drive, a remote (cloud) server...).

#### Backup in Windows

To easily and securely manage your safe file(s) in Windows, it is recommended to run PowerShell as administrator to manage the files of the special Windows user created and used by TigerSafe installation for Windows, usually named `TigerSafeUser`.\
To open a Windows PowerShell terminal as administrator, you can type "powershell" in the Windows search bar (in the task bar, usually at the bottom of the screen), select `Windows PowerShell` and then click `Run as Administrator`.

In the Windows PowerShell terminal, you can copy your safe files, one by one, by typing `Copy-Item "<path to your safe file>" "<path to the destination directory>"`, then pressing `Enter`.\
For example: `Copy-Item "C:\Users\TigerSafeUser\.tigersafe\safe1.dat" "D:\MyExternalStorage\TigerSafe"`
 - `<path to your safe file>` is the Windows file path to your safe file (that you select to open it in the TigerSafe interface).
 - `<path to the destination directory>` is the Windows directory path where you want to paste the copied safe file specified with `<path to your safe file>`.

You can also do other operations, like:
 - `Get-ChildItem "<path to a directory>"` to list all the files (not only your safe files) and directories in the specified Windows directory.\
   For example, `Get-ChildItem "C:\Users\TigerSafeUser\.tigersafe"` will list you all the files and directories in the default `.tigersafe` directory of the default Windows user of the installation of TigerSafe for Windows (you could have created your safe files in another directory, and therefore would not see them directly with this exact command).
 - `Rename-Item "<path to a file>" "<new name of the file>"` to rename a file.
 - `Remove-Item "<path to a file>"` to delete any file, including a safe file (be careful, if you delete a safe file, you will lose its stored data (except if you previously copied it and pasted it at another location)).

### Tooltips

Most fields can be hovered (putting your mouse on them without moving it for some seconds) to display a description of their role. You can also type something and if this typed content is invalid, a red explanation will be shown.

### Keyboard shortcuts

TigerSafe can be used without any mouse click.\
You can navigate between elements with `TAB` key, and press a focused button with `Enter` or `SPACE` keys.\
In the first interface (allowing to open a safe), you can directly open the safe by pressing `Enter` key when focusing the password field (with the right password typed).

Some keyboard keys combination shortcuts are configurable in the global config. You can either configure them in the `Config` section accessible from the first interface of TigerSafe (this interface allows you to focus a shortcut, and then press the keys to define the new keys combination for this shortcut, but also allows you to manually write the keyboard shortcut), or manually in the config file provided to TigerSafe with the parameters starting with "KeyboardShortcut." prefix. The keyboard shortcut format is the one defined by JavaFX in `KeyCombination#valueOf`.\
Available modifiers are: "Ctrl", "Alt", "Shift", "Meta" and "Shortcut" (they are case insensitive, "CTRL" and "cTrL" means "Ctrl").\
"Shortcut" means `Ctrl` key in Windows and Linux, `Command` key in Mac.\
Modifiers can be combined with "+".\
For example, "Ctrl+Alt+A" means that the keyboard shortcut can be triggered when pressing at the same time the `Ctrl`, `Alt` and `A` keys.

Please note that some keyboard keys combinations can be valid but not always correctly detected depending on the context (for example, if you are focusing a text field, `Ctrl+A` in Windows means "Select all the text of the field", and therefore could not trigger a TigerSafe shortcut that would be configured with this keys combination).

In the `Passwords` tab of the safe contents interface, you can press `Enter` key from a filter field.\
If there is only 1 matching password entry (matching with the filter fields), then the `Name` field of that password entry will be focused. Otherwise, the first matching password entry will be focused.
You can navigate between matching password entries with `UP` and `DOWN` arrow keys, and focus the `Name` field of the selected password entry by pressing `Enter` key.\
You can focus the `Name` filter field with `KeyboardShortcut.filter` keyboard shortcut, configured in the global config file provided to TigerSafe. From that field, you can press `TAB` key to focus the `Site` filter field.\
You can add a new password entry with `KeyboardShortcut.add` configured keyboard shortcut.\
You can toggle the `Edit mode` of the currently selected password entry with `KeyboardShortcut.editMode` configured keyboard shortcut.\
You can copy to clipboard the password of the currently selected password entry with `KeyboardShortcut.copyPassword` configured keyboard shortcut.\
When there are unsaved changes in the stored safe data, you can open the review interface of these changes with `KeyboardShortcut.showChanges` configured keyboard shortcut, and save them in the safe file with `KeyboardShortcut.saveChanges` configured keyboard shortcut.

You can open the `Config` tab of the currently open safe with `KeyboardShortcut.configTab` configured keyboard shortcut, and `Passwords` tab with `KeyboardShortcut.passwordsTab`.

### Search filter

Filter fields are used to define password entries that must be displayed in the list on the left of the interface.\
A filter field defines a **substring** (a sequence of characters) that the corresponding field of password entries should **contain** to make them displayed.\
They are combined like a **logical AND**.\
For example, if you type "abc" for `Name` filter field, and "def" for `Site` filter field, you will see all your stored password entries that both have their `Name` field value containing "abc", and their `Site` field value containing "def".

### Several password entries for same account

You are totally free to manage your password entries as you want.\
For example, let's say the `WebsiteA` website gives you a "recovery secret key", that can be used to restore your account when you forget your password.\
You can choose to store this information in the `Info` field of the password entry you use for storing the password of your account in `WebsiteA`.\
But you could also store this "recovery secret key" in the password field of **another** password entry. This would **avoid this sensitive information to be displayed** every time you select your password entry to only get the password. And because password entries must have unique names, you could name that second password entry with the same name as the first one, adding "recovery" word at the beginning. This way, everytime you search for the password for `WebsiteA`, you could just open the first password entry and get your password without the "recovery secret key" being displayed, and if you eventually need the "recovery secret key", you could open the second password entry with the "recovery" word in its name.

### Several safe files

You can create and use as many safe files as you want.\
For example, you could create one safe file for your personal life, and another for your professional life. They could have the exact same password, or a small variant between them, or completly different passwords.\
For convenience, you could place all your safe files in the same directory, and select them through the first interface of TigerSafe by clicking the first field (`Safe file`), which opens the directory of the last opened safe file (and therefore in one click, would show you all your safe files).

### Password generation

When generating a new password with the `Generate random password` button in the Password generation popup opened by clicking the button with a dice icon next to the password field of a password entry, the generation settings (characters and length constraints) are automatically saved in the global config file, which means that they should be available in the future, even after restarting TigerSafe (except if someone or something modifies the global config file).

### Clipboard is cleared after closing TigerSafe

If you copy to clipboard a password from TigerSafe interface, your clipboard should be automatically cleared when TigerSafe will be closed (for security reasons). Therefore, if you want to copy/paste a password, you must keep TigerSafe open until you paste it.

### Ciphers

Ciphers are advanced settings that should be modified carefully, understanding the consequences.\
Available ciphers are not customizable for security reasons, and changing them should not compromise the security, and could improve performance.\
`AES_CTR` and `ChaCha20` are basic stream encryption algorithms, they **do not offer any integrity check**, which means that modifying the encrypted bytes without decrypting them (without knowing the encryption password) is possible and could possibly not be noticed. In practical terms, the password of a stored password entry could be altered by someone/a malware that would not know the main password of the safe file, and the owner of the safe could only notice it in several months, and could potentially have deleted any backup safe file containing the right password, thinking that they were not needed anymore.\
`AES_GCM` and `ChaCha20-Poly1305` are AEAD (authenticated encryption with associated data) stream  algorithms, which **offer integrity check** of encrypted data. But they can be slower, and could eventually leak some clues to hackers which could facilitate the stealing of stored data.\
To compensate that, TigerSafe allows to configure 2 different encryption algorithms: one for the user stored data (the data that the user wants to keep), and another for internal data (used to encrypt/decrypt stored data).

The ciphers of an existing safe can only be modified through the `Safe ciphers` section of the `Config` tab of the safe contents interface. Modifying the ciphers in the global config file won't affect the eventual currently open safe, and will prevent you from opening again this safe.\
In case you have several safe files that have different ciphers, then you have to modify the global config to configure the ciphers corresponding to the safe you want to open.\
To avoid this modification of the global config every time you want to open a different safe, you could create several global config files, and create a launching script of TigerSafe for every global config file you need for all your safe files.

## Update TigerSafe

If you used an old version of TigerSafe and want to use a recent version, your safe file(s) will probably not be readable by the new version of TigerSafe.\
To write your safe data in a format readable by the new version of TigerSafe, you should:
 - launch your current (old) version of TigerSafe
For each of your safe files:
 - open your (old) safe file
 - open the `Config` tab
 - unfold the `Export safe data` section
 - fill all the fields (hover the fields to read their role, the `Serialized version` should be the higher possible), choosing a `Serialized password` that you must remember
 - click the `Export current safe data` button, then the serialized safe file should be created in the defined directory, with the defined name.

After having exported data of all your (old) safe files, you can do for every previously created serialized safe files:
 - launch the new version of TigerSafe
 - click the `Create new safe` button
 - fill all the fields (the name and password can be the same as your old safe file name and password, if you select a different creation directory than the one containing your old safe file(s))
 - click the `Create the safe` button
 - open the just created empty safe with the password you just typed before
 - open the `Config` tab
 - unfold the `Import safe data` section
 - fill all the fields with the values used in the previous `Export safe data` section (the previously created serialized safe file should be specified for the `Serialized file` field)
 - click the `Import safe data` button
 - click the `Import all kept elements` button at the bottom of the displayed popup
 - delete the created serialized safe file (like you would do for any normal file), that is no longer useful

At the end of these steps, you should have one or several new safe files, readable by the new version of TigerSafe, containing all data that your old safe file(s) contain(s).\
You can now delete your installation of the old version of TigerSafe, and delete your old safe file(s).