# Zelara Finance — Standalone App

**Status**: Design approved (2026-04-04) — v0.6.0 development begins

Zelara Finance is a standalone mobile app for personal finance tracking. It works on its own
(manual entry + rule-based insights) and optionally connects to Zelara Core on your desktop
for AI-powered features: receipt OCR, smart categorization, LLM spend coaching.

**App Store pitch**: *"Smart budgeting that runs on your device. No subscription, no cloud,
no data sharing. AI powered by your own computer."*

---

## Why Standalone (Not a Module Inside Zelara)

**The problem with the module approach**: Finance as a locked module inside Zelara Mobile
required users to understand the skill tree, earn 50 points by doing recycling tasks, and
then unlock Finance — before they could track a single expense. For someone who just wants
to manage their money, this is a 5-step path to any value.

**The standalone fix**: Install Zelara Finance → start tracking immediately. No gate, no
setup, no explanation of skill trees required. The gamification becomes a *reward*, not a
prerequisite. Users earn 5 points per expense naturally, which feeds into the broader Zelara
ecosystem if they also have the main app.

**What stays the same**: all the AI architecture, the edge-first philosophy, the local-first
data model, the Core connection protocol, and the green donation feature. Only the entry
point changes.

**App Store advantage**: Finance apps are a real, browsable category. "Zelara Finance —
Privacy-first AI budgeting" gets found by people searching for YNAB alternatives, not people
searching for lifestyle gamification apps.

---

## App Store Info

| Field | Value |
|---|---|
| App name | Zelara Finance |
| Category | Finance |
| Android package | `ai.zelara.finance` |
| iOS bundle ID | `ai.zelara.finance` |
| Tagline | Privacy-first AI budgeting. Runs on your device. |

---

## Feature Set

### Standalone (works without Zelara Core)

- Manual expense entry: amount, merchant, category, date, notes
- Pre-defined categories + user-defined custom categories
- Rule-based auto-categorization by keyword matching (merchant name → category)
- Overview / Transactions / Analytics / Reports tab layout
- Animated charts: donut (by category), line trend (6 months), bar comparisons
- Spend coach: rule-based insights ("Coffee up 40% vs last month")
- Linear regression forecasting: projected month-end spend from last 3 months
- Biometric lock: Face ID / fingerprint on every app foreground (`expo-local-authentication`)
- Banking report import: OFX, CSV, PDF, XLSX (mobile + desktop)
- Android SMS auto-import: `READ_SMS` permission → regex-parse bank transaction SMS
- Donation suggestion: surplus (income − expenses) × 5% → green cause
- SQLite local storage — data never leaves the device

### Enhanced with Zelara Core (connected to desktop)

All standalone features, plus:

- **Receipt OCR** — PaddleOCR v5 runs on Desktop, result returned over WSS:
  - 80+ languages auto-detected per text region
  - Long receipts tiled vertically (512px overlap) — handles meter-long grocery receipts
  - Returns: merchant, total amount, date, line items
  - Turnaround: ~1–3 seconds on a modern laptop

- **AI categorization** — DistilBERT (multilingual) on Desktop:
  - Merchant name → category with ~90% accuracy
  - Replaces keyword matching entirely when Core is connected
  - Works for German, French, Spanish, Japanese merchants

- **Desktop Finance dashboard** — full-screen analytics in Zelara Core:
  - Real-time sync when phone adds an expense
  - Drag-and-drop bank file import
  - Animated Recharts line/bar charts

- **LLM spend coaching** *(optional — requires Mistral 7B downloaded in Core)*:
  - Natural language insights: "Your transport costs spiked this month — 2 Uber rides on Apr 2
    and Apr 14 account for $74. A monthly pass would save ~$30."
  - Requires ~4 GB model download in Zelara Core settings (one-time)

---

## UI/UX Design

### Entry Flow (first launch, no Core paired)

```
┌─────────────────────────────────┐
│                                 │
│       Zelara Finance            │
│                                 │
│   Track your spending.          │
│   AI-powered, no cloud.         │
│                                 │
│        [Get Started]            │
│                                 │
│   ─────────────────────────     │
│   Have Zelara Core installed    │
│   on your computer?             │
│   [Connect for AI features →]  │
│                                 │
└─────────────────────────────────┘
```

- **[Get Started]** → Overview tab, immediately usable. No skill tree explanation.
- **[Connect for AI features]** → QR pairing flow (same `DevicePairingScreen` as Zelara main app).
- If BLE detects Core nearby on subsequent launches, a connection banner appears instead.

---

### Overview Tab (Revolut-style landing)

```
┌─────────────────────────────────┐
│  April 2026    [🧠 AI] [⚙] [🔒] │
│                                 │
│  ┌─────────────────────────┐   │
│  │  Total Spent             │   │
│  │  $1,247.83       [chart] │   │
│  │  ↓ 12% vs March          │   │
│  └─────────────────────────┘   │
│                                 │
│  Budget remaining               │
│  ████████░░░░  $752 of $2,000   │
│                                 │
│  Top Categories (animated bars) │
│  🍕 Food        ████  $423      │
│  🚗 Transport   ██    $187      │
│  ⚡ Utilities   ██    $164      │
│  [see all →]                    │
│                                 │
│  💚 Donation Suggestion         │
│  $752 surplus. Donate 5%?       │
│  ($37.60)         [Yes]  [No]  │
│                                 │
│  Recent                         │
│  🛒 Walmart  Food   -$45.23 3h  │
│  ⛽ Shell    Trans  -$62.00 1d  │
│  [see all →]                    │
└─────────────────────────────────┘
```

- Budget bar animates width 0 → value on mount (Reanimated 2)
- Category bars animate procedurally on mount and on data change
- `[🧠 AI]` badge: green + "AI active" when Core connected; grey + "Connect Core" when not
- `[🔒]` triggers biometric reauth on demand
- Donation card: dismissible per session, reappears next month if surplus remains

---

### Transactions Tab

```
┌─────────────────────────────────┐
│  [🔍 Search]       [Filter ▼]   │
│                                 │
│  April 4                        │
│  🛒 Walmart           -$45.23   │
│     Food · Receipt OCR           │
│  ⛽ Shell              -$62.00  │
│     Transport · Manual           │
│                                 │
│  April 3                        │
│  ☕ Starbucks          -$6.50   │
│     Coffee · AI categorized     │
│  📱 Vodafone           -$25.00  │
│     Utilities · SMS parsed      │
└─────────────────────────────────┘
```

- Grouped by date
- Source badge: `Receipt OCR` / `AI categorized` / `SMS parsed` / `Imported` / `Manual`
- Tap row → expand inline: edit amount, category, notes; delete button
- Swipe left → delete with confirmation
- Swipe right → quick recategorize shortcut

---

### Analytics Tab

```
  [April ▼]      [< >]

  Spending by Category
  (Animated donut, each segment grows in on mount)

  🍕 Food ··········· $423   33%
  🚗 Transport ······ $187   15%
  ⚡ Utilities ······ $164   13%
  ☕ Coffee ·········  $89    7%
  🛍 Shopping ······· $310   25%

  Month-over-Month (animated line, last 6 months)
  Nov — Dec — Jan — Feb — Mar — Apr ╱

  💡 Spend Coach
  "Coffee up 40% vs March. Cut 20%
   and save $18/month."
  "At this rate: $1,620 by end of April
   (+$372 over your $1,248 budget)."

  Forecasting
  ────────────────╌╌╌╌╌╌╌╌  (solid past, dashed future)

  Top Merchants
  1. Walmart     $287
  2. Shell       $124
  3. Starbucks    $89
```

- All charts animate procedurally on mount and on data update (not static images)
- `react-native-wagmi-charts` for line/forecast; `react-native-gifted-charts` for donut
- Spend Coach: rule-based in standalone mode; LLM-powered when Core + Mistral 7B connected
- Forecasting: linear regression over last 3 months daily spend → projected month-end

---

### Reports Tab

```
  Import

  [📷 Scan Receipt]           ← OCR via Core; prompts to connect if not paired
  [📁 Import Bank File]       ← OFX / CSV / PDF / XLSX
  [📱 Read Bank SMS]          ← Android only (READ_SMS permission)

  Export

  [📤 Export This Month (CSV)]
  [📤 Generate PDF Report]

  Imported Files
  ──────────────────────────────────
  Chase_Apr2026.ofx   Apr 3    ✓ 23 transactions
  Wells_Mar2026.csv   Mar 12   ✓ 41 transactions
```

**Scan Receipt — Core connected flow:**
1. Camera opens (react-native-vision-camera)
2. Image chunked and sent to Core via WSS (same binary chunked protocol as v0.5.1)
3. Core runs PaddleOCR v5 → returns OcrResult: `{ merchant, total_cents, date, line_items }`
4. DistilBERT auto-categorizes merchant on Core → returns suggested Category
5. Add Expense form pre-filled; user reviews/edits
6. Save → 5 points awarded → progress sync to Core

**Scan Receipt — standalone (no Core):**
```
  ┌──────────────────────────────────────┐
  │ Receipt scanning needs Zelara Core   │
  │ installed on your computer.          │
  │                                      │
  │ [Connect Core]    [Enter manually]   │
  └──────────────────────────────────────┘
```

---

### Add Expense FAB

Floating action button, bottom-right, always visible.

Tap → bottom sheet slides up:
```
  ┌── Add Expense ──────────────────────┐
  │  [📷 Scan Receipt]                  │
  │  [✏️  Manual Entry]                  │
  └─────────────────────────────────────┘
```

Manual entry form:
```
  Amount:   [$ ___________]
  Merchant: [____________]   ← AI suggests category as you type (Core) or keyword match
  Category: [Food        ▼]
  Date:     [Today       ▼]
  Notes:    [____________]
  [💾 Save]
```

---

### Connection Banner

When BLE detects Core nearby but app is not yet connected (shown once per session):

```
  ┌───────────────────────────────────────┐
  │  🧠 Zelara Core detected nearby        │
  │  Connect for receipt scanning and AI  │
  │  categorization.                      │
  │  [Connect]                  [Later]   │
  └───────────────────────────────────────┘
```

If already paired: connection is automatic, no banner shown.

---

## Logic Design

### Data Model (SQLite)

```sql
CREATE TABLE expenses (
  id           TEXT PRIMARY KEY,
  amount_cents INTEGER NOT NULL,      -- stored as cents to avoid float errors
  currency     TEXT DEFAULT 'USD',
  merchant     TEXT,
  category     TEXT,
  date         TEXT NOT NULL,         -- ISO 8601 date string
  notes        TEXT,
  source       TEXT,                  -- 'manual' | 'ocr' | 'sms' | 'import_ofx'
                                      --   | 'import_csv' | 'import_pdf' | 'import_xlsx'
  created_at   TEXT NOT NULL,
  updated_at   TEXT NOT NULL
);

CREATE TABLE budgets (
  id           TEXT PRIMARY KEY,
  category     TEXT,                  -- NULL = overall budget
  amount_cents INTEGER NOT NULL,
  period       TEXT DEFAULT 'monthly',
  created_at   TEXT NOT NULL
);

CREATE TABLE finance_settings (
  key   TEXT PRIMARY KEY,
  value TEXT NOT NULL
  -- keys: 'monthly_income_cents', 'currency', 'biometric_lock', 'sms_import_enabled'
);
```

---

### Service Architecture

```
@zelara/finance (src/packages/finance/ — pure TypeScript, zero react-native imports)
├── types.ts                  Expense, Budget, FinanceSettings, OcrResult, Category,
│                             TransactionImportRow, SpendSummary, ForecastPoint
├── schema.ts                 EXPENSES_TABLE_DDL, BUDGETS_TABLE_DDL, FINANCE_SETTINGS_TABLE_DDL
├── FinanceRepository.ts      CRUD methods — accepts SqliteAdapter interface
├── CategorizationEngine.ts   rule-based keyword matching + OnnxAdapter interface
├── BudgetEngine.ts           surplus/excess calc, donation suggestion amount
├── ForecastEngine.ts         linear regression → ForecastPoint[]
├── ReportParser.ts           OFX/CSV/XLSX row parsing — pure string in, rows out
└── adapters/
    ├── SqliteAdapter.ts      interface: runQuery(sql, params), executeSql(sql, params)
    └── OnnxAdapter.ts        interface: runInference(input: Float32Array): Float32Array
                              (only used when Core is unavailable and local model is needed)

apps/finance-mobile/src/services/    (v0.7.0 standalone app; during v0.6.0: apps/mobile/src/services/)
├── FinanceService.ts         composition root: creates RN SqliteAdapter, opens DB, runs DDL,
│                             constructs FinanceRepository. On addExpense(): categorize →
│                             insert → ProgressService.awardPoints(5) → requestSync()
├── OCRService.ts             sends 'ocr_receipt' ai_task to Core OR shows "needs Core" prompt
├── CategorizationService.ts  sends 'categorize_transaction' ai_task to Core OR uses
│                             CategorizationEngine rule-based fallback
├── SMSImportService.ts       Android READ_SMS ContentResolver → regex extract → addExpense()
├── ReportImportService.ts    react-native-fs file read → ReportParser → addExpense() per row
├── BiometricService.ts       expo-local-authentication wrapper
├── ProgressService.ts        AsyncStorage pts/unlocks; syncFromDesktop() on progress_sync msg
├── DeviceLinkingService.ts   WSS client; handles ai_task_result, progress_sync, sends ai_task
├── BLEDiscoveryService.ts    BLE scan; auto-connects to Core; triggers connection banner
└── ZelaraPinnedWebSocket.ts  TLS + cert pinning (unchanged from Zelara main app)
```

---

### AI Task Flow — OCR Example

```
User taps [Scan Receipt]
  ↓
OCRService.scanReceipt()
  ├── if (DeviceLinkingService.isConnected())
  │     → captureFrame() via react-native-vision-camera
  │     → chunk image → DeviceLinkingService.sendAiTask({
  │         capability: 'ocr_receipt',
  │         payload: { image_chunks: [...], mime: 'image/jpeg' }
  │       })
  │     → Core runs PaddleOCR v5 → returns OcrResult
  │     → CategorizationService.categorize(ocrResult.merchant) [also via Core]
  │     → pre-fill Add Expense form
  │
  └── if (!DeviceLinkingService.isConnected())
        → show "Receipt scanning needs Zelara Core" prompt
        → [Connect Core] → QR pairing flow
        → [Enter manually] → open Add Expense form empty
```

---

### Points and Progress

- 5 points awarded per expense logged (manual, OCR, SMS, or imported)
- Flow: `FinanceService.addExpense()` → `ProgressService.awardPoints(5)` (AsyncStorage)
  → if connected: `DeviceLinkingService.requestSync()`
  → Core (`storage.rs`) updates `progress.json`, runs unlock check
  → Core broadcasts `progress_sync` to all connected devices
  → Zelara main app (if connected) updates its HomeScreen progress display
- **Finance unlock gate is NOT enforced in the standalone app** — the app is already installed,
  there is no gate. The 50-point threshold only affects the `Finance` entry in the main Zelara
  app's HomeScreen (which becomes a "Download Zelara Finance" link post-v0.7.0 extraction).

---

## v0.6.0 Build Scope (structured for v0.7.0 extraction)

During v0.6.0, all Finance code is built inside `apps/mobile/` (the current Zelara app)
using the following clean structure that makes v0.7.0 extraction a 1–2 day operation:

| What | Where during v0.6.0 |
|---|---|
| All business logic: types, schema, engines, repository, adapters | `src/packages/finance/` (new `@zelara/finance` package) |
| Platform-specific services: FinanceService, OCRService, etc. | `apps/mobile/src/services/` |
| UI: FinanceScreen.tsx, chart components | `apps/mobile/src/screens/` + `components/finance/` |
| Infrastructure: ProgressService, DeviceLinkingService, BLE, WebSocket | `apps/mobile/src/services/` (unchanged) |
| Desktop Finance dashboard | `apps/desktop/src/components/Finance.tsx` (new) |
| Desktop import parsing | `apps/desktop/src-tauri/src/finance_import.rs` (new) |

**CI guard**: `grep -r "react-native" src/packages/finance/` must return empty.
The `@zelara/finance` package must be importable by a plain Node.js test runner with no RN
environment. This enforces the clean boundary and makes the v0.7.0 extraction trivial.

**v0.7.0 extraction** (after v0.6.0 ships + feature set validated):
1. Scaffold `apps/finance-mobile/` as new RN 0.76.6 app (`ai.zelara.finance` package name)
2. Copy native `.kt` module files from `apps/mobile/android/`, re-namespace to `ai.zelara.finance`
3. Move Finance-only services + UI files to new app
4. Copy shared infrastructure (ProgressService, DeviceLinkingService, BLE, WebSocket) to new app
5. In `apps/mobile/`: replace `FinanceScreen.tsx` with lightweight "open Zelara Finance" bridge screen

---

## What Stays in Zelara (Main App) After v0.7.0 Extraction

| Feature | After extraction |
|---|---|
| RecyclingTask screen + validation | Stays in Zelara main app |
| DevicePairing screen | Stays in Zelara main AND copied to Zelara Finance |
| HomeScreen Finance module card | Becomes "Open Zelara Finance" deep link or store link |
| TestingPanel | Stays in Zelara main app (dev tooling) |
| ProgressService, BLE, DeviceLinking | Stays in Zelara main AND copied to Zelara Finance |
| `@zelara/finance` package | Stays in `src/packages/finance/` — used by Zelara Finance app |

---

## See Also

- [Zelara-Core.md](Zelara-Core.md) — AI Hub design: model manager, dispatcher, WSS protocol
- [Architecture.md](Architecture.md) — Decision log: Finance standalone decision (2026-04-04)
- [Device-Linking.md](Device-Linking.md) — WSS protocol, TLS, BLE auto-discovery details
