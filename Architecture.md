# Architecture Planning

This document tracks architectural decisions and planning progress for Zelara.

**Status**: Foundation Phase - No implementation yet

## Core Architectural Constraints

1. **Client-side application** - Not a web service. Users install the app.
2. **Edge-first execution** - Runs locally, works offline. No cloud dependency.
3. **Device linking & distributed computing** - Cross-device task offloading (Desktop > Mobile > Web priority).
4. **Cross-platform** - Web, Desktop (Windows/Mac/Linux), Mobile (iOS/Android) from shared codebase.
5. **Conditional builds** - Build system compiles custom binaries based on unlocked features.
6. **Git submodules as feature gates** - Each feature domain is a separate repo.

## Open Questions

### 1. Technology Stack

**Framework Options**:
- **Option A**: Flutter - Single codebase for all platforms, compiled binaries, good performance, built-in device sync capabilities
- **Option B**: React Native + Tauri - RN for mobile, Tauri for desktop/web, TypeScript shared logic, Rust for heavy processing
- **Option C**: Electron + React Native - Electron for desktop/web, RN for mobile, heavier but mature ecosystem

**Shared Logic Language**:
- TypeScript (works with all options, familiar, good tooling, easier AI integration)
- Rust (performance, security, works with Tauri, better for on-device CV/AI, steeper learning curve)

**On-Device AI/Computer Vision**:
- TensorFlow Lite (mobile-optimized, good for image validation)
- ONNX Runtime (cross-platform, good performance)
- Core ML (iOS native, excellent performance)
- Custom lightweight models (for recycling image validation)

**Decision needed**: Choose framework + language + on-device AI stack

---

### 2. Device Linking & Distributed Computing

**Core Concept**: Tasks processed on most capable linked device (Desktop > Mobile > Web priority).

**Questions**:
- How do devices discover each other? (Local network? Bluetooth? Cloud relay as fallback?)
- How is task offloading triggered? (Automatic detection of device capability? Manual user preference?)
- What happens if no capable device is linked? (Prompt user to link? Degrade functionality? Queue task?)
- How is state synchronized across devices? (Real-time sync? Periodic sync? Event-driven?)
- Security model for device linking? (Encryption? Device approval? Revocation?)

**Use Cases**:
- **Image validation**: Mobile captures recycling photo → offloads to Desktop for CV processing → results back to mobile
- **Financial calculations**: Mobile logs expense → Desktop runs tax prep analysis → syncs back results
- **Carbon footprint analysis**: Mobile inputs property data → Desktop runs complex calculations with local regulations → generates pathway

**Decision needed**: Define device linking protocol and task offloading mechanics

---

### 3. Conditional Build System

**Challenge**: How does the build system know which submodules to include?

**Potential Approaches**:
- **Option A**: User's unlock state stored in local file (e.g., `user-progress.json`). Build script reads it and pulls submodules.
- **Option B**: Build-time configuration file user manually edits before rebuild.
- **Option C**: Separate "updater" app that manages submodules and triggers rebuilds.
- **Option D**: App downloads feature modules dynamically (like plugins) without full rebuild.

**Questions**:
- How does user trigger a rebuild when they unlock new features?
- Is this automatic (app detects unlock → downloads update) or manual (user clicks "update app")?
- Where is the unlock state stored (local file, SQLite, platform keychain)?
- Can features be hot-swapped without app restart?

**Decision needed**: Define build system mechanics

---

### 4. Skill Tree Design

**Revised Core Mechanics**:
- **Universal Starter**: Basic recycling task (use paper bags, validate with images processed on-edge)
- Complete tasks → earn points
- Points unlock feature branches:
  - **Finance**: Personal/business finance organization → suggest donations from excess
  - **Productivity**: Focus tools, email/calendar AI → sell themed skins/accessories (profits to green causes)
  - **Homeowner**: Property-based carbon reduction (city/suburbs/farm calculations, regulations, pathways)
- Each branch unlocked adds new submodule to user's build

**Questions**:
- What's the skill tree schema? (JSON? YAML? Database?)
- How are prerequisites defined? (Linear progression? Multiple paths? Branching?)
- How are points awarded? (Manual logging? Automated tracking? AI verification via image validation?)
- Can users "re-lock" features to reduce app size?
- How granular are unlocks? (Entire modules? Sub-features within modules?)

**Image Validation for Recycling**:
- User takes photo of paper bag with recyclables
- On-device AI validates:
  - Is it a paper bag? (vs plastic)
  - Does it contain paper/cardboard items?
  - Confidence score for validation
- Points awarded based on validation success
- Processing happens on-edge (Desktop > Mobile > Web priority)

**Decision needed**: Define skill tree schema and progression mechanics

---

### 5. Repository Structure

**Proposed Initial Repos**:

**Core**:
1. `zelara-ai/core` (this repo) - Anchor, shared systems, skill tree engine, device linking
2. `zelara-ai/core.wiki` - Technical documentation

**Feature Modules**:
3. `zelara-ai/module-finance` + `.wiki` - Personal/business finance, donation suggestions
4. `zelara-ai/module-productivity` + `.wiki` - Focus, calendar/email AI, themed skins marketplace
5. `zelara-ai/module-green` + `.wiki` - Recycling (starter), carbon footprint, homeowner tools

**Platform Apps**:
6. `zelara-ai/app-desktop` + `.wiki` - Desktop app (Windows/Mac/Linux)
7. `zelara-ai/app-mobile` + `.wiki` - Mobile app (iOS/Android)
8. `zelara-ai/app-web` + `.wiki` - Web app

**Questions**:
- Should we create all repos upfront or only as needed?
- How granular should modules be? (e.g., one repo for all finance vs separate repos for budget/tax)
- Should starter features (recycling) live in `core` or `module-green`?
- Do apps share UI components repo or keep separate?

**Decision needed**: Define initial repository creation plan

---

### 6. MVP Scope

**What is the absolute minimum we need to prove the concept?**

**Potential MVP**:
- **Starter feature**: Recycling task (paper bag usage, image validation on-edge)
- **Single unlockable module**: Finance module (basic budget tracker, donation suggestion)
- **Point system**: Complete recycling tasks → earn points → unlock finance module
- **Image validation**: On-device CV for recycling verification
- **Single platform**: Desktop (most capable for edge processing) OR Mobile (most common use case)
- **Manual rebuild**: User clicks "update app" to pull new submodules after unlock

**Questions**:
- Which platform should MVP target? (Desktop = best for edge AI, Mobile = better UX for photos)
- Should MVP include device linking or defer to v2?
- Which image validation approach for MVP? (Simple rule-based? Lightweight ML model?)
- How complex should first finance module be? (Just expense logging? Or basic budget analysis?)

**Decision needed**: Define MVP scope and first platform target

---

### 7. Data Storage

**Local-first principle** - All user data lives on device.

**Storage Options**:
- **File system** - JSON files for simple data (user progress, settings, unlock state)
- **SQLite** - Structured data (transactions, task history, recycling logs)
- **IndexedDB** - Web platform storage
- **Platform-native storage** - iOS Core Data, Android Room, etc.

**Cross-Device Sync**:
- User unlock state synced across linked devices
- Task completion history synced
- Module preferences synced

**Questions**:
- Can we use same storage mechanism across platforms?
- How do we handle data migration when app updates?
- What gets synced across linked devices? (Everything? Just unlock state?)
- Conflict resolution for cross-device syncing?

**Decision needed**: Choose storage strategy per platform

---

### 8. Green Initiative Integration

**Revised Mechanics**:

**Finance Branch**:
- App organizes personal/business finances
- Calculates "excess" (disposable income after essentials)
- Suggests optional donation from excess to green initiatives
- User can accept/decline/adjust amount

**Productivity Branch**:
- Free core tools (focus timer, calendar/email AI)
- Paid themed skins/accessories (UI customization)
- All profits from sales go to green causes
- Transparency on donation amounts

**Homeowner Branch**:
- Free carbon footprint calculations
- Free pathways to reduce emissions (solar, insulation, etc.)
- Partnerships with green vendors (solar installers, etc.)
- Referral fees go to green causes

**Questions**:
- What green initiatives do we partner with? (Tree planting? Carbon offset? Renewables?)
- How do we verify donations actually happen? (Payment integration? Transparency reports?)
- Is donation required to unlock features or purely optional? (Always optional)
- How do we handle different currencies/regions?

**Decision needed**: Define green initiative mechanics and partnerships

---

### 9. Image Validation System

**Core Requirement**: On-device validation of recycling tasks (paper bag usage, correct sorting).

**Questions**:
- Which computer vision approach? (Lightweight CNN? Rule-based detection? Hybrid?)
- How to train/validate models? (Custom dataset? Transfer learning?)
- Where do models live? (Bundled with app? Downloaded on unlock? Per-platform?)
- Confidence thresholds for validation? (How strict? False positive handling?)
- Privacy considerations? (Images stay on-device? Optionally uploaded for model improvement?)
- Fallback if device can't run CV? (Manual validation? Skip validation? Link to capable device?)

**Edge Processing Priority**:
- Desktop: Full CV models, high accuracy
- Mobile: Lightweight models, acceptable accuracy
- Web: Very lightweight or rule-based, lower accuracy
- If Mobile/Web can't process → offload to linked Desktop

**Decision needed**: Define image validation approach and model distribution strategy

---

## Next Steps

**Before any implementation, we need to decide**:
1. Technology stack (framework + language + on-device AI)
2. Device linking protocol (how devices discover/communicate/offload tasks)
3. MVP scope (first platform, first features, first unlockable module)
4. Build system approach (how conditional compilation works)
5. Skill tree schema (how progression is defined and tracked)
6. Image validation approach (CV models, edge processing strategy)

Once these are decided, we can:
1. Create initial repository structure
2. Set up build/development environment
3. Implement MVP core + recycling starter + one module
4. Implement device linking for task offloading
5. Test conditional build system
6. Iterate based on learnings

---

## Decision Log

*Decisions will be recorded here as they are made.*

### [Date] - Decision Title
**Decision**: What was decided
**Rationale**: Why this was chosen
**Alternatives considered**: What else was evaluated
**Implementation impact**: What this means for the codebase
