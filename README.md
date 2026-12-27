<div align="center">

# 🎧 Sonar Manager

**Automatic SteelSeries Sonar game-channel preset switching for [Windhawk](https://windhawk.net)**

[![Windhawk](https://img.shields.io/badge/Windhawk-2.0%2B-blue?logo=windows)](https://windhawk.net)
[![Version](https://img.shields.io/badge/version-1.2-green)](./sonar-manager.wh.cpp)
[![License: MIT](https://img.shields.io/badge/license-MIT-yellow)](./LICENSE)
[![Upstream PR](https://img.shields.io/badge/upstream-PR%20%238896-orange)](https://github.com/ramensoftware/windhawk-mods/pull/8896)

</div>

![Sonar Manager — how it works](https://raw.githubusercontent.com/Axsayber/windhawk-mods/main/mods/images/sonar-manager-how-it-works.png)

Watches running processes and switches the **game channel** preset in SteelSeries Sonar to match the game you are playing. When no mapped game is running, it can restore a default preset (or leave Sonar alone).

## ✨ Features

- 🎮 **Automatic game matching** — recognizes running games without any configuration by comparing executable names and version info against your Sonar presets; built-in alias table covers popular games (`cs2.exe`, `valorant`, `minecraft`, …)
- 📋 **Games list (per-game setup)** — map each Sonar preset to a specific process trigger, with per-game **spatial audio** overrides
- 🔊 **Spatial audio controls** — global mode (Headphone/Speaker), Immersion (dB) and Distance (%) sliders that mirror Sonar's own tuning; speaker angles are never modified
- 🛡️ **Safe by design** — runs as a Windhawk *tool mod* in its own process; nothing is injected into games or Sonar
- 🔒 **Local only** — finds the Sonar API on `127.0.0.1` automatically and validates it with `GET /configs`; all traffic stays on your PC, no internet connections

## ⚙️ How it works

At the configured check interval the mod scans running processes against your Games list and applies the mapped preset via `PUT /configs/{id}/select`. Preset lists are cached from the last successful sync — steady-state scanning makes zero HTTP requests.

## 📦 Installation

1. Install [Windhawk](https://windhawk.net) (2.0+ recommended).
2. Download [`sonar-manager.wh.cpp`](./sonar-manager.wh.cpp) and open it with Windhawk, or use **Install from URL** with the raw file link.
3. Configure your default preset, games list and spatial audio settings in the mod UI.

## 🔗 Links

- **Upstream review:** [ramensoftware/windhawk-mods#8896](https://github.com/ramensoftware/windhawk-mods/pull/8896) — this repository is a standalone mirror for convenient installation and sharing.
- **Author:** [Axsayber](https://github.com/Axsayber)

## 📄 License

[MIT](./LICENSE) © Axsayber