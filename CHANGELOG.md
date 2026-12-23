# Changelog

Every release, newest first. Installed copies update themselves; the app's Updates button shows the same notes.
Downloads: [Releases](https://github.com/kinnector/antitheft/releases).

## 0.1.32

- If another program changes a protected app, antitheft closes the app and asks you to remove it or keep it. It no longer removes it without asking.
- If a program gets into antitheft itself, it is frozen and you decide: allow or deny.
- New in Activity: "Needs a look", one short list of what stands out on your computer, like a program that starts by itself from an unusual place.
- The Back button works right after you sign in or open a page.
- Updates finish on slower computers.
- Fewer false alerts, also next to antivirus programs.
- Better detection.

## 0.1.31

- Browsers and apps that update themselves (Opera GX, Slack, KeePassXC and others) are no longer stopped, removed or reported as tampering.
- Fewer false alerts while apps update.
- If Windows Explorer is stopped, the desktop and taskbar come back on their own.
- Better detection.

## 0.1.30

- Updating Exodus and other apps that update themselves is no longer reported as tampering.
- Better detection.

## 0.1.29

- Updating Electrum with its official installer is no longer reported as tampering.
- Better detection.

## 0.1.28

- Windows Explorer, Widgets, Discord, Ableton and other everyday apps are no longer stopped or closed by mistake.
- Antivirus programs, including portable scanners run from a USB drive, can scan without being stopped.
- Security suites and system tools can check game launchers' and cloud drives' files without being stopped.
- Epic Games Launcher installed for one user or on another drive is recognised as the owner of its data.
- Better detection.

## 0.1.27

- Apps from the Microsoft Store, such as Proton Pass, are no longer stopped when they open their own data.
- Not a threat now lets that program open that vault from then on, instead of only closing the alert.
- Whitelist: add an app from the Microsoft Store by picking it from a list. It keeps working after the app updates.
- Pause a single vault from Vaults, for an hour, a day or until you resume it. Every other vault stays protected.
- Auto start: a new Scan shows everything that starts with your computer, what it runs and which programs read it.
- Access log: programs let through for other reasons are grouped at the bottom.
- Start at login opens antitheft in the tray, never the full window.
- Fewer false alarms.

## 0.1.26

- Works even when your computer's clock is set wrong.
- Better detection.
- UI fixes.

## 0.1.25

- Far fewer false alarms.
- Home now shows how protection stands instead of allowed reads.
- The update window switches to the newest version if one comes out while it is open.

## 0.1.24

- Home now shows how protection stands instead of allowed reads.
- Better detection.
- Fewer false alarms.

## 0.1.23

- Better detection.
- Fewer false alarms.

## 0.1.22

- Fixes the update to 0.1.20, which put 0.1.19 back on Windows computers instead of installing.
- The Windows installer is now a 64-bit installer, built this way to stop a Kaspersky false positive on the setup.
- Windows now also has an MSI installer (antitheft-windows-x86_64.msi). It installs the same app and service; installs made with either one can be updated or replaced by the other.
- Price and plan changes reach the app within seconds.

## 0.1.20

- The Windows installer is now a 64-bit installer, built this way to stop a Kaspersky false positive on the setup.
- Windows now also has an MSI installer (antitheft-windows-x86_64.msi). It installs the same app and service; installs made with either one can be updated or replaced by the other.
- Price and plan changes reach the app within seconds.

## 0.1.19

- Windows lists the right antitheft version in Settings after an update.

## 0.1.18

- Checking your account after you sign in is faster.
- Neater layout in the account and support screens.

## 0.1.17

- A clearer purchase screen.
- Updates can install in the background, without the update window: switch it on in Updates or in the update window.

## 0.1.16

- antitheft can now be bought by the month ($10), or for a year at $100 instead of $120.
- When antitheft cannot protect a computer, for example it fails to start or stops responding, we hear about it at once and can fix it sooner.
- Alert reports reach us within a minute, so a wrong decision is fixed faster.
- A new privacy policy to accept with this update.

## 0.1.15

- Windows: a browser such as Microsoft Edge is no longer stopped, or shown as another program, when it opens its own saved passwords.
- Windows: tools that search a folder, such as Claude Code, are no longer reported for looking for files that are not there.
- Windows: an alert about reading drives directly names the drives, instead of counting them as files.
- antitheft finds a new version within minutes of its release, and checks every hour.
- Fewer false alerts.

## 0.1.14

- Windows: a program is no longer stopped for a read made by a program that closed just before it started.
- Windows: console windows are no longer closed when Windows checks a drive in the background.
- Windows: Microsoft Edge and other programs that only look at a drive, without reading it, are no longer reported.
- Windows: a Google Chrome update is no longer reported as Chrome being changed by an outsider.
- Windows: if antitheft ever stops responding, it restarts itself.
- Alert popups stay smooth when many reads are stopped at once.
- Fewer false alerts.

## 0.1.13

- Windows: wallet extensions in Chrome, Brave and Edge, such as MetaMask, are protected.
- antitheft gets its protection rules on slow connections too.
- A computer removed from your account asks you to sign in again right away.
- The tray and Home say antitheft is waiting for its protection rules, never "protected", until they arrive.
- Read counts match between the tray, Home and Activity, and every program is shown by its name.
- Claude Code installed with winget is found.

## 0.1.12

- If antitheft cannot reach your account while checking your subscription, it now says so and lets you check again, instead of saying the account has no subscription.

## 0.1.11

- Windows: Home no longer lists Windows' own disk work as reads of your whole disk.
- Windows: more drive health and partition tools keep working, among them CrystalDiskInfo, HWMonitor and AOMEI Partition Assistant.

## 0.1.10

- Windows: antitheft starts protecting as soon as Windows starts, not a few minutes later.
- Windows: more ways of reaching your protected files are caught.
- Windows: backup, imaging and disk tools you use keep working. One antitheft does not know yet asks you first, and you can allow it.
- Fewer false alerts from Windows itself, including Windows Search and Microsoft Edge updates.
- When a program is gone before antitheft can respond, the alert says what it read.

## 0.1.9

- Game stores and their games are never removed by antitheft. Please update.
- Windows: Steam and Epic Games logins are protected.
- Windows: more of what Chrome, Edge, Brave and other Chromium browsers keep is protected, in every profile.
- Antigravity on Windows works with antitheft again.
- Better support for Cursor and Antigravity.
- Agents and editors you connected stay connected after updates and restarts, without asking again.
- An AI agent can ask to be disconnected from antitheft; you decide in a window.
- Editor extension improvements.
- The Access log counts every read in the range you pick.
- Fewer false alerts.

## 0.1.8

The first public release.

- antitheft now updates itself. Every release is signed, and your computer checks the signature and every file
  before installing it.
- Every installed file is on a signed list. antitheft checks its own files each time it starts and alerts you if one
  is not as released, and you can check them yourself ([docs/verify.md](docs/verify.md)).
- Fewer false alerts from installers, app updaters and programs that only read a browser's settings.
- Updated Terms and Privacy policy: the app asks you to accept them once.
- You can choose to send us reports about what antitheft blocked or allowed, so we can fix wrong decisions. They are
  off unless you turn them on in Settings, carry no account, name or files, and the updated Privacy policy describes
  them.
- AI agents and code editors: antitheft connects to Claude Code, Codex, Cursor and Antigravity, and to VS Code,
  Cursor, VSCodium, Antigravity, JetBrains IDEs and Android Studio through its own extension. Agents and editors have
  their own pages in Settings, each with Connect and Disconnect.
- When an agent or an editor is stopped from reading a protected store, the alert names it, and the agent is told why
  in plain words.
- A new agent or editor on your computer is noticed, and the app offers to connect it.
- Removing antitheft now takes it out of every agent and editor it connected, for every user on the computer.
- An agent keeps working normally while antitheft is not running.
- Fewer false alerts from browsers with temporary or custom profiles, and from shared folders.
- The app window comes to the front when you open it.
