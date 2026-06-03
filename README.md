# ClawdmonKit

Drop-in error & crash capture for iOS / iPadOS / macOS / tvOS apps — the Apple
SDK for [Clawdmon](https://github.com/redroostertech/clawdmon), AI-native
debugging ("nodemon for production errors").

Captures uncaught `NSException`s, handled Swift `Error`s, and (opt-in) fatal
signals, normalizes them into Clawdmon's canonical event schema, and ships them
to a Clawdmon ingest server. Works on **simulator and device**. Zero
dependencies.

## Install (Swift Package Manager)

```swift
.package(url: "https://github.com/redroostertech/ClawdmonKit.git", from: "1.0.0")
```

Or in an XcodeGen `project.yml`:

```yaml
packages:
  ClawdmonKit:
    url: https://github.com/redroostertech/ClawdmonKit.git
    exactVersion: 1.0.0
# …then add to your app target's dependencies:
#   - package: ClawdmonKit
#     product: ClawdmonKit
```

## Usage

```swift
import ClawdmonKit

@main
struct MyApp: App {
    init() {
        Clawdmon.start(
            dsn: "http://localhost:5305",   // simulator
            // dsn: "http://10.0.0.42:5305", // device -> your Mac's LAN IP
            release: "MyApp@1.0.0",
            commit: "abc1234"               // links crashes to exact source
        )
    }
    var body: some Scene { WindowGroup { ContentView() } }
}
```

```swift
// Handled errors + breadcrumbs
do { try risky() } catch { Clawdmon.capture(error) }
Clawdmon.addBreadcrumb("tapped Sync", category: "ui")

// Opt-in fatal-signal capture (best effort; async-signal-safe marker -> event on next launch)
Clawdmon.start(dsn: dsn, captureSignals: true)
```

## Device notes

- Point `dsn` at your Mac's LAN IP (`ipconfig getifaddr en0`); device and Mac on
  the same network.
- Add an ATS local-networking exception to `Info.plist`:
  ```xml
  <key>NSAppTransportSecurity</key>
  <dict><key>NSAllowsLocalNetworking</key><true/></dict>
  ```
- Run the ingest server reachable from the device:
  `CLAWDMON_HOST=0.0.0.0 clawdmon serve --port 5305`

## Reliability & caveats

- Crash-time events are persisted to disk and **flushed on the next launch** (a
  crashing process can't finish a network call).
- `NSException` and `capture(_:)` are the reliable, full-fidelity paths.
- Fatal-signal capture is **opt-in** and best effort (signal handlers are not
  async-signal-safe); the handler only does an async-signal-safe `write(2)` of
  the signal number and re-raises so the OS still writes its native `.ips`.
  Native frames for signal crashes come from that `.ips` (ingest with
  `clawdmon diagnose … --source ios`).
- On release/device builds, symbols are addresses, not `file:line` — server-side
  dSYM symbolication is on the roadmap.

## License

Apache-2.0.
