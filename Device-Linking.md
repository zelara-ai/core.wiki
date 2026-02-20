# Device Linking & Distributed Computing

**Status**: Planning - Not yet implemented

## Core Concept

Zelara processes tasks on-edge (locally) with **device linking** for distributed computing across user's devices.

**Processing Priority**: Desktop > Mobile > Web

When a task requires more compute than current device can handle, offload to most capable linked device.

## Use Cases

### Example 1: Recycling Image Validation

1. User takes photo on **Mobile** of paper bag with recyclables
2. Mobile detects it can't run full CV model (battery/performance constraints)
3. Mobile sends image to linked **Desktop** for processing
4. Desktop runs CV validation, returns result to Mobile
5. Mobile displays validation result, awards points

### Example 2: Carbon Footprint Calculation

1. User inputs property data on **Mobile** (house type, location, energy usage)
2. Mobile detects complex calculation required (local regulations, solar viability, etc.)
3. Mobile offloads to linked **Desktop**
4. Desktop runs calculations with full datasets, generates reduction pathway
5. Desktop sends results back to Mobile
6. Mobile displays personalized carbon reduction plan

### Example 3: Tax Preparation Analysis

1. User logs expenses throughout day on **Mobile**
2. At night, Desktop (if linked) automatically processes accumulated data
3. Desktop categorizes expenses, applies tax rules, updates deductions
4. Next morning, Mobile shows updated tax prep status

## Architecture Questions

### Device Discovery
- How do devices find each other?
  - **Option A**: Local network discovery (mDNS/Bonjour)
  - **Option B**: Bluetooth LE for proximity pairing
  - **Option C**: Cloud relay as fallback (requires backend)
  - **Option D**: Manual pairing via QR code
  - **Hybrid**: Local-first (A/B), cloud relay only if needed (C)

### Task Offloading Protocol
- How does app decide to offload?
  - Device capability detection (CPU, RAM, battery level)
  - Task complexity assessment
  - User preference (always offload vs only when necessary)

- How are tasks sent?
  - Direct device-to-device (local network)
  - End-to-end encrypted messages
  - Binary protocol vs JSON

### State Synchronization
- What gets synced across devices?
  - User unlock state (which features unlocked)
  - Task completion history
  - Points/progress
  - Module preferences
  - Application data (finances, recycling logs, etc.)

- When does sync happen?
  - Real-time (as changes occur)
  - Periodic (every X minutes)
  - On-demand (user triggers)
  - Event-driven (after task completion, feature unlock, etc.)

### Security & Privacy
- How to secure device linking?
  - Asymmetric encryption (each device has key pair)
  - Device approval flow (user confirms on both devices)
  - Device revocation (unlink devices)
  - Temporary pairing vs permanent linking

- How to protect data in transit?
  - End-to-end encryption for all device communication
  - Images never leave user's devices unencrypted
  - No cloud intermediary sees plaintext data

### Fallback Handling
- What if no capable device linked?
  - **Option A**: Prompt user to link capable device
  - **Option B**: Degrade functionality (simpler algorithm, lower accuracy)
  - **Option C**: Queue task for later (process when Desktop available)
  - **Option D**: Optional cloud processing (defeats edge-first principle)

- What if linked device is offline?
  - Queue task locally
  - Wait for device to come online
  - Timeout and fallback to local processing (degraded)

## Technology Options

### Device Communication
- **WebRTC** - P2P communication, NAT traversal, works across platforms
- **gRPC** - Efficient binary protocol, cross-platform, good for task offloading
- **WebSockets** - Real-time bidirectional, requires intermediary server
- **Custom UDP/TCP** - Direct control, platform-specific implementation needed

### Service Discovery
- **mDNS/Bonjour** - Local network discovery, native iOS/macOS support
- **Bluetooth LE** - Proximity-based, low power, good for mobile
- **Manual pairing** - QR code, simplest implementation, no automatic discovery

### State Sync
- **CRDTs** - Conflict-free replicated data types, eventual consistency
- **Operational Transform** - Real-time sync, complex implementation
- **Last-write-wins** - Simple, potential data loss
- **Manual conflict resolution** - User chooses which device wins

## MVP Scope

For MVP, we need to decide:

1. **Include device linking in MVP or defer to v2?**
   - **If included**: Which use case? (Image validation most compelling)
   - **If deferred**: How does MVP handle compute-heavy tasks? (Lighter models? Desktop-only?)

2. **Simplest device linking approach?**
   - Manual pairing via QR code
   - Single task offload (image validation)
   - No automatic sync, just on-demand task processing

3. **Security minimum?**
   - Basic encryption (HTTPS/TLS)
   - Device approval flow
   - Defer complex key management to v2

## Open Questions

1. Should web version support device linking? (Or only Desktop ↔ Mobile?)
2. Can multiple Desktops be linked? (Home desktop + work laptop?)
3. Battery/network awareness for offloading decisions?
4. User visibility into task offloading? (Silent or show "Processing on Desktop..."?)
5. Offline-first: How long to queue tasks before failing?

## Decisions Needed

- [ ] Device discovery mechanism
- [ ] Task offloading protocol
- [ ] State sync strategy
- [ ] Security model
- [ ] Fallback handling approach
- [ ] MVP scope: Include device linking or defer?

---

*This document will be updated as decisions are made and architecture solidifies.*
