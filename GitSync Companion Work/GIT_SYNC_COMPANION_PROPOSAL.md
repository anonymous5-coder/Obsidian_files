# Project Proposal & Architecture Specification: GitSync Companion

> **Document:** `/storage/emulated/0/Documents/Obsidian/GIT_SYNC_COMPANION_PROPOSAL.md`  
> **Project Name:** `GitSync Companion` (Plugin ID: `git-sync-companion`)  
> **Version:** `1.2.0` (The Definitive "Handy / Intentional" Architecture)  
> **Author:** Antigravity (Systems Architect) & anonymous5-coder  
> **Target Platforms:** Obsidian Mobile (Android / iOS) & Obsidian Desktop (macOS / Windows / Linux)  
> **Primary Ecosystem Companion:** `obsidian-git` (`Vinzent03/obsidian-git` v2.0.0+)  
> **Status:** **NEW-STATE ARCHITECTURE SPECIFICATION — LIVE CODEBASE DEPLOYED (owner-tested on-device 2026-11-28 (not itemized); desktop quit registers via `tasks` with a 10s cap, not device-tested)**  
> **Date:** November 19, 2026  

---

## 1. Executive Summary & Product Vision

### 1.1 The Core Mobile Problem
`obsidian-git` is the de-facto standard Git plugin for Obsidian, but mobile users face three critical friction points:
1. **The Timer Automation Fallacy:** Ticking timers (whether 60-second debounce or 6-second pre-commits) do not match human mobile habits. Users do not wait for timers; they jot down quick thoughts (5–20s) and immediately exit, switch apps, or pocket their phone.
2. **Mobile Lifecycle and Process Termination:** On mobile, an isomorphic-git commit takes ~1,884ms on scoped storage, while a Recent Apps swipe-out delivers process termination via SIGKILL in ~657ms (single measurements on Realme RMX3780; desktop ~30ms is an estimate). While network sync cannot complete before termination, local commits are best-effort: they complete during normal app switching/backgrounding (observed by the owner) and, if cut short by a swipe-out, the editor buffer flush preserves file content on disk for the boot sync to commit on next launch.
3. **Boot-Time Worktree Collisions:** Obsidian Git's native `autoPullOnBoot` runs directly during layout-ready initialization (`init()` after `await checkRequirements()`, with no delay timer) before local edits are committed. If uncommitted notes exist from an interrupted session, pull halts with worktree errors.

### 1.2 The Definitive Solution: The "Handy / Intentional" Paradigm (New-State)
`GitSync Companion` v1.2.0 establishes a clean, deterministic division of labor between human intent, mobile lifecycle events, and Git plumbing:
1. **Dual-Action Floating Action Button (FAB) (Idea I1):**
   * **Short Tap (< `holdDuration`, default 650ms):** **Instant Local Commit**. Zero network, 100% offline-safe, single haptic buzz (`40ms` on mobile touch), turns 🔵 Blue on `"committed"` (or `"nothing-to-commit"` + `canPush()`), stays 🟠 Orange if edits arrived mid-commit or on `"skipped"`/error (Notice on user tap only), or ⚪ Idle if clean with `!canPush()`.
   * **Long Press ($\ge$ `holdDuration`, default 650ms):** **Full Gold-Standard Sync**. Pulses with accent glow $\to$ dual haptic buzz (`[50, 50, 100]` on mobile touch) $\to$ **Commit 1st $\to$ Pull 2nd $\to$ Push 3rd** $\to$ turns 🟢 Green (or 🔵 Blue in airplane mode if unpushed commits remain; see §3.2).
2. **Unified Gold-Standard Boot Engine (Idea I2):**
   * Companion schedules startup sync via a hard-coded `2000ms` `setTimeout` inside `app.workspace.onLayoutReady`, running:
     $$\text{Local Commit (1st)} \longrightarrow \text{Pull Remote (2nd)} \longrightarrow \text{Push Combined (3rd)}$$
   * Eliminates premature pull collisions and duplicate boot pulls.
3. **Complete Purge of Pre-Commit Timers (Idea I3):**
   * Zero ticking clocks or background countdown loops. All save actions are strictly deterministic and user-driven.
4. **Transparent, Flat Settings UI (Idea I4):**
   * Direct, uncluttered controls for Mobile FAB, Desktop FAB, Hold Duration slider (`400–1200ms`, step `50ms`, default `650ms`), Boot Sync, Exit Action, and Haptics.
5. **Best-Effort Local Exit Commit (Idea I5):**
   * On `visibilitychange === "hidden"`: runs a best-effort local commit. It completes on app switch/background but may be cut short by a swipe-out; the flush saves the text first and Boot Sync commits leftovers on next launch.

---

## 2. Plugin Identity & Community Guidelines Compliance

| Attribute | Specification | Community Guidelines Compliance |
| :--- | :--- | :--- |
| **Plugin Name** | `GitSync Companion` | Fully compliant. Does not use forbidden "Obsidian" prefix. |
| **Plugin ID** | `git-sync-companion` | Lowercase, hyphen-delimited, unique. |
| **Author** | `anonymous5-coder` | Matched with GitHub identity. |
| **License** | MIT License | Standard open-source license. |

---

## 3. Architecture & Functional Specification

```text
┌────────────────────────────────────────────────────────────────────────┐
│                        GITSYNC COMPANION                               │
│  (The User-Intentional Mobile Controller & UI Layer)                   │
│                                                                        │
│  • Dual-Action FAB: Short Click (Local Commit) | Long Press (Full Sync) │
│  • Boot-Time Gold-Standard Engine: Commit (1st) -> Pull -> Push (3rd)  │
│  • Best-Effort Local Exit Commit (Best-effort disk commit on exit)     │
│  • Live 4-State Visual Indicators (Orange / Blue / Green / Spinning)   │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ Public Obsidian Command API
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│                         OBSIDIAN GIT                                   │
│  (The Core Git Engine & Plumbing Layer)                                │
│                                                                        │
│  • isomorphic-git / native Git execution engine                        │
│  • GitHub Authentication & PAT Secret Storage                          │
│  • Merge Conflict Resolution & 3-way merge UI                          │
│  • Serial FIFO Execution Mutex (promiseQueue)                          │
│  • Native Timers Disabled (autoSaveInterval = 0, autoPullOnBoot = off) │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │ HTTPS (PAT) / SSH
                                    ▼
                       PUBLIC GITHUB REPOSITORY
```

### 3.1 Dual-Action FAB (Idea I1)
* **Touch Event State Machine (plus Desktop mouse fallback with no haptic vibration):**
  * `touchstart`: records initial touch coordinates $(X_0, Y_0)$ and starts a timer for `holdDuration` (default `650ms`, range `400–1200ms`, step `50ms`). Adds `.gitsync-fab-holding` glow.
  * `touchmove`: if displacement $> 8\text{px}$, cancels hold timer, removes glow, and initiates smooth touch dragging.
  * `touchend`:
    - If dragging occurred: persists new $(bottom, right)$ coordinates to `data.json`.
    - If finger released before hold timer: executes **Short Tap (Local Commit)** and triggers single haptic buzz (`40ms`).
  * Hold Timer Trigger ($\ge$ `holdDuration` while stationary): executes **Long Press (Full Remote Sync)**, triggers dual haptic buzz (`[50, 50, 100]`), and shows spinning sync animation. Sync runs via `obsidian-git`'s serial `promiseQueue.addTask` with **no sync timeout guard** (`isSyncing` is always cleared in `finally`; only the `obsidian-git:push` command fallback uses a `1500ms` timeout).

### 3.2 Visual States & Color Codes
* ⚪ **Dimmed / Idle (`.gitsync-fab-idle`):** Opacity 0.55. Vault clean; local repository in sync with GitHub remote.
* 🟠 **Orange Badge (`.gitsync-fab-dirty`):** Uncommitted edits present in vault (also restored if edits are typed while sync is in progress, `hasEditsDuringSync`).
* 🔵 **Blue Badge (`.gitsync-fab-committed`):** Changes committed locally to `.git/objects`. Also the **airplane-mode / offline end state** after hold-sync or boot-sync when local commits remain unpushed (`canPush() === true`). Safe to exit or swipe out!
* 🔄 **Rotating Spinner (`.gitsync-fab-syncing`):** Network push/pull actively executing via Obsidian Git.
* 🟢 **Green Checkmark (`.gitsync-fab-success`):** Synced cleanly with GitHub remote (resets to Idle after `2000ms` via `successResetTimer`). *(Suspected code bug: if `canPush()` is `false` on a clean vault and offline pull fails, `obsidian-git` catches `NoNetworkError` internally and `finally` falls through to `showSuccessFeedback()` -> Green).*

### 3.3 Unified Gold-Standard Boot Sequence (Idea I2)
Scheduled via a hard-coded `2000ms` (`2.0s`) `window.setTimeout` inside `app.workspace.onLayoutReady` (not a configurable setting; exits silently if `bootSync` is OFF or `!gitPlugin?.gitManager`):
* **Pre-flight Check:** Scans `gitManager.status()` and `gitManager.canPush()`. If vault is completely clean and up to date, it silently exits without unnecessary network chatter.
* **Unified Atomic Sync:** If uncommitted changes or unpushed commits exist, it delegates directly to `triggerCommitAndSync("boot-sync")` (`gitActions.commitAndSync` inside `promiseQueue.addTask`, or `obsidian-git:push` fallback), executing at most one Commit 1st $\to$ Pull 2nd $\to$ Push 3rd sequence per plugin load. Inside `obsidian-git`, `commitAndSync` calls `runReadyGitAction`, which awaits `isAllInitialized()` if `!gitReady` and skips silently (`{ status: "skipped", reason: "not-ready" }`) if still unready.
* *(Note: In Obsidian Git v2.43.0, the command `obsidian-git:push` maps to `commitAndSync`, while `obsidian-git:push2` maps to standalone `push`)*.

### 3.4 Best-Effort Local Exit Commit (Idea I5)
* Listens to `document` `visibilitychange` (`document.visibilityState === "hidden"`) across platforms and `app.workspace.on("quit")` (registers work via `tasks.add` with a 10s `Promise.race` timeout cap; desktop quit not device-tested).
* When app is backgrounded or switched:
  - If `exitAction === "commit"` (default) and `isDirty`: executes a best-effort local commit. It completes on app switch/background (observed by the owner) but may be cut short by a swipe-out. (`exitAction === "sync"` runs `triggerCommitAndSync` when `isDirty || isCommittedLocally`; `"disabled"` does nothing).
  - On swipe-out, Android terminates the process via SIGKILL in ~657ms (single measurement, Realme RMX3780) while a mobile commit takes ~1,884ms (desktop ~30ms is an estimate).
  - Even if a swipe-out cuts the commit short, `flushActiveEditor()` has already saved editor text to disk, and the Boot Engine commits and syncs the leftovers on next startup (observed recovery: commit `bc06072`).

---

## 4. Recommended Configuration Matrix

### A. Obsidian Git Settings
| Setting | Value | Architectural Purpose |
| :--- | :---: | :--- |
| **Auto pull on boot** | `OFF` (`false`) | Prevents premature pull before local commit. Companion handles boot. |
| **Auto backup interval (minutes)** | `0` (Disabled) | Eliminates redundant background timer loops. |
| **Auto backup after stopping file edits** | `OFF` (`false`) | Replaced by 1-tap FAB local commit and best-effort exit sentry. |
| **Pull before push** | `ON` (`true`) | Enforces Gold-Standard merge safety on manual syncs. |
| **Push on commit and sync** | `ON` (`disablePush: false`) | Ensures `commitAndSync` executes both commit and push. |
| **Sync method (`syncMethod`)** | `merge` | Commits local edits before pulling when `pullBeforePush` is ON. |

### B. GitSync Companion Settings
| Setting | Default | Range / Options | Description |
| :--- | :---: | :--- | :--- |
| **Show FAB on mobile** | `ON` | `true` / `false` | Displays draggable floating button on Android/iOS. |
| **Show FAB on desktop** | `OFF` | `true` / `false` | Displays floating button on macOS/Windows/Linux. |
| **Hold duration for full sync** | `650ms` | `400`–`1200ms` (step `50ms`) | Duration to hold FAB for full sync. Tap (< hold) is a local commit. |
| **Boot-time Gold-Standard sync** | `ON` | `true` / `false` | Toggle only; delay is a hard-coded `2000ms` `setTimeout` after `onLayoutReady`. Runs Commit 1st $\to$ Pull 2nd $\to$ Push 3rd (one `commitAndSync` call per load). |
| **Action on app exit / background** | `commit` | `commit` / `sync` / `disabled` | Best-effort local commit on app switch/background; boot sync recovers if swipe-out interrupts. |
| **Haptic feedback** | `ON` | `true` / `false` | Single buzz on tap; dual buzz on full sync (mobile touch). |

---

## 5. Technical Verification & Device Test Status

* **Syntax Check:** `node --check main.js` passed cleanly (0 syntax errors).
* **Device Test Status:** owner-tested on-device 2026-11-28 (not itemized). Desktop quit handler: registers via `tasks.add` with a 10s cap; not device-tested.
* **Dual Location Synchronization:**
  - Active Vault: `/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/`
  - Standalone Project: `/data/data/com.termux/files/home/projects/git-sync-companion/`
* **TypeScript Compilation:** Synchronized in `src/main.ts`, `src/settings.ts`, `src/types.ts` (`tsc --noEmit` passed).
