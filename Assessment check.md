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
| Release workflow (`.github/workflows/release.yml`) | Complete       | Configured and verified                                             |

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
* **Phase 2 — Community Directory Submission & Review:** In Progress (Tag `1.2.0`, GitHub Release `1.2.0`, and directory submission are complete; blocked on passing the autonomous Obsidian review check for public listing)

| Phase 2 Milestone                                                  | Status                                                                                                                                   |
| :----------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------- |
| Create and push exact Git tag `1.2.0`                              | Complete                                                                                                                                 |
| Run automated release workflow & verify build checks               | Complete                                                                                                                                 |
| Manually publish GitHub Release `1.2.0`                            | Complete                                                                                                                                 |
| Connect GitHub & submit repository in Obsidian Community Directory | Complete                                                                                                                                 |
| Pass autonomous Obsidian review check for public directory listing | **Blocked / Pending** (Failed automated review acceptance across 3 review runs: 1 release-level check and 2 `main`-branch review checks) |

---

## Official References

* [Obsidian Developer Docs — Submit your plugin](https://docs.obsidian.md/Plugins/Releasing/Submit+your+plugin)
* [Obsidian Developer Docs — Submission requirements for plugins](https://docs.obsidian.md/community-directory/submission-requirements-for-plugins)
* [Obsidian Developer Docs — Developer policies](https://docs.obsidian.md/community-directory/developer-policies)
* [Obsidian Developer Docs — Set up and claim your Community Directory profile](https://docs.obsidian.md/community-directory/set-up-and-claim)
* [Obsidian Community Directory](https://community.obsidian.md/)
