# GitSync Companion — Current Assessment & Handoff

**Last reconciled:** 5 December 2026  
**Primary repository:** `anonymous5-coder/git-sync-companion` — existing `main` only  
**Handoff repository:** `anonymous5-coder/Obsidian_files` — existing `main` only

## Current state

- **GitSync Companion 1.2.1 is published and discoverable.** The GitHub Release is published, the public Obsidian Community listing is visible, and the user confirms the plugin now appears in Obsidian's in-app **Browse → Community Plugins** search. The earlier indexing delay is resolved; no release or discovery gate remains.
- **README is reconciled to 1.2.1.** Its testing statement now identifies the tested Obsidian and Obsidian Git versions, the tested operations, and the limits of that device-specific validation. README update commit: `a089090355cd1b80b682b4508d97748fc1119ccf`.
- **FAB / Boot Sync correction is validated** on the user's device. Keep this closed unless contradictory evidence appears.
- **Obsidian Git mobile latency remains separate future investigation.** It is not a GitSync Companion release blocker.
- Continue using the existing `main` branches. Do not create another branch.

## 1. GitSync Companion 1.2.1 — published

- Repository: [anonymous5-coder/git-sync-companion](https://github.com/anonymous5-coder/git-sync-companion)
- Release: [1.2.1](https://github.com/anonymous5-coder/git-sync-companion/releases/tag/1.2.1)
- Community listing: [GitSync Companion](https://community.obsidian.md/plugins/git-sync-companion)
- Release tag: `1.2.1`; GitHub release is published (`draft=false`, `prerelease=false`).
- Expected release assets are present: `main.js`, `manifest.json`, and `styles.css`.
- Version-bump commit: `f6de95e15496e065635839719f5da4cb58ad2bbb`. The manifest, package metadata, and lockfile version fields were verified as `1.2.1`.
- Verify Plugin Build #39 passed: [Actions run 47487328349](https://github.com/anonymous5-coder/git-sync-companion/actions/runs/47487328349). The version validation, dependency installation, TypeScript check, production build, generated-bundle consistency check, and workflow completed successfully.
- Automated Obsidian review of the exact 1.2.1 draft passed with zero errors, warnings, and recommendations (user-confirmed). The user published it through the Obsidian Developer Dashboard.
- The plugin is now confirmed visible both on the public Community listing and in the in-app Browse search. No further publication/indexing action is pending.
- README testing statement was updated and re-fetched for verification in commit `a089090355cd1b80b682b4508d97748fc1119ccf`. No other README changes were included in that update.

## 2. FAB / Boot Sync — resolved for the released version

The previous dirty-vault spinner defect involved state/timer handling:

- `canPush() === false` was incorrectly treated as proof that the working tree was clean.
- A pending success-reset timer could overwrite the actual syncing state.

The correction in source commit `36041ca6b80619684c8c67572c79a6501cdf34ce`:
1. Checks repository status before declaring success, preserving dirty, staged, and untracked state.
2. Clears the pending success-reset timer when actual queued sync begins.
3. Guards timeout callbacks against stale state/timer identity.
4. Reuses timer cleanup during unload.

The user confirmed that the current-main Obsidian preview reported zero errors, warnings, and recommendations; the generated bundle was installed; and device regression passed. Treat this correction as validated for the tested device and setup. Do not reopen without contradictory evidence.

## 3. Obsidian Git — separate latency investigation

### Environment and observed timings

- Obsidian: **1.15.1**
- Obsidian Git: **2.44.0**
- The installed Obsidian Git version is confirmed; do not leave version identification as an open task.
- The 5 December console log, `LOGS/console-log.realme 11 5G.2026-12-05.ndjson` (blob `7571ccf912110382272ea33c108885546cfe0caf`), recorded:
  - No-pull push intervals: **3.893 s** and **3.087 s**.
  - Pull-required run: one file pulled in **18.828 s**, followed by **44.513 s** between push-start and push-completion markers.
  - A later push began but has no completion entry in that log.
- The 44.513-second figure is an aggregate plugin-marker interval, not measured pure network-transfer time. The log does not provide pack size, object count, transferred bytes, or per-phase timings.

### Merge evidence and limits

A later Termux history output showed:

```text
09d5370 0daa240 cae80da Merge branch 'origin/main' into main
```

This establishes that the local vault history contains a merge commit. It does not establish that this particular merge was created by the earlier slow pull. Do not attribute the 44.513-second interval conclusively to a merge-triggered history walk without correlating the merge with that run.

### Dependency investigation

- Obsidian Git 2.44.0's tag-specific `package.json` declares `isomorphic-git: ^1.44.18`; its `pnpm-lock.yaml` resolves exactly **1.44.18**.
- Upstream [isomorphic-git PR #2458](https://github.com/isomorphic-git/isomorphic-git/pull/2458), “stop push from re-sending history after a merge,” merged on 23 November 2026 at 20:26:14 UTC and was released in isomorphic-git 1.44.19. Obsidian Git 2.44.0 was published earlier that day at 11:58:00 UTC. Its tag lockfile confirms it does not contain the PR #2458 fix.
- The Obsidian Git `master` branch was also observed declaring `^1.44.18` while its lockfile resolved 1.44.18. A semver range does not change the dependency selected by a reproducible pnpm build; the lockfile must be updated and a new plugin build/release produced.
- PR #2458 describes a mechanism consistent with the suspected post-merge push-history overhead. Its author reported an Android benchmark improvement from 256 seconds / 9.4 MB to 9 seconds / 8 KB after the fix. This is strong corroboration of the mechanism, not proof that it caused the user's specific 44.513-second interval.
- Obsidian Git 2.43.0 and 2.44.0 also include other mobile performance changes, including duplicate packfile-load avoidance in mobile history, fewer native filesystem calls, and reuse of native index stats. These are distinct from PR #2458.

### Next diagnostic action

The earlier vConsole capture attempt remained empty after restart. Before another deliberate sync test:

1. Verify console capture with a harmless `console.log("VCONSOLE_CAPTURE_TEST")` in the vConsole, and confirm that the marker is actually captured.
2. Preserve the existing logs and prepare a controlled test that distinguishes pull duration, push start, push completion, and resulting remote state.
3. Do not trigger another Boot Sync until the logging path is verified and the test is deliberately prepared.

The next investigation should capture enough evidence to distinguish history traversal, local Git processing, and network transfer. Do not infer a cause from the aggregate 44.513-second interval alone.

### Scope and constraints

- GitSync Companion delegates Git work to Obsidian Git's queue. Do not bypass that queue or introduce a second Git engine as a latency workaround.
- A report to the Obsidian Git maintainer about the stale locked dependency is a possible upstream path.
- A fork or upstream code change requires separate authorization. This assessment does not authorize either.

References:
- [Obsidian Git issue #609](https://github.com/Vinzent03/obsidian-git/issues/609)
- [isomorphic-git PR #2458](https://github.com/isomorphic-git/isomorphic-git/pull/2458)
- [Obsidian Git 2.44.0 package manifest](https://github.com/Vinzent03/obsidian-git/blob/2.44.0/package.json)
- [Obsidian Git 2.44.0 lockfile](https://github.com/Vinzent03/obsidian-git/blob/2.44.0/pnpm-lock.yaml)
- [Obsidian Git current package manifest](https://github.com/Vinzent03/obsidian-git/blob/master/package.json)
- [Obsidian Git current lockfile](https://github.com/Vinzent03/obsidian-git/blob/master/pnpm-lock.yaml)

## Current work status

| Workstream | Status |
|---|---|
| GitSync Companion 1.2.1 build and validation | **Passed** |
| GitHub Release 1.2.1 and release assets | **Published and verified** |
| Obsidian Developer Dashboard publication | **Complete** |
| Public Community listing | **Visible** |
| In-app Browse search | **Visible — confirmed by user** |
| README version/testing statement | **Updated and verified** |
| FAB / Boot Sync correction | **Validated on tested device** |
| Obsidian Git latency root cause | **Unconfirmed; separate investigation** |
| Obsidian Git upstream report or fork | **Not yet decided; fork requires authorization** |

## Next action

Continue only with the separate Obsidian Git latency investigation. First verify vConsole capture using the harmless marker, then prepare a controlled, instrumented sync test. The GitSync Companion 1.2.1 release and discovery workflow are complete.
