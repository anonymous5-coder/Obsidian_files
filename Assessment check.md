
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

Worked for 49s

I compared `Assessment check.md` against the project summary and the available prior-conversation context.

The central conclusion is consistent: Phase 1 is complete, and Phase 2 is the official Obsidian Community Plugins publication process. Your attached document also identifies an important distinction that should remain explicit: GitHub hosting and manual installation do not require Community Plugins approval; official directory listing is needed for discovery and direct installation through Obsidian's Browse interface.

There are, however, a few details to reconcile before submitting anything—especially the GitHub release status and the release-build verification requirement.

### 1\. Assessment: attached file versus stored project context

| Subject                   | Attached file                                      | Stored project context                                   | Assessment                                                    |
| ------------------------- | -------------------------------------------------- | -------------------------------------------------------- | ------------------------------------------------------------- |
| Intended distribution     | Official Community Plugins directory               | User selected this as the primary long-term distribution | Agrees                                                        |
| Manual installation       | Available without directory approval               | Already used to install v1.2.0 on Android                | Agrees                                                        |
| BRAT                      | Optional beta distribution before official listing | Not selected as the primary publication route            | Agrees                                                        |
| Required repository files | README.md, LICENSE, manifest.json                  | These were part of the earlier release-readiness checks  | Agrees                                                        |
| Version and release       | Release tag must match manifest version            | v1.2.0 is the intended release version                   | Agrees                                                        |
| Release assets            | main.js, manifest.json, optional styles.css        | Release workflow is configured to attach all three       | Agrees                                                        |
| Automated review          | Required before directory listing                  | Phase 2 has not started                                  | Agrees                                                        |
| Build reproducibility     | Release assets should match the committed build    | CI run #14 passed generated-bundle comparison            | Agrees, but this must also be verified for the actual release |

### Important correction to the attached document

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

This is a good release design. CI run #14 was already recorded as successful in the project context.

The build-reproducibility safeguard is therefore implemented. One qualification: the official submission requirements I checked do not explicitly describe a particular build-reproducibility test as a separate mandatory checklist item. It is nevertheless important evidence of release integrity.

### 3\. Additional requirements missing from the attached checklist

Your document captures the main submission sequence, but it does not contain the entire current submission policy.

Three areas need attention:

A. Network-use disclosure

Obsidian requires the README to clearly disclose network use, including which remote services are used and why. GitSync Companion delegates synchronization to Obsidian Git, so the README should explain that remote Git operations use the remote configured by the user through Obsidian Git.

The README currently describes synchronization and network-related behavior, but its disclosure could be more explicit. Developer Documentation

B. Minimum Obsidian version

The manifest currently specifies `minAppVersion: 1.13.0`. Obsidian requires this to represent the minimum version actually supported by the plugin—not merely a version that appears in the manifest. Developer Documentation

C. Testing documentation

The README currently says:

> v1.2.0 — owner-tested on one Android phone (not itemized); desktop `quit` handling is untested.

That wording should be revisited now that you have confirmed the Android acceptance tests and compatibility checks passed. We should document the verified Android testing without claiming untested desktop behavior.

The README already discloses the use of Obsidian Git's internal, undocumented interfaces and the resulting compatibility risk. That is worth retaining.

### 4\. Correct Phase 2 execution sequence

The current official process is:

* Finish pre-submission repository checks

    Resolve the README disclosures and verify the minimum supported Obsidian version.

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

My assessment: Your attached file is substantially correct. It does not need to be replaced, but the additional requirements and the updated account of Android testing should be incorporated into our execution checklist.

### One detail I need before finalizing the pre-submission changes

What exact Obsidian app version was installed when you passed the Android tests? This matters because the manifest's `1.13.0` minimum needs to be justified independently of the fact that the current installation works.

I will keep the repository on `main` and will not create an unnecessary branch.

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

The release workflow also checks `package-lock.json`'s root package version (`packages[""].version`). That specific value wasn't printed in your output, so verify it before creating the tag.


 the lock-root version is `1.2.0` and both commit hashes matches as well, we can create the annotated `1.2.0` tag at the verified `main` commit and push only that tag. No branch creation or branch push is needed.

