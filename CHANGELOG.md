# Changelog

What each Sesame Link release changes. The same notes are on the
[documentation's Changelog page](https://link.sesame.com/docs/changelog/) and attached to each
[GitHub release](https://github.com/SesameAILabs/link/releases).

## v0.1.47 — 2026-11-30

**New**

- In the web app, a file link in a session's messages opens a preview of the lines it points to,
  from the session's folder, another worktree of its repository, or a Claude Code session's
  scratchpad folder. Turn this off with `sesame-link config file-excerpts off`.

**Improved**

- Sesame Link reads session files more carefully.

**Staff preview**

- Antigravity: sessions list the subagents the model starts and what each is running, and
  subagents no longer rename the session.
- Antigravity: a command the agent left running in the background shows as a background task, so
  the session no longer looks finished early.
- Antigravity: pull requests a session opens or pushes are listed, so pull request watch works.
- Antigravity: on CLI 1.5.13 and later, messages from another device no longer wait behind the
  CLI's feedback survey.

## v0.1.46 — 2026-11-23

**Fixed**

- Codex sessions start again; in `v0.1.45` they failed to launch and retried every 30 seconds.
- When Codex fails to start or is stopped forcibly, Sesame Link no longer prints a
  `… returned N` line over the tmux pane you have open.

## v0.1.45 — 2026-11-21

**Improved**

- A pull request a session opens with `gh pr create` is listed on the session even when the
  command's output didn't include its link.
- The Codex terminal Sesame Link opens keeps Codex's earlier output, so you can scroll back
  through the session.

**Fixed**

- Claude Code 2.1.328 and later: interrupting a long remote message before Claude answers now
  withdraws it, instead of leaving the session stuck until it was cleared at the terminal.
- A daemon that keeps hitting the same error no longer sends a flood of error reports.

**Staff preview**

- Antigravity: command approvals, including those from subagents, can be answered remotely on CLI
  1.5.10 and later.
- Antigravity: messages sent while a turn runs join that turn on CLI 1.5.10 and later, and
  messages keep arriving while background tasks or subagents run.
- Antigravity: sessions name themselves after their first turn on CLI 1.5.10 and later.
- Antigravity: `sesame-link status` warns when the CLI is signed in with a personal Google
  account, since Google may restrict consumer accounts driven by other applications.
- Antigravity: dictated messages that start or end with a space are confirmed delivered.

## v0.1.44 — 2026-11-17

**Improved**

- `sesame-link start` and `sesame-link restart` list each runtime they checked and why any can't
  be used.
- Pull request watch tells a session about failing checks, conflicts, and review feedback even
  while a dev server or subagent is still running in the background.
- `sesame-link status` is shorter: each agent's row names the problem in a few words with the
  command that fixes it, and `status --verbose` still has the full explanations.
- `config`, `auth`, `unpair`, `uninstall`, `diagnostics`, and `connect` lead with a clear outcome
  and aligned fields instead of paragraphs.

**Fixed**

- A runtime such as Pi, Cursor, or OpenCode that was too slow to answer while your computer was
  busy at login no longer stays unavailable until the next restart; it is checked again.
- Claude Code 2.1.326: remote clients get the workspace trust prompt again in projects that
  pre-approve many tools, instead of the session showing as blocked at the terminal.
- Hermes: one session Sesame Link can't read no longer makes every Hermes session look
  unreachable, and long mirrored sessions no longer repeat old turns when a new one ends.
- Hermes: a session recovers after Sesame Link stops while sending a message, and some follow-up
  messages are no longer wrongly refused.
- Hermes: a finished turn with no reply Sesame Link can read is logged with the reason instead of
  ending silently.

**Staff preview**

- Antigravity: sent messages are confirmed and tied to their replies, so the "Delivery unconfirmed"
  warning is gone, and the session shows the mode its terminal is in as soon as it changes.
- Antigravity: questions the model asks without saying whether several answers are allowed can be
  answered from Sesame Link, and each feature is offered only on CLI releases that support it.

## v0.1.43 — 2026-11-14

**New**

- Experimental: OpenCode 2.3.0 or later. Start OpenCode sessions from the web client or your Sesame
  agent, choosing the model, effort, and agent; follow replies, tool calls, and subagents; send
  messages, interrupt, and answer approvals and questions. Needs tmux 3.4 or newer, and may stop
  working after an OpenCode update.
- Experimental: Hermes Agent 0.23.1 or later. Start Hermes sessions from the web client or your
  Sesame agent, follow replies and tool calls, send messages, interrupt, and answer approvals, while
  `hermes --tui` shows the same session on your computer. May stop working after a Hermes update.
- Remote clients can start OpenCode and Hermes sessions by default, including on computers paired
  before. Turn that off per runtime with `sesame-link config opencode.remote-start off` or
  `sesame-link config hermes.remote-start off`.
- Remote sessions run under your own OpenCode permission rules and Hermes approval settings. With
  OpenCode's defaults, commands and edits run without asking; "Always allow" and Hermes's
  Run everything (YOLO) stay off for remote clients until you allow them on this computer.
- Experimental: `sesame-link config opencode.sessions on` and `sesame-link config hermes.sessions on`
  show the sessions you use in OpenCode or Hermes in Sesame Link, so you can follow, message, and
  answer them from anywhere. Ending one in Sesame Link only hides it until you use it again.
- `sesame-link config <runtime>.remote-start on|off` chooses which runtimes your phone and browser
  may start sessions on, and applies without a restart. A browser can turn one off but never on.
- Your first `sesame-link auth login` in a terminal asks which runtimes your phone and browser may
  start; `sesame-link setup` asks again on a signed-in computer.
- Sessions can watch their pull requests: Sesame Link asks the idle agent to fix failing checks,
  resolve conflicts, and address review feedback, and tells it when a pull request merges.
- Linked browsers can now change this computer's thinking, pull request lookup, and Claude mod
  input settings, and turn off remote updates and error reporting. Turning those back on still
  happens on the computer.
- The web client's computer card shows that computer's Sesame Link settings and the command that
  changes each one.
- `sesame-link doctor --service <URL> --web-app <URL>` points a computer at a self-hosted Sesame
  Link service over HTTPS, after you type `confirm`.

**Improved**

- `sesame-link status` lists OpenCode and Hermes with their versions, or what to do when one is
  too old or can't be used.
- `sesame-link status` warns when Hermes runs commands in a Docker sandbox that can't see your
  files, and says how to change it.
- The installer accepts a computer whose only coding agent is Hermes (tmux optional) or OpenCode
  (with tmux 3.4 or newer).
- Settings that belong to one runtime are now named `<runtime>.<setting>`, such as
  `claude-code.mod`, `orca.chats`, and `hermes.sessions`; the earlier names still work.
- Restarting or updating Sesame Link keeps Claude Code background agents and commands showing as
  working.
- On WSL, starting Sesame Link from a Windows folder now uses your Linux home folder as the default
  workspace.
- `sesame-link setup` no longer suggests `sesame-link start` while Sesame Link is running, and
  reports the runtime checklist before asking about `/open-sesame`.

**Fixed**

- A Claude Code background agent that pauses to wait on its own command no longer disappears from
  the session's status.
- A Cursor workspace-trust prompt answered on the computer is no longer reported as answered
  remotely.
- Ending or stopping a Hermes or OpenCode session no longer fails on a computer without tmux.

**Staff preview**

- Antigravity CLI 1.5.8 or later: `sesame-link agy` starts a session in the current folder, and the
  web client and Sesame app can start, follow, message, and interrupt Antigravity sessions.
- Antigravity: answer command, file-edit, and new-file prompts and the model's questions from
  Sesame Link, including for long file paths. Prompts in Auto mode, MCP tools, and files outside
  the workspace are answered at the terminal.
- Antigravity: a prompt Sesame Link can't read shows the session as waiting at the terminal, and a
  turn stuck on "Loading..." for a minute is reported so you can stop it.
- Antigravity: `sesame-link status` lists the CLI, and sent messages stop showing as queued once
  the CLI records them.
- Orca: long chats load again in remote clients instead of failing with "Orca sent a frame over
  its size bound", and a linked browser can turn Orca chats off.

## v0.1.42 — 2026-11-13

**New**

- A computer running Sesame Link in Windows Subsystem for Linux now shows as Windows (WSL), with a
  Windows mark, instead of as Linux.

**Improved**

- `sesame-link claude` says when Claude Code isn't installed or isn't on your `PATH`, as
  `sesame-link codex` does for Codex.
- `sesame-link config --help` says the `orca` setting covers both Claude Code and Codex.
- Status reports Codex CLI 0.160.0 as verified.

**Fixed**

- Codex installed with npm under nvm, common on Ubuntu and WSL, is no longer reported as
  "executable unavailable" while it runs in your terminal.
- When Sesame Link starts at login, a signed-out Claude Code installed with npm is now detected, so
  a remote start tells you how to sign in instead of failing inside the session.
- Pi and Cursor (Preview): on a Mac, a session started when no tmux server was running no longer
  makes macOS ask for folder access under Sesame Link's name.
- Pi and Cursor (Preview): sessions no longer pick up the environment of a Claude Code session or
  Orca terminal that Sesame Link was started from.

## v0.1.41 — 2026-11-10

**New**

- Set `default_model` and `default_effort` in `remote-access.json` to choose the Claude model and
  effort for sessions started from the web or a voice call; the web's new-session dialog
  preselects them.

**Improved**

- When Codex refuses a message from a voice call, the voice agent can now say why.
- The installer accepts tmux built from its main branch, which reports versions such as
  `tmux next-3.9`.

**Fixed**

- Remote messages to a Claude Code session no longer stay queued after Claude Code compacts a long
  conversation.
- With Claude Code 2.1.321 and newer, a `/compact` sent from the web or a voice call no longer
  leaves the session degraded and holds the messages sent after it.
- Remote messages to a Claude Code session no longer wait forever after its login expires and you
  run `/login`.
- Remote messages to a Claude Code session on a busy computer are sent instead of sitting unsent in
  Claude Code's input box.
- A Claude Code session that's working when Sesame Link restarts now shows as running right away,
  instead of degraded and holding messages until its turn ends.

## v0.1.40 — 2026-11-02

**New**

- Cursor (Preview): the installer now accepts a computer with only Cursor CLI (`agent`) installed,
  and checks for tmux 3.4 or newer, which Cursor sessions need.

**Fixed**

- The first remote message to a new Claude Code session is sent instead of staying queued.
- When a session's permission mode isn't allowed remotely, the message now names the mode and says
  the computer's owner can add it to `allowed_permission_modes` in `remote-access.json`.

## v0.1.39 — 2026-10-29

**Action needed:** if you turned on `sesame-link config orca on` with an earlier release, run it
again so Orca's Chat UI can start chats.

**New**

- `sesame-link sessions end <id-or-name>` ends a session and keeps its conversation: a Codex
  conversation is archived instead of deleted, and `sessions delete` now does the same.
- `sesame-link sessions --json` prints your sessions for scripts, including whether a terminal is
  attached and when each was last used.
- Each session now records when it was last used, kept across restarts, and `sesame-link sessions`
  piped to another command shows it as a **Last used** column.

**Improved**

- Chats in Orca's Chat UI now start while `sesame-link config orca on` is set. They run plain
  Claude Code or Codex; Orca terminals still start Sesame Link sessions.

**Fixed**

- A remote message to Claude Code that ends in a backslash is now sent instead of staying in
  Claude's input box.
- On a heavily loaded computer, a message sent from the web or a call no longer stops in Claude
  Code's prompt box with "Something in Claude's terminal is in the way".
- A session started without `--permission-mode` while your Claude Code settings default to Auto no
  longer shows Auto when Claude Code started it in Manual. To message it remotely before its first
  prompt at the terminal, start it with `--permission-mode`.
- Forking a Claude Code conversation that Sesame Link doesn't manage now starts the fork in that
  conversation's own permission mode.

**Staff preview**

- Cursor: a remote message waiting in a session is sent back for review as soon as a turn typed at
  the terminal starts, not after it ends.
- Cursor: answering a command prompt still works when Sesame Link restarts just after offering it.

## v0.1.38 — 2026-10-27

**Improved**

- Screenshots and other images a Claude Code session looks at, and images pasted into its
  terminal, now appear in its conversation on your phone or browser.
- **Report a problem** in the web app can now include a summary from each of your computers, so
  you rarely need to run `sesame-link diagnostics`; it holds no conversation text or file names.
- When Sesame Link can't start because its port is in use, `sesame-link start` and
  `sesame-link status` now say so, name the port, and show how to find what holds it.

**Fixed**

- Codex conversations no longer fail to load, or refuse your messages, after a turn leaves a
  background command or subagent running.
- A message sent from your phone or browser after a settings command such as `/model` or `/login`
  in a Claude Code session is no longer held for review.
- Stopping or restarting Sesame Link no longer leaves a `terminated by signal 15` screen in a Codex
  session's terminal until you press Escape.
- A Claude Code session that starts with a command such as `/login` no longer shows as working
  until you send its first prompt.
- A message you send from the browser no longer briefly appears twice while it's being sent, and
  matching messages from your other devices are no longer mistaken for yours.
- After Sesame Link restarts, a Claude Code session still shows which messages came from your
  phone or browser.
- A Claude Code session you start with `sesame-link claude` or `sesame-link sessions create`, or
  continue with `sesame-link claude --resume`, can take messages from your phone or browser right
  away when its starting mode allows them.

**Staff preview**

- Cursor sessions on Cursor CLI 2026.10.22 no longer fail every turn with "Server error"; on that
  version they show no thoughts.
- Cursor sessions that fail to start now say why when the terminal stayed blank, including when
  the tmux server has `CI` set, and name the command that fixes it.
- Cursor command approvals whose "Add … to allowlist?" option wraps in a narrow terminal can now
  be answered from your phone or browser.

## v0.1.37 — 2026-10-24

**Improved**

- When Sesame Link stops with an error, its error report names the step it stopped in, so
  repeated failures at start are easier to diagnose.
- When Sesame Link can't read your login shell's `PATH` at startup, its error report says why,
  such as a shell Link can't ask, like `nologin` or `tcsh`.

**Fixed**

- A Codex session no longer gets stuck after a turn fails with an error such as `Bad Request`: it
  returns to idle and sends your next message.
- A computer removed from your account while offline now stops trying to reconnect and reports
  that it was removed, instead of retrying every hour.
- `sesame-link start` and `sesame-link auth login` now refuse a `--state-directory` path that's
  too long, and say why, instead of restarting and failing silently.
- Stop is hidden in the web app whenever a Claude Code or Codex session can't be interrupted, such
  as while a message is still being sent.

**Staff preview**

- Cursor shell-command and MCP tool approvals can be answered with "always allow" from your phone
  or browser once you set `allow_cursor_persistent_rules` to true; it's off by default.
- Cursor's file deletion, web search, and MCP tool approvals are no longer missed after the agent
  edits a file, and MCP tool approvals can be answered remotely on Cursor 2026.10.22 or later.
- Cursor sessions no longer hold later messages behind one whose delivery couldn't be confirmed
  once a later message is delivered, and a message sent just as a background task finishes is no
  longer left unconfirmed.

## v0.1.36 — 2026-10-22

**New**

- `sesame-link config orca on` now also makes each Codex terminal Orca opens a Sesame Link
  session, and Orca keeps showing whether it's working, idle, or waiting.
- Pi asks whether to trust a new folder in the web app, the Sesame app, or `sesame-link pi`, and
  the session starts once you answer. Pi remembers your answer.

**Improved**

- You can answer Claude Code's "trust this folder?" prompt from your phone or browser even while a
  terminal is attached, as long as nobody is typing in it.
- With `sesame-link config claude-mod on`, interrupting from your phone or browser stops exactly
  the running turn on Claude Team and Enterprise accounts.
- Sesame Link's secure connections follow the latest certificate authority distrust decisions.

**Fixed**

- Claude Code sessions whose project folder under `~/.claude/projects` is a symbolic link no
  longer show "Stop hook error" after each reply, and can be compacted again.
- Claude Code 2.1.304 no longer shows a "hook was skipped" message in each session with
  `claude-mod` on.
- A Codex session's history stays readable after a turn is interrupted while one of its commands
  keeps running.
- Pi sessions start on Macs with account names longer than eight characters, instead of failing
  with "Link state directory is too long for a Pi socket".

**Staff preview**

- Cursor's Auto-review command prompts, web search approvals, and "Delete this file?" prompts can
  be answered from your phone or browser.
- A Cursor session waiting on something only the terminal can answer shows what the terminal
  shows, and a second message sent right after another is delivered in turn.
- Cursor sessions keep taking messages after Cursor summarizes the conversation.
- Cursor sessions on 2026.10.19 and earlier October builds no longer repeat their replies or end
  turns with "WritableIterable is closed"; they show no thoughts. Restart sessions started before
  the update.
- The menu-bar app lists Cursor with the other coding agents.

## v0.1.35 — 2026-10-20

**New**

- `sesame-link config orca on` makes each Claude Code terminal Orca starts a Sesame Link session,
  while Orca keeps showing whether it's working, idle, or waiting.
- `sesame-link claude "prompt"` sends the prompt once as the first message, and
  `sesame-link claude --resume <id>` reconnects to that conversation's session or continues it.
- A message stuck behind text left in Claude Code's input box can be released from your phone or
  browser; the cleared text is shown so you can copy it back.

**Improved**

- Up to 12 sessions run at once by default, up from 8, and stopped sessions no longer count
  toward the limit. A limit you set with `--max-sessions` is kept.
- A session waiting on a screen Sesame Link doesn't recognize, such as an MCP server approval,
  now shows that screen in your clients instead of sitting silently.
- `sesame-link start` says when this computer keeps Sesame Link offline while nobody is logged
  in, and on Linux offers to run `loginctl enable-linger`.
- Claude Code 2.1.303 is verified.

**Fixed**

- Sesame Link no longer stays offline after Sesame refuses its connection; it keeps retrying,
  and `sesame-link status` shows when.
- Two copies of Sesame Link signed in as the same computer no longer knock each other offline all
  day; `sesame-link status` says how to fix it.
- Messages sent from your phone or browser around a `/compact`, or while you type in the session's
  terminal, are now delivered or held for review correctly instead of getting stuck.
- Idle sessions with a terminal attached no longer make the web client say "Link couldn't confirm
  access to this session right now".
- Approving a plan from your phone or browser no longer fails while Claude is still writing it.

## v0.1.34 — 2026-10-18

**Improved**

- When a Codex session can't take a message right now, it says nothing was sent and what helps:
  waiting a minute, forking the session, or restarting Sesame Link.
- On macOS, Login Items in System Settings can list Sesame Link by name with its icon, instead
  of "Sesame AI, Inc.", when the menu-bar app is installed.

**Fixed**

- A Codex session no longer refuses every message until Sesame Link restarts after an earlier
  message's outcome was unclear; it recovers once the thread shows what happened.
- A fork of a compacted Claude Code conversation no longer holds every message after its first.
  Start a new fork to replace one that is already stuck.

## v0.1.33 — 2026-10-12

**New**

- You can fork a conversation into a new session, optionally on another model and in a new Git
  worktree, leaving the original untouched.
- Forks can start from an idle Claude Code or Pi session, a Codex session at any finished turn,
  an ended session, or a conversation you had outside Sesame Link.
- Forks need Claude Code 2.1.296, Pi 1.0.2, or Codex 0.154.0 or newer.

**Improved**

- `sesame-link restart` now also restarts Codex after you install a new Codex release, so
  features that need it, such as Codex forks, turn on.
- `sesame-link diagnostics` no longer overwrites an existing file; move it aside or pass another
  `--output`.

**Fixed**

- Messages no longer stay unconfirmed or hold later messages after you submit them yourself in a
  busy Claude Code session.
- Messages reach Claude Code more reliably while Claude has queued messages or has just compacted
  its context.
- A fork's first message no longer stays listed as queued after it appears.
- Workflow agents that were stopped, paused, or cut short are no longer listed as still working.
- `sesame-link uninstall` right after `stop` no longer occasionally fails with "Couldn't keep
  Sesame Link stopped".
- Session folders and slash commands are handled more safely.

**Staff preview**

- Cursor sessions say to run `agent login` when the Cursor CLI is logged out, in
  `sesame-link status`, the New session dialog, and at start.
- Cursor Plan mode shows the "Ready to build?" prompt as waiting on the terminal, and later
  messages are delivered after a plan you didn't build.
- Only the terminal can trust a Cursor workspace; remote clients can't answer that prompt.

## v0.1.32 — 2026-10-11

**Improved**

- When image storage fills up, new uploads replace the oldest images already sent instead of
  being refused; removed images stay in the message history, marked as removed.

**Fixed**

- `sesame-link update` no longer hangs on a build that doesn't answer `--version`; it gives up,
  reports why, and keeps the installed build.

## v0.1.31 — 2026-10-10

**Action needed:** Remote updates are now on by default, so browsers you link can update Sesame
Link without asking. Turn them off with `sesame-link config remote-update off`.

**New**

- `sesame-link auth login` fills in the sign-in code for you and starts Sesame Link as soon as
  you're signed in.
- Remote clients can show which sessions have unread results, even when no browser is connected.
- `sesame-link --help` and the menu-bar app link to the public issue tracker at
  https://github.com/SesameAILabs/link/issues.

**Improved**

- Sign-in and pairing codes are bold instead of reversed, so selecting one to copy it is visible.

**Fixed**

- Messages reach Claude Code sessions in more layouts, including don't-ask mode, custom status
  lines, and narrow panes.
- Messages no longer get stuck unsent after a browser terminal opens on a Claude Code session.
- A Codex error that Codex won't retry no longer leaves the session refusing new messages.
- On macOS, `sesame-link restart` and `start` no longer fail with "Bootstrap failed: 5" while the
  previous Sesame Link is still exiting.

**Removed**

- Sessions Sesame Link starts keep Claude Code's screen-reader mode off, and `--ax-screen-reader`
  is no longer accepted.

**Staff preview**

- Cursor sessions can start with Auto-review or Run Everything; Run Everything needs
  `"run_everything"` in `allowed_cursor_approval_modes` in `remote-access.json`.
- Messages reach Cursor sessions in Auto-review and Run Everything modes, and when the branch has
  a pull request open.
- Remote clients can answer Cursor's command prompts after the agent has edited files.
- Cursor sessions list their pull requests and can name themselves.

## v0.1.30 — 2026-10-08

**Fixed**

- Messages reach Claude Code sessions again when ultracode is on.
- Herdr tabs Sesame Link opens now close when their session ends.

**Staff preview**

- `sesame-link cursor` starts Cursor as a Sesame Link session that remote clients can start,
  message, and interrupt.
- `allowed_remote_runtimes` in `remote-access.json` limits which tools remote clients can start
  sessions with.

## v0.1.29 — 2026-10-08

**New**

- Sesame Link works with Herdr: `/open-sesame` continues in the same pane, sessions show their
  state in Herdr, and new sessions open as background Herdr tabs while Herdr is open.
- `sesame-link config claude-mod on` delivers remote messages through a Claude Code mod on Claude
  Code 2.1.293 or later. Off by default.
- Update notices link straight to the new version's changelog entry.

**Improved**

- `sesame-link start` keeps your `CLAUDE_CONFIG_DIR`, so sessions use that configuration and
  sign-in.
- Remote clients show the Claude Code, Codex, or Pi version each session actually runs.
- On macOS, restarting works better with Apple Terminal.

## v0.1.28 — 2026-10-07

**New**

- Send PNG and JPEG images to Claude Code, Codex, and image-capable Pi models.
- Install Sesame Link with only Pi installed; Pi sessions need tmux 3.4 or newer.
- `sesame-link status --json --watch` follows connection changes as they happen.

**Improved**

- Setup no longer offers Claude Code commands on computers without Claude Code.
- `--open-terminal` opens new session tabs without taking focus from what you're using.

**Fixed**

- Remote messages no longer stay queued after a Claude Code subagent finishes.

## v0.1.27 — 2026-10-06

**Action needed:** Run `sesame-link auth login` once after upgrading. Approving pairings and
links, or removing a machine, may now ask you to sign in again first.

**New**

- Sesame Link remembers whether it was running across restarts and starts at login through your
  service manager.
- Browser terminal access can open a shell in the session's folder; it closes with its browser
  panel.

**Improved**

- The web app moved to https://link.sesame.com.
- Error messages are in plain language and name the command to run next.
- `sesame-link sessions` describes each state in words, such as "waiting" or "needs attention".
- Sesame Link finds Claude Code, Codex, Pi, tmux, and your other tools even when your login shell
  is slow.
- The saved login renews itself; if a command says it was used elsewhere, sign in again.
- Removing a Codex session closes its terminal, and `sesame-link uninstall` also stops Codex's
  server.
- Browser terminals send every key to the session and no longer show tmux's status line.
- Remote clients get a fairer share of resources, and long sessions or huge output no longer slow
  Sesame Link down.

**Fixed**

- Sessions keep accepting messages after one joins a running Claude turn, and quick messages keep
  their order.
- A session refuses to start in a folder it can't read, such as Documents over SSH, and says how
  to grant access.
- Attaching works from terminals this computer doesn't know, such as Ghostty or kitty over SSH.
- `machine approve`, `machine deny`, `machine revoke`, and `connect approve` work again.
- Terminals no longer show `select-pane ... returned 127` after a remote message.
- `sessions attach` attaches only to the session it names.
- On Ubuntu, new sessions open in the desktop terminal, including over SSH.
- Pull requests opened with a heredoc description now show up on their session.
- Installs and updates work with BusyBox unzip.

**Removed**

- `sesame-link connect web` no longer opens the web app; `auth login` already signs your browser
  in.

## v0.1.26 — 2026-10-04

**New**

- `sesame-link update` verifies the release's signature itself before installing. The first
  update checked this way is the one after this release.
- Browsers you link can update Sesame Link; you'll be asked once whether to allow it.
- `sesame-link config` lists and changes this computer's settings.
  `sesame-link error-reporting` is now `sesame-link config error-reporting`.
- Remote clients can run `/compact`, `/clear`, `/context`, and `/reload-skills` in Claude Code
  sessions; change the list with `allowed_remote_slash_commands` in `remote-access.json`.
- Sessions list the GitHub pull requests they open or push to; turn lookups off with
  `sesame-link config pull-requests off`.
- Session histories include the model's thinking where available; turn it off with
  `sesame-link config thinking off`.

**Improved**

- Sessions find the same `node`, `python`, and other tools as your terminal.
- Pi sessions run stock Pi, with model and thinking choices, `/compact`, and streamed replies.
- The installer accepts `SESAME_LINK_ENVIRONMENT=staging`.
- Sesame Link uses less of your computer's resources.
- The web app starts new sessions on your last computer and runtime and works better on phones.

**Fixed**

- Queued messages no longer get stuck after a local Claude Code command such as `/mcp`.

**Removed**

- The experimental Ghostty backend for Claude sessions; Ghostty tabs still work.
- `sesame-link account bootstrap`, `account import`, `account rotate`, and
  `--account-credential-file`.

**Staff preview**

- Open a session's terminal in the web app after `sesame-link config terminal-access on`.

## v0.1.25 — 2026-10-02

**New**

- Clients approved with `sesame-link connect` reach only the machine that started the link; use
  `--all-machines` or `--machine` for more, and `--expires-in-hours` to limit access. Clients
  approved earlier keep the reach they were given.
- `sesame-link sessions` is an interactive list you can browse, filter, and attach from.
- `restart` and `update` offer to restart Codex when it runs an older build.

**Improved**

- Waits show a spinner and elapsed time, and `update` shows a download progress bar.
- Sessions nobody is watching no longer upload their activity.

**Fixed**

- Claude sessions no longer stay `running` with messages stuck in the queue.
- Subagents that end on an API error no longer stay listed as working.
- With `--open-terminal`, sessions started while the screen is locked get their tab after unlock.

## v0.1.24 — 2026-10-01

**New**

- New installations connect to production by default; existing installations keep their
  environment.
- `sesame-link` with no command shows a welcome screen with this computer's state and next steps.

**Improved**

- `status` opens with one line saying whether you're connected; `--verbose` and `--json` give the
  rest.
- Errors lead with what failed and the command to run.
- Codex installed with npm is supported.

**Fixed**

- Messages to Claude Code sessions with background tasks no longer stop for review.
- Stopped subagents and ending sessions no longer show as working.
- Codex sessions stay usable through brief terminal check failures.

## v0.1.23 — 2026-09-30

**New**

- Answer Codex permission requests and questions, MCP forms, and Codex app approvals from a remote
  client. Some request types still need the terminal.

**Improved**

- Agents no longer repeat their final answer in a tool call; restart running sessions to pick this
  up.

## v0.1.22 — 2026-09-30

**New**

- macOS binaries are signed with Sesame's Developer ID and notarized by Apple. The Linux binary is still unsigned.
- `sesame-link codex` starts Codex as a Sesame Link session.
- `sesame-link logs` prints the daemon log; `--follow` keeps printing it.

**Improved**

- `--help` groups commands, and `auth login` offers to start Sesame Link once you're signed in.
- Codex sessions report each tool by the name Codex gives it.

**Fixed**

- Codex sessions start again with Codex 0.157 and later.

## v0.1.21 — 2026-09-29

**New**

- Sign in once with `sesame-link auth login`; `auth status` and `auth logout` manage it.
- `sesame-link uninstall` stops Sesame Link, unpairs the machine, and removes the binary, keeping
  your history.

**Improved**

- Sesame Link finds `claude` and `codex` fresh on each start, so reinstalling either takes effect
  at the next restart.
- Ending a session keeps its history.
- With `--open-terminal` set to Ghostty or iTerm, new tabs open in your Sesame Link window.

**Fixed**

- Very large Codex tool results no longer break the session.
- Codex sessions keep accepting messages on a busy computer.

## v0.1.20 — 2026-09-27

**Action needed:** Run `sesame-link restart` after installing, and restart running Claude sessions
when you can. `--daemon-address` is removed.

**New**

- Sesame Link notices when Claude Code is logged out and tells you to run `claude /login`.
- Messages sent during a Codex turn go into that turn, as they do for Claude.
- `--open-terminal` also opens a terminal for new Codex sessions on macOS.

**Improved**

- Remote clients are held more closely to the limits you set. Remote messages can't start with `/`
  or `@`-mention files outside the session's folder.
- Saving a Claude "always allow" rule remotely is off unless you allow it in `remote-access.json`.
- Running subagents show in a session's activity, with what each is doing.
- Failed or interrupted turns are reported as such instead of as completed.
- Sessions that end on the computer end in remote clients right away.
- Claude Code 2.1.283 is verified.

**Fixed**

- Messages are no longer set aside for review after background tasks report back or after
  `/fork`.
- Messages reach sessions in narrow terminals.
- Sessions started from inside Claude Code keep their transcript.
- Sesame Link connects over IPv4 when IPv6 isn't working.
- Terminals opened with `--open-terminal` close when their session ends.

## v0.1.19 — 2026-09-25

**New**

- Sesame Link sends crash and error reports, never session content or file paths. Turn them off
  with `sesame-link error-reporting off`, then restart Sesame Link.
- New sessions offer folders you've worked in before.

**Improved**

- A message stuck behind something in Claude's terminal is reported, with a preview and the
  command to attach.
- Claude knows when a message comes from your remote client, and answers voice calls in a form
  that reads well aloud.
- With `--open-terminal`, Ghostty opens new sessions as tabs, and iTerm is supported.
- Sesame Link reconnects within a second after the service restarts.
- Commands check that your credentials are private and say how to fix them.

**Fixed**

- Claude's auto-mode and feedback prompts no longer hold up remote messages in Sesame Link
  sessions.
- Interrupting Claude before it replies marks the message interrupted instead of sent.
- Deleting a session that's still starting no longer leaves it running.

## v0.1.18 — 2026-09-24

**Action needed:** If Sesame Link won't start because of a retired Gateway profile, move the
configuration aside, run `sesame-link setup`, then `sesame-link start`.

**New**

- `/open-sesame` moves a Claude Code conversation into a Sesame Link session.
- `sesame-link diagnostics` writes a shareable archive with credentials removed.
- Messages sent while Claude is working join its queue right away (Claude Code 2.1.247 or later).

**Improved**

- Attached terminals are titled with the session name.

**Fixed**

- Running Claude sessions stay running after a Sesame Link restart.
- A crash or full disk no longer leaves Sesame Link unable to start.
- Sessions with non-ASCII paths recover correctly after a restart.

## v0.1.17 — 2026-09-23

**New**

- `sesame-link claude` starts Claude Code as a Sesame Link session with your arguments.
- On macOS, new sessions open in their own terminal window; choose the app with
  `--open-terminal`.
- Sessions you start on your computer appear in the web app and the Sesame app.
- Codex sessions can name themselves.

**Improved**

- Remote messages reach Claude more reliably, and a stuck tmux can no longer hold them forever.
- `sessions` shows a table, and `status` uses wide terminals better.
- Suggested commands keep your `--state-directory`.

**Fixed**

- Stop and delete never act on a similarly named session.

## v0.1.16 — 2026-09-22

**New**

- `sesame-link sessions attach` works for Codex sessions.

**Improved**

- Queued messages wait their turn and send in order instead of going to review.
- `sesame-link unpair` removes the machine from your account's lists.
- Installer output is easier to read.

**Fixed**

- `sesame-link machine revoke` works again.
- Codex terminals no longer reconnect every second.

**Removed**

- Sesame Link no longer opens terminals for remote clients; the web app's Terminal button copies
  the attach command instead.

## v0.1.15 — 2026-09-21

**Improved**

- Remote clients can show the text of messages other clients queued.

## v0.1.14 — 2026-09-20

**Action needed:** Codex sessions need Codex CLI 0.154.0 or newer.

**New**

- Stop and remove sessions, and archive or delete Codex history.
- Run up to eight sessions at once; new sessions are refused when memory is low.

**Improved**

- Codex sessions reconnect after interruptions without replaying work.
- Claude sessions keep their history when entering or leaving a worktree.

**Fixed**

- Queued messages no longer get stuck after a background notification.

## v0.1.13 — 2026-09-18

**New**

- `sesame-link doctor --environment production` selects the production service.

**Improved**

- Message delivery tracking survives restarts and gives fewer false warnings.
- Claude Code answers are shorter and voice-friendly, and session names are two to four words.

## v0.1.12 — 2026-09-17

**Fixed**

- Messages reach sessions whose Claude prompt shows an IDE file or selection.
- A trailing space no longer causes a false "delivery unconfirmed" warning.
- Model, effort, and permission changes survive a Claude Code update.

## v0.1.11 — 2026-09-17

**New**

- `sesame-link update` installs the latest release and offers to restart Sesame Link.

## v0.1.10 — 2026-09-16

**Action needed:** Run `sesame-link stop` then `sesame-link start` once after upgrading, so
`restart` can work.

**New**

- `sesame-link restart` restarts Sesame Link with the options it was started with.
- `sesame-link status` says when a newer release is out or the running build doesn't match.

**Improved**

- Command output is easier to scan and respects `NO_COLOR`.

**Fixed**

- Removed or failed sessions no longer leave folders behind.

## v0.1.9 — 2026-09-16

**Action needed:** `sesame-link sessions <session>` is now `sesame-link sessions attach
<session>`; update any scripts or aliases.

**New**

- `sesame-link sessions` has `attach`, `create`, and `delete`.

**Fixed**

- Queued messages reach Claude when its prompt shows an IDE file or selection.

## v0.1.8 — 2026-09-15

**Action needed:** Upgrade the approving machine before pairing a new one. Stop Sesame Link before
unpairing, and after pairing again run `sesame-link machine associate-session <id>` to restore
remote access to existing sessions.

**New**

- `sesame-link sessions` lists local sessions and attaches to them.

**Improved**

- Message delivery survives restarts and never resends uncertain text automatically.
- Claude sessions stay connected across `/clear` and `/resume`.
- Plan approvals check you're approving the plan you saw.
- Machine approval shows the requesting machine and how old the request is.
- The web app recovers live updates without losing drafts.

**Removed**

- Remote messages starting with `!` are refused.

## v0.1.7 — 2026-09-02

**New**

- Codex sessions: create, message, interrupt, and approve them remotely, and open them in the
  Codex terminal.
- The Sesame voice remote works with both Claude Code and Codex.

**Improved**

- New sessions show every setting explicitly and remember your last choices.
- The web app shows Codex settings and handles Codex approvals.
- The web app works better on phones.
- Shell commands show as terminal input and output.

**Fixed**

- No more duplicate "Delivery uncertain" messages, or false ones for messages ending in a newline.

## v0.1.6 — 2026-08-30

**Action needed:** Finish or end running sessions before upgrading; sessions already running are
left unmanaged.

**New**

- Create and message Codex sessions from a remote client (preview).
- Releases publish their own notes.

**Improved**

- Claude's workspace-trust dialog is recognized more reliably.
- New sessions no longer warn while waiting for their first message.

**Fixed**

- Interrupt recovery no longer closes a turn that's still running.
