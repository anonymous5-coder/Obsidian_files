# GitSync Companion — Assessment & Release Gate

**Last reconciled:** 5 December 2026  
**Repositories:** `anonymous5-coder/git-sync-companion` (`main` only) and `anonymous5-coder/Obsidian_files` (`main`)  
**Rule:** Do not create another branch. Keep this file concise and current; replace stale status rather than append duplicate histories.

## 1. Authoritative repository state

- Plugin default branch: `main`.
- Current plugin `main` head: `18ef1892f3ffd0de6d73dfde3d23cf599fca4271` (generated production-bundle commit, 4 December 2026).
- Latest source fix: `f5227018cc35ed48530ce0f0494fa77b3fdc60bc`; corrected Obsidian Git status-shape handling by requiring `changed` and `staged` arrays and checking their lengths. Untracked files are included in `changed`; there is no `not_added` array in the verified Obsidian Git status shape.
- Current `main.js` blob: `14ee5eb97d1298fc37d229a4b20d623dd1ca8f10`.
- Current manifest, package, and lockfile versions are all `1.2.0`; manifest `minAppVersion` is `1.15.1`, and `isDesktopOnly` is false.
- User confirmed that exact `main` head passed Obsidian's branch pre-review with zero source-review errors, warnings, or recommendations; dependency scan passed. User installed the corrected `main.js`.
- GitHub Actions verify/build run [47371763953](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47371763953) passed version validation, `npm ci`, type-check, production build, generated-bundle commit, and bundle consistency. This is **not** the tag-triggered release workflow.
- Published release/tag `1.2.0` exists and is stale relative to current `main`; its prior release-level Obsidian review failed. Do not rewrite or reuse its tag/assets.
- Release workflow `.github/workflows/release.yml` is active and triggers on any pushed tag. It validates all four version values (manifest, package, lockfile root, tag), runs `npm ci`, type-checks, builds, checks committed `main.js`, attests the three release files, and creates a **draft** release.
- No release workflow has yet been run for the current `main` candidate; no new tag/release or release-level review exists. Directory entry remains Draft and is not publicly listed.

## 2. Current behavioral findings

### Boot Sync and FAB

- **Correct expected behavior:** Boot Sync does not need to put the FAB into the syncing state at the instant Boot Sync is triggered. It performs status/`canPush()` preflight and flushes the active editor before the queued commit-and-sync action sets the syncing state. This indicator delay is intentional/acceptable.
- Remove the previous claim that a missing purple spinner immediately at Boot Sync start is a defect. Also remove the speculative dirty-vault `successResetTimer` race as an active issue; it was not runtime-proven and the user's clarified expected behavior supersedes that diagnosis.
- User previously reported the behavioral suite passed on the installed Companion candidate, including successful Boot Sync Git operations, FAB hold-sync behavior, and exit/background behavior. Revalidate the requested on-boot, FAB, and on-exit/background paths against current `main` after the Obsidian Git update before release gating. Record actual outcomes, not assumptions.
- Preserve the architecture and invariants: Obsidian Git owns Git operations and queue; Companion invokes its queued actions. Short FAB tap = local commit; hold = queued commit-and-sync; drag = reposition only. Preserve lifecycle flags, settings, queue order, error handling, and best-effort Android exit/background semantics. Do not promise Android will finish work after process termination.

### Pull-before-push performance and fresh log

- Earlier, before updating Obsidian Git, the user observed a 47–56 second push in a run where at least one remote file had to be pulled before the push. When no pull was needed, push duration was normal, though still noteworthy. Treat those as historical observations, not current measurements; do not attribute the delay to Companion without evidence.
- User reports Obsidian Git was updated after that observation. The fresh post-update capture is:
  `LOGS/console-log.realme 11 5G.2026-12-05.ndjson`
  Blob: `1a75fe7127ce354da04d617ed45f80559a54d5f0`.
- The fresh log records: commit 1 file at 02:25:30.664; pull starts 02:25:31.028 and reports everything up-to-date at 02:25:39.239 (8.211 s); push starts 02:25:39.452 and completes 02:25:43.345 (3.893 s). This is a successful post-update commit/pull/push with **no pull required**. It does not test the previously slow case where a changed remote file must be pulled before pushing.
- The log contains Obsidian Git debug messages only; it does not identify whether the action was Boot Sync, FAB, or lifecycle exit, and it does not by itself verify Companion UI/lifecycle behavior. It contains no visible push error/timeout. Do not claim the pull-before-push performance issue is resolved until a controlled post-update test includes an actual incoming change and fresh timings.
- The log does not state the installed Obsidian Git version. User reports an update; confirm the exact installed version during device validation rather than infer it from this log.

## 3. Required validation and release gates

Proceed in this order, using existing `main` only:

1. **Install current `main` candidate and perform device regression.** Confirm installed files match current `main` artifacts. Manually test on-boot Boot Sync, FAB short tap and hold (including visible state transitions), and on-exit/background behavior for configured actions. Include clean/up-to-date and dirty/uncommitted cases as applicable. Android exit/background completion is best-effort. The assistant cannot physically operate the user's Android device; use user-performed results as the device evidence.
2. **Inspect fresh logs and performance.** Preserve the 5 December log as the post-update baseline. Separately test a case with an actual incoming remote change (pull required) and a no-pull case. Record pull and push durations independently, exact Obsidian Git version, and any errors. Avoid repeated sync attempts if an operation appears stuck.
3. **Run the GitHub Actions release workflow cleanly.** The current workflow is tag-triggered. Since `1.2.0` is already published and the current candidate still reports version `1.2.0`, do not push/reuse that tag. After the current `main` candidate passes device regression and branch pre-review, bump all version fields consistently to the next appropriate version (normally `1.2.1` for a patch release), rebuild and verify `main.js`, then create the new matching tag. Confirm the release workflow completes every step and creates a draft release.
4. **Release-level Obsidian review.** Run automated Obsidian review on that exact draft release. A successful branch preview is not a substitute. Require zero review issues and zero regressions.
5. **Failure loop.** If any manual regression or release review issue appears, fix it on existing `main`, rerun the main-branch Obsidian pre-review and relevant device regression, then create a corrected versioned release candidate and review it. Never patch only the release asset.
6. **Distribution.** Keep the release draft and directory entry Draft until all gates pass. Publish/distribute only after the release review passes with zero regressions; verify final release assets and update this assessment with the final state.

## 4. Test status — current evidence

| Gate / test | Status | Evidence and limitation |
|---|---|---|
| Main-branch Obsidian pre-review | **Pass (user-confirmed)** | Exact head `18ef1892...`; zero source errors/warnings/recommendations; dependency scan passed. |
| Verify/build Actions | **Pass** | Run [47371763953](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47371763953); not the release workflow. |
| Current `main.js` installation | **Previously user-confirmed** | User installed corrected bundle. Reconfirm exact installed artifact set during release regression. |
| Boot Sync on-boot behavior | **Prior user-reported pass; current regression pending** | Fresh 5 December log has successful Git operations but does not identify the initiating action or verify UI behavior. |
| FAB short tap / hold / drag and states | **Prior user-reported pass; current regression pending** | Fresh log cannot identify FAB action or verify UI. |
| On-exit/background behavior | **Prior user-reported pass; current regression pending** | Must repeat/confirm on the current installed candidate; Android termination remains best-effort. |
| Post-update no-pull performance | **Observed successful** | Fresh log: pull up-to-date in 8.211 s; push in 3.893 s. Single observation only. |
| Post-update pull-required performance | **Not tested** | Needed to compare with historical 47–56 s push when remote changes had to be pulled first. |
| Tag-triggered release workflow for new candidate | **Pending** | Requires a new matching version/tag after main regression gate. |
| Obsidian review of new release | **Pending** | Must review the exact draft release after workflow completion. |
| Publication/distribution | **Blocked pending all gates** | Existing 1.2.0 review failed; no new candidate is approved. |

## 5. Next action / handoff

- First complete and report the current-device regression for on-boot Boot Sync, FAB, and on-exit/background, and capture a post-update pull-required performance test. The existing 5 December log is a useful no-pull baseline, not complete release evidence.
- Then verify current `main` preview state again before version bump/tagging. Re-fetch live refs and workflow state before each release action.
- Do not create a branch. Do not reuse or rewrite tag/release `1.2.0`. Do not publish before the new release itself passes automated review and regression.
- Update this file in place after each completed gate; remove superseded status rather than append repeated logs.

**Assessment status (5 December 2026):** Main preview and verify/build CI pass; corrected bundle previously installed; prior behavioral tests user-reported passed. Fresh post-Obsidian-Git-update log shows a successful no-pull commit/pull/push (8.211 s pull status, 3.893 s push). Current-device regression, pull-required performance comparison, new-version tag-triggered release workflow, release-level Obsidian review, and publication remain pending.
