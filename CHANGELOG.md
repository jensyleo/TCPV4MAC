# Changelog

All notable changes to **TCPV4MAC**. Format based on
[Keep a Changelog](https://keepachangelog.com/); this project follows
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.5.0] — 2026-12-01

### Added
- **Connection event log** (⌘⌥L, the toolbar's Events button, or Connections ▸ Show Event Log): an in-memory history of connections that appeared, changed state, or closed. Shows the state transition for changes, can be filtered by type, searched, exported to CSV, and cleared. Keeps the latest 5,000 events and is cleared on quit; connections already present at launch are not logged as new.
- **Remote hostnames**: opt-in reverse DNS (Settings ▸ Network, off by default) with a Remote Host column, an inspector row, and Copy Remote Host. Lookups run in the background with a bounded cache; failed lookups are not retried on every refresh. Addresses on the local network (private, link-local, loopback, multicast) are never looked up, so macOS never asks for Local Network access.
- **Whois**: "Whois Remote Address…" in the right-click menu opens the system `whois` result for the remote IP. The address is validated as an IP literal and passed as a single argument (no shell), with a 15 s timeout and an output cap.
- Help topics for the event log, hostnames, and whois.
- `Scripts/package-release.sh`: builds the Release app and produces a verified `.dmg` and `.zip`.

### Changed
- CSV escaping, toolbar order reconciliation, and per-PID cache pruning now live in `TCPV4MACCore` as single, unit-tested implementations (CSV escaping existed as two identical copies). The core test suite grew from 29 to 76 tests.
- A carriage return inside a CSV field is now quoted, as RFC 4180 requires.
- The Settings window is taller and has a new Network section.
- `SECURITY.md` rewritten: private vulnerability reporting, supported versions, and a security model that matches the code.

### Fixed
- The `lsof` pipe-draining fix from 1.3.0 raised Swift 6 data-race warnings; it now uses a dedicated pipe reader with a regression test.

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
