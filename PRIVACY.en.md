# Your data and Vigil

[Русский](PRIVACY.md)

- Vigil does not send your data anywhere: it has no server, accounts, ads or statistics.
- Once a day it asks GitHub whether there is a new version, and downloads it. GitHub then sees the internet address of your computer, as with any site you open. Vigil passes on nothing else. You can switch this off in the settings.
- It does not store what is in your passwords, sessions and wallets. To check that reads are being logged, it opens a guarded file and reads a single byte of it.
- Text in the clipboard is checked on your computer. If a wallet address was swapped, the foreign address goes into the journal.
- The journal holds the time, the name and path of the stopped program, and the file it opened. It lies in `C:\Program Files\Vigil`, and you can clear it in Vigil.
- When Vigil checks the signature of a program, Windows may download the publisher's certificate. Windows does this itself, and Vigil passes on nothing about you.
- When you remove Vigil, the settings and the journal are deleted.
