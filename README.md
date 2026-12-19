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

For ordinary app changes you only need **one file**. Open the [latest release](https://github.com/RetroGooby/AtlasCOMBAS/releases/latest) and check the notes for any map or runtime changes first.

1. Download [server.cjs](https://github.com/RetroGooby/AtlasCOMBAS/releases/latest/download/server.cjs) on the server PC. Keep that exact filename.
2. Save live work. Stop the server with **Ctrl+C**, or end its task in Task Scheduler. Keep a private backup of the existing installation.
3. Replace **app/server.cjs** inside the existing server folder. Leave **LocalData**, **runtime** and **app/public** in place.
4. Restart with the usual launcher or scheduled task. Refresh the planner with **Ctrl+F5**.

The new build saves a database snapshot in **LocalData/Backups** before applying schema changes when it detects a different version. Existing rooms, squad access and playbooks stay on the same server. The database still uses the original filename **Houndboard.sqlite**.

For an older Houndboard installation or a map or runtime change, use the full ZIP. Stop the server, back it up and merge the extracted AtlasCOMBAS folder's contents into your original installation. Keep the old folder path and **LocalData**. Do not run both copies at the same time.

## Privacy and distribution

Keep the working server folder, database, backups, codes and live links private. Use the clean release ZIP when sharing the software. Please remove private details from bug reports.

This repository distributes ready-to-run builds and documentation. AtlasCOMBAS has no open-source license. Third-party components retain their respective licenses, included in the runtime folder. Chromehounds and its game artwork belong to their respective rights holders. This is an unofficial community project.
