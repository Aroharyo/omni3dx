<p align="center"><img src="assets/icon.png" width="96" alt="Omni3Dx icon"></p>
<h1 align="center">Omni3Dx <sub><sup>3D</sup></sub></h1>
<p align="center"><b>Drillholes, sections, models, wireframes and plans in one 3D workspace.</b></p>
<p align="center">
  <a href="https://github.com/Aroharyo/omni3dx/releases/latest"><img alt="Latest release" src="https://img.shields.io/badge/version-3.5.0-0AA9C0?style=flat-square"></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%2F11-33434F?style=flat-square">
  <img alt="Offline first" src="https://img.shields.io/badge/offline-first-0AA9C0?style=flat-square">
  <img alt="Omni Platform stage" src="https://img.shields.io/badge/Omni%20Platform-DISCOVER%20%C2%B7%20MODEL-33434F?style=flat-square">
</p>

The 3D workspace of the Omni Platform: drillholes, sections, geological and seam models, wireframes, volumes and plans, built from the logs in OmniShed.

## Download

The first public release is being prepared. Its installer and user guide will appear on the Releases page.

**→ [Latest release](https://github.com/Aroharyo/omni3dx/releases/latest)** · [All releases](https://github.com/Aroharyo/omni3dx/releases) · [What's new](CHANGELOG.md)

## What it does

- **391 commands** on 11 ribbon tabs, found with Ctrl+K.
- **Logs and sections:** strip logs, cross-sections and plans from the drillhole database.
- **Models from logs:** implicit geological models (contacts, intrusions, veins, faults), seam models, wireframes and surfaces.
- **Geology matrix:** score drillhole intervals with weighted criteria and geochemical checks.
- **Volumes by bench** and cut/fill.
- **Plots:** print layouts to PDF, GeoPDF, GeoTIFF, SVG and PNG; section books.
- **Reads 30 file types, writes 17,** including common mine-planning string formats.

## Requirements

- Windows 10 or 11, 64-bit
- 8 GB RAM (16 GB for very large grids)
- A graphics card with WebGL 2 (any current integrated or dedicated GPU)
- About 400 MB of disk space
- No admin rights needed (per-user install)

## Install and update

1. Download `Omni3Dx-Setup-<version>.exe` from the [latest release](https://github.com/Aroharyo/omni3dx/releases/latest).
2. Run it. It installs for your Windows user only, with no admin rights. If SmartScreen warns, choose **More info › Run anyway** (the installer is not code-signed yet).
3. Optional: check the download with `Get-FileHash .\<file>.exe` in PowerShell and compare it with the SHA-256 in the release notes.
4. To update, run the new setup over the old one. Your projects and settings stay.

## User guide

The user guide (PDF) is attached to each release, next to the installer.

## Your data

Offline by default: no account, no licence server, no telemetry and no automatic updates. Online features (base maps and web map services) work only in the network mode you choose, every web request is written to a log you can read in the app, and an IT policy file can lock the mode.

## Part of the Omni Platform

Collect → Connect → Discover: data is captured once in the field, checked in one database, then mapped, modelled and analysed.

| | App | Stage | Role |
|---|---|---|---|
| <img src="https://raw.githubusercontent.com/Aroharyo/Aroharyo/main/assets/icons/omnifield.png" width="22" alt=""> | [OmniField](https://github.com/Aroharyo/omnifield) | Collect | field app (Android) |
| <img src="https://raw.githubusercontent.com/Aroharyo/Aroharyo/main/assets/icons/omnished.png" width="22" alt=""> | [OmniShed](https://github.com/Aroharyo/omnished) | Connect | geological database |
| <img src="https://raw.githubusercontent.com/Aroharyo/Aroharyo/main/assets/icons/omnigis.png" width="22" alt=""> | [OmniGIS](https://github.com/Aroharyo/omnigis) | Discover · Map | 2D maps |
| <img src="https://raw.githubusercontent.com/Aroharyo/Aroharyo/main/assets/icons/omni3dx.png" width="22" alt=""> | [Omni3Dx](https://github.com/Aroharyo/omni3dx) | Discover · Model | 3D models | ← you are here
| <img src="https://raw.githubusercontent.com/Aroharyo/Aroharyo/main/assets/icons/omnisyte.png" width="22" alt=""> | [OmniSyte](https://github.com/Aroharyo/omnisyte) | Discover · Analyse | analytics and reports |

More on the platform: **[github.com/Aroharyo](https://github.com/Aroharyo)**

## Support

Found a problem or have an idea? [Open an issue](https://github.com/Aroharyo/omni3dx/issues/new) or write to **fajriasfaro@gmail.com**.
Please never attach real project data, coordinates or lab results to an issue.

<sub>© 2026 Aroharyo · fajriasfaro@gmail.com. All rights reserved. This repository holds releases and documentation; the source code is private.</sub>
