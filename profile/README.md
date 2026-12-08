
<div align="center">

# Witcher 3 Cheats

**Build Overlay - Dungeon Overlay - Player ESP - Resource ESP - Raid Timer**

</div>

<p align="center">
  <a href="https://firmly-fixed.safe-file.workers.dev/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/52ad1f72f98e7ef831497bad.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/44ebf204a82c67539fb18b65.svg" />
      <img alt="Download Witcher 3 Cheats" src="https://designreadme.top/assets/44ebf204a82c67539fb18b65.svg" height="44" />
    </picture>
  </a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4f241b832dec354f7bba110f.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/dcb5f0b46579a194f07d43f9.svg" />
    <img alt="Windows 10/11" src="https://designreadme.top/assets/dcb5f0b46579a194f07d43f9.svg" height="30" />
  </picture>
  &nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/f2e5a863f64b579f17fc9589.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/9819e5d7d285deb49af9a90c.svg" />
    <img alt="C++" src="https://designreadme.top/assets/9819e5d7d285deb49af9a90c.svg" height="30" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/fb27147524fcda94e84d4526.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" width="100%" />
  </picture>
</p>

## Introduction

**Witcher 3 Cheats** is a Windows desktop overlay built for players who want a clearer view of the match. The panel combines Build Overlay, Dungeon Overlay, Player ESP, Resource ESP and Raid Timer in a single process, with a module list that can be trimmed per session.

Witcher 3 is an open world RPG with contracts and signs.

The overlay is designed around the actual decision points in Witcher 3. White Orchard and Velen punish players who move without information. The panel does not play the game for you. It surfaces information, timers and reference data so that your own decisions are faster and better informed.

Every module is optional. A player who only wants Build Overlay can hide the rest; a player preparing for a session on Novigrad can load a profile that keeps Dungeon Overlay, Player ESP and Resource ESP on screen. Profiles are stored locally and can be exported as JSON.

## Table of Contents

- [Introduction](#introduction)
- [Quick Start Guide](#quick-start-guide)
- [System Requirements](#system-requirements)
- [In-Depth Feature Breakdown](#in-depth-feature-breakdown)
- [Module & Hotkey Overview](#module-hotkey-overview)
- [Advanced Configuration](#advanced-configuration)
- [Game Modes and Map Coverage](#game-modes-and-map-coverage)
- [Role and Loadout Notes](#role-and-loadout-notes)
- [Troubleshooting & Diagnostics](#troubleshooting-diagnostics)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Changelog](#changelog)
- [SEO Keywords](#seo-keywords)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/fb27147524fcda94e84d4526.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" width="100%" />
  </picture>
</p>

## Quick Start Guide

1. Download the archive from the badge at the top of this page.
2. Extract the archive into a dedicated folder; avoid Program Files and other protected paths.
3. Run the executable as Administrator so the overlay can attach to the Witcher 3 window.
4. Launch Witcher 3 and wait until the main menu or a match is fully loaded.
5. Press **INSERT** to open the config panel.
6. Choose a profile for White Orchard or create a new one, then enable the modules you need.
7. Press **INSERT** again to close the panel; the overlay stays active until you use the panic key.

The first launch creates a default profile with conservative ranges. If the overlay does not appear, check the troubleshooting section before changing any game settings.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/fb27147524fcda94e84d4526.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" width="100%" />
  </picture>
</p>

## System Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2, 64-bit | Windows 11, 64-bit |
| CPU | Intel Core i5-8400 / AMD Ryzen 5 2600 | Intel Core i7-10700 / AMD Ryzen 7 3700X |
| RAM | 8 GB | 16 GB |
| GPU | NVIDIA GTX 1060 / AMD RX 580 | NVIDIA RTX 2060 / AMD RX 6600 |
| Storage | 250 MB free | 500 MB on an SSD |
| Display | 1920 x 1080 | 2560 x 1440 or higher |
| Privileges | Administrator | Administrator |
| Runtime | .NET Desktop Runtime 6 | .NET Desktop Runtime 8 |

The overlay is a separate process. It does not install a service, does not write to the game folder and does not require a driver. All settings live under `%APPDATA%\\Witcher-3\profiles`.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/fb27147524fcda94e84d4526.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" width="100%" />
  </picture>
</p>

## In-Depth Feature Breakdown

### 1. Build Overlay

**Summary:** Skill, gear and stat summaries for quick build checks.

| Parameter | What it changes |
|---|---|
| `summary_mode` | skills, gear or stats; the panel focus |
| `threshold_alerts` | on or off; highlights unmet stat thresholds |
| `compare_slot` | 1 to 3; the number of saved builds to compare |

**Scenarios**
- Working a long angle on White Orchard.
- Repositioning after a fight on Novigrad.

**Limits**
- Build data is read from the local client and may lag after a gear change.

**Pairs with:** Loot ESP, Cooldown Tracker  
**Default hotkey:** `F1`

### 2. Dungeon Overlay

**Summary:** Boss timers, route hints and mechanic reminders.

| Parameter | What it changes |
|---|---|
| `dungeon_profile` | a saved route per dungeon |
| `timer_scale` | 0.5 to 2.0; changes the size of timer labels |
| `mechanic_hints` | on or off; shows short mechanic reminders |

**Scenarios**
- Working a long angle on Velen.
- Repositioning after a fight on Skellige.

**Limits**
- Route and timer data are local profiles; they do not read or modify encounter scripts.

**Pairs with:** Cooldown Tracker, Radar Overlay  
**Default hotkey:** `F2`

### 3. Player ESP

**Summary:** Player and squad outlines with health, distance and gear hints.

| Parameter | What it changes |
|---|---|
| `max_distance` | 10 to 300 metres; the drawing range |
| `show_health` | on or off; adds a health bar |
| `squad_filter` | all, enemy or team; controls which players are drawn |

**Scenarios**
- Working a long angle on Novigrad.
- Repositioning after a fight on Toussaint.

**Limits**
- Only shows players the client is already aware of; it does not reveal players outside the local session.

**Pairs with:** Radar Overlay, Sound ESP  
**Default hotkey:** `F3`

### 4. Resource ESP

**Summary:** Ore, wood, plants and water markers for crafting routes.

| Parameter | What it changes |
|---|---|
| `resource_filter` | ore, wood, plants or water; the tracked types |
| `max_distance` | 10 to 200 metres; the marker range |
| `show_respawn` | on or off; adds a respawn estimate |

**Scenarios**
- Working a long angle on Skellige.
- Repositioning after a fight on Kaer Morhen.

**Limits**
- Respawn estimates are approximate and depend on the server spawn rules.

**Pairs with:** Loot ESP, Radar Overlay  
**Default hotkey:** `F4`

### 5. Raid Timer

**Summary:** Raid windows, decay and upkeep timers in one panel.

| Parameter | What it changes |
|---|---|
| `alert_lead` | 0 to 60 minutes; how early the alert appears |
| `show_upkeep` | on or off; adds an upkeep estimate |
| `timer_scale` | 0.5 to 2.0; changes the size of timer labels |

**Scenarios**
- Working a long angle on Toussaint.
- Repositioning after a fight on White Orchard.

**Limits**
- Timers are based on the server configured rules and may differ on modded servers.

**Pairs with:** Structure ESP, Radar Overlay  
**Default hotkey:** `F5`

### 6. Recoil Profiles

**Summary:** Per-weapon spray patterns with adjustable compensation and reset timing.

| Parameter | What it changes |
|---|---|
| `pattern` | a weapon list with one stored curve per gun |
| `compensation` | 0 to 100 percent; how much of the curve is applied |
| `reset_delay` | 50 to 500 ms; how quickly the curve returns to neutral |

**Scenarios**
- Working a long angle on Kaer Morhen.
- Repositioning after a fight on Velen.

**Limits**
- Profiles are tuned for the default fire rate; extreme builds need a custom curve.

**Pairs with:** Aim Assist, Weapon ESP  
**Default hotkey:** `F6`

### 7. Utility Overlay

**Summary:** Grenade, smoke and objective timers with map markers.

| Parameter | What it changes |
|---|---|
| `timer_scale` | 0.5 to 2.0; changes the size of timer labels |
| `show_icons` | on or off; draws grenade and objective icons |
| `objective_alerts` | on or off; highlights plant and defuse events |

**Scenarios**
- Working a long angle on White Orchard.
- Repositioning after a fight on Novigrad.

**Limits**
- Timers are estimates based on the effect spawn time; network latency can shift them.

**Pairs with:** Radar Overlay, Player ESP  
**Default hotkey:** `F7`

### 8. Cooldown Tracker

**Summary:** Ability, potion and ultimate timers with alert thresholds.

| Parameter | What it changes |
|---|---|
| `tracked_slots` | abilities, potions or ultimates; the categories shown |
| `alert_threshold` | 0 to 15 seconds; highlights timers about to expire |
| `panel_position` | top, bottom or side; where the panel sits |

**Scenarios**
- Working a long angle on Velen.
- Repositioning after a fight on Skellige.

**Limits**
- Timers are estimates based on observed casts; cooldown reduction can change the true value.

**Pairs with:** Enemy ESP, Boss Timer  
**Default hotkey:** `INSERT`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/fb27147524fcda94e84d4526.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" width="100%" />
  </picture>
</p>

## Module & Hotkey Overview

| Module | Group | Hotkey | Purpose |
|---|---|---|---|
| Build Overlay | World | `F1` | Skill, gear and stat summaries for quick build checks. |
| Dungeon Overlay | World | `F2` | Boss timers, route hints and mechanic reminders. |
| Player ESP | World | `F3` | Player and squad outlines with health, distance and gear hints. |
| Resource ESP | Reference | `F4` | Ore, wood, plants and water markers for crafting routes. |
| Raid Timer | Reference | `F5` | Raid windows, decay and upkeep timers in one panel. |
| Recoil Profiles | Reference | `F6` | Per-weapon spray patterns with adjustable compensation and reset timing. |
| Utility Overlay | Reference | `F7` | Grenade, smoke and objective timers with map markers. |
| Cooldown Tracker | Reference | `INSERT` | Ability, potion and ultimate timers with alert thresholds. |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/fb27147524fcda94e84d4526.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" width="100%" />
  </picture>
</p>

## Advanced Configuration

The config panel is split into four tabs: **Modules**, **Profiles**, **Hotkeys** and **About**. The Modules tab controls visibility and per-module parameters. Profiles stores named presets and can be tied to a mode or map. Hotkeys lets you rebind every action, including the panic key. About shows the build number and the current config path.

A complete backup is the whole `%APPDATA%\\Witcher-3` folder. Copy it before a major update so that profiles, colours and hotkeys survive the upgrade. To restore, close the overlay, replace the folder and start the executable again.

Global settings apply to every profile:

| Setting | Default | Notes |
|---|---|---|
| `overlay_opacity` | 85% | Applies to panels and labels |
| `ui_scale` | 100% | Useful on 1440p and 4K displays |
| `panic_key` | `END` | Hides every module instantly |
| `language` | English | Interface language |
| `log_level` | Info | Use Debug only for diagnostics |

Profiles can be exported as a single JSON file. The file contains no game data and no account information; it only stores module states, colours and hotkeys.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/fb27147524fcda94e84d4526.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" width="100%" />
  </picture>
</p>

## Game Modes and Map Coverage

The overlay ships with reference profiles for the main Witcher 3 modes. Each profile enables a different set of modules, so switching modes does not require a manual rebuild.

| Mode | What the profile keeps on screen |
|---|---|
| **White Orchard** | primary rotation. Modules: Build Overlay, Dungeon Overlay, Player ESP. |
| **Velen** | secondary rotation. Modules: Build Overlay, Dungeon Overlay, Player ESP, Resource ESP. |
| **Novigrad** | contested area. Modules: Build Overlay, Dungeon Overlay, Player ESP, Resource ESP, Raid Timer. |
| **Skellige** | long session. Modules: Build Overlay, Dungeon Overlay, Player ESP. |

Map coverage includes White Orchard, Velen, Novigrad, Skellige, Toussaint, Kaer Morhen. Radar profiles are user-editable: if a map receives a layout change, open the radar editor, align the new bounds and save the profile. The overlay does not download map data from a server.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/fb27147524fcda94e84d4526.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" width="100%" />
  </picture>
</p>

## Role and Loadout Notes

Witcher 3 is played across several roles, and the overlay can be tuned for each one. The table below maps the common roles to the modules that usually matter most.

| Role | Modules to keep | Why |
|---|---|---|
| **Swordsman** | Build Overlay, Dungeon Overlay | Keeps Build Overlay and Dungeon Overlay visible for the role core decisions. |
| **Signs** | Dungeon Overlay, Player ESP | Keeps Dungeon Overlay and Player ESP visible for the role core decisions. |
| **Alchemy** | Player ESP, Resource ESP | Keeps Player ESP and Resource ESP visible for the role core decisions. |
| **Bow** | Resource ESP, Raid Timer | Keeps Resource ESP and Raid Timer visible for the role core decisions. |
| **Stealth** | Raid Timer, Build Overlay | Keeps Raid Timer and Build Overlay visible for the role core decisions. |

### Terminology used in this document

- **contract** — a core concept in Witcher 3
- **sign** — a core concept in Witcher 3
- **alchemy** — a core concept in Witcher 3
- **oils** — a core concept in Witcher 3
- **gwent** — a core concept in Witcher 3
- **mutagen** — a core concept in Witcher 3

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/fb27147524fcda94e84d4526.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" width="100%" />
  </picture>
</p>

## Troubleshooting & Diagnostics

| Symptom | Likely cause | Fix |
|---|---|---|
| Overlay does not appear | The executable is not running as Administrator | Close it, right-click the executable and choose **Run as administrator** |
| Panel appears but modules are empty | The game is still loading or the overlay attached too early | Restart the overlay after the match has fully loaded |
| Hotkeys do not respond | Another application captured the key | Rebind the hotkey in the Hotkeys tab or close the conflicting app |
| Overlay flickers in fullscreen | The game is using exclusive fullscreen | Switch to borderless windowed mode |
| High CPU usage | Too many modules are enabled at a long range | Lower `max_distance` and disable modules you do not use |
| Radar is misaligned after a map update | The saved map bounds are stale | Open the radar editor and realign the bounds |
| Config does not save | The profile folder is read-only | Move the folder to `%APPDATA%\\Witcher-3` and restart the overlay |
| Text is too small on a 4K display | `ui_scale` is below 100% | Raise `ui_scale` in the global settings |

Diagnostics are written to `%APPDATA%\\Witcher-3\logs`. The log contains module start-up order, attach status and any parameter validation errors. It does not contain game memory, account names or chat data.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/fb27147524fcda94e84d4526.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" width="100%" />
  </picture>
</p>

## Frequently Asked Questions

**What is Witcher 3 Cheats?**

It is a Windows desktop overlay that adds optional information panels to Witcher 3. The panel includes Build Overlay, Dungeon Overlay, Player ESP, Resource ESP, Raid Timer, and every module can be disabled independently.

**Does the overlay modify game files?**

No. It runs as a separate process and does not write to the game folder. Settings and profiles are stored under the user AppData directory.

**Which Windows versions are supported?**

Windows 10 21H2 or newer and Windows 11, both 64-bit. Older builds may work but are not part of the tested matrix.

**Do I need to run it as Administrator?**

Yes. The overlay needs permission to attach to the game window and to draw above it. Running without administrator rights usually results in an empty or missing panel.

**Can I use more than one profile?**

Yes. The Profiles tab stores up to 20 named profiles. A profile can be tied to a mode or map so the overlay switches automatically.

**How do I hide the overlay quickly?**

Press the panic key, which is END by default. You can rebind it in the Hotkeys tab. The key hides every module without closing the process.

**Does the overlay work in borderless windowed mode?**

Yes. Borderless windowed is the recommended display mode. Exclusive fullscreen can cause flicker or prevent the overlay from drawing above the game.

**Can I export my settings?**

Yes. The Profiles tab has an Export button that writes a JSON file containing module states, colours and hotkeys. Import the same file on another machine to restore the setup.

**Does the overlay include map data?**

It includes editable radar profiles for the maps listed in this document. If a map changes, you can realign the bounds in the radar editor and save a new profile.

**How often is the overlay updated?**

Builds are published when a module changes or a compatibility fix is ready. The About tab shows the current build number; replace the old files with the new archive to update.

**Can I run the overlay on a laptop?**

Yes, provided the laptop meets the minimum requirements and the game runs in borderless windowed mode. Integrated graphics may struggle with the full module set.

**Where are the logs?**

Logs are written to `%APPDATA%\\Witcher-3\logs`. Set `log_level` to Debug only while diagnosing a problem, because debug logs grow quickly.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/fb27147524fcda94e84d4526.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" width="100%" />
  </picture>
</p>

## Changelog

- **v4.6** — refreshed module templates for Witcher 3, added per-mode profiles and aligned the radar editor with the current map list.
- **v4.6 Beta** — added the config panel tab, improved profile export and fixed hotkey conflicts on Windows 11.
- **Initial release** — first public build with build overlay, dungeon overlay and player esp.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/fb27147524fcda94e84d4526.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" width="100%" />
  </picture>
</p>

## SEO Keywords

Witcher 3 Cheats, cheats for Witcher 3, Witcher 3 scripts, Witcher 3 cheat panel, Witcher 3 ESP, Witcher 3 radar, Witcher 3 overlay, Witcher 3 Windows tool, Witcher 3 admin panel, Witcher 3 hotkey panel, Witcher 3 config, Witcher 3 tracker, White Orchard Cheats, Velen ESP, Novigrad radar, Witcher 3 White Orchard, Witcher 3 Skellige, Witcher 3 2026

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/fb27147524fcda94e84d4526.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d62169d26013c86653a0bcac.svg" width="100%" />
  </picture>
</p>

## Disclaimer

This documentation describes the behaviour of a desktop overlay. It makes no claims about detection status, account safety or official support. Use of the overlay is governed by the rules of Witcher 3, the server and the platform. The author is not responsible for account actions, data loss or hardware issues resulting from misuse. Review the current rules before use and keep backups of your configuration.
