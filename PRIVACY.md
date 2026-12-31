# Privacy policy: SSH Host Manager

Last updated: 30 December 2026 (for version 1.2.0). Published by ITEAdvisors.

## Summary
SSH Host Manager does not collect, store or send personal information to its author or
to any third party. It has no accounts, no analytics, no telemetry, no crash reports, no
advertising and no update checks. It only connects to the servers you add yourself.

## What the app handles, on your computer only
- **Server details you type in:** names, addresses, ports, user names and group names.
  They are saved in your OpenSSH `config` file.
- **Host keys:** the fingerprints of servers you chose to trust. They are saved in your
  OpenSSH `known_hosts` file.
- **Keys:** the app creates a private and a public key for each server. The private key
  stays on your computer in the folder you chose. The public key is sent to the server
  you added, when you tell the app to install it.
- **Server passwords:** you type them into the terminal window of `ssh`, which is part of
  Windows. The app never receives, shows, stores or sends them.
- **Key passphrases:** normally you type them into the terminal window of `ssh-keygen` or
  `ssh-add`, also part of Windows, and the app never receives them. There are two
  exceptions, both only if you set up YubiKey unlock (see below).
- **YubiKey unlock (optional, off until you set it up):** the first time you unlock a key
  this way, the app asks for its passphrase in its own window and saves it, encrypted, in
  the file `sshkeys-yubikey.json` in the folder with your SSH config. The encryption can
  only be opened with a YubiKey you set up. To unlock, the app opens the passphrase and
  the key in memory and hands the key to Windows' key agent. The app does not write either of
  them to disk unencrypted and does not send them anywhere. If you lock the app window
  and don't have your YubiKey, you can type a key's passphrase in the app to open it; it is
  only checked, not saved. Windows handles the YubiKey and its PIN; the app never
  receives the PIN.
- **The app's own settings:** the folder you picked, which version of the first-start
  notice you accepted, how long you chose to keep keys unlocked, whether the app window
  asks for your YubiKey, and the file paths of keys that must be locked again when the app
  closes or when their time is up. These are in
  `%LOCALAPPDATA%\SSHHostManager\settings.json`. They contain no key material and no
  passwords.
- **Scheduled tasks:** if you unlock a key for 10 minutes or until a restart, the app adds
  a one-time task to Windows Task Scheduler that locks the key again and then deletes
  itself. The task contains the path of the key file, and no key or passphrase.

## What leaves your computer
- Connections from `ssh` to the servers you added, on the port you set. The app also
  opens a plain connection to that address and port to check that it can be reached.
- If you enter a host name instead of an IP address, Windows looks the name up through
  your usual DNS server, as it does for any program.
- If the app works in a folder that OneDrive or another sync service watches, that
  service, not this app, copies the files in it, including private keys that have no
  passphrase and, if you set up YubiKey unlock, the encrypted `sshkeys-yubikey.json`. At
  first start the app uses `OneDrive\.ssh` automatically if that folder already exists;
  you can switch to `C:\Users\<you>\.ssh` or another folder at the bottom left of the
  window.
- When a server has no user name set, `ssh` logs in with your Windows account name, so
  that name is sent to the server. The label of each new key (`sshkeys-<server name>`)
  is sent with the public key when it is installed.
- Nothing else. The app contains no web client.

## Links
The app has two links, **Support this app** (a voluntary donation page hosted by Stripe)
and **Project page** (GitHub). Each opens in your default web browser only when you click
it. The app does not contact those sites. What they collect is governed by their own
privacy policies.

## Microsoft Store
If you install the app from the Microsoft Store, Microsoft may collect information about
the download and use of apps, as described in Microsoft's own privacy statement. The app
itself adds no data collection.

## Children
The app is a tool for managing SSH access. It is not directed at children and collects
no information from anyone.

## Your control
- **Delete a server** removes it from your `config` and its host key from `known_hosts`.
  You can also delete its key file in the same step.
- **Turn YubiKey unlock off** in the app to delete `sshkeys-yubikey.json`. Older copies
  that a sync or backup service kept can still be opened with that YubiKey, so if it was
  stolen, change the passphrases too.
- **Uninstalling the app** from the Microsoft Store removes the app and its settings
  file. The download from GitHub has no installer: delete the exe, and delete
  `%LOCALAPPDATA%\SSHHostManager` to remove its settings. Either way the keys, `config`,
  `known_hosts` and `sshkeys-yubikey.json` are your files in your `.ssh` folder, so they stay until you delete
  them. Keys you unlocked "Forever, until I lock it myself" stay in Windows' key agent until you lock
  them or remove them with `ssh-add -D`, and the agent service stays switched on if you
  turned it on.
- You can check the network claims yourself: open Windows Resource Monitor, go to the
  **Network** tab and watch `SSHHostManager.exe` and `ssh.exe`.

## Changes
If this policy changes, the new version is published here with a new date.

## Contact
Open an issue at https://github.com/ITEAdvisors/ssh-host-manager/issues
