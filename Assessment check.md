# GitSync Companion — Current Assessment & Release Gate

**Last reconciled:** 5 December 2026  
**Primary repository:** `anonymous5-coder/git-sync-companion` — existing `main` only  
**Handoff repository:** `anonymous5-coder/Obsidian_files` — existing `main` only

## Current decision

- **GitSync Companion:** Ready for the next patch release and automated Obsidian review.
- **Obsidian Git:** Separate upstream dependency/integration work. Do not block this Companion release on the unresolved mobile latency investigation.
- Do not create another branch. Keep this assessment concise and replace superseded conclusions instead of appending duplicate history.

## 1. GitSync Companion — release candidate

- Current candidate source fix: `36041ca6b80619684c8c67572c79a6501cdf34ce`.
- Current generated-bundle commit: `07e483a964e2a439e153834f8249b610b5aecb0c`.
- Generated `main.js` blob: `bd54869324ba2d8163cc219ab4aaf1b6ad01609c`.
- Verify Plugin Build #38 passed: [Actions run 47470967335](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47470967335). It validated versions, installed locked dependencies, type-checked, built the production bundle, committed the generated bundle, and verified bundle consistency.
- The user reports that the current `main` Obsidian preview completed with **zero errors, warnings, and recommendations**, the workflow-generated `main.js` was installed, and device regression passed.
- The FAB/Boot Sync correction is therefore considered validated for the tested device and current setup. Do not reopen that defect absent new contradictory evidence.
- Existing published release/tag `1.2.0` remains unchanged. Its previous release-level review failure is historical; do not reuse or rewrite it.
- Current `manifest.json`, `package.json`, and `package-lock.json` are all still `1.2.0`.
- The release workflow triggers on a pushed tag, validates that manifest/package/lock/root-lock versions all match the tag, rebuilds and verifies `main.js`, attests `main.js`, `manifest.json`, and `styles.css`, then creates a **draft** release with those three assets.
- **Next release version:** `1.2.1`. Bump all four version values consistently, let Verify Plugin Build regenerate/verify `main.js`, then create tag `1.2.1`. Do not manually replace the generated bundle.
- Run automated Obsidian review against the exact `1.2.1` draft release. Publish only if that release review passes with zero issues and the assets are verified.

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

### Upstream investigation to retain for future work

- Obsidian Git 2.44.0 uses `isomorphic-git`; the reviewed lockfile resolved 1.44.18.
- Upstream `isomorphic-git` PR #2458 addresses excessive history traversal/pack generation after a pull creates a merge commit; the correction was released in 1.44.19.
- This is a strong upstream lead, not yet a proven explanation for the user's specific 44.513-second run. Confirm the installed Obsidian Git dependency version and reproduce with a controlled test before attributing the measured latency to it.
- Possible future paths: report the lockfile/dependency issue to the Obsidian Git owner, or fork Obsidian Git and maintain the dependency/integration independently. These are separate choices and are not authorized implicitly by this Companion release task.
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
| Generated production bundle and Verify Plugin Build #38 | **Passed** |
| Current-main Obsidian preview | **Passed** — user reports zero errors/warnings/recommendations |
| Current generated bundle installed | **Complete** — user confirmed |
| Device regression | **Passed** — user confirmed |
| Version bump to 1.2.1 | **Next** |
| Verify/build after version bump | **Pending** |
| Tag-triggered draft release | **Pending** |
| Automated Obsidian review of exact 1.2.1 draft | **Pending** |
| Publish and verify release assets | **Pending review** |
| Obsidian Git latency root-cause confirmation | **Future work; separate** |
| Obsidian Git upstream report or fork/integration | **Future decision; separate** |

## Next action

Bump `manifest.json`, `package.json`, and both version fields in `package-lock.json` from `1.2.0` to `1.2.1` on existing `main`. Let the build workflow run and generate/verify `main.js`. Then create the `1.2.1` tag, inspect the generated draft release and assets, and run automated Obsidian review on that exact draft. Keep Obsidian Git latency and any fork/integration work out of this release scope.
