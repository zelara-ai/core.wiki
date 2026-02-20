# Zelara Core - Technical Documentation

Welcome to the technical documentation for Zelara core.

## Quick Navigation

- **[Architecture](Architecture)** - System design, architectural constraints, open questions
- **[Technology Stack](Technology-Stack)** - Framework decisions, language choices (TBD)
- **[Device Linking](Device-Linking)** - Cross-device distributed computing, task offloading
- **[Build System](Build-System)** - Conditional compilation, submodule orchestration (TBD)
- **[Skill Tree Design](Skill-Tree-Design)** - Progression mechanics, unlock logic (TBD)
- **[Repository Structure](Repository-Structure)** - How repos/submodules/wikis relate
- **[Development Workflow](Development-Workflow)** - How to work with AI coordination (TBD)

## Project Status

**Phase**: Foundation & Architecture Planning

Currently defining:
- Technology stack (framework + language + on-device AI)
- Device linking protocol
- MVP scope and first platform
- Build system mechanics
- Skill tree schema

No implementation yet. All proposals require approval before proceeding.

## Core Concept

Zelara is a **client-side, cross-platform lifestyle app** that adapts like a skill tree.

- **Not SaaS** - Installable app, not web service
- **Edge-first** - Runs locally, works offline
- **Device linking** - Offloads tasks to most capable device (Desktop > Mobile > Web)
- **Progressive unlocks** - Start with recycling, unlock finance/productivity/homeowner features
- **Conditional builds** - Only unlocked features get compiled into app
- **Green initiatives** - Donations from finance excess, profits from productivity skins, homeowner referrals

## For Contributors

This is an AI-coordinated project. See [CLAUDE.md](../CLAUDE.md) in root for AI development guidelines.

All architectural decisions documented here require human approval before implementation.
