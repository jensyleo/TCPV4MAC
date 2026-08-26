# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in TCPV4MAC, please report it responsibly by sending details to **jensyleo@live.com** instead of using the public issue tracker. Include:

- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Suggested fix (if any)

Reports will be reviewed and addressed promptly.

## Security Fixes

### v1.2.0 (2026-08-24)

#### CWE-78: Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection')
- **File**: `App/Sources/SudoRelaunch.swift`
- **Issue**: The bundle executable path was string-interpolated directly into a bash `-c` command string executed as root. If the path contained shell metacharacters (e.g., a user's home directory with an apostrophe like `/Users/Jensy's Mac/TCPV4MAC.app`), an attacker could break out of quoting and inject arbitrary commands.
- **Fix**: The executable path is now passed as bash's positional parameter `$0` instead of being interpolated into the script string. This prevents metacharacter injection regardless of path contents.
- **Code Pattern (before)**:
  ```swift
  process.arguments = ["-S", "-k", "-p", "", "/bin/bash", "-c", 
                       "nohup '\(exec)' >/dev/null 2>&1 &"]
  ```
- **Code Pattern (after)**:
  ```swift
  process.arguments = ["-S", "-k", "-p", "", "/bin/bash", "-c",
                       "nohup \"$0\" >/dev/null 2>&1 &", exec]
  ```

#### CWE-1236: Improper Neutralization of Formula Elements in a CSV File
- **Files**: `App/Sources/ConnectionsViewModel.swift`, `App/Sources/ConnectionsTable.swift`
- **Issue**: CSV export did not neutralize formula injection. When a process or user name started with `=`, `+`, `-`, `@`, tab (`\t`), or carriage return (`\r`), Excel, Numbers, and other spreadsheet applications would interpret it as a formula and execute it.
- **Fix**: Process and user names starting with formula characters are now prefixed with a single quote (`'`), which forces the cell to be treated as text by spreadsheet applications.
- **Code Pattern**:
  ```swift
  private func csvEscape(_ s: String) -> String {
      guard !s.isEmpty else { return "" }
      let firstChar = s.first!
      if "=+-@\t\r".contains(firstChar) {
          return "'" + s.replacingOccurrences(of: "\"", with: "\"\"")
      }
      if s.contains("\"") || s.contains(",") || s.contains("\n") {
          return "\"\(s.replacingOccurrences(of: "\"", with: "\"\""))\""
      }
      return s
  }
  ```

## Security Audit Results

A complete security audit was performed on v1.2.0 covering:

- **24 source files** reviewed for logic correctness and memory safety
- **Force-unwraps** and unsafe operations scanned repo-wide
- **Process execution** and shell invocations audited for injection vulnerabilities
- **Unsafe pointer usage** checked (none found outside safe Darwin interop patterns)
- **Data race conditions** verified in actor-isolated components (`RefreshEngine`, `ConnectionRepository`)
- **CSV parsing** and `lsof` output handling reviewed for correctness

**Result**: No additional security issues found beyond the two CWEs listed above, which have been corrected in v1.2.0.

## Dependencies

TCPV4MAC has minimal external dependencies:

- **Apple Frameworks**: AppKit, SwiftUI, CoreServices (system-provided)
- **Swift Standard Library**: No third-party package dependencies

All code is built with:
- Swift 6.0 (strict concurrency checking enabled)
- 0 compiler warnings
- Type-safe, memory-safe code with no unsafe pointer usage outside system interop

## Best Practices

- Always run the latest version to receive security fixes
- Verify the SHA-256 hash of downloaded binaries against release notes when available
- Report suspicious behavior or potential vulnerabilities responsibly

## License

This project is licensed under the GNU General Public License v3.0. See LICENSE for details.
