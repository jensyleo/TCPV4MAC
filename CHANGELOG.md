# Changelog

All notable changes to **TCPV4MAC**. Format based on
[Keep a Changelog](https://keepachangelog.com/); this project follows
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.4.0] — 2026-09-07

### Added
- **Redesigned Help window**: replaced the single alert-style Help panel with a searchable sidebar of topics (What TCPV4MAC does, Keyboard Shortcuts, Toolbar & customization, Row colors & status, Filtering and searching, Columns & the inspector, Right-click actions, Exporting connections, Run as Administrator, Settings) — covers the app end to end instead of one short summary.

## [1.3.0] — 2026-08-25

### Fixed
- **Pipe deadlock (latent)** in `lsof` invocation: stdout and stderr are now drained concurrently instead of sequentially, removing a scenario where a full stderr pipe (e.g. many permission-denied warnings) could block the app from ever reading stdout.
- **Stale bundle ID for reused PIDs**: the process-enrichment cache keyed by PID is now pruned every refresh tick against the live PID set, so a PID recycled by the kernel to a different process no longer shows the previous process's cached bundle identifier.

### Changed
- Icon, bundle ID, and code-signature caches are now pruned every refresh tick against the live snapshot instead of growing unbounded for the app's entire session.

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
