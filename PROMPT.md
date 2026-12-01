Publish task. The standalone plugin repo ~/projects/git-sync-companion is not under git yet. Prepare it for a public GitHub repo, up to a local commit. Don't push; I'll push myself over SSH.
Rules: don't touch the vault (/storage/emulated/0/Documents/Obsidian) or its git (a read-only cmp of the deployed main.js is the only allowed access); never print, read or store any token, credential or private key (don't open ~/.ssh keys); paste raw output; don't claim anything works on devices (the plugin is owner-tested on one Android phone; desktop quit is untested).
1. List the repo (excluding node_modules) and read package.json, manifest.json, README.md, LICENSE, esbuild.config.mjs.
2. Secrets and personal-data check on everything that would be committed: grep -rIn (excluding node_modules and package-lock.json) for ghp_, github_pat_, token, password, Keys, private, real email addresses (use a proper email regex), and local home paths. Confirm no data.json or .env. Report every hit. If anything looks like a credential, STOP and report before doing anything else.
3. .gitignore: node_modules/, data.json, .env, *.log, backups. Keep main.js tracked (it is the distributable).
4. README.md: surgically fix stale claims (grep: 30ms, pagehide, SIGKILL, ~300, "exit sentry", Two-Pillar, t=2.0s, natively, index.lock). Add a short honest status line. Don't rewrite otherwise.
5. Check manifest.json has id, name, version, minAppVersion, description, author, isDesktopOnly; report problems; don't change the id. Report the author/authorUrl values and the LICENSE copyright holder so I can confirm what becomes public.
6. cmp the repo main.js against the deployed /storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js (read-only) and report the result.
7. git init -b main; set repo-local user.name "YOUR NAME" and user.email "YOUR-NOREPLY-EMAIL".
8. git add an explicit file list (not -A); show git status and git diff --cached --stat; commit "Initial commit: GitSync Companion"; then print git log -1 --format='%an <%ae>'.
9. Optionally run `ssh -T git@github.com` and report its one-line result (it pushes nothing). Then print the exact commands for me to run: git remote add origin git@github.com:USER/REPO.git, then git push -u origin main.

(Do all the operations by SSH)