# Changelog

## [1.4.2] - 2026-12-29

### Fixed
- A computer that was on, but with Remote Desktop turned off or blocked, showed a red
  "No answer" as if it were offline. If the RDP port does not answer, the app now also
  pings the computer. It shows amber "Online, no RDP" or red "Offline".
  - "Offline" means no reply to either. Some computers are set to ignore pings.
  - "RDP off" is now part of "Online, no RDP".

---

## [1.4.1] - 2026-12-29

### Fixed
- The detail pane showed "No answer: No answer: it may be off…". It now says it once.
- Hovering over a status dot shows the status name as well as the explanation.

---

## [1.4.0] - 2026-12-29

### Added
- **Shared credentials** (View menu). Save a sign-in once and use it for many servers.
  Change its password in one place and every server uses the new one. Pick it in a
  server's Properties, or for many servers at once.
- **Password reminders.** Stored passwords older than 90 days are flagged in the status
  bar and listed under Shared Credentials. Change the number of days in Settings.
- **CSV import** (File menu). Match the columns, see what each row will do, then import.
  Servers you already have are skipped. Password columns are never imported.
- **Select several servers** with Ctrl+click, Shift+click or Ctrl+A, then move, retag,
  delete or star them, or change their port, sign-in or RDP options, in one step.
- **Connection log** (View menu). Records when Remote Desktop was opened, closed or
  failed to open, by whom and with which username. Filter it, or export it as CSV. Kept
  for 12 months unless you change it. No passwords are recorded.
- **Encrypt the configuration file** (Settings, off by default). Hides server names,
  addresses and usernames from anyone who copies the file.

### Changed
- Properties now has a "Sign in with" choice: Windows, a username for this server, or a
  shared credential. Existing servers keep what they had.
- Starting the app a second time brings the open window forward. Two copies could
  overwrite each other's changes.
- Messages appear at the bottom left, so they no longer cover buttons.

### Security
- The app still contacted Google at start to download a spelling dictionary, although
  the 1.2.2 notes said it no longer did. It is now turned off, and a network trace of
  the start shows no requests.
- An import removes a shared password if the file would send it to a server that did not
  already use it. An import cannot turn encryption off or shorten the log.

---

## [1.3.0] - 2026-12-23

### Added
- **Server status.** Each server shows whether its RDP port answers: Up, RDP off
  (the computer answered, the port is shut), No answer, or Not found (no such name).
  Sort by it, or show only servers that are up or not up. The status bar has a total.
  - The app opens and closes a connection to the RDP port of your saved servers only,
    up to four at a time, every 5 minutes. It pauses while the window is minimised.
  - Change this in Settings: every 1, 5 or 15 minutes, or only when you press Refresh.
- **Find (Ctrl+K).** Search every site by name, address, tag, site, description or
  username. Enter connects; Ctrl+Enter shows the server in the tree.
- **Favourites and Recent** at the top of the tree. Star a server in the list or from
  the right-click menu.
- **Keyboard shortcuts:** Enter, Insert, F2, Delete, F5. F1 or ? lists them.
- **Options per server.** The Advanced tab in Properties now works: screen, sharing,
  audio and admin session. Servers without their own options follow Settings.
- **All monitors** option, and window size and audio defaults in Settings.

### Fixed
- The right-click menu closed before any click registered, so none of its items worked.
- Expand All, Collapse All and Refresh did nothing.
- Errors and warnings faded after 3 seconds. They now stay for 8.
- "Default RDP Port" in Settings was ignored when adding a server.
- Pressing Enter on Cancel in the site window saved the site.

### Changed
- Delete windows start on Cancel, so a stray Enter deletes nothing.
- Exports include favourites and per-server options. Older exports still import.

---

## [1.2.2] - 2026-12-23

Platform update. No change to your saved servers, settings or passwords.

### Security
- Electron 28, unsupported since June 2024, replaced with Electron 45.
- The window now runs in Chromium's sandbox.
- The page may load only the app's own files. Inline scripts, `eval`, network
  requests, navigation to other pages and permission requests are blocked.
- The font is bundled. The app no longer contacts Google at launch.
- Libraries that are part of the app have no known vulnerabilities (`npm audit`).
  Remaining reports are in build tools, which are not installed with the app.

### Changed
- `BUILD.bat` makes only the installer. For the portable zip, run
  `npm run package:portable`.
- Building needs Node.js 22.15 or later.
- Passwords use Electron's current encryption calls. The old ones are removed in
  Electron 46.
- `npm run dev:app` opens the app against the dev server. `npm start` now works.

---

## [1.2.1] - 2026-12-23

Fixes from the v1.2.0 integrity audit. Everyone on 1.2.0 or earlier should update.

### Security
- An imported file could run commands on your PC through a crafted hostname.
  Connecting no longer uses a command shell, and hostnames are checked when you
  type, import and connect.
- Passwords no longer appear on a command line. `cmdkey` is gone: the password is
  encrypted by Windows for your account and placed in a temporary `.rdp` file.
- Connecting no longer touches Windows Credential Manager, so it cannot delete
  credentials you saved yourself or leave any behind.
- An imported file cannot redirect a stored password to a different address.

### Fixed
- Added, edited and deleted servers and edited or deleted sites were not saved
  until a later change. Every change is now saved as it is made.
- Changing a server's site in Properties now moves it. Before, the whole edit was lost.
- Import asks before replacing your configuration, saves a backup first, and
  rejects files that are not valid instead of blanking the window.
- A damaged configuration or credential file is kept under a new name instead of
  being overwritten.
- Deleting a site now removes its stored passwords even with the delete
  confirmation turned off.
- Changing a username now takes effect without re-entering the password.
- Passwords containing quotes, percent signs or accented characters now work.
- XML import kept `&lt;` style text wrongly in names and descriptions.
- `BUILD.bat` reported good builds as failed and could count an old installer as
  a new one.

### Changed
- `package-lock.json` is now included, so every build uses the same dependencies.
- `LICENSE.txt` now holds the full GPL-2.0 text. The licence is version 2 only.

---

## [1.2.0] - 2026-04-25

### Changed
- Toolbar redesigned: Import, Export, and Server List moved into a **File** dropdown
  menu; Settings and theme toggle moved into a **View** dropdown menu — removes
  clutter from the toolbar and groups related actions logically
- Theme can now be toggled directly from the View menu without opening Settings
- "Export XML" renamed to "Export" throughout

---

## [1.1.0] - 2026-04-24

### Fixed
- Theme preference now persists correctly across restarts via a dedicated
  auto-save effect that fires on every settings change
- BUILD.bat: output detection uses `dir /s /b` (handles filenames with spaces)
- NSIS VIProductVersion and copyright year updated

### Added
- Export as XML — human-readable config backup (no credentials)
- Export as Server List — plain `.txt` usable on machines without the app
- Import accepts XML (new) and legacy JSON

### Changed
- License changed from MIT to GPL-2.0
- Version bumped to 1.1.0

---

## [1.0.0] - 2026-04-24

### Added
- Initial release
- Active Directory-style console tree (sites → servers)
- DPAPI credential storage via `electron.safeStorage`
- Frameless custom titlebar (minimize / maximize / close)
- Toolbar: Connect, New Site, Add Server, Properties, Delete, Refresh
- Server panel with sortable table, search filter, and detail pane
- Add/Edit Server modal with General, Credentials, and Advanced tabs
- Settings modal: theme, default port, RDP options, security info
- Light and dark theme support
- Config at `%APPDATA%\rdp-manager\rdp-manager-config.json`
- Credentials (encrypted) at `%APPDATA%\rdp-manager\credentials.json`
- RDP launch via `mstsc.exe` with `cmdkey` injection and auto-cleanup
- NSIS installer + portable ZIP build
- Option A icon (layered screens with forward-arrow badge)
- BUILD.bat one-click build script with UNC path support and build logging
