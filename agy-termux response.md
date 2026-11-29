
▾ Response after their work from your given prompt:

  Source examination reveals `bootSync` relies on a hardcoded 2000ms delay following layout readiness rather than a configurable interval. Documentation claims regarding boot timing require correction to match this actual execution flow. Neither proposal currently implements a sync
  timeout guard for the primary task queue, necessitating updates to address reliability gaps.

  Docs-only cleanup completed (no code edits, no commits, no restarts, and no new vault files; git --no-optional-locks status -s shows only the 4 docs modified alongside pre-existing  D "Work and Response.md" and ?? PROMPT.md).

  5. Boot Delay & obsidian-git Initialization

  • Vault /storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js:113-119 (grep -n -B2 -A12 "settings.bootSync"):
      • Schedule block (/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js:113-119): Inside this.app.workspace.onLayoutReady(...), calls window.setTimeout(() => this.runBootSync(), 2000) when this.settings.bootSync is true (2000ms is hard-coded,
      not a setting; bootSync is only a boolean toggle at /storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js:691-699).
      • Function called — runBootSync() (/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js:254-300): Silently returns if !this.settings.bootSync or !gitPlugin?.gitManager; runs pre-flight status() and canPush(); exits silently if clean & up to
      date; otherwise awaits this.triggerCommitAndSync("boot-sync").
  • obsidian-git runReadyGitAction (/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/obsidian-git/main.js:372-373):
      • runReadyGitAction(e) calls Li(this.plugin, async () => await this.plugin.isAllInitialized() ? e() : { status: "skipped", reason: "not-ready" }), where isAllInitialized() returns (this.gitReady || await this.init({ fromReload: !0 }), this.gitReady).
      • When !this.gitReady, it waits for init({ fromReload: true }) and runs e() if gitReady becomes true; if still unready afterwards (false), it skips silently by returning { status: "skipped", reason: "not-ready" } without throwing (init() itself shows UI notices/errors for
      missing-git/missing-repo).
  • Proposal Fixes: Fixed "at $t = 2.0\text{s}$ on app startup" in /storage/emulated/0/Documents/Obsidian/GIT_SYNC_ARCHITECTURE_PROPOSAL.md:74 and /storage/emulated/0/Documents/Obsidian/GIT_SYNC_COMPANION_PROPOSAL.md:28 (it runs ~2000ms after workspace.onLayoutReady, not fixed
  t=2.0s from launch), and fixed the unsupported "at $t \approx 0.5\text{s}$" claim for autoPullOnBoot in /storage/emulated/0/Documents/Obsidian/GIT_SYNC_COMPANION_PROPOSAL.md:20 (obsidian-git runs it directly inside onLayoutReady -> init() after checkRequirements() with no
  timer).

  6. Proposal Audit & Suspected Bugs (Not Fixed in Code)

  • Sync timeout guard: Neither proposal described one; the primary promiseQueue.addTask path in /storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js:203-218 has no timeout guard (waits on addTask callback and always clears isSyncing = false in
  finally; only the obsidian-git:push command fallback uses a 1500ms setTimeout). Documented in both proposals.
  • Hold-duration default/range: /storage/emulated/0/Documents/Obsidian/GIT_SYNC_COMPANION_PROPOSAL.md:127 matched main.js (650ms default, 400–1200ms; clarified step 50ms from .setLimits(400, 1200, 50)). /storage/emulated/0/Documents/Obsidian/GIT_SYNC_ARCHITECTURE_PROPOSAL.md:55
  omitted the 400–1200ms slider range/step and showFabOnDesktop: false, now aligned.
  • Airplane-mode end state: Neither proposal described it; in /storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js:226-246, if unpushed local commits remain (canPush() === true), triggerCommitAndSync ends 🔵 Blue (committed) (🟠 Orange if
  hasEditsDuringSync). Documented in both proposals.
  • Suspected bugs reported (code untouched):
      1. Clean-vault offline false-green (/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js:234-245): When canPush() is false and offline pull fails (NoNetworkError is caught inside obsidian-git Li(), so addTask resolves without throwing), the
      else branch calls showSuccessFeedback() (🟢 Green).
      2. triggerLocalCommit optimistic completion (/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js:144-176): Never sets this.isSyncing = true and unconditionally transitions to committed without inspecting returned { status }.
      3. runBootSync early return (/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js:257): Returns silently if !gitPlugin?.gitManager instead of letting runReadyGitAction -> isAllInitialized() initialize.


  7. Device Test Status & Append-Only Reports

  • Updated /storage/emulated/0/Documents/Obsidian/GIT_SYNC_ARCHITECTURE_PROPOSAL.md:10 and /storage/emulated/0/Documents/Obsidian/GIT_SYNC_COMPANION_PROPOSAL.md:9 to mark owner-tested on-device 2026-11-28 (not itemized), keeping desktop quit as "not device-tested; does not
  register via tasks", and removed pagehide from /storage/emulated/0/Documents/Obsidian/GIT_SYNC_ARCHITECTURE_PROPOSAL.md:70 (pagehide, ~300ms, and Two-Pillar now have 0 hits in both proposals; only explicit (Desktop ~30ms is an estimate) lines remain at lines 69, 19, 106).
  • Appended ### Follow-up (docs cleanup) to /storage/emulated/0/Documents/Obsidian/REPORT.md:768 (52 added, 0 deleted) and one owner-test line to /storage/emulated/0/Documents/Obsidian/TECHNICAL_CHANGE_REPORT.md:97 (1 added, 0 deleted).
