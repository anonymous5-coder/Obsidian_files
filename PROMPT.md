Publish task. The standalone plugin repo ~/projects/git-sync-companion is not under git yet. Prepare it for a public GitHub repo, up to a local commit. Don't push; I'll push myself.
Rules: don't touch the vault (/storage/emulated/0/Documents/Obsidian) or its git; never print or store any token or credential; paste raw output; don't claim anything works on devices (the plugin is owner-tested on one Android phone; desktop quit is untested unless I say otherwise).
1. List the repo (excluding node_modules) and read package.json, manifest.json, README.md, LICENSE, esbuild.config.mjs.
2. Secrets and personal-data check on everything that would be committed: grep -rIn (excluding node_modules) for ghp_, github_pat_, token, password, Keys, private, email addresses, and local home paths. Confirm no data.json or .env. Report every hit.
3. .gitignore: node_modules/, data.json, .env, *.log, backups. Keep main.js tracked (it is the distributable).
4. README.md: surgically fix stale claims (grep: 30ms, pagehide, SIGKILL, ~300, "exit sentry", Two-Pillar, t=2.0s, natively, index.lock). Add a short honest status line. Don't rewrite otherwise.
5. Check manifest.json has id, name, version, minAppVersion, description, author, isDesktopOnly; report problems; don't change the id.
6. git init -b main; set repo-local user.name "<YOUR NAME>" and user.email "<YOUR NOREPLY EMAIL>".
7. git add an explicit file list (not -A); show git status and git diff --cached --stat; commit "Initial commit: GitSync Companion".
8. Print the exact commands for me to run: git remote add origin https://github.com/<USER>/<REPO>.git, then git push -u origin main. Put no token in the URL.