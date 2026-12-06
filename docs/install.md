# Install antitheft

antitheft has two parts: a protection service that runs in the background with full system rights, and the antitheft
app, where you see your vaults, alerts and activity. Both install together.

By installing antitheft you agree to its [Terms](https://antitheft.pro/terms/).

- [Windows](#windows)
- [macOS and Linux](#macos-and-linux)
- [After installing](#after-installing)
- [Uninstall](#uninstall)

## Windows

Windows 10 or 11, 64-bit.

**With the installer:**

1. Download `antitheft-<version>-windows-x86_64.msi` from the
   [latest release](https://github.com/kinnector/antitheft/releases/latest). The release also has a setup program,
   `antitheft-<version>-windows-x86_64-setup.exe`: either one installs the same app, and each can update or replace an
   install made with the other.
2. Run it and allow it to make changes (the protection service needs administrator rights).
3. The app opens when the install finishes; later, open **Antitheft** from the Start menu.

For a silent install: `msiexec /i antitheft-<version>-windows-x86_64.msi /qn`.

Windows may show **"Windows protected your PC"** (SmartScreen) while the installer is new. Choose **More info**, check
that it names the file you downloaded, then **Run anyway**. You can check the file first: see [verify.md](verify.md).

The app uses the Microsoft Edge WebView2 Runtime, which comes with Windows 11 and with Edge on Windows 10. The setup
program tells you if it is missing; the MSI does not check.

Running the installer again over an existing install updates it in place.

## macOS and Linux

Not available yet. Join the waitlist on [antitheft.pro](https://antitheft.pro) and we will email you when they are.

## After installing

1. Open the app and sign in with your email or Google.
2. With a subscription on your account, this computer is protected. Without one, antitheft runs in **watching only**
   mode: it shows everything that reaches for your vaults, and stops nothing.
3. Look at **Vaults**: every app antitheft found on this computer and what it guards for it.

## Uninstall

Remove antitheft with its own uninstaller, never by deleting its files or ending its service. Its records on the
computer (alerts, activity, your decisions) stay unless you ask the uninstaller to delete them.

**Windows:** Settings > Apps > Installed apps > **Antitheft** > Uninstall. To also delete its records, run in
PowerShell opened as administrator:

```powershell
& "C:\Program Files\Antitheft\antitheftd.exe" uninstall --purge
```

More: [antitheft.pro/uninstall](https://antitheft.pro/uninstall/).
