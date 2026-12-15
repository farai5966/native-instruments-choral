<h1 align="center">Native Instruments Choral - Vocal Ensemble Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-2b8a3e?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><i>Native Instruments Choral - choir modeling, vocal ensemble plugin, formant shifting, four voice modes</i></p>

<p align="center"><img src="./assets/cover.png" alt="Native Instruments Choral on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ Setup and Launch</h2>

<p align="center">
  <a href="https://farai5966.github.io/native-instruments-choral/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## What's new in the latest release

* Added a new "Chamber" voice mode that narrows the ensemble spread for close-mic arrangements.
* Fixed voice count resetting to 8 after reloading a project saved with all 20 voices active.
* Improved CPU efficiency of the formant shift stage by roughly 18% when running 16 or more voices.
* Removed the legacy preset browser entry point and routed all preset loading through the MediaBay panel.
* Updated the bundled vocal model library to revision 2026.0, with refreshed attack samples for low registers.

## Recent releases

| Version | Date | Highlights |
|---|---|---|
| 2026.1 | 2026-02-10 | Chamber mode, CPU optimizations, preset routing change |
| 2025.4 | 2025-11-18 | Formant shift smoothing, voice pan law fix |
| 2025.3 | 2025-08-05 | 20-voice stability fix, model library update |
| 2025.2 | 2025-04-22 | Resizable interface, MIDI note range control |
| 2025.1 | 2025-01-14 | New formant engine, VST3 sidechain support |

## Core features

* Models a choir of up to 20 independent voices per instance.
* Offers four voice modes for different ensemble densities and registers.
* Shifts formants across a wide range without changing pitch.
* Runs as a VST3, AAX, or standalone instrument on Windows 10 and 11.
* Loads presets through the MediaBay panel with per-voice targeting.
* Displays a resizable interface with adjustable MIDI note range.
* Supports pitch bend, mod wheel, and aftertouch as voice modulation sources.

## Migration from previous versions
​
Version 2026.1 removes the legacy preset browser and requires all presets to load through the MediaBay panel. Projects authored in 2025.x open normally, but user presets stored in the old browser location are no longer listed and must be re-added. The voice count, mode, and formant settings all carry over unchanged.

Before upgrading, back up the Choral preset folder under `%USERPROFILE%\Documents\Native Instruments\User Content\Choral` to a separate drive. After installing 2026.1, open the MediaBay panel, point it at that backup folder, and rescan. Old browser presets are then re-imported automatically.

## FAQ

### How many voices can Choral run at once?

Choral models up to 20 individual voices per instance. The voice count is adjustable per preset, and the latest release adds a Chamber mode for narrower spreads.
​
### Does Choral work in a VST3 host that lacks sidechain routing?

Yes. Sidechain input is optional and only used by the modulation sources that listen to it. The plugin loads and runs normally without it.

### Can I change the formant shift without altering pitch?

Yes. Formant shifting is independent of pitch on the main control panel, and it is smoothed across the voice ensemble in version 2025.4 and later.

### Where are my Choral presets stored on Windows?

User presets live under `%USERPROFILE%\Documents\Native Instruments\User Content\Choral`. Since 2026.1 they are listed through the MediaBay panel rather than a separate browser.

## Notes

Native Instruments, Choral, and MediaBay are trademarks of Native Instruments GmbH. This page describes the plugin for Windows 10 and 11 users; version numbers and release dates reflect published updates.

<!-- m:63b68976f9 -->

