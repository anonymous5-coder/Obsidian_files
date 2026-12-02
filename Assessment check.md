
### 1\. Research: Getting GitSync Companion into Obsidian's Community Plugins

Supported on Android

I checked Obsidian's current official developer documentation.

There are three ways to distribute your plugin:

Method A — Manual installation

Available after publishing release files

* Download the three plugin files from GitHub.

* Place them inside `.obsidian/plugins/git-sync-companion/`.

* Enable the plugin in Obsidian.

No community-directory approval is needed.

Method B — BRAT beta distribution

Before official directory approval

BRAT allows beta testers to install plugins directly from GitHub repositories.

Useful for testing with other users before public listing.

Method C — Official Obsidian Community Plugins

Your intended long-term destination

Once accepted, users can:

* Open Obsidian on Android.

* Navigate to Settings → Community plugins.

* Select Browse.

* Search for GitSync Companion.

* Select Install, then Enable.

No manual file copying or Termux commands required.

Sources: Developer Documentation +2

### 2\. Official submission requirements

Obsidian's documented process is:

| Stage | Requirement                                                                |
| ----- | -------------------------------------------------------------------------- |
| 1     | Public GitHub repository                                                   |
| 2     | README, LICENSE and manifest                                               |
| 3     | Matching version in manifest and release tag                               |
| 4     | GitHub Release containing main.js, manifest.json and optionally styles.css |
| 5     | Sign in to Obsidian Community Directory                                    |
| 6     | Connect your GitHub account                                                |
| 7     | Submit the repository under Plugins                                        |
| 8     | Pass automated review and resolve errors                                   |
| 9     | Plugin becomes available in the Community Plugins directory                |

You only need to submit the initial version. Subsequent releases are distributed through GitHub and detected by the directory. Developer Documentation +2

Official resources:

* [Submit your plugin](https://docs.obsidian.md/Plugins/Releasing/Submit+your+plugin?utm_source=chatgpt.com)

* [Plugin submission requirements](https://docs.obsidian.md/community-directory/submission-requirements-for-plugins?utm_source=chatgpt.com)

* [Obsidian Community Directory](https://community.obsidian.md/?utm_source=chatgpt.com)

### clarification 

After setting and working on releases for repo. I want to clarify phase 2 weather I'm right or not , without missing anything.

* Phase 2 — Community directory publication

    Optional for GitHub hosting; needed for official directory discovery

    * Submit GitSync Companion to Obsidian.

    * Pass its automated review.

    * Get it listed in Community Plugins.

    * Install it directly from Obsidian Android.

One additional detail: Obsidian's directory review checks whether the release assets match the committed build. This makes build reproducibility an important requirement, not merely a documentation preference. Developer Documentation


---

# __

The central conclusion is consistent: Phase 1 is complete, and Phase 2 is the official Obsidian Community Plugins publication process. GitHub hosting and manual installation do not require Community Plugins approval; official directory listing is needed for discovery and direct installation through Obsidian's Browse interface.

### Important correction

The file describes the submission process as signing in to the Community Directory, connecting GitHub, and submitting the repository. That overall description is consistent with the current official process.

However, we should not use older instructions that say to open a pull request against `obsidianmd/obsidian-releases`. The current official documentation directs plugin developers to the Community Directory submission process instead. The old repository remains a directory data source, but it is not the submission route to follow. Developer Documentation +1

### 2\. Live repository assessment

I inspected the current public repository, `anonymous5-coder/git-sync-companion`, on its default branch, `main`.

Repository is public and accessible.

| Requirement              | Current finding                                                          |
| ------------------------ | ------------------------------------------------------------------------ |
| Public GitHub repository |                                                                          |
| Root README.md           |                                                                          |
| Root LICENSE             | — MIT                                                                    |
| Root manifest.json       |                                                                          |
| Plugin ID                | git-sync-companion — no prohibited obsidian substring                    |
| Manifest version         | 1.2.0                                                                    |
| Package version          | 1.2.0                                                                    |
| Minimum Obsidian version | 1.13.0 — needs a final compatibility-floor check                         |
| Mobile support           | isDesktopOnly: false                                                     |
| Manifest description     | Within the 250-character limit, ends with a period and contains no emoji |
| Release workflow         |                                                                          |
| GitHub release 1.2.0     |                                                                          |

The README, license and manifest are present in the root, as required by Obsidian's documentation. Developer Documentation +1

### Build and release workflow

I inspected the actual `.github/workflows/release.yml`.

It performs these checks:

* Installs dependencies with `npm ci`.

* Validates that the manifest, package, lockfile and release tag versions match.

* Runs the TypeScript type-check.

* Builds the plugin.

* Checks that the generated `main.js` matches the committed file.

* Generates artifact attestations.

* Creates a draft GitHub release with `main.js`, `manifest.json` and `styles.css`.

The build-reproducibility safeguard is implemented.

### 4\. Correct Phase 2 execution sequence

The current official process can be:

* Publish GitHub release `1.2.0`

    The release tag must exactly match the manifest version. Attach `main.js`, `manifest.json` and optionally `styles.css`.

* Set up the Obsidian Community Directory account

    Sign in with an Obsidian account and connect the GitHub account that owns the repository.

* Submit GitSync Companion

    Use the directory's Plugins section and submit the repository URL, selecting the appropriate owner.

* Resolve automated review feedback

    Correct any reported issues. If a new release is needed, increment the version and publish a corresponding release.

* Confirm publication

    Verify that GitSync Companion appears in the Community Plugins directory and can be found through Obsidian's Browse interface.

These steps follow the current official submission documentation. Developer Documentation +2

Official references:

* [Submit your plugin](https://docs.obsidian.md/plugins/releasing/submit-plugin?utm_source=chatgpt.com)

* [Submission requirements for plugins](https://docs.obsidian.md/community-directory/submission-requirements-for-plugins?utm_source=chatgpt.com)

* [Developer policies](https://docs.obsidian.md/community-directory/developer-policies?utm_source=chatgpt.com)

* [Set up and claim your Community Directory profile](https://docs.obsidian.md/community-directory/set-up-and-claim?utm_source=chatgpt.com)

### 5\. Updated project status

| Phase                                              | Status |
| -------------------------------------------------- | ------ |
| Phase 1 — Release readiness and Android validation |        |
| Phase 2 — Repository submission preparation        |        |
| Phase 2 — GitHub release                           |        |
| Phase 2 — Directory submission                     |        |
| Phase 2 — Automated review and publication         |        |


The release preconditions are nearly satisfied:

| Check                               | Result                              |
| ----------------------------------- | ----------------------------------- |
| manifest.json version               | 1.2.0                               |
| package.json version                | 1.2.0                               |
| package-lock.json top-level version | 1.2.0                               |
| Local 1.2.0 tag                     | Absent                              |
| Remote 1.2.0 tag                    | No result; appears absent           |
| Working tree                        | Clean                               |
| Current branch                      | main, synchronized with origin/main |



 the lock-root version is `1.2.0` and both commit hashes matches as well, we can create the annotated `1.2.0` tag at the verified `main` commit and push only that tag. No branch creation or branch push is needed.



# ---

Obsidian 1.15.1 was the version used during your Android testing.

We made a conservative compatibility adjustment:

* Previous `minAppVersion`: `1.13.0`

* New `minAppVersion`: `1.15.1`

This makes the declared minimum match the oldest version we have confirmed working. It does not establish that versions 1.13.0–1.15.0 are incompatible; they simply have not been verified.

### 2\. Changes committed to GitHub

* Updated `minAppVersion` to `1.15.1`.

* Kept plugin version at `1.2.0`.

* Kept the plugin ID and other metadata unchanged.


### 3\. Release readiness: one important workflow detail

The release workflow is configured to:

* Run when a version tag is pushed.

* Validate the version.

* Run TypeScript checks.

* Build the plugin.

* Verify the generated `main.js`.

* Generate artifact attestations.

* Create a draft GitHub release with the three plugin files.

That final draft must be manually published. Obsidian's submission process requires an actual GitHub release with downloadable assets, not merely a draft. Developer Documentation +1


### 4\. Current Phase 2 status

| Task                                    | Status |
| --------------------------------------- | ------ |
| Review official submission requirements |        |
| README network disclosure               |        |
| Android testing documentation           |        |
| Minimum Obsidian version adjustment     |        |
| GitHub release tag 1.2.0                |        |
| Release workflow execution              |        |
| Publish draft release                   |        |
| Community Directory submission          |        |
| Automated review and publication        |        |


### 5\. Next operation

The next operation is to create and push the exact tag:

`1.2.0`

This will trigger the release workflow. Once its checks pass, we can publish the resulting draft and proceed to the Community Directory submission.

Official submission reference: [Obsidian — Submit your plugin](https://docs.obsidian.md/Plugins/Releasing/Submit%20your%20plugin?utm_source=chatgpt.com).

Phase 1 remains complete. Phase 2 is now actively underway, with repository preparation committed and release creation as the next gate.

