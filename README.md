# TCPV4MAC

A native macOS app that shows a **real-time graphical view of every TCP and UDP
connection** on the system and the process that owns it — inspired by
Microsoft Sysinternals' *TCPView*, but built from scratch with modern
Apple-native technologies.

> Original work. **Not affiliated with, endorsed by, or derived from** Microsoft
> or Sysinternals — only inspired by the idea. See [Credits](#credits--inspiration).

> Built and tested on **macOS 26 (Tahoe), Apple Silicon (M-series)**. Minimum
> deployment target: **macOS 26 (Tahoe)** — the app targets the latest macOS.
> (The `TCPV4MACCore` engine package itself stays broadly portable.)

## Screenshots

| Live table + dashboard | Inspector |
|---|---|
| ![Overview](docs/screenshots/overview.png) | ![Inspector](docs/screenshots/inspector.png) |

*Usernames and local IP addresses are blurred for privacy — everything else is
the real, live UI.*

---

## Status

✅ **Stable.** A focused, lightweight utility. Deeper analytics (persistent history,
statistics, charts) are intentionally out of scope — those would be a separate,
heavier app.

| Component | State |
|---|---|
| `TCPV4MACCore` — data engine (models, provider, parser, diff, repository, event log, DNS, whois) | ✅ 76 unit tests green |
| SwiftUI + AppKit app (NSTableView, inspector, customizable toolbar, dashboard, filters, colors, event log, Help) | ✅ Done |
| Context menu, CSV/JSON copy & export, whois, admin mode, settings, uninstaller | ✅ Done |

## Install

Download the latest `.dmg` (or `.zip`) from the
[Releases](https://github.com/jensyleo/TCPV4MAC/releases) page, open the `.dmg`, and drag
**TCPV4MAC** to **Applications**.

The app is ad-hoc signed but **not notarized**, so macOS blocks the first launch. Open
**System Settings → Privacy & Security** and click **Open Anyway**, or clear the quarantine flag:

```bash
xattr -dr com.apple.quarantine /Applications/TCPV4MAC.app
```

## Features

- Live list of every TCP/UDP connection with its owning process.
- Near real-time auto-refresh (configurable 500 ms – 10 s).
- Highlight **new / modified / removed** connections (green / amber / red), plus
  persistent color cues for unsigned, listening, loopback, and root processes.
- **Connection event log** (⌘⌥L): an in-memory history of connections that appeared,
  changed state, or closed — filterable, searchable, exportable to CSV.
- Single search box across process, PID, IP, port, bundle id, executable, user, state.
- Filters: TCP/UDP, IPv4/IPv6, listening, established, loopback, etc.
- Inspector panel with full process detail.
- **Remote hostnames** (opt-in reverse DNS, off by default) and a **whois** lookup for any remote
  address from the right-click menu.
- Customizable toolbar: ⌘-drag to reorder, right-click → Customize Toolbar…
- Export all connections to a CSV file; copy selected rows as CSV or JSON to
  the clipboard from the context menu.
- Built-in searchable Help window.

## Architecture

- **Language / UI:** Swift 6, SwiftUI, the Observation framework (`@Observable`),
  AppKit only where required.
- **Pattern:** MVVM + Repository, Swift Concurrency (`async/await`).
- **Data source is abstracted** behind `ConnectionProvider`; the UI never talks
  to `lsof` directly. The first backend is `LsofProvider` (parses `lsof -F`);
  future backends (nettop, libproc, sysctl, Network.framework, Endpoint
  Security) drop in without touching the UI.

The data engine lives in its own headless Swift package (`TCPV4MACCore`) that
cannot import SwiftUI or AppKit, so parsing, diffing, and the other logic are
unit-tested independently of any UI:

```
TCPV4MAC/
  TCPV4MACCore/           Swift package — no UI
    Sources/TCPV4MACCore/   Models · Providers · Parsers · DiffEngine · Repository · Support
    Sources/tcpv4mac-cli/   Headless smoke tool
    Tests/                  XCTest suite (76 tests)
  App/Sources/            SwiftUI + AppKit app
  Scripts/                package-release.sh (builds the .dmg and .zip) · uninstall.sh · make-appicon.sh
  project.yml             XcodeGen spec (source of truth for the .xcodeproj)
  TCPV4MAC.xcodeproj      Generated project (committed for convenience)
```

Design decisions worth knowing:

- **`lsof -F` (field mode), not columns.** Column output truncates the process
  name to ~9 characters and is fragile with spaces; field mode emits one
  `<key><value>` token per line with full names.
- **Stable identity in `Connection`.** A random `UUID` per fetch would make every
  connection look "new" each second and break the diff; identity is derived from
  `pid.fd.proto.local->remote`.
- **`Connection` is AppKit-free.** The process icon lives in the app layer.
- **Future backends** (`nettop`, `libproc`, `sysctl`, `Network.framework`, Endpoint
  Security) drop in behind `ConnectionProvider` without touching the UI.

### Why not sandboxed

The app **cannot use the App Sandbox**: sandboxed apps can neither spawn `lsof`
nor inspect other processes' sockets. It is therefore distributed **outside the
Mac App Store**.

## Build & test

Core (headless, no Xcode needed):

```bash
cd TCPV4MACCore
swift test             # 76 tests: parser · diff · repository · refresh engine · CSV · DNS · whois · event log
swift run tcpv4mac-cli  # dump live connections from the terminal
```

App (SwiftUI):

```bash
# (Re)generate the Xcode project from project.yml — only needed if you edited it:
xcodegen generate      # brew install xcodegen

xcodebuild -project TCPV4MAC.xcodeproj -scheme TCPV4MAC -configuration Debug build
# or just open TCPV4MAC.xcodeproj in Xcode and Run.
```

Release packages (`dist/TCPV4MAC-v<version>.dmg` and `.zip`, built and verified):

```bash
Scripts/package-release.sh
```

## Uninstall

TCPV4MAC is not sandboxed, so it can fully clean up after itself. Use the in-app
**⋯ → Uninstall TCPV4MAC…** — it removes preferences, saved state, caches and its
Privacy & Security (TCC) permissions, then moves the app to the Trash. If the app
is already gone, run [`Scripts/uninstall.sh`](Scripts/uninstall.sh). No login
items or launch agents are created, so nothing else is left behind.

## Roadmap

- **Done:** live list, auto-refresh, search, filters, inspector, process icons, CSV/JSON
  export, context menu (including kill process), customizable toolbar, event log,
  reverse DNS, whois.
- **Next:** persistent history, statistics, charts, alerts.
- **Later:** GeoIP, ASN, threat intelligence (VirusTotal / AbuseIPDB / Shodan).
- **Later:** Endpoint Security integration and a bandwidth monitor. Closing a single
  connection is not planned for now: macOS offers no direct way to do it.

## Credits & inspiration

**TCPV4MAC** is inspired by
**[Sysinternals TCPView](https://learn.microsoft.com/sysinternals/downloads/tcpview)**
by Microsoft. This project shares no code with it and is an independent,
original implementation for macOS. "TCPView" and "Sysinternals" are trademarks
of Microsoft Corporation; the distinct name **TCPV4MAC** is used to avoid
confusion, and the reference is only to describe the inspiration.

## License

[GNU GPL v3.0](LICENSE) © 2026 Jensy Leonardo Martínez Cruz.

TCPV4MAC is free software: you can redistribute it and/or modify it under the
terms of the **GNU General Public License, version 3**. It is distributed in the
hope that it will be useful, but **WITHOUT ANY WARRANTY**. See the [LICENSE](LICENSE)
file for the full terms.
