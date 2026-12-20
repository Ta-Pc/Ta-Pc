# Engineering Portfolio & Case Studies — Sipho Zuma (`@Ta-Pc`)

> **Applied AI Systems & Full-Stack Software Engineer** · Final-year **BIT (Information Systems) — Data Science Management**, University of Pretoria · **Moshal Scholar** · **Student IT Technician, UP CBT Labs**
>
> **[Back to Profile Overview](./README.md)** · **[LinkedIn](https://www.linkedin.com/in/sipho-zuma-tapysics/)** · **[Live App: Academic-OS](https://academic-os.pages.dev)**

This document provides structured engineering deep dives across nine shipped systems spanning **local-first full-stack applications**, **on-device Apple Silicon AI & voice pipelines**, and **systems, algorithms, mobile, and embedded engineering**.

Every metric, file count, line count, test count, and technology listed here reflects verified source code, live GitHub releases, or local repository audits — no speculative benchmarks or unverified claims.

---

## Contents

**Pillar 1 — Local-First Full-Stack Applications**
- [Academic OS](#academic-os) *(Active `v7.15.2` · `v7.4.0` Public Releases)*
- [CBT Insight Audit](#cbt-insight-audit) *(Sanitized Internal Production Tool)*

**Pillar 2 — On-Device AI & Voice Systems**
- [Forensic Voice and Interview Simulator](#forensic-voice-and-interview-simulator) *(Local Build + Shared `mlx-voice-kit`)*
- [Crunch Time](#crunch-time) *(Native macOS Swift 6.2 + Python Shortcut Compiler)*

**Pillar 3 — Systems, Algorithms, Mobile & Embedded Engineering**
- [Android 16 WiFi 5 eBPF Router](#android-16-wifi-5-ebpf-router) *(Local Networking Build)*
- [AI Snake Game](#ai-snake-game) *(Live Public Repo · 2 ★)*
- [Physics Simulation](#physics-simulation) *(Live Public Repo · C++17 / SFML 3.0.0)*
- [Event Countdown Widget](#event-countdown-widget) *(Live Public Repo · Android / Java)*
- [ESP32 Elderly Emergency Alert](#esp32-elderly-emergency-alert) *(Hardware / IoT Project)*

---

## Academic OS

**Pillar:** Local-First Full-Stack Applications · **Status:** Active (**`v7.15.2`** active private codebase · **97 tags** · **`v7.4.0`** latest public binary release, 20 GitHub Releases) · **Links:** [GitHub Repo](https://github.com/Ta-Pc/Academic-OS) · [Live Web App](https://academic-os.pages.dev) · [Releases](https://github.com/Ta-Pc/Academic-OS/releases)

### Problem
University students commonly track module weights, assessments, study hours, and GPA trajectories inside fragmented spreadsheets. Spreadsheets break under multi-semester structures, offer poor mobile usability, drift across devices, and provide no safe mechanism for AI-assisted planning without risking destructive edits to personal records.

### Architecture & Decisions

![Academic OS 4-Layer Architecture](./assets/academic-os-architecture.png)

- **Local-First SQLite Storage (`46` Versioned Migrations):** Runs directly inside the browser and desktop via `SQLite WASM` (`sql.js 1.13.0`) and natively on mobile via `@capacitor-community/sqlite 7.0.2`, evolving cleanly across **46 migrations** (`001_base_baseline` → `046_content_aware_study_pacer`) with atomic SQLite writes and zero mandatory multi-tenant backend.
- **Causal Multi-Device Sync (HLC + Google Drive OAuth 2.0):** Combines a **Hybrid Logical Clock (`HybridLogicalClock.ts`)** for causal ordering and conflict resolution with user-owned **Google Drive API (`drive.appdata`)** storage, cloud-sync overwrite protection, and cascading soft-delete integrity.
- **Off-Main-Thread Analytics & Reactivity:** Dedicated **Web Worker analytics offloading** (`analytics.worker.ts`) keeps UI responsiveness snappy across BI snapshots, custom tile formulas (`hot-formula-parser`), and focus/practice calculations.
- **Safe Human-in-the-Loop AI & MCP Governance:** Ships a real **`@modelcontextprotocol/sdk 1.30.0` MCP Server** (stdio transport, **5 tools**: `query_database`, `propose_database_change`, `list_modules`, `get_assessments`, `find_duplicate_assessments`) plus **17 in-app Agent tool modules** behind `AgentSafetyGuard`. Proposed mutations execute inside a SQLite `SAVEPOINT` dry-run, compute entity-level diffs (`dataDiffJson`), roll back cleanly with zero live mutations, and stage into `PendingAiMigrations` (`status = 'PENDING'`) for explicit human review.
- **Local Study AI Sidecar & Obsidian Vault Bridge:** Desktop Electron builds connect to the shared Apple Silicon **`mlx-voice-kit`** Unix-socket daemon (`Qwen3.5-9B-4bit`, prefix KV snapshot reuse, bounded 45-token micro-thinking, `90s` idle-TTL → **`0 MB` GPU VRAM**; hybrid Apple Vision + `PaddleOCR-VL-1.6-4bit`) and a path-traversal-guarded **Obsidian Vault Bridge** (`obsidianBridge.cts`) for inline slides, Markdown heading IDs, AI chapter quizzes, and cognitive-load pacing.
- **Cross-Platform Delivery & Evolution:** Single `React 19.1.1` / `TypeScript 5.8` / `Vite 6` codebase targeting Web/PWA (`academic-os.pages.dev`), Desktop (`Electron 36` with OS keychain `safeStorage`), and Mobile (`Capacitor 8` with **5 native Android home-screen widget classes**). Supersedes the earlier [`Academic-OS30`](https://github.com/Ta-Pc/Academic-OS30) prototype (August 2025: Next.js 14, React 18, Prisma 6, PostgreSQL, Docker Compose).

### Key Capabilities
- **AI Advisor, MCP & 17 Agent Tool Modules:** Prompt-based Smart Calendar extraction, guarded in-app agent tools, and human-reviewed MCP proposals.
- **Practice Diagnostics & Exam Hierarchy:** Dedicated practice session deck, attempt review, exam sections/topic hierarchy, and lap timer.
- **Content-Aware Study Pacer & Obsidian Study Hub (`v7.15.x`):** Inline Obsidian slides, AI chapter quiz extraction, review mode, cognitive-load parsing, and manual semester mark overrides.
- **Focus Reconciliation & BI Analytics:** Lid-close/power-suspend auto-pause reconciliation, App Nap guard, weekly BI snapshots, `exceljs` export, `KaTeX` math rendering, and `Monaco` editor integration.
- **Cross-Platform Notifications & Widgets:** iOS 30-day queue budgeting, 7-day pre-calculated daily summaries, SQLite notification history, and native Android home-screen widgets.

### Verified Stack
- **Frontend & UI:** `React 19.1.1`, `TypeScript ~5.8.2`, `Vite 6.4.1`, `Tailwind CSS 3.4.3`, `react-router-dom 7.9.3`, `Framer Motion 12.26.0`, `Recharts 2.12.0`, `KaTeX 0.16.45`, `@monaco-editor/react 4.7.0`
- **State, Validation & Compute:** `Zustand 5.0.8`, `TanStack Query 5.90.16`, `Immer 10.1.3`, `Zod 4.1.11`, Web Worker analytics, `hot-formula-parser`, `exceljs`
- **Storage & Sync:** `SQLite WASM` (`sql.js 1.13.0`), `@capacitor-community/sqlite 7.0.2`, `localforage`, **46 migrations**, **HLC** conflict resolution, `Google Drive API (OAuth 2.0)`
- **AI, MCP & Local Sidecar:** `@google/genai 1.43.0`, `@modelcontextprotocol/sdk 1.30.0` (5 tools), **17 Agent tool modules**, `mlx-voice-kit` (`Qwen3.5-9B-4bit`, `90s` idle → `0 MB` VRAM), `obsidianBridge.cts`
- **Packaging, Testing & CI:** `Electron 36.3.2` (`safeStorage`, Win/macOS/Linux), `Capacitor 8.0.0` (Android/iOS + 5 native Android widget classes), `Vitest 3.2.4`, `knip`, GitHub Actions (`ci.yml` on Node 22 + `ios-build.yml`)

### Outcome & Scope
- **~139.4k clean LOC** (`src/` 136,470 L across 605 files, `electron/` 2,256 L, `android/` 441 L, `ios/` 90 L, `scripts/` 162 L, `study_ai_bridge.py` 289 L — excluding generated CSS/build artifacts).
- **42 test files / 310 Vitest cases** (including 18 MCP integration E2E tests and 11 `PendingAiMigrationService` tests), validated in CI alongside typecheck, production build, and `knip` dead-code checks.
- **97 tags** in the active private codebase through **`v7.15.2`** (November 2026); **20 public GitHub binary releases** through **`v7.4.0`** (`Academic-OS.apk` in `v7.4.0`; `Academic.OS.exe` and `AcademicOS.ipa` in `v7.2.1`).
- **Distribution Note:** The public `Academic-OS` repository hosts the compiled binary release channel, product documentation (`docs/`), `CHANGELOG.md`, architecture definition PDF, legal notices (`LICENCE` — proprietary personal-use license for compiled releases), and legacy reference modules (`src/legacy/`). Source code remains proprietary.

---

## CBT Insight Audit

**Pillar:** Local-First Full-Stack Applications · **Status:** Sanitized Internal Production Tool · **Scope:** *Not publicly hosted on GitHub (internal lab operations)*

### Problem
High-stakes computer-based testing (CBT) sessions across multiple university exam labs generate hundreds of student submission folders under strict time pressure. Manually auditing workstation folders for missing deliverables, stray files, blank unmodified templates, and edge-case Windows filesystem paths is slow and error-prone — and double-entering attendance sheets alongside file audits wastes invigilator time during peak exam turnover.

### Architecture & Decisions
- **Zero-Native-Addon Portable Electron Desktop App:** Built with `archiver` and pure JS/TS runtime dependencies (**0 native C++ addons**) so Windows x64 portable `.exe` and unpacked `.zip` bundles cross-compile reliably without `node-gyp` breakage.
- **Two-Phase Instant Evaluation Architecture:**
  1. Electron Main Process (`folderScanner.ts`, `hashService.ts`) performs a single folder-tree walk and hashes candidate files once.
  2. Renderer performs all rule evaluation in memory — extension rules, filename patterns, noise filtering, grace buffers, and SHA-256 blank-template hash matching — completing in **`< 20 ms`** (asserted by end-to-end tests against a mock 120-PC dataset).
- **Windows Extended-Length Path Hardening (`pathUtils.ts`):** Applies verbatim extended-length path prefixes (`\\?\` and `\\?\UNC\`) to safely process paths exceeding 260 characters and folders containing trailing spaces without crashing.
- **Two-Mode Zero Double-Work Workflow:**
  - *Mode A (Collection-Only / Paper-Companion default)* surfaces a rapid audit banner optimized for paper-attendance workflows.
  - *Mode B (Digital Occupancy)* provides interactive click-and-drag workstation reconciliation flagging `MISSING_CRITICAL` and `UNEXPECTED_FILE` states.
- **One-Page Operational Output:** Renders an official single-page A4 portrait **Module Control Form** via `webContents.printToPDF()` and packages clean lecturer ZIP/folder bundles (`bundleExporter.ts`) plus audit CSVs.

### Key Capabilities
- Audits submission directories across **3 exam labs / 120 workstations** (`CBT 1: 1001–1040`, `CBT 2: 2001–2040`, `CBT 3: 3001–3040`).
- Detects unmodified blank exam templates via SHA-256 content hashing.
- Generates print-ready single-page A4 Module Control Forms and clean submission archives.
- Includes CI workflow configuration (`.github/workflows/build-windows.yml`) targeting `windows-latest`.

### Verified Stack
- **UI & State:** `React 19.0.0`, `TypeScript 5.7.3`, `Vite 6.0.7`, `Tailwind CSS 3.4.17`, `Zustand 5.0.3`, `lucide-react 0.469.0`
- **Desktop & Packaging:** `Electron 33.3.1`, `electron-builder 25.1.8`, `archiver 7.0.1` *(0 native C++ addons)*
- **Testing:** `Vitest 2.1.8`, `tsx 4.19.2`

### Outcome & Scope
- **6,129 lines** of TypeScript/TSX across `src/`, `electron/`, and `tests/`.
- **19 passing Vitest unit & integration tests** across 5 suites (`evaluator`, `mockDatasetE2E`, `scannerAndHash`, `pathUtils`, `bundleExporter`).
- **Sanitization Note:** No university server paths, UNC share names, live module codes, or student records are included in this portfolio summary.

---

## Forensic Voice and Interview Simulator

**Pillar:** On-Device AI & Voice Systems · **Status:** Local Build (`v0.2.0`) · **Scope:** *Local Apple Silicon engineering ecosystem (`executive-interview-simulator` + shared `mlx-voice-kit`)*

### Problem
High-stakes technical and scholarship interviews require realistic spoken pressure, objective pacing and delivery diagnostics, and privacy-preserving review of recordings. Cloud-hosted voice coaching platforms introduce latency, subscription cost, and privacy exposure, while running multiple heavy local LLMs concurrently on a fanless **16 GB Apple M4 MacBook Air** triggers thermal throttling and memory exhaustion.

### Architecture & Decisions
- **Shared Model-Reuse Engine (`mlx-voice-kit` v0.2.0):** Centralizes models, Swift daemons, and inference behind a single warm Unix-socket server so multiple local apps reuse one shared weight pool with zero duplicated models on disk.
- **Mutation-Safe Prefix KV Caching (`Qwen3.5-9B-4bit`, `5.6 GB`):** Gated DeltaNet hybrid linear + full-attention model served with safe state cloning (`ArraysCache` + `KVCache` / `RotatingKVCache`) in **`< 0.3 ms`** per call — cutting prompt prefill and thermal load by **40–65%**.
- **Bounded Micro-Thinking & Zero Idle VRAM:** `MicroThinkingLogitsProcessor` enforces a concise default **45-token** reasoning cap for responsive turn grading, while a **60-second idle-TTL** unloads weights to return GPU VRAM to **`0 MB`** when idle.
- **Tiered Native + MLX Perception Pipeline:**
  - *ASR:* `Bark 3.0 Pro` (`1.2 GB`) for verbatim transcription.
  - *VAD & Prosody:* `Silero VAD` ONNX (`2.2 MB`, 32 ms frames, ≥250 ms sustained onset) paired with `SwiftF0` speaker-normalized pitch span and terminal-slope prosody analysis.
  - *Full-Duplex Speech-to-Speech:* `Haru-4B-MLX-8bit` (`6.2 GB`) stereo 24 kHz real-time session recording.
  - *Native macOS Swift Daemons:* `siri_say.swift` (AVFoundation neural TTS daemon), `apple_llm.swift` (3B ANE reflex fallback), and `apple_vision_ocr.swift` (zero-VRAM Vision/PDFKit OCR tier ahead of `PaddleOCR-VL-1.6-4bit` `682 MB` for LaTeX math and handwriting).

### Key Capabilities
- **Active-Practice-Only Session Clock:** Automatically pauses during TTS playback, analysis, and turn transitions so session metrics measure true speaking time.
- **Single-Scenario Briefing & Clean Terminal HUD:** 80-column briefing card and non-wrapping single-line ANSI live recording HUD.
- **Dual Practice Modes:** Full-duplex S2S mode (`Haru-4B`) and offline turn-based AI interviewer mode.
- **Standalone Offline HTML Forensic Report:** Zero-backend interactive report with auto/dark/light themes, JSON export, print/PDF styling, clickable word-level audio seek, continuous Gaussian WPM curve, pitch/terminal-slope charts, and Executive Debrief.

<p align="center">
  <img src="./assets/forensic-voice-dashboard.png" alt="Forensic Voice Dashboard — mock rehearsal session report" width="92%" />
  <br />
  <em>Live mock rehearsal session output (synthetic practice prompt — zero real student records). Displays Executive Debrief, WPM trajectory, prosody authority charts, and audio scrubber.</em>
</p>

<p align="center">
  <img src="./assets/forensic-voice-turn-breakdown.png" alt="Turn-by-turn forensic voice breakdown — earlier legacy fallback session" width="92%" />
  <br />
  <em>Turn-by-turn transcript forensics with clickable word-level audio seek, Gaussian WPM curve, and coaching card (captured from an earlier session running the legacy <code>Gemma 4 E4B</code> fallback prior to the <code>Qwen3.5-9B-4bit</code> upgrade).</em>
</p>

### Verified Stack
- **Languages & Core:** `Python`, `Swift` (3 native macOS daemons), `HTML/CSS/JS` (standalone offline reports)
- **On-Device AI / Audio:** `mlx-lm`, `mlx-vlm`, `mlx-whisper`, `mlx-audio`, `haru-speech-mlx`, `Qwen3.5-9B-4bit`, `Haru-4B-MLX-8bit`, `Bark 3.0 Pro`, `PaddleOCR-VL-1.6-4bit`, `Silero VAD` (`onnxruntime`), `SwiftF0`, `sounddevice`, `soundfile`, `soxr`, `numpy`

### Outcome & Scope
- **Simulator (`interview_simulator.py`):** **3,375 lines** (50 functions) + **`test_audio_forensics.py`** (**2,655 lines**, **57 unit & regression tests** across 11 `unittest.TestCase` classes including real WAV regression replay).
- **Shared Engine (`mlx-voice-kit`):** **10,387 lines** across 10 Python modules plus 3 native Swift daemons (`apple_llm.swift`, `apple_vision_ocr.swift`, `siri_say.swift`).

---

## Crunch Time

**Pillar:** On-Device AI & Voice Systems · **Status:** Local Build (Packaged `Crunch Time.app`) · **Scope:** *Native macOS Swift 6.2 + Python ecosystem*

### Problem
Morning and pre-departure routines break down when calendars only show fixed event start times without computing backwards-chained preparation buffers, transit durations, inventory prerequisites, or phone-to-laptop sync. Relying purely on an LLM for scheduling math is also risky because language models frequently miscalculate minute offsets under compounding constraints.

### Architecture & Decisions
- **Strict Separation of Concerns (LLM Extraction vs. Deterministic Math):** `crunch_voice_worker.py` calls the shared `mlx-voice-kit` daemon (`Qwen3.5-9B-4bit`) solely to extract structured JSON facts from natural speech; deterministic Python/SQLite code handles all exact minute-level clock arithmetic, leaving **`0 MB` idle GPU VRAM** when inactive.
- **Native macOS Client (`Swift 6.2` / `.macOS(.v26)`):** Split cleanly into `CrunchTimeCore` (models, SQLite persistence, planner engine, system services, phone bridge, voice client) and `CrunchTimeApp` (SwiftUI/AppKit UI featuring `LiquidGlassClockView`, `MultiHourTimelineBarView`, `VoicePlanningSheet`, and `CalibrationAndStockSheet`).
- **Deterministic Apple Shortcut Compiler (`shortcut_compiler`):** Compiles a typed Python AST into binary-plist `.shortcut` artifacts signed via `/usr/bin/shortcuts sign --mode anyone`, accompanied by an automated schema verifier to eliminate manual Shortcut GUI editing drift.
- **Anti-Feedback-Loop Two-Way Sync & Local Bridge:** `LocalPhoneBridgeServer` serves authenticated `GET /ping` checks and plain-text Siri status responses, paired with 2-way `offline_state.json` round-trip sync and EWMA duration calibration fed by iCloud Shortcut JSONL transit pings.

### Key Capabilities
- **Backwards-Chained Door-Lock Scheduling:** Dynamically prunes milestones and recalculates remaining lead time relative to hard departure deadlines.
- **EWMA Duration Calibration:** Learns realistic step durations over time from real transit telemetry pings.
- **Inventory Skip/Restock Rules:** Adjusts active steps automatically based on item stock state.
- **Telemetry & Auditability:** Logs voice parsing and planning cycles into SQLite `voice_interactions`.

### Verified Stack
- **Native App:** `Swift 6.2`, `SwiftUI`, `AppKit`, `sqlite3`, `IOKit`, `CoreAudio`, `EventKit`, `AVFoundation`
- **Compiler & Voice Bridge:** `Python`, `/usr/bin/shortcuts`, `mlx-voice-kit` (`Qwen3.5-9B-4bit`), JSONL / `offline_state.json`
- **Test Frameworks:** `Swift Testing` (`@Test`), Python test suites (`shortcut_compiler` & `voice_worker`)

### Outcome & Scope
- **9,351 lines of Swift** across 12 source files (`CrunchTimeCore` + `CrunchTimeApp`) packaged locally as `Crunch Time.app`.
- **5,940 lines of Python** across 10 files in `shortcut_compiler` plus `crunch_voice_worker.py`.
- **46 automated tests** verified across the stack: **14 Swift Testing tests** (`CrunchTimeTests.swift`), **21 `shortcut_compiler` tests**, and **11 `voice_worker` tests**.

---

## Android 16 WiFi 5 eBPF Router

**Pillar:** Systems, Algorithms, Mobile & Embedded Engineering · **Status:** Local Build · **Scope:** *Custom Android networking & companion utility*

### Problem
Standard mobile hotspots and travel routers often struggle when simultaneously acting as a Wi-Fi client and access point, or when managing carrier-specific voice/data configuration on modern Android builds without bloated background services.

### Architecture & Decisions
- **Simultaneous AP+STA Repeater Architecture:** Configured on Android 16 with Wi-Fi 5 to bridge upstream wireless connectivity while broadcasting a local access point.
- **Low-Overhead Companion Footprint:** Paired with a minimal **`~100 KB`** companion app to keep memory and storage overhead negligible.
- **eBPF & ADB Tuning:** Leverages eBPF-era Android networking capabilities alongside VoLTE ADB tuning for controlled radio/connectivity behavior.

### Key Capabilities
- AP+STA Wi-Fi 5 repeater operation on Android 16.
- VoLTE ADB tuning workflow for carrier/voice interoperability.
- Lightweight `~100 KB` companion utility.

### Verified Stack
- `Android 16`, `Wi-Fi 5`, `eBPF`, `ADB`

### Outcome & Scope
- Delivered as a working local systems/networking build with a `~100 KB` companion utility.
- **Scope Note:** Source repository is not currently published on GitHub; no unverified throughput or latency benchmarks are claimed.

---

## AI Snake Game

**Pillar:** Systems, Algorithms, Mobile & Embedded Engineering · **Status:** Public Repository (`Apache-2.0`) · **Links:** [GitHub Repo](https://github.com/Ta-Pc/AI-Snake-Game) · **Stars:** 2 ★

### Problem
Classical search algorithms are often taught purely through static textbook diagrams. Understanding how informed, uninformed, online, and Hamiltonian strategies behave on dynamic state spaces — where the obstacle map mutates on every move — is far clearer through real-time interactive visualization.

### Architecture & Decisions
- **Modular OOP Separation:** Clean package split across `game/` (engine, agents, state, save manager, search implementations, visualization), `experiments/` (graph creation & survival experiment runners), `ui/` (HUD, controls, human player), and `utils/` (constants, snake/search helpers).
- **Dual Operating Modes:**
  1. **AI Vision Mode** (`main_visualization.py`) — renders open/closed-set node exploration live so algorithmic trade-offs are directly observable.
  2. **Autonomous Gameplay Mode** (`main.py`) — executes continuous survival and pathing agents alongside a playable human mode.
- **Multi-Algorithm Comparison Harness:** Implements **7 AI search algorithms**, including `A*`, `BFS`, `DFS`, Greedy Best-First, Online Search, and Hamiltonian Cycle strategies.

### Key Capabilities
- Real-time open/closed-set pathfinding visualization across **7 AI search algorithms**.
- 4 difficulty levels, joystick and keyboard controls, save management, and human playable mode.
- Experiment scripts (`experiments/`) for benchmarking survival and graph-creation behavior.

### Verified Stack
- `Python`, `Pygame`, OOP, Black formatting, `Apache-2.0`

### Outcome & Scope
- Publicly available on GitHub with **2 stars**, live visualization screenshots, and modular experimental runners.

---

## Physics Simulation

**Pillar:** Systems, Algorithms, Mobile & Embedded Engineering · **Status:** Public Repository (`GPL-3.0`) · **Links:** [GitHub Repo](https://github.com/Ta-Pc/Physics-Simulation)

### Problem
Analytical kinematics and dynamics formulas become intuitive when students can inspect real-time numerical integration, force vectors, collisions, and constraint enforcement interactively without relying on a heavyweight third-party game engine.

### Architecture & Decisions
- **From-Scratch C++17 Physics Modules:** Dedicated domain modules under `src/`: `Force`, `Drag`, `Particle`, `ProjectileMotion`, `Spring`, `UniformCircularMotion`, and `Util`.
- **Native Graphics & Cross-Platform Build:** Built directly against **SFML 3.0.0** (System, Window, Graphics, Audio, Network) and **OpenGL**, configured via **CMake (≥ 3.10)**.
- **Discrete Force & Constraint Modeling:** Evaluates gravity/mass, Hooke's Law spring forces, drag, elastic collisions, and boundary constraints per frame step.

### Key Capabilities
- Simulates gravity & mass, elastic collisions, uniform circular motion, vertical projectile motion, Hooke's Law springs, and boundary constraints.
- Clean C++17 separation between mathematical force models and rendering utilities.

### Verified Stack
- `C++17`, `SFML 3.0.0`, `CMake` (≥ 3.10), `OpenGL`, `GPL-3.0`

### Outcome & Scope
- Publicly shipped under `GPL-3.0` on GitHub as a modular AP Physics simulation library and executable.

---

## Event Countdown Widget

**Pillar:** Systems, Algorithms, Mobile & Embedded Engineering · **Status:** Public Repository (`Apache-2.0`) · **Links:** [GitHub Repo](https://github.com/Ta-Pc/Ta-Pc-EventCountdownWidget)

### Problem
Checking upcoming deadlines inside full calendar apps adds unnecessary friction. Most home-screen countdown widgets lack clean typography, ignore Material You dynamic palettes, drop updates after device reboots, or mix noisy irrelevant calendars into a single list.

### Architecture & Decisions
- **Resilient Android AppWidget Lifecycle:** Implements `EventCountdownWidget` (single-event), `SimpleEventListWidgetProvider`, and `EventListWidgetService` (scrollable list) backed by `AlarmManager` minute-level updates, `WidgetUpdateReceiver`, and `BootReceiver` reboot recovery.
- **Dedicated Configuration & Calendar Filtering Activities:** Modular configuration flows (`WidgetConfigActivity`, `ListWidgetConfigActivity`, `SimpleListWidgetConfigActivity`, `CalendarSettingsActivity`, `EventSelectionActivity`) paired with `CalendarAdapter` and `EventAdapter`.
- **Adaptive Swiss-Style Design:** Integrates `Material You` dynamic theming (Android 12+) plus manual Light/Dark styling via `ColorUtil.java` with high-legibility Swiss-style typography.

### Key Capabilities
- Single-event and scrollable multi-event home screen widgets.
- Minute-level countdown accuracy with reboot resilience (`BootReceiver`).
- Per-widget calendar source filtering and Material You / Light / Dark theming.

### Verified Stack
- `Java`, `Android SDK`, `AppWidgetProvider`, `AlarmManager`, `Material You`, `Apache-2.0`

### Outcome & Scope
- **54 Java/XML source files** publicly shipped under `Apache-2.0` with live screenshots in the repository.

---

## ESP32 Elderly Emergency Alert

**Pillar:** Systems, Algorithms, Mobile & Embedded Engineering · **Status:** Hardware / IoT Project · **Scope:** *Embedded rapid-notification prototype*

### Problem
Older adults living independently need an accessible, low-friction way to trigger an emergency alert without unlocking a smartphone or navigating nested touch interfaces during an urgent situation.

### Architecture & Decisions
- **Microcontroller-First Design:** Built on the `ESP32` embedded platform to prioritize simplicity, physical accessibility, and dedicated single-purpose reliability over general-purpose smartphone apps.

### Key Capabilities
- Dedicated embedded IoT rapid-notification alerting workflow for elderly assistance.

### Verified Stack
- `ESP32`, `Embedded IoT`

### Outcome & Scope
- Shipped as an applied hardware/IoT project.
- **Scope Note:** Schematic/BOM/firmware source files are not currently published on GitHub; no unverified pinouts, protocols, or power measurements are claimed.

---

*Portfolio verified against live public repositories and local codebase audits (December 2026). All private identifiers, internal lab paths, credentials, and unpublished records are intentionally excluded.*
