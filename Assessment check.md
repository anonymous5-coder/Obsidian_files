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
| Working tree & branch sync                         | Last recorded complete | Current plugin `main` head verified as `18ef1892f3ffd0de6d73dfde3d23cf599fca4271`; no new branch used |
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
* **Phase 2 — Community Directory Submission & Review:** In Progress (Published tag/release `1.2.0` and directory submission exist; its release-level automated review remains failed. The current `main` branch preview for exact head `18ef1892f3ffd0de6d73dfde3d23cf599fca4271` has now passed with zero source-review errors, warnings, or recommendations and a passing dependency scan. This does not clear the old release review; the directory entry remains Draft. The user has installed the corrected `main.js`. Release workflow and release review are explicitly pending and have not been authorized to start.)

| Phase 2 Milestone                                                  | Status                                                                                                                            |
| :----------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------- |
| Create and push exact Git tag `1.2.0`                              | Complete                                                                                                                          |
| Run automated release workflow for `1.2.0`                         | Complete (Draft release generated)                                                                                               |
| Manually publish GitHub Release `1.2.0`                            | Complete                                                                                                                          |
| Connect GitHub & submit repository in Obsidian Community Directory | Complete                                                                                                                          |
| Pass autonomous Obsidian review check for public directory listing | **Blocked / Pending** (Published release `1.2.0` still carries its earlier failed review. Current `main` preview at `eedb4e52` passed with zero errors, warnings, and recommendations; dependency scan passed. Runtime regression and a new release-level review remain outstanding. The directory entry remains Draft; branch-preview success is not release acceptance or public listing approval.) |

---

## Official References

* [Obsidian Developer Docs — Submit your plugin](https://docs.obsidian.md/Plugins/Releasing/Submit+your+plugin)
* [Obsidian Developer Docs — Submission requirements for plugins](https://docs.obsidian.md/community-directory/submission-requirements-for-plugins)
* [Obsidian Developer Docs — Developer policies](https://docs.obsidian.md/community-directory/developer-policies)
* [Obsidian Developer Docs — Set up and claim your Community Directory profile](https://docs.obsidian.md/community-directory/set-up-and-claim)
* [Obsidian Community Directory](https://community.obsidian.md/)


---

## 5. Review Snapshot & Remediation Tracking — 4 December 2026

**Latest reviewed ref:** `main`  
**Latest preview commit:** `eedb4e52ae55c9d548a595911f53c769352568cc`  
**Review state:** Completed — Source Code: Pass (zero errors, warnings, or recommendations, as confirmed by the user); Dependencies: Pass (no vulnerable dependencies).  
**Directory listing state:** Draft; not publicly visible.  
**Important distinction:** This successful branch preview does not retroactively change the published release `1.2.0` review. The old release dashboard still reports its earlier release-level failure. Do not describe the published release as accepted or the plugin as publicly listed.

### 5.1 Review findings and remediation status

The original findings below come from the completed dashboard preview review for `e643823` and were cross-checked against the source at that baseline. Work Packages 1–7 subsequently remediated the reviewed source expressions. The latest preview for `main` at `eedb4e52` is confirmed by the user to have zero source-review errors, warnings, or recommendations; the dependency scan also passed. Warning groups in the original baseline overlapped and must not be counted as independent defects.

| Finding | Classification | Assessment / safe direction |
| :--- | :--- | :--- |
| `builtin-modules` dependency in `package.json` and `package-lock.json` | **Resolved — Work Package 1** | Replaced with Node.js 20's native `node:module` `builtinModules`; preserved the previous package's exclusion of underscore-prefixed names, subpaths, and `sys`, plus sorting. Removed the dependency from both package manifests. `npm ci`, type-check, production build, and bundle verification passed in Actions run [47051001391](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47051001391). |
| Console logging in `src/main.ts` | **Cleared by post-WP7 main preview** | Removed the eight informational `console.log` calls identified in the 9e9adea preview. Meaningful `console.warn` and `console.error` diagnostics remain. The user confirmed that the completed preview for exact commit `eedb4e52` showed zero source-review errors, warnings, or recommendations; the dependency scan also passed. |
| Unused catch bindings `e` and `vErr` | **Resolved — Work Package 1** | Converted all eight unused catch bindings to optional catch bindings (`catch {}`). The catch blocks remain empty and their best-effort semantics were not changed. The empty-catch behavior is still a separate Work Package 4 investigation. |
| Deprecated `setDynamicTooltip()` in `src/settings.ts` | **Resolved — Work Package 5** | Removed the deprecated call. Obsidian 1.13.1 introduced a persistent inline slider-value label, and the plugin's declared minimum is 1.15.1, so the tooltip is no longer needed. The 400–1200 ms range, 50 ms step, default fallback of 650 ms, and save callback remain unchanged. |
| `any`, unsafe calls/member access/assignments/returns around Obsidian Git and workspace APIs | **Source remediation complete; post-WP7 preview clear** | WP2 isolated Obsidian Git runtime access behind the adapter. WP7 replaced the three workspace-event and two active-view `as any` casts with runtime-checked boundaries. `loadData()` is treated as `unknown`; the loaded value must be a non-array record, and each persisted setting plus FAB coordinates is validated. Source inspection confirms no `as any` remains in `src/main.ts`. The user confirmed that the completed preview against exact commit `eedb4e52` showed zero source-review errors, warnings, or recommendations; the dependency scan passed. Runtime compatibility was separately checked against the user's installed Obsidian Git 2.43.0 source; required adapter APIs are present, although this static/API check is not a substitute for behavioral regression tests. |
| Promise rejection reason is not guaranteed to be an `Error` | **Source remediation complete; post-WP7 preview clear** | The Obsidian Git adapter catches the enqueue-time thrown value as `unknown` and rejects with the original value when it is already an `Error`, otherwise wrapping its message in a new `Error`. The failure is still propagated; it is not swallowed and queue completion semantics are unchanged. Source commit: `34d272c78443a11723c9d6649d074978ffbac4cc`. The user confirmed zero source-review errors, warnings, or recommendations in the supplied preview; dependency scan also passed. |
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

**Status: WP1–WP7 complete; follow-on Boot Sync status-shape correction committed; exact current head `18ef1892f3ffd0de6d73dfde3d23cf599fca4271` passed Obsidian branch preview with zero errors, warnings, or recommendations and passing dependency scan; corrected `main.js` installed. The user reports all behavioral tests passed. Two concerns remain under assessment, not fixed: (1) dirty-vault Boot Sync completes and displays green success feedback, but the FAB does not maintain the expected purple rotating indicator; source review identifies a plausible stale-success-timer/state race. (2) Git operations feel slow; historical 47–56-second pushes are stale, but Obsidian Git 2.44.0 includes mobile filesystem performance optimizations absent from installed 2.43.0. Old logs have vanished/are stale and are not current evidence. No Companion source changes have been made for these concerns. The release workflow and release review remain explicitly deferred; do not start them without later authorization. Publication remains on hold.**

| Order | Work package | Scope | Required evidence / exit gate |
| :---: | :--- | :--- | :--- |
| 0 | Freeze baseline | **Complete** | Captured preview baseline `e643823`; verified live `main` before editing. Current post-work baseline is recorded in §5.6. |
| 1 | Safe mechanical cleanup | **Complete with documented deferrals** | Implementation commit `8be0ef3a3b7cd59b10ff62f191ae1ab273c5fa02`; Actions-generated bundle commit `dab93cbfac7b3d1ccb8b3918f1f6955942451642` (current `main` head). Removed `builtin-modules` using an equivalent Node.js 20 built-in module filter; removed its package/lock entries; converted eight unused catch bindings to `catch {}`. Retained eight operational logs. CI run [47051001391](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47051001391) passed all steps, including `npm ci`, TypeScript checking, production build, and committed-bundle verification. |
| 2 | Obsidian Git adapter and type boundary | **Complete** | Added `src/obsidianGitAdapter.ts`; routed local commit, commit-and-sync, Boot Sync status/preflight, and refs-change `canPush()` checks through runtime-validated `unknown` boundaries. Preserved the queue and action calls, options, source flags, and success-state rules. Commits: adapter `eacc641640409947febc6415569a87605a44f3f9`; integration `35ebf919a991620d60ef34a219a2de81142b0901`; TypeScript narrowing correction `3153506e463140ee5f0a78f3da4918fce10ca8be`; final source-boundary note `c6af318c061548b3dd7101f76ed092b679fc8bfa`. The final build run [47051999580](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47051999580) passed dependency installation, TypeScript type-check, production build, bundle upload, generated-bundle commit, and committed-bundle verification. Generated bundle commit: `bbab901d74b69d1f09cb08df258b68a9a4b2b022`. Android runtime regression tests were not rerun. |
| 3 | Async lifecycle and callback audit | **Complete** | Added `runDetachedTask()` and applied it to detached command, event, visibility, timer, FAB, and settings callbacks. Preserved the 10-second quit wait and 2-second Boot Sync delay; tracked and cleared the Boot Sync timer on unload. Settings-save failures remain rejected by `saveSettings()` and are now reported at the detached callback boundary. CI run [47052744991](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47052744991) passed TypeScript checking, production build, generated-bundle commit, and bundle consistency. Generated bundle commit: `8588f3e6a1ace2f5c0f1571ab1c6bd6bcd0144d2`. Android runtime regression tests were not rerun. |
| 4 | Empty-catch audit | **Complete** | Audited all eight empty catches in `src/main.ts`; removed silent suppression for editor-save failures, made uncertain Git status checks explicit, prevented refs-check errors from falling through to success UI, and documented optional haptic failures. Source commit: `236b3e5821749383ec79eadaa17cea810713bcef`. Actions run [47053242008](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47053242008) completed successfully. Workflow-generated bundle commit: `cdcb8327ccee6ce7ed1538d1f5c380d609eb9cb3`. |
| 5 | Optional settings/CSS modernization | **Complete** | Migrated all six settings to declarative `getSettingDefinitions()` render definitions; retained their names, descriptions, controls, defaults, and existing `runDetachedTask` save/error handling. Explicitly typed the return as `SettingDefinitionItem[]`. Removed deprecated `setDynamicTooltip()` because the supported Obsidian API displays slider values inline. Removed all CSS `!important` declarations using scoped compound selectors. Commits: settings migration `9f2f89dc09b19414ed4f9dd095d92ceac46acbe5`, CSS `1219119f4f0a5343172bdd636c622d0efa1996ec`, settings type correction `170beb5a1d0bbaa18267cfa91266b8479e8055bf`. Final Actions run [47053773046](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47053773046) passed all steps. Generated bundle commit: `9e9adea8c74742a97a356ffab8e7ba6372bea4b9`. Android/desktop visual regression checks remain pending. |
| 6 | Verification and review | **Current-head preview passed; user reports behavioral regression suite passed; two targeted concerns remain** | WP6 was separately authorized. Exact current `main` head `18ef1892f3ffd0de6d73dfde3d23cf599fca4271` passed Obsidian branch preview with zero source-review errors, warnings, or recommendations and a passing dependency scan; the user installed regenerated `main.js`. The user reports all behavioral tests passed. This does not close the dirty-vault Boot Sync FAB indicator defect or establish the cause of slow Git operations; see §5.8. Published tag/release 1.2.0 remains distinct from current `main` and has its earlier failed release-level review. No tag, release asset, or publication was changed. |
| 7 | Residual preview-warning remediation and Boot Sync compatibility correction | **WP7 complete; corrected bundle installed; current-head preview passed; behavioral tests user-reported passed; spinner/performance concerns under investigation** | WP7 source commits and Boot Sync correction remain as recorded above. Exact current `main` head `18ef1892f3ffd0de6d73dfde3d23cf599fca4271` passed Obsidian branch preview with zero source-review errors, warnings, or recommendations and a passing dependency scan; user installed regenerated `main.js`. The user reports all behavioral tests passed. Dirty-vault Boot Sync FAB progress indication and upstream mobile Git performance remain targeted concerns; no Companion source edit has been made for either. No new release/tag or publication has occurred. |

### 5.4 Required regression verification

The user now reports that **all behavioral tests on the installed current candidate have passed**. This is user-reported evidence; the assistant did not execute the Android tests directly. The reported suite covers offline local commit, full remote sync, lifecycle/background handling, Boot Sync operations, unavailable-remote/error handling, Obsidian Git compatibility, FAB tap/hold/drag, and settings persistence/visuals. One specific visual-state exception remains: when Boot Sync starts with a dirty vault, Git synchronization completes and the green success checkmark appears, but the expected purple rotating FAB indicator is absent during the operation. Therefore the underlying sync behavior is reported as passing, while this progress-indicator behavior is not passing. Do not convert the overall pass report into a claim that every individual UI state is correct.

### 5.5 Assessment maintenance
### 5.5 Assessment maintenance, execution and release controls

**Assessment maintenance workflow for current and future agents:** Treat this file as the durable project handoff. After each authorized work package, fetch the latest file and revise the relevant existing status rows, findings, SHAs, and handoff instructions **in place**. Update or consolidate superseded text instead of appending repeated progress logs or duplicate sections. Add a new section only when durable information cannot fit cleanly into the existing structure. Preserve concise evidence (commit IDs, workflow run links, test status, and unresolved decisions). Re-fetch the file after writing to verify the saved result. Read this file before continuing after a context or quota interruption, then verify the live repository state rather than assuming recorded SHAs are still current.


- Repository: `anonymous5-coder/git-sync-companion`.
- Continue on existing `main`; **do not create another branch**.
- Work Packages 1–5 were separately authorized and completed on the existing main branch. WP6 was separately authorized and completed for remote verification and the baseline preview. WP7 source remediation and CI are complete; the fresh post-WP7 `main` preview is confirmed clear (zero errors/warnings/recommendations; dependency scan Pass). Device regression is in progress and must be completed before any release.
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

### 5.7 Current candidate installation, runtime observations, diagnostics, and release gate — 4 December 2026

**Current verified repository baseline**
- Repository: [`anonymous5-coder/git-sync-companion`](https://github.com/anonymous5-coder/git-sync-companion), existing branch `main`; no new branch is authorized or desired.
- Current `main` head: `eedb4e52ae55c9d548a595911f53c769352568cc`.
- Automated Obsidian branch pre-review for this exact commit: **Completed and passed**. User confirmed Source Code Review contained zero errors, warnings, or recommendations. Dependency scan passed with no vulnerable dependencies.
- Local staging and installed candidate artifacts were independently hash-verified by the user:
  | File | Git blob SHA |
  | :--- | :--- |
  | `main.js` | `d916717201fca58a4774368cc1e5ba072dac0db2` |
  | `manifest.json` | `467e787ff4b247e6e517bf091f7dcf68709485f9` |
  | `styles.css` | `8eae237fdd68734f9a5e755a1e74aa71df5d45ce` |
- The three candidate files were installed into the user's existing vault at `/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/`; the installed hashes matched the staging hashes exactly. The original plugin files remain backed up in `$HOME/gitsync-companion-backup/`. Staging directory: `$HOME/gitsync-companion-staging/`.
- Candidate manifest still reports version `1.2.0` and `minAppVersion: 1.15.1`. Do not confuse this development candidate with the older published tag/release `1.2.0`; the immutable commit and file hashes identify the candidate payload.

**Device/runtime environment and compatibility evidence**
- User's Android runtime: Obsidian `1.15.1`.
- Installed Obsidian Git manifest: version `2.43.0`, `minAppVersion: 1.13.0`.
- The Obsidian Git `2.43.0` upstream source was inspected. Required adapter surfaces are present: `promiseQueue.addTask()`, `gitActions.commit()`, `gitActions.commitAndSync()`, `gitManager.canPush()`, and `gitManager.status()`. Its queue completion callback receives `undefined` after task rejection, which the adapter treats as unconfirmed rather than success. This is source/API compatibility evidence, not a full runtime test.

**Current behavioral status and targeted findings**

- The user reports that all behavioral tests passed on the installed current candidate. The underlying dirty-vault Boot Sync operation completes successfully and the green success checkmark appears at the end; the purple rotating progress indicator is missing during that particular path. FAB hold-sync still shows purple rotation during synchronization, followed by green success and idle.
- **Dirty-vault Boot Sync FAB indicator — source-level race identified (not yet runtime-proven):** `onGitRefsChanged()` infers a fully synced state from `gitAdapter.canPush() === false` and calls `showSuccessFeedback()` without checking for uncommitted working-tree changes. `showSuccessFeedback()` starts `successResetTimer`, whose callback unconditionally changes `syncState` to `idle` after 2 seconds. `triggerCommitAndSync()` changes the FAB to `syncing` only after `flushActiveEditor()` and does not clear an already scheduled success timer. If a refs/head event schedules success before Boot Sync enters its syncing state, that old timer can overwrite the purple spinner during an active sync. A dirty working tree can have no unpushed commit, so `canPush() === false` does not establish a clean working tree. This is a credible race matching the reported difference, but event/timer ordering has not yet been captured. Potential remediation to evaluate only if authorized: invalidate/cancel the success-reset timer when sync starts, guard its callback so it only resets a still-success state, and avoid inferring a clean working tree from `canPush()` alone. **No source edit has been made.**
- **Boot Sync progress timing:** `runBootSync()` performs `status()` and `canPush()` preflight before calling `triggerCommitAndSync()`; that function also awaits `flushActiveEditor()` before setting `isSyncing` and `syncState="syncing"`. The purple indicator therefore does not start at the Boot Sync trigger itself. This confirms a startup delay in the indicator, although it does not by itself prove why rotation is absent throughout dirty-vault synchronization.
- **Mobile Git performance finding:** the user's installed Obsidian Git 2.43.0 was previously verified. Official Obsidian Git 2.44.0 was released 23 November 2026; its manifest has `minAppVersion: 1.13.0`, compatible with Obsidian 1.15.1. The 2.44.0 changelog lists mobile filesystem performance improvements (`#1247`, commit `c11fe1ff7b58a1ee49fbd6176d20dd3cc74cd95e`). That upstream change explains that isomorphic-git may walk trees up to three times per push and reread HEAD tree objects on every status; on mobile these native filesystem reads are slow. An upstream tablet measurement cited 465 native loose-object reads for 94 distinct objects in one commit-and-sync. Version 2.44.0 adds a bounded loose-object LRU cache, Git-directory listing cache, and folder-stat optimizations; the 2.43.0 adapter does not contain these changes. This is strong evidence of an upstream mobile filesystem performance limitation that plausibly affects status, commit, and push on Android. It does **not** prove that it caused this device's historical 37–56-second pushes, nor exclude network/authentication or debug-log overhead. No Obsidian Git update was installed during this assessment. References: [2.44.0 release](https://github.com/Vinzent03/obsidian-git/releases/tag/2.44.0), [mobile performance commit](https://github.com/Vinzent03/obsidian-git/commit/c11fe1ff7b58a1ee49fbd6176d20dd3cc74cd95e), [2.44.0 changelog](https://github.com/Vinzent03/obsidian-git/blob/2.44.0/CHANGELOG.md).
- **Historical logs are stale:** the user reports the earlier logs have vanished and the prior captures are stale. Do not fetch, cite, or rely on those old records as current diagnostic evidence. The earlier 37.1-second and 56.45-second push timings are historical only, not current measurements. No fresh timing or console log is available. Debug-log overhead has not been quantified; do not assume it caused the historical latency.
- The earlier isolated 408-like observation is not reproduced by current evidence and remains unconfirmed; the user reports the behavioral/error tests passed.
- No Companion source changes, Obsidian Git update, release workflow, release review, tag, or publication action has been performed for these concerns.

### Remaining regression checklist

| Test | Status | Evidence / next action |
| :--- | :--- | :--- |
| Candidate file installation and hash identity | **User-tested — passed** | Corrected `main.js` is installed; current main bundle blob is `14ee5eb97d1298fc37d229a4b20d623dd1ca8f10`. |
| Obsidian 1.15.1 + Obsidian Git 2.43.0 plugin startup | **User-tested — passed** | User reports all behavioral tests passed. Obsidian Git 2.43.0 was the installed version at the time of the earlier compatibility audit; do not assume 2.44.0 is installed. |
| Boot Sync delay/trigger | **User-tested — passed; UI exception below** | User reports Boot Sync behavioral tests passed and Git operations complete. Dirty-vault Boot Sync does not show the expected purple rotating FAB indicator; see source-level race analysis above. |
| Boot Sync clean vault / uncommitted changes / unpushed commits / unavailable remote / preflight failure | **User-tested — passed** | User reports all Boot Sync behavioral cases passed. Remaining defect concerns only the purple progress indication on dirty-vault Boot Sync; synchronization itself completes and final green success feedback appears. |
| FAB short tap = local commit | **User-reported — passed** | Included in user's confirmation that all behavioral tests passed. |
| FAB hold = full queued commit-and-sync | **User-tested — passed** | Hold-triggered sync shows purple rotation during the operation, then green checkmarks briefly and returns to idle. |
| FAB drag and persisted position | **User-reported — passed** | Included in user's confirmation that all behavioral tests passed. |
| FAB syncing/success/idle states | **Partial pass — dirty Boot Sync indicator defect** | FAB hold-sync shows purple rotation and green success feedback correctly. Dirty-vault Boot Sync completes and shows green success at the end, but does not show purple rotation during the operation. |
| Exit/background behavior for each configured action | **User-reported — passed** | Included in user's confirmation that all behavioral tests passed; Android process termination remains best-effort by platform design. |
| Offline local commit | **User-reported — passed** | Included in user's confirmation that all behavioral tests passed. |
| GitHub unavailable/error handling and operation latency | **Behavior tests passed; performance cause remains open** | User reports error/unavailable-remote behavior passed. Historical 37–56-second pushes are stale and not current evidence. Obsidian Git 2.44.0 adds mobile filesystem optimizations absent from installed 2.43.0; plausible performance explanation, not a device-specific diagnosis. Compare timings after the user chooses whether to update Obsidian Git; debug-log overhead remains unquantified. |
| Settings search, all six settings, persistence, slider, CSS/theme visuals | **User-reported — passed** | Included in user's confirmation that all behavioral tests passed. |
| Missing/inactive/incompatible Obsidian Git handling | **User-reported — passed** | Included in user's confirmation that all behavioral tests passed; installed 2.43.0 API compatibility was previously inspected. |
| Desktop quit handling | **User-reported — passed** | Included in user's overall behavioral-test confirmation, if exercised in the test suite; platform quit remains best-effort. |
| Tag-triggered GitHub Actions release workflow | **Not triggered** | Workflow triggers only on tag push. Actions run [47371763953](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47371763953) is the successful verify/build workflow for the Boot Sync fix, not the tag-triggered release workflow. |
**Safety and test-environment constraints**
The user explicitly confirmed that the existing public `Obsidian_files` repository currently contains no important or sensitive material and is being used as a leisure repository, and chose the existing vault for Boot Sync testing to avoid duplicating Termux Git setup on Android shared-storage FUSE. This supersedes the earlier assumption that a disposable vault is mandatory for every Boot Sync test. Continue with controlled, one-at-a-time tests in this existing vault when the user requests or performs them. Do not trigger repeated syncs if an operation appears stuck. If unexpected or sensitive outgoing content appears, stop and inspect before further remote writes. Do not create a new branch.

**Remaining regression checklist**
| Test | Status | Evidence / next action |
| :--- | :--- | :--- |
| Candidate file installation and hash identity | **User-tested — passed** | Installed `main.js`, `manifest.json`, `styles.css`; all hashes matched staging. |
| Obsidian 1.15.1 + Obsidian Git 2.43.0 plugin startup | **User-tested — partial pass** | Both plugins enabled; Companion FAB appeared. No complete startup diagnostic capture. |
| Boot Sync delay/trigger | **User-tested — triggered; partial pass; preflight defect confirmed** | Two startup attempts were made in the existing vault. The first committed 1 file, pulled 1, and pushed 1; push took approximately 37.1 seconds and completed. The second was reported by the user as faster with nothing to pull, but its operation is not present after the second warning in the capture. Both starts logged the same preflight status warning. |
| Boot Sync clean vault / uncommitted changes / unpushed commits / unavailable remote / preflight failure | **Post-fix runtime evidence partial; full state matrix pending** | Corrected bundle is installed. Latest capture, identified by the user as the post-fix Boot Sync test, shows successful commit/pull/push activity and no repeat of the old preflight warning. The initiating action is not identified in console output. Still verify clean/up-to-date early exit, tracked dirty state, untracked state, unpushed commits, and unavailable remote one at a time. |
| FAB short tap = local commit | **Not tested on current candidate** | Verify local commit only; no push. |
| FAB hold = full queued commit-and-sync | **User-tested — success feedback visually confirmed** | User confirms that holding the FAB turns it purple and rotating while synchronization runs, then displays green checkmarks briefly after completion before returning to idle. The current Boot Sync NDJSON is a separate startup test and does not attribute its recorded Git operations to a FAB action. This verifies the user-visible success transition, not every FAB state or failure path. |
| FAB drag and persisted position | **Not tested on current candidate** | Verify on Android and desktop where applicable. |
| FAB syncing/success/idle states | **User-tested — partial pass** | Hold operation visibly produced purple rotating state, green success checkmarks briefly, then idle. Dirty/committed/error states remain untested. |
| Exit/background behavior for each configured action | **Not tested on current candidate** | Verify commit/sync/none paths; Android termination remains best-effort, not guaranteed. |
| Offline local commit | **Not tested on current candidate** | Validate as a controlled local-only operation in the existing vault; no remote push is required. |
| GitHub unavailable/error handling and exact timeout cause | **Inconclusive — earlier 408-like observation unresolved** | The latest capture records one successful push taking approximately 37.1 seconds and no 408/error. The second run is not fully represented in the log. The cause of the earlier 408-like symptom and the first push's long duration remain unverified. |
| Settings search, all six settings, persistence, slider, CSS/theme visuals | **Not tested on current candidate** | Verify Android and desktop. |
| Missing/inactive/incompatible Obsidian Git handling | **Not tested on current candidate** | Version 2.43.0 API surfaces inspected; runtime failure paths still need tests. |
| Desktop quit handling | **Not tested on current candidate** | Test each exitAction and 10-second best-effort behavior. |
| Tag-triggered GitHub Actions release workflow | **Not triggered** | Workflow triggers only on tag push. Actions run [47371763953](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47371763953) is the successful verify/build workflow for the Boot Sync fix, not the tag-triggered release workflow. |

**Required validation and release sequence — remains binding**
1. The exact current `main` head `18ef1892f3ffd0de6d73dfde3d23cf599fca4271` passed Obsidian branch preview with zero source-review errors/warnings/recommendations and a passing dependency scan; the user installed `main.js` blob `14ee5eb97d1298fc37d229a4b20d623dd1ca8f10`. The user reports the behavioral test suite passed. Do not rerun the full suite unnecessarily; focus any further test on reproducing the dirty-vault spinner race and comparing operation timings with fresh logs. Continue on existing `main`; do not create a branch.
2. Verify the tag-triggered GitHub Actions release workflow cleanly on a new version/tag only after the current `main` candidate passes regression. The workflow runs `npm ci`, validates manifest/package/lock/tag versions, type-checks, builds, verifies generated bundle consistency, attests artifacts, and creates a **draft** GitHub Release. It has **not** yet run for this candidate.
3. If any runtime issue is found, fix it on existing `main`; rerun the Obsidian branch pre-review and require zero errors/warnings/recommendations; repeat relevant regression tests until both gates pass.
4. Only after `main` passes both gates, determine the next version and create a new tag/release candidate. Do not rewrite the already published `1.2.0` tag or its assets.
5. Run the Obsidian automated review on the release itself. Branch-preview success does not substitute for release review. If the release review reports an issue, return to the `main` fix → pre-review → regression loop, then create a corrected versioned release.
6. Keep the GitHub Release as draft and the Community Directory entry as Draft until the release itself passes review with zero regressions. Public distribution/publication is a separate final action and must be explicitly authorized by the user at that point.
7. After each authorized work package, revise this file in place, fetch it again, and verify the saved contents. Do not append repetitive progress logs.

**Release and directory status**
- Existing published tag/release `1.2.0` is stale relative to current `main` and has an earlier failed release-level automated review. Do not alter it in place.
- Community Plugin Directory entry remains Draft and is not publicly visible.
- The exact current `main` head `18ef1892f3ffd0de6d73dfde3d23cf599fca4271` has passed Obsidian branch preview, and the corrected `main.js` is installed. GitHub verify/build run [47371763953](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47371763953) passed; it is not a release workflow. The user has explicitly deferred the release workflow and release review; no tag-triggered release workflow has been run for this candidate, no new release has been created, no new release review has been run, and no publication has occurred. Keep these gates pending until the user authorizes starting them.

**Next-agent handoff**
1. Read this assessment before doing anything else, then re-fetch live `git-sync-companion/main`, `Obsidian_files/main`, relevant Actions runs, and the release workflow. Do not assume recorded SHAs remain current.
2. The latest Boot Sync defect is corrected in source commit `f5227018cc35ed48530ce0f0494fa77b3fdc60bc`; Actions regenerated `main.js` in commit/current head `18ef1892f3ffd0de6d73dfde3d23cf599fca4271`. Verify the current refs before proceeding.
3. The new verify/build run [47371763953](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47371763953) completed successfully: version validation, `npm ci`, TypeScript type-check, production build, artifact upload, generated-bundle commit, and bundle consistency verification all passed. This is not the Obsidian automated branch preview.
4. The exact `18ef1892` branch preview is now confirmed clear and the updated `main.js` is installed. Continue with controlled post-fix Boot Sync state-matrix and broader device regression; do not repeat a sync if one appears stuck.
5. The user reports the post-fix Boot Sync behavioral matrix passed. If investigating the visual defect, capture the exact event/timer sequence for dirty-vault Boot Sync without triggering repeated syncs. No current console log is available; earlier logs are stale.
6. User reports all behavioral tests passed. Remaining targeted issues: dirty-vault Boot Sync purple spinner does not display consistently; source inspection found a plausible success-reset timer race. Git operations feel slower; installed Obsidian Git 2.43.0 lacks mobile filesystem optimizations shipped in 2.44.0. Old logs have vanished/are stale; obtain fresh timings only if further measurement is needed. Do not attribute latency to Companion or debug capture without evidence.
7. Do not create a new branch. Do not create a tag/release until current `main` has a zero-warning Obsidian preview and complete regression pass. Do not publish the directory entry without explicit final authorization.

**Assessment updated:** 4 December 2026 (user reports behavioral suite passed; dirty-vault FAB progress-indicator race and Obsidian Git mobile performance finding documented; release workflow/review remain deferred)  
**Assessment scope:** WP1–WP7 source remediation and CI; current-head Obsidian branch preview pass; corrected bundle installation; user-reported behavioral test pass; source-level analysis of dirty-vault Boot Sync FAB success-timer race; upstream Obsidian Git 2.43.0 versus 2.44.0 mobile performance comparison; stale logs excluded as current evidence; no Companion source changes; release workflow/review explicitly deferred; publication remains unauthorized.
