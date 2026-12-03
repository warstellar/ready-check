# Ready Check

A small desktop app that keeps World of Warcraft addons up to date, for WoW Forever and Retail.

Ready Check runs in the system tray. About once an hour it checks the game's AddOns folder against CurseForge, and when it finds updates, it shows a system notification. Its window lists the addons that have updates, with the author's changelog for each new version, so you can read what changed before installing. You press Update to install the files.

It also finds addons whose files failed to load in the game and reinstalls them.

## How it uses CurseForge

- Installed addons are matched to CurseForge projects by file fingerprint through the official API.
- Files come only from the official CDN, and only for projects whose authors allow third-party distribution.
- Every addon shows its author, a link to its CurseForge page and the author's changelog.
- Each check is a couple of batched requests, about once an hour, with results cached between checks.
- It is not a catalog: no browsing or search for new addons, no file hosting and no mirroring.

## Status

Early development. It is built for the author's own use first, and a free public release may follow.

## Platform

Windows and macOS, built with Tauri 2.
