# Changelog

All notable changes to RingScan are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.10] - 2026-12-23

### Changed

- The chart is now centered and uses the free space in its rectangle more
  fully: the view picks the rotation at which the painted content can be
  scaled largest, then fits that content with translation. This removes the
  unused margin at the bottom (and the other sides) while still keeping every
  segment inside the chart area and without stretching any segment.

## [0.1.9] - 2026-12-23

### Fixed

- The chart no longer cuts segments off at the edges of its area. The view
  is now fitted to everything it paints — the center disc, all arcs and the
  virtual-leaf extensions — so every segment stays visible. The chart is
  still rotated to point its longest ray toward the nearest corner, but it
  is only enlarged until its actual content fits the rectangle; the
  circumscribed zoom from 0.1.8 is gone.

## [0.1.8] - 2026-12-23

### Changed

- The chart is now enlarged uniformly to fill its rectangular area: the
  outer circle passes through the rectangle's corners, and the chart is
  rotated so the midpoint of its longest ray points at the nearest corner.
  Arcs that leave the rectangle are clipped by the chart area; no individual
  segment is lengthened. The neutral circular backdrop from 0.1.7 is gone.

## [0.1.7] - 2026-12-23

### Changed

- The chart now fills its whole circular plotting area. A neutral circular
  backdrop sits behind the arcs, so empty wedges above files and shallow
  branches no longer leave the chart looking under-filled. Files, folders
  and "smaller items" groups keep their own single sectors; nothing is
  stretched to the rim.

## [0.1.6] - 2026-12-22

### Fixed

- Files and other leaves are drawn only once, at their own ring, again. The
  extension that pulled them out to the chart's rim made large files look
  duplicated; only the virtual leaves (unaccounted, reserved and free
  space) still fill the wedge above them.

## [0.1.5] - 2026-12-22

### Changed

- The program name now includes its version in the window title and
  sidebar ("RingScan 0.1.5").

## [0.1.4] - 2026-12-22

### Changed

- "Smaller items" groups are no longer extended to the outer edge. Only
  files, empty folders and virtual leaves (unaccounted, reserved and free
  space) fill the rings above them. This keeps the chart's size/depth
  outline instead of turning the whole disc grey.

## [0.1.3] - 2026-12-22

### Fixed

- The sunburst now fills its disc: leaf arcs (files, empty folders and
  "smaller items" groups) extend to the outer edge instead of leaving
  empty wedges above them.

## [0.1.2] - 2026-12-22

### Added

- **Russian, Chinese (Simplified), Spanish, German and French interfaces**,
  with local number, size, percentage and date formatting. Each is used
  automatically when the Windows display language matches, and can be
  chosen in Settings › Language.

## [0.1.1] - 2026-11-15

### Changed

- **The number of rings adapts to the window size by default**, so names
  fit: as many rings as the chart has room for while the outermost one
  still takes a line of text (3 at the smallest window, 8 at 1280×640, 9
  at 1280×800, 12 at 1920×1080; it used to be 12 everywhere, which left
  3 names readable in a 1280×640 window and none in the smallest one).
  Colored by file type or age, where the colors matter more than the
  names, the chart keeps a few more, thinner rings (12 at 1280×800). A
  change of the count animates. Settings > Rings: **Auto** or a fixed
  number (3 to 24). A settings file with the old default of 12 switches
  to Auto; any other number you chose stays.
- Names that are too wide for the middle of a curved ring are moved
  toward its inner edge, where the ring has room for them, instead of
  being left out.

## [0.1.0] - 2026-11-15

First public release: a disk usage visualizer for Windows 10 and 11 (x64)
that shows where your space went as a sunburst chart.

### Added

- **Sunburst chart** of the whole PC ("This PC": all fixed drives at once),
  a single drive or any folder. Rings go outward one folder level at a
  time and each arc's angle is proportional to its size. Hover for size,
  share, file and folder counts and date; click to zoom in (animated),
  click the center to go back up.
- **Fast scanning with a live chart.** Run as administrator and NTFS drives
  are read straight from the master file table (MFT): about a million files
  in 4 to 5 seconds, including folders a normal scan is denied. Without
  elevation, drives are walked in parallel (several threads per disk,
  different disks at once). The chart grows while the scan runs, and the
  status bar shows the method used per drive and why.
- **Scans kept in memory**: switching between drives, "This PC" and folders
  shows the earlier scan instantly instead of scanning again (F5 rescans).
- **Side panels**: the focused folder's contents (sortable), the largest
  files and a breakdown by file type; drives with free space; the Recycle
  Bin with its size and "Empty"; a shortcut to Settings > Installed apps.
- **Search** by name, with the matches highlighted in the chart.
- **Color modes**: by folder, by file type or by age.
- **Ukrainian and English** interface, light and dark themes following
  Windows, per-monitor DPI, Windows 11 look.
- **Honest totals**: each drive shows `<reserved by Windows>` (the storage
  reserve Windows keeps for updates, about 5 GB on a system drive) and
  `<unaccounted>` (used space the scan could not see), so a drive adds up to
  what Windows reports. Free space is written in the center of the chart;
  a setting draws it as an arc instead. These areas fill their wedge out to
  the edge of the chart (hatched for space no file explains), so they never
  look like a hole in it.
- **Accurate sizes**: size on disk or logical size; hard links counted
  once; junctions and symbolic links listed but not followed; cloud
  placeholders (OneDrive and similar) counted by what they use locally.
- **Act on what you find**: Open, Show in Explorer, Copy path, Properties,
  Rescan, Move to Recycle Bin and Delete permanently, from the context menu
  or the keyboard. Totals and free space update right away.
- **Safe deletes.** Every delete is confirmed. Moving to the Recycle Bin
  never silently turns into a permanent delete: if the bin refuses an item,
  RingScan says so and asks separately. Names ending in a dot or a space
  are handled exactly, and an item that changed after you selected it is
  not deleted.
- Optional **"Open in RingScan"** entry in the Explorer context menu for
  folders and drives (per user, no administrator rights needed).
- **Headless command line**: `RingScan.exe --cli <PATH|X:|all>` prints a
  report; `--json` for machine-readable output, `--dump FILE` to also
  write every file to a tab-separated list.
- A single **portable exe** (about 14 MB): no installer, no runtime
  dependencies; settings live in `%APPDATA%\RingScan`. RingScan makes no
  network requests.

### Notes

- The exe is not code-signed, so Windows SmartScreen may warn on first
  start ("Windows protected your PC" > **More info** > **Run anyway**).
  Releases come with a SHA-256 file and a GitHub build provenance
  attestation instead; see [Download](https://github.com/dimanester/ringscan#download).

[Unreleased]: https://github.com/dimanester/ringscan/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/dimanester/ringscan/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/dimanester/ringscan/releases/tag/v0.1.0
