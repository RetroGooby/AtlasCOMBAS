# AtlasCOMBAS

A real-time squad planner for the Chromehounds community. Choose from 80 battlefields, draw routes, claim pilot markers and save plays together.

**[Download for Windows 11 x64](https://github.com/RetroGooby/AtlasCOMBAS/releases/latest/download/AtlasCOMBAS-Windows-x64.zip)** · [Latest release](https://github.com/RetroGooby/AtlasCOMBAS/releases/latest) · [Report an issue](https://github.com/RetroGooby/AtlasCOMBAS/issues)

![AtlasCOMBAS tactical board showing the South Village Ruin map](planner.png)

## Run a server

1. Extract the entire Windows ZIP into a permanent, writable folder on the host PC. The Windows x64 runtime, maps, artwork and setup guide are included.
2. Double-click **Start AtlasCOMBAS.cmd** and keep the window open.
3. Open [the local board](http://127.0.0.1:8787/) on the host. Choose **Create squad**, enter a code or **Skip for now**.
4. Open **START HERE.html** from the extracted folder for public sharing and Windows startup instructions.

The board listens on the local computer. For remote play, the guide covers [Tailscale Funnel](https://tailscale.com/docs/features/tailscale-funnel). Enabling it makes the planner public. Players only need a browser.

## Squad access

| Share | Who should have it | What it does |
| --- | --- | --- |
| Live room link | Players in this session | Join with a gamertag, move a claimed marker and draw together |
| Invite code | Squad members | Open, save and export squad plays |
| Manager code | Trusted managers | Manage invites and delete squad plays |

Send the complete room link from **Share live** on the public board. Save a play to keep it after the room expires. Rooms expire after seven days without edits. Export JSON to keep an editable copy or PNG for a briefing image.

## Update an existing AtlasCOMBAS server

**Update notices in 1.2.0 and later** — Look for the amber **Update** button on the sign-in screen or map toolbar. Select it to see version numbers and instructions. While the planner is in use, the server checks GitHub about every six hours and shares the result across browsers. This check sends no plays, squad codes or room links to GitHub. If GitHub is unavailable, the board keeps working and retries later.

**Version 1.1.0 and newer** — Save live work. Leave the server running and double-click **Update AtlasCOMBAS.cmd** on the server PC. This is the entire update process for normal app releases. No GitHub account, Git installation or extra scheduled task is required.

The updater checks the latest stable release from RetroGooby/AtlasCOMBAS. If your version is current, it leaves the server running. When an update is available, it verifies the GitHub SHA-256 checksums and the publisher signature, then briefly restarts the board. Refresh open browsers after it reports success. Players may need to rejoin.

The updater runs only when you open it. It cannot be triggered from the web planner. It only replaces **app/server.cjs**. The server saves its previous build and a verified database snapshot in **LocalData/Backups** and attempts to restore them if the replacement fails to start. Keep independent backups and check disk space periodically. The update snapshots are separate from the seven rotating daily backups.

### One-time setup for AtlasCOMBAS 1.0 or the earlier AtlasCOMBAS Windows package

1. Download [AtlasCOMBAS-Updater.zip](https://github.com/RetroGooby/AtlasCOMBAS/releases/latest/download/AtlasCOMBAS-Updater.zip) on the server PC and extract it.
2. Save live work. Stop the server with **Ctrl+C** or end its task in Task Scheduler. Make a private backup of the installation.
3. Open **Copy into AtlasCOMBAS**. Paste both items into the existing server folder beside **Start AtlasCOMBAS.cmd**. Allow Windows to merge **app** and replace **server.cjs**. Keep **LocalData**, **runtime** and **app/public** in place.
4. Start the server once using your usual launcher or task. Keep using your existing public address. Double-click **Update AtlasCOMBAS.cmd** to check for updates.

If an update was queued while the server was off, start the normal launcher or task to apply it. If the updater cannot verify a release, leave the installed files in place and check the [release notes](https://github.com/RetroGooby/AtlasCOMBAS/releases/latest). The server account needs write permission on the app and data folders.

For older Houndboard installations or map and runtime changes, use the full Windows ZIP. Stop the server, back it up and merge the extracted AtlasCOMBAS folder’s contents into the existing installation. Keep the same path and **LocalData**. Do not run two copies of the server.

## Privacy and distribution

Keep the working server folder, database, backups, codes and live links private. Use the clean release ZIP when sharing the software. Please remove private details from bug reports.

This repository distributes ready-to-run builds and documentation. AtlasCOMBAS has no open-source license. Third-party components retain their respective licenses, included in the runtime folder. Chromehounds and its game artwork belong to their respective rights holders. This is an unofficial community project.
