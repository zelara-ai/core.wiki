# Zelara Core - Technical Documentation

Welcome to the technical documentation for Zelara core.

## Quick Navigation

- **[Architecture](Architecture)** - System design, architectural constraints, **✅ DECISIONS MADE**
- **[Technology Stack](Technology-Stack)** - Framework decisions, language choices **✅ DECIDED**
- **[MVP Scope](MVP-Scope)** - Features, timeline, success criteria **✅ DEFINED**
- **[Zelara Core](Zelara-Core)** - AI Hub design: UI/UX, model management, capability API ✅
- **[Zelara Finance](Zelara-Finance)** - Standalone Finance app design, scope, UI/UX ✅
- **[Device Linking](Device-Linking)** - Cross-device distributed computing, task offloading
- **[Device Linking — Production Testing](Device-Linking-Production-Testing)** - v0.1.2-test bugs found & fixed ✅
- **[Repository Structure](Repository-Structure)** - How repos/submodules/wikis relate
- **[Build System](Build-System)** - Conditional compilation, submodule orchestration (TBD)
- **[Skill Tree Design](Skill-Tree-Design)** - Progression mechanics, unlock logic (TBD)
- **[Development Workflow](Development-Workflow)** - How to work with AI coordination (TBD)

## Project Status

**Phase**: Active Implementation ✅

**All major decisions made**:
- ✅ Technology stack: React Native + Tauri + TypeScript + Rust + ONNX Runtime
- ✅ MVP scope: Mobile + Desktop, device linking, recycling validation, finance module
- ✅ Device linking: QR pairing + BLE auto-discovery, TLS, WebSocket
- ✅ Image validation: ML-based (ONNX), Desktop processes, Mobile captures
- ✅ BLE auto-discovery: WinRT advertising on Desktop, react-native-ble-plx on Mobile
- ✅ Data storage: SQLite + JSON, fully local
- ✅ Desktop redesigned as **Zelara Core** — local AI hub (2026-04-04)
- ✅ Finance designed as **standalone app** — not a locked module (2026-04-04)
- ✅ All mobile apps are **standalone RN projects** — no embed-then-extract pattern (2026-04-05)

**In progress**:
- v0.6.0: Zelara Core redesign + `@zelara/finance` package + `apps/finance-mobile/` + `apps/testing-mobile/` standalone scaffolds

## Core Concept

Zelara is a **family of edge-first, privacy-first apps** powered by a local AI hub.

- **Zelara Core** (`apps/desktop/`, `ai.zelara.desktop`) — your personal AI hub; manages AI models, connects all Zelara apps
- **Zelara Finance** (`apps/finance-mobile/`, `ai.zelara.finance`) — smart budgeting with AI receipt scanning and spend analytics
- **Zelara** (`apps/mobile/`, `ai.zelara.mobile`) — lifestyle + skill tree; recycling validation, green causes, progression
- **Zelara Testing** (`apps/testing-mobile/`, `ai.zelara.testing`) — developer diagnostic tool; validates device-to-device communication
- **Edge-first** — all AI inference runs on your own machine, never a cloud server
- **No subscriptions** — models download once to your machine, stored locally
- **Progressive unlocks** — skill tree rewards cross-app engagement; no features gated for new users
- **Green initiatives** — finance surplus → donation suggestions; recycling gamification

## For Contributors

This is an AI-coordinated project. See [CLAUDE.md](../CLAUDE.md) in root for AI development guidelines.

All architectural decisions documented here require human approval before implementation.
