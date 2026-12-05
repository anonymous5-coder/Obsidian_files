# Master Execution Plan: Human-AI Collaborative Obsidian Git Synchronization

> **Target Vault Path (Android):** `/storage/emulated/0/Documents/Obsidian`  
> **Remote Repository:** `https://github.com/anonymous5-coder/Obsidian_files.git`  
> **Repository Visibility:** **PUBLIC** (Required so remote AI agents, agentic IDEs, and cloud tools can inspect and reference plans, prompts, and documentation online)  
> **Security & Privacy Fortress:** **Strict Local-Only `private/` Boundary** (Permanently excluded via `.gitignore`; protects `Keys.md` and credentials from ever reaching GitHub)  
> **Core Sync Engine:** **Obsidian Git Community Plugin** (Official v2.43.0; managing Git execution, credentials, and merge conflict resolution)  
> **Mobile Controller & Sentry:** **GitSync Companion** (v1.2.0; Dual-Action FAB, best-effort local exit commit, Gold-Standard boot engine)  
> **Administrative & Scaffolding Tool:** **Termux Native Git CLI**  
> **Execution Status:** **NEW-STATE ARCHITECTURAL SYNTHESIS — LIVE CODEBASE DEPLOYED (owner-tested on-device 2026-11-28 (not itemized); desktop quit registers via `tasks` with a 10s cap, not device-tested)**  
> **Date:** November 19, 2026  

---

## 1. System Architecture & Workflow Overview

### 1.1 The Human-AI Co-Working Workflow:
* **Human Operator (Mobile):** Writes notes, documentation, prompts, and project plans locally inside the Obsidian Android application.
* **Autonomous AI Agents (Remote):** Agents across various cloud and desktop platforms (Antigravity, Claude, ChatGPT, Cursor, etc.) inspect public documentation 24/7 on GitHub.
* **Continuous Synchronization:**
  * **Human $\to$ AI:** Human edits notes $\to$ taps FAB for local save, or holds FAB for full Gold-Standard remote sync $\to$ AI agents read updated documentation online.
  * **Exit Safety:** If human closes or swipes away the app, GitSync Companion runs a best-effort local commit on `visibilitychange`. It completes on app switch/background but may be cut short by a swipe-out; the flush saves the text first and the boot sync commits leftovers on next launch.
  * **AI $\to$ Human:** On next launch, GitSync Companion's unified Gold-Standard boot sequence commits local edits first, pulls incoming AI agent notes, and pushes combined history.

```text
┌───────────────────────────────────────┐                 ┌───────────────────────────────────────┐
│        HUMAN OPERATOR (MOBILE)        │                 │        REMOTE AI AGENTS / IDEs        │
│      Obsidian App on Android Phone    │                 │      (Antigravity, Claude, etc.)      │
│      /storage/emulated/0/...          │                 │      Cloud & Desktop Environments     │
└──────────────────┬────────────────────┘                 └───────────────────▲───────────────────┘
                   │                                                          │
                   │ Dual-Action FAB / Best-Effort Exit Commit              │ Web / API / Git Read
                   │ (Commit-First -> Pull -> Push)                           │ (Public Inspection)
                   ▼                                                          ▼
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                                  PUBLIC GITHUB REPOSITORY                                   │
│                         anonymous5-coder/Obsidian_files (Branch: main)                      │
│                                                                                             │
│  [Tracked Public Documentation]                             [Permanently Excluded on Phone] │
│  - 2_Conversations.md                                       - private/Keys.md               │
│  - AI Workflow System.md                                    - private/*                     │
│  - CONTEXT.md                                               - .obsidian/workspace.json      │
│  - GADGET_WORK_PLAN.md                                      - .obsidian/cache/              │
│  - doc.md, document.md, etc.                                - .trash/                       │
└─────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Core Sync Mechanics: The "Handy / Intentional" Architecture

Rather than relying on fragile ticking timers that fail when an app is quickly swiped away, the architecture uses intentional user controls and lifecycle hooks:

### 2.1 The Dual-Action FAB (Idea I1)
* **Short Tap (< `holdDuration`, default 650ms; slider 400–1200ms, step 50ms): Instant Local Commit**
  - Staged and committed directly to local `.git/objects` as a fast local commit.
  - 100% offline-safe; zero network overhead.
  - FAB turns **🔵 Blue ("Committed Locally / Safe to Exit")** with a crisp single haptic vibration (`40ms` on mobile touch; desktop mouse fallback omits vibration) when `commit()` reports `"committed"` (or `"nothing-to-commit"` with `canPush() === true`); stays **🟠 Orange (`dirty`)** if edits arrived during the commit or on `"skipped"`/error (Notice on user tap only), and resets to **⚪ Idle** (or stays **🟢 Green**) if `"nothing-to-commit"` with `!canPush()`.
* **Long Press / Hold ($\ge$ `holdDuration`, default 650ms): Full Gold-Standard Sync**
  - Sequentially executes via `obsidian-git`'s serial `promiseQueue.addTask` (no sync timeout guard; `isSyncing` is always cleared in `finally`, while only the `obsidian-git:push` command fallback uses a 1500ms timeout): **Commit Local (1st) $\to$ Pull Remote (2nd) $\to$ Push Combined (3rd)**.
  - FAB pulses with accent glow $\to$ dual haptic vibration (`50ms, 50ms, 100ms` on mobile touch) $\to$ spinning sync animation $\to$ **🟢 Green Checkmark** (auto-resets to idle after 2000ms).
  - **Airplane-Mode / Offline & Mid-Sync End States:** If edits occur during sync (`hasEditsDuringSync`), FAB ends **🟠 Orange (`dirty`)**. Otherwise, if local unpushed commits remain (`canPush() === true`, e.g., local commit succeeded before pull/push failed offline), FAB ends **🔵 Blue (`committed`)**. *(Suspected code bug: if `canPush()` is `false` on a clean vault and offline pull fails, `obsidian-git` catches `NoNetworkError` internally so the `else` branch falls through to `showSuccessFeedback()`, showing **🟢 Green**).*
* **Touch Dragging (> 8px displacement):**
  - Draggable anywhere on screen. Position persists across app restarts and dynamically clamps to screen boundaries during rotation.

### 2.2 Best-Effort Local Exit Commit (Idea I5)
* When the app is minimized or switched (`document.visibilityState === "hidden"` via `visibilitychange`, registered across platforms alongside `workspace.on("quit")`):
* Runs a best-effort local commit (or full sync if `exitAction === "sync"`). It completes on app switch/background (observed by the owner) but may be cut short by a swipe-out.
* Empirical benchmarks (single measurements on Realme RMX3780): an isomorphic-git commit takes ~1,884ms on Android scoped storage, while a Recent Apps swipe-out delivers process termination via SIGKILL in ~657ms. (Desktop ~30ms is an estimate; desktop quit registers via `tasks` with a 10s `Promise.race` timeout cap, not device-tested).
* If a swipe-out cuts the commit mid-way, `flushActiveEditor()` has already saved note text from RAM to disk (~150ms), and Boot Sync commits the leftovers on next launch (observed recovery: commit `bc06072`).
* Mobile commits on `visibilitychange` only.

### 2.3 Unified Gold-Standard Boot Sequence (Idea I2)
* Scheduled via a hard-coded `2000ms` (`2.0s`) `window.setTimeout` inside `app.workspace.onLayoutReady` (not a configurable setting; exits silently if `bootSync` is OFF or `!gitPlugin?.gitManager`), running at most one atomic `commitAndSync` call per plugin load:
  $$\text{Commit Local (1st)} \longrightarrow \text{Pull Remote (2nd)} \longrightarrow \text{Push Combined (3rd)}$$
* Pre-flight `gitManager.status()` and `gitManager.canPush()` checks skip network chatter if the vault is clean and up to date. Inside `obsidian-git`, `commitAndSync` calls `runReadyGitAction`, which awaits `isAllInitialized()` if `!gitReady` and skips silently (`{ status: "skipped", reason: "not-ready" }`) if still unready.

---

## 3. Security Boundary: The `private/` Fortress

Because the repository is **PUBLIC**, credential isolation is enforced by physical folder separation and `.gitignore`:

1. **Physical Relocation:** `Keys.md` is located in `/storage/emulated/0/Documents/Obsidian/private/Keys.md`.
2. **Root `.gitignore` Deployment:**
   ```gitignore
   # ==============================================================================
   # STRICT PRIVATE SECURITY BOUNDARY (NEVER PUSHED TO PUBLIC GITHUB)
   # ==============================================================================
   private/
   private/**
   Keys.md
   *.key
   *.token
   *.env

   # ==============================================================================
   # OBSIDIAN RUNTIME & MOBILE LAYOUT ARTIFACTS
   # ==============================================================================
   .obsidian/workspace.json
   .obsidian/workspace-mobile.json
   .obsidian/cache/
   .obsidian/plugins/*/data.json.bak
   .trash/
   ```

---

## 4. Configuration Protocol for Obsidian Git & GitSync Companion

### A. In Obsidian Git (`Vinzent03/obsidian-git`):
* **Auto pull on boot:** Set to `false` (OFF) — *prevents premature pull before local commit; GitSync Companion owns unified Gold-Standard boot*.
* **Auto backup interval (minutes):** Set to `0` (Disabled) — *eliminates redundant background timers*.
* **Auto backup after stopping file edits:** Set to `false` (OFF).
* **Pull before push:** Set to `true` (ON; safety guarantee for manual syncs).
* **Push on commit and sync:** Set to `true` (ON; `disablePush: false` in `data.json`).
* **Sync method (`syncMethod`):** `merge` (commits before pulling when `pullBeforePush` is ON).

### B. In GitSync Companion (`git-sync-companion`):
* **Show FAB on mobile:** ON (`true`).
* **Show FAB on desktop:** OFF (`false`).
* **Hold duration for full sync:** `650ms` default (slider `400–1200ms`, step `50ms`).
* **Boot-time Gold-Standard sync:** ON (`true`; on/off toggle only — delay is hard-coded `2000ms` after `onLayoutReady`).
* **Action on app exit / background:** `Local Commit Only` (`commit`).
* **Haptic feedback:** ON (`true`).
