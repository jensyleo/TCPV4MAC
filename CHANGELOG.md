# Changelog

All notable changes to **TCPV4MAC**. Format based on
[Keep a Changelog](https://keepachangelog.com/); this project follows
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.2.0] — 2026-08-24

### Added
- **Customizable toolbar** with persistent drag-to-reorder via ⌘-drag and "Customize Toolbar…" context menu (AppKit NSToolbar bridge)
- **Timer icon** (⏱) for refresh rate button in toolbar

### Fixed
- **CWE-1236 CSV formula injection** in export: process/user names starting with `=`, `+`, `-`, `@`, tab, or CR now prefixed with `'` to prevent formula execution in Excel/Numbers
- **CWE-78 shell injection** in SudoRelaunch: executable path no longer interpolated into bash command string; now passed as positional parameter `$0`

### Added — 2026-07-16 · External dashboard card
- Added an **External** card to the dashboard (last card, right beside
  **Loopback**), mirroring the IPv4/IPv6 and TCP/UDP two-way switch cards.

## [1.0.0] — 2026-07-02

First release. A complete, lightweight macOS TCP/UDP connection inspector
(Sysinternals-TCPView-inspired): live table, filters, search, inspector, color
rules, context menu, CSV/JSON copy & export, admin mode, settings, uninstaller.
