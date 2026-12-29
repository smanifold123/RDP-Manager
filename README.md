# RDP Manager

Windows Remote Desktop manager with an Active Directory-style tree UI,
DPAPI-encrypted credentials, and a custom frameless window.

**License:** GNU General Public License v2.0 (GPL-2.0-only)
**Version:** 1.4.2

---

## Features

- Console tree — organise servers into sites with expand/collapse and context menus
- Secure credentials — DPAPI via `electron.safeStorage` (same as Chrome/VS Code/1Password).
  Encrypted per-machine and per-user. Never exported.
- RDP launch — opens `mstsc.exe` with a temporary, encrypted `.rdp` file
- Server status — see at a glance whether each server's RDP port answers
- Find (Ctrl+K) — search every site and connect from the keyboard
- Favourites, recent servers and keyboard shortcuts (F1 lists them)
- Display, sharing and audio options per server
- Shared credentials — one sign-in for many servers, changed in one place, with password age reminders
- CSV import — match columns and preview every row before anything is saved
- Bulk edit — select several servers to move, retag, change or delete
- Connection log — who opened which server and when, exportable as CSV
- Optional encryption of the whole configuration file
- Server panel — sortable table, search and status filters, detail pane
- Export as XML — human-readable config backup (no credentials)
- Export as Server List — plain `.txt` file usable on any machine without the app
- Import — accepts XML (v1.1+) or legacy JSON, checks the file, and backs up your configuration before replacing it
- Light and dark themes, persisted across restarts
- Portable ZIP or NSIS installer

---

## Build

**Only prerequisite:** [Node.js 22.15+](https://nodejs.org) — nothing else needed.

1. Extract the source ZIP anywhere (local drive recommended)
2. Double-click **`BUILD.bat`**

Output appears in `release\`:

| File | Description |
|---|---|
| `RDP Manager Setup 1.4.2.exe` | Full NSIS installer |

The full log is `build.log`, next to `BUILD.bat`.

For a portable zip that runs without installing, use `npm run package:portable`.

---

## Status checks

The app opens and immediately closes a connection to the RDP port of each saved
server. No data is sent. If the port does not answer, it pings the computer once, so you
can tell "Online, no RDP" from "Offline". It checks only servers you have saved, up to four at a
time, every 5 minutes, and not while minimised. To change the interval or turn
background checks off, use View → Settings.

If your network team monitors for scanning, tell them about this or turn it off.

---

## Importing servers from CSV

File → Import Servers from CSV. Only a hostname or IP column is required. Columns with
these headings are matched for you, and you can change any of them:

`Hostname`, `Name`, `Port`, `Site`, `Description`, `Tags`, `Username`, `Shared Credential`

- Comma, semicolon or tab separated. `host:port` in one cell works.
- Several tags in one cell: separate them with `;`, `|` or a comma.
- Sites that do not exist are created. Servers with the same address and port are skipped.
- `Shared Credential` must match the name of one you have already set up.
- Password columns are ignored. Store passwords in the app instead.

---

## Connection log

View → Connection Log. Each entry has the time, server, address, site, username, Windows
user and computer.

- It records that Remote Desktop opened and closed, not whether the server accepted the
  sign-in. The server's own Windows Security log has that.
- "Closed" is recorded only if RDP Manager is still running at the time.
- The files are plain text, one JSON entry per line, one file per month, so a log
  collector can pick them up. They are in your own profile, so you could edit or delete
  them: treat the log as a record, not as proof.

---

## Export formats

### XML export
Human-readable backup of all sites and servers. Can be imported on another
machine running RDP Manager. Credentials are never included.

### Server List (plain text)
A `.txt` file listing every site and server with hostname, port, username,
description, and last-connected date. Useful as a reference on machines
where the app is not installed.

---

## If connecting asks for more than it used to

Since the April 2026 Windows updates, Remote Desktop shows a security warning each
time an unsigned `.rdp` file is opened, and turns off shared drives, printers and
clipboard until you tick them. This is Windows behaviour and applies to this app.

---

## Security model

| What | How |
|---|---|
| Credential encryption | `electron.safeStorage` → Windows DPAPI |
| Storage | `%APPDATA%\rdp-manager\credentials.json` (hex ciphertext) |
| Decryptable by | Same Windows user on same machine only |
| Exported? | Never — both export formats strip all credentials |
| At launch | Password is re-encrypted by Windows for your account and written to a temporary `.rdp` file, removed when Remote Desktop closes or after 60 s |
| Shared credentials | Stored the same way. An import cannot redirect one to a new server |
| Configuration file | Readable text unless you turn on encryption in Settings. Exports, older backups and the connection log are never encrypted |
| Windows Credential Manager | Not used |
| Network | Status checks only. Remote Desktop itself makes the connections |
| Limits | DPAPI is encryption, not a vault: any program running as you could decrypt the passwords |

---

## Data locations

| File | Path |
|---|---|
| Config | `%APPDATA%\rdp-manager\rdp-manager-config.json` |
| Credentials | `%APPDATA%\rdp-manager\credentials.json` |
| Connection log | `%APPDATA%\rdp-manager\logs\connections-YYYY-MM.jsonl` |

---

Backups made before an import (`rdp-manager-config.backup-*.json`) and files that
could not be read (`*.unreadable-*.json`) are kept in the same folder. A backup
can be restored with File → Import. If the configuration is encrypted, so are new
backups, and only the same Windows user on the same PC can restore them. Keep an XML
export for moving to another PC.

---

## Project structure

```
src/
  main/
    index.ts                    Electron main process, BrowserWindow
    preload.ts                  Context bridge (window.electronAPI)
    handlers/
      configHandlers.ts         Load/save/export(XML+TXT)/import config
      credentialHandlers.ts     DPAPI encrypt/decrypt via safeStorage
      rdpHandlers.ts            RDP file generation, mstsc.exe launch
      statusHandlers.ts         Port check of a saved server
      logHandlers.ts            Read and export the connection log
    configStore.ts              Read, check, save and encrypt the configuration
    auditLog.ts                 Write the connection log, remove old months
  renderer/
    App.tsx                     Root component, modal orchestration
    store/AppContext.tsx         Global state (useReducer + auto-save effect)
    components/                 TitleBar, Toolbar, SiteTree, ServerPanel,
                                StatusBar, ToastContainer, modals/
    styles/global.css           CSS variables, light + dark themes
  shared/
    types.ts                    Shared TypeScript interfaces + IPC constants
    validation.ts, csv.ts       Address checks, CSV reading and writing
installer/
  setup.nsi                     Custom NSIS script (advanced use)
assets/
  icon.ico                      Multi-resolution icon (16/32/48/256 px)
BUILD.bat                       One-click build — double-click to run
```

---

## Development

```cmd
npm install
npm run dev
npm run dev:app
```

Run the two `dev` commands in separate terminals. The first starts the webpack dev
server (port 3000) and rebuilds on change; the second opens the app against it.

---

## License

This program is free software. You can redistribute it and/or modify it
under the terms of version 2 of the GNU General Public License, as published
by the Free Software Foundation.

See [LICENSE.txt](LICENSE.txt) or <https://www.gnu.org/licenses/gpl-2.0.txt>.
