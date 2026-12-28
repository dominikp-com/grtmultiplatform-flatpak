# GRTMultiPlatform Flatpak

Unofficial Flatpak packaging and repository for [GRTMultiPlatform](https://github.com/XquiziT-Arms/GRTMultiPlatform), a cross-platform rewrite of Gordon's Reloading Tool by XquiziT Arms.

> **Disclaimer:** This repository only packages the official pre-built Linux releases of GRTMultiPlatform into a Flatpak. It is not affiliated with XquiziT Arms or the original Gordon's Reloading Tool team. Always verify load data against published reloading manuals. You use this software and its results at your own risk.

[![Build Flatpak](https://github.com/dominikp-com/grtmultiplatform-flatpak/actions/workflows/build-flatpak.yml/badge.svg)](https://github.com/dominikp-com/grtmultiplatform-flatpak/actions/workflows/build-flatpak.yml)

## Prerequisites

Ensure Flatpak and the Flathub remote are configured on your system (needed to fetch the Freedesktop `25.08` runtime):

```bash
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

## Option 1: Install from the Flatpak Repository (Recommended)

Adding the GitHub Pages repository allows you to receive automatic updates via `flatpak update`.

1. **Add the repository:**
   ```bash
   flatpak remote-add --user --if-not-exists grtmultiplatform \
     https://dominikp-com.github.io/grtmultiplatform-flatpak/grtmultiplatform.flatpakrepo
   ```

2. **Install the application:**
   ```bash
   flatpak install --user grtmultiplatform com.xquizitarms.GRTMultiPlatform
   ```

3. **Update later:**
   ```bash
   flatpak update
   ```

## Option 2: Offline Install via `.flatpak` Bundle

If you prefer a single-file offline installer, download the latest `.flatpak` bundle from the [Releases](https://github.com<your-github-username>/<your-repo-name>/releases) page and run:

```bash
flatpak install --user GRTMultiPlatform-<version>-x86_64.flatpak
```

## Running & Data Location

* **Launch:** Open **GRTMultiPlatform** from your application menu, or run:
  ```bash
  flatpak run com.xquizitarms.GRTMultiPlatform
  ```
* **User Data & Database:** Because GRTMultiPlatform requires writable access next to its executable for plugins and database entries, the Flatpak wrapper runs the app out of `~/.var/app/com.xquizitarms.GRTMultiPlatform/data/GRTMultiPlatform/`. Your custom loads, powders, and settings persist across Flatpak updates.

## Uninstall

```bash
flatpak uninstall --user com.xquizitarms.GRTMultiPlatform
flatpak remote-delete --user grtmultiplatform
```

## Notes

All credit goes to [GRTMultiPlatform](https://github.com/XquiziT-Arms/GRTMultiPlatform) please pay tribute there. I put together this project to maintain a Flatpak bundle in-line with the official Linux releases. I will try to maintain this as time allows or until GMP has an official Flatpak installer. 
