# GitSync Companion — Current Assessment & Release Gate

**Last reconciled:** 5 December 2026  
**Primary repository:** `anonymous5-coder/git-sync-companion` — existing `main` only  
**Handoff repository:** `anonymous5-coder/Obsidian_files` — existing `main` only

## Current decision

- **GitSync Companion 1.2.1:** GitHub Release is published with all three expected assets. The user confirms the public Obsidian Community listing is visible at `https://community.obsidian.md/plugins/git-sync-companion`; in-app Browse visibility is still pending.
- **Obsidian Git:** Separate upstream dependency/integration work. Do not block this Companion release on the unresolved mobile latency investigation.
- Do not create another branch. Keep this assessment concise and replace superseded conclusions instead of appending duplicate history.

## 1. GitSync Companion — release candidate

- Current candidate source fix: `36041ca6b80619684c8c67572c79a6501cdf34ce`.
- FAB source-fix commit: `36041ca6b80619684c8c67572c79a6501cdf34ce`.
- Last generated-bundle commit: `07e483a964e2a439e153834f8249b610b5aecb0c`; current `main.js` blob remains `bd54869324ba2d8163cc219ab4aaf1b6ad01609c`.
- Version-bump commit: `f6de95e15496e065635839719f5da4cb58ad2bbb` (current `main` head at reconciliation).
- Verify Plugin Build #39 passed: [Actions run 47487328349](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47487328349). Version validation, `npm ci`, TypeScript check, production build, generated-bundle consistency, and workflow completion all passed. The generated output matched committed `main.js`, so no additional bundle commit was needed.
- The user reports that the current `main` Obsidian preview completed with **zero errors, warnings, and recommendations**, the workflow-generated `main.js` was installed, and device regression passed.
- The FAB/Boot Sync correction is therefore considered validated for the tested device and current setup. Do not reopen that defect absent new contradictory evidence.
- Existing published release/tag `1.2.0` remains unchanged. Its previous release-level review failure is historical; do not reuse or rewrite it.
- GitHub Release `1.2.1` is confirmed published: `draft=false`, `prerelease=false`, `published_at=2026-12-05T06:45:51Z`. The release contains `main.js` (38,314 bytes), `manifest.json` (334 bytes), and `styles.css` (3,177 bytes), each reported uploaded by GitHub.
- `manifest.json`, `package.json`, and both `package-lock.json` version fields are now `1.2.1`; their blobs were re-fetched and verified. Current `main.js` remains byte-identical to the validated generated bundle.
- The release workflow triggers on a pushed tag, validates that manifest/package/lock/root-lock versions all match the tag, rebuilds and verifies `main.js`, attests `main.js`, `manifest.json`, and `styles.css`, then creates a **draft** release with those three assets.
- **Release version:** `1.2.1` is published on GitHub. The tag-triggered workflow produced the release and uploaded all three expected assets. Do not manually replace the generated bundle.
- Automated Obsidian review of the exact `1.2.1` draft passed with zero errors, warnings, and recommendations (user-confirmed). The user clicked Publish in the Obsidian Developer Dashboard and now confirms the public listing is visible at `https://community.obsidian.md/plugins/git-sync-companion`. The plugin is not yet visible in the in-app Community Plugins Browse search; official Obsidian guidance says new submissions can take up to 24 hours to become searchable/downloadable in the app. In-app discovery/installability remains pending.

## 2. FAB / Boot Sync — resolved for current candidate

The previous dirty-vault spinner defect was caused by incorrect state/timer handling, not CSS:

- `canPush() === false` was incorrectly treated as proof that the working tree was clean.
- A pending success-reset timer could overwrite the actual syncing state.

The correction in `36041ca...` now:
1. Checks repository status before declaring success, preserving dirty/staged/untracked state.
2. Clears the pending success-reset timer when actual queued sync begins.
3. Guards timeout callbacks against stale state/timer identity.
4. Reuses timer cleanup during unload.

Expected behavior: Boot Sync may perform preflight and editor flush before the spinner starts; once actual queued `commitAndSync` begins, the spinner remains visible for the operation. User reports current-candidate preview, installation, and device regression passed.

## 3. Obsidian Git — separate future work, not a Companion release blocker

### Observed mobile latency

The 5 December console log (`LOGS/console-log.realme 11 5G.2026-12-05.ndjson`, blob `7571ccf912110382272ea33c108885546cfe0caf`) recorded:

- No-pull push intervals: **3.893 s** and **3.087 s**.
- Pull-required run: one file pulled in **18.828 s**, followed by a push interval of **44.513 s**.
- A later push began but has no completion entry in that log.

The 44.513-second interval is the aggregate interval between Obsidian Git's push-start and push-completion markers, not measured pure network-transfer time. The log lacks pack size, object count, transfer bytes, phase timings, and the exact installed Obsidian Git version.

### Merge-commit evidence — bounded conclusion

The user's later Termux history output shows:

```text
09d5370 0daa240 cae80da Merge branch 'origin/main' into main
```

This proves that the local vault history contains a merge commit with two parents. It does **not** prove that this particular merge was created by the earlier slow pull; it may be a later merge bringing the assessment update into local `main`. Do not treat the 44.513-second run as conclusively explained by a merge-triggered history walk without matching the merge commit to that run.

### Upstream investigation — updated 5 December 2026

- The latest published Obsidian Git release currently verified is **2.44.0** (published 23 November 2026). Its tag-specific `package.json` declares `isomorphic-git: ^1.44.18`, but its `pnpm-lock.yaml` resolves exactly **1.44.18**.
- Upstream `isomorphic-git` PR [#2458](https://github.com/isomorphic-git/isomorphic-git/pull/2458), titled “stop push from re-sending history after a merge,” merged on **23 November 2026 at 20:26:14 UTC** and was released as 1.44.19. Obsidian Git 2.44.0's GitHub release was already published at **11:58:00 UTC** that day, before the PR merge. Therefore 2.44.0 cannot contain the PR #2458 fix; the tag's lockfile independently confirms it still uses 1.44.18.
- The current Obsidian Git `master` branch still declares `^1.44.18` and its current lockfile still resolves **1.44.18**. A semver range alone does not update the dependency used by a reproducible pnpm build; the lockfile must be updated and a new plugin release built.
- PR #2458's report describes the exact mechanism suspected here: after merging the remote branch, push history traversal can resend nearly the entire repository. Its author's Android test improved from 256 seconds / 9.4 MB to 9 seconds / 8 KB after the fix. This is strong corroboration, not proof of the user's individual run.
- The user's 5 December log remains the primary local evidence: no-pull push intervals were 3.893 s and 3.087 s; the pull-required run took 18.828 s for the pull and 44.513 s from push-start to push-completion. It records one file pulled but does not expose pack size, object count, transferred bytes, or per-phase timings. The later Termux output proves a merge commit exists in local history but does not tie that exact merge to the 44.513-second run.
- Obsidian Git 2.43.0 and 2.44.0 also include other mobile performance changes (duplicate packfile-load avoidance in mobile history, fewer native filesystem calls, and reuse of native index stats). These are distinct from PR #2458 and should not be conflated with it.
- Next investigation: confirm the exact installed Obsidian Git version on the user's device; then preserve current logs, validate console capture, and run a controlled comparison that records pull, push, remote state, and history shape. Do not trigger another Boot Sync before the logging path is verified and the test is deliberately prepared.
- Possible later paths: report the stale lockfile/dependency update to the Obsidian Git owner, or consider a separately authorized fork only if upstream action is unavailable or insufficient. No fork or upstream code change is authorized by this investigation alone.
- GitSync Companion delegates Git work to Obsidian Git's queue. Do not bypass that queue or introduce a second Git engine as a latency workaround.

References:
- [Obsidian Git issue #609](https://github.com/Vinzent03/obsidian-git/issues/609)
- [isomorphic-git PR #2458](https://github.com/isomorphic-git/isomorphic-git/pull/2458)
- [Obsidian Git package manifest](https://github.com/Vinzent03/obsidian-git/blob/master/package.json)
- [Obsidian Git lockfile](https://github.com/Vinzent03/obsidian-git/blob/master/pnpm-lock.yaml)

## 4. Current gates

| Gate | Status |
|---|---|
| FAB source correction | **Complete** |
| Generated production bundle and Verify Plugin Build #38 / #39 | **Passed** |
| Current-main Obsidian preview | **Passed** — user reports zero errors/warnings/recommendations |
| Current generated bundle installed | **Complete** — user confirmed |
| Device regression | **Passed** — user confirmed |
| Version bump to 1.2.1 | **Complete** — commit `f6de95e...`; all version fields verified |
| Verify/build after version bump | **Passed** — run #39 |
| Tag-triggered GitHub release | **Complete** — tag `1.2.1`; GitHub release is published |
| GitHub release assets | **Verified** — `main.js`, `manifest.json`, and `styles.css` uploaded |
| Automated Obsidian review of exact 1.2.1 draft | **Passed** — user confirms zero errors, warnings, and recommendations |
| Obsidian Developer Dashboard Publish action | **Complete** — user-confirmed |
| Public Community Plugins listing | **Visible** — user confirms `https://community.obsidian.md/plugins/git-sync-companion` |
| In-app Browse search / installation | **Pending propagation** — official guidance allows up to 24 hours after submission |
| Obsidian Git latency root-cause confirmation | **Future work; separate** |
| Obsidian Git upstream report or fork/integration | **Future decision; separate** |

## Next action

GitHub Release `1.2.1` is published and its three expected assets are present. The Obsidian automated review passed with zero errors, warnings, and recommendations (user-confirmed). The user clicked Publish and confirms the public listing is visible at `https://community.obsidian.md/plugins/git-sync-companion`. The only remaining release gate is propagation into the in-app Community Plugins Browse index and confirmation of installation. Obsidian's published guidance allows up to 24 hours for a newly submitted plugin to become searchable/downloadable in the app. Keep Obsidian Git latency and any fork/integration work out of this release scope.
