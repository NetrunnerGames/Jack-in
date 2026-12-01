<div align="center">

<img src="public/jackin-icon.svg" width="96" height="96" alt="Jack-in Icon" />

# Jack-in

A Steam CEF store & library plugin for 1-click manifest addition, automatic build update checks, and seamless DataJackUI integration.

<a href="https://github.com/NetrunnerGames/Jack-in/releases/tag/v1.8"><img src="https://img.shields.io/badge/Jack--in_Plugin-v1.8-090a0f?style=for-the-badge&labelColor=090a0f&logo=steam&logoColor=00adf0" height="42" alt="Jack-in Release" /></a>
<a href="https://github.com/NetrunnerGames/DataJackUI/releases/latest"><img src="https://img.shields.io/badge/DataJackUI-Companion-090a0f?style=for-the-badge&labelColor=090a0f&logo=github&logoColor=00ffff" height="42" alt="DataJackUI" /></a>
<a href="https://github.com/NetrunnerGames/IceBreaker/releases/latest"><img src="https://img.shields.io/badge/IceBreaker-v2.19-090a0f?style=for-the-badge&labelColor=090a0f&logo=c%2B%2B&logoColor=00f5ff" height="42" alt="IceBreaker" /></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-090a0f?style=for-the-badge&labelColor=090a0f&logo=open-source-initiative&logoColor=3da639" height="42" alt="License" /></a>

<br /><br />

</div>

> [!IMPORTANT]
> **DISCLAIMER & NOTICE**
> Jack-in is an independent open-source Steam CEF plugin. It is not affiliated with, endorsed by, or associated with Valve Corporation or Steam. All game titles, trademarks, and registered assets belong to their respective owners.

## Overview

Jack-in integrates directly into the Steam client's CEF browser to provide 1-click game additions from Steam store pages, automatic in-place build update checks in the Steam Library, and custom theme & gamepad navigation support powered by DataJackUI's local RPC bridge.

## Key Capabilities

* **1-Click Storefront Integration**: Adds an **Add via DataJackUI** button directly on Steam store pages.
* **Automatic Library Build Updates**: Checks installed `.lua` manifest pins against the latest Steam build on Library load, updates `setManifestid` in-place, and triggers `/hot-reload` so Steam schedules updates natively.
* **Theme Engine**: Includes built-in themes (`dark`, `catppuccin`, `dracula`, `rosepine`, `ocean`, `forest`, `purple`, `space`, and more).
* **Gamepad Navigation**: Full controller navigation support across injected overlays and menus.

## Installation

1. Download `plugin.zip` from [Releases](https://github.com/NetrunnerGames/Jack-in/releases/latest) (or install automatically from **DataJackUI → Plugin**).
2. Extract `plugin.zip` into your Steam plugins directory (`%AppData%\DataJackUIGui\plugin\`).
3. Ensure **DataJackUI** is running alongside Steam.

## License

This project is licensed under the [MIT License](LICENSE).
