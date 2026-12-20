<p align="center">
  <img src="./assets/hero-banner.png" alt="Sipho Zuma — Applied AI Systems & Full-Stack Software Engineer" width="100%" />
</p>

<p align="center">
  <a href="./PORTFOLIO.md"><strong>Deep Engineering Case Studies (PORTFOLIO.md)</strong></a> ·
  <a href="https://academic-os.pages.dev"><strong>Academic-OS Live App</strong></a> ·
  <a href="https://www.linkedin.com/in/sipho-zuma-tapysics/"><strong>LinkedIn</strong></a>
</p>

---

### Applied AI Systems & Full-Stack Software Engineer

Final-year **BIT (Information Systems) — Data Science Management** student at the **University of Pretoria**, **Moshal Scholar**, **Student IT Technician at UP CBT Labs**, and **Frontend & Backend Development Lead** for **SignalWorks** (INF 370 Capstone).

I build **local-first desktop, web, and mobile software**, **on-device AI & voice pipelines on Apple Silicon (MLX)**, and **performance-conscious systems & embedded tools** designed to stay fast, reliable, and offline-capable under real-world constraints.

---

### Engineering Overview

<p align="center">
  <img src="./assets/engineering-pillars.png" alt="Three Engineering Pillars: Local-First Full-Stack Apps, On-Device AI & Voice Systems, and Systems & Embedded Engineering" width="100%" />
</p>

---

### Flagship Systems

Every system below links to a deep architectural breakdown in **[`PORTFOLIO.md`](./PORTFOLIO.md)** (Problem → Architecture & Decisions → Verified Stack → Scope). Four ship as live public repositories; the remaining five are production/local engineering builds documented with sanitized verified metrics.

#### Pillar 1 — Local-First Full-Stack Applications

| System | Summary | Verified Stack & Key Facts | Links |
|---|---|---|---|
| **Academic-OS** | Offline-first academic analytics platform & study engine with local persistence, **46 SQLite migrations**, **HLC sync**, **Web Worker analytics**, **MCP Server (5 tools)**, **17 Agent tool modules**, **Obsidian Vault Bridge**, and **`mlx-voice-kit` Local Study AI Sidecar** (`SAVEPOINT` dry-run staging to `PendingAiMigrations`). | `React 19.1.1`, `TypeScript 5.8`, `Vite 6`, `Zustand 5`, `TanStack Query 5`, `Zod 4`, `Electron 36`, `Capacitor 8` (+ 5 native Android widget classes), `SQLite WASM (sql.js 1.13.0)`, `@capacitor-community/sqlite`, `Google Drive OAuth 2.0` · **v7.15.2 active codebase (97 tags) / v7.4.0 public binary release · ~139.4k clean LOC · 42 test files / 310 Vitest cases** | [Live Repo](https://github.com/Ta-Pc/Academic-OS) · [Live Web](https://academic-os.pages.dev) · [Case Study](./PORTFOLIO.md#academic-os) |
| **CBT Insight Audit** | Portable Windows x64 Electron audit & reconciliation tool automating exam-submission folder checks across **3 labs / 120 workstations**, with single-page A4 PDF module control forms and clean lecturer ZIP exports. | `React 19`, `TypeScript`, `Electron 33`, `Zustand 5`, `Tailwind CSS 3`, `archiver` (0 native C++ addons) · **6,129 LOC · 19 Vitest tests · `< 20 ms` eval** | [Case Study](./PORTFOLIO.md#cbt-insight-audit) *(internal production tool)* |

#### Pillar 2 — On-Device AI & Voice Systems

| System | Summary | Verified Stack & Key Facts | Links |
|---|---|---|---|
| **Forensic Voice & Interview Simulator** | Local Apple Silicon speech forensics, full-duplex S2S coaching, and standalone offline HTML reporting powered by the shared `mlx-voice-kit` daemon (`Qwen3.5-9B-4bit` with mutation-safe Prefix KV Caching & 60s idle-TTL to `0 MB` GPU VRAM). | `Python`, `Swift`, `MLX`, `Qwen3.5-9B-4bit`, `Haru-4B-MLX-8bit`, `Bark 3.0 Pro`, `PaddleOCR-VL-1.6-4bit`, `Silero VAD`, `SwiftF0` · **3,375 + 10,387 LOC · 57 tests** | [Case Study](./PORTFOLIO.md#forensic-voice-and-interview-simulator) *(local build)* |
| **Crunch Time** | Native macOS spatial analog clock & offline voice planning assistant pairing a SwiftUI/AppKit client with a deterministic Python AST shortcut compiler, local phone bridge, and 2-way `offline_state.json` sync. | `Swift 6.2`, `SwiftUI`, `AppKit`, `sqlite3`, `EventKit`, `IOKit`, `CoreAudio`, `Python` · **9,351 Swift + 5,940 Python LOC · 46 tests** | [Case Study](./PORTFOLIO.md#crunch-time) *(local build)* |

#### Pillar 3 — Systems, Algorithms & Embedded Engineering

| System | Summary | Verified Stack & Key Facts | Links |
|---|---|---|---|
| **Android 16 Wi-Fi 5 eBPF Router** | Custom networking build delivering an AP+STA repeater setup with VoLTE ADB tuning and a lightweight companion utility. | `Android 16`, `Wi-Fi 5`, `eBPF`, `ADB` · **`~100 KB` companion app** | [Case Study](./PORTFOLIO.md#android-16-wifi-5-ebpf-router) *(local build)* |
| **AI-Snake-Game** | Interactive framework visualizing open/closed-set exploration across **7 AI search algorithms** (incl. `A*`, `BFS`, `DFS`, Greedy Best-First, Online Search, Hamiltonian Cycle) with autonomous and human modes. | `Python`, `Pygame`, `OOP`, `Apache-2.0` · **2 ★** | [Live Repo](https://github.com/Ta-Pc/AI-Snake-Game) · [Case Study](./PORTFOLIO.md#ai-snake-game) |
| **Physics-Simulation** | 2D physics simulation engine built from scratch modeling gravity, elastic collisions, uniform circular motion, vertical projectiles, Hooke's Law springs, and boundary constraints. | `C++17`, `SFML 3.0.0`, `CMake`, `OpenGL`, `GPL-3.0` | [Live Repo](https://github.com/Ta-Pc/Physics-Simulation) · [Case Study](./PORTFOLIO.md#physics-simulation) |
| **Event Countdown Widget** | Native Android home screen widget suite (single-event & scrollable list) featuring Material You dynamic theming, Swiss-style typography, calendar filtering, and `BootReceiver` reboot resilience. | `Java`, `Android SDK`, `AppWidgets`, `AlarmManager`, `Material You`, `Apache-2.0` | [Live Repo](https://github.com/Ta-Pc/Ta-Pc-EventCountdownWidget) · [Case Study](./PORTFOLIO.md#event-countdown-widget) |
| **ESP32 Elderly Emergency Alert** | Embedded IoT emergency alerting project designed for accessible rapid-notification assistance. | `ESP32`, `Embedded IoT` | [Case Study](./PORTFOLIO.md#esp32-elderly-emergency-alert) *(hardware project)* |

> *Historical Archive:* [`Academic-OS30`](https://github.com/Ta-Pc/Academic-OS30) is retained publicly as an early Next.js 14 / Prisma 6 / PostgreSQL prototype superseded by [`Academic-OS`](https://github.com/Ta-Pc/Academic-OS).

---

### Core Technical Stack

| Domain | Technologies |
|---|---|
| **Languages** | `TypeScript` · `Python` · `Swift 6.2` · `C++17` · `Java` · `SQL` · `C#` |
| **Full-Stack & Local-First** | `React 19` · `Vite 6` · `Electron 36` / `Electron 33` · `Capacitor 8` · `Zustand 5` · `TanStack Query 5` · `Zod 4` · `Tailwind CSS` · `SQLite WASM (sql.js)` · `Hybrid Logical Clock (HLC)` · `Web Workers` · `Google Drive OAuth 2.0` |
| **On-Device AI & Audio** | `Apple Silicon MLX` · `Qwen3.5-9B-4bit` (Prefix KV Caching) · `Haru-4B-MLX-8bit` · `Bark 3.0 Pro` · `PaddleOCR-VL-1.6-4bit` · `Silero VAD` · `SwiftF0` · `MCP Server (5 tools)` · `17 Agent Tool Modules` · `AVFoundation` / `Apple Vision` daemons |
| **Systems, Graphics & Mobile** | `SwiftUI` / `AppKit` · `SFML 3.0.0` · `CMake` · `OpenGL` · `Android SDK` (`AppWidgets`, `AlarmManager`, `Material You`) · `Pygame` · `eBPF` · `ADB` · `ESP32` |
| **Engineering & Quality** | `Git` · `GitHub Actions` · `Vitest` · `knip` · `Python unittest` · `Swift Testing` · `electron-builder` · `SAVEPOINT` Dry-Run Staging · `Obsidian Vault Bridge` |

---

### Academic & Leadership Highlights

- **Degree:** BIT (Information Systems) — Data Science Management, **University of Pretoria** *(final year)*
- **Scholarships & Awards:** **Moshal Scholar** · **Moshal Award for Academic Excellence & Most Improved Student** *(Mar 2026)* · **Kutlwanong STEM Alumnus**
- **Academic Distinctions:** `INF 154` **(84%)** · `INF 164` **(79%)** · `JCP 202` **(77.45%)** · `AIM 111` **(76%)** · `INF 272` **(76%)**
- **Experience & Leadership:**
  - **Student IT Technician**, UP CBT Labs *(Jan 2026 – Present)* — supporting high-stakes exam lab operations and shipping internal automation tooling
  - **Frontend & Backend Development Lead**, SignalWorks *(INF 370 Capstone)* — leading end-to-end architecture, API design, and delivery

---

### Connect

Open to connecting on **applied AI systems**, **local-first software engineering**, and **full-stack TypeScript / Electron / systems roles**.

- **GitHub:** [github.com/Ta-Pc](https://github.com/Ta-Pc)
- **LinkedIn:** [linkedin.com/in/sipho-zuma-tapysics](https://www.linkedin.com/in/sipho-zuma-tapysics/)
- **Engineering Case Studies:** [`PORTFOLIO.md`](./PORTFOLIO.md)
- **Live Product:** [academic-os.pages.dev](https://academic-os.pages.dev)

*Johannesburg / Pretoria, Gauteng, South Africa · He/Him*
