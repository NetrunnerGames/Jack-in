<div align="center">

<img src="public/datajackui-icon.png" width="96" height="96" alt="Jack-in Icon" />

# Jack-in

A Steam CEF & Millennium plugin for 1-click game additions, automatic build updates, and in-client DataJackUI integration.

<a href="https://github.com/NetrunnerGames/Jack-in/releases/tag/v1.8"><img src="https://img.shields.io/badge/Jack--in-v1.8-090a0f?style=for-the-badge&labelColor=090a0f&logo=steam&logoColor=00adf0" height="42" alt="Jack-in Release" /></a>
<a href="https://github.com/NetrunnerGames/DataJackUI/releases/latest"><img src="https://img.shields.io/badge/DataJackUI-Companion-090a0f?style=for-the-badge&labelColor=090a0f&logo=github&logoColor=00ffff" height="42" alt="DataJackUI" /></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-090a0f?style=for-the-badge&labelColor=090a0f&logo=open-source-initiative&logoColor=3da639" height="42" alt="License" /></a>

</div>

> [!IMPORTANT]
> **DISCLAIMER & NOTICE**
> Jack-in is an independent open-source Steam client plugin. It is not affiliated with, endorsed by, or associated with Valve Corporation or Steam. All game titles, trademarks, and registered assets belong to their respective owners.

---

## Overview

**Jack-in** is the Steam CEF frontend & Lua backend plugin that connects the Steam desktop client directly to **DataJackUI** (`http://127.0.0.1:6767`). It injects 1-click **Add via DataJackUI** controls into Steam store pages, manages theme overlays and gamepad navigation, and automatically checks for newer builds in your Steam Library.

## Key Features

- **1-Click Store Integration**: Adds **Add via DataJackUI** buttons directly onto Steam store pages with live download/install status.
- **Automatic Library Build Updates**: Checks installed games when viewed in the Steam Library, updates outdated `setManifestid` entries in-place, and triggers `/hot-reload` so Steam schedules updates natively under **Downloads → Scheduled**.
- **Custom Themes & Localization**: Includes built-in themes (`catppuccin`, `dark`, `dracula`, `forest`, `ocean`, `purple`, `rosepine`, `space`, and more) plus multi-language UI support.
- **Gamepad Navigation**: Full controller/Big Picture navigation support across injected overlays and menus.
- **Local RPC Bridge**: Communicates securely with the local DataJackUI desktop app (`127.0.0.1:6767`) via the Millennium Lua backend (`backend/main.lua`).

---

## Installation & Usage

### Automated Management *(Recommended)*
Jack-in is installed, updated, and managed automatically inside [DataJackUI](https://github.com/NetrunnerGames/DataJackUI) (**Plugin** tab).

### Manual Installation
1. Download `plugin.zip` from the latest [Release (v1.8)](https://github.com/NetrunnerGames/Jack-in/releases/tag/v1.8).
2. Extract `plugin.json`, `backend/`, and `public/` into your Steam Millennium plugins directory.
3. Restart Steam (or reload plugins).

---

## Project Structure

- `plugin.json` — Millennium plugin manifest and metadata.
- `backend/` — Lua backend (`main.lua`, `paths.lua`, `steam_utils.lua`, `plugin_logger.lua`) handling local RPC and Steam filesystem integration.
- `public/` — Injected Steam CEF script (`datajackui.js`), stylesheets, and themes.
