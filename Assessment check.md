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
* **Phase 2 — Community Directory Submission & Review:** In Progress (Tag `1.2.0`, GitHub Release `1.2.0`, and directory submission are complete; the published-release review remains failed, while the latest `main` preview has no blocking errors)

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

## 5. Latest Review Snapshot — 3 December 2026

**Latest reviewed ref:** `main`  
**Latest preview commit:** `e64382396e0433685b7fefc2a9e8cff61a96f283`  
**Review state:** Completed — Source Code: Warning; Dependencies: Pass.  
**Blocking errors in this preview:** None.  
**Dependency vulnerability scan:** Pass — no vulnerable dependencies found.  
**Directory listing state:** Draft; not publicly visible.  
**Important distinction:** The latest preview result does not retroactively change the published release `1.2.0` review. The release dashboard still reports the earlier release-level failure. Do not describe the published release as accepted or the plugin as publicly listed.

### 5.1 Findings classified against current `main`

The findings below are taken from the completed dashboard review for `e643823` and cross-checked against the current repository files. Warning groups overlap: several TypeScript warnings point to the same `any`-typed Obsidian Git integration expressions, so their counts must not be treated as independent defects.

| Finding | Classification | Assessment / safe direction |
| :--- | :--- | :--- |
| `builtin-modules` dependency in `package.json:22` and `esbuild.config.mjs` | **Low-risk cleanup candidate** | Replace with Node's built-in module list (for example, `builtinModules` from `node:module`) only after confirming the configured Node/runtime and TypeScript module interop. Preserve the exact external-module list generated for esbuild. |
| Console logging in `src/main.ts` | **Low-risk, selective cleanup** | Review each log individually. Remove routine lifecycle/debug noise only where it has no diagnostic value. Retain actionable error reporting and useful failure context. Do not globally strip logs. |
| Unused catch bindings `e` and `vErr` | **Safe cleanup candidate** | Where the caught value is genuinely unused, use an optional catch binding. Keep the catch itself if it intentionally protects best-effort behavior. |
| Deprecated `setDynamicTooltip()` in `src/settings.ts` | **Low-risk cleanup candidate** | Remove the deprecated call after confirming the current Obsidian slider displays its value inline. Do not alter slider limits, default value, or change handler. |
| `any`, unsafe calls/member access/assignments/returns around Obsidian Git and workspace APIs | **High-priority investigation; controlled refactor** | The plugin depends on undocumented/internal Obsidian Git interfaces: `promiseQueue`, `gitActions.commit`, `gitActions.commitAndSync`, and `gitManager` methods. Introduce a narrow adapter boundary using `unknown`, explicit interfaces, and runtime shape checks. Validate actual callback/result shapes before narrowing. Do not pretend undocumented APIs are officially typed, cast arbitrary data into success results, change queue behavior, or change the action sequence. |
| Promise returned where a void callback is expected; unhandled/fire-and-forget promise warnings | **High-priority async audit** | Audit every reported call site, including quit handling, layout-ready handling, FAB touch/mouse callbacks, settings persistence, and command callbacks. Decide explicitly whether each promise is awaited, returned to an API that supports it, or intentionally detached with rejection handling. Preserve the 10-second quit wait, lifecycle behavior, and existing error/notice semantics. A bare `void` must not be used merely to silence a warning if rejection remains unhandled. |
| Empty catch blocks | **High-priority behavior review** | Review each site separately: active-editor save, `canPush()`, Git status/preflight, event refresh, and optional vibration. For best-effort optional operations, document why failure is intentionally non-fatal; where failure affects a user-visible result or state decision, handle it explicitly. Do not replace all empty catches with generic logging or allow optional failures to break exit/background handling. |
| Legacy `PluginSettingTab` without `getSettingDefinitions()` | **Optional feature enhancement; not a release blocker** | This means the settings are not discoverable through Obsidian's settings search. Investigate the declarative settings API and its compatibility requirements separately. Do not migrate the settings UI as part of warning cleanup unless the resulting settings definitions preserve every current control, default, description, and callback. |
| CSS `!important` declarations in `styles.css` | **Retain unless proven safe to change** | These declarations enforce FAB state/hold/success visibility against theme and active-state styles. Inspect cascade specificity and test on multiple themes and Android before replacing them with more specific selectors or variables. No blanket removal. |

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

**Status: Planning only. No plugin source changes have been authorized or made by this assessment.**

| Order | Work package | Scope | Required evidence / exit gate |
| :---: | :--- | :--- | :--- |
| 0 | Freeze baseline | Record current `main` commit, file SHAs, review snapshot, and current behavior invariants. | Baseline captured; no uncommitted or unreviewed source edits assumed. |
| 1 | Safe mechanical cleanup | Replace `builtin-modules` safely; remove unused catch bindings; remove deprecated slider tooltip call; selectively review routine logs. | Build/type-check passes; generated bundle reproducible; no behavior changes in diff. |
| 2 | Obsidian Git adapter and type boundary | Define minimal internal interfaces around plugin lookup, queue, actions, manager, and result variants. Treat unknown runtime values as untrusted until validated. | Adapter handles missing/incompatible APIs and known result variants without unsafe success assumptions; no changes to queue/action semantics. |
| 3 | Async lifecycle and callback audit | Resolve promise warnings by call site; make detached work rejection-safe; retain quit timeout and lifecycle semantics. | No unhandled rejections; quit/background behavior and FAB actions remain consistent; failures remain observable where appropriate. |
| 4 | Empty-catch audit | Classify each catch as intentionally best-effort or requiring explicit handling. | Every retained silent catch has a documented rationale; meaningful failures cannot be silently misreported as success. |
| 5 | Optional settings/CSS modernization | Separately evaluate declarative settings search support and CSS cascade alternatives. | Only proceed if compatibility and visual behavior are verified; otherwise retain current implementation and document rationale. |
| 6 | Verification and review | Build, type-check, inspect diff, run available automated checks, and request a new preview review. | All checks recorded; preview has no blocking errors; warning changes explained; no release/tag/publication action taken without separate authorization. |

### 5.4 Required regression verification

Before treating a remediation batch as complete, verify the behaviors that were previously user-tested on Android (Obsidian 1.15.1 with Obsidian Git installed):

- Offline local commit.
- Full remote sync.
- App switch/background lifecycle handling.
- Boot Sync.
- GitHub unavailable/error handling.
- Obsidian Git compatibility and missing/incompatible API handling.

Also verify desktop quit handling if it is included in the changed code. These are prior user-reported successful tests, not tests independently executed by this assessment. Any future test result must be recorded as **user-tested**, **automated**, or **not tested**; do not imply tests were run when they were not.

### 5.5 Execution and release controls

- Repository: `anonymous5-coder/git-sync-companion`.
- Continue on existing `main`; **do not create another branch**.
- This assessment update does not authorize plugin source edits, dependency changes, tag movement, version changes, release replacement, release publication, or Community Directory publication.
- Complete and review the plan before implementing each work package. Use small, reviewable commits and inspect each diff.
- Do not modify the published `1.2.0` tag or release assets in place. Any future release correction requires a separately approved version/tag/release procedure.
- Keep the Community Directory entry in Draft until the published release is eligible and the user explicitly authorizes publication.
- If quota or context limits interrupt work, the next agent must read this file first, fetch the live repository state again, compare it with this recorded baseline, and continue only from verified current state. Do not assume that this file's recorded SHAs remain current after later changes.

### 5.6 Baseline file references

| File | Current `main` blob SHA at assessment time |
| :--- | :--- |
| `src/main.ts` | `896950f41ead7b2e63fa27f33fdd576f255da765` |
| `src/settings.ts` | `e417b5a4e4f69e1189864ceda31c4e647dbc3f59` |
| `src/types.ts` | `109f2971ad3fce060a9875f0031ed45b9c59b8f1` |
| `manifest.json` | `467e787ff4b247e6e517bf091f7dcf68709485f9` |
| `package.json` | `5940ff2747d999d3546ba72600656eb3e8e8cc49` |
| `styles.css` | `90970503b9893ede12009881c5172aef58972516` |
| `esbuild.config.mjs` | `18ee13fe51ed46e0de90d5a552ef7a385cd340a6` |

**Assessment updated:** 3 December 2026  
**Assessment scope:** Latest Obsidian directory preview review and warning remediation planning only.
