# Ready Check

A desktop addon updater for World of Warcraft, for WoW Forever and Retail, that shows what's new in your addons before you play.

Ready Check checks the addons in every installed game client. When an update arrives, a notification names its biggest new feature. In the window, each addon lists its new features in the author's own words. You press Update when you're ready, and then Play.

## Status

Early development. It is built for the author's own use first, and a free public release may follow.

## How it uses CurseForge

- Installed addons are identified by CurseForge file fingerprints through the official API.
- Files come only from the official CDN, and only for projects whose authors allow third-party distribution.
- Every addon shows its author, a link to its CurseForge page and the author's own changelog.
- It checks about once an hour with batched requests and caches the results between checks.
- It hosts no files and does not mirror the catalog.

## Platform

Windows and macOS, built with Tauri 2.
