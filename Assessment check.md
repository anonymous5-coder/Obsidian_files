# Assessment Check: GitSync Companion — Obsidian Community Plugins Release & Submission

## 1. Distribution Overview (Android & Desktop)

There are three ways to distribute **GitSync Companion**:

* **Method A — Manual Installation (Available After Publishing Release Files):**
  * Download `main.js`, `manifest.json`, and `styles.css` from the GitHub Release.
  * Place them inside `.obsidian/plugins/git-sync-companion/`.
  * Enable the plugin in Obsidian. No Community Directory approval is required.
* **Method B — BRAT Beta Distribution (Pre-Listing Testing):**
  * Allows beta testers to install the plugin directly from the GitHub repository before official directory listing.
* **Method C — Official Obsidian Community Plugins Directory (Target Destination):**
  * Once approved, users on Android and desktop can open **Settings → Community plugins → Browse**, search for **GitSync Companion**, and select **Install → Enable** without manual file copying or Termux commands.

---

## 2. Live Repository & Readiness Audit (`anonymous5-coder/git-sync-companion` on `main`)

| Check / Requirement                                | Current Status | Details                                                             |
| :------------------------------------------------- | :------------- | :------------------------------------------------------------------ |
| Public GitHub repository                           | Complete       | Public and accessible on `main`                                     |
| Root `README.md`                                   | Complete       | Present in repository root (includes network disclosure)            |
| Root `LICENSE`                                     | Complete       | Present in repository root (MIT)                                    |
| Root `manifest.json`                               | Complete       | Present in repository root                                          |
| Plugin ID                                          | Complete       | `git-sync-companion` (no prohibited `obsidian` substring)           |
| Manifest version                                   | Complete       | `1.2.0`                                                             |
| `package.json` version                             | Complete       | `1.2.0`                                                             |
| `package-lock.json` top-level version              | Complete       | `1.2.0`                                                             |
| Minimum Obsidian version (`minAppVersion`)         | Complete       | Updated from `1.13.0` to `1.15.1` to match verified Android testing |
| Mobile support                                     | Complete       | `isDesktopOnly: false` (verified on Obsidian 1.15.1 Android)        |
| Manifest description                               | Complete       | Under 250 characters, ends with a period, contains no emoji         |
| Working tree & branch sync                         | Complete       | Working tree clean; `main` synchronized with `origin/main`          |
| Release workflow (`.github/workflows/release.yml`) | Complete       | Configured in repository                                            |

> **Note on `minAppVersion` (`1.15.1`):** Setting `minAppVersion` to `1.15.1` aligns the declared minimum with the oldest version confirmed working during Android testing. Versions `1.13.0`–`1.15.0` are not known to be incompatible, only untested.

---

## 3. Automated Build & Release Pipeline (`.github/workflows/release.yml`)

When a version tag (`1.2.0`) is pushed, the workflow automatically:
1. Installs dependencies via `npm ci`.
2. Validates that `manifest.json`, `package.json`, `package-lock.json`, and the release tag versions all match.
3. Runs TypeScript type-checking and builds the plugin.
4. Verifies build reproducibility by confirming the generated `main.js` matches the committed `main.js` (a key requirement for Obsidian's directory review).
5. Generates artifact attestations.
6. Creates a **draft** GitHub Release attaching `main.js`, `manifest.json`, and `styles.css`.

> **Workflow Reminder:** Because the workflow generates a **draft** release, manual publication on GitHub is required before submitting to the Community Directory so Obsidian can fetch downloadable release assets.

---

## 4. Phase Execution Status

* **Phase 1 — Release Readiness & Android Validation:** Complete
* **Phase 2 — Community Directory Submission & Review:** In Progress (Tag `1.2.0`, GitHub Release `1.2.0`, and directory submission are complete; the published-release review remains failed. The last recorded preview was against `e643823`, before WP1–WP5; no post-WP5 preview result is verified.)

| Phase 2 Milestone                                                  | Status                                                                                                                            |
| :----------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------- |
| Create and push exact Git tag `1.2.0`                              | Complete                                                                                                                          |
| Run automated release workflow for `1.2.0`                         | Complete (Draft release generated)                                                                                               |
| Manually publish GitHub Release `1.2.0`                            | Complete                                                                                                                          |
| Connect GitHub & submit repository in Obsidian Community Directory | Complete                                                                                                                          |
| Pass autonomous Obsidian review check for public directory listing | **Blocked / Pending** (Published release `1.2.0` still carries its earlier failed review. Latest `main` preview at `e643823` completed with warnings only and no blocking errors. The directory entry remains Draft; preview completion is not release acceptance or public listing approval.) |

---

## Official References

* [Obsidian Developer Docs — Submit your plugin](https://docs.obsidian.md/Plugins/Releasing/Submit+your+plugin)
* [Obsidian Developer Docs — Submission requirements for plugins](https://docs.obsidian.md/community-directory/submission-requirements-for-plugins)
* [Obsidian Developer Docs — Developer policies](https://docs.obsidian.md/community-directory/developer-policies)
* [Obsidian Developer Docs — Set up and claim your Community Directory profile](https://docs.obsidian.md/community-directory/set-up-and-claim)
* [Obsidian Community Directory](https://community.obsidian.md/)


---

## 5. Review Snapshot & Remediation Tracking — 3 December 2026

**Latest reviewed ref:** `main`  
**Latest preview commit:** `e64382396e0433685b7fefc2a9e8cff61a96f283`  
**Review state:** Completed — Source Code: Warning; Dependencies: Pass.  
**Blocking errors in this preview:** None.  
**Dependency vulnerability scan:** Pass — no vulnerable dependencies found.  
**Directory listing state:** Draft; not publicly visible.  
**Important distinction:** The latest preview result does not retroactively change the published release `1.2.0` review. The release dashboard still reports the earlier release-level failure. Do not describe the published release as accepted or the plugin as publicly listed.

### 5.1 Review findings and remediation status

The original findings below come from the completed dashboard preview review for `e643823` and were cross-checked against the source at that baseline. Work Package 1 has since been applied to `main`; the statuses below distinguish resolved findings from intentionally retained or deferred warnings. Warning groups overlap and must not be counted as independent defects.

| Finding | Classification | Assessment / safe direction |
| :--- | :--- | :--- |
| `builtin-modules` dependency in `package.json` and `package-lock.json` | **Resolved — Work Package 1** | Replaced with Node.js 20's native `node:module` `builtinModules`; preserved the previous package's exclusion of underscore-prefixed names, subpaths, and `sys`, plus sorting. Removed the dependency from both package manifests. `npm ci`, type-check, production build, and bundle verification passed in Actions run [47051001391](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47051001391). |
| Console logging in `src/main.ts` | **Source remediation complete; post-WP7 preview completed, source-review result not supplied** | Removed the eight informational `console.log` calls identified in the 9e9adea preview. Meaningful `console.warn` and `console.error` diagnostics remain. The user supplied the completed 3 December preview for exact commit `eedb4e52`; its dependency section says Pass/no vulnerable dependencies. The source-review outcome was not included, so do not claim this warning group cleared. |
| Unused catch bindings `e` and `vErr` | **Resolved — Work Package 1** | Converted all eight unused catch bindings to optional catch bindings (`catch {}`). The catch blocks remain empty and their best-effort semantics were not changed. The empty-catch behavior is still a separate Work Package 4 investigation. |
| Deprecated `setDynamicTooltip()` in `src/settings.ts` | **Resolved — Work Package 5** | Removed the deprecated call. Obsidian 1.13.1 introduced a persistent inline slider-value label, and the plugin's declared minimum is 1.15.1, so the tooltip is no longer needed. The 400–1200 ms range, 50 ms step, default fallback of 650 ms, and save callback remain unchanged. |
| `any`, unsafe calls/member access/assignments/returns around Obsidian Git and workspace APIs | **Source remediation complete; post-WP7 preview completed, source-review result not supplied** | WP2 isolated Obsidian Git runtime access behind the adapter. WP7 replaced the three workspace-event and two active-view `as any` casts with runtime-checked boundaries. `loadData()` is treated as `unknown`; the loaded value must be a non-array record, and each persisted setting plus FAB coordinates is validated. Source inspection confirms no `as any` remains in `src/main.ts`. The user supplied a completed 3 December preview against exact commit `eedb4e52`; the dependency scan passed, but the source-review findings were not supplied. Therefore source-warning clearance remains unconfirmed. The installed Obsidian Git version on the user's device remains unverified. |
| Promise rejection reason is not guaranteed to be an `Error` | **Source remediation complete; post-WP7 preview completed, source-review result not supplied** | The Obsidian Git adapter catches the enqueue-time thrown value as `unknown` and rejects with the original value when it is already an `Error`, otherwise wrapping its message in a new `Error`. The failure is still propagated; it is not swallowed and queue completion semantics are unchanged. Source commit: `34d272c78443a11723c9d6649d074978ffbac4cc`. The supplied preview confirms dependency scan Pass, but does not include the source-review result; warning clearance remains unconfirmed. |
| Promise returned where a void callback is expected; unhandled/fire-and-forget promise warnings | **Resolved for audited call sites — Work Package 3 complete** | WP3 adds `runDetachedTask()` as a single rejection boundary for asynchronous work started by callbacks that do not consume returned promises. It catches both synchronous throws and asynchronous rejections, logs the operation context, and shows a Notice for user-initiated commands, FAB actions, settings saves, and position persistence. Applied to sync/local-commit commands, Obsidian Git refs/head events, document visibility lifecycle, Boot Sync timer, FAB touch/mouse actions, FAB position/settings persistence, and all six settings controls. The visibility listener and `onLayoutReady` callback are now synchronous wrappers; the Boot Sync timeout is tracked and cleared on unload. The quit path still passes `runQuitWork` to Obsidian `Tasks.add()` (which accepts a Promise-returning task); the fallback path is explicitly rejection-handled. The 10-second quit race, 2-second Boot Sync delay, source labels, and action-selection conditions are unchanged. `saveSettings()` still rejects on storage failure; the callback boundary now reports it rather than swallowing it, and mobile/desktop FAB reinitialization still occurs only after a successful save. CI passed in run [47052744991](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47052744991). No Android runtime regression test or new directory preview review has been performed. |
| Empty catch blocks | **Resolved — Work Package 4** | Audited all eight empty catches in `src/main.ts`. Active-editor save failures now propagate to the existing operation/callback error boundaries instead of allowing Git work to continue silently. A failed `canPush()` check after a no-op local commit is now an unknown result, not a confirmed negative; user-initiated attempts receive a Notice. The post-sync `canPush()` fallback logs verification failure. Boot Sync records status/preflight failures and still attempts Obsidian Git's configured queued sync rather than incorrectly concluding that nothing needs syncing. A refs-change verification failure now logs and returns without displaying success. The two vibration catches remain intentionally non-fatal and now document that haptics are optional. No Git operation sequencing, queue, lifecycle timing, or FAB action was changed. Implementation commit: `236b3e5821749383ec79eadaa17cea810713bcef`; CI run [47053242008](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47053242008) passed all steps, including type-check, production build, generated-bundle commit, and bundle consistency. |
| Legacy `PluginSettingTab.display()` without `getSettingDefinitions()` | **Resolved — Work Package 5** | Replaced the imperative `display()` tab with Obsidian's declarative `getSettingDefinitions()` API. Official Obsidian documentation marks the API as available since 1.13.0; the plugin minimum is 1.15.1 and the locked `obsidian` type package is 1.14.4, whose declarations include the API. All six existing settings retain their names, descriptions, controls, defaults, and callback behavior through declarative render definitions. The definitions are now indexed by Obsidian settings search. The old `display()` method was removed; no minimum-version increase was needed. |
| CSS `!important` declarations in `styles.css` | **Resolved — Work Package 5; visual device test pending** | Removed all `!important` declarations and replaced the state selectors with scoped compound selectors such as `.gitsync-fab.gitsync-fab-holding` and `.gitsync-fab.gitsync-fab-success`. The holding selector has the same specificity as `.gitsync-fab:active` and appears later in the stylesheet, preserving the hold transform override without `!important`. Dirty, committed, syncing, and success states use the base FAB class plus their state class. CSS was inspected after the change; visual verification across Android/desktop themes remains unperformed. |

### 5.2 Behavioral invariants — do not regress

The following are acceptance constraints for any later remediation. They are not optional cleanup targets:

1. **Obsidian Git remains the Git-operation owner.** Companion continues to invoke Obsidian Git's queued actions; it must not implement a parallel Git engine.
2. **Preserve operation sequencing.** Do not change the configured `commitAndSync` action, queue serialization, remote handling, conflict behavior, authentication, or Obsidian Git sync-method settings.
3. **Preserve the two FAB actions.** Short tap performs local commit only; hold performs the full queued commit-and-sync action. Dragging only repositions the FAB.
4. **Preserve source flags and semantics.** Keep the distinctions among manual/FAB, lifecycle-exit, desktop-quit, and boot-sync calls, including `fromAuto` and `fromAutoBackup` behavior.
5. **Preserve state correctness.** Do not mark a remote sync successful unless the returned result confirms it. Preserve dirty/committed/syncing/success transitions and edits-during-sync protection.
6. **Preserve Boot Sync preflight and timing.** Keep the current startup delay and checks unless separately justified and tested. Do not create a duplicate sync path.
7. **Preserve best-effort lifecycle behavior.** Android may terminate the app before background/quit work finishes; never claim guaranteed completion. Keep current timeout and error containment.
8. **Preserve settings and persisted compatibility.** Retain all existing settings, defaults, migration from prior setting names, and stored FAB position.
9. **Do not infer that scanner warnings are vulnerabilities.** The latest dependency scan passed. Lint warnings require engineering assessment, not automatic code changes.

### 5.3 Controlled remediation plan

**Status: Work Packages 0–5 complete; WP6 baseline verification complete; WP7 source remediation, CI, and post-WP7 branch preview complete. The supplied post-WP7 preview confirms dependency scan Pass; its source-review findings were not included, and current-build runtime regression remains pending.**

| Order | Work package | Scope | Required evidence / exit gate |
| :---: | :--- | :--- | :--- |
| 0 | Freeze baseline | **Complete** | Captured preview baseline `e643823`; verified live `main` before editing. Current post-work baseline is recorded in §5.6. |
| 1 | Safe mechanical cleanup | **Complete with documented deferrals** | Implementation commit `8be0ef3a3b7cd59b10ff62f191ae1ab273c5fa02`; Actions-generated bundle commit `dab93cbfac7b3d1ccb8b3918f1f6955942451642` (current `main` head). Removed `builtin-modules` using an equivalent Node.js 20 built-in module filter; removed its package/lock entries; converted eight unused catch bindings to `catch {}`. Retained eight operational logs. CI run [47051001391](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47051001391) passed all steps, including `npm ci`, TypeScript checking, production build, and committed-bundle verification. |
| 2 | Obsidian Git adapter and type boundary | **Complete** | Added `src/obsidianGitAdapter.ts`; routed local commit, commit-and-sync, Boot Sync status/preflight, and refs-change `canPush()` checks through runtime-validated `unknown` boundaries. Preserved the queue and action calls, options, source flags, and success-state rules. Commits: adapter `eacc641640409947febc6415569a87605a44f3f9`; integration `35ebf919a991620d60ef34a219a2de81142b0901`; TypeScript narrowing correction `3153506e463140ee5f0a78f3da4918fce10ca8be`; final source-boundary note `c6af318c061548b3dd7101f76ed092b679fc8bfa`. The final build run [47051999580](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47051999580) passed dependency installation, TypeScript type-check, production build, bundle upload, generated-bundle commit, and committed-bundle verification. Generated bundle commit: `bbab901d74b69d1f09cb08df258b68a9a4b2b022`. Android runtime regression tests were not rerun. |
| 3 | Async lifecycle and callback audit | **Complete** | Added `runDetachedTask()` and applied it to detached command, event, visibility, timer, FAB, and settings callbacks. Preserved the 10-second quit wait and 2-second Boot Sync delay; tracked and cleared the Boot Sync timer on unload. Settings-save failures remain rejected by `saveSettings()` and are now reported at the detached callback boundary. CI run [47052744991](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47052744991) passed TypeScript checking, production build, generated-bundle commit, and bundle consistency. Generated bundle commit: `8588f3e6a1ace2f5c0f1571ab1c6bd6bcd0144d2`. Android runtime regression tests were not rerun. |
| 4 | Empty-catch audit | **Complete** | Audited all eight empty catches in `src/main.ts`; removed silent suppression for editor-save failures, made uncertain Git status checks explicit, prevented refs-check errors from falling through to success UI, and documented optional haptic failures. Source commit: `236b3e5821749383ec79eadaa17cea810713bcef`. Actions run [47053242008](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47053242008) completed successfully. Workflow-generated bundle commit: `cdcb8327ccee6ce7ed1538d1f5c380d609eb9cb3`. |
| 5 | Optional settings/CSS modernization | **Complete** | Migrated all six settings to declarative `getSettingDefinitions()` render definitions; retained their names, descriptions, controls, defaults, and existing `runDetachedTask` save/error handling. Explicitly typed the return as `SettingDefinitionItem[]`. Removed deprecated `setDynamicTooltip()` because the supported Obsidian API displays slider values inline. Removed all CSS `!important` declarations using scoped compound selectors. Commits: settings migration `9f2f89dc09b19414ed4f9dd095d92ceac46acbe5`, CSS `1219119f4f0a5343172bdd636c622d0efa1996ec`, settings type correction `170beb5a1d0bbaa18267cfa91266b8479e8055bf`. Final Actions run [47053773046](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47053773046) passed all steps. Generated bundle commit: `9e9adea8c74742a97a356ffab8e7ba6372bea4b9`. Android/desktop visual regression checks remain pending. |
| 6 | Verification and review | **Partially complete — remote checks and fresh preview completed; device regression gates pending** | WP6 was separately authorized on 3 December 2026. Re-fetched main and confirmed head 9e9adea8c74742a97a356ffab8e7ba6372bea4b9. Actions run [47053773046](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47053773046) has a completed successful verify job: version validation, npm ci, TypeScript, production build, bundle upload, generated-bundle commit, and bundle consistency all passed. The user supplied a fresh Community Directory branch preview dated 3 December 2026 against exact commit 9e9adea; it completed with source-code warnings and dependency scan Pass (no vulnerable dependencies). Residual warning groups are listed in §5.8. The dashboard still says the directory entry is Draft and that the latest release failed one or more automated checks. Current main contains WP5 declarative settings/CSS changes; published tag/release 1.2.0 still contains the older settings/CSS implementation and must not be represented as equivalent to current main. Static source review of Boot Sync, FAB, and exit/background paths is recorded in §5.8; Android/desktop runtime and visual regression checks remain pending. No tag, release asset, or publication was changed. |
| 7 | Residual preview-warning remediation | **Source remediation, CI, and post-WP7 preview complete; source-review outcome not supplied** | WP7 was authorized on 3 December 2026. Source commits: adapter rejection normalization `34d272c78443a11723c9d6649d074978ffbac4cc`; workspace event, active-view, settings validation, and log remediation `58d840b5faeae35330d74179b9cf1b88394a8d62`; final generated bundle/current `main` head `eedb4e52ae55c9d548a595911f53c769352568cc`. Actions run [47062630882](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47062630882) passed all verification steps. The user supplied a completed 3 December 2026 branch preview against exact commit `eedb4e52`. The supplied Dependencies section reports Pass and no vulnerable dependencies. No source-review result or source warning list was included in the supplied excerpt; do not infer that source warnings cleared. No runtime regression testing, release/tag change, or publication was performed. |

### 5.4 Required regression verification

The following Android behaviors were previously reported by the user as passing on Obsidian 1.15.1 with Obsidian Git installed. They were **not rerun for Work Package 1, Work Package 2, or Work Package 3**. WP1–WP3 passed their applicable automated CI checks, but no device-regression test was performed for these packages. Re-run these checks after behavior-sensitive changes:

- Offline local commit.
- Full remote sync.
- App switch/background lifecycle handling.
- Boot Sync.
- GitHub unavailable/error handling.
- Obsidian Git compatibility and missing/incompatible API handling.

Also verify desktop quit handling if it is included in the changed code. These are prior user-reported successful tests, not tests independently executed by this assessment. They were **not rerun for Work Package 4 or Work Package 5**. WP4 and WP5 automated CI passed, but no Android runtime test was performed. WP5 also changes the settings rendering and FAB CSS, so verify settings search, all six controls, persisted values after reload, and FAB idle/dirty/committed/syncing/success/holding states on Android and desktop before treating visual compatibility as confirmed. Any future test result must be recorded as **user-tested**, **automated**, or **not tested**; do not imply tests were run when they were not.

### 5.5 Assessment maintenance, execution and release controls

**Assessment maintenance workflow for current and future agents:** Treat this file as the durable project handoff. After each authorized work package, fetch the latest file and revise the relevant existing status rows, findings, SHAs, and handoff instructions **in place**. Update or consolidate superseded text instead of appending repeated progress logs or duplicate sections. Add a new section only when durable information cannot fit cleanly into the existing structure. Preserve concise evidence (commit IDs, workflow run links, test status, and unresolved decisions). Re-fetch the file after writing to verify the saved result. Read this file before continuing after a context or quota interruption, then verify the live repository state rather than assuming recorded SHAs are still current.


- Repository: `anonymous5-coder/git-sync-companion`.
- Continue on existing `main`; **do not create another branch**.
- Work Packages 1–5 were separately authorized and completed on the existing main branch. WP6 was separately authorized and completed for remote verification and the baseline preview. WP7 was separately authorized; source remediation and automated CI are complete, while the fresh post-WP7 dashboard preview remains pending. Device checks require actual Obsidian runtimes.
- Complete and review the plan before implementing each separately authorized work package. Use small, reviewable commits and inspect each diff.
- Do not modify the published `1.2.0` tag or release assets in place. Any future release correction requires a separately approved version/tag/release procedure.
- Keep the Community Directory entry in Draft until the published release is eligible and the user explicitly authorizes publication.
- If quota or context limits interrupt work, the next agent must read this file first, fetch the live repository state again, compare it with this recorded baseline, and continue only from verified current state. Do not assume that this file's recorded SHAs remain current after later changes.

### 5.6 Baseline file references

| File | Current `main` blob SHA at assessment time |
| :--- | :--- |
| `src/main.ts` | `9eaa0ae73575bfaf82e9ea38beb9bf67a39739fe` |
| `src/obsidianGitAdapter.ts` | `c00396f8d749fe580055273c02eb8f91d009168d` |
| `src/settings.ts` | `7e4d0acd3515498033f52eade3a43385819a294e` |
| `src/types.ts` | `109f2971ad3fce060a9875f0031ed45b9c59b8f1` |
| `manifest.json` | `467e787ff4b247e6e517bf091f7dcf68709485f9` |
| `package.json` | `f00df252882ee74490847725af69947c1032ce78` |
| `styles.css` | `8eae237fdd68734f9a5e755a1e74aa71df5d45ce` |
| `esbuild.config.mjs` | `c99d75f496279a5a17fd7465ada553337021193b` |
| `package-lock.json` | `ae6e468874f841ad7ce40695f14e56ca4f3a1de2` |
| `main.js` | `d916717201fca58a4774368cc1e5ba072dac0db2` |

### 5.7 Work Package 6 — final verification status (3 December 2026)

**Remote repository and CI verification: complete.**

- Re-fetched current plugin files from main. The branch remains on the existing main branch; latest head is generated-bundle commit 9e9adea8c74742a97a356ffab8e7ba6372bea4b9.
- Re-fetched the published 1.2.0 tag files. Both main and tag manifest versions report 1.2.0, but the contents are not the same release payload:
  - Main manifest blob: 467e787ff4b247e6e517bf091f7dcf68709485f9; tag manifest blob: 8fcc8f0c62642d9fa8cdc0673290431a26fa09f5. Their descriptions differ.
  - Main bundle blob: b08004913c7fad34042c6369241ad23ea2d211ce (36,815 characters); tag bundle blob: 3fc9b360d51f5f88a2518d3d0b382b5b617821f1 (31,100 characters). Current main contains declarative getSettingDefinitions(); tag bundle still contains imperative display().
  - Main CSS blob: 8eae237fdd68734f9a5e755a1e74aa71df5d45ce; tag CSS blob: 90970503b9893ede12009881d5172aef58972516. Tag CSS still contains !important declarations; current main does not.
  - package-lock.json blob is unchanged: ae6e468874f841ad7ce40695f14e56ca4f3a1de2.
- GitHub Actions run [47053773046](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47053773046) was inspected at job/step level. Its verify job completed successfully. Version validation, locked dependency installation, TypeScript type-check, production build, bundle artifact upload, generated-bundle commit, and generated/committed bundle consistency all succeeded.
- Workflow-run lookup by commit SHA returned no run record; the direct run/job inspection above is the evidence used.
- **Release consequence:** published tag/release 1.2.0 does not include WP5 settings/CSS changes, even though current main does. Do not claim release assets match current main. No release/tag was altered.

**Outstanding gates — not performed in this session:**

1. Fresh Review branch preview against exact commit 9e9adea8c74742a97a356ffab8e7ba6372bea4b9 is complete (user-supplied dashboard snapshot, 3 December 2026). WP7 has since remediated those source expressions and passed CI; obtain a new preview against `eedb4e52ae55c9d548a595911f53c769352568cc` before claiming the warning groups cleared. Do not treat scanner warnings as vulnerabilities or suppress them without preserving behavior. The directory entry remains Draft; preview completion is not publication. The published-release review remains a separate failed review.
2. On Android, install/test the current development build or an appropriately versioned release candidate and verify all previously listed regressions, plus settings search, all six controls, persistence after reload, slider value display, and FAB idle/dirty/committed/syncing/success/holding states.
3. On desktop, verify settings rendering/search, persistence, FAB visibility/interaction, and relevant quit behavior.
4. Do not use the currently published 1.2.0 release to claim WP5 behavior is installed; its assets are demonstrably older. Any new version/tag/release or publication requires separate explicit authorization.

Official Obsidian guidance confirms that a preview scan can target a branch, tag, or commit SHA without creating a release; warnings do not block submission, but errors do. A release is reviewed separately, and a failed release review is addressed through a new versioned release rather than silently rewriting the old one. See the [preview/review instructions](https://docs.obsidian.md/community-directory/manage-entry) and [submission workflow](https://docs.obsidian.md/Plugins/Releasing/Submit%20your%20plugin).

### 5.8 Fresh branch preview and source-level behavioral audit — 3 December 2026

**Preview evidence supplied by the user**
- Dashboard snapshot: 3 December 2026, 07:10:57 UTC.
- Ref: `main`; reviewed commit: `9e9adea8c74742a97a356ffab8e7ba6372bea4b9`.
- Preview status: Completed.
- Source review: warning findings only in the captured preview; no blocking source error is shown in this preview result.
- Dependencies: Pass — no vulnerable dependencies found.
- The same dashboard page still displays the warning that the latest *release* failed one or more automated checks and states that the Community Directory entry is Draft and not publicly visible. Do not conflate preview status with release acceptance or publication.

**Residual source warning groups in the fresh preview**
1. Avoid unnecessary console logging — `src/main.ts` lines 52, 104, 107, 245, 319, 433, 454, 829.
2. Unsafe values passed into typed parameters — `src/main.ts` lines 83, 88, 93.
3. Unsafe call of an error/any-typed value — `src/main.ts` lines 83, 199.
4. Unexpected `any` — `src/main.ts` lines 83, 88, 93, 198, 199.
5. Unsafe member access — `src/main.ts` lines 83, 198, 199, 811–819.
6. Unsafe assignment — `src/main.ts` lines 809, 819, 821.
7. Promise rejection reason is not guaranteed to be an `Error` — `src/obsidianGitAdapter.ts` line 128.

These are scanner/lint warnings, not evidence of vulnerable dependencies. Several warning groups overlap at the same source expressions. Remediation, if separately authorized, must use typed runtime guards and preserve error propagation; do not replace unknown values with unchecked casts or silently swallow failures. Retain meaningful `console.warn`/`console.error` diagnostics. Consider removing only genuinely unnecessary informational logs after checking their operational value.

**Source-level behavioral audit of current main**
- **Boot Sync:** `onLayoutReady` initializes the FAB and schedules Boot Sync after 2,000 ms when enabled. `runBootSync()` checks repository status and pending pushes, returns early only when preflight confirms there is nothing to do, and attempts the same queued `commitAndSync` action when work exists or preflight is incomplete. No second Git engine or duplicate sync path was introduced.
- **FAB:** Touch and mouse handlers preserve short tap = local commit, hold = full queued sync, and drag = reposition/persist. The configured hold duration remains in use; the default fallback is 650 ms. The state renderer retains idle, dirty, committed, syncing, and success states.
- **Background/exit:** The hidden-visibility handler flushes the active Markdown view and then follows `exitAction` (`commit`, `sync`, or no Git action). Desktop quit retains the 10-second best-effort wait and uses the Obsidian quit task API when available. Android process termination can still interrupt background work; completion is not guaranteed.
- **Git ownership:** Commit and commit-and-sync actions continue through `ObsidianGitAdapter` and the Obsidian Git queue. The Companion does not create an independent Git operation path.

**Runtime verification status**
The above is static source inspection only. It does not prove the event callbacks, timers, touch/mouse gestures, settings rendering, storage persistence, Obsidian Git internal APIs, or Android background lifecycle work at runtime. The user-reported earlier Android tests remain historical evidence only. The following are still **not tested for the current 9e9adea build**:
- Android: startup/Boot Sync (clean vault, uncommitted changes, unpushed commits, unavailable GitHub, preflight failure); FAB tap/hold/drag and all visual states; hidden/background/exit behavior for each exitAction; offline local commit; full remote sync; settings search, all six controls, and persisted values after restart.
- Desktop: settings search/rendering and persistence; mouse FAB tap/hold/drag and state rendering; quit handling for each exitAction.
- Compatibility: missing/inactive Obsidian Git and incompatible internal API behavior on the user's installed Obsidian Git version.

**Actions evidence**
GitHub Actions run [47053773046](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47053773046), job `verify`, was inspected at step level and completed successfully. Version validation, `npm ci`, TypeScript type-check, production build, bundle upload, generated-bundle commit, and generated/committed bundle consistency all passed. This is the recorded validation/build workflow result; it is not a new run of the tag-triggered release workflow and does not constitute device regression testing.

### 5.9 Work Package 7 — residual preview-warning remediation and next-stage test route

**Authorization and status:** WP7 was authorized on 3 December 2026. Source remediation, automated CI verification, and the post-WP7 Community Plugin branch preview are complete. The preview excerpt supplied by the user confirms dependency scan Pass/no vulnerable dependencies; source-review findings were not supplied, so source-warning clearance is unconfirmed.

**Implementation, automated verification, and post-WP7 preview — completed 3 December 2026; source-review outcome incomplete**
- `src/obsidianGitAdapter.ts` blob: `c00396f8d749fe580055273c02eb8f91d009168d`; enqueue-time exceptions are normalized to `Error` objects without swallowing them.
- `src/main.ts` blob: `9eaa0ae73575bfaf82e9ea38beb9bf67a39739fe`. Workspace event registration uses a narrow runtime-checked boundary; active Markdown view saving uses a runtime guard; persisted settings are loaded as `unknown` and validated field by field; all eight informational `console.log` calls from the preview baseline were removed, while warnings/errors remain.
- Generated `main.js` blob: `d916717201fca58a4774368cc1e5ba072dac0db2`, 37,954 characters. The generated bundle contains the new guards/settings validation/error normalization and has no `as any` or `console.log` marker.
- Source commits: `34d272c78443a11723c9d6649d074978ffbac4cc` and `58d840b5faeae35330d74179b9cf1b88394a8d62`. Final generated-bundle commit/current `main` head: `eedb4e52ae55c9d548a595911f53c769352568cc`.
- Actions run [47062630882](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47062630882) completed successfully. All verify steps passed: package/manifest version validation, `npm ci`, TypeScript type-check, production build, artifact upload, generated-bundle commit, and bundle consistency.
- Post-WP7 preview: Completed on 3 December 2026 for `main` at `eedb4e52ae55c9d548a595911f53c769352568cc`. The supplied Dependencies section reports Pass/no vulnerable dependencies. The source-review findings were not included, so source-warning clearance is not confirmed.
- No Android/desktop runtime tests, release/tag changes, or Community Directory publication were performed.

**Implemented scope and verification gate**
1. **Workspace event boundaries — implemented:** replaced the three `as any` casts used for the editor-change and Obsidian Git workspace events with a narrowly typed event-registration boundary. The exact event names, callbacks, registration lifetime, and callback behavior remain unchanged.
2. **Active Markdown view — implemented:** replaced the two `as any` casts around the active view's optional save operation with an explicit runtime guard for the callable save method; the save is still awaited before Git actions.
3. **Persisted settings — implemented:** `loadData()` is treated as untrusted `unknown`; the value must be a non-array record; all six settings and FAB position are validated; defaults and the existing v1.1.0 migrations for `autoSyncOnExit` and `bootAutoRecovery` are retained. Invalid/missing fields fall back independently to defaults.
4. **Adapter rejection boundary — implemented:** synchronous exceptions thrown while enqueueing are rejected as an `Error`; non-`Error` thrown values are wrapped while retaining a useful message. Failures are not swallowed and queue completion semantics are unchanged.
5. **Logging review — implemented:** removed the eight informational `console.log` calls identified by the baseline preview. Meaningful `console.warn` and `console.error` paths remain; no replacement logging noise was introduced.
6. **Verification — preview completed; source-review result not supplied:** the complete source changes were inspected; Actions run [47062630882](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47062630882) passed all verification steps; generated `main.js` is committed and matches the build. The user supplied a completed 3 December branch preview against exact `main` head `eedb4e52ae55c9d548a595911f53c769352568cc`; the supplied Dependencies section reports Pass/no vulnerable dependencies. The source-review section/findings were not included, so scanner clearance for source warnings remains unknown. Reconcile any reported findings by underlying source expressions, not raw count; document any warning that cannot safely be resolved rather than suppressing it.

**Explicit non-goals and invariants**
- No change to Obsidian Git ownership, queue ordering, action calls/options, sync semantics, Boot Sync timing/preflight, FAB tap/hold/drag behavior, exit/background behavior, settings defaults/migrations, or state transitions.
- No unchecked `any` casts, blanket lint suppressions, silent catches, or false success states.
- No new branch; work continues on the existing `main`.
- No release/tag/asset mutation or Community Directory publication.
- No Android/desktop regression test is claimed or performed by WP7.

**Planned distribution and regression sequence after WP7**
1. WP7 source remediation, automated verification, and the post-WP7 branch preview are complete. Dependency scan Pass is confirmed from the supplied excerpt; source-review outcome remains unconfirmed because that section was not supplied.
2. Install the exact candidate files from the verified `main` build (`main.js`, `manifest.json`, and `styles.css`) into a **disposable** Obsidian test vault under `.obsidian/plugins/git-sync-companion/`; enable the plugin and test the current candidate. This manual installation does not require a public release or Community Directory approval. Do not use the user's only production vault or a remote repository that contains valuable data.
3. Complete Android and desktop regression checks and record each result as user-tested, automated, or not tested. Include settings search/rendering and persistence, FAB tap/hold/drag and states, Boot Sync, offline local commit, full remote sync, background/exit handling, GitHub-unavailable handling, and missing/incompatible Obsidian Git behavior.
4. Only after the candidate passes those checks, separately authorize a versioned release procedure. Create a new version/tag/release candidate rather than rewriting published 1.2.0; run the tag-triggered release workflow and review the release itself.
5. Publish the Community Directory entry only after the release review is acceptable and the user explicitly authorizes publication.

**Release/testing distinction:** a branch preview can review a branch or commit without creating a release. A public release and directory listing are distribution steps, not prerequisites for installing the candidate manually in a disposable vault. The published 1.2.0 assets are stale relative to current `main` and must not be used to validate WP5/WP7 changes.
**Assessment updated:** 3 December 2026  
**Assessment scope:** Review snapshot, Work Packages 1–5 implementation and CI verification, WP6 remote verification and baseline preview, WP7 source remediation, CI and post-WP7 preview (dependency scan Pass; source-review result not supplied), and outstanding device gates.