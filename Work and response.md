
● Read(/storage/emulated/0/Documents/Obsidian/PROMPT.md)
  ⎿  Read 17 lines
● Bash(git -C /storage/emulated/0/Documents/Obsidian --no-optional-locks status -s && git -C /storage/emulated/0/Documents/Obsidian
--no-optional-locks log --oneline -5) (ctrl+o to collapse)
  ⎿  Created At: 2026-12-01T12:17:16Z
     Completed At: 2026-12-01T12:17:22Z
     Command exited with code 0.

     Command output:
     9feecc3 (HEAD -> main) vault backup: 2026-12-01 17:45:23
     2fbc0bf (origin/main, origin/HEAD) vault backup: 2026-11-29 09:02:13
     71e2f22 vault backup: 2026-11-29 08:58:11
     bd34c30 vault backup: 2026-11-28 14:49:07
     40484a4 vault backup: 2026-11-28 14:48:29 (ctrl+o to collapse)

▾ Thought for 9s, 465 tokens
  Requirements review indicates the instruction file is self-contained. Initial approach requires inspecting external type
  signatures and compiled source artifacts in parallel to verify module contracts.

● Bash(python3 -c '
dts = open("/data/data/com.termux/files/home/projects/git-sync-companion/node_modules/obsidian/obsidian.d.ts").read()
import re
for pat in ["interface Tasks", "class Tasks", "on(name: \x27quit\x27", "quit\x27"]:
    idx = dts.find(pat)
    print(f"=== dts {pat} (idx={idx}) ===")
    if idx != -1:
        print(dts[max(0,idx-100):idx+500])

ogit = open("/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/obsidian-git/main.js").read()
for label, pat, before, after in [
    ("PromiseQueue kickstart", "this.tasks.push(", 120, 450),
    ("commit & performCommit", "async commit(e){", 40, 2200),
    ("Li & zV", "async function Li(", 20, 800),
    ("runReadyGitAction", "runReadyGitAction(e){", 20, 250),
]:
    idx = ogit.find(pat)
    print(f"=== ogit {label} (idx={idx}) ===")
    if idx != -1:
        print(ogit[max(0,idx-before):idx+after])
')
  ⎿  <output +98 lines>
     /**
      * The wor
     === ogit PromiseQueue kickstart (idx=325426) ===
     ,yO=nt(require("path"),1);g();var Pt={};g();var

bh=class{constructor(){this.tasks=[];this.currentTask=null}addTask(e,t){this.tasks.push({task:e,onFinished:n=>{t&&t(n)}}),this.kick
start()}kickstart(){if(this.currentTask!==null||this.tasks.length===0)return;let

e=this.tasks.shift();this.currentTask=Promise.resolve().then(()=>e.task()).then(t=>{try{e.onFinished(t)}catch(n){console.error(n)}}
,t=>{console.error("Unhandled
     PromiseQueue task rejection",t);try{e.onFinished(void
     0)}catch(n){console.error(n)}}).finally(()=>{this.currentTask=null,this.kickstart()})}clear(){t
     === ogit commit & performCommit (idx=789595) ===
     "}),{status:"nothing-to-push",commit:s}}async commit(e){let t=await this.runReadyGitAction(()=>this.performCommit(e));return
     t.status==="success"&&this.reportCommitResult(t.value),t}async
     performCommit({fromAuto:e,requestCustomMessage:t=!1,mode:n="all",commitMessage:i,amend:s=!1}){let o=await

this.plugin.updateCachedStatus(),a=this.plugin.state.mergeInProgress,l=e?aT(this.plugin.settings.autoCommitGlobs):[];e&&this.plugin
.settings.autoCommitGlobMode==="include"&&l.length===0&&(n="staged");let

c=o.staged,u=o.changed,f=this.resolveCommitMode(n,c.length+o.stagedOutsideVault);if(e&&a){if(o.conflicted.length+o.conflictedOutsid
eVault>0)throw
     new Xn(o.conflicted,new Error("Automatic commit stopped because of unresolved
     conflicts"));return{status:"skipped",reason:"merge-in-
progress"}}if(f==="nothing"&&a&&n==="smart"&&(f="staged"),f==="nothing")return{status:"nothing-to-commit",reason:"nothing-
staged"};let
     d=f==="staged",h=e&&!d?{mode:this.plugin.settings.autoCommitGlobMode,globs:l}:void 0;if(h){let m=await
     this.plugin.gitManager.selectAutoCommitFiles(o,h);u=m.files,h=m.selection}if(await
     this.plugin.tools.hasTooBigFiles(d?c:[...c,...u]))return{status:"skipped",reason:"files-too-
large"};if((d?0:u.length)+c.length+o.stagedOutsideVault!==0||a){let

m=i!=null?i:e?this.plugin.settings.autoCommitMessage:this.plugin.settings.commitMessage,w=e&&this.plugin.settings.customMessageOnAu
toBackup||t;if(!w&&this.plugin.gitManager
     instanceof Ze&&this.plugin.settings.commitMessageScript&&(m=await
     this.getMessageFromScript(m)),w||!e&&!(m!=null&&m.trim())){!this.plugin.settings.disablePopups&&e&&new Un.Notice("Auto
     backup: Please enter a custom commit message. Leave empty to abort");let v=await new
     Qm(this.plugin).openAndGetResult();if(v!=null&&v!=""&&v!="...")m=v;else throw new
     Fr.UserCanceledError}if(!m||m.trim()==="")throw new Fr.UserCanceledError;let y;return d?y=await
     this.plugin.gitManager.commit({message:m,amend:s}):y=await
     this.plugin.gitManager.commitAll({message:m,status:o,unstagedFiles:u,selection:h,amend:s}),this.plugin.gitManager instanceof
     Ze&&await
     this.plugin.updateCachedStatus(),this.plugin.app.workspace.trigger("obsidian-git:refresh"),y===0&&!a?{status:"nothing-to-
commit",reason:"no-changes"}:{status:"committed
     === ogit Li & zV (idx=778564) ===
     [j_.of(e),mO]}};g();async function Li(r,e){try{return{status:"success",value:await e()}}catch(t){return await
     zV(r,t),{status:t instanceof Fr.UserCanceledError?"cancelled":"failed"}}}async function zV(r,e){if(!(e instanceof
     Fr.UserCanceledError)){if(e instanceof Xn){let t=e.files;try{t=(await
     r.updateCachedStatus()).conflicted}catch(n){console.error("Failed to refresh conflict status",n)}r.log("Git
     conflict:",e.cause),r.handleConflict(t);return}if(e instanceof Hl){r.handleNoNetworkError(e);return}if(e instanceof
     Fr.PushRejectedError){r.log("Push rejected:",e),r.displayError(e.data.reason==="tag-exists"?"Push rejected because the tag
     already exists on the remote.":"Push rejected. Pull changes from the remote, resolve any conflicts, then push
     again.");return}r.displayError(e)}}g();var Un=require("obsidian"),ng=
     === ogit runReadyGitAction (idx=786819) ===
     g clone.");return}}}runReadyGitAction(e){return Li(this.plugin,async()=>await
     this.plugin.isAllInitialized()?e():{status:"skipped",reason:"not-ready"})}async listChangedFiles(){let e=await
     this.runReadyGitAction(async()=>{let t=await this.plugin.updateCachedStatus(),n=t
● Read(/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js)
  ⎿  Read 190 lines
● Read(/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js)
  ⎿  Read 51 lines
● Read(~/projects/git-sync-companion/src/main.ts)
  ⎿  Read 190 lines
● Bash(cd /storage/emulated/0/Documents/Obsidian
echo "=== grep proposals for does not register | suspected ==="
grep -n -i -E "does not register|suspected" GIT_SYNC_ARCHITECTURE_PROPOSAL.md GIT_SYNC_COMPANION_PROPOSAL.md || true
echo "=== cmp vault vs repo main.js ==="
cmp .obsidian/plugins/git-sync-companion/main.js ~/projects/git-sync-companion/main.js && echo "BYTE-IDENTICAL"
)                                                                                                                    (ctrl+o to
collapse)
  ⎿  <output +5 lines>
     === grep proposals for does not register | suspected ===
     GIT_SYNC_ARCHITECTURE_PROPOSAL.md:10:> **Execution Status:** **NEW-STATE ARCHITECTURAL SYNTHESIS — LIVE CODEBASE DEPLOYED
     (owner-tested on-device 2026-11-28 (not itemized); desktop quit not device-tested; does not register via `tasks`)**
     GIT_SYNC_ARCHITECTURE_PROPOSAL.md:62:  - **Airplane-Mode / Offline & Mid-Sync End States:** If edits occur during sync
     (`hasEditsDuringSync`), FAB ends **🟠 Orange (`dirty`)**. Otherwise, if local unpushed commits remain (`canPush() === true`,
     e.g., local commit succeeded before pull/push failed offline), FAB ends **🔵 Blue (`committed`)**. *(Suspected code bug: if
     `canPush()` is `false` on a clean vault and offline pull fails, `obsidian-git` catches `NoNetworkError` internally so the
     `else` branch falls through to `showSuccessFeedback()`, showing **🟢 Green**).*
     GIT_SYNC_ARCHITECTURE_PROPOSAL.md:69:* Empirical benchmarks (single measurements on Realme RMX3780): an isomorphic-git
     commit takes ~1,884ms on Android scoped storage, while a Recent Apps swipe-out delivers process termination via SIGKILL in
     ~657ms. (Desktop ~30ms is an estimate; desktop quit is not device-tested; does not register via `tasks`).
     GIT_SYNC_COMPANION_PROPOSAL.md:9:> **Status:** **NEW-STATE ARCHITECTURE SPECIFICATION — LIVE CODEBASE DEPLOYED (owner-tested
     on-device 2026-11-28 (not itemized); desktop quit not device-tested; does not register via `tasks`)**
     GIT_SYNC_COMPANION_PROPOSAL.md:94:* 🟢 **Green Checkmark (`.gitsync-fab-success`):** Synced cleanly with GitHub remote
     (resets to Idle after `2000ms` via `successResetTimer`). *(Suspected code bug: if `canPush()` is `false` on a clean vault
     and offline pull fails, `obsidian-git` catches `NoNetworkError` internally and `finally` falls through to
     `showSuccessFeedback()` -> Green).*
     GIT_SYNC_COMPANION_PROPOSAL.md:103:* Listens to `document` `visibilitychange` (`document.visibilityState === "hidden"`)
     across platforms and `app.workspace.on("quit")` (desktop quit is not device-tested; does not register via `tasks`).
     GIT_SYNC_COMPANION_PROPOSAL.md:138:* **Device Test Status:** owner-tested on-device 2026-11-28 (not itemized). Desktop quit
     handler: not device-tested; does not register via `tasks`.
     === cmp vault vs repo main.js ===
     BYTE-IDENTICAL (ctrl+o to collapse)

▾ Thought for 6s, 192 tokens
  Assumed return structures of commit routines appear incomplete without viewing full conditional branches. Traces need the entire
  commit execution block and mode resolution logic to map every possible exit state accurately.

● Bash(python3 -c '
ogit = open("/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/obsidian-git/main.js").read()
for pat in ["async commit(e){", "resolveCommitMode("]:
    idx = ogit.find(pat)
    print(f"=== {pat} ===")
    print(ogit[idx:idx+3200 if pat.startswith("async commit") else idx+800])
'
echo "=== triggerLocalCommit callers in vault main.js ==="
grep -n -C 2 "triggerLocalCommit" /storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js
echo "=== end of REPORT.md & TECHNICAL_CHANGE_REPORT.md ==="
tail -n 10 /storage/emulated/0/Documents/Obsidian/REPORT.md
echo "---"
tail -n 8 /storage/emulated/0/Documents/Obsidian/TECHNICAL_CHANGE_REPORT.md
)                                                                                                                     (ctrl+o to
collapse)
  ⎿  <output +55 lines>
       * `TECHNICAL_CHANGE_REPORT.md:90` — **history** (§5 documenting reverted `5442bd1` attempt)
     ---
        * Based on empirical measurements showing `isomorphic-git:commit` takes **~1,884ms** while Recent Apps swipe-out kills
     the process via `SIGKILL` in **~657ms** (single measurements on Realme RMX3780), commit `5442bd1` removed mobile
     `visibilitychange` and `pagehide` exit handlers, attempting to adopt a strict "Two-Pillar" (FAB + Boot Sync) model.
     2. **Reversal to Best-Effort Model:**
        * The removal was reverted because auto-commit on app switching and backgrounding actually works in practice (observed by
     the owner). Android does not immediately kill backgrounded applications during normal app switches or screen locks, giving
     sufficient time for the local commit to succeed.
        * Only rapid Recent Apps swipe-out cuts the commit short (~657ms vs ~1.9s). In that edge case, `flushActiveEditor()` has
     already saved file contents to disk (~150ms), and the Boot Engine cleanly commits and pushes the leftovers on next startup
     (observed recovery: commit `bc06072`).
        * The redundant `pagehide` handler was cleanly removed (mobile commits on `visibilitychange` only). Desktop
     `workspace.on("quit")` remains active (not device-tested; does not register via `tasks`).


     * **2026-11-28 Device Test Update:** Owner tested the plugin on-device on 2026-11-28 (not itemized); desktop quit handler
     remains not device-tested (does not register via `tasks`). (ctrl+o to collapse)

▾ Thought for 16s, 1.9k tokens
  Tracing the task execution structure in `obsidian-git/main.js`, specifically how `gitActions.commit()` interacts with
  `PromiseQueue.addTask()`. The queue implementation pushes tasks and invokes a kickstart method, but execution stalls because
  condition checks on `this.currentTask` fail to clear properly.

  Inspection of the task queue settlement logic confirms that `onFinished` correctly receives the resolution value of `commit()`.
  Tracing `commit()` reveals it delegates to `runReadyGitAction()`, wrapping execution outcomes in a status object. However, the
  catch block in the surrounding wrapper function remains incomplete, potentially masking underlying error states.

  The wrapper logic returns an outer envelope containing a status property alongside a nested inner result. Initial assumptions
  assumed direct status mapping, but execution outcomes are instead encapsulated within a success or failure wrapper layer that
  handles errors globally before queue settlement.

  Fallback branch executes `executeCommandById` asynchronously and resolves to null, masking actual execution outcomes.
  Investigating whether this legacy command path bypasses status checks or risks false success states during missing plugin
  properties.

● Bash(python3 -c '
ogit = open("/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/obsidian-git/main.js").read()
for ev in ["refs-changed", "head-change"]:
    print(f"=== {ev} ===")
    idx = 0
    while True:
        idx = ogit.find(ev, idx)
        if idx == -1: break
        print(ogit[max(0,idx-120):idx+120])
        print("---")
        idx += 1
')                                                                                                  (ctrl+o to collapse)
  ⎿  <output +62 lines>
     >{await this.git.reset(["--soft",n.ref]),await
     this.git.raw(["commit","-C",l]),this.app.workspace.trigger("obsidian-git:head-change"),this.app.workspace.trigger("obsidian-
git:refs-changed")})}async
     getUnpushedCommits(){let t=await this.getC
     ---
     nly-file-view","cm-s-obsidian","mod-cm6","markdown-source-view"),this.registerEvent(this.app.workspace.on("obsidian-git:head-
change",()=>{this.editor||this.renderFile().catch(i=>this.plugin.displayError(i))}))}getViewType(){return
     mo.type}g
     ---
     rInfoProvider)==null?void 0:t.trackChanged(e))})}createHeadChangeEvent(){return
     this.plg.app.workspace.on("obsidian-git:head-change",()=>{this.refreshLineAuthorViews()})}createCssRefreshHandler(){return
     this.plg.app.workspace.on("css-change
     ---
     t:refresh",()=>{this.refresh().catch(t=>this.displayError(t))})),this.registerEvent(this.app.workspace.on("obsidian-git:head-
change",()=>{this.refreshUpdatedHead()})),this.registerEvent(this.app.workspace.on("file-menu",(t,n,i)=>{this.handl
     ---
     editorIntegration.onReady(),this.app.workspace.trigger("obsidian-git:refresh"),this.app.workspace.trigger("obsidian-git:head-
change"),this.app.workspace.trigger("obsidian-git:refs-changed"),!t&&this.settings.autoPullOnBoot&&!s&&this.promise
     --- (ctrl+o to collapse)

▾ Thought for 6s, 166 tokens
  Comparing implementation details reveals a critical discrepancy in commit behaviors between platforms. Isomorphic-git triggers a
  reference change event during execution, which may collide with ongoing local commit routines. Tracing the method definition to
  isolate race conditions caused by overlapping event loops.

● Bash(python3 -c '
ogit = open("/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/obsidian-git/main.js").read()
i = ogit.find("async commitAll(")
print("commitAll 1:", ogit[i:i+900])
i2 = ogit.find("async commitAll(", i+1)
print("commitAll 2:", ogit[i2:i2+900])
')                                                                                                  (ctrl+o to collapse)
  ⎿  Created At: 2026-12-01T12:18:24Z
     Completed At: 2026-12-01T12:18:28Z
     Command exited with code 0.

     Command output:
     commitAll 1: async commitAll({message:t,status:n,unstagedFiles:i,selection:s,amend:o}){return await
     this.checkAuthorInfo(),await
     this.stageAll({status:n,unstagedFiles:i,selection:s}),this.commit({message:t,amend:o})}selectAutoCommitFiles(t,n){let
     i=P0(n);return Promise.resolve({files:t.changed.filter(s=>i(s.path)),selection:n})}async commit({message:t,amend:n}){return
     this.withGitOperation(2,async()=>{try{await this.checkAuthorInfo();let i=await this.formatCommitMessage(t),s=await
     this.getMergeHeads(),o;s.length>0&&(o=[await this.resolveRef("HEAD"),...s]);let a=await
     this.wrapFS(ge.commit({...this.getRepo(),message:i,amend:n,parent:o})),l=await this.getCommittedFilesCount(a);return await
     this.clearMergeState(),this.plugin.setPluginState({mergeInProgress:!1}),this.app.workspace.trigger("obsidian-git:refs-
changed"),l}catch(i){throw
     i instanceof Fr.UnmergedPathsError?new Xn(i.data.filepaths,i):i}})}asyn
     commitAll 2: async commitAll({message:t,status:n,unstagedFiles:i,selection:s,amend:o}){return
     this.withGitOperation(2,async()=>{if(this.plugin.settings.updateSubmodules){let l=await this.getSubmodulePaths();for(let c
     of l)await this.git.cwd({path:c,root:!1}).add("-A"),await this.git.cwd({path:c,root:!1}).commit(await
     this.formatCommitMessage(t))}if((s==null?void 0:s.mode)==="include")i==null&&(s=(await
     this.selectAutoCommitFiles(n!=null?n:await this.status(),s)).selection),s.globs.length>0&&await
     this.git.add(["-A","--",...s.globs.map(l=>`:(glob)${l}`)]);else if(s!=null&&s.globs.length)await
     this.git.add(["-A","--",".",...s.globs.map(l=>`:(exclude,glob)${l}`)]);else{let l=this.getVaultPathspec();await
     this.git.add(l==null?"-A":["-A","--",l])}let a=await this.git.commit(await
     this.formatCommitMessage(t),o?["--amend"]:[]);return
     this.app.workspace.trigger("obsidian-git:head-change"),this.app.workspace. (ctrl+o to collapse)

▾ Thought for 1m 29s, 17.1k tokens
  Initial assumption was a standard manual commit trigger, but tracing `onGitRefsChanged()` alongside the commit logic reveals an
  automated conflict with requirement B(iii). Re-evaluating the execution flow shows the active editor flush and queue task
  execution trigger prematurely during specific user actions, necessitating a closer look at the event listener sequence.

  Reading `changeSeqBefore` before flushing the active editor incorrectly flags the pre-tap save as a mid-commit modification due
  to disk write events. Shifting the sequence capture to after the editor flush resolves the false positive, but asynchronous vault
  modification timing requires verifying whether the modification event fires synchronously during the save operation.

  Suspicion falls on the external commit event trigger firing mid-operation and altering local sync state prematurely. Tracing
  event handling during active asynchronous writes confirms that unblocked git events execute handler logic while `isSyncing`
  remains false, inviting race conditions.

  Asynchronous execution order between internal commit callbacks and external reference change triggers creates a race condition in
  state management. Depending on whether validation resolves before or after commit completion, local status toggles between dirty
  and committed prematurely, causing interface flashing.

  Initial tracking of `onGitRefsChanged()` suggested a straightforward asynchronous race condition, but tracing yields reveals
  `canPush()` awaiting creates a 30ms window where delayed execution overrides local state. The asynchronous gap allows external
  reference change handlers to overwrite active dirty flags set by queue tasks. Re-evaluating execution paths shows unawaited
  reference updates persistently corrupting sync status during rapid edits.

  Reviewing the scope constraints in documentation restricts modifications strictly to the designated fixes. Re-evaluating the
  reference change handler integration to determine if adjusting pre-check sequencing violates boundary rules.

  Reference change handlers executing while synchronization is inactive permit external events to override active dirty states.
  Tracking modification frequency via a pre-commit change counter prevents unawaited asynchronous operations from clearing
  intermediate edits, maintaining orange status integrity when inputs arrive mid-commit.

  Asynchronous reference checks create a vulnerability where delayed execution overwrites active dirty flags. Tracking modification
  counts before and after the await barrier prevents incoming keystrokes from being incorrectly cleared by stale completion
  handlers.

  Command palette execution bypasses companion state tracking, leaving local dirty flags vulnerable to overwrite during external
  reference checks. Storing the baseline change count at commit initiation provides a reliable threshold to determine if subsequent
  modifications occurred during execution.

  Triggering reference updates synchronously via workspace events invokes asynchronous checks that introduce multiple event loop
  ticks. The ensuing promise resolution gap allows lingering state checks to execute against outdated references, creating a window
  for status desynchronization.

  Desktop platforms bypass heavy I/O delays during internal git execution compared to mobile variants, creating a divergent timing
  window where asynchronous reference checks complete after local state updates. The delayed execution of the push capability check
  overwrites intermediate dirty flags set during active user edits, resetting the status back to committed.

  Triggering head and reference updates back-to-back causes multiple event handlers to run concurrently during active commits.
  Tracking vault change counts before and after asynchronous push capability checks prevents lingering reference updates from
  erroneously clearing intermediate edits.

  Evaluating how `onGitRefsChanged` interacts with mid-operation edits reveals a flaw when change counters reset during active
  commits. If `triggerLocalCommit` clears baseline metrics before the push capability check resolves, subsequent reference updates
  misinterpret post-commit edits as uncommitted changes. Tracking explicit change deltas across the entire asynchronous boundary
  prevents status desynchronization upon completion.

  Evaluating event trigger conditions reveals `onGitRefsChanged()` fires following successful commits or external operations,
  inadvertently forcing status resets. Tracking change counts locally during commit initiation ensures subsequent user edits
  correctly preserve the active dirty state rather than prematurely clearing to committed status upon asynchronous resolution.

  Evaluating how monotonic counters manage asynchronous state reveals that comparing change counts before and after commit
  completion directly identifies mid-execution edits. Command palette invocations bypass standard dirty flags, but tracking the
  baseline change delta removes ambiguity regarding when edits occurred.

  Prompt guidelines explicitly require maintaining git event processing during taps by avoiding synchronization locks. Comparing
  change counters before and after execution allows the handler to distinguish mid-commit edits without blocking asynchronous
  operations.

  Concurrent reference updates finishing after commit completion can overwrite intermediate dirty states set during active writes.
  Capturing change counts before asynchronous boundaries ensures mid-commit edits correctly retain dirty status without relying on
  blocked synchronization locks.

  Capturing the pre-commit change count prevents asynchronous push capability checks from blindly resetting status to committed.
  Comparing change metrics upon completion accurately preserves intermediate dirty states without blocking event processing.

  Incrementing vault modification counts locally and tracking them against pre- and post-await snapshots prevents race conditions
  without relying on synchronization locks. Checking change count equality across asynchronous barriers determines if new edits
  occurred during execution, ensuring status flags accurately reflect current states.

  Tracing vault change counters across asynchronous boundaries reveals a vulnerability during concurrent execution where
  overlapping commits misinterpret intermediate modifications. Tracking the exact baseline change count at commit initiation
  separates pre-existing modifications from subsequent edits made during active processing, ensuring the final status accurately
  reflects concurrent user input.

  Managing concurrent commits requires tracking active commit counts alongside baseline change metrics to prevent external sync
  events from clearing active edits. Relying solely on change count comparisons fails when manual sync operations occur while the
  working tree remains modified.

  Tracking active commit counts alongside baseline change metrics uncovers a blind spot when edits occur while asynchronous push
  checks are resolving. Capturing distinct pre-commit start counts and checking change deltas both upon handler entry and after
  await boundaries prevents lingering synchronization events from clobbering active state.

  Tracing exact overlaps between event triggers and asynchronous barriers confirms `commitBaseline` correctly captures initial
  state when pending commits exceed zero. Evaluating completion checks across the final await step ensures any divergence between
  `changeCount` and baseline metrics prevents stale reference handlers from overwriting active intermediate edits.

  Analyzing timing sequences during active user edits confirms that tracking `changeCount` divergences against
  `refsStartChangeCount` and `commitBaseline` successfully preserves intermediate dirty states. The check prevents race conditions
  when reference updates overlap with asynchronous completion boundaries, ensuring the interface correctly retains orange status
  without blocking event processing.

  Flushing active editors prior to capturing baseline change metrics risks recording disk write events triggered by the save itself
  as fresh user modifications. Shifting the baseline capture to occur strictly before editor flushes prevents internal save
  side-effects from skewing the change delta comparison.

  Placing the baseline change count capture immediately after editor flushes ensures synchronous disk write side-effects are
  properly accounted for before task initiation. Capturing the metric right before queuing prevents lingering modification events
  from skewing subsequent delta comparisons.

  Reviewing the workspace quit event registration against definitions in declarations shows the handler must utilize the task
  argument rather than returning an unawaited promise. Wrapping the exit sequence in the provided task callback ensures the
  application correctly awaits completion while enforcing a timeout via race conditions.

  Using an optional chain check on the task argument before invoking registration guards against mock callers where the parameter
  might be undefined. Wrapping the exit sequence safely inside the gathered task ensures the application correctly awaits
  completion while maintaining strict compatibility with synchronous event collection.

  Inspecting configuration settings confirms type strictness compliance. Sequencing the exit routine requires awaiting active
  editor flushes before evaluating state flags against configured exit actions, directing pending modifications into either commit
  or sync routines depending on user settings.

  Awaiting the exit task via a race condition against a ten-second timeout prevents indefinite hangs during application shutdown.
  Attaching a catch handler to the asynchronous work promise prevents unhandled rejections if the timeout wins the race.

  Retaining the original disabled exit action check inside the wrapper logic ensures complete behavioral parity. Structuring the
  shutdown routine to conditionally evaluate commit and sync triggers following editor flushes maintains exact alignment with the
  legacy execution path.

  Timeout races with background operations during application shutdown safely clear timers via finally blocks, ensuring unhandled
  rejections remain caught while Obsidian closes cleanly. Examining the primary commit routine execution path to evaluate status
  outcomes when working trees contain no changes.

  Ignoring commit result payloads leaves status flags incorrectly resetting to committed even when operations are skipped or throw
  errors. Handling return values explicitly prevents false positive success notices and ensures blue states only activate upon
  verified execution.

  Unconditional commit success handlers overwrite intermediate edits made during active syncs by forcing blue states prematurely.
  Evaluating state updates against active modification counters ensures interface indicators accurately retain orange status when
  inputs arrive mid-execution.

  Analyzing `commit` return payloads reveals that command palette fallbacks return boolean execution flags instead of detailed
  result objects. Handling fallback responses correctly distinguishes unexecuted commands from successful dispatches, ensuring
  state preservation logic remains robust when standard action queues are unavailable.

  Unraveling nested result structures from the execution payload requires normalizing both wrapped and direct response objects to
  accurately isolate inner operation statuses like committed, skipped, or failed. Handling unhandled rejections and fallback
  execution flags prevents false positive success states from incorrectly clearing intermediate edits.

  Evaluating normalized outcomes reveals specific result types like skipped, cancelled, or undefined map directly to error states
  rather than success. Tracing user tap flags via non-exit source checks separates manual dispatches from background shutdowns to
  manage notification display rules. Comparing pre- and after-commit change counters determines if intermediate modifications
  occurred, preventing successful commits from incorrectly clearing active dirty flags when new edits arrive mid-operation.

  Refining the notification logic for successful user-initiated commits with concurrent edits. Suppressing the standard success
  notice when new modifications arrive mid-operation avoids user confusion, displaying an adjusted notice or keeping the indicator
  orange to reflect active pending changes.

  Handling `nothing-to-commit` outcomes requires verifying whether edits arrived mid-operation. If concurrent modifications
  occurred during the empty commit, the state must retain its dirty status rather than resetting. When no new edits exist,
  evaluating `canPush` determines if indicators switch to committed or revert to the existing idle state.

  Analyzing the feedback display routine reveals that no-op local commits incorrectly trigger green success animations despite
  lacking remote synchronization. Evaluating the requirement for empty commits indicates that instead of forcing green sync
  indicators, the UI should preserve the existing clean or idle state unless active modifications dictate an alternative indicator.

  Inspecting state machine definitions confirms `"idle"` corresponds directly to the clean and synchronized interface state.
  Ensuring status transitions revert to `"idle"` rather than forcing incorrect indicators when commits yield no modifications
  preserves proper visual feedback. Suppressing misleading success notices during empty commits prevents user confusion when vaults
  remain unchanged.

  Analyzing failure and skip pathways confirms that aborted outcomes must retain dirty status flags while restricting error notices
  strictly to explicit user taps. Verifying popup suppression rules prevents background lifecycle routines from surfacing noise
  during automated closures.
● Bash(python3 -c '
ogit = open("/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/obsidian-git/main.js").read()
i = ogit.find("reportCommitResult(")
print(ogit[i:i+600])
'
echo "=== tsconfig.json ==="
cat ~/projects/git-sync-companion/tsconfig.json
)
  ⎿  <output +14 lines>
         "allowJs": true,
         "noImplicitAny": true,
         "moduleResolution": "node",
         "importHelpers": true,
         "isolatedModules": true,
         "strictNullChecks": true,
         "lib": ["DOM", "ES5", "ES6", "ES7"]
       },
       "include": ["src/**/*.ts"]
     }
● Bash(python3 -c '
ogit = open("/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/obsidian-git/main.js").read()
i = ogit.find("reportCommitResult(e){")
print(ogit[i:i+600])
')                                                                                                  (ctrl+o to collapse)
  ⎿  Created At: 2026-12-01T12:20:08Z
     Completed At: 2026-12-01T12:20:12Z
     Command exited with code 0.

     Command output:
     reportCommitResult(e){switch(e.status){case"committed":this.plugin.displayMessage(`Committed ${e.files}
     ${e.files==1?"file":"files"}`);return;case"nothing-to-commit":{switch(e.reason){case"nothing-
staged":this.plugin.displayMessage("Nothing
     staged. Stage changes first or use Commit all changes.");return;case"no-changes":this.plugin.displayMessage("No changes to
     commit");return}return}case"skipped":switch(e.reason){case"merge-in-progress":this.plugin.displayError("Did not commit
     automatically because a merge is in progress. Commit it manually.");return;case"not-ready":case"files-too-large":retu
(ctrl+o to collapse)
▾ Thought for 28s, 4.2k tokens
  Examining `reportCommitResult(e)` branches reveals distinct UI feedback rules. The `"committed"` state surfaces file counts,
  whereas `"nothing-to-commit"` suppresses notices unless push conditions evaluate true, maintaining the existing clean status
  rather than triggering redundant alerts.

  Evaluating `"skipped"` and `"files-too-large"` outcomes suggests omitting notices unless explicitly triggered by user interaction
  to prevent notification spam. Initial plan assumed universal feedback, but lifecycle exits and background events must remain
  silent to avoid redundancy with existing core messages. Verification of state initialization routines confirms tracking variables
  require explicit zero-values upon loading.

  Tracking uncommitted edits through change counters and dirty flags establishes synchronization states. Tracing
  `triggerLocalCommit` reveals conditional execution based on active synchronization locks, utilizing external plugin task queues
  or command dispatching for offline durability.

  Mid-commit mutations invalidate clean synchronization assumptions, forcing transitions back to dirty states regardless of
  successful dispatch routines. Push capability checks resolve ambiguous commit outcomes only when change counters remain static.

  Encountering unhandled edge cases in push eligibility checks and reference mutation handlers during idle states. Tracing
  synchronization flags reveals potential race conditions when change counters fluctuate concurrently with background reference
  updates.

  Analyzing transition branches reveals that `"nothing-to-commit"` outcomes must preserve active success timers if already in a
  `"success"` state, rather than prematurely overwriting it with `"idle"`. When change detection shows no edits while unpushed
  items exist, the synchronization state correctly shifts to `"committed"`, whereas static clean vaults retain their idle status.

  Evaluating failure modes during capability checks indicates that caught exceptions safely default push availability to false,
  matching existing patterns. Race conditions involving concurrent edits during asynchronous checks are mitigated by verifying
  change counter parity before committing state transitions.

  Constraint review reveals potential scope violations regarding modifications to the reference change handler. Re-evaluating
  planned changes against strict boundaries separating desktop quit routines from shared tap and lifecycle paths.

  Mid-commit mutations safely preserve dirty status and color indicators without triggering synchronization spinners. Concurrent
  reference updates running in parallel with asynchronous execution paths leverage change counter parity checks to prevent race
  conditions during rapid user inputs.

  Preserving the earliest active change count during queued operations prevents premature synchronization resets. Updating base
  tracking counters prematurely allows status indicators to falsely display clean before all queued modifications finish
  persisting.

● Bash(TS=$(date +"%Y%m%d-%H%M%S")
BACKUP_DIR=~/backups/pre-fixes-$TS
mkdir -p "$BACKUP_DIR"
cp /storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js "$BACKUP_DIR/vault-main.js"
cp ~/projects/git-sync-companion/main.js "$BACKUP_DIR/repo-main.js"
cp ~/projects/git-sync-companion/src/main.ts "$BACKUP_DIR/src-main.ts"
ls -la "$BACKUP_DIR"
echo "BACKUP_DIR=$BACKUP_DIR"
)
  ⎿  <output +2 lines>
     Command exited with code 0.

     Command output:
     total 87
     drwx------. 2 u0_a366 u0_a366  3440 Dec  1 17:50 .
     drwx------. 6 u0_a366 u0_a366  3440 Dec  1 17:50 ..
     -rw-------. 1 u0_a366 u0_a366 25763 Dec  1 17:50 repo-main.js
     -rw-------. 1 u0_a366 u0_a366 21938 Dec  1 17:50 src-main.ts
     -rw-------. 1 u0_a366 u0_a366 25763 Dec  1 17:50 vault-main.js
     BACKUP_DIR=/data/data/com.termux/files/home/backups/pre-fixes-20261201-175047
● Read(~/projects/git-sync-companion/src/main.ts) (ctrl+o to collapse)
  ⎿  Read 96 lines (ctrl+o to collapse)

▾ Thought for 13s, 1.6k tokens
  Initial review of requirements suggests modifying the visibility handler and core sync paths. Re-reading the scope constraints
  reveals those areas are explicitly restricted from modification, invalidating that approach. Narrowing target files strictly to
  permitted companion logic while preserving existing sync triggers and UI bindings.

  Targeting specific lifecycle events and commit triggers without platform-conditional logic. Refinement needed around tracking
  concurrent mutations during active commits to prevent race conditions from overriding status indicators. Evaluating whether
  sequence counters accurately capture intermediate modifications without blocking event processing.

  State transitions during undo operations must preserve success states while resetting uncommitted edits back to idle. Verifying
  performance constraints requires ensuring zero new asynchronous waits precede commits and avoiding redundant status scans
  post-commit.

  Avoiding extra verification calls post-commit keeps execution synchronous and lightweight. Consolidating repeated state updates
  into a localized helper prevents branch duplication while keeping control flow flat. Validating module exports confirms type
  availability before declaring plugin fields.
● Edit(/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js)
  ⎿  Added 3 lines
       30        this.isCommittedLocally = false;
       31        this.isSyncing = false;
       32        this.hasEditsDuringSync = false;
       33 +      this.changeCount = 0;
       34 +      this.pendingLocalCommits = 0;
       35 +      this.pendingCommitStartChangeCount = null;
       36
       37        this.fabEl = null;
       38        this.successResetTimer = null;
● Edit(/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js)
  ⎿  +30 / -6 lines
      102        window.addEventListener("resize", this.handleResize);
      103
      104        this.registerEvent(
      105 -        this.app.workspace.on("quit", async () => {
      106 -          await this.flushActiveEditor();
      107 -          if (this.settings.exitAction === "commit" && this.isDirty) {
      108 -            await this.triggerLocalCommit("desktop-quit");
      109 -          } else if (this.settings.exitAction === "sync" && (this.isDirty || this.isCommittedLocally)) {
      110 -            await this.triggerCommitAndSync("desktop-quit");
      105 +        this.app.workspace.on("quit", (tasks) => {
      106 +          const runQuitWork = async () => {
      107 +            let timeoutId = null;
      108 +            const work = (async () => {
      109 +              await this.flushActiveEditor();
      110 +              if (this.settings.exitAction === "commit" && this.isDirty) {
      111 +                await this.triggerLocalCommit("desktop-quit");
      112 +              } else if (this.settings.exitAction === "sync" && (this.isDirty || this.isCommittedLocally)) {
      113 +                await this.triggerCommitAndSync("desktop-quit");
      114 +              }
      115 +            })().catch((err) => {
             … and 22 more lines
● Edit(/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js)
  ⎿  Added 1 line
      157      }
      158
      159      onVaultChange(type) {
      160 +      this.changeCount++;
      161        this.isDirty = true;
      162        this.isCommittedLocally = false;
      163        if (this.isSyncing) {
● Edit(/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js)
  ⎿  +88 / -17 lines
 176        const gitPlugin = this.app.plugins?.getPlugin("obsidian-git");
 177        if (!gitPlugin) return;
 178
 178 -      try {
 179 -        console.log(`[GitSync Companion] Fast local commit (${source})...`);
 180 -        await new Promise((resolve) => {
 181 -          if (gitPlugin.promiseQueue?.addTask && gitPlugin.gitActions?.commit) {
 182 -            gitPlugin.promiseQueue.addTask(
 183 -              () => gitPlugin.gitActions.commit({ fromAuto: true, mode: "all" }),
 184 -              (res) => resolve(res)
 185 -            );
 186 -          } else {
 187 -            this.app.commands.executeCommandById("obsidian-git:commit");
 188 -            resolve(null);
 189 -          }
 190 -        });
 191 -
 179 +      const isUserTap = source !== "lifecycle-exit" && source !== "desktop-quit";
 180 +      const changeCountBefore = this.changeCount;
 181 +      if (this.pendingLocalCommits === 0) {
        … and 98 more lines
● Edit(/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js)
  ⎿  Added 14 lines
      403        // ignore intermediate events to avoid flipping FAB to blue mid-sync.
      404        if (this.isSyncing) return;
      405
      406 +      const refsStartChangeCount = this.changeCount;
      407 +      const commitStartChangeCount =
      408 +        this.pendingLocalCommits > 0 ? this.pendingCommitStartChangeCount : null;
      409 +      if (commitStartChangeCount !== null && this.changeCount !== commitStartChangeCount) {
      410 +        return;
      411 +      }
      412 +
      413        const gitPlugin = this.app.plugins?.getPlugin("obsidian-git");
      414
      415        if (gitPlugin?.gitManager?.canPush) {
      416          try {
      417            const canPush = await gitPlugin.gitManager.canPush();
      418 +          if (
      419 +            this.isSyncing ||
      420 +            this.changeCount !== refsStartChangeCount ||
      421 +            (commitStartChangeCount !== null && this.changeCount !== commitStartChangeCount)
      422 +          ) {
             … and 5 more lines
● Edit(/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js)
  ⎿  Added 8 lines
 433          } catch (e) {}
 434        }
 435
 436 +      if (
 437 +        this.isSyncing ||
 438 +        this.changeCount !== refsStartChangeCount ||
 439 +        (commitStartChangeCount !== null && this.changeCount !== commitStartChangeCount)
 440 +      ) {
 441 +        return;
 442 +      }
 443 +
 444        // Fully in sync with remote
 445        this.isDirty = false;
 446        this.isCommittedLocally = false;
● Edit(~/projects/git-sync-companion/src/main.ts)
  ⎿  +1 / -1 lines
        1 -  import { Plugin, Notice, Platform, MarkdownView } from "obsidian";
        1 +  import { Plugin, Notice, Platform, MarkdownView, Tasks } from "obsidian";
        2    import { GitSyncCompanionSettings, DEFAULT_SETTINGS, SyncState } from "./types";
        3    import { GitSyncCompanionSettingTab } from "./settings";
        4
● Edit(~/projects/git-sync-companion/src/main.ts)
  ⎿  Added 3 lines
       17      isCommittedLocally = false;
       18      isSyncing = false;
       19      hasEditsDuringSync = false;
       20 +    changeCount = 0;
       21 +    pendingLocalCommits = 0;
       22 +    pendingCommitStartChangeCount: number | null = null;
       23
       24      fabEl: HTMLElement | null = null;
       25      successResetTimer: number | null = null;
● Edit(~/projects/git-sync-companion/src/main.ts)
  ⎿  +30 / -6 lines
       86        document.addEventListener("visibilitychange", this.handleVisibilityChange);
       87
       88        this.registerEvent(
       89 -        this.app.workspace.on("quit", async () => {
       90 -          await this.flushActiveEditor();
       91 -          if (this.settings.exitAction === "commit" && this.isDirty) {
       92 -            await this.triggerLocalCommit("desktop-quit");
       93 -          } else if (this.settings.exitAction === "sync" && (this.isDirty || this.isCommittedLocally)) {
       94 -            await this.triggerCommitAndSync("desktop-quit");
       89 +        this.app.workspace.on("quit", (tasks: Tasks) => {
       90 +          const runQuitWork = async () => {
       91 +            let timeoutId: number | null = null;
       92 +            const work = (async () => {
       93 +              await this.flushActiveEditor();
       94 +              if (this.settings.exitAction === "commit" && this.isDirty) {
       95 +                await this.triggerLocalCommit("desktop-quit");
       96 +              } else if (this.settings.exitAction === "sync" && (this.isDirty || this.isCommittedLocally)) {
       97 +                await this.triggerCommitAndSync("desktop-quit");
       98 +              }
       99 +            })().catch((err) => {
             … and 22 more lines
● Edit(~/projects/git-sync-companion/src/main.ts)
  ⎿  Added 1 line
      156      }
      157
      158      onVaultChange(type: string) {
      159 +      this.changeCount++;
      160        this.isDirty = true;
      161        this.isCommittedLocally = false;
      162        if (this.isSyncing) {
● Edit(~/projects/git-sync-companion/src/main.ts)
  ⎿  +90 / -19 lines
 175        const gitPlugin = (this.app as any).plugins?.getPlugin("obsidian-git");
 176        if (!gitPlugin) return;
 177
 177 -      try {
 178 -        console.log(`[GitSync Companion] Fast local commit (${source})...`);
 179 -        await new Promise((resolve) => {
 180 -          if (gitPlugin.promiseQueue?.addTask && gitPlugin.gitActions?.commit) {
 181 -            gitPlugin.promiseQueue.addTask(
 182 -              () => gitPlugin.gitActions.commit({ fromAuto: true, mode: "all" }),
 183 -              (res: any) => resolve(res)
 184 -            );
 185 -          } else {
 186 -            (this.app as any).commands.executeCommandById("obsidian-git:commit");
 187 -            resolve(null);
 188 -          }
 189 -        });
 190 -
 178 +      const isUserTap = source !== "lifecycle-exit" && source !== "desktop-quit";
 179 +      const changeCountBefore = this.changeCount;
 180 +      if (this.pendingLocalCommits === 0) {
        … and 100 more lines
● Edit(~/projects/git-sync-companion/src/main.ts) (ctrl+o to collapse)
  ⎿  Added 14 lines
      402        // ignore intermediate events to avoid flipping FAB to blue mid-sync.
      403        if (this.isSyncing) return;
      404
      405 +      const refsStartChangeCount = this.changeCount;
      406 +      const commitStartChangeCount =
      407 +        this.pendingLocalCommits > 0 ? this.pendingCommitStartChangeCount : null;
      408 +      if (commitStartChangeCount !== null && this.changeCount !== commitStartChangeCount) {
      409 +        return;
      410 +      }
      411 +
      412        const gitPlugin = (this.app as any).plugins?.getPlugin("obsidian-git");
      413
      414        if (gitPlugin?.gitManager?.canPush) {
      415          try {
      416            const canPush = await gitPlugin.gitManager.canPush();
      417 +          if (
      418 +            this.isSyncing ||
      419 +            this.changeCount !== refsStartChangeCount ||
      420 +            (commitStartChangeCount !== null && this.changeCount !== commitStartChangeCount)
      421 +          ) {
             … and 5 more lines
● Edit(~/projects/git-sync-companion/src/main.ts)
  ⎿  Added 8 lines
 432          } catch (e) {}
 433        }
 434
 435 +      if (
 436 +        this.isSyncing ||
 437 +        this.changeCount !== refsStartChangeCount ||
 438 +        (commitStartChangeCount !== null && this.changeCount !== commitStartChangeCount)
 439 +      ) {
 440 +        return;
 441 +      }
 442 +
 443        // Fully in sync with remote
 444        this.isDirty = false;
 445        this.isCommittedLocally = false; (ctrl+o to collapse)

▾ Thought for 12s, 1.7k tokens
  Evaluating a race condition in file change tracking during external commits. An external commit could trigger while a local note
  remains dirty, leaving uncommitted state counts skewed. Tracing whether the reference update handler correctly resets dirty
  counters or preserves pending changes in that specific sequence.

  Evaluating local edit races during active commits confirms the change count correctly gates state transitions. Fallback pathways
  handle missing extension integrations by preserving previous notice behavior. Modifying proposal documentation requires targeting
  specific outdated statements while strictly maintaining historical integrity on report logs.

  Inspecting target files reveals outdated execution statuses requiring refinement regarding desktop quit task registration. The
  suspected bug regarding offline pull feedback remains unaddressed since the current patch scope excludes that pathway.

  Target documentation contains obsolete claims regarding desktop quit task registration that require updating to reflect current
  operational behavior. Conversely, offline pull feedback hypotheses remain valid and require no alterations.

● Bash(cp /storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js ~/projects/git-sync-companion/main.js
cd /storage/emulated/0/Documents/Obsidian
grep -n -i -E "local commit|triggerLocalCommit|Saved locally|quit|does not register|suspected" GIT_SYNC_ARCHITECTURE_PROPOSAL.md
GIT_SYNC_COMPANION_PROPOSAL.md
)
(ctrl+o to collapse)
  ⎿  <output +21 lines>
     GIT_SYNC_COMPANION_PROPOSAL.md:86:    - If finger released before hold timer: executes **Short Tap (Local Commit)** and
     triggers single haptic buzz (`40ms`).
     GIT_SYNC_COMPANION_PROPOSAL.md:92:* 🔵 **Blue Badge (`.gitsync-fab-committed`):** Changes committed locally to
     `.git/objects`. Also the **airplane-mode / offline end state** after hold-sync or boot-sync when local commits remain
     unpushed (`canPush() === true`). Safe to exit or swipe out!
     GIT_SYNC_COMPANION_PROPOSAL.md:94:* 🟢 **Green Checkmark (`.gitsync-fab-success`):** Synced cleanly with GitHub remote
     (resets to Idle after `2000ms` via `successResetTimer`). *(Suspected code bug: if `canPush()` is `false` on a clean vault
     and offline pull fails, `obsidian-git` catches `NoNetworkError` internally and `finally` falls through to
     `showSuccessFeedback()` -> Green).*
     GIT_SYNC_COMPANION_PROPOSAL.md:103:* Listens to `document` `visibilitychange` (`document.visibilityState === "hidden"`)
     across platforms and `app.workspace.on("quit")` (desktop quit is not device-tested; does not register via `tasks`).
     GIT_SYNC_COMPANION_PROPOSAL.md:105:  - If `exitAction === "commit"` (default) and `isDirty`: executes a best-effort local
     commit. It completes on app switch/background (observed by the owner) but may be cut short by a swipe-out. (`exitAction ===
     "sync"` runs `triggerCommitAndSync` when `isDirty || isCommittedLocally`; `"disabled"` does nothing).
     GIT_SYNC_COMPANION_PROPOSAL.md:116:| **Auto pull on boot** | `OFF` (`false`) | Prevents premature pull before local commit.
     Companion handles boot. |
     GIT_SYNC_COMPANION_PROPOSAL.md:118:| **Auto backup after stopping file edits** | `OFF` (`false`) | Replaced by 1-tap FAB
     local commit and best-effort exit sentry. |
     GIT_SYNC_COMPANION_PROPOSAL.md:128:| **Hold duration for full sync** | `650ms` | `400`–`1200ms` (step `50ms`) | Duration to
     hold FAB for full sync. Tap (< hold) is a local commit. |
     GIT_SYNC_COMPANION_PROPOSAL.md:130:| **Action on app exit / background** | `commit` | `commit` / `sync` / `disabled` |
     Best-effort local commit on app switch/background; boot sync recovers if swipe-out interrupts. |
     GIT_SYNC_COMPANION_PROPOSAL.md:138:* **Device Test Status:** owner-tested on-device 2026-11-28 (not itemized). Desktop quit
     handler: not device-tested; does not register via `tasks`. (ctrl+o to collapse)
▾ Thought for 9s, 816 tokens
  Multiple matches across the proposal documents confirm desktop quit behavior changes. Initial check targeted task registration
  lines, requiring updates to reflect that quit operations now route through task addition with a ten-second timeout cap.

  Proposal references to local commit outcomes require updating to specify that successful commits or clean checks turn state
  indicators blue under conditional push availability, while idle states clear and errors preserve orange flags. Suspected offline
  pull failure lines remain untouched as accurate operational states. Appended summary sections must now be documented across the
  change reports.

● Edit(/storage/emulated/0/Documents/Obsidian/GIT_SYNC_ARCHITECTURE_PROPOSAL.md)
  ⎿  +1 / -1 lines
        7    > **Core Sync Engine:** **Obsidian Git Community Plugin** (Official v2.43.0; managing Git execution, credentials, and
merge conflict resolution)
        8    > **Mobile Controller & Sentry:** **GitSync Companion** (v1.2.0; Dual-Action FAB, best-effort local exit commit, Gold-
Standard boot engine)
        9    > **Administrative & Scaffolding Tool:** **Termux Native Git CLI**
       10 -  > **Execution Status:** **NEW-STATE ARCHITECTURAL SYNTHESIS — LIVE CODEBASE DEPLOYED (owner-tested on-device 2026-11-
28 (not itemized); desktop quit not device-tested; does not register via `tasks`)**
       10 +  > **Execution Status:** **NEW-STATE ARCHITECTURAL SYNTHESIS — LIVE CODEBASE DEPLOYED (owner-tested on-device 2026-11-
28 (not itemized); desktop quit registers via `tasks` with a 10s cap, not device-tested)**
       11    > **Date:** November 19, 2026
       12
       13    ---
● Edit(/storage/emulated/0/Documents/Obsidian/GIT_SYNC_ARCHITECTURE_PROPOSAL.md)
  ⎿  +1 / -1 lines
       55    * **Short Tap (< `holdDuration`, default 650ms; slider 400–1200ms, step 50ms): Instant Local Commit**
       56      - Staged and committed directly to local `.git/objects` as a fast local commit.
       57      - 100% offline-safe; zero network overhead.
       58 -    - FAB turns **🔵 Blue ("Committed Locally / Safe to Exit")** with a crisp single haptic vibration (`40ms` on mobile
touch; desktop mouse fallback omits vibration).
       58 +    - FAB turns **🔵 Blue ("Committed Locally / Safe to Exit")** with a crisp single haptic vibration (`40ms` on mobile
touch; desktop mouse fallback omits vibration) when `commit()` reports `"committed"` (or `"nothing-to-commit"` with `canPush() ===
true`); stays **🟠 Orange (`dirty`)** if edits arrived during the commit or on `"skipped"`/error (Notice on user tap only), and
resets to **⚪ Idle** (or stays **🟢 Green**) if `"nothing-to-commit"` with `!canPush()`.
       59    * **Long Press / Hold ($\ge$ `holdDuration`, default 650ms): Full Gold-Standard Sync**
       60      - Sequentially executes via `obsidian-git`'s serial `promiseQueue.addTask` (no sync timeout guard; `isSyncing` is
always cleared in `finally`, while only the `obsidian-git:push` command fallback uses a 1500ms timeout): **Commit Local (1st) $\to$
Pull Remote (2nd) $\to$ Push Combined (3rd)**.
       61      - FAB pulses with accent glow $\to$ dual haptic vibration (`50ms, 50ms, 100ms` on mobile touch) $\to$ spinning sync
animation $\to$ **🟢 Green Checkmark** (auto-resets to idle after 2000ms).
● Edit(/storage/emulated/0/Documents/Obsidian/GIT_SYNC_ARCHITECTURE_PROPOSAL.md)
  ⎿  +1 / -1 lines
       66    ### 2.2 Best-Effort Local Exit Commit (Idea I5)
       67    * When the app is minimized or switched (`document.visibilityState === "hidden"` via `visibilitychange`, registered
across platforms alongside `workspace.on("quit")`):
       68    * Runs a best-effort local commit (or full sync if `exitAction === "sync"`). It completes on app switch/background
(observed by the owner) but may be cut short by a swipe-out.
       69 -  * Empirical benchmarks (single measurements on Realme RMX3780): an isomorphic-git commit takes ~1,884ms on Android
scoped storage, while a Recent Apps swipe-out delivers process termination via SIGKILL in ~657ms. (Desktop ~30ms is an estimate;
desktop quit is not device-tested; does not register via `tasks`).
       69 +  * Empirical benchmarks (single measurements on Realme RMX3780): an isomorphic-git commit takes ~1,884ms on Android
scoped storage, while a Recent Apps swipe-out delivers process termination via SIGKILL in ~657ms. (Desktop ~30ms is an estimate;
desktop quit registers via `tasks` with a 10s `Promise.race` timeout cap, not device-tested).
       70    * If a swipe-out cuts the commit mid-way, `flushActiveEditor()` has already saved note text from RAM to disk (~150ms),
and Boot Sync commits the leftovers on next launch (observed recovery: commit `bc06072`).
       71    * Mobile commits on `visibilitychange` only.
       72
● Edit(/storage/emulated/0/Documents/Obsidian/GIT_SYNC_COMPANION_PROPOSAL.md)
  ⎿  +1 / -1 lines
        6    > **Author:** Antigravity (Systems Architect) & anonymous5-coder
        7    > **Target Platforms:** Obsidian Mobile (Android / iOS) & Obsidian Desktop (macOS / Windows / Linux)
        8    > **Primary Ecosystem Companion:** `obsidian-git` (`Vinzent03/obsidian-git` v2.0.0+)
        9 -  > **Status:** **NEW-STATE ARCHITECTURE SPECIFICATION — LIVE CODEBASE DEPLOYED (owner-tested on-device 2026-11-28 (not
itemized); desktop quit not device-tested; does not register via `tasks`)**
        9 +  > **Status:** **NEW-STATE ARCHITECTURE SPECIFICATION — LIVE CODEBASE DEPLOYED (owner-tested on-device 2026-11-28 (not
itemized); desktop quit registers via `tasks` with a 10s cap, not device-tested)**
       10    > **Date:** November 19, 2026
       11
       12    ---
● Edit(/storage/emulated/0/Documents/Obsidian/GIT_SYNC_COMPANION_PROPOSAL.md)
  ⎿  +1 / -1 lines
       22    ### 1.2 The Definitive Solution: The "Handy / Intentional" Paradigm (New-State)
       23    `GitSync Companion` v1.2.0 establishes a clean, deterministic division of labor between human intent, mobile lifecycle
events, and Git plumbing:
       24    1. **Dual-Action Floating Action Button (FAB) (Idea I1):**
       25 -     * **Short Tap (< `holdDuration`, default 650ms):** **Instant Local Commit**. Zero network, 100% offline-safe,
single haptic buzz (`40ms` on mobile touch), turns 🔵 Blue.
       25 +     * **Short Tap (< `holdDuration`, default 650ms):** **Instant Local Commit**. Zero network, 100% offline-safe,
single haptic buzz (`40ms` on mobile touch), turns 🔵 Blue on `"committed"` (or `"nothing-to-commit"` + `canPush()`), stays 🟠
Orange if edits arrived mid-commit or on `"skipped"`/error (Notice on user tap only), or ⚪ Idle if clean with `!canPush()`.
       26       * **Long Press ($\ge$ `holdDuration`, default 650ms):** **Full Gold-Standard Sync**. Pulses with accent glow $\to$
dual haptic buzz (`[50, 50, 100]` on mobile touch) $\to$ **Commit 1st $\to$ Pull 2nd $\to$ Push 3rd** $\to$ turns 🟢 Green (or 🔵
Blue in airplane mode if unpushed commits remain; see §3.2).
       27    2. **Unified Gold-Standard Boot Engine (Idea I2):**
       28       * Companion schedules startup sync via a hard-coded `2000ms` `setTimeout` inside `app.workspace.onLayoutReady`,
running:
● Edit(/storage/emulated/0/Documents/Obsidian/GIT_SYNC_COMPANION_PROPOSAL.md)
  ⎿  +1 / -1 lines
      100    * *(Note: In Obsidian Git v2.43.0, the command `obsidian-git:push` maps to `commitAndSync`, while `obsidian-git:push2`
maps to standalone `push`)*.
      101
      102    ### 3.4 Best-Effort Local Exit Commit (Idea I5)
      103 -  * Listens to `document` `visibilitychange` (`document.visibilityState === "hidden"`) across platforms and
`app.workspace.on("quit")` (desktop quit is not device-tested; does not register via `tasks`).
      103 +  * Listens to `document` `visibilitychange` (`document.visibilityState === "hidden"`) across platforms and
`app.workspace.on("quit")` (registers work via `tasks.add` with a 10s `Promise.race` timeout cap; desktop quit not device-tested).
      104    * When app is backgrounded or switched:
      105      - If `exitAction === "commit"` (default) and `isDirty`: executes a best-effort local commit. It completes on app
switch/background (observed by the owner) but may be cut short by a swipe-out. (`exitAction === "sync"` runs `triggerCommitAndSync`
when `isDirty || isCommittedLocally`; `"disabled"` does nothing).
      106      - On swipe-out, Android terminates the process via SIGKILL in ~657ms (single measurement, Realme RMX3780) while a
mobile commit takes ~1,884ms (desktop ~30ms is an estimate).
● Edit(/storage/emulated/0/Documents/Obsidian/GIT_SYNC_COMPANION_PROPOSAL.md)
  ⎿  +1 / -1 lines
      135    ## 5. Technical Verification & Device Test Status
      136
      137    * **Syntax Check:** `node --check main.js` passed cleanly (0 syntax errors).
      138 -  * **Device Test Status:** owner-tested on-device 2026-11-28 (not itemized). Desktop quit handler: not device-tested;
does not register via `tasks`.
      138 +  * **Device Test Status:** owner-tested on-device 2026-11-28 (not itemized). Desktop quit handler: registers via
`tasks.add` with a 10s cap; not device-tested.
      139    * **Dual Location Synchronization:**
      140      - Active Vault: `/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/`
      141      - Standalone Project: `/data/data/com.termux/files/home/projects/git-sync-companion/`
● Edit(/storage/emulated/0/Documents/Obsidian/REPORT.md)
  ⎿  Wrote 10 lines
● Edit(/storage/emulated/0/Documents/Obsidian/TECHNICAL_CHANGE_REPORT.md) (ctrl+o to collapse)
  ⎿  Wrote 1 line (ctrl+o to collapse)

▾ Thought for 5s, 258 tokens
  Executing verification suite across build artifacts, type-checking passes, and differential comparisons against backups.
  Repository cleanliness checks and diff validations required to confirm no unintended side effects remain.

● Bash(BACKUP_DIR=~/backups/pre-fixes-20261201-175047
VAULT="/storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js"
REPO="/data/data/com.termux/files/home/projects/git-sync-companion/main.js"
SRC="/data/data/com.termux/files/home/projects/git-sync-companion/src/main.ts"

echo "=== 1. node --check ==="
node --check "$VAULT" && echo "node --check OK"

echo "=== 2. cmp vault vs repo main.js ==="
cmp "$VAULT" "$REPO" && echo "cmp OK: BYTE-IDENTICAL"

echo "=== 3. tsc --noEmit ==="
(cd ~/projects/git-sync-companion && node ./node_modules/typescript/bin/tsc --noEmit) && echo "tsc --noEmit OK"

echo "=== 4. git status & append-only numstat ==="
git -C /storage/emulated/0/Documents/Obsidian --no-optional-locks status -s
git -C /storage/emulated/0/Documents/Obsidian --no-optional-locks diff --numstat REPORT.md TECHNICAL_CHANGE_REPORT.md

echo "=== 5. grep proposals for does not register | suspected ==="
grep -n -i -E "does not register|suspected" /storage/emulated/0/Documents/Obsidian/GIT_SYNC_ARCHITECTURE_PROPOSAL.md
/storage/emulated/0/Documents/Obsidian/GIT_SYNC_COMPANION_PROPOSAL.md || echo "None"

echo "=== 6. diff -u backup vs vault main.js ==="
diff -u "$BACKUP_DIR/vault-main.js" "$VAULT" || true

echo "=== 7. diff -u backup vs src/main.ts ==="
diff -u "$BACKUP_DIR/src-main.ts" "$SRC" || true
)
(ctrl+o to collapse)
  ⎿  <output +254 lines>
     +      this.isSyncing ||
     +      this.changeCount !== refsStartChangeCount ||
     +      (commitStartChangeCount !== null && this.changeCount !== commitStartChangeCount)
     +    ) {
     +      return;
     +    }
     +
          // Fully in sync with remote
          this.isDirty = false;
          this.isCommittedLocally = false; (ctrl+o to collapse)

  Launched the final verification suite (node --check, cmp, tsc --noEmit, append-only diff check, and diff -u against backups)
  and waiting for completion.

● Read(~/.gemini/antigravity-cli/brain/e5eddc7f-bf28-4e5...c0f9ef941/.system_generated/steps/1876/output.txt) (ctrl+o to collapse)
  ⎿  Read 461 lines (ctrl+o to collapse)

▾ Thought for 7s
  Code verification confirms byte-identical integrity and passing type checks without modifying existing report files. Tracing the
  queue implementation shows returned status correctly propagates through the task callback execution.
  Both fixes and the documentation updates have been implemented and verified statically (UI behavior on phone and PC has not
  been device-tested).
  ──────
  1. Pre-Fix Audit: obsidian-git Return Path & Previous triggerLocalCommit() Behavior
  • Tasks API (projects/git-sync-companion/node_modules/obsidian/obsidian.d.ts): workspace.on('quit', callback: (tasks: Tasks) =>
  any, ctx?: any) passes Tasks with add(callback: () => Promise<any>): void.
  • Does commit()'s status reach the addTask callback? Yes. In
  /storage/emulated/0/Documents/Obsidian/.obsidian/plugins/obsidian-git/main.js, PromiseQueue.kickstart() invokes e.onFinished(t)
  with the resolved return value t of gitActions.commit(...) (or undefined on unhandled rejection). gitActions.commit() wraps
  performCommit() in runReadyGitAction -> Li(...), returning either:
      • { status: "success", value: { status: "committed" | "nothing-to-commit" | "skipped", ... } }
      • { status: "failed" | "cancelled" } when an exception is caught inside Li(...).
  • What happened BEFORE this fix in /storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js:
      • (i) Nothing to commit: res was ignored; triggerLocalCommit() unconditionally set isDirty = false; isCommittedLocally =
      true; syncState = "committed" (turning FAB 🔵 Blue) and showed Notice("GitSync: Saved locally") even when !canPush().
      • (ii) Commit skipped or throws: Exceptions inside performCommit() were caught by Li() ({ status: "failed" | "cancelled" }),
      and skips returned { status: "success", value: { status: "skipped", ... } }; triggerLocalCommit() ignored res, still
      flipped FAB to 🔵 Blue, and noticed "Saved locally". (An error before addTask logged to console without restoring orange or
      showing a tap notice.)
      • (iii) Typing during commit: onVaultChange("editor") turned FAB 🟠 Orange during commit, then triggerLocalCommit()
      overwrote isDirty = false; syncState = "committed" (🔵 Blue) on completion — and obsidian-git:refs-changed firing near the
      end of commit() could also race via async await gitManager.canPush() and clobber isDirty.
  ──────
  2. Changes Applied
  Backups created at backups/pre-fixes-20261201-175047 (vault-main.js, repo-main.js, src-main.ts).

  • Fix A — Desktop quit (tasks.add + 10s cap) in
  /storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js:104-138 &
  projects/git-sync-companion/src/main.ts:88-122:
      • Registered flushActiveEditor() + exitAction (commit / sync) work via tasks.add(runQuitWork), capped at 10000ms via
      Promise.race with window.clearTimeout(timeoutId) in finally and .catch(...) error logging. Kept unguarded with exitAction
      unchanged.
  • Fix B — triggerLocalCommit() + changeCount guard in
  /storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js:159-277 &
  projects/git-sync-companion/src/main.ts:158-276:
      • Added synchronous changeCount incremented in onVaultChange(), read after flushActiveEditor() immediately before queuing
      commit() (no extra pre-commit awaits, no post-commit status() scan, and isSyncing remains false).
      • Unwraps res?.status === "success" ? res.value : res: handles "committed" (-> 🔵 Blue + Notice on user tap, or 🟠 Orange
      if changeCount increased), "nothing-to-commit" (-> 🔵 Blue if canPush(), else clean "idle" or existing "success", unless
      edits arrived -> 🟠 Orange), and "skipped" / error / catch (-> keeps 🟠 Orange isDirty = true, shows Notice only for user
      taps, never lifecycle-exit or desktop-quit, and never throws).
      • Guarded onGitRefsChanged() with changeCount and pendingLocalCommits so normal git events continue processing while async
      canPush() cannot overwrite mid-commit edits back to Blue.
  • Repo sync: Copied vault main.js to repo main.js.
  • Docs: Updated only the desktop-quit tasks and local-commit notes in
  /storage/emulated/0/Documents/Obsidian/GIT_SYNC_ARCHITECTURE_PROPOSAL.md and
  /storage/emulated/0/Documents/Obsidian/GIT_SYNC_COMPANION_PROPOSAL.md (kept the still-valid triggerCommitAndSync clean-vault
  offline suspected bug notes). Appended ### Follow-up (quit tasks + local commit status) to
  /storage/emulated/0/Documents/Obsidian/REPORT.md:816 and one entry to
  /storage/emulated/0/Documents/Obsidian/TECHNICAL_CHANGE_REPORT.md:98.
  ──────
  3. Raw Verification Output & Backup Diffs
    === 1. node --check ===
    node --check OK
    === 2. cmp vault vs repo main.js ===
    cmp OK: BYTE-IDENTICAL
    === 3. tsc --noEmit ===
    tsc --noEmit OK
    === 4. git status & append-only numstat ===
     M .obsidian/plugins/git-sync-companion/main.js
     M GIT_SYNC_ARCHITECTURE_PROPOSAL.md
     M GIT_SYNC_COMPANION_PROPOSAL.md
     M REPORT.md
     M TECHNICAL_CHANGE_REPORT.md
    10    0    REPORT.md
    1    0    TECHNICAL_CHANGE_REPORT.md
    === 5. grep proposals for does not register | suspected ===
    /storage/emulated/0/Documents/Obsidian/GIT_SYNC_ARCHITECTURE_PROPOSAL.md:62:  - **Airplane-Mode / Offline & Mid-Sync End
    States:** If edits occur during sync (`hasEditsDuringSync`), FAB ends **🟠 Orange (`dirty`)**. Otherwise, if local unpushed
    commits remain (`canPush() === true`, e.g., local commit succeeded before pull/push failed offline), FAB ends **🔵 Blue
    (`committed`)**. *(Suspected code bug: if `canPush()` is `false` on a clean vault and offline pull fails, `obsidian-git`
    catches `NoNetworkError` internally so the `else` branch falls through to `showSuccessFeedback()`, showing **🟢 Green**).*
    /storage/emulated/0/Documents/Obsidian/GIT_SYNC_COMPANION_PROPOSAL.md:94:* 🟢 **Green Checkmark (`.gitsync-fab-success`):**
    Synced cleanly with GitHub remote (resets to Idle after `2000ms` via `successResetTimer`). *(Suspected code bug: if
    `canPush()` is `false` on a clean vault and offline pull fails, `obsidian-git` catches `NoNetworkError` internally and
    `finally` falls through to `showSuccessFeedback()` -> Green).*
    === 6. diff -u backup vs vault main.js ===
    --- /data/data/com.termux/files/home/backups/pre-fixes-20261201-175047/vault-main.js    2026-12-01 17:50:47.641128165 +0530
    +++ /storage/emulated/0/Documents/Obsidian/.obsidian/plugins/git-sync-companion/main.js    2026-12-01 17:51:37.733128168
    +0530
    @@ -30,6 +30,9 @@
         this.isCommittedLocally = false;
         this.isSyncing = false;
         this.hasEditsDuringSync = false;
    +    this.changeCount = 0;
    +    this.pendingLocalCommits = 0;
    +    this.pendingCommitStartChangeCount = null;

         this.fabEl = null;
         this.successResetTimer = null;
    @@ -99,12 +102,36 @@
         window.addEventListener("resize", this.handleResize);

         this.registerEvent(
    -      this.app.workspace.on("quit", async () => {
    -        await this.flushActiveEditor();
    -        if (this.settings.exitAction === "commit" && this.isDirty) {
    -          await this.triggerLocalCommit("desktop-quit");
    -        } else if (this.settings.exitAction === "sync" && (this.isDirty || this.isCommittedLocally)) {
    -          await this.triggerCommitAndSync("desktop-quit");
    +      this.app.workspace.on("quit", (tasks) => {
    +        const runQuitWork = async () => {
    +          let timeoutId = null;
    +          const work = (async () => {
    +            await this.flushActiveEditor();
    +            if (this.settings.exitAction === "commit" && this.isDirty) {
    +              await this.triggerLocalCommit("desktop-quit");
    +            } else if (this.settings.exitAction === "sync" && (this.isDirty || this.isCommittedLocally)) {
    +              await this.triggerCommitAndSync("desktop-quit");
    +            }
    +          })().catch((err) => {
    +            console.error("[GitSync Companion] Quit handler error:", err);
    +          });
    +
    +          try {
    +            const timeoutPromise = new Promise((resolve) => {
    +              timeoutId = window.setTimeout(resolve, 10000);
    +            });
    +            await Promise.race([work, timeoutPromise]);
    +          } finally {
    +            if (timeoutId !== null) {
    +              window.clearTimeout(timeoutId);
    +            }
    +          }
    +        };
    +
    +        if (tasks && typeof tasks.add === "function") {
    +          tasks.add(runQuitWork);
    +        } else {
    +          runQuitWork();
             }
           })
         );
    @@ -130,6 +157,7 @@
       }

       onVaultChange(type) {
    +    this.changeCount++;
         this.isDirty = true;
         this.isCommittedLocally = false;
         if (this.isSyncing) {
    @@ -148,30 +176,101 @@
         const gitPlugin = this.app.plugins?.getPlugin("obsidian-git");
         if (!gitPlugin) return;

    +    const isUserTap = source !== "lifecycle-exit" && source !== "desktop-quit";
    +    const changeCountBefore = this.changeCount;
    +    if (this.pendingLocalCommits === 0) {
    +      this.pendingCommitStartChangeCount = changeCountBefore;
    +    }
    +    this.pendingLocalCommits++;
    +
    +    const markDirty = () => {
    +      this.isDirty = true;
    +      this.isCommittedLocally = false;
    +      this.syncState = "dirty";
    +      this.updateFabUI();
    +    };
    +
    +    const markCommitted = () => {
    +      this.isDirty = false;
    +      this.isCommittedLocally = true;
    +      this.syncState = "committed";
    +      this.updateFabUI();
    +    };
    +
         try {
           console.log(`[GitSync Companion] Fast local commit (${source})...`);
    -      await new Promise((resolve) => {
    +      const res = await new Promise((resolve) => {
             if (gitPlugin.promiseQueue?.addTask && gitPlugin.gitActions?.commit) {
               gitPlugin.promiseQueue.addTask(
                 () => gitPlugin.gitActions.commit({ fromAuto: true, mode: "all" }),
    -            (res) => resolve(res)
    +            (result) => resolve(result)
               );
             } else {
    -          this.app.commands.executeCommandById("obsidian-git:commit");
    -          resolve(null);
    +          const executed = this.app.commands.executeCommandById("obsidian-git:commit");
    +          resolve(executed ? { status: "fallback-dispatched" } : { status: "failed" });
             }
           });

    -      this.isDirty = false;
    -      this.isCommittedLocally = true;
    -      this.syncState = "committed";
    -      this.updateFabUI();
    +      const outcome = res?.status === "success" ? res.value : res;
    +      const commitStatus = outcome?.status;

    -      if (source !== "lifecycle-exit" && source !== "desktop-quit") {
    -        new Notice("GitSync: Saved locally", 1500);
    +      if (this.changeCount !== changeCountBefore) {
    +        markDirty();
    +        return;
           }
    -    } catch (err) {
    +
    +      if (commitStatus === "committed" || commitStatus === "fallback-dispatched") {
    +        markCommitted();
    +        if (isUserTap) {
    +          new Notice("GitSync: Saved locally", 1500);
    +        }
    +        return;
    +      }
    +
    +      if (commitStatus === "nothing-to-commit") {
    +        let canPush = false;
    +        try {
    +          if (gitPlugin?.gitManager?.canPush) {
    +            canPush = await gitPlugin.gitManager.canPush();
    +          }
    +        } catch (e) {}
    +
    +        if (this.changeCount !== changeCountBefore) {
    +          markDirty();
    +        } else if (canPush) {
    +          markCommitted();
    +        } else {
    +          this.isDirty = false;
    +          this.isCommittedLocally = false;
    +          if (this.syncState !== "success") {
    +            this.syncState = "idle";
    +            this.updateFabUI();
    +          }
    +        }
    +        return;
    +      }
    +
    +      markDirty();
    +      if (isUserTap) {
    +        const reason = outcome?.reason ? ` (${outcome.reason})` : "";
    +        new Notice(
    +          commitStatus === "skipped"
    +            ? `GitSync: Local commit skipped${reason}`
    +            : "GitSync: Local commit failed",
    +          3000
    +        );
    +      }
    +    } catch (err) {
           console.error("[GitSync Companion] Local commit failed:", err);
    +      markDirty();
    +      if (isUserTap) {
    +        new Notice(`GitSync: Local commit failed (${err?.message || err})`, 3000);
    +      }
    +    } finally {
    +      this.pendingLocalCommits = Math.max(0, this.pendingLocalCommits - 1);
    +      if (this.pendingLocalCommits === 0) {
    +        this.pendingCommitStartChangeCount = null;
    +      }
         }
       }

    @@ -304,11 +403,25 @@
         // ignore intermediate events to avoid flipping FAB to blue mid-sync.
         if (this.isSyncing) return;

    +    const refsStartChangeCount = this.changeCount;
    +    const commitStartChangeCount =
    +      this.pendingLocalCommits > 0 ? this.pendingCommitStartChangeCount : null;
    +    if (commitStartChangeCount !== null && this.changeCount !== commitStartChangeCount) {
    +      return;
    +    }
    +
         const gitPlugin = this.app.plugins?.getPlugin("obsidian-git");

         if (gitPlugin?.gitManager?.canPush) {
           try {
             const canPush = await gitPlugin.gitManager.canPush();
    +        if (
    +          this.isSyncing ||
    +          this.changeCount !== refsStartChangeCount ||
    +          (commitStartChangeCount !== null && this.changeCount !== commitStartChangeCount)
    +        ) {
    +          return;
    +        }
             if (canPush) {
               // Local commits exist, unpushed -> maintain Blue "Committed" badge!
               this.isDirty = false;
    @@ -320,6 +433,14 @@
           } catch (e) {}
         }

    +    if (
    +      this.isSyncing ||
    +      this.changeCount !== refsStartChangeCount ||
    +      (commitStartChangeCount !== null && this.changeCount !== commitStartChangeCount)
    +    ) {
    +      return;
    +    }
    +
         // Fully in sync with remote
         this.isDirty = false;
         this.isCommittedLocally = false;
    === 7. diff -u backup vs src/main.ts ===
    --- /data/data/com.termux/files/home/backups/pre-fixes-20261201-175047/src-main.ts    2026-12-01 17:50:47.713128165 +0530
    +++ /data/data/com.termux/files/home/projects/git-sync-companion/src/main.ts    2026-12-01 17:52:09.889128170 +0530
    @@ -1,4 +1,4 @@
    -import { Plugin, Notice, Platform, MarkdownView } from "obsidian";
    +import { Plugin, Notice, Platform, MarkdownView, Tasks } from "obsidian";
     import { GitSyncCompanionSettings, DEFAULT_SETTINGS, SyncState } from "./types";
     import { GitSyncCompanionSettingTab } from "./settings";

    @@ -17,6 +17,9 @@
       isCommittedLocally = false;
       isSyncing = false;
       hasEditsDuringSync = false;
    +  changeCount = 0;
    +  pendingLocalCommits = 0;
    +  pendingCommitStartChangeCount: number | null = null;

       fabEl: HTMLElement | null = null;
       successResetTimer: number | null = null;
    @@ -83,12 +86,36 @@
         document.addEventListener("visibilitychange", this.handleVisibilityChange);

         this.registerEvent(
    -      this.app.workspace.on("quit", async () => {
    -        await this.flushActiveEditor();
    -        if (this.settings.exitAction === "commit" && this.isDirty) {
    -          await this.triggerLocalCommit("desktop-quit");
    -        } else if (this.settings.exitAction === "sync" && (this.isDirty || this.isCommittedLocally)) {
    -          await this.triggerCommitAndSync("desktop-quit");
    +      this.app.workspace.on("quit", (tasks: Tasks) => {
    +        const runQuitWork = async () => {
    +          let timeoutId: number | null = null;
    +          const work = (async () => {
    +            await this.flushActiveEditor();
    +            if (this.settings.exitAction === "commit" && this.isDirty) {
    +              await this.triggerLocalCommit("desktop-quit");
    +            } else if (this.settings.exitAction === "sync" && (this.isDirty || this.isCommittedLocally)) {
    +              await this.triggerCommitAndSync("desktop-quit");
    +            }
    +          })().catch((err) => {
    +            console.error("[GitSync Companion] Quit handler error:", err);
    +          });
    +
    +          try {
    +            const timeoutPromise = new Promise<void>((resolve) => {
    +              timeoutId = window.setTimeout(resolve, 10000);
    +            });
    +            await Promise.race([work, timeoutPromise]);
    +          } finally {
    +            if (timeoutId !== null) {
    +              window.clearTimeout(timeoutId);
    +            }
    +          }
    +        };
    +
    +        if (tasks && typeof tasks.add === "function") {
    +          tasks.add(runQuitWork);
    +        } else {
    +          runQuitWork();
             }
           })
         );
    @@ -129,6 +156,7 @@
       }

       onVaultChange(type: string) {
    +    this.changeCount++;
         this.isDirty = true;
         this.isCommittedLocally = false;
         if (this.isSyncing) {
    @@ -147,30 +175,101 @@
         const gitPlugin = (this.app as any).plugins?.getPlugin("obsidian-git");
         if (!gitPlugin) return;

    +    const isUserTap = source !== "lifecycle-exit" && source !== "desktop-quit";
    +    const changeCountBefore = this.changeCount;
    +    if (this.pendingLocalCommits === 0) {
    +      this.pendingCommitStartChangeCount = changeCountBefore;
    +    }
    +    this.pendingLocalCommits++;
    +
    +    const markDirty = () => {
    +      this.isDirty = true;
    +      this.isCommittedLocally = false;
    +      this.syncState = "dirty";
    +      this.updateFabUI();
    +    };
    +
    +    const markCommitted = () => {
    +      this.isDirty = false;
    +      this.isCommittedLocally = true;
    +      this.syncState = "committed";
    +      this.updateFabUI();
    +    };
    +
         try {
           console.log(`[GitSync Companion] Fast local commit (${source})...`);
    -      await new Promise((resolve) => {
    +      const res: any = await new Promise((resolve) => {
             if (gitPlugin.promiseQueue?.addTask && gitPlugin.gitActions?.commit) {
               gitPlugin.promiseQueue.addTask(
                 () => gitPlugin.gitActions.commit({ fromAuto: true, mode: "all" }),
    -            (res: any) => resolve(res)
    +            (result: any) => resolve(result)
               );
             } else {
    -          (this.app as any).commands.executeCommandById("obsidian-git:commit");
    -          resolve(null);
    +          const executed = (this.app as any).commands.executeCommandById("obsidian-git:commit");
    +          resolve(executed ? { status: "fallback-dispatched" } : { status: "failed" });
             }
           });

    -      this.isDirty = false;
    -      this.isCommittedLocally = true;
    -      this.syncState = "committed";
    -      this.updateFabUI();
    +      const outcome = res?.status === "success" ? res.value : res;
    +      const commitStatus = outcome?.status;

    -      if (source !== "lifecycle-exit" && source !== "desktop-quit") {
    -        new Notice("GitSync: Saved locally", 1500);
    +      if (this.changeCount !== changeCountBefore) {
    +        markDirty();
    +        return;
           }
    -    } catch (err) {
    +
    +      if (commitStatus === "committed" || commitStatus === "fallback-dispatched") {
    +        markCommitted();
    +        if (isUserTap) {
    +          new Notice("GitSync: Saved locally", 1500);
    +        }
    +        return;
    +      }
    +
    +      if (commitStatus === "nothing-to-commit") {
    +        let canPush = false;
    +        try {
    +          if (gitPlugin?.gitManager?.canPush) {
    +            canPush = await gitPlugin.gitManager.canPush();
    +          }
    +        } catch (e) {}
    +
    +        if (this.changeCount !== changeCountBefore) {
    +          markDirty();
    +        } else if (canPush) {
    +          markCommitted();
    +        } else {
    +          this.isDirty = false;
    +          this.isCommittedLocally = false;
    +          if (this.syncState !== "success") {
    +            this.syncState = "idle";
    +            this.updateFabUI();
    +          }
    +        }
    +        return;
    +      }
    +
    +      markDirty();
    +      if (isUserTap) {
    +        const reason = outcome?.reason ? ` (${outcome.reason})` : "";
    +        new Notice(
    +          commitStatus === "skipped"
    +            ? `GitSync: Local commit skipped${reason}`
    +            : "GitSync: Local commit failed",
    +          3000
    +        );
    +      }
    +    } catch (err: any) {
           console.error("[GitSync Companion] Local commit failed:", err);
    +      markDirty();
    +      if (isUserTap) {
    +        new Notice(`GitSync: Local commit failed (${err?.message || err})`, 3000);
    +      }
    +    } finally {
    +      this.pendingLocalCommits = Math.max(0, this.pendingLocalCommits - 1);
    +      if (this.pendingLocalCommits === 0) {
    +        this.pendingCommitStartChangeCount = null;
    +      }
         }
       }

    @@ -303,11 +402,25 @@
         // ignore intermediate events to avoid flipping FAB to blue mid-sync.
         if (this.isSyncing) return;

    +    const refsStartChangeCount = this.changeCount;
    +    const commitStartChangeCount =
    +      this.pendingLocalCommits > 0 ? this.pendingCommitStartChangeCount : null;
    +    if (commitStartChangeCount !== null && this.changeCount !== commitStartChangeCount) {
    +      return;
    +    }
    +
         const gitPlugin = (this.app as any).plugins?.getPlugin("obsidian-git");

         if (gitPlugin?.gitManager?.canPush) {
           try {
             const canPush = await gitPlugin.gitManager.canPush();
    +        if (
    +          this.isSyncing ||
    +          this.changeCount !== refsStartChangeCount ||
    +          (commitStartChangeCount !== null && this.changeCount !== commitStartChangeCount)
    +        ) {
    +          return;
    +        }
             if (canPush) {
               // Local commits exist, unpushed -> maintain Blue "Committed" badge!
               this.isDirty = false;
    @@ -319,6 +432,14 @@
           } catch (e) {}
         }

    +    if (
    +      this.isSyncing ||
    +      this.changeCount !== refsStartChangeCount ||
    +      (commitStartChangeCount !== null && this.changeCount !== commitStartChangeCount)
    +    ) {
    +      return;
    +    }
    +
         // Fully in sync with remote
         this.isDirty = false;
         this.isCommittedLocally = false;
