# Device Linking Offline Revision Plan

**Status**: Research Complete - Implementation Pending
**Date**: 2026-02-25
**Context**: Revision of current WiFi LAN-based device linking to support true offline, nearby device connectivity

---

## Executive Summary

Current MVP device linking requires both devices on same WiFi network, creating dependency on network infrastructure and firewall configuration. This document proposes revision to **platform-native nearby device APIs** with **Bluetooth fallback** for true offline, edge-first architecture.

**Recommended Approach**: Hybrid multi-tier system prioritizing platform-native APIs (Google Cross-device SDK, Apple Continuity) with Bluetooth LE universal fallback.

---

## Current State Analysis

### MVP Implementation (WiFi WebSocket)

**Architecture**:
- Desktop runs WebSocket server on port 8765
- QR code contains: `zelara://pair?ip=192.168.1.100&port=8765&token=abc123`
- Mobile scans QR, extracts IP/port, connects via WebSocket
- Image data transferred over WiFi LAN

**Limitations**:
1. ❌ **Network Dependency**: Requires both devices on same WiFi network
2. ❌ **Firewall Issues**: Desktop port 8765 must be allowed through Windows Firewall
3. ❌ **Not Truly Offline**: No WiFi = no device pairing possible
4. ❌ **Network Isolation**: Won't work on enterprise/guest networks with device isolation
5. ❌ **Setup Complexity**: User must configure firewall, ensure same network
6. ❌ **Mobile Data**: Mobile on cellular data can't connect to Desktop

**What Works**:
- ✅ Fast data transfer (WiFi speeds: 100+ Mbps)
- ✅ Familiar WebSocket protocol
- ✅ Works when both devices on same network
- ✅ No Bluetooth permissions needed

### Why Revision is Needed

**Edge-First Principle Violation**: Current approach requires network infrastructure (WiFi router), contradicting "works completely offline" goal.

**User Story that Fails**:
1. User at park (no WiFi network)
2. Takes recycling photo on Mobile
3. Cannot connect to Desktop for validation
4. Task fails, points not awarded

**Desired User Story**:
1. User at park (offline)
2. Takes recycling photo on Mobile
3. Mobile auto-discovers nearby Desktop via Bluetooth
4. Image transferred over Bluetooth, validated, points awarded
5. **Works completely offline** ✅

---

## Research: Offline Device Pairing Technologies

### 1. Google Cross-device SDK ⭐ (Recommended Primary for Android)

**Official Documentation**: https://developer.android.com/guide/topics/connectivity/cross-device-sdk

**Overview**:
Google's official SDK for building multi-device experiences. Abstracts Bluetooth, WiFi, and Ultra-wideband (UWB) connectivity into simple APIs.

**Key Features**:
- **Device Discovery**: Find nearby devices without manual pairing
- **Secure Connections**: Encrypted device-to-device communication
- **Multi-device Sessions**: Coordinate tasks across multiple devices
- **No Permission Handling**: SDK abstracts BLUETOOTH_CONNECT, ACCESS_FINE_LOCATION permissions
- **Technology Agnostic**: Automatically uses best available wireless tech

**Platform Support**:
- ✅ **Android**: Mobile + Tablet (Developer Preview, 2025)
- 🔄 **ChromeOS**: Planned (2026)
- 🔄 **Windows**: Planned (2026)
- 🔄 **iOS**: Planned (future)

**Technical Details**:
```kotlin
// Device Discovery API (pseudo-code from Android docs)
val deviceFilter = DeviceFilter.Builder()
    .addCapability("zelara_image_validation")
    .build()

val discoveryClient = CrossDevice.getDiscoveryClient(context)
discoveryClient.findNearbyDevices(deviceFilter) { devices ->
    // devices: List of nearby Zelara-capable devices
}

// Secure Connection
val connection = CrossDevice.getSessionClient(context)
    .connectToDevice(deviceId)
    .await()

// Send task
connection.send(imageValidationRequest)
```

**Pros**:
- ✅ Official Google solution (long-term support expected)
- ✅ Works completely offline (Bluetooth/UWB fallback)
- ✅ Automatic device discovery (no QR code needed!)
- ✅ Platform handles encryption, pairing, permissions
- ✅ Designed for task offloading use cases

**Cons**:
- ❌ Android-only currently (desktop support pending 2026)
- ❌ Requires native module bridge for React Native
- ❌ Beta program access only (may have breaking changes)
- ❌ No iOS support timeline announced

**Recommendation**: **Monitor for desktop support in 2026**. Once Windows SDK available, integrate as primary pairing method for Android ↔ Windows.

---

### 2. Quick Share / Nearby Share (Google + Windows)

**Official Documentation**:
- Android: https://support.google.com/android/answer/13801258
- Windows: https://blog.google/products-and-platforms/platforms/android/nearby-share-windows-android/

**Overview**:
Google's AirDrop-like file sharing for Android. Officially supports Windows PCs (2025+).

**Key Features**:
- **Technology**: Bluetooth + WiFi (local), no internet required
- **Range**: 5 meters (16 feet)
- **Security**: Encrypted device-to-device, no cloud routing
- **Platform**: Android ↔ Windows official, expanding 2026
- **Cross-Platform**: Can send to iOS/Mac via AirDrop protocol

**Technical Limitations**:
- **Read-only API**: Designed for file sharing, not bi-directional communication
- **No Task Protocol**: Can't implement custom request/response pattern
- **User Initiated**: Requires user to accept each transfer

**Potential Use Case**:
- User shares photo from Mobile → Desktop receives → Desktop processes → Desktop initiates reverse share of result
- **UX Issue**: Two-step manual process, not seamless task offloading

**Recommendation**: **Not suitable for primary implementation**. Requires user interaction for each transfer. Better as optional "manual fallback" for sending photos to Desktop.

---

### 3. Bluetooth Classic & Bluetooth Low Energy (BLE) ⭐ (Universal Fallback)

**Cross-Platform Libraries**:
- **React Native**: `react-native-ble-manager` (iOS + Android)
- **Desktop (Rust)**: `btleplug`, `bluest`, `simplersble`

**Overview**:
Direct Bluetooth device-to-device communication. Most universally supported wireless technology.

**Technical Specifications**:

**Bluetooth Classic** (RFCOMM):
- Speed: ~2 Mbps theoretical, 1 Mbps real-world
- Range: 10-100 meters (Class 2 devices most common: 10m)
- Use case: Larger file transfers, continuous connections

**Bluetooth Low Energy** (BLE):
- Speed: 125 Kbps - 2 Mbps (BLE 5.0)
- Range: Up to 200 meters (BLE 5.0 Long Range)
- Use case: Periodic small data, low power

**Recommended Approach for Zelara**: **Bluetooth Classic** (better for image transfers)

**Implementation Architecture**:

**Desktop (Rust + Tauri)**:
```rust
use btleplug::api::{Central, Manager as _, Peripheral, ScanFilter};
use btleplug::platform::{Adapter, Manager};

// Advertise Zelara service
const ZELARA_SERVICE_UUID: &str = "00001234-0000-1000-8000-00805f9b34fb";

async fn start_bluetooth_server() -> Result<()> {
    let manager = Manager::new().await?;
    let adapters = manager.adapters().await?;
    let central = adapters.into_iter().nth(0).unwrap();

    // Start advertising Zelara service
    central.start_advertising(ZELARA_SERVICE_UUID).await?;

    // Accept connections
    loop {
        let device = central.wait_for_connection().await?;
        handle_device_connection(device).await?;
    }
}

async fn handle_device_connection(device: Peripheral) -> Result<()> {
    // Receive task request
    let request: TaskRequest = device.read().await?;

    // Process (CV validation, etc.)
    let result = validate_image(&request.image_data).await?;

    // Send response
    device.write(result).await?;
}
```

**Mobile (React Native)**:
```typescript
import BleManager from 'react-native-ble-manager';

const ZELARA_SERVICE_UUID = '00001234-0000-1000-8000-00805f9b34fb';

// Scan for nearby Desktop
async function discoverDesktop(): Promise<string> {
  await BleManager.scan([ZELARA_SERVICE_UUID], 5);
  const peripherals = await BleManager.getDiscoveredPeripherals();

  // Find device advertising Zelara service
  const desktop = peripherals.find(p =>
    p.advertising.serviceUUIDs?.includes(ZELARA_SERVICE_UUID)
  );

  return desktop?.id;
}

// Connect and send task
async function sendImageValidation(deviceId: string, imageData: string) {
  await BleManager.connect(deviceId);

  const request = {
    taskId: generateTaskId(),
    taskType: 'image_validation',
    payload: { imageData },
  };

  await BleManager.write(
    deviceId,
    ZELARA_SERVICE_UUID,
    ZELARA_CHARACTERISTIC_UUID,
    JSON.stringify(request)
  );

  // Read response
  const response = await BleManager.read(
    deviceId,
    ZELARA_SERVICE_UUID,
    ZELARA_RESPONSE_UUID
  );

  return JSON.parse(response);
}
```

**QR Code Strategy with Bluetooth**:
- QR contains: `zelara://pair?bt_addr=XX:XX:XX:XX:XX:XX&token=abc123`
- Mobile extracts Bluetooth MAC address
- Direct connection to specific device (skips scan)
- Token for security verification

**Pros**:
- ✅ **Universal Support**: Works on all platforms (Windows, Mac, Linux, iOS, Android)
- ✅ **True Offline**: No WiFi/internet needed
- ✅ **No Firewall Issues**: Bluetooth doesn't require port forwarding
- ✅ **Mature Libraries**: `btleplug` and `react-native-ble-manager` production-ready
- ✅ **Direct Device-to-Device**: No intermediary infrastructure

**Cons**:
- ❌ **Slower Speed**: 1-2 Mbps vs WiFi 100+ Mbps
- ❌ **Transfer Time**: 1-5MB image = 4-20 seconds transfer
- ❌ **Manual Permissions**: User must grant Bluetooth permissions
- ❌ **Pairing UX**: May require OS-level Bluetooth pairing prompt

**Image Transfer Time Calculation**:
- Average recycling photo: 2 MB
- Bluetooth Classic real-world: 1 Mbps = 125 KB/s
- Transfer time: 2048 KB ÷ 125 KB/s = **~16 seconds**
- Compression (50%): **~8 seconds**

**Recommendation**: **Implement as universal fallback**. Acceptable transfer times for MVP. Works everywhere, no dependencies.

---

### 4. Microsoft Phone Link / Continuity SDK

**Official Documentation**: https://learn.microsoft.com/en-us/windows/cross-device/phonelink/

**Overview**:
Microsoft's official Windows ↔ Android device linking API. Enables task continuity, notifications, calls, messages.

**Key Features**:
- **Task Continuity API**: Share recent tasks (URLs, documents, etc.) to Windows
- **Programmatic Access**: Kotlin SDK for Android apps
- **Platform**: Windows 10/11 ↔ Android (official)
- **Integration**: Appears in Windows Taskbar for task resumption

**Technical Limitation**:
- **Task Resumption Model**: Designed for "continue task on another device"
- **Not Data Offloading**: Can't send arbitrary data for processing
- **Cloud Routed**: May process data through Microsoft services
- **One-Way Communication**: Android → Windows task sharing, not bi-directional

**Example Use Case (Not Ideal for Zelara)**:
```kotlin
// Android: Share website to Windows
val taskContinuity = PhoneLink.getTaskContinuityApi(context)
taskContinuity.shareTask(
    url = "https://example.com/recycling-result",
    title = "Recycling Validation Complete"
)
// Windows: User clicks taskbar icon, opens URL in browser
```

**Recommendation**: **Not suitable for primary implementation**. Designed for task continuity, not image processing offload. Consider as optional integration for showing task results on Windows.

---

### 5. Apple Continuity / Handoff

**Official Documentation**:
- https://support.apple.com/en-us/108046
- https://developer.apple.com/documentation/foundation/nsuseractivity

**Overview**:
Apple's ecosystem-wide device continuity. Seamless task handoff between iOS, iPad, Mac, Apple Watch.

**Key Features**:
- **Handoff API**: `NSUserActivity` for task resumption
- **Universal Clipboard**: Copy/paste across devices
- **AirDrop**: Fast file transfers
- **Platform**: iOS ↔ Mac only (requires same Apple ID)

**Technical Limitation**:
- **Apple Ecosystem Only**: Doesn't work with Windows/Android
- **Same Apple ID Required**: Two-factor auth, iCloud sync mandatory
- **Task Handoff Model**: Resume activity on another device, not data processing
- **Limited Data Payload**: NSUserActivity designed for lightweight state, not image transfers

**AirDrop for Image Transfer**:
- **Programmatic Access**: Limited (iOS share sheet only)
- **User Initiated**: Must manually select AirDrop recipient
- **Not Suitable**: Can't implement automated task offloading

**Recommendation**: **iOS ↔ Mac only enhancement (v2+)**. Use Bluetooth for iOS in MVP. Consider Continuity for seamless Mac integration in future.

---

### 6. WiFi Direct (P2P WiFi)

**Overview**:
Peer-to-peer WiFi connection without router. Devices create their own network.

**Platform Support**:
- ✅ Android: Native WiFi Direct API
- ❌ iOS: Not supported (requires router-based WiFi)
- ✅ Windows: WiFi Direct API (limited)
- ❌ Linux: Inconsistent support

**Pros**:
- ✅ Fast transfer speeds (100+ Mbps)
- ✅ Works without WiFi router
- ✅ Good range (200m)

**Cons**:
- ❌ Android-only reliable support
- ❌ Complex API, manual DHCP/IP assignment
- ❌ Can interfere with existing WiFi connection
- ❌ Not supported on iOS

**Recommendation**: **Not suitable due to iOS incompatibility**. Bluetooth provides better cross-platform support.

---

## Platform Support Matrix

| Technology | Windows Desktop | Mac Desktop | Linux Desktop | Android Mobile | iOS Mobile | Offline | Speed |
|------------|----------------|-------------|---------------|----------------|-----------|---------|-------|
| **Current (WiFi WebSocket)** | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | 100+ Mbps |
| **Google Cross-device SDK** | 🔄 2026 | ❌ | ❌ | ✅ | 🔄 Future | ✅ | Auto |
| **Quick Share** | ✅ (manual) | ❌ | ❌ | ✅ (manual) | ❌ | ✅ | Auto |
| **Bluetooth Classic/BLE** | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | 1-2 Mbps |
| **Phone Link API** | ✅ (limited) | ❌ | ❌ | ✅ (limited) | ❌ | ✅ | N/A |
| **Apple Continuity** | ❌ | ✅ | ❌ | ❌ | ✅ | ✅ | Auto |
| **WiFi Direct** | ⚠️ Limited | ❌ | ⚠️ Limited | ✅ | ❌ | ✅ | 100+ Mbps |

**Legend**:
- ✅ Full support
- ⚠️ Partial/inconsistent support
- ❌ Not supported
- 🔄 Planned/coming soon

---

## Recommended Architecture: Hybrid Multi-Tier System

### Design Philosophy

**Prioritize native platform APIs when available, fallback to universal Bluetooth**

### Tier System

#### **Tier 1: Platform-Native Nearby APIs** (Best UX, when available)

**Android ↔ Windows**:
- **Primary**: Google Cross-device SDK (when desktop support ships 2026)
- **Benefit**: Auto-discovery, no QR code, seamless UX
- **Fallback**: Bluetooth (until Cross-device SDK desktop support)

**iOS ↔ Mac**:
- **Primary**: Apple Continuity/Handoff + AirDrop hybrid
- **Benefit**: Ecosystem integration, no setup
- **Limitation**: Same Apple ID required

**Detection Logic**:
```typescript
async function detectBestPairingMethod(platform: Platform): Promise<PairingMethod> {
  if (platform === 'android' && isGoogleCrossDeviceSDKAvailable()) {
    return PairingMethod.GOOGLE_CROSS_DEVICE;
  }

  if (platform === 'ios' && isMacDesktop() && isSameAppleID()) {
    return PairingMethod.APPLE_CONTINUITY;
  }

  // Universal fallback
  return PairingMethod.BLUETOOTH_BLE;
}
```

#### **Tier 2: Bluetooth LE Universal Fallback** (Works everywhere)

**When to use**:
- Cross-ecosystem pairing (Android ↔ Mac, iOS ↔ Windows)
- Platform-native API unavailable
- User preference for manual pairing
- Offline environments without any infrastructure

**Implementation**:
- Desktop: `btleplug` Rust crate (all platforms)
- Mobile: `react-native-ble-manager` (iOS + Android)
- QR code: `zelara://pair?bt_addr=XX:XX:XX:XX:XX:XX&token=abc123`

#### **Tier 3: WiFi LAN (Current MVP - Fastest, when available)**

**When to use**:
- Both devices on same WiFi network
- Fastest transfer speeds needed
- Bluetooth unavailable/disabled

**Keep as option**: Don't remove current implementation, de-prioritize to fallback

### Auto-Selection Algorithm

```typescript
async function selectPairingMethod(): Promise<PairingMethod> {
  const methods: PairingMethod[] = [];

  // Check for platform-native APIs
  if (await isGoogleCrossDeviceSDKAvailable()) {
    methods.push({
      type: 'google_cross_device',
      priority: 1,
      speed: 'auto',
      offline: true,
    });
  }

  if (await isAppleContinuityAvailable()) {
    methods.push({
      type: 'apple_continuity',
      priority: 1,
      speed: 'auto',
      offline: true,
    });
  }

  // Check WiFi LAN availability
  if (await isSameNetwork()) {
    methods.push({
      type: 'wifi_websocket',
      priority: 2,
      speed: 'fast',
      offline: false,
    });
  }

  // Bluetooth always available (fallback)
  if (await isBluetoothAvailable()) {
    methods.push({
      type: 'bluetooth_ble',
      priority: 3,
      speed: 'medium',
      offline: true,
    });
  }

  // Sort by priority (lowest number = highest priority)
  methods.sort((a, b) => a.priority - b.priority);

  return methods[0];
}
```

---

## Implementation Roadmap

### **Phase 1: Documentation & Architecture Decision** ✅ (Current)

**Goal**: Document research, propose architecture, get approval

**Deliverables**:
- ✅ This document (Device-Linking-Offline-Revision.md)
- ✅ Technology comparison matrix
- ✅ Recommended hybrid architecture
- ✅ Implementation phases

**Duration**: Complete

---

### **Phase 2: Proof of Concept - Bluetooth Classic (Desktop ↔ Android)**

**Goal**: Prove offline device pairing works with Bluetooth

**Rationale**: Most accessible cross-platform solution. Proves concept before committing to complex native API integrations.

**Tasks**:

**Desktop (Tauri/Rust)**:
1. Add `btleplug = "0.11"` to Cargo.toml
2. Implement Bluetooth server:
   - Advertise Zelara service UUID
   - Accept connections from Mobile
   - Receive image validation requests
   - Send back results
3. Update `generate_qr_code()` to include Bluetooth address:
   ```rust
   let qr_data = format!(
     "zelara://pair?bt_addr={}&token={}",
     bluetooth_mac_address,
     token
   );
   ```

**Mobile (React Native)**:
1. Install: `npm install react-native-ble-manager`
2. Update `DeviceLinkingService`:
   - Scan for Zelara Bluetooth service UUID
   - Connect to Desktop via Bluetooth address from QR
   - Send image validation over Bluetooth
   - Receive result
3. Update `DevicePairingScreen`:
   - Parse `bt_addr` from QR code
   - Connect via Bluetooth instead of WebSocket

**Testing**:
- Disconnect WiFi on both devices
- Generate QR code on Desktop
- Scan QR on Mobile
- Send recycling photo
- Verify Desktop receives, validates, sends result back
- Confirm points awarded on Mobile
- **Success criteria**: Works completely offline ✅

**Deliverables**:
- Working Bluetooth device pairing (offline)
- Updated QR code format with Bluetooth address
- Documentation of transfer speeds and UX

**Duration**: 2-3 weeks

**Risks**:
- Bluetooth permissions UX on mobile
- Transfer speeds may be slower than expected
- Pairing flow complexity

**Mitigation**:
- Image compression to reduce transfer size
- Clear user messaging about offline capability
- Fallback to WiFi if both methods available

---

### **Phase 3: Hybrid Fallback Logic (WiFi + Bluetooth)**

**Goal**: Support both WiFi (fast) and Bluetooth (offline) with auto-selection

**Tasks**:
1. Implement method detection:
   - Check if both devices on same network → WiFi
   - Otherwise → Bluetooth
2. Update QR code to include both:
   ```
   zelara://pair?ip=192.168.1.100&port=8765&bt_addr=XX:XX:XX:XX:XX:XX&token=abc123
   ```
3. Mobile auto-selects best method:
   - Try WiFi first (faster if available)
   - Fall back to Bluetooth if WiFi fails
4. Desktop supports both simultaneously:
   - WebSocket server on port 8765
   - Bluetooth server advertising service

**Deliverables**:
- Intelligent method selection
- Dual QR code format
- Fallback logic

**Duration**: 1 week

---

### **Phase 4: Google Cross-device SDK Integration (When Available)**

**When**: Monitor https://developer.android.com/guide/topics/connectivity/cross-device-sdk for desktop platform support announcement (expected 2026)

**Goal**: Replace Bluetooth with native Google API for Android ↔ Windows

**Tasks**:
1. **React Native Native Module Bridge**:
   ```
   apps/mobile/android/app/src/main/java/com/zelara/CrossDeviceModule.java
   ```
   - Wrap Google Cross-device SDK in React Native module
   - Expose device discovery, connection, messaging APIs

2. **Desktop Integration** (if/when Windows SDK ships):
   - Integrate Google Cross-device SDK for Windows
   - Replace Bluetooth server with SDK connection handler

3. **Auto-Discovery UX**:
   - Remove QR code requirement for Android ↔ Windows
   - Show list of nearby Zelara Desktops
   - One-tap pairing

**Deliverables**:
- Native module bridge for React Native
- Seamless auto-discovery pairing
- Migration guide from Bluetooth to Cross-device SDK

**Duration**: 3-4 weeks (when SDK available)

**Dependencies**: Google ships Windows/desktop Cross-device SDK

---

### **Phase 5: iOS Support via Bluetooth**

**Goal**: Ensure iOS mobile works with all Desktop platforms

**Tasks**:
1. Verify `react-native-ble-manager` iOS implementation
2. Test iOS ↔ Windows Bluetooth pairing
3. Test iOS ↔ Mac Bluetooth pairing
4. Test iOS ↔ Linux Bluetooth pairing

**Deliverables**:
- iOS compatibility confirmation
- Platform-specific documentation

**Duration**: 1 week

---

### **Phase 6: Apple Continuity Enhancement (iOS ↔ Mac)**

**Goal**: Native ecosystem integration for Apple users

**When**: Post-MVP enhancement (v2+)

**Tasks**:
1. Implement NSUserActivity for task handoff
2. Integrate AirDrop for image transfers
3. Universal Clipboard for pairing tokens
4. Seamless Mac ↔ iOS experience (no QR code)

**Deliverables**:
- Native Apple ecosystem experience
- Auto-detection of paired Mac

**Duration**: 2-3 weeks

**Dependencies**: Tauri iOS support maturity

---

## Technical Specifications

### Bluetooth Service UUID

**Primary Service**: `00001234-0000-1000-8000-00805f9b34fb` (Zelara)

**Characteristics**:
- **Task Request** (Write): `00001235-0000-1000-8000-00805f9b34fb`
- **Task Response** (Read/Notify): `00001236-0000-1000-8000-00805f9b34fb`
- **Status** (Read): `00001237-0000-1000-8000-00805f9b34fb`

**Data Format**: JSON (same as current WebSocket protocol)

```json
// Task Request (Mobile → Desktop)
{
  "taskId": "task_1709123456789_abc123",
  "taskType": "image_validation",
  "payload": {
    "imageData": "base64_encoded_image_data...",
    "token": "pairing_token_abc123"
  },
  "timestamp": "2026-02-25T10:30:00Z"
}

// Task Response (Desktop → Mobile)
{
  "taskId": "task_1709123456789_abc123",
  "success": true,
  "result": {
    "success": true,
    "confidence": 0.87,
    "message": "Paper bag detected (avg color: R139 G101 B61, 67% brown match)"
  },
  "timestamp": "2026-02-25T10:30:15Z"
}
```

### QR Code Format Evolution

**Current (WiFi only)**:
```
zelara://pair?ip=192.168.1.100&port=8765&token=abc123
```

**Phase 2 (Bluetooth only)**:
```
zelara://pair?bt_addr=XX:XX:XX:XX:XX:XX&token=abc123
```

**Phase 3 (Hybrid WiFi + Bluetooth)**:
```
zelara://pair?ip=192.168.1.100&port=8765&bt_addr=XX:XX:XX:XX:XX:XX&token=abc123
```

**Phase 4 (With Google Cross-device SDK)**:
```
zelara://pair?device_id=google_cross_device_id&token=abc123
```
(Or no QR code - auto-discovery via SDK)

### Security Considerations

**Pairing Token**:
- 128-bit random UUID generated on Desktop
- Included in QR code
- Mobile sends token with first request
- Desktop validates token before processing
- Token expires after 24 hours or first use
- Prevents unauthorized device pairing

**Bluetooth Security**:
- OS-level Bluetooth pairing required
- Encrypted connection (Bluetooth Secure Simple Pairing)
- Token verification for additional layer

**Data Encryption**:
- Images transferred as base64 (encoding, not encryption)
- Bluetooth connection encrypted by OS
- Consider AES encryption for sensitive data (future)

---

## User Experience Flows

### Flow 1: First-Time Pairing (Bluetooth)

**Desktop**:
1. User opens Zelara Desktop
2. Navigates to Device Linking section
3. Clicks "Generate QR Code"
4. Desktop shows QR code with:
   - Scannable image
   - Bluetooth address: `XX:XX:XX:XX:XX:XX`
   - Status: "Waiting for mobile device..."

**Mobile**:
1. User opens Zelara mobile app
2. Navigates to Device Pairing screen
3. Clicks "Scan QR Code"
4. Points camera at Desktop QR code
5. QR scanned → "Connecting via Bluetooth..."
6. (If first time) OS prompts: "Pair with Desktop?" → User taps "Pair"
7. Connection established: "Linked to Desktop (192.168.1.100)"
8. Status indicator shows: 🔵 Connected via Bluetooth

**Recycling Task**:
1. User takes photo of paper bag
2. Taps "Validate & Earn Points"
3. Mobile shows: "Sending to Desktop for validation..."
4. Image transferred over Bluetooth (8-15 seconds for 2MB image)
5. Desktop processes, sends result back
6. Mobile shows: "Paper bag detected! +10 points"
7. Points awarded, progress updated

### Flow 2: Auto-Reconnect (Subsequent Uses)

**Mobile** (app launch):
1. App checks AsyncStorage for last paired Desktop
2. Found: `{ bt_addr: "XX:XX:XX:XX:XX:XX", token: "abc123" }`
3. Attempts Bluetooth connection automatically
4. Success: 🟢 Connected to Desktop
5. Failure: 🟡 Desktop offline (tasks will queue)

**No QR code needed** - pairing persists

### Flow 3: Hybrid WiFi + Bluetooth (Phase 3)

**Connection Logic**:
1. Mobile scans QR with both WiFi and Bluetooth info
2. Mobile checks: "Are we on same network as Desktop?"
   - **Yes**: Connect via WiFi WebSocket (faster)
   - **No**: Connect via Bluetooth (offline capable)
3. Status shows method: 🟢 Connected via WiFi or 🔵 Connected via Bluetooth
4. If WiFi disconnects mid-task → auto-switch to Bluetooth
5. If Bluetooth too slow → prompt to connect to WiFi

### Flow 4: Auto-Discovery (Phase 4 - Google Cross-device SDK)

**Mobile**:
1. User opens Device Pairing screen
2. App shows: "Looking for nearby Desktops..."
3. List appears:
   - 💻 Work Desktop (Living Room)
   - 💻 Gaming PC (Bedroom)
4. User taps "Work Desktop"
5. Desktop shows pairing request: "Allow Zelara mobile to connect?"
6. User taps "Allow"
7. Paired! No QR code needed.

---

## Testing Strategy

### Offline Scenarios

**Test 1: Complete Offline (No WiFi, No Internet)**
- Disconnect WiFi on both devices
- Disable mobile data on phone
- Pair via Bluetooth QR code
- Send recycling photo
- Verify validation completes
- **Expected**: Works seamlessly ✅

**Test 2: Airplane Mode**
- Enable Airplane Mode on mobile
- Enable Bluetooth (allowed in Airplane Mode)
- Pair with Desktop
- Complete recycling task
- **Expected**: Works (Bluetooth bypasses Airplane Mode restrictions) ✅

**Test 3: Different WiFi Networks**
- Desktop on WiFi Network A
- Mobile on WiFi Network B (or mobile data)
- Attempt WiFi pairing → fails
- Fall back to Bluetooth automatically
- **Expected**: Bluetooth fallback works ✅

### Cross-Platform Testing Matrix

| Desktop | Mobile | Method | Status |
|---------|--------|--------|--------|
| Windows | Android | Bluetooth | ✅ Phase 2 |
| Windows | Android | WiFi | ✅ Current MVP |
| Windows | Android | Google SDK | 🔄 Phase 4 |
| Windows | iOS | Bluetooth | ✅ Phase 5 |
| Windows | iOS | WiFi | ✅ Current MVP |
| Mac | Android | Bluetooth | ✅ Phase 2 |
| Mac | iOS | Bluetooth | ✅ Phase 5 |
| Mac | iOS | Continuity | 🔄 Phase 6 |
| Linux | Android | Bluetooth | ✅ Phase 2 |
| Linux | iOS | Bluetooth | ✅ Phase 5 |

### Performance Benchmarks

**Metrics to Track**:
1. **Pairing Time**: QR scan → connected
2. **Image Transfer Time**: 1MB, 2MB, 5MB images
3. **Validation Time**: End-to-end (transfer + process + return)
4. **Battery Impact**: Bluetooth connection drain on mobile
5. **Connection Stability**: Drops per hour, reconnection time

**Acceptance Criteria**:
- Pairing time: < 10 seconds
- 2MB image transfer (Bluetooth): < 20 seconds
- End-to-end validation: < 30 seconds
- Battery drain: < 5% per hour while connected
- Connection drops: < 1 per hour

---

## Open Questions & Future Research

### 1. Image Compression Strategy
**Question**: How to optimize image transfer over Bluetooth?

**Options**:
- **A**: Compress before transfer (JPEG quality 70-80, ~50% reduction)
- **B**: Resize to max width 1024px before transfer
- **C**: Use WebP format (better compression)
- **D**: Adaptive quality based on connection speed

**Recommendation**: **A + B hybrid** - Resize to 1024px max, JPEG quality 75

### 2. Bluetooth Pairing UX
**Question**: How to minimize OS-level pairing prompts?

**Research Needed**:
- Can we use BLE advertising without pairing?
- Does Bluetooth Classic require OS pairing dialog?
- Can we pre-pair devices via QR code exchange?

### 3. Google Cross-device SDK Timeline
**Question**: When will Windows/desktop support ship?

**Action**: Monitor https://developer.android.com/guide/topics/connectivity/cross-device-sdk

**Contingency**: If delayed past Q2 2026, ship with Bluetooth as primary

### 4. Battery Optimization
**Question**: Should we disconnect Bluetooth when idle?

**Options**:
- Keep connected (always ready, drains battery)
- Disconnect after 10 min idle, reconnect on next task
- Use BLE (lower power) for keepalive pings

**Recommendation**: Research BLE keepalive approach

### 5. Multiple Desktop Support
**Question**: Can mobile link to multiple Desktops?

**Use Case**: Work laptop + home desktop

**Architecture Impact**:
- Store list of paired Desktops
- Allow user to select which Desktop to send tasks to
- Round-robin load balancing?

**Recommendation**: Support in Phase 3+

### 6. Fallback to Cloud Processing
**Question**: If no Desktop available, offer cloud processing?

**Pros**: Always works, no device linking needed

**Cons**: Defeats edge-first principle, requires backend, costs money

**Recommendation**: **No cloud fallback**. Queue tasks locally (see Device-Linking.md offline queue architecture).

---

## Dependencies & Prerequisites

### Desktop (Tauri/Rust)

**Current**:
- Tauri 2.x
- Rust toolchain
- WebSocket server (tokio-tungstenite)

**New (Phase 2)**:
- `btleplug = "0.11"` (Bluetooth LE library)
- Bluetooth hardware on Desktop PC

**New (Phase 4)**:
- Google Cross-device SDK for Windows (when available)

### Mobile (React Native)

**Current**:
- React Native 0.76.6
- AsyncStorage
- VisionCamera (QR scanning)

**New (Phase 2)**:
- `react-native-ble-manager` (Bluetooth library)
- Android Bluetooth permissions
- iOS Bluetooth permissions

**New (Phase 4)**:
- Google Cross-device SDK Android module
- Native module bridge development

---

## Migration Strategy (Current Users)

### From WiFi to Bluetooth

**Backward Compatibility**:
- Keep WiFi WebSocket support (Tier 3)
- Existing QR codes continue to work
- Auto-detect method from QR format

**User Communication**:
- "New: Offline device pairing via Bluetooth!"
- "Your existing WiFi pairing still works"
- "Bluetooth is slower but works anywhere"

**Opt-In**:
- Desktop shows: "Generate QR Code (WiFi + Bluetooth)" vs "WiFi Only"
- User chooses based on use case

### From Bluetooth to Google SDK (Future)

**Auto-Upgrade**:
- When Google SDK available, show prompt:
  - "Upgrade to seamless auto-discovery?"
  - "No more QR codes needed!"
- User taps "Upgrade" → re-pair via SDK
- Old Bluetooth pairing removed

---

## Success Metrics

### Phase 2 Success Criteria (Bluetooth POC)
- [ ] Desktop advertises Bluetooth service successfully
- [ ] Mobile discovers Desktop via Bluetooth scan
- [ ] QR code pairing completes in < 10 seconds
- [ ] Image transfer completes (2MB in < 20 seconds)
- [ ] Validation works end-to-end offline
- [ ] Zero WiFi/internet dependency confirmed

### Phase 3 Success Criteria (Hybrid)
- [ ] Auto-selects fastest available method
- [ ] Seamless fallback when WiFi unavailable
- [ ] User sees connection method indicator
- [ ] Dual QR code format works

### Phase 4 Success Criteria (Google SDK)
- [ ] Auto-discovery works (no QR code)
- [ ] Pairing completes in < 5 seconds
- [ ] Native Android notifications for pairing
- [ ] Desktop shows nearby mobile devices

---

## Documentation Updates Needed

### For Developers

**New Docs**:
- `wikis/Bluetooth-Integration-Guide.md`
- `wikis/Google-Cross-Device-SDK-Integration.md`
- `apps/desktop/docs/Bluetooth-Setup.md`
- `apps/mobile/docs/Bluetooth-Permissions.md`

**Updated Docs**:
- `wikis/Device-Linking.md` (add Bluetooth section)
- `wikis/Architecture.md` (update device linking decision)
- `README.md` (mention offline capability)

### For Users

**New Content**:
- "How to pair devices offline"
- "Troubleshooting Bluetooth pairing"
- "WiFi vs Bluetooth: When to use which"

**FAQ Additions**:
- Q: Can I use Zelara without WiFi? **A: Yes! Pair via Bluetooth**
- Q: Why is image validation slow? **A: Bluetooth transfers are slower than WiFi, but work offline**
- Q: Do I need to scan QR code every time? **A: No, pairing persists across sessions**

---

## Next Steps

### Immediate Actions

1. **Review & Approve This Document**
   - Team review of proposed architecture
   - Decide on Phase 2 timeline (Bluetooth POC)

2. **Update Architecture.md Decision Log**
   - Add decision: "Device linking revised to support offline Bluetooth pairing"
   - Link to this document for full details

3. **Create Phase 2 Implementation Tickets**
   - Desktop: Bluetooth server implementation
   - Mobile: Bluetooth client integration
   - QR code format update
   - Testing strategy

4. **Research Remaining Questions**
   - Image compression benchmarks
   - Bluetooth permissions UX on Android/iOS
   - Battery impact testing

### Long-Term Monitoring

1. **Track Google Cross-device SDK**
   - Subscribe to Android developer blog
   - Monitor GitHub: https://github.com/google/cross-device-sdk
   - Set reminder to check quarterly for desktop support

2. **Bluetooth Performance Data**
   - Collect real-world transfer times from users
   - Optimize compression based on feedback

3. **User Feedback on Pairing UX**
   - QR code flow too complex?
   - Bluetooth pairing confusing?
   - Iterate based on user input

---

## Conclusion

**Current MVP** WiFi-based device linking works when both devices on same network, but fails offline and requires firewall configuration.

**Proposed Revision** implements **hybrid multi-tier pairing** prioritizing platform-native APIs (Google Cross-device SDK for Android, Apple Continuity for iOS) with **Bluetooth LE universal fallback** for true offline capability.

**Recommended Path**:
1. **Phase 2**: Implement Bluetooth POC (2-3 weeks) → proves offline works
2. **Phase 3**: Add hybrid WiFi/Bluetooth (1 week) → best of both worlds
3. **Phase 4**: Integrate Google SDK when available (2026) → seamless auto-discovery

**Core Principle Alignment**: This revision fully supports Zelara's **edge-first, offline-capable** architecture. Users can pair devices and complete tasks **anywhere**, with zero network infrastructure dependency.

**Decision Point**: Approve Phase 2 (Bluetooth POC) to begin implementation?

---

---

## Implementation Discovery & Decision (2026-02-25)

### Bluetooth Peripheral Limitation Found

**Finding**: `btleplug` Rust crate is designed for BLE Central (client/scanner) role only, NOT Peripheral (server/advertiser) role.

**Impact**: Desktop cannot act as Bluetooth server using `btleplug`. Requires platform-specific APIs:
- **Windows**: WinRT Bluetooth APIs via `windows-rs` crate (complex)
- **macOS**: IOBluetooth Framework via Objective-C interop (complex)
- **Linux**: BlueZ D-Bus API via `bluer` crate (easier, but Linux-only)

### Decision: Ship MVP with WiFi WebSocket, Defer Bluetooth to V2

**Rationale**:
1. ✅ WiFi WebSocket already working and tested
2. ✅ QR code visualization complete
3. ✅ Color-based CV validation functional
4. ✅ Bluetooth peripheral implementation requires 4-6 weeks platform-specific work
5. ✅ Google Cross-device SDK may ship Windows support in 2026 (better long-term solution)

**What This Means**:
- **MVP ships with current WiFi LAN pairing** (both devices must be on same network)
- **User must configure firewall** for port 8765 (document in setup guide)
- **Offline pairing deferred to v2** when either:
  - Bluetooth peripheral APIs properly implemented per-platform, OR
  - Google Cross-device SDK ships desktop support

**Benefits of This Decision**:
- ✅ MVP ships faster (WiFi works now)
- ✅ Avoid complex platform-specific Bluetooth code
- ✅ Wait for mature cross-device solutions (Google SDK)
- ✅ Focus on core value: finance persistence, modules, build system

### Revised Priorities

**MVP (Ship First)**:
1. ✅ WiFi WebSocket device pairing (DONE)
2. ✅ QR code visualization (DONE)
3. ✅ Color-based CV validation (DONE)
4. 🔄 Finance data persistence (Next: Priority 2)
5. 🔄 Populate module repos (Priority 3)
6. 🔄 Build system integration (Priority 4)
7. 🔄 Polish & testing (Priority 5)

**V2 (Post-MVP)**:
- Offline Bluetooth pairing (when platform APIs ready)
- Google Cross-device SDK integration (when desktop support ships)
- Task queueing for offline operation
- Multiple Desktop support

---

**Document Version**: 1.1
**Last Updated**: 2026-02-25
**Status**: Research Complete, Bluetooth Deferred to V2
**Next Review**: When Google Cross-device SDK announces desktop support
