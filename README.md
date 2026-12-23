[English](README.md) | [Español](README.es.md)

# Cow Music Suite — Landing Page

Landing page and direct download hub for the **Cow Music Suite**, hosted via GitHub Pages at [omgitsthecow.github.io](https://omgitsthecow.github.io).

## Overview

A single-file static site (`index.html`) with no build step or external dependencies. It provides platform tabs (**Android**, **Windows**, **Linux**, **macOS**, **iOS**), auto-selects the visitor's OS tab on load, and resolves the latest GitHub Release download links dynamically with static fallback URLs.

## Featured Apps

| Platform | Apps |
| --- | --- |
| **Android** | CowbletonLive69 (`.apk` + `CowbletonBridge.exe`), CowDrums (`.apk`), CowFunkGuitar (`.apk`), CowRack (`.apk`), CowSynthBass (`.apk`), ReaperNote (`.apk` + `.ReaperOSC`), Spellchord (`.apk`) |
| **Windows** | CowDrums (`.msi` + VST3 `.zip`), CowRack (`.exe` + `.msi` + VST3 `.zip`), Cowssitura (`x64-setup.exe`), Spellchord (`Setup-x64.exe`) |
| **Linux** | CowDrums (`.deb` + VST3 `.zip`), Cowssitura (`amd64.deb` + `amd64.AppImage`), Spellchord (`Linux-x64.tar.gz`) |
| **macOS** | Cowssitura (`.dmg`) |
| **iOS** | CowDrums (`.ipa`), Spellchord (`unsigned.ipa`) |

App cards are sorted alphabetically within each platform tab.

## Local Preview

Open [index.html](index.html) directly in a browser, or serve the folder locally:

```bash
python3 -m http.server 8000
```

## Updating Links

Each download button in `index.html` uses `data-repo` and `data-match` attributes to look up the latest matching asset from the GitHub Releases API, falling back to its `href` URL if the API is unreachable or rate-limited.

## Links

- Live site: [https://omgitsthecow.github.io](https://omgitsthecow.github.io)
- GitHub organization / profile: [https://github.com/OmgItsThecow](https://github.com/OmgItsThecow)
- YouTube: [https://youtube.com/@basstardstar8114](https://youtube.com/@basstardstar8114)
