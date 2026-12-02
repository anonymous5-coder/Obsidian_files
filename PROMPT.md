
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

