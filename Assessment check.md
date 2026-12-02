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

| Check / Requirement | Current Status | Details |
| :--- | :--- | :--- |
| Public GitHub repository | Complete | Public and accessible on `main` |
| Root `README.md` | Complete | Present in repository root (includes network disclosure) |
| Root `LICENSE` | Complete | Present in repository root (MIT) |
| Root `manifest.json` | Complete | Present in repository root |
| Plugin ID | Complete | `git-sync-companion` (no prohibited `obsidian` substring) |
| Manifest version | Complete | `1.2.0` |
| `package.json` version | Complete | `1.2.0` |
| `package-lock.json` top-level version | Complete | `1.2.0` |
| Minimum Obsidian version (`minAppVersion`) | Complete | Updated from `1.13.0` to `1.15.1` to match verified Android testing |
| Mobile support | Complete | `isDesktopOnly: false` (verified on Obsidian 1.15.1 Android) |
| Manifest description | Complete | Under 250 characters, ends with a period, contains no emoji |
| Working tree & branch sync | Complete | Working tree clean; `main` synchronized with `origin/main` |
| Release workflow (`.github/workflows/release.yml`) | Complete | Configured and verified |
| Git tag `1.2.0` | Pending (Next Step) | Absent locally and remotely; ready to tag at verified `main` commit |
| GitHub Release `1.2.0` | Pending | Will be created as a draft by the workflow, then manually published |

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

> **Important Workflow Note:** The workflow produces a **draft** release. You must manually publish the draft release on GitHub before submitting to the Community Directory, as Obsidian requires a published release with downloadable assets.

---

## 4. Phase Execution Status

* **Phase 1 — Release Readiness & Android Validation:** Complete
* **Phase 2 — Community Directory Publication:** In Progress (Repository prep committed; tag & release creation is the immediate next gate)

| Phase 2 Milestone | Status |
| :--- | :--- |
| Review official Obsidian submission requirements | Complete |
| README network disclosure & Android testing documentation | Complete |
| Minimum Obsidian version adjustment (`1.15.1`) | Complete (Committed to `main`) |
| Create and push exact Git tag `1.2.0` | **Next Action** |
| Execute automated release workflow & verify checks | Pending |
| Manually publish the draft GitHub Release `1.2.0` | Pending |
| Connect GitHub & submit repository in Obsidian Community Directory | Pending |
| Resolve automated review feedback & confirm directory listing | Pending |

---

## 5. Step-by-Step Execution Sequence

1. **Create and push the annotated `1.2.0` tag:**
   Tag the verified commit on `main` as `1.2.0` and push only that tag (`git push origin 1.2.0`). No new branch creation is needed.
2. **Publish GitHub Release `1.2.0`:**
   Wait for `.github/workflows/release.yml` to pass all checks, then open the generated draft release on GitHub and click **Publish release** (confirming `main.js`, `manifest.json`, and `styles.css` are attached).
3. **Set up Obsidian Community Directory profile:**
   Sign in to the [Obsidian Community Directory](https://community.obsidian.md/) with your Obsidian account and connect the GitHub account owning `anonymous5-coder/git-sync-companion`.
4. **Submit the plugin:**
   Under the directory's **Plugins** section, submit the repository URL (`https://github.com/anonymous5-coder/git-sync-companion`). *(Note: Do not open a pull request against `obsidianmd/obsidian-releases`; that legacy workflow is no longer used for new submissions.)*
5. **Resolve automated review & verify publication:**
   Address any automated review findings (if code changes are needed, bump the version and publish a matching GitHub release). Once approved, verify that **GitSync Companion** appears in Obsidian's **Community plugins → Browse** menu. Subsequent updates will be detected automatically from new GitHub releases.

---

## Official References

* [Obsidian Developer Docs — Submit your plugin](https://docs.obsidian.md/Plugins/Releasing/Submit+your+plugin)
* [Obsidian Developer Docs — Submission requirements for plugins](https://docs.obsidian.md/community-directory/submission-requirements-for-plugins)
* [Obsidian Developer Docs — Developer policies](https://docs.obsidian.md/community-directory/developer-policies)
* [Obsidian Developer Docs — Set up and claim your Community Directory profile](https://docs.obsidian.md/community-directory/set-up-and-claim)
* [Obsidian Community Directory](https://community.obsidian.md/)
