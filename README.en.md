> **Vigil has moved: https://github.com/Davlatyarov/vigil**
>
> New versions, the source code and bug reports are there now. This repository is archived and only kept so that old versions (2.12.0 and earlier) can update.

# Vigil

[Русский](README.md)

Vigil keeps foreign programs from quietly reading your passwords, sessions and wallets on Windows. It adds to an antivirus and does not replace one.

## Download

`Vigil-Setup.exe` is on the [releases](https://github.com/Davlatyarov/vigil-releases/releases/latest) page.

The file does not carry a paid publisher's signature yet, so Windows may warn about an unknown program. Download Vigil only from here.

## What it does

- **Guards the data of your programs.** It finds Telegram, Discord, Steam, Chrome, Edge, Firefox, Yandex Browser, Brave, Opera, FileZilla, Bitwarden, Exodus, Electrum and others by itself. You can add your own.
- **Guards browser extensions**, such as wallets and password managers, in all profiles.
- **Watches for theft through the browser.** An unknown program that starts the browser in secret or takes control of it is frozen. In other suspicious cases Vigil warns you.
- **Puts out decoys**: files with made-up passwords and wallets. Ordinary programs do not need them, but malware that steals data goes for them.
- **Watches the clipboard.** If a program swaps a wallet address you copied, Vigil restores yours.

A program that touches a decoy or data that is not its own is **frozen**. It stays open but does nothing until you decide in the journal to release it, close it or trust it.

## Installation

You need Windows 10 or 11 (64-bit) and an administrator account. Start `Vigil-Setup.exe` and confirm.

Once a day Vigil looks for a new version on GitHub and installs it. It only accepts files signed by its author. You can switch this off in the settings, where you can also change the language.

## If a program you need was stopped

Open the journal, right-click the entry and choose what to do. Trust only programs you know: they may then open every guarded file.

## What Vigil cannot do

- Find and remove viruses.
- Notice malicious code inside the browser or messenger itself, or fake extensions.
- Protect against a program that already has administrator rights and switches the protection off.
- Fool someone who has studied Vigil and looks for its decoys. Their names, dates and content differ on every computer and cannot be worked out, but similar names can be guessed.
- Guard several users of one computer: it protects the one who installed it.

## Removal

Windows Settings → Apps → Vigil → Uninstall. The program, decoys, journal and scheduled task disappear, and the Windows settings go back to what they were.

The code is open under the [GNU GPL, version 3](LICENSE) and lives in the repository [vigil](https://github.com/Davlatyarov/vigil). How to report a vulnerability: [SECURITY.md](https://github.com/Davlatyarov/vigil/blob/main/SECURITY.md). Licenses of the code of others: [THIRD-PARTY.txt](THIRD-PARTY.txt). Your data: [PRIVACY.en.md](PRIVACY.en.md).
