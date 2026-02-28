# Device Linking — Production Testing & Bug Fixes

**Status**: v0.1.2-test — 4 bugs found and fixed ✅
**Date**: 2026-02-28
**Scope**: Desktop (Windows) ↔ Mobile (Android) over same WiFi / desktop hotspot

---

## Overview

During v0.1.2-test, device linking worked in dev mode but failed completely when testing the installed `.exe` + `.apk` over a real local network. This document records what was tested, the four root-cause bugs found, and the fixes applied.

---

## Test Environment

| Component | Version |
|-----------|---------|
| Desktop installer | `desktop-temp_0.1.0_x64-setup.exe` |
| Android APK | `app-release.apk` (release build, JS bundled via `assembleRelease`) |
| Desktop OS | Windows 11 Home (arm64) |
| Mobile OS | Android |
| Network | Same WiFi router + Windows Mobile Hotspot |

---

## Bugs Found

### Bug 1 — Wrong IP in QR Code (breaks hotspot scenario)

**Root cause**: `local_ip()` from the `local-ip-address` crate returns the **primary outbound interface IP only** (e.g., `192.168.1.133`). When the desktop creates a Windows Mobile Hotspot, Windows creates a virtual adapter at `192.168.137.1`. The phone connects to the hotspot subnet (`192.168.137.x`) and cannot route to `192.168.1.133` — a completely different subnet.

**File**: `apps/desktop/src-tauri/src/device_linking.rs` — `generate_qr_code()`

**Fix**: Use `if_addrs::get_if_addrs()` to enumerate **all** non-loopback IPv4 addresses and embed them comma-separated in the QR payload:
```
zelara://pair?ips=192.168.137.1,192.168.1.133&port=8765&token=xyz
```

---

### Bug 2 — Server Bound to Wrong Interface

**Root cause**: The WebSocket server bound to `{local_ip}:8765` — a specific interface. Even if the mobile knew the hotspot IP, the server wasn't listening on that interface.

**File**: `apps/desktop/src-tauri/src/device_linking.rs` — `start_pairing_server()`, line:
```rust
let addr = format!("{}:8765", ip);  // was: only one interface
```

**Fix**: Bind to `0.0.0.0:8765` so the server accepts connections on all interfaces simultaneously:
```rust
let addr = "0.0.0.0:8765".to_string();
```

---

### Bug 3 — Windows Firewall Has No Inbound Rule for Port 8765

**Root cause**: In dev mode, the first run of the Rust binary triggers Windows' "Allow access?" popup, which the developer approved. The production `.exe` installs to a different path — it never gets that popup and no firewall rule is added. Windows Firewall silently drops all inbound connections on port 8765.

**Fix (in-app)**: On first server start, check if the rule exists; if not, spawn an elevated PowerShell process (one-time UAC prompt) to add the rule:
```rust
let rule_exists = std::process::Command::new("netsh")
    .args(["advfirewall", "firewall", "show", "rule", "name=Zelara Device Linking"])
    .output()
    .map(|o| o.status.success())
    .unwrap_or(false);

if !rule_exists {
    let _ = std::process::Command::new("powershell")
        .args(["-WindowStyle", "Hidden", "-Command",
               "Start-Process netsh -ArgumentList 'advfirewall firewall add rule \
                name=\"Zelara Device Linking\" dir=in action=allow protocol=TCP \
                localport=8765' -Verb RunAs -Wait"])
        .output();
}
```

The UAC prompt appears once per machine. After the rule is created it is never shown again.

---

### Bug 4 — Android Cleartext Traffic Blocked in Release Builds

**Root cause**: Android 9+ blocks all cleartext (unencrypted) traffic by default. WebSocket `ws://` is cleartext. The debug manifest (`src/debug/AndroidManifest.xml`) already sets `android:usesCleartextTraffic="true"`, but this only applies to debug builds. Release builds use the main manifest (`src/main/AndroidManifest.xml`) exclusively, which had no cleartext setting → Android blocks all `ws://` connections before they reach the network.

Symptom: `ws.onerror` fires immediately for **all** IPs (not after the 3-second timeout), and the hardcoded "Connection refused" message masks the real Android error (`Cleartext HTTP traffic to X not permitted`). This makes the failure indistinguishable from a real TCP refusal.

**Files**: `apps/mobile/android/app/src/main/AndroidManifest.xml` — missing `networkSecurityConfig`

**Fix**: Create `apps/mobile/android/app/src/main/res/xml/network_security_config.xml` with `cleartextTrafficPermitted="true"` for all hosts (local IPs are dynamic so cannot be enumerated statically), and reference it from the main manifest:
```xml
<!-- network_security_config.xml -->
<network-security-config>
    <base-config cleartextTrafficPermitted="true">
        <trust-anchors><certificates src="system"/></trust-anchors>
    </base-config>
</network-security-config>
```
```xml
<!-- AndroidManifest.xml <application> tag -->
android:networkSecurityConfig="@xml/network_security_config"
```

---

## Changes Made

### Desktop (`apps/desktop/`)

| File | Change |
|------|--------|
| `src-tauri/Cargo.toml` | Added `if-addrs = "0.13"` dependency |
| `src-tauri/src/device_linking.rs` | `get_all_local_ips()` using `if_addrs`; QR uses `ips=` param; server binds `0.0.0.0:8765`; UAC firewall rule on first run |
| `src/components/DevicePairing.tsx` | Displays all available IPs in the UI |

### Mobile (`apps/mobile/`)

| File | Change |
|------|--------|
| `src/services/DeviceLinkingService.ts` | `connect()` accepts `string \| string[]`; tries each IP with 3s timeout, stops on first success; `onerror` logs actual event for debugging |
| `src/screens/DevicePairingScreen.tsx` | Parses `ips=` param (comma-separated); falls back to legacy `ip=` param |
| `android/app/src/main/res/xml/network_security_config.xml` | **New** — allow cleartext `ws://` in release builds (Bug 4 fix) |
| `android/app/src/main/AndroidManifest.xml` | Reference `network_security_config` to fix cleartext blocking in release builds (Bug 4 fix) |

---

## Build Instructions

### Desktop (dev)
```bash
cd apps/desktop
npm run tauri:dev
```

### Desktop (production)
```bash
cd apps/desktop
npm run tauri:build
# Installer: src-tauri/target/release/bundle/nsis/desktop-temp_0.1.0_x64-setup.exe
```

### Mobile (release — JS bundled, no Metro needed)
```bash
cd apps/mobile/android
./gradlew assembleRelease
adb install -r app/build/outputs/apk/release/app-release.apk
```

### Mobile (debug — needs Metro or/and `adb reverse`)
```bash
cd apps/mobile/android
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
# Also run: adb reverse tcp:8081 tcp:8081
```

---

## Test Procedure

### Pre-conditions
- Both devices on same network (same WiFi router **or** phone connected to desktop's Windows Mobile Hotspot)
- Desktop app running, WebSocket server started

### Steps

1. **Verify firewall rule** (first run only):
   ```powershell
   netsh advfirewall firewall show rule name="Zelara Device Linking"
   ```
   Expected: rule listed with `Action: Allow`, `LocalPort: 8765`

2. **Verify server is listening on all interfaces**:
   ```powershell
   netstat -an | findstr :8765
   ```
   Expected: `TCP    0.0.0.0:8765    0.0.0.0:0    LISTENING`

3. **Generate QR code** on desktop → confirm multiple IPs shown in UI (e.g., `192.168.137.1, 192.168.1.133`)

4. **Scan QR** from mobile → mobile auto-tries each IP → connects to the reachable one

5. **Confirm connection**:

   | Location | Expected output |
   |----------|----------------|
   | Desktop terminal | `New connection from: 192.168.x.x:PORT` |
   | Desktop UI | Device appears after "Refresh Devices" |
   | Mobile | "Device Linked!" alert |

### Pass Criteria
- [x] Same WiFi (router): connects without manual firewall steps on second+ run
- [x] Desktop hotspot: phone connects via `192.168.137.1` (hotspot adapter IP)
- [x] First run: UAC prompt appears, user approves, rule added, linking works
- [x] Subsequent runs: no UAC prompt

---

## Known Limitations

| Limitation | Status |
|-----------|--------|
| Mobile data (cellular) linking | Not supported — private IP unreachable over carrier NAT. Requires relay server or NAT traversal (future) |
| Desktop "Linked Devices" count not updating | Cosmetic — WebSocket handler processes tasks correctly but doesn't update in-memory UI state. Planned for v2 |
| Token expires on desktop restart | Re-scan QR after restarting desktop. Persistent pairing planned for v2 |
| macOS/Linux firewall | `netsh` is Windows-only. Other platforms may need `ufw`/`pfctl` equivalents (not yet implemented) |

---

## Related Documentation

- [Device Linking Architecture](Device-Linking) — Protocol design, QR pairing spec
- [Device Linking Offline Revision](Device-Linking-Offline-Revision) — Enhanced offline capabilities planning
- [Desktop: Device Pairing Troubleshooting](../../apps/desktop/wikis/DEVICE-PAIRING-TROUBLESHOOTING) — End-user troubleshooting guide
