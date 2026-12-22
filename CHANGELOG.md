# Changelog

All notable changes to this project are documented here. Format loosely follows
[Keep a Changelog](https://keepachangelog.com/); versions are [SemVer](https://semver.org/).

## [2.4.5] — 2026-12-22 — Bob Shell 2.2.0

### Fixed

- **Long ACP dispatches no longer end early as `budget`.** Bob Shell 2.2.0 started sending `usage_update`, whose
  `used` is the context-window size; the worker read it as output tokens, so a task stopped once its context
  passed the ceiling (100k by default, 50k with a small estimate). Shell reports no output count, so the token
  budget is inert over ACP and the worker says so once. Each report now counts as a turn toward
  `--max-turns`, and a blocked task's note keeps the turn count.
- **Bob Shell is found in its new package.** 2.2.0 moved from `bobshell` to `@ibm/bob`, so the worker missed the
  bundle and launched `bob` through `cmd.exe` with unescaped arguments (Node's `DEP0190` warning). It now looks
  for `@ibm/bob` first, then `bobshell`, and logs which one it launched.

## [2.4.4] — 2026-11-09 — Headless plan dispatches and re-queued answers

### Fixed

- **Headless plan/review/ask dispatches no longer stall on a file write.** Bob's plan mode writes a
  `*-plan.md` (a built-in create-plan skill); over ACP the read-only profile turned that into a permission
  prompt nobody could answer, parking the task `needs_input`. Read-only modes now reject writes and tell Bob
  to put the plan or findings in the result. A rejected write's content is appended to the result, and three
  rejections end the dispatch.
- **Answering a question raised after the dispatch ended re-runs the task.** Idle-park, denied-command and
  wrong-Bob answers used to flip the task to `in_progress` with nothing driving it, and the answer never
  reached Bob. They now re-queue it `pending`, with the last three answers in the prompt under
  `## Operator answers`. The third answer to the same kind of question parks it `blocked` instead of looping.
  The answer and the status change are one transaction and never overwrite a task that has moved on.
  `bob answer` and `answer_task_question` report where the task went (`resumedTo`).
- **A read-only dispatch that dies no longer rolls back the checkout.** The diff may be another session's work
  in the same checkout; it's now snapshotted to `bob/task-<id>` but not reverted.

### Upgrading

- Upgrade the worker, CLI and MCP server (including the Claude Code plugin's cached copy) together. An older
  CLI or MCP server still answers the old way; the new worker re-queues those orphaned tasks before each pull.

## [2.4.3] — 2026-10-19 — Bob 2.x command auto-approve that works

### Fixed

- **Bob 2.x headless auto-approve now auto-runs commands.** The global settings overlay wrote
  `approvedCommands: ["*"]`, but Bob matches whole words from the start of the command with no wildcard, so
  `"*"` matched nothing and every command prompted. An in-process dispatch has no reply channel, so it would
  stall. The overlay now lists build/test runners (`npm test`, `npm run`, `tsc`, `pytest`, …), local
  non-destructive git (`status`, `diff`, `log`, `add`, `commit`, …) and `ls`/`dir`/`pwd`/`cd`, all allowed by
  the command policy too. Shell readers, interpreters and work-discarding git still prompt: Bob can't express
  the policy's deny rules, and this file applies to every Bob session.
- **`bobTasks.allowCommands` reaches Bob too**, but only its user-level value, and only entries that name a
  subcommand (not a flag, launcher, `exec` or `dlx`) and pass the deny rules (`bobTasks.denyCommands`
  included). A bare `git` would make Bob auto-run `git push`, and `sh -c` or `python -c` anything; skipped
  entries are logged. A workspace setting can turn `bobTasks.autoApproveGlobal` off but not on.
- **The overlay no longer wipes the user's own approval settings.** It used to replace the whole `approval`
  block. It now keeps `deniedCommands`, `permissionOptions`, other executors and unknown keys, and replaces
  only `approvedCommands` and the keys it sets.
- **A repo's settings can no longer choose what the extension runs.** `bobTasks.connectorPath`, `nodePath` and
  `classifierCliPath` are user-level only, so a workspace value is ignored. The extension declares itself off
  in untrusted workspaces. Connector auto-detect (an open folder with `dist/worker.js`) runs only in a trusted
  one, and the legacy `projectRoot` fallback reads only the user-level value.

### Upgrade notes

- If you set `bobTasks.connectorPath`, `nodePath` or `classifierCliPath` in a workspace's
  `.vscode/settings.json`, move it to user settings.

- The file is user-global, so these auto-runs apply to interactive Bob chats in every project. It is written
  on each in-process connect, and an ACP-only setup keeps whatever is already there. Uninstalling doesn't
  revert it: turn off `bobTasks.autoApproveGlobal` and edit `~/.bob/settings/settings.json` by hand.
- Bob Shell 2.0.2 ignores these settings over ACP and asks the client about every non-read tool call. Bob
  Shell 2.0.6+ applies them, so upgrading it means the ACP worker auto-runs the same list without consulting
  the permission gate.

## [2.4.2] — 2026-09-07 — Drained, bounded git on the checkpoint path

### Fixed

- **A chatty git can no longer wedge the worker's finalize.** `runGit` read only stdout, so a `git add -A`
  that wrote more than the pipe buffer to stderr (250 KB of CRLF warnings on one repo) blocked forever
  inside checkpoint-before-death, between the heartbeat stamp and the status write: the task stayed
  `in_progress` behind a live heartbeat and nothing else was pulled. stderr is now drained; a 4 KB tail is
  kept and surfaced in failure notes.
- **A failed untracked-file listing no longer reads as "no untracked files".** `listUntracked` returns null
  on failure. No checkpoint is captured without a listing (a restore deletes whatever is untracked and
  absent from it), and the judge claims no created files without one (they become cleanup-removable
  artifacts).
- **A failed `stash create` no longer baselines a checkpoint at HEAD**, which would have let a later revert
  discard pre-task edits.

### Changed

- **Every checkpoint operation runs under one 120 s deadline** shared by its git calls; post-restore
  bookkeeping (task branch, pin release) gets its own so an exhausted one can't skip it. The judge's
  per-dispatch captures share a 60 s deadline, with the cleanup `reset` on a fresh one.
- **A restore refuses when the pre-revert recovery pin cannot be built** or the deadline fired, instead of
  reverting with no recovery ref; the note carries git's stderr.
- The worker logs a refused restore distinctly from "nothing to preserve" and notes on the task when a
  checkpoint could not be captured in a git repo.

## [2.4.1] — 2026-09-07 — ACP: no stray task per worker start

### Fixed

- **The ACP worker's startup probe no longer leaves an empty task in Bob's history.** `connect()` opens a
  throwaway session to surface auth and license problems before the first dispatch; Bob Shell writes that
  session into the same `~/.bob/db/bob.db` the IDE reads, so every worker start added a blank task to the
  IDE's task list. The probe now deletes its session (`session/delete`, which Bob Shell advertises).
- **Docs: ACP tasks do appear in the IDE's task history.** 2.4.0 said Bob Shell kept its own session store;
  it shares the IDE's, so tasks dispatched over ACP show up in the Bob window like any other.

## [2.4.0] — 2026-09-07 — Bob Shell over ACP + Bob 2.1 lifecycle hooks

IBM's August 2026 release made Bob Shell an [Agent Client Protocol](https://agentclientprotocol.com) agent
(`bob acp`: JSON-RPC over stdio with sessions, modes, streamed updates, per-tool-call permission requests
and cancel) and gave Bob IDE 2.1 lifecycle hooks. Together they restore what 2.0 removed with the IPC pipe:
an out-of-process control channel with an event stream and a reply channel. Bob IDE 2.1.0 itself needs no
driver changes — `startTask`, the bob.db schema (still migration 010) and the auto-approve keys are unchanged.

### Added

- **Bob Shell (ACP) transport — `node dist/worker.js --acp`.** One `bob acp --trust` process per task: a
  session in the project folder, the board's mode (1.x slugs mapped as on 2.0, an unoffered mode downgraded
  with a warning), the task as the prompt. The 1.x gate layer runs unchanged over it: a permission request is
  an `ask` the gates answer per call (`command` for a shell command, `tool` for `switch_mode` and anything the
  mode profile doesn't auto-allow) — nothing is written into Bob's settings; a turn ending on
  `ask_followup_question` is the `followup` ask, answered as the next prompt on the same session;
  `session/update` drives the idle watchdog, `usage_update` the token budget, `session/cancel` the kills, and
  `stopReason` is the completion signal. No IDE window, no pipe; N worktrees are N workers. `--bob-shell`
  names the launcher or the `bobshell/dist/bob.js` bundle (preferred when found beside the PATH shim);
  `--acp-args` passes extra `bob acp` flags. Extension: `bobTasks.transport: "acp"`, `bobShellPath`, `acpArgs`.
  Needs Bob Shell 2.x (`bob.ibm.com/download`, not npm) logged in once or `BOB_API_KEY`, and the license
  accepted once per Shell version (`--acp-args --accept-license`). Review findings are parsed from the result
  text (no `submit_review_findings`).
  On Bob Shell 2.0.2 there is no `usage_update` (the token budget is inert; turns = prompt turns) and no
  `ask_followup_question` tool over ACP (a question comes back as the turn's text, never a wedge).
- **Stop-hook completion signal (Bob 2.1+, in-process driver).** A `Stop` lifecycle hook in Bob's global
  settings (`dist/hook-stop.js`, `bobTasks.hooks.stopSignal`, default on) writes a marker per task; the
  completion watch settles on it once the task row has left `running`, instead of waiting for bob.db to go
  quiet, and the marker's `last_assistant_message` backs up the result read. The hook's `session_id` is the
  bob.db task id; Bob applies a settings change without a restart. The quiescence watch remains the fallback.
  The hooks are removed when the loop stops.
- **PreToolUse command gate (Bob 2.1+, opt-in).** `bobTasks.hooks.commandGate` installs a `PreToolUse` hook
  on `execute_command` (`dist/hook-pretool.js`) that exits 2 for a command the command policy denies — the
  first command gate the 2.x IDE path has had, since auto-approve otherwise runs anything. Off by default:
  a global hook applies to every Bob task on the machine. `bobTasks.denyCommands` feeds it and the worker.

### Changed

- The worker's client is typed on a `WorkerClient` interface (the driver core plus the gate surface), so the
  pipe client and the ACP driver are interchangeable; `permissionPolicy` on the dispatch options carries the
  mode profile's auto-approve flags to the ACP driver (the pipe client ignores it).
- Hook command parts carrying shell-active characters are refused, and the ACP and hook settings are
  machine-scoped: they feed a command Bob runs on every task, so a workspace must not be able to set them.

## [2.3.1] — 2026-08-14 — Bob 2.0.3: mode preflight

Verified against the 2.0.3 bundle and a live store: `startTask`, the tasks/messages/`task_pending_approvals`
schema (newest migration is still 2.0.2's `010_pending_approvals`), the active→running→active lifecycle, and
the `settings.json` auto-approve keys are all unchanged, so 2.0.3 needs no driver changes. The `costs` JSON
gained a `contextTokens` field, which the existing parser ignores. The fix below is a pre-existing gap 2.0.3
did not cause.

### Fixed

- **A mode the workspace can't load no longer hangs the dispatch.** `review`/`refactor`/`devsecops` are not
  Bob built-ins — 2.0.3 ships `agent`/`plan`/`ask` — they come from the workspace's `.bob/custom_modes.yaml`
  that `init-project-board.mjs` installs. In a project without that file the slug doesn't resolve, and Bob
  reports it by doing nothing: `startTask` → `handleInputMessage` posts "Invalid mode used." to the webview
  and returns, after `openTask` has already created the task row. The driver correlated a row that never ran,
  so `updated_at` never passed `created_at`, the completion watch never settled, and the dispatch burned its
  full wall clock to report a bare `timeout`. It now resolves the slug against the workspace's modes first,
  names the file to add, and runs the turn in a fallback mode rather than stalling. The fallback preserves
  the mode's safety profile: a read-only slug lands on `ask` — the only built-in with no `edit` group — not
  on write-capable `agent`, so a review that lost its custom mode still cannot rewrite the code it was sent
  to inspect.

## [2.3.0] — 2026-08-07 — Bob 2.0.2: trust preflight + approval-wedge fast-abort

Verified against the 2.0.2 bundle: every contract the driver relies on (startTask, tasks/messages schema,
lifecycle, mode resolution, settings keys) is unchanged; what 2.0.2 adds is the trust gate and the
pending-approval persistence below.

### Added

- **Workspace-trust preflight.** Bob 2.0.2 runs an untrusted workspace on pristine defaults — auto-approve
  OFF, workspace custom modes hidden, `~/.bob/settings/settings.json` ignored — so a headless dispatch
  there wedges on its first tool prompt or throws "Mode not found". The driver now fails such a dispatch
  up front (before the settings.json auto-approve write), naming the folder to trust. Trust flows live
  from `vscode.workspace.isTrusted` through an optional host seam; an older extension build that doesn't
  supply it reads as unknown and keeps the pre-2.0.2 behavior.
- **Approval-wedge fast-abort.** 2.0.2 persists a tool request auto-approve didn't cover to bob.db
  (`task_pending_approvals`) while the task sits frozen on it. The completion watch polls those rows: an
  approval older than `approvalWedgeMs` (default 5s) aborts the dispatch immediately with the tool named —
  e.g. `execute_command (execute)` — instead of burning the dispatch timeout (default 5 min). A finished
  turn still reports its true outcome past a stale approval row; a pre-2.0.2 store (no table) is a no-op.
- **npm publish rides the release tag.** The same `v*` tag that ships the .vsix + GitHub release now also
  publishes `@pounceai/bob-control` (tag↔manifest drift gated on both manifests, idempotent on re-runs;
  needs the `NPM_TOKEN` repo secret). A manual workflow run does `npm publish --dry-run` instead.

## [2.2.0] — 2026-07-09 — worker webhook + drainer health signal

### Added

- **`--webhook <url>` on the worker.** POSTs notable transitions (a task done / blocked / needs-input /
  retrying, and the worker stopping / erroring) to a URL as `application/json`. One payload serves Slack
  (`text`), Discord (`content`), and a generic receiver (`{ event, seq, data, worker, ts }`; `seq` is
  monotonic within `worker.run`, a per-process id, so a restart reads as a new run, not data loss).
  Best-effort: a POST never blocks or crashes the drain, an in-flight cap drops bursts to a slow endpoint
  (re-warning on each new overload), and pending POSTs flush before every exit so the final event lands.
  The URL is validated at startup (http/https only) and redacted in logs; `--webhook-secret <s>` HMAC-signs
  the body (`X-Bob-Signature`) and fails loud when passed without `--webhook`.
- **`board_status.worker_draining.last_dispatch`** — each live drainer's most recent dispatch outcome
  (status, failure detail, freshness), stamped by both the 2.0 in-process loop and the standalone worker,
  so a live-but-failing drainer (e.g. Bob logged out → every dispatch aborts) surfaces up front instead of
  reading as a healthy heartbeat. Detail is stored only for failures — success text never reaches the board.
- **Full review findings on the 2.0 in-process driver** — review-mode dispatches parse Bob's whole
  transcript into the structured `bob-review` board note (parity with 1.x), not just the closing summary.

### Fixed

- **The review parser no longer invents findings from prose headings.** A `### ` section with no severity
  and no `Location`/`Category` field (a reasoning turn's "Investigation plan") is skipped instead of
  persisted as a phantom `info` finding.

## [2.1.0] — 2026-07-03 — npm distribution + untracked-aware verifier

_Correction: `--webhook` was listed here but merged after the 2.1.0 npm publish; it shipped in 2.2.0._

### Added

- **Published to npm as `@pounceai/bob-control`.** `npx -y @pounceai/bob-control` runs the MCP server
  standalone via a new `bob-control` bin. The `files` allowlist ships only runtime `dist` (no tests or
  fixtures), and a `check:shebang` publish gate guards both bin shebangs.

### Fixed

- **The verifier sees edits to files that stay untracked.** The completion check and LLM judge diffed with
  `git status`/`git diff HEAD`, blind to an edit to a file already untracked when the task started — so real
  work read as "no changes" and was aborted. Both now diff two untracked-aware `git write-tree` snapshots.
  A failed tree diff falls through to the ref diff instead of reporting "no changes", a timed-out snapshot is
  killed rather than leaked, and both degradations log to stderr.
- **The create_task race-warning fires for a live-but-idle drainer.** It keyed off in-progress tasks, so it
  stayed silent in exactly the mid-curation race it guards. It now reads the worker heartbeat, matched to the
  task's tags; the redundant `worker_likely_active` field is dropped from `board_status` (use `worker_draining`).

## [2.0.2] — 2026-06-30 — Faster completion + Bob-skill correctness

### Fixed

- **The board settles ~3× faster after Bob finishes.** With no "done" event on 2.0, the completion watch
  infers a finished turn by waiting for the root to leave `running` and stay quiet — a fixed 8s window, so
  `await_task` (and the board) lagged Bob's visible completion by ~9s on *every* task. Measured against the
  live loop: the lag is flat regardless of turn length, and the result text lands within ~0.3s of the status
  flip. The quiet window is cut to 2s (poll 1s→0.4s), dropping the post-completion lag to ~3s with a ~6×
  margin over the result-write tail.
- **Bob review/security skills hand over a scope, not an embedded diff.** `bob-review` / `bob-security` (and
  the `/bob-review-diff` command) pasted the whole diff into the task on a false "review mode can't run git"
  premise — but `review` / `refactor` / `devsecops` modes carry the `read` + `command` groups and run git
  themselves. They now pass a git range or file list, which also scopes cleanly in a shared working tree
  (and stops a large diff overrunning the task's own size bound).
- **Dispatch tasks pin to the live drainer.** The skills hardcoded categorization tags; a tag-pinned drainer
  wouldn't pull them, so the task sat `pending` and the skill dead-ended at "queued." Each skill now adds the
  live drainer's pin tag (when it serves this checkout) so the task actually drains.

### Internal

- Completion-watch tuning single-sourced as `DEFAULT_QUIET_MS` / `DEFAULT_POLL_MS` in `bob2-taskstore`
  (imported by the in-process driver), where it was duplicated.
- PR & commit message convention added to `CLAUDE.md`.

## [2.0.1] — 2026-06-26 — Bob 2.0 liveness + routing single-source

Makes the board honest about the Bob 2.0 in-process loop, recovers tasks it strands on a crash, and
collapses the dispatcher's keyword table to one source. No change to dispatch behavior itself.

### Fixed

- **`worker_draining` now reflects the 2.0 in-process loop.** The loop never emitted a heartbeat, so
  `board_status.worker_draining` read `false` — and the skills told you to "start a worker" — even while it
  was actively draining. It now beats like the 1.x worker: `draining` is true whenever the loop runs.
- **Stale `in_progress` recovery on 2.0.** A hard-killed window left its in-flight task stranded
  `in_progress` forever; the loop now reclaims at startup (like the 1.x worker), guarded by a live-peer
  check so it can't re-queue a co-running drainer's task on a shared board.
- **Heartbeat can't leak.** The loop's teardown moved into a step-isolated `try/finally`, so a throw can't
  orphan the interval and pin `worker_draining` true forever.

### Added

- **`predict_mode` MCP tool** — previews a task's routed mode / source / risk straight from the dispatcher's
  router (`modes.ts`). The foreman docs (`/bob-route`, `/bob-next`, `/bob-new`, bob-foreman) now call it
  instead of hand-copying the keyword table (which had silently drifted); a parity test guards re-encoding.
- **`worker_draining.tags`** — each live worker's `--tag` pin (null = unfiltered), so `board_status` shows
  why a live worker isn't pulling a given task (tag mismatch).

### Internal

- The heartbeat protocol is now one shared `startHeartbeat()` helper used by both the 1.x worker and the
  2.0 loop.
- Plugin docs reconciled with 2.0: transport-aware "start a drainer" guidance, and `needs_input` notes that
  a 2.0 in-process Bob has no board reply channel.

## [2.0.0] — 2026-06-26 — IBM Bob 2.0 support (in-process driver)

The companion extension now **auto-detects Bob 1.x vs 2.0** and drives each natively from one build.
IBM Bob 2.0 removed the `node-ipc` pipe that all of 1.x dispatch rode; on 2.0 the extension runs the
board-drain loop **in-process** and calls Bob's exported `startTask` API. The board, CLI, MCP tools,
modes, gating, and verification are unchanged — only the Bob transport is new.

### Added — Bob 2.0 in-process driver

- **In-process dispatch.** A new `InProcessDriver` calls `getExtension('IBM.bob-code').exports.startTask`
  from the extension host (the only place 2.0 is reachable). No child worker, no pipe.
- **Completion via the task store.** `startTask` returns no id and emits no events, so completion is
  observed by snapshotting `~/.bob/db/bob.db`, correlating our new root by `created_at` + content, and
  polling its `active→running→active` lifecycle to a quiet settle; result text + token costs are read
  back from the `messages`/`costs` columns.
- **Config-based auto-approve**, gated + surfaced. `bobTasks.autoApproveGlobal` (default on) writes the
  headless approval into `~/.bob/settings/settings.json`; the first write shows a one-time notice,
  because it's a user-global, persistent change that disables Bob's command security across every window.
- **Carried over to 2.0:** defer-while-chatting (re-derived from a bob.db poll), verify-and-continue
  (command-verify + plan-stop + the LLM judge), and the `worktree:<name>` tag pin + shared board.
- **Worktrees on 2.0 are simpler** — no per-instance pipe plumbing; each window's in-process loop
  dispatches into its own workspace. See [README → Worktrees](README.md#worktrees-run-n-in-parallel).

### Not supported on Bob 2.0 (no IPC reply channel)

Followup auto-answer, dynamic command-classifier approval, and cancel all relied on the inbound IPC
channel 2.0 removed; they remain **Bob 1.x only**. A queued task that hits an `ask_followup_question`
waits for you in Bob's chat. The related settings (`commandClassifier`, `answerFollowups`,
`escalateAll`, `reviewPlans`, `pipe`) are inert on a 2.0 window.

### Hardened (DevSecOps review)

- **TOCTOU (CWE-377):** the settings write uses a random temp-file name, not a predictable `.tmp`, so a
  same-user process can't pre-place a symlink to redirect it.
- **Cross-window task confusion (CWE-284):** correlation requires our **full** prompt to appear in a
  row's `first_message` (was a 120-char prefix), so a foreign task on the shared bob.db can't be
  mistaken for ours.
- **Log injection (CWE-117):** the URI handler strips control chars before logging.

### Compatibility

- **One build, both Bobs.** The extension detects the running Bob and selects the transport; no separate
  download. **Bob 2.0** is the default (in-process); **Bob 1.x** uses the legacy pipe path.
- Staying on **Bob 1.x** and want the last pipe-only build? `v1.1.0` stays published on
  [Releases](https://github.com/PounceAI/bob-control/releases) with its VSIX attached.

## [1.1.0] — 2026-06-25

The **last Bob-1.x-only release** — see [Compatibility](#compatibility-1x-vs-2x) below.

### Added — run N worktrees of one repo in parallel

One Bob window **and** one worker per worktree on a **single shared board**, partitioned by a
per-task worktree pin and a per-worktree worker lease. Runbook: [README → Worktrees](README.md#worktrees-run-n-in-parallel).

- **Per-instance IPC pipes**, keyed off the worktree path (`tools/print-pipe-name.mjs`, the single
  source of truth) so concurrent Bob windows don't cross-fire over one global pipe.
- **`launch-bob.cmd <worktree-path>`** — launches a Bob bound to one workspace on its own pipe +
  `--user-data-dir` (two Electron instances coexist), seeds auto-approve, and scaffolds
  `bobTasks.pipe` into the worktree's `.vscode/settings.json`.
- **`BOB_TASKS_WORKTREE_SHARED=1`** — every linked worktree resolves the **main** worktree's
  `data/tasks.db` (a no-op for non-worktree dirs); inserted in `defaultDbPath()` after the explicit
  `BOB_TASKS_DB`/`BOB_TASKS_PORTABLE`, before `CLAUDE_PROJECT_DIR`.
- **Worktree pin** — tag a task `worktree:<name>`; the one exact-match tag filter shared by the
  worker's `pickEligible`, `nextTask`, and `get_next_task` routes it end-to-end. Startup reclaim is
  tag-scoped, so workers can share the default `bob` assignee.
- **Worktree lease** — `worker_heartbeats.worktree`; `claimWorktreeLease()` does an atomic
  check-and-claim in one `BEGIN IMMEDIATE` (no two-starts race), refuses a 2nd worker on a live
  checkout, and reclaims a provably-dead one after the heartbeat window. Surfaced as
  `board_status.worker_leases`.
- **Layer-2 mismatch guard** — the worker refuses with a loud `needs_input` when Bob's open folder
  doesn't match the board's worktree, instead of silently editing the wrong tree.

### Compatibility (1.x vs 2.x)

- This was the **last release for IBM Bob 1.x only.** Worktree parallelism — and the whole 1.x
  dispatch path — ride Bob's `node-ipc` named pipe (`ROO_CODE_IPC_SOCKET_PATH`), which **IBM Bob 2.0
  removes.**
- **Bob 2.0** is now supported by the same extension via an **in-process driver** (see the 2.0.0
  entry above): it calls Bob's exported `startTask` API directly and routes per window natively, so the
  1.x per-instance pipe routing and the bundle patch are **superseded, not carried forward.** The
  shared-board layer (resolver, worktree pin, lease) carries forward unchanged.

### Notes

- The layer-2 wrong-Bob guard stays **inert until `node tools/patch-bob-buttons.mjs` is re-run**
  against your installed Bob bundle (it injects the `GetWorkspace` IPC command) and Bob is
  restarted. It degrades safely without the patch: `queryWorkspace` returns null → "unverifiable"
  → the worker proceeds.

## [1.0.0]

- Initial release: MCP server + CLI + auto-dispatch worker over a SQLite task board; IPC dispatch to
  IBM Bob; mode routing, command/risk gating, ask/answer round-trip, LLM-judge verify-and-continue,
  checkpoint/idle/budget resilience guards, and the `bob-companion` Claude Code plugin.
