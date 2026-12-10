# TNF Tools

A Windows companion app for EVE Online multiboxing: live previews of every client with one-key switching, bounty and DPS tracking, sound and on-screen alerts, intel, and fleet command tools.

This repository holds the installers and release notes. TNF Tools is closed source; there is no source code here.

## Install

**You need:** Windows 10 or 11, 64-bit. The installer adds Microsoft's WebView2 runtime if your PC does not already have it (Windows 11 does).

1. Open [the latest release](https://github.com/TNFEVE/tnf-tools/releases/latest) and download `TNF.Tools_x.y.z_x64-setup.exe`.
2. Run it. Windows will show **"Windows protected your PC: Unknown publisher"**, because the installer has no Windows code-signing certificate. Choose **More info**, then **Run anyway**. Each release page gives the file's SHA-256 and the command to check it first.
3. It installs for your Windows user only, with no administrator prompt.

**Updates.** The app checks this repository for a newer version and installs it on restart; updates it downloads are signature-checked before they install. **Settings → General → Check for updates** looks at once. Version 1.0.14 and earlier check an old address and must be updated to 1.0.15 once by hand: download the installer and run it over the top.

**Uninstall.** Windows Settings → Apps → Installed apps → TNF Tools → Uninstall.

## What it reads and what it sends

- It reads EVE's own log files and window titles on your PC. It never reads game memory, never types or clicks in the game client, and never automates play.
- By default nothing about your gameplay leaves your PC. Without any setup it only checks this repository for updates and fetches CCP's public list of solar systems.
- Features that send data are off until you turn them on or link them: the Intel module (which uploads lines from the intel channels you list to the server you link it to), character linking through EVE's own sign-in, and the kill feed.

## What it does, and how to use it

The feature pages and the documentation are on the alliance site. **Sign-in is required:** they open only after you log in with an alliance character.

| Page | What is there |
| --- | --- |
| [Overview](https://watch.tnfeve.com/tools) | Everything the app does, with screenshots, and what is new |
| [The core app](https://watch.tnfeve.com/tools-core) | Dashboard, settings, PC & EVE health, updates |
| [Multi-Preview](https://watch.tnfeve.com/tools-preview) | Live thumbnails of every client, hotkeys and switching |
| [Bounty](https://watch.tnfeve.com/tools-bounty) | Bounty and ESS tracking per character and session |
| [DPS](https://watch.tnfeve.com/tools-dps) | Damage dealt and taken, and the on-screen KPI cards |
| [Alerts](https://watch.tnfeve.com/tools-alerts) | Sound, voice and on-thumbnail alerts |
| [Intel](https://watch.tnfeve.com/tools-intel) | Intel channels, proximity warnings and reporting |
| [Fleet command](https://watch.tnfeve.com/fc) | The FC dock: doctrines, squads, navigation, after-action reports |
| [Documentation](https://watch.tnfeve.com/tools-docs) | The full guide to every feature |
| [FC guide](https://watch.tnfeve.com/fc-docs) | The fleet command module, step by step |

If a link sends you to a login page, that is expected: sign in and it takes you on.

## Problems and ideas

Open an [issue](https://github.com/TNFEVE/tnf-tools/issues). Issues are public, so describe the problem in your own words and do not paste log files or the app's diagnostic report: they name your characters. Report anything security-related [privately](https://github.com/TNFEVE/tnf-tools/security/advisories/new).

## Licence

Copyright (c) 2026 TNF Tools. All rights reserved. TNF Tools is proprietary software, not open source. Use is under the licence agreement the installer shows; it may not be modified or redistributed.
