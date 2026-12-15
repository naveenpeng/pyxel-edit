<h1 align="center">Pyxel Edit - Tile Map Pixel Art Editor on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-6366f1?style=flat" alt="Version 2026"></p>

<p align="center"><i>Pyxel Edit - pixel art editor, tile map editor, sprite sheet tool, game art software</i></p>

<p align="center"><img src="./assets/cover.png" alt="Pyxel Edit on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Download for Windows 10/11</h2>

<p align="center">
  <a href="https://naveenpeng.github.io/pyxel-edit/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added a live tile preview strip that re-renders instantly when you paint or erase in the map panel, without rebuilding the tileset.
* Fixed tile layer reordering inside the Layers panel occasionally swapping the wrong layer after a tileset resize toggled tile size.
* Improved brush stamp performance on maps above 1024x1024 tiles by caching the active tile region instead of redrawing the whole canvas.
* Removed the legacy "Export Tileset Only" entry from the Export menu, since the Export dialog now handles tileset-only output.
* Added support for importing and exporting .aseprite files while preserving frame tags and layer names.

## Recent releases
​
| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-05-14 | Live tile preview strip, cached brush stamps, .aseprite frame tags |
| 2026.1 | 2026-02-27 | Multi-tile selection in the map panel, Aseprite fix |
| 2025.4 | 2025-11-06 | Export dialog rewrite, tileset padding control, layered PNG |
| 2025.3 | 2025-08-19 | New tween dialog, canvas pan wheel setting, crash fix |
| 2025.2 | 2025-05-02 | Saved color palettes, Gif export quality option, undo fix |

## Core features

* Draw tiles directly in a live map preview while the tileset and map panels stay in sync.
* Maintain multiple tile layers and reorder them to compose parallax backgrounds and foregrounds.
* Rearrange, duplicate, and flip tiles inside the tileset with the tileset editing tools.
* Animate sprites with a frame timeline and onion skinning, then export to a sprite sheet or animated gif.
* Import and export PNG, .aseprite, and sprite sheet strips with per-tile padding options.
* Store named color palettes and pick colors with an eyedropper across the map and tileset panels.
* Configure tile size, grid spacing, and canvas zoom per project, saved alongside the document.
* Undo and redo across map, tileset, and timeline edits with a configurable history depth.

## Migration from previous versions

The 2026.2 release writes project files with a new header flag for the live tile preview strip and the cached brush region. Existing .pyx files open without conversion and are rewritten in the new format on save, so older builds will refuse to open files saved after this upgrade. The per-user settings location moved from the roaming folder to a dedicated Pyxel Edit settings folder under local app data, and the legacy Export Tileset Only action is gone from the Export menu.

Before upgrading, close Pyxel Edit and copy any .pyx files you rely on to a backup folder. Copy the old settings folder contents into the new settings folder so your palettes, canvas pan behavior, and undo history depth carry over, then launch the new version and confirm your palettes appear in the Colors panel. Version 2025.4 or newer is required to upgrade directly; users on earlier builds should update to 2025.4 first.

## FAQ

### Can I open a .pyx file saved in an older Pyxel Edit build in 2026.2?
​
Yes. Older project files open directly, and they are rewritten in the current format the next time you save them.
​
### How do I convert an Aseprite animation into a tile-animated Pyxel Edit project?

Import the .aseprite file from the File menu, keep the frame tags, then assign the imported frames to tiles in the tileset panel and rebuild the animation on the frame timeline.

### Does the map preview update while I paint, or only after a save?
​
It updates as you paint. The live tile preview strip re-renders on each stroke, and the cached brush region keeps large maps responsive.

### Where are color palettes stored, and can I move them between machines?

Palettes are saved as files inside the Pyxel Edit settings folder. Copy that folder to the same location on another Windows machine to carry your palettes across.

## Notes

Pyxel Edit is a product name and remains the property of its respective owner. Aseprite is a trademark of its developer, referenced here only for file format compatibility. Windows 10 and Windows 11 are trademarks of Microsoft Corporation. Feature names and menu labels reflect the current release and may change in future versions.

<!-- m:63cf28a499 -->
