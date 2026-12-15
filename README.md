<h1 align="center">Autodesk Autocad Mep 2026 - Building Systems Design for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-2ea44f?style=flat" alt="Version 2026"></p>

<p align="center"><i>Autodesk Autocad Mep 2026 - MEP drafting, duct and pipe routing, tool palettes, building systems</i></p>

<p align="center"><img src="./assets/cover.png" alt="Autodesk Autocad Mep 2026 on Windows, reference page banner" width="100%"></p>

<h2 align="center">🚀 Launch the Installer</h2>

<p align="center">
  <a href="https://opensmalltech.github.io/autodesk-autocad-mep-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added pressure drop calculation directly in the Duct Routing preferences dialog, with results written to a schedule tag.
* Fixed a crash when regenerating pipe networks that referenced an unloaded custom part catalog.
* Improved tool palette refresh speed on drawings with more than 400 MEP objects, cutting redraw time noticeably.
* Removed the legacy HVAC Loads command from the Analyze ribbon tab; use the updated calculation tools instead.
* Updated the bundled part catalog schema to support metric and imperial fittings in the same project file.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.3 | 2026-02-18 | Duct pressure drop in routing dialog, palette refresh speed, catalog schema update |
| 2026.2 | 2026-01-09 | Pipe network crash fix, schedule tag export fixes, panel schedule tweaks |
| 2026.1 | 2025-11-21 | Electrical circuit grouping, conduit run alignment, tool palette import fixes |
| 2026.0.2 | 2025-10-30 | Hotfix for plumbing fixture insertion, layer state restore fix |
| 2026.0.1 | 2025-10-14 | First maintenance release, ribbon tab loading fix, PDF plot correction |

## Core features

* Route ducts and pipes with size, elevation, and slope constraints applied during layout.
* Edit mechanical, electrical, and plumbing systems from a single tool palette organized by discipline.
* Generate and update schedules for ducts, pipes, fixtures, and circuits from the drawing model.
* Connect MEP objects to architectural underlays so moves propagate across linked levels.
* Run interference checks between duct runs, pipe runs, and structural elements.
* Publish multi-sheet MEP drawing sets to PDF and DWF with layer and plot style control.
* Support DWG file exchange with AutoCAD and other Autodesk building design products.

## Migration from previous versions
​
Drawings saved in AutoCAD MEP 2025 open in 2026 with their MEP objects intact, but the part catalog is upgraded on first save and cannot be reopened in 2025 afterward. Custom tool palettes stored under the 2025 user profile path are not read automatically, and the old HVAC Loads command has been removed from the ribbon.
​
Back up your 2025 tool palette folders and any custom part catalogs before upgrading. After installing 2026, use the Migrate Custom Settings utility on the Windows Start menu to import palettes, menus, and plot settings, then verify the catalog path under Options, Files, Tool Palettes File Locations.

## FAQ

### Do drawings saved in 2026 open in AutoCAD MEP 2025?

No. Once a drawing is saved in 2026, the upgraded part catalog and object data prevent it from opening cleanly in 2025. Keep a 2025 copy if you still need to share files with older seats.

### Where did the HVAC Loads command go?

It was removed from the Analyze ribbon tab in 2026.3. Use the duct and pipe calculation tools in the same tab, which now report pressure drop and sizing results to schedule tags.

### Can I keep using my custom tool palettes from 2025?

Yes, but they need to be imported. Copy your palette folders to a backup location, then run the Migrate Custom Settings utility after installation and point it at those folders.

### Does 2026 support both metric and imperial parts in one project?

Yes. The bundled catalog schema updated in 2026.3 allows metric and imperial fittings to coexist in a single project file, so mixed-unit coordination drawings no longer require separate catalogs.

## Notes

AutoCAD MEP is a trademark of Autodesk, Inc. This page describes the Windows release of AutoCAD MEP 2026 and is not affiliated with or endorsed by Autodesk. Feature availability may differ by subscription plan and region.

<!-- m:c380cd060b -->
