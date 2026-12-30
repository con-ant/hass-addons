# Changelog

All notable changes to this project will be documented in this file.

## [1.2.65-con.43] - 2026-12-30

### Security
- Base image & supply-chain hardening (M-14):
  - Bump `claudecode/build.yaml` from EOL Alpine `3.21` to `3.13-alpine3.23`.
  - Pin `mbpoll` source build to `v1.5.6` and verify commit SHA
    (`4e0b78ea69645e97612f0115bf2e307116628305`).
  - Verify SHA-256 checksums for downloaded `ttyd` `1.7.7` and `ha` CLI `5.2.0`
    binaries (`amd64` and `aarch64`).
- CI hardening (L-12): add `permissions: contents: read` to `lint.yml`, switch
  from `frenck/action-addon-linter` to `frenck/action-app-linter`, and pin
  GitHub Actions in `lint.yml` and `tests.yml` to full commit SHAs.

## [1.2.65-con.42] - 2026-12-30

### Security
- Claude Jobs policy (`job-policy.json`): expand the image-shipped deny baseline to
  cover nested `secrets.ya?ml`/`secret.ya?ml`, copied/temp `claudecode_jobs.yaml*`,
  `claude-login-url.txt`, `.claude/**`, `zigbee2mqtt/**`, `coordinator_backup.json`,
  `zigbee.db*`, SSH/TLS/keystore/env/service-account files, `/tmp/claudecode-task/**`,
  `/data/claudecode/**`, `/data/npm-cache/**`, `/etc/shadow`, and `ps`/`env`/`printenv`
  while preserving the tool-results ancestor-directory invariant (H-5).
- Claude Jobs output: neutralize Markdown images (`![` → `&#33;[`), raw HTML tags
  (including `<ha-qr-code>` and `<ha-mermaid-diagram>`, leaving bare `<br>` intact),
  and fenced `mermaid` code blocks everywhere in `headline` and `detail` before
  publishing HA entities, persistent notifications, `GET /jobs`, or
  `GET /jobs/<tok>/detail` (H-6).
- HTTP redirects: install a shared `NoRedirect` handler in `jobcommon.py`, `usage.py`,
  `claude-job`, and `claude-job-notify` so `Authorization` and custom webhook headers
  are never forwarded across 3xx redirects (M-1).
- `_notify.yaml` & webhook errors: reject oversized `_notify.yaml`, strip PyYAML source
  snippets from parse errors, reject control characters/CRLF in webhook URLs and header
  names/values, return only exception class names from `webhook_once()` and
  `internal_error_output()`, and log exception class plus stack frames (without
  exception message text) on internal errors in `claude-job-notify` and
  `claude-job-endpoint` (M-2, L-4).
- `ha_broker.py`: recursively scrub nested attribute dicts/lists, redact `input_text.*`
  and `text.*` entities with `mode: password` (including across `/history/period`
  sublists), drop camera stream and auth keys (`rtsp_url`, `video_url`, `stream_url`,
  `rtsp_stream`, `cookie`, `authorization`, `private_key`, `webhook_id`), scrub
  embedded URL userinfo/`?token=` values, refuse duplicate JSON keys in
  `template_precheck()`, avoid logging raw absolute-form targets, and reject duplicate
  `Content-Length` headers (M-3, L-4).
- Proxy hygiene: strip `user:pass@` userinfo from `HTTP(S)_PROXY` in `elide_argv()` and
  `dry-run`, and set `NO_PROXY=127.0.0.1,localhost` in `hass-mcp`'s env so loopback
  broker traffic never routes through an inherited proxy (M-4).
- Prompt framing: escape `<` and `>` as `\u003c`/`\u003e` inside `<job-input>` JSON so
  trigger inputs cannot break out of the data fence (M-5).
- `render_package.py`: fail closed (exit 2) when Supervisor does not return
  `data.hostname` instead of falling back to `socket.gethostname()` under `host_uts`,
  and keep resolved `.git/info/exclude` paths confined to a genuine gitdir (M-6, L-8).
- `claudecode_jobs.yaml.tmpl` & `claude-job-endpoint`: apply `{{ job | urlencode | replace('/', '%2F') }}`
  in `rest_command` URLs, reject unexpected query strings on `POST` routes, enforce
  64-hex tokens in `read_token()`, add `X-Content-Type-Options: nosniff`,
  sanitize/truncate logged paths, suppress raw `log_error()`, and reject duplicate
  `Content-Length` headers (M-7, L-4).
- Defense-in-depth: validate `state["slug"]`, `entity_id`, and `_cost.json` `month`
  before constructing paths (M-11); use `O_EXCL | O_NOFOLLOW` + random suffix in
  `atomic_write_text()` and `O_NOFOLLOW` + JSON validation in
  `reconcile_job_credentials()` (L-2); switch trailing-newline regexes to `.fullmatch()`,
  reject `//` in `dashboard_path`, validate `TZ`, `rc_sessions` session IDs, and
  `mobile_app_*` service names, guard Companion App command headlines, and scrub secrets
  from `raw_tail`/`result_tail` (L-8).

### Changed
- `job-policy.json`: existing jobs that read `/homeassistant/zigbee2mqtt/` (including
  Zigbee2MQTT logs), nested `secrets.yaml`, or `*.key`/`*.pem`/`*.env` files under
  `/homeassistant` will now be denied those reads by the image deny baseline.
- `read_token()`: hand-edited non-64-hex endpoint tokens are now rejected immediately
  with `503 no_token` (matching `render_package.py` and boot-time
  `claude-job token ensure`, which already replaced non-64-hex tokens on boot).

## [1.2.65-con.41] - 2026-12-30

### Security
- Startup (`claudecode-start`): disable bash xtrace inside `publish_endpoint_error()`
  and the job-endpoint respawn loop so `SUPERVISOR_TOKEN` is never logged when
  `debug_logging: true`, and pass `Authorization: Bearer` headers via stdin
  (`curl -H @-`) in `claudecode-start`, `stdin-runner.sh`, and
  `playwright-mcp-launch` instead of command-line argv (H-3).
- `stdin-runner.sh`: create `LOG_DIR`/`RUN_DIR` (`0700`) and runner files/logs
  (`0600`) under `umask 077` while restoring the caller's umask before launching
  `claude`, pass `RUN_DIR` and timeout as positional parameters to
  `setsid bash -c`, feed prompts on stdin (out of argv and immune to `-` option
  injection), restrict `prompt_file` to approved roots (`/share`, `/config`,
  `/homeassistant`) and reject sensitive paths, require JSON object payloads,
  bound `run_id` length to 120 chars, validate `PGID` and `MAX_MINUTES`, and
  redact `SUPERVISOR_TOKEN`/`HA_TOKEN` from a wider tail window before slicing
  `output_tail` (M-9).
- `claude-login-url`: require a `/` host boundary after the allowed Anthropic host
  so lookalike domains or `@` userinfo cannot match, and write the file atomically
  under `umask 077` without following symlinks (M-10).
- Git kit (`gitignore`, `pre-commit`, `git_backup.sh`): unanchor
  `claudecode_jobs.yaml` (catching copies in `packages/`), add
  `/claude-login-url.txt`, `secrets.yml`, `secret.yaml`, `.storage/backup`,
  `.storage/homekit*`, `.env*`, `.ssh/`, `id_ecdsa*`/`id_dsa*` (excluding `.pub`
  in `pre-commit`), `*.session`, `*service[_-]account*.json`, corrupt/config/
  task-log `.claudecode` paths, and PGP private key blocks; block
  `zigbee2mqtt/configuration.yaml` in `pre-commit` unless explicitly negated in
  `.gitignore` (`!/zigbee2mqtt/configuration.yaml`); add a staged-path guard
  (unstages matching additions/edits while still committing/pushing clean
  changes) and URL-userinfo redaction to `git_backup.sh` (M-8).
- `ha-ws`: restrict `HA_WS_HOST` to `supervisor` or loopback, cap handshake headers
  at 64 KiB, verify `Sec-WebSocket-Accept`, use `min(65536, ...)` reads, and bound
  incoming WebSocket messages to 64 MiB (L-5).
- `playwright-mcp-launch`: anchor the add-on slug regex to `(^|_)playwright-browser$`,
  validate the resolved hostname, and strip `SUPERVISOR_TOKEN`/`HA_TOKEN` before
  exec'ing `playwright-mcp` (L-6).
- Update watcher & session scripts: strip tokens when running `--version` probes,
  anchor Claude binary prefix and exact `claude-auto-launch` argv, validate
  `TMUX_PANE`, timestamp files (without leading-zero octal issues), and process
  groups `> 1` (L-7).
- Hardening: add `noreferrer` to `sessions-badge.html` links (L-1), chmod
  `PERSIST_DIR/{config,gh}` (`0700`) and `.claude.json` (`0600`) (L-2), parse
  `extra_npm_packages` safely into an array with `--` and stripped tokens, pass
  `-P` to `python3 -c`/`python3 -` (L-3), drop unused `auth_api: true` from
  `config.yaml` and also scrub legacy `HA_TOKEN` in `scrub_legacy_token()` (L-9),
  and expand the `trusted_networks` reverse-proxy warning in `README.md` (M-15).

### Changed
- `PATH`: `/homeassistant/.claudecode/npm-global/bin` is now appended rather than
  prepended so `extra_npm_packages` cannot shadow bundled system binaries (L-3).
- `stdin-runner.sh`: `prompt_file` now accepts only existing regular files
  resolving under `/share`, `/config`, or `/homeassistant` (excluding `.storage/`,
  `.claudecode/`, `.ssh/`, `.cloud/`, and secret/key/env files); paths outside
  those roots (such as `/media` or `/data`) as well as missing files now return
  `error: "prompt_file not allowed"`, and `run_id` is capped at 120 characters.
- Git kit: `pre-commit` now refuses `.env*`, `*.session`, `id_*` (excluding
  `.pub`), and `zigbee2mqtt/configuration.yaml` unless explicitly negated in
  `.gitignore`; existing installs using `/homeassistant/shell/git_backup.sh` must
  re-copy the updated template to pick up the staged-path guard and URL redaction.

### Fixed
- `claudecode-start`: remove the dead post-`SIGKILL` `pkill -TERM -P "$proxy_pid"`
  line in `stop_ttyd()`.

## [1.2.65-con.40] - 2026-12-28

### Security
- Web terminal (`ttyd`): bind `ttyd` to loopback only (`127.0.0.1:7680`) and front
  ingress port `7681` with `socat` restricted to the Home Assistant Supervisor
  ingress proxy (`172.30.32.2/32`), blocking sibling add-ons on the shared
  `hassio` Docker bridge from connecting directly to the writable root terminal
  (including during `on_abort` emergency fallback). Stop both processes cleanly
  on shutdown or if either exits, and update `HEALTHCHECK` to verify both `ttyd`
  and the ingress proxy.

## [1.2.65-con.39] - 2026-11-23

Claude Code was being installed every 30 minutes at the release already
installed (2.1.323, the stable channel's), and each time the idle sessions, the
Remote Control server's among them, were restarted. Claude Code's updater
compares the channel's release with the one its own process runs, not with the
one installed (read in the 2.1.330 CLI), so a single session that is behind
runs `npm install -g` for the channel's release every 30 minutes until it
restarts. npm replaces the binary even when nothing changes, and the update
watcher took every new file for an update.

### Fixed
- Update watcher: a session is restarted when it runs another release than the
  installed one, not another file. The watcher keeps the release each binary
  answered `--version` with, and asks a binary it never checked through
  `/proc/<pid>/exe` (again after ten minutes if it got no answer). The same
  release installed again restarts nothing, neither terminal sessions nor the
  Remote Control server. An answer with no version in it falls back to
  comparing files
- Update watcher: a turn in flight no longer stays "in flight" because the pane
  prints now and then. The session that is behind prints "Auto-updating" at
  each of those installs, which is under the hour after which an interrupted
  turn counts as over, so such a session was never moved on and went on
  reinstalling. A turn now counts as alive for an hour after a prompt, a key
  typed in the pane, or output in five polls running (a working Claude's
  spinner); `CLAUDE_UPDATE_LIVE_POLLS` sets the five
- Launcher: with `auto_launch_claude: new` and Remote Control off, an idle
  session the watcher moved onto an update was ended instead of relaunched
  (that setup runs one unsupervised `claude`, which ignored the watcher's
  mark). It now relaunches on the same conversation
- Session hook: the turn stamps are written atomically, so the watcher cannot
  read one while it is empty; the watcher reads an empty stamp as 0

### Added
- Update watcher: when the installed release is installed again, the log names
  the Claude processes on another release (pid, release, start time, and
  whether it is a terminal session or Remote Control, which the add-on
  restarts, a headless run, or one started by hand, which nothing restarts),
  once per set of processes. On the box this was found on it was a
  `claude --remote-control` typed into the terminal's shell twelve days
  earlier, still on 2.1.311
- Launcher: the shell it hands over to when Claude exits says that a `claude`
  started from it is not moved onto updates, and that `exec claude-auto-launch`
  brings the supervised session back
- Tests: `test_update_watcher.py` runs the watcher against a stand-in claude,
  tmux and clock: same release installed again, another release, a binary the
  watcher never checked, a pre-release, an answer without a version, the
  Remote Control server, the processes named in the log, and the
  turn-in-flight rules

### Changed
- CI: the tests workflow runs on `ubuntu-24.04` instead of `ubuntu-latest`. The
  label moved to 26.04, whose `timeout` (Rust coreutils) exits 124 when it is
  sent SIGTERM, where GNU `timeout`, the one in the add-on image, dies of the
  signal. Two `test_runner` abort tests failed there, on unchanged code

## [1.2.65-con.38] - 2026-11-11

Claude Jobs on Fable fall back to Opus when the Fable usage limit is reached.
The 2026-11-11 health check stopped sixteen turns in with "You've reached your
Fable limit" (HTTP 429, `model_requires_usage_credits`) and reported an error,
although Opus was still available. The CLI's `--fallback-model` covers overload
only, so the runner does it.

### Added
- Runner: a run whose envelope reports a model-specific usage limit is re-run
  once, from the start, on the model `MODEL_LIMIT_FALLBACK` names (`fable →
  opus`), with a fresh timeout window. The result and the run log carry
  `model_fallback`, the job log a `model_fallback` event, `detail` ends with a
  line saying so, and `cost_usd` includes the limited attempt. A limit on the
  fallback model is reported as before, never chained; account-wide limits are
  not retried (Design Appendix A.8b). The re-run gets the job's full
  `max_cost_usd` again, so a run that falls back can spend up to twice the cap
- Tick: a run lost during the fallback attempt keeps `model_fallback` in its
  `lost` result
- Tests: a `model_limit` scenario for the fake CLI, four runner tests (fallback,
  second limit, no fallback for a non-Fable job, a full Fable model ID) and a
  judge test for the detection

## [1.2.65-con.37] - 2026-11-03

From the review of the `ha-ws` + `host_uts` port being offered upstream (PR 2 of
upstream issue #59); the fork takes the fixes first.

### Fixed
- `ha-ws`: `--timeout 0`, a negative value or `inf` is refused in one line
  (`inf` used to crash with a traceback and exit 1, 0 timed out before the
  first read); the socket timeout is reset to the full deadline before each
  command is sent, so a large payload sent right after a slow reply no longer
  fails with a stray `TimeoutError`; a close frame from Home Assistant is
  reported with its code and reason (e.g. `code 1009: Message size exceeds
  limit`) instead of a bare "connection closed"
- `ha-ws --help` says that subscriptions and `render_template` print only
  their acknowledgement, not the events that follow

### Changed
- `ha-ws` reads `HA_WS_HOST` and `HA_WS_PORT` (defaults `supervisor`, 80), so the
  test runs the shipped file instead of a text-edited copy of its source. The
  test's fake server now accepts any number of connections, closes each on the
  server thread, and covers the three new error paths
- `config.yaml`: the `host_uts` comment no longer claims the host's name cannot
  be changed from the add-on; the profile stops `sethostname()` from this
  container, while the Docker socket reaches the host regardless

## [1.2.65-con.36] - 2026-11-03

Tests for the scripts the add-on shares with upstream, written so the same
modules can go upstream first (Robson asked for the test-suite before any
feature, upstream issue #59). The Claude Jobs suite tests code upstream does not
have; these test code both trees have.

### Added
- `tests/test_login_url.py`: `claude-login-url` against a real tmux on a private
  socket: a URL wrapped over several rows comes out whole, the file is mode 600,
  the newest URL wins, and the two error paths. One case runs the helper from a
  second window as the README says to; it fails on upstream's version of the
  script and passes on the fixed one from con.35
- `tests/test_stdin_runner.py`: `stdin-runner.sh` through a pipe, with a fake
  `claude` and a local server standing in for the Supervisor: the ready event
  and its token, a task's two events and transcript, option defaults and task
  overrides, `prompt_file`, a missing prompt, a failing run, busy rejection,
  abort, non-JSON lines, and exit when stdin closes
- `tests/test_install_claude.py`: `install-claude.sh` with a fake `npm` and a
  fake `claude` that hangs above a given release, the way a Bun-compiled release
  does without AVX: manifest, tag and exact-version resolution, the fallback
  search (never ahead of the channel, 2.x stable releases only), no working
  release, an unknown tag. The script's version file takes a
  `CLAUDE_CODE_VERSION_FILE` override for this; default unchanged
- `tests/test_shell_syntax.py`: `bash -n` (or `sh -n`) on every shell script in
  the add-on and on `.bashrc`
- `tests/test_dockerfile_cmd.py`: the Dockerfile's CMD names a shipped script
  that parses, or (upstream's shape) is a `bash -c` string rebuilt the way
  Docker folds continuation lines and parsed with `bash -n -c`
- `tests.yml` installs tmux for the login-url tests

### Fixed
- `install-claude.sh`: when the registry lists no stable 2.x release, the
  candidate filter's empty `grep` ended the script under `set -e` before its
  "no candidate versions found" message; the guard is live now, with a test.
  The candidate list honours `TMPDIR`, so test runs no longer share
  `/tmp/claude-versions` (the image build is unchanged: `TMPDIR` is unset there)

## [1.2.65-con.35] - 2026-11-03

Takes the two files upstream `main` (v1.2.76) has and this fork lacked, so the
fork's tree is a superset of upstream again and the startup script can be
offered upstream as one piece (upstream issue #59).

### Added
- Headless runs from automations (robsonfelix/robsonfelix-hass-addons#47 by David
  Anthoff, v1.2.75):
  `hassio.addon_stdin` sends a JSON task to `stdin-runner.sh`, which runs
  `claude -p` with the stored login, one run at a time, kills it after
  `task_max_runtime_minutes`, writes the transcript to the add-on config
  directory and fires `claudecode_run_started`, `claudecode_run_finished`,
  `claudecode_run_rejected` and `claudecode_runner_ready` events; `{"abort":
  true}` kills the active run. **Off by default in this fork**, behind the new
  `enable_stdin_runner` option: such a run executes as root with whatever tools
  it is allowed, and Claude Jobs are the guarded path. Options
  `default_task_model`, `default_task_allowed_tools` and
  `task_max_runtime_minutes` as upstream, all translated in four languages;
  `stdin: true` keeps the container's stdin open. The runner starts after the
  Remote Control server and is stopped first on the way down. Three fixes over
  upstream's script, from this PR's review: the run gets `--permission-mode
  dontAsk`, so the allow-list is the only gate as the docs claim and the
  terminal's `default_permission_mode` (auto here) cannot leak into an
  unattended run; `run_id` is reduced to one path component before it names
  the transcript (an id with `/` or `..` could write outside the log
  directory); `timeout -k 30` kills a run that ignores TERM instead of leaving
  the runner busy forever. Its paths and the Supervisor address take
  `STDIN_RUNNER_*` overrides so it can be tested without a Supervisor;
  defaults unchanged
- `claude-login-url` (robsonfelix/robsonfelix-hass-addons#38 by raketemensch,
  v1.2.73): writes the OAuth
  login URL from the tmux scrollback to `/homeassistant/claude-login-url.txt`
  (mode 600) as the plain-text fallback to the clickable link. Ported with the
  fix for the bug found in this fork's #15 review: it now scans every pane of
  the session instead of the current window's active pane, so running it from
  a second window (the documented flow) finds the URL
- Lint workflow from upstream (`.github/workflows/lint.yml`): frenck's add-on
  linter and hadolint on every add-on, plus upstream's
  `check-addon-options.py`, which checks that every option is in the schema,
  translated in every language and that the version has a changelog entry

### Changed
- `tests.yml` checks out with `actions/checkout@v7`, as upstream does
- auto-monocle: upstream's 0.1.12 (es and pt-BR translations for `stream_quality`, config tidy), which the new options check requires; the image labels and the README support link keep pointing at this repository
- `init: true` dropped from `config.yaml` (and `boot: auto`, `ingress: false` from the Pomerium add-on's): the add-on linter rejects keys that restate the Supervisor's defaults. No behaviour change; the container still runs under tini

## [1.2.65-con.34] - 2026-11-02

### Changed
- **App sessions show their titles.** The Remote Control server's status
  screen lists each attached session with the title claude.ai and the app
  show it by; the server's log filter now records each title when it changes
  (`$RUN_DIR/rc-titles/<ID>`; "Attached", printed for a session with no title,
  is left out), and the sessions sensor (`title`) and the terminal's badge use
  it instead of "Session N", which stays as the fallback. The title is exactly
  the status line's link text, cut to 35 characters by the server; the activity
  summary a working session shows after it is left out, so the title is not
  rewritten on every tool call.
- **The server's own session is known exactly.** The server records its
  session in `bridge-pointer.json` under its working directory's project
  folder (as `session_<ID>` or `cse_<ID>`; a pointer from an earlier server run
  is ignored); the sensor marks that session `server_session` and the badge lists
  it as the server's own. It counts once someone has prompted it, as before,
  and every other session now counts from the start, so a session opened from
  the app shows before its first prompt. Without the pointer, unprompted
  sessions are still left out. Both from claude-code-remote-container
  (Constantinos Michael), which does the same.

## [1.2.65-con.33] - 2026-11-01

Takes the two fixes from upstream v1.2.66 that this fork was missing and
records upstream main through v1.2.76 as merged. Everything else upstream
merged on 2026-11-01 (PRs #39-#44 from this fork, `claude-login-url`, a
`remote_control_server` restart loop, headless runs via `addon_stdin`, CI
workflows, the armv7/armhf/i386 drop, config-key tidying) was either already
here in adapted form or deliberately not imported: the upstream
`remote_control_server` is a different, simpler implementation under the same
option name, and the `addon_stdin` runner overlaps with Claude Jobs.

### Added
- `poppler-utils` is installed, so Claude Code's `Read` tool can open PDF
  files: it renders pages by shelling out to `pdftoppm`, which was missing
  from the image (upstream v1.2.66; about 20 MiB of image size). It cannot be
  added at runtime because `apk` cannot exec inside the running add-on.
- GitHub Actions workflow `.github/workflows/tests.yml`: `make test` on every pull
  request and on `main` (Python 3.13 as in the base image, plus gawk for the
  Remote Control log filter's `systime()`). Read-only permissions. No add-on
  changes, no version bump. Proposed by Constantinos Michael on #58.

### Fixed
- **`terminal_theme: light` had no effect.** ttyd cuts a `-t key=value` at
  the second `=` as well, so `-t "theme=background=#eff1f5,..."` set `theme`
  to the bare string `background`; the web client merges preferences with
  `Object.assign({}, defaultDarkTheme, theme)`, a string contributes no keys,
  and the built-in dark theme survived. `theme` is now passed as a JSON
  object, which ttyd parses with `json_tokener_parse` (upstream v1.2.66,
  checked against ttyd 1.7.7's `server.c`).
- `test_short_body_times_out_with_408_not_500` read the 408 reply with a single
  `recv`, which on the GitHub runner returned the headers without the body (the
  endpoint writes them separately); it now reads until the server closes, as
  `raw_exchange` does. Test only.

### Changed
- The same config tidy as upstream v1.2.76 where it applies here:
  `build.yaml` no longer lists armv7, armhf and i386 base images, which
  `config.yaml` stopped offering as architectures long ago, and `config.yaml`
  drops `startup: application` and `boot: auto`, which are the Supervisor's
  defaults. `init: true` stays on purpose (see CLAUDE.md: tini vs s6). No
  behaviour change.
- Recorded upstream `robsonfelix/robsonfelix-hass-addons` main through
  v1.2.76 (`2955cc8`) as merged with an "ours" merge, as 1.2.65-con.2 did
  for v1.2.65: the fork's tree is unchanged by the merge, GitHub stops
  reporting main as behind, and future comparisons start from v1.2.76.

## [1.2.65-con.32] - 2026-10-28

### Fixed
- **Sessions started from the app reattach after a restart again.** con.31 ran
  the Remote Control server with `--no-create-session-in-dir`, and without the
  session it pre-creates the server keeps no record of its environment
  (`bridge-pointer.json`): every start registered a new one, so sessions
  started from claude.ai/code or the app were not reattached after an add-on
  restart or update. The server pre-creates its session again, titled with
  `remote_control_session_prefix` (`--name`, as in con.30); the sessions
  sensor and badge still count it only once someone has prompted it. Found on
  claude-code-remote-container by Constantinos Michael (Claude Code 2.1.308:
  two starts with the flag, two environments; without it, the same one).
- **The server no longer waits on a question in a git working directory.**
  `claude remote-control` asks "Spawn mode for this project" when the working
  directory is a git repository (`/homeassistant` often is), and with no
  terminal it waits for good. It now runs with `--spawn same-dir`, what it did
  before it asked.

## [1.2.65-con.31] - 2026-10-28

### Changed
- **The container reports the Home Assistant host's hostname.** `host_uts: true`
  shares the host's UTS namespace, so `hostname` inside the add-on (and the
  machine name Claude Code reports to claude.ai for Remote Control) is the HA
  host's name, e.g. `homeassistant`, instead of the add-on slug
  `d7e97e69-claudecode`. Nothing the add-on runs depends on the container
  hostname: the generated job package takes the add-on's resolvable name from
  the Supervisor (`d7e97e69-claudecode` is still what HA Core reaches the job
  endpoint at), and the Playwright MCP derives its target from the add-on
  slug. The one fallback that did read the container hostname (rendering the
  job package while the Supervisor API is unreachable) would now pick the host
  name, which HA Core cannot use to reach this add-on; the package is
  re-rendered on every boot, so a later start with the Supervisor up heals it.
  The profile grants no `sys_admin`, so the host's name cannot be changed from
  inside the container.
- **The Remote Control server no longer pre-creates a session.** `claude
  remote-control` runs with `--no-create-session-in-dir`, so the session list
  at claude.ai/code only shows sessions someone started from the app, and the
  sessions sensor and badge no longer have an idle one to filter out. The
  `--name` that con.30 added titled that pre-created session and goes with it;
  on-demand sessions are still named `<prefix>-adjective-noun`.

## [1.2.65-con.30] - 2026-10-28

### Changed
- **The Remote Control server's session is named after the prefix.** The
  session `claude remote-control` pre-creates at start now carries
  `remote_control_session_prefix` as its title (`HomeAssistant` by default),
  so it is easy to pick out in the session list at claude.ai/code and in the
  Claude app, and it keeps that title instead of being retitled from the
  first prompt. Sessions started on demand from the app are still named
  `<prefix>-adjective-noun`.

## [1.2.65-con.29] - 2026-10-28

### Added
- **Remote Control sessions are visible from Home Assistant.** Sessions started
  from claude.ai/code or the Claude app (`remote_control_server`) run without a
  terminal, so the web terminal never showed them and nothing said they existed.
  - `sensor.claude_remote_control_sessions` (generated package, polled every
    30 s from the job endpoint's new `GET /sessions`): how many are running,
    with the server state, how many are mid-turn and the list as attributes.
    The attributes change only when a session starts, ends or takes a turn.
  - A badge left of the terminal's settings gear: "2 app sessions", with a
    pulsing dot while one is working, hidden while there are none. Clicking it
    lists them, each linking to its page on claude.ai/code. Esc closes the list
    without reaching Claude.
  The session the server creates at start counts only once it has been used.
  The list needs `apply_claude_updates` on (its session hooks find them).

## [1.2.65-con.28] - 2026-10-28

### Fixed
- **Remote Control server restarts after an update no longer look like a
  failure.** When the update watcher moved the server onto a new Claude Code
  release, the server waited 30 s and logged "Remote Control server exited (0);
  restarting in 30s (run /login in the terminal if this repeats)": the loop
  took only exit status 143 as the watcher's restart, and `claude remote-control`
  (2.1.312) exits 0 on SIGTERM. The watcher now marks the restart before
  signalling the server, and the loop restarts it after 2 s whenever the mark
  is there. A crash or a logged-out server still takes the 30 s path with the
  hint. Found on claude-code-web (iris), fixed there in 366a4a8.
- **The update watcher and the add-on's stop can see Claude's processes
  again.** The AppArmor profile allowed reading files under `/proc` but not
  listing `/proc` itself, so `pgrep -P` found nothing: the watcher never found
  a terminal pane's Claude (panes were never moved onto an update), judged the
  Remote Control server idle whatever its sessions were doing (so a restart
  could cut a turn in flight), and stopping the add-on had no sessions to
  signal. The profile now allows listing `/proc`.

## [1.2.65-con.27] - 2026-10-28

### Added
- **A settings gear in the web terminal.** A small gear in the terminal's top
  right corner opens the add-on's Configuration tab in Home Assistant, where
  options such as `remote_control_server` live. Back returns to the terminal.
  The add-on's options were otherwise hard to find: the device page under
  Settings → Devices & services, which "Claude Code" search results lead to,
  has no options at all. The gear only shows in the sidebar panel; opened on
  its own in a browser tab, the terminal has no Home Assistant page to steer.

## [1.2.65-con.26] - 2026-10-28

### Fixed
- Three options showed in the add-on's Configuration tab as bare key names
  with no explanation: `default_permission_mode`, `auto_launch_claude` and
  `extra_npm_packages`. They now have a name and a description in all four
  languages, like every other option.

## [1.2.65-con.25] - 2026-10-28

### Changed
- The npm cache on `/data` (con.24) is image-wide, so packages other than
  Claude Code, such as `extra_npm_packages` or anything installed with npm
  in the terminal, accumulated there with nothing removing them. The start-up
  prune now also drops every cache entry older than 30 days, except the
  Claude Code release in use. A dropped package is fetched again when next
  needed. Follow-up to the review of #50.

## [1.2.65-con.24] - 2026-10-28

### Added
- **Claude Code updates survive restarts.** Every restart recreates the
  container, so the release Claude Code had updated itself to was lost, and the
  add-on came back on the image's release and downloaded the update again. The
  add-on now remembers the release in use (at stop, and whenever the update
  watcher has checked a new one) and reinstalls it at the next start from
  npm's cache, which now lives in `/data/npm-cache`. The reinstall needs no
  network and takes a few seconds. Only a release that has answered
  `--version` here is remembered. One that crashes after the restart is
  rolled back to the image's release and never tried again; one that times
  out is rolled back for that boot only. Claude Code still runs from the
  container, not from `/data`, and the AppArmor profile is unchanged. The
  cache keeps only the release in use, is excluded from backups, and npx's
  scratch area in it is cleared at every start. The health check's start
  period grows to 25 minutes to cover the slowest boot.
- **`claude_update_channel`** (`stable`, default, or `latest`): one option for
  Claude Code's background updates (written to `autoUpdatesChannel` in
  settings.json at every start), the `auto_update_claude` startup update and
  the release brought back after a restart. Changing it drops the remembered
  release once, so the switch takes effect at the next start.

### Changed
- The image now installs the current release of Claude Code's stable channel
  at every build. Before, the install step was cached by Docker: once built,
  every rebuild and add-on update reused the Claude Code from the first build,
  however old. The build now checks the channel each time and reinstalls only
  when it has moved. A new `CLAUDE_CODE_VERSION` build argument picks the
  channel or version: `stable` (default), `latest`, or an exact version such
  as `2.1.308`. Set it under `args:` in `build.yaml`.
- `auto_update_claude` installs the newest release of `claude_update_channel`
  (`npm install @…@<channel>`) instead of running `npm update`, which can stop
  short of the newest release.
- On a host the channel's release cannot run on (no AVX), the build now falls
  back only to earlier releases, never to a newer one than the channel serves.

## [1.2.65-con.23] - 2026-10-28

### Fixed
- The session hook from 1.2.65-con.21 could take a one-off `claude -p` for the
  terminal session, when it ran under a shell whose command happened to mention
  `claude-auto-launch`. That one-off then replaced the conversation the pane
  resumes after an update or a crash, and the one the next boot resumes. The
  hook now accepts only a Claude started by the launcher itself.

## [1.2.65-con.22] - 2026-10-27

### Added
- **Remote Control server** (`remote_control_server`, off by default). The add-on
  can now also run `claude remote-control` beside the terminal session, so you
  can start new sessions on this box from claude.ai/code or the Claude app, not
  only steer the terminal session. New sessions work in `/homeassistant` with
  `default_permission_mode`. The server restarts by itself if it exits, and the
  log shows its connection and every session that attaches (`[rc-server]`
  lines). Stopping the add-on stops its sessions gently, as it does the
  terminal's. With `apply_claude_updates`, the server moves onto Claude Code
  updates once every session it runs is idle, and those sessions reattach.

### Changed
- With `apply_claude_updates` on, `auto_launch_claude: continue` resumes the
  conversation the terminal was last on, kept across restarts. Before, it
  resumed the newest conversation in `/homeassistant`, which can be one started
  from the app.

## [1.2.65-con.21] - 2026-10-27

### Added
- **Idle sessions move onto Claude Code updates** (`apply_claude_updates`, on by
  default). Claude Code installs its own updates in the background, but a running
  session keeps executing the old release until it restarts. On a box that runs
  unattended, with Remote Control or a session started at boot, that is never.
  A watcher now restarts an idle session onto the installed release, and the
  session resumes the same conversation. Idle means no turn running and nothing
  printed or typed in the pane for 15 minutes. A release is only moved onto once
  it answers `claude --version`, so one that cannot run here never takes a
  working session down. Sessions started by hand from a shell are left alone.

### Changed
- A crash relaunch now resumes the pane's own conversation. Before, it resumed
  the most recent one in the directory, which could belong to another tmux
  window. This needs `apply_claude_updates`; with it off, the relaunch uses
  `--continue` as before.
- `settings.json` gains three hooks (SessionStart, UserPromptSubmit, Stop) that
  call `/usr/local/bin/claude-session-hook`. Existing installs get them at the
  next start; if you have your own hooks for those events, ours are added
  beside them and yours keep running. They are removed again when the option
  is off. Your own hooks are never touched, and Claude Jobs do not load them.
- A turn waiting on a permission question for an hour counts as idle, so an
  update restart drops the question; ask again in the resumed conversation.

## [1.2.65-con.20] - 2026-10-17

### Added
- **Git-backed config**: create an empty private repository plus a token scoped to it, and
  ask Claude to set it up. The kit in `/usr/share/claudecode/git/`: a whitelist-style
  `.gitignore` template (`.storage/` and `.claudecode/` are whitelists, so every new
  integration's token store stays out without anyone listing it; all storage dashboards
  via `lovelace.*`; backup-copy patterns placed last so they win over the whitelist),
  token caches, key files, service-account JSON and Zigbee2MQTT data ignored by name),
  `git_backup.sh` (safety-net commit + push via `shell_command`, which runs in the HA
  Core container; a failed add or commit exits non-zero instead of reporting success) and the setup `README.md` Claude follows (repo-local identity because
  `~/.gitconfig` is ephemeral, review before the first commit, restore caveats).
  Nothing is installed automatically. New tests: `tests/test_git_kit.py`,
  `tests/test_ha_ws.py`.
- **Pre-commit hook** `/usr/local/share/claudecode/git-hooks/pre-commit`, enabled with
  `git config core.hooksPath /usr/local/share/claudecode/git-hooks`: refuses commits that
  include credentials (known paths, plus any tracked file containing a private key), leave
  a storage dashboard git-ignored, or stage YAML/JSON/Python/dashboard-JS that does not
  parse. It checks the staged content (not the working-tree copy) with one `python3` and
  one `node` process, handles non-ASCII paths, accepts JSON-with-comments outside
  `.storage/`, and only parses `<script>` blocks that are JavaScript. It is a real git hook, so it gates every commit made
  in the add-on (Claude's and the terminal's); it lives under `/usr/local/` because the
  AppArmor profile does not allow executing anything in `/homeassistant`.
- **`CLAUDE.md`: "Git-backed configuration"**: when `/homeassistant` is a repository,
  Claude snapshots outside changes before its first edit, commits each logical change
  with a descriptive message, keeps no `.bak` copies and never force-adds or skips the
  hook; when it is not, Claude offers the setup once instead of doing it unasked.
- **`CLAUDE.md`: "Working on a live Home Assistant"**: habits that prevent known failure
  modes: read live state before acting; reload rather than restart, and `ha core check`
  first; finish and write up before a restart (it can end the session); never hand-edit
  `.storage/` while HA runs (it is rewritten from memory on shutdown); dashboard and
  `/local/` caching; `shell_command` paths and what may execute here; string-vs-boolean
  templates; restart-replayed state triggers; statistics display units; rationale in
  `description:`; recovering a stuck Supervisor update.
- **`ha-ws`**: stdlib-only WebSocket API client
  (`ha-ws '{"type": "config/entity_registry/update", ...}'`, a JSON file, or `-` for
  stdin; one reply per line). Stops at the first failed command (`--keep-going` runs the
  rest); exit 1 = a command failed, 2 = usage/connection/auth error, reported in one line.
  Keeps bytes that arrive together with the handshake (HA's greeting can share a read
  with the HTTP 101 through the Supervisor proxy); `--timeout` is a deadline per command
  (default 300 s) that heartbeat pings and events do not extend.

## [1.2.65-con.19] - 2026-09-17

### Added
- **Claude subscription usage in Home Assistant.** With the job endpoint on, the
  add-on now polls the figures the Claude Code `/usage` screen shows — the
  whole claude.ai subscription, every surface sharing it — and the generated
  `claudecode_jobs.yaml` package exposes them as registry entities:
  `sensor.claude_usage_session` (5-hour window %), `sensor.claude_usage_weekly`
  (7-day %, with the by-surface `breakdown` attribute),
  `sensor.claude_usage_weekly_model` (the per-model weekly cap), the three
  `*_reset` timestamps, `sensor.claude_usage_weekly_claude_code` / `_chats` /
  `_cowork` / `_other` (each surface's share of the week's usage),
  `sensor.claude_usage_extra_used` / `_extra_spend` (the API reports extra
  usage in minor units with `decimal_places` and a `spend` block; the sensor
  shows major units),
  `sensor.claude_usage_last_success` (poll health in its attributes) and
  `binary_sensor.claude_usage_stale`. New route `GET /usage` on the endpoint;
  new options `enable_usage_sensors` (default on), `usage_poll_interval`
  (60–3600 s, default 300) and `usage_keepalive_job` (default off). The poll is
  gentle (one request per interval, single flight, short timeout, off the tick
  thread) and logs failures once per kind. The claude.ai access token is only
  read (through the existing newest-wins credential view), never refreshed; on
  a 401 — expected once the ~8 h token expires on an idle install — the last
  good values stay published with `stale: true` and `last_success`, never zeros.
  The token never reaches HA, the package file or the log. The README section
  "Claude subscription usage" documents the entities and the freshness caveat.
- **`usage-keepalive` example job.** The CLI renews the token only when it calls
  the model, so freshness on an idle install is one tiny job: haiku, two turns,
  no tools. Schedule it with the blueprint, or set `usage_keepalive_job:
  usage-keepalive` and the endpoint runs it at most hourly, only while the
  token's own expiry is past (a rejected but unexpired token is a revoked
  login and is left alone). Seeded on fresh installs; existing ones copy it
  from `/usr/share/claudecode/jobs/`.

### Changed
- `GET /health` reports `usage_sensors`; the endpoint's start line and the
  add-on boot log say whether the usage poll is on and at what cadence.
  `render_package.py` gained `--usage` / `--no-usage` / `--usage-scan-interval`
  and leaves the usage block out of the package when the option is off. Tests:
  new `test_usage.py` (parser against a recorded-shape fixture, 401 keeps the
  last good values, malformed bodies, log-once, single flight), plus endpoint,
  tick and render cases.

## [1.2.65-con.18] - 2026-09-02

### Fixed
- **Blank white panel in Chrome when WebAssembly is unavailable.** The ttyd
  web client bundle captures the `WebAssembly` global at module-init time
  (xterm-addon-image via inwasm), so on a browser that has no such global
  the whole script dies with `Uncaught ReferenceError: WebAssembly is not
  defined` before drawing anything; the ingress iframe stays blank and the
  add-on log shows `HTTP /` but never `/token` or `WS /ws`. Chrome removes
  the global entirely when the V8 JIT is blocked — enterprise policy
  `DefaultJavaScriptJitSetting=2` on managed devices (`chrome://policy`), or
  the "JavaScript optimisation and security" site setting — because Chrome
  has no wasm interpreter. The client build stage now splices a small
  placeholder (`ttyd-client/wasm-shim.html`, via `inject-wasm-shim.js`) in
  front of the bundle when `WebAssembly` is undefined: every real wasm use in
  the bundle is lazy and only reachable through the sixel image decoder,
  which ttyd loads only with `enableSixel` (never set here), so the terminal
  is unaffected and the placeholder throws a clear error should sixel ever
  be enabled. Verified in Chromium with `WebAssembly` deleted before load:
  unpatched page throws and renders nothing, patched page connects and
  renders the shell. The splice fails the build if the bundle's script tag
  is missing or no longer unique, so a future ttyd client cannot silently
  ship unshimmed.

## [1.2.65-con.17] - 2026-08-24

### Fixed
- **Spooled tool output was still unreadable in con.16 (ancestor-directory
  deny).** Verified on a real run and reproduced against CLI 2.1.241: Claude
  Code evaluates `Read(...)` deny rules against every *parent directory* of a
  requested file, and a denied ancestor beats any allow. The two con.16
  hardening rules `Read(//data/claude-jobs/*)` and
  `Read(//data/claude-jobs/claude-config/*)` matched the directories
  `claude-config` and `claude-config/projects`, so the tool-results allow rule
  never applied and jobs still saw "File is in a directory that is denied".
  Both rules are removed and replaced with entries that name files or leaf
  subtrees only (`token*`, `.credentials.json*`, `.claude.json*`, `*.json`,
  `history.jsonl`, `**/*.jsonl`, and the CLI state dirs `backups/`,
  `file-history/`, `memory/`, `paste-cache/`, `plugins/`,
  `projects/**/memory/`, `session-env/`, `sessions/`, `settings/`,
  `shell-snapshots/`, `statsig/`, `todos/`, `uploads/`); a regression test now
  asserts that no deny glob matches the spool file *or any ancestor directory
  of it*, while credentials/transcripts/token stay covered. End-to-end
  verified against the real CLI: with the con.16 policy shape the spool read
  is denied, with this one it succeeds — including via Grep, which resolves
  through the Read allow (explicit `Grep()`/`Glob()` rules are still never
  matched by file permission checks and only draw the startup warnings
  con.15 removed, so none were added).

## [1.2.65-con.16] - 2026-08-24

Four Claude-job harness defects found by the first real runs of the shipped jobs
(HA Core 2026.8 / Supervisor 2026.07.5). The security model is unchanged: jobs
stay read-only, deny-by-default, no new mutating routes.

### Fixed
- **`ha core check` no longer fails with HTTP 411 through the job broker.** The
  real `ha` CLI (go-resty) POSTs `/core/check` with `Transfer-Encoding: chunked`
  and no `Content-Length`; the broker refused every chunked request, so the one
  allowed POST besides `/core/api/template` could never work. The broker now
  decodes a chunked body for `POST /core/check` only — bounded by the route's
  body cap (0: the check body is empty; data chunks → 413, malformed framing →
  400, chunked + Content-Length together → 411) — and forwards upstream with an
  explicit `Content-Length`. Every other route still answers 411 to chunked, and
  GET/log routes are unaffected (chunked *responses* were always handled).
- **Jobs can now read their own large tool output.** Claude Code spools any tool
  result beyond a few KB to `<config dir>/projects/…/<session>/tool-results/`
  and hands the model a ~2 KB preview plus the path; with the shared config dir
  that path resolved under `/homeassistant/.claudecode/**` — denied to jobs, and
  deny beats allow, so no carve-out was possible (and the CLI has no supported
  knob to raise the spool threshold — evaluated, none exists). Jobs now run with
  `CLAUDE_CONFIG_DIR=/data/claude-jobs/claude-config`; its `.credentials.json`
  is a **symlink** to the interactive session's file (token refresh writes
  through — if a refresh tmp+renames a real file over the symlink, the runner
  syncs it back into the shared store within seconds mid-run, reconciles
  newest-wins at the end of the run, re-links before an auth retry, and boot
  plus the endpoint's daily tick recover a refresh stranded by a hard kill —
  one credential lineage throughout), the composed settings gain one fixed
  `Read(…/projects/**/tool-results/**)` allow rule, `Read,Grep,Glob` are always
  in the job's tool universe, and the `//data/**` deny glob is replaced by an
  enumerated set (token, options.json, project cwd, credentials, `.claude.json*`,
  `*.json`, `**/*.jsonl` transcripts, and every CLI state dir) so nothing but the
  tool-results subtree became readable. The runner purges tool-results at the end
  of each run and sweeps leftovers of hard-killed runs at staging. Transcripts
  move with the config dir to `/data/claude-jobs/claude-config/projects/…` (no
  longer inside HA backups; documented in docs/JOBS.md).
- **`mcp__homeassistant__get_error_log` removed from the shipped `health-check`
  job** — HA Core no longer serves `GET /api/error_log`, so the tool returned a
  404 error object on every call. `ha core logs --lines 400` is the log source
  (the `error_log_errors` metric now counts error lines in that output), and
  `claude-job validate` warns when any job still grants `get_error_log`.

### Changed
- **Fewer burned turns on exact-match Bash denials.** The shipped prompts and
  `job-contract.md` now state plainly that `ha` commands must be run exactly as
  granted — no `2>&1`, no `;`, no pipes, no extra flags — and that large output
  arrives as a preview + file path to Read, not something to re-run with
  filters. The `ha` allow-list accepts arguments on the read-only info/stats/
  resolution verbs (`ha core info *`, `ha supervisor info *`, `ha resolution
  info *`, …) so jobs may use `--raw-json`; `health-check` grants the `:*`
  forms. The wrapper still strips `-f/--follow`/`-b/--boot` on `logs`
  (covered by existing tests). The contract also requires a check that never
  executed to be reported as **"unverified"**, never "failed" — the first run's
  "config check failed" headline described a check that had never run.
- **Existing installs: re-copy the shipped health-check to pick up items 3
  and 4** — job seeding never overwrites, so a pre-con.16 copy keeps granting
  the dead `get_error_log` (one burned turn + a harmless
  `[ha-broker] 403 GET /core/api/hassio/core/logs` log line per call) and the
  exact `Bash(ha … info)` forms without `--raw-json`:
  `cp /usr/share/claudecode/jobs/health-check.md ~/.claude/jobs/`
  (`claude-job validate health-check` will nag about `get_error_log` until you do).
- The old transcript location
  `/homeassistant/.claudecode/projects/-data-claude-jobs-project/` (inside HA
  backups, no longer pruned after the config-dir move) is moved into the new
  location once at the next add-on start, where the 30-day/50 MiB pruning
  bounds it again; nothing is deleted unless the move itself fails.
- Known limit, now stated: jobs bridge only the claude.ai OAuth login
  (`.credentials.json`). An install authenticated with a Console API key
  (stored in `.claude.json`) is not supported for jobs; staging logs a warning.

## [1.2.65-con.15] - 2026-08-24

### Fixed
- **"Permission allow rule … is not matched by file permission checks" warnings
  at Claude startup.** MCP setup pre-authorized `Glob(/config/**)`-style and
  `Grep(…)` allow rules, but Claude Code's file permission checks only match
  `Read(path)` rules — which were already in the list and cover all
  file-reading tools (Read, Grep, Glob). The dead rules are no longer added,
  and since `/root/.claude/settings.json` persists across restarts, the ones
  written by earlier versions are removed automatically on boot — no manual
  edits needed on existing installs.
- Claude Jobs: the composed per-run settings likewise no longer emit
  `Grep(//…)`/`Glob(//…)` allow rules for each `paths:` entry — the `Read(//…)`
  rule already covers all file-reading tools (probed; the deny baseline relies
  on the same fact), so job permissions are unchanged and job runs stop drawing
  the same warnings. Job settings are composed fresh on every run, so no
  cleanup of persisted state is needed.

## [1.2.65-con.14] - 2026-08-22

### Fixed
- **Boot loop with the Supervisor Watchdog enabled.** The Docker healthcheck
  probes ttyd on port 7681, but gave the container only ~100s
  (`start-period=10s`, 3×30s retries) before reporting unhealthy — while a
  legitimate boot with `auto_update_claude: true` spends 2½+ minutes in
  `npm update` before ttyd starts. The Watchdog then restarted the add-on at
  ~2m20s; each restart recreates the container, so the update re-ran from
  scratch and boot never completed. `start-period` is now 900s (covering the
  worst case: 300s update timeout + 300s rollback + probes and MCP setup); a
  fast boot still turns healthy the moment ttyd answers.

## [1.2.65-con.13] - 2026-08-22

### Fixed
- **`debug_logging` no longer leaks the Supervisor token into the add-on log.**
  The `bash -x` trace printed `HA_TOKEN` as it was exported; secret handling is
  now excluded from the trace. If you shared a con.12 debug log, restart the
  add-on — the Supervisor issues a fresh token on every start, which invalidates
  the logged one.
- The AVX warning no longer fires on ARM hosts (aarch64/armv7). AVX is an
  x86-only feature that ARM builds of Claude Code don't use, so the warning
  (with its Proxmox advice) was a false alarm on every ARM board.
- `debug_logging` no longer dumps the multi-page `claude --help` text into the
  trace several times during the job CLI preflight.

### Changed
- With `auto_update_claude: true`, boot now says that `npm update` prints
  nothing while it works and that the silence can last minutes on slow
  hardware — this silent gap is what made earlier boots look hung.

## [1.2.65-con.12] - 2026-08-22

### Added
- **Boot diagnostics in the add-on log.** Startup now prints a first-line banner
  (add-on version, architecture, built Claude Code version — if even that line
  is missing, the container died before the script ran and the answer is in the
  Supervisor log), timestamps every log line, and emits a `step:` marker before
  each startup step so a hang or crash names itself in the log. The startup
  abort message now says which step was running, and ttyd's exit status is
  logged so boot loops show where they start.
- New `debug_logging` option (default `false`): traces every startup command
  into the add-on log (`bash -x` with elapsed seconds and line numbers) for
  debugging boots that fail without a useful message.

### Changed
- The `claude --version` boot probe no longer discards its output: on failure
  the log now shows the exit code with a diagnosis (132/SIGILL → missing CPU
  instructions, i.e. the AVX problem; 124 → 30 s hang; 127 → not on PATH) and
  the last lines the CLI printed, instead of a generic "did not respond".

## [1.2.65-con.11] - 2026-08-19

### Changed
- Claude Jobs default model is now `opus` (was `fable`): the `job_default_model`
  option ships as `opus`, and the runtime fallbacks (start script, jobcommon)
  follow. Jobs that pin `model:` in their own frontmatter are unaffected, and
  `fable` remains selectable via the option or per-job frontmatter. Docs and
  cost estimates updated accordingly (opus is half of fable's per-token price).

## [1.2.65-con.10] - 2026-08-18

### Added
- **Home Assistant package for Claude Jobs, generated by the add-on.** With
  `enable_job_endpoint: true`, every start writes `/homeassistant/claudecode_jobs.yaml`
  (hostname, port and endpoint token filled in) and the scheduling blueprint
  `blueprints/automation/claudecode/schedule.yaml`. Add
  `homeassistant: packages: claudecode_jobs: !include claudecode_jobs.yaml` to
  `configuration.yaml` and restart Home Assistant once; that yields
  `rest_command.claude_job_run` / `claude_job_set_enabled` / `claude_job_republish`, the
  registry-backed anchor `sensor.claude_jobs_attention` (polls the endpoint every 60 s;
  state = stale + failed jobs, `unavailable` = endpoint down), the statistics-grade
  `sensor.claude_jobs_monthly_cost`, an attention alarm with its clear-down, and a
  republish-on-start automation. Later re-renders (rotated token) reload RESTful commands
  and REST sensors automatically. If you used the interim `rest_command:` block from
  1.2.65-con.9, delete it before restarting.
- On git-backed config directories the renderer adds `/claudecode_jobs.yaml` to
  `.git/info/exclude` and warns at boot if the file is already tracked (the token would be
  in your history: rotate it). Docs (`docs/JOBS.md`): onboarding, entities, blueprint scheduling,
  run-now dashboard example, token rotation, git callout, an external dead-man recipe for
  monitoring HA itself, and a troubleshooting table. Design: `docs/DESIGN-claude-jobs.md`
  §4.10, §6.4.

## [1.2.65-con.9] - 2026-08-18

### Added
- **Home Assistant can trigger Claude Jobs.** New option `enable_job_endpoint` (default
  off) starts `claude-job-endpoint` on port 7682 — internal add-on network only, no host
  port — behind a bearer token generated once into `/data/claude-jobs/token`
  (`claude-job token show|rotate`; rotation is live). Routes: `POST /jobs/<name>/run`
  (optional `{"input": {...}}`; benign declines such as disabled or rate-limited answer 200
  with `accepted: false` so automation traces stay green), `GET /jobs` (summary for the
  anchor sensor), `GET /jobs/<name>/detail`, `POST /jobs/<name>/enable|disable`,
  `POST /republish`, unauthenticated `GET /health`. A background tick demotes runs whose
  process died to `error` ("runner died without reporting"), re-posts results Home
  Assistant missed, re-posts all job entities after an HA restart, and prunes logs and
  transcripts daily. The endpoint runs under a respawn loop; five fast crashes publish
  `sensor.claude_jobs_endpoint = error`. `docs/JOBS.md` carries a copy-paste `rest_command` +
  schedule automation with the kill switch next to it. Design:
  `docs/DESIGN-claude-jobs.md` §4.9, Appendix A.

### Changed
- **Stop sequence.** On stop/restart the add-on now signals in-flight job runs first
  (each publishes `aborted` within ~4 s), then shuts down the interactive Claude session
  as before, reaps remaining runs after 5 s, then stops ttyd — at most 27 s against the
  Supervisor's 30 s limit. Installs without jobs are unaffected.
- The job runner now records its process group as soon as it holds the job lock, so an
  add-on stop also reaches runs still queued for the concurrency slot; a queued or running
  job interrupted by a stop always ends as `aborted` (never "killed externally").

## [1.2.65-con.8] - 2026-08-18

### Added
- **Notifications for Claude Jobs** (`claude-job-notify`). Results are routed by state to
  channels: `persistent` (sidebar notification, replaced in place per job, dismissed on
  recovery), `mobile` (every `notify.mobile_app_*` phone or a configured subset, with
  per-job `tag`/`group`), `mobile_critical` (iOS critical alert; Android high priority on a
  "Claude Jobs Critical" channel — grant it *Override Do Not Disturb* once per phone),
  `notify_default`, `webhook` (sent last), `state_only`. Fallback chain mobile →
  notify.notify → persistent; repeats with an unchanged headline refresh silently instead
  of buzzing again; unchanged `critical` re-nags every `renag_every` runs; recovery to `ok`
  dismisses the sidebar note and sends the job's `ok` mapping as "Resolved: …"
  (`notify_recovery: true` adds a phone push when that mapping has none). All sends share
  a 40 s budget. Optional `~/.claude/jobs/_notify.yaml` (example refreshed
  at every start as `_notify.example.yaml`) sets phone targets, Android channels, a webhook
  and a dashboard path. The entity's `notify_status` attribute records what was sent.
  Design: `docs/DESIGN-claude-jobs.md` §4.8.

## [1.2.65-con.7] - 2026-08-18

### Added
- **Claude Jobs: scheduled, read-only Claude runs** — the runner half. A job is a
  Markdown file in `~/.claude/jobs/` (YAML frontmatter: model, timeout, cost cap, turn
  cap, `tools:`, `paths:`, notify map, optional typed `input:`; body: the prompt). New
  `claude-job` command: `list`, `validate [--all] [--json]`, `dry-run`, `run`, `force-run`,
  `disable`/`enable`, `token show|rotate`. A run executes `claude -p` headlessly with no
  user settings, no `CLAUDE.md`, no MCP registrations and a scrubbed environment, in its
  own working directory, with a tool set shrunk to read-only `ha` subcommands, hass-mcp
  reads and the job's declared `paths:` under an image-shipped deny baseline; the
  Supervisor token stays in a per-run localhost broker that forwards only read-only routes.
  The schema-enforced result becomes `sensor.claude_job_<slug>` (states `ok`, `info`,
  `warning`, `critical`, plus runner-owned `error`, `skipped`, `aborted`, `running`), one
  JSONL log line and a monthly cost rollup (`sensor.claude_jobs_cost_raw`). Two example
  jobs (`health-check`, `energy-report`) are seeded on first start; pristine copies live in
  `/usr/share/claudecode/jobs/`. Home Assistant triggering, notifications and the HA
  package follow in the next releases; until then jobs run from the terminal. Design and
  security argument: `docs/DESIGN-claude-jobs.md`.
- New option `job_default_model` (`fable` | `opus` | `sonnet` | `haiku`, default `fable`)
  for jobs that do not pin `model:`.
- The interactive session may run `claude-job list|validate|dry-run|run|disable` without a
  permission prompt (`enable`, `force-run`, `token` still ask); `claude-job run` invoked by
  Claude starts the run in the background. `~/.claude/CLAUDE.md` gains a "Scheduled jobs"
  section.

### Changed
- AppArmor profile grants `/run/claudecode/**` (per-run policy files, process-group files).
- Image installs `pyyaml` and `jsonschema` via pip for the job validator, adds `tzdata`
  (job timestamps and the monthly cost rollup follow Home Assistant's time zone), pins
  `hass-mcp==0.6.0` (the job broker allow-lists hass-mcp's one fixed template query by
  importing it), and records the add-on version in `/etc/claudecode-addon-version`.
- At start the add-on checks that the installed `claude --help` still lists the flags the
  job cage relies on and warns if not; jobs refuse to run in that case rather than run
  with weaker isolation (relevant with `auto_update_claude: true`).

## [1.2.65-con.6] - 2026-08-17

### Fixed
- **With Remote Control on, the Claude session now starts with the container.**
  ttyd only spawns its command when a browser connects, so after an add-on
  restart nothing ran - no tmux session, no Claude, no Remote Control - until
  somebody opened the web terminal. Confirmed on a live install: 2m05s of
  `started` with the health check passing and Claude not existing. When
  `enable_remote_control` is on (and `auto_launch_claude` is not `off`) the
  startup script now creates the tmux session detached before handing off to
  ttyd, and ttyd's `tmux new-session -A` attaches to it. This needs
  `session_persistence: true`; if it is off a `[WARN]` says Remote Control
  will wait for the terminal as before. Installs without Remote Control are
  unchanged: nothing runs until the terminal is opened.
- **Stopping or restarting the add-on now shuts Claude down cleanly.** With
  `init: true` only the startup script receives the Supervisor's SIGTERM;
  ttyd was `exec`'d in its place and a running Claude - under tmux or directly
  under ttyd - was SIGKILLed when the container was torn down, mid tool call,
  with its Remote Control session left dangling on claude.ai/code. ttyd now
  runs as a child of the startup script, which on SIGTERM sends Claude (and
  anything it spawned) a SIGTERM, waits up to 10s for it to exit, then tears
  down tmux and ttyd. `config.yaml` sets `timeout: 30` so the Supervisor
  allows that.

## [1.2.65-con.5] - 2026-08-17

### Changed
- **Startup logic moved out of the Dockerfile into `claudecode-start`.** The
  add-on's `CMD` was a ~160-line `bash -c` string joined by `&&`, so any
  unguarded failure short-circuited before `ttyd` ran and the add-on came up
  with no terminal and no way to diagnose it from inside. The same logic now
  lives in `rootfs/usr/local/bin/claudecode-start` as a plain script: it never
  sets `-e`, every step warns and moves on if it fails, and an `EXIT` trap
  starts a bare terminal if anything still ends the script early. Behaviour
  and log output are otherwise unchanged.

### Fixed
- **A `settings.json` that no longer parses is quarantined instead of killing
  the boot.** It is validated at startup; if it is not a JSON object it is
  moved aside as `settings.json.corrupt.<epoch>` (the path is logged) and a
  fresh `{}` is written.
- **`settings.json` is written atomically.** The temp file used to live in
  `/tmp`, on a different filesystem from the target on the HA volume, so the
  final `mv` was a copy-then-unlink and an interruption could truncate the file
  holding the permission rules, MCP config and `remoteControlAtStartup`. All
  writes now go through one helper whose temp file sits beside the target.
- **`extra_npm_packages` can no longer hang startup.** The install had no
  timeout and its failure was never reported. It is bounded at 180s and a
  timeout or install error is logged and skipped.
- Success messages (`Removed a Supervisor token…`, `Pre-authorized read-only
  MCP tools`, `Default permission mode: …`) print only when the write they
  describe actually succeeded, and a failed `claude mcp add-json` is reported
  as such instead of as a settings.json error.

## [1.2.65-con.4] - 2026-08-17

### Fixed
- **Auto-launch now supervises Claude instead of running it once.** The wrapper
  ran `claude $AUTO_LAUNCH_ARGS` and fell through to `exec bash --login` on any
  exit. That is correct when the user types `/exit`, but it also meant a crash
  or a dropped session quietly ended Remote Control: the add-on stayed
  "started", ingress still served a terminal, and nothing reconnected until
  somebody opened the web terminal and relaunched by hand — which defeats the
  point of `auto_launch_claude: continue` on an unattended box. A non-zero exit
  now relaunches with `--continue`, so the machine recovers its own session; a
  clean exit still drops to the login shell exactly as before. Backoff doubles
  from 2s to a 60s ceiling and resets once a run has lasted a minute, so a
  genuine crash loop backs off while a long-lived session that dies once comes
  back promptly. Relaunch always adds `--continue`, including when
  `auto_launch_claude` is `new` — after an unexpected exit the conversation
  that just died is the one worth resuming.
  Relaunching is decided on the exit status, not merely on "non-zero": status 0
  (`/exit`), 130 (SIGINT, Ctrl-C), 143 (SIGTERM, the supervisor stopping us) and
  129 (SIGHUP, ttyd's configured close signal) are all somebody meaning it, and
  hand over to the login shell. Without that, Ctrl-C could never reach a shell -
  it would relaunch on the backoff forever - and a shutdown would spend its grace
  period relaunching. 137 (SIGKILL) is deliberately treated as a crash: an OOM
  kill is exactly the case worth recovering from, and during a real container
  kill the loop dies with the container anyway.
  SIGINT is trapped rather than fatal. In a fast crash loop the wrapper spends
  nearly all its time in the backoff sleep, which is exactly when someone reaches
  for Ctrl-C; an untrapped SIGINT there kills the script outright, so it never
  reaches the login-shell handover and the respawn relaunches the failing claude -
  leaving no shell precisely when a shell is what you need to recover (downgrade
  the CLI, `/login`, repair settings). A `trap 'interrupted=1' INT` plus a check
  after the sleep routes that to the same handover as the 130 case. While claude
  itself runs the terminal is in raw mode, so the trap only fires during the sleep
  and the exit-status paths are unaffected.
  The loop also gives up on a claude that cannot start at all: five consecutive
  runs that each died within 5s means it is failing deterministically (an unknown
  flag after a CLI update, a corrupted install, an incompatible runtime), and no
  amount of relaunching helps - but a shell does. It logs an ERROR and drops to
  the login shell. Real crashes are long runs that die occasionally and never
  accumulate consecutive fast failures, so unattended recovery is unaffected.
  Without the cap the loop was unescapable in exactly the case where a shell is
  needed to fix it.
  Verified with a stubbed `claude` across every exit path: 0, 129, 130 and 143
  reach the login shell without relaunching; 1 and 137 relaunch with `--continue`
  at 2s, 4s, 8s. The Ctrl-C case was reproduced by delivering SIGINT to the
  wrapper's process group mid-sleep, as a terminal does: without the trap the
  login shell is never reached, with it the handover happens. The give-up cap
  was verified in both directions: five instant failures reach the shell in
  about a second; runs of 6s each that die twice relaunch normally and never
  trip it.

### Added
- **Pre-flight login check with a reason in the log.** The claude.ai OAuth
  *refresh* token does not slide forward when the access token renews — an
  access-token refresh moves `expiresAt` while leaving `refreshTokenExpiresAt`
  untouched — so the login lapses on a fixed date even on a box that never stops
  running. Once it has, `claude --continue --remote-control` opens an
  interactive login prompt that a Remote Control client cannot answer: the
  session simply never connects and the log says nothing. The wrapper now reads
  `refreshTokenExpiresAt` from `/root/.claude/.credentials.json` and logs an
  ERROR when it has passed (naming `/login` as the fix) or a WARN inside five
  days. Nothing is emitted unless that field is present and numeric, so
  `ANTHROPIC_API_KEY` installs, a missing file, and a half-written file stay
  silent — verified against `{}`, malformed JSON, a string-typed field, an
  already-expired timestamp, and a live credentials file.
  The check runs before EVERY launch, not only the first. On an unattended box
  the token lapses mid-supervision, weeks after the wrapper started, and the
  relaunch that follows is exactly the launch that strands; a one-shot check at
  start would have passed back then and said nothing now. Verified by letting
  the token expire during a stubbed run and then crashing it: the ERROR is
  printed before the relaunch. And "expired" means a negative day count, not
  zero: `floor()` turns 12 remaining hours into 0, which the previous `-le 0`
  read as expired and reported as an ERROR on the one day it matters most that
  the message be trusted. Zero now reads "expires today".

## [1.2.65-con.3] - 2026-08-17

### Fixed
- **The wrapped `/login` URL is now clickable and opens as one complete
  link.** The login screen turned out to be exactly the full-screen-UI case
  documented as a limitation in 1.2.65-con.2: the CLI hard-wraps the OAuth
  URL into separate rows (real newlines, no wrap metadata), so the link
  detector, `Shift`/`Option`-drag selection, and cmd-click could each see
  only one row's fragment — and on plain HTTP the `c` (OSC 52) copy hint is
  blocked by the browser, leaving no working path to log in. But the CLI
  prints every one of those rows wrapped in an OSC 8 hyperlink whose
  metadata carries the *complete* URL, and the xterm.js 5.5 client already
  activates OSC 8 links out of the box. The only missing piece was tmux:
  it stores pane hyperlinks but only re-emits them when the outer terminal
  declares the `hyperlinks` terminal-feature, which its default `xterm*`
  feature list lacks — so tmux was silently stripping the links. One
  `terminal-features` override in `.tmux.conf` fixes it (tmux ≥ 3.4; the
  Alpine 3.21 base ships 3.5a). Clicking any row of the wrapped URL now
  opens the complete OAuth URL in a new tab (after the terminal's
  link-confirmation dialog) — a navigation, not a clipboard write, so it
  works on plain HTTP too. Verified end-to-end by replaying a captured
  real `/login` byte stream (Claude Code 2.1.233) through the shipped ttyd
  1.7.7 binary + the built web client in a headless Chromium: without the
  override, clicking opened only the truncated first-row fragment
  (reproducing the report); with it, clicking the first row and clicking a
  continuation row each opened the full URL, and tmux OSC 52 copies still
  landed on the clipboard. Drag-selection across the login URL's rows still
  stitches fragments with line breaks (they are separate lines; nothing to
  join) — the README now points to the click instead.

## [Unreleased]

### Changed
- Recorded upstream `robsonfelix/robsonfelix-hass-addons` main (through
  v1.2.65) as merged, using an "ours" merge that keeps this fork's tree
  byte-for-byte unchanged. All upstream changes through v1.2.65 — the
  remote-control options (v1.2.64), the AVX/AppArmor/token-leak fixes
  (v1.2.65), the French translation, and the playwright-browser base-image
  fix — were already incorporated and adapted in 1.2.65-con.1. This merge
  only fixes the fork's ancestry so GitHub no longer reports main as
  behind upstream. No functional changes; no release required.

## [1.2.65-con.2] - 2026-08-14

### Added
- **Working clipboard integration (OSC 52) in the web terminal.** The web
  client embedded in the ttyd 1.7.7 binary bundles xterm.js 5.4 without the
  clipboard addon, so OSC 52 writes were silently dropped — the Claude CLI's
  "press `c` to copy" hint did nothing, and tmux copies never reached the
  system clipboard. ttyd now serves a newer web client (xterm.js 5.5 +
  `@xterm/addon-clipboard`) via `--index`; the 1.7.7 binary is unchanged.
  The client is compiled in a Dockerfile build stage from a pinned ttyd main
  commit (2922cb8), with yarn honoring the upstream lockfile — the build is
  reproducible (byte-identical output across runs).
  tmux is configured with `set-clipboard on` plus an `Ms` terminal-override
  pinned to the `c` selection (tmux fills `%p1` with `""` for its own copies
  and `c` for programs; the clipboard addon drops anything that isn't exactly
  `c`, so the override prints `%p1` with zero precision and hardcodes `c`).
  Verified against the shipped 1.7.7 binary with a headless Chromium: typing,
  resize, window title, program-initiated OSC 52 (the "press `c`" path), and
  tmux buffer/copy-mode copies all work — including end-to-end from a full
  amd64 image build (both clipboard paths driven in a browser against ttyd
  running out of the built container). Because tmux stores wrapped output
  as one logical line, copy-mode copies of the wrapped login URL come out
  intact — the problem PR #15 worked around, now solved at the root.
  The newer client also helps plain-HTTP setups: its link detector follows
  URLs across soft-wrapped rows, so a wrapped login URL printed as flowing
  output is clickable as one complete link, and a Shift/Option-drag
  selection over it copies as one unbroken line via `execCommand` — both
  verified with the async clipboard API unavailable, as it is on plain HTTP.
  Limitations, also verified: OSC 52 itself needs HTTPS or localhost —
  on plain HTTP the write is dropped harmlessly and the drag gestures
  remain the copy path; and rows painted by full-screen UIs with per-row
  cursor positioning carry no wrap metadata, so click and drag there see
  one row at a time (covered by `c`/OSC 52 on HTTPS, or the browser
  zoom-out fallback). The main-branch client on a 1.7.7 server is an
  unreleased pairing; the build stage and `--index` flag should be dropped
  when the next ttyd release ships. README updated (copy table,
  authentication flow, trade-offs list).

### Fixed
- **GitHub CLI authentication now persists across restarts and rebuilds.**
  `github-cli` is installed in the image, but `~/.config/gh` lived in the
  container's ephemeral filesystem, so `gh auth login` had to be repeated after
  every restart or add-on update. It is now symlinked into
  `/homeassistant/.claudecode/gh`, following the same pattern already used for
  `~/.claude`, `~/.claude.json`, and `~/.config/claude-code`.
- Copying text from the web terminal was impossible on macOS whenever the program in the pane enabled mouse tracking - which is the normal state of this add-on: tmux runs with `mouse on`, and Claude Code's fullscreen renderer captures the mouse too. ttyd's copy path is client-side (a native xterm.js selection is auto-copied with a brief scissors overlay), but xterm.js only allows bypassing application mouse-tracking with Shift+drag on Windows/Linux; on macOS the gesture is Option+drag and it is additionally gated behind the `macOptionClickForcesSelection` client option, which defaults to false. Mac users therefore had no working copy gesture at all. ttyd now starts with `-t macOptionClickForcesSelection=true`, so Option+drag makes a native selection that lands on the system clipboard. Verified against the shipped ttyd 1.7.7 binary and web client. These gestures remain the copy path for plain-HTTP setups now that this release also ships the full OSC 52 fix (see above)
  (ported from upstream robsonfelix/robsonfelix-hass-addons#37 by @ahalekelly)

### Changed
- README copy/paste instructions updated to match: `Option (⌥)`+drag on macOS, `Shift`+drag on Windows/Linux (the previously documented `Ctrl+Shift` gesture never worked on macOS)

## [1.2.65-con.1] - 2026-08-13

Imports the worthwhile fixes from upstream v1.2.64 and v1.2.65
(robsonfelix/robsonfelix-hass-addons), adapted to this fork's feature set.

### Security
- **Supervisor token no longer written to disk.** The `update_mcp_token()`
  shell function (run by the `c`/`cc` aliases and the auto-launch wrapper)
  wrote `$SUPERVISOR_TOKEN` into `settings.json`, which lives under
  `/homeassistant/.claudecode/` and therefore ships inside every Home
  Assistant backup. hass-mcp never read that key — it reads `HA_TOKEN` from
  the environment, which the add-on already exports. The function is removed
  and any token persisted by older versions is scrubbed from `settings.json`
  on startup.

### Fixed
- **AVX-less hosts (upstream #24):** Claude Code 2.1.113+ is a Bun-compiled
  native binary that requires AVX; on VMs exposing the generic kvm64 CPU model
  every `claude` invocation hangs, which used to block startup. The build now
  uses upstream's `install-claude.sh` to install the newest release that
  passes a smoke test, startup wraps every `claude` call in a timeout behind a
  `claude --version` health gate (the terminal always starts, MCP setup and
  auto-launch are skipped with a `[WARN]`/`[ERROR]` instead of hanging), and a
  startup warning plus README section explain the hypervisor-level fix.
- `auto_update_claude` now verifies the updated CLI still runs and rolls back
  to the build-time version (recorded in `/etc/claude-code-version`) if not.
- `enable_mcp: false` and `session_persistence: false` were silently ignored:
  jq's `// true` default treats an explicit `false` like "unset". Now read
  with an explicit null check (upstream fix).
- Pre-authorized MCP tools now apply on the very first start: `settings.json`
  is bootstrapped before the MCP configuration step instead of after it
  (previously the allowlist merge silently failed until the second start).
- Build robustness (upstream #19/#23): shell/tmux config and helper scripts
  moved from Dockerfile heredocs (which require BuildKit heredoc support) to
  `COPY rootfs/`; ttyd and Home Assistant CLI downloads retry on transient
  network errors; the `ha` CLI is pinned to 5.2.0 instead of `latest`.

### Added
- `remote_control_session_prefix` option (upstream #34): sets
  `CLAUDE_REMOTE_CONTROL_SESSION_NAME_PREFIX` (default "HomeAssistant") for
  Remote Control session names. `enable_remote_control` now also writes
  `remoteControlAtStartup: true` into `settings.json` (and removes it when
  disabled), so manually started `claude` sessions get Remote Control too, in
  addition to the existing `--remote-control` flag on auto-launches.
- French translation (upstream #27), extended to the Remote Control options;
  Remote Control entries added to the en/es/pt-BR translations.
- tmux user overrides: `/homeassistant/.claudecode/tmux.conf` is sourced last
  (survives rebuilds), e.g. `set -g mouse off` to restore native copy/paste.
- README: Remote Control blast-radius security note, honest Container
  Security section (root, `full_access`, backups contain credentials), AVX
  troubleshooting section, tmux customization section.

## [1.2.63-con.10] - 2026-06-05

### Changed
- Image size: the global npm installs (`@anthropic-ai/claude-code` and
  `@playwright/mcp`) now run `npm cache clean --force` and remove `/root/.npm`
  and `/tmp` in the SAME `RUN` layer, so ~100MB+ of npm cache is no longer baked
  into the image. Claude Code is still installed at build time as the latest
  published version (rebuilding the add-on picks up new releases).
- `auto_update_claude` now defaults to `false`. The on-boot `npm update -g
  @anthropic-ai/claude-code` re-extracted the ~240MB native binary into the
  container's writable layer on every start (~694MB of runtime bloat). It is now
  opt-in; the CLI shipped in the image is used as-is unless you turn it back on.

### Added
- `.dockerignore` to keep the build context to just the Dockerfile and
  `CLAUDE.addon.md` (excludes docs, assets, translations, and metadata).

## [1.2.63-con.9] - 2026-05-14

### Fixed
- Playwright Browser hostname discovery: the launcher read `.hostname` from the Supervisor `/addons` list endpoint, but that endpoint never returns `hostname` (it only lives on `/addons/{slug}/info`), so auto-detect always failed. It now reads `.slug` from the list and derives the hostname locally by replacing underscores with hyphens — HA add-on hostnames are deterministic, so no extra permissions or per-add-on info access are needed. The `playwright_cdp_host` override still takes precedence.

## [1.2.63-con.8] - 2026-05-10

### Added
- `~/.claude/CLAUDE.user.md` — a user-managed instructions file, created once on first start and never overwritten by the add-on. It's imported by the add-on-managed `~/.claude/CLAUDE.md`, so anything you put there loads into every Claude Code session and survives restarts and add-on rebuilds.

### Changed
- The add-on-managed `~/.claude/CLAUDE.md` is now a static `CLAUDE.addon.md` file copied into the image, instead of a ~45-line escaped `printf` inside the Dockerfile `CMD`. Easier to maintain and review.
- Rewrote `CLAUDE.md` content: added a "Where you are running" section so Claude Code knows it's in a sandboxed HAOS add-on container (ephemeral filesystem, Alpine, AppArmor, mapped vs. non-persistent paths), and an "Interacting with Home Assistant" section covering the `homeassistant` MCP server and `ha` CLI. Existing path-mapping and log sections retained.

## [1.2.63-con.7] - 2026-05-10

### Added
- `extra_npm_packages` option: list of npm package specs to install on every container start under `/homeassistant/.claudecode/npm-global` (persistent across add-on rebuilds). Bin directory is on `PATH`. Use to add custom MCP servers without forking the Dockerfile.

### Documentation
- README: new "Authenticating the browser to Home Assistant" subsection covering HA `trusted_networks` setup. Playwright sessions start unauthenticated; without this, Claude only sees the HA login screen.
- README: new "Custom MCP servers (`extra_npm_packages`)" section documenting install workflow, MCP registration, and caveats.

## [1.2.63-con.6] - 2026-05-10

### Fixed
- `claude update` and the `auto_update_claude` startup hook were both failing with `EACCES` because the AppArmor profile granted only read+exec on `/usr/local/**`. npm needs write+lock to rename the existing package dir into a `.claude-code-*` shadow before swapping in the new version. The startup version was hidden by `2>/dev/null` in the CMD. Profile now grants `rwlk` on `/usr/local/lib/node_modules/**` and `/usr/local/bin/**`.

## [1.2.63-con.5] - 2026-05-10

### Fixed
- Playwright Browser hostname is now resolved each time the MCP server starts, not once at container boot. The previous startup-time auto-detect failed silently if Playwright Browser wasn't running yet, and the literal `playwright-browser` fallback never resolves on HA's network (real hostnames look like `<repo-id>-playwright-browser`)
- Installing Playwright Browser after Claude Code no longer requires restarting Claude Code
- `@playwright/mcp` binary name is `playwright-mcp`, not `mcp` — fixes `/opt/playwright-mcp/bin/mcp: not found` reported in MCP server output (regression introduced in 1.2.63-con.4)
- Playwright wrapper and binary are now in `/usr/local/bin` (`playwright-mcp-launch` and `playwright-mcp` symlink). Claude Code's `auto` permission classifier was flagging `/opt` paths as unusual, blocking manual Bash-tool tests of the binary. The npm install still lives under `/opt/playwright-mcp` to avoid the `/usr/local/bin/mcp` collision with `hass-mcp`
- AppArmor profile now grants `ixmr` on `/opt/playwright-mcp/**`. AppArmor resolves symlinks before checking, so executing `/usr/local/bin/playwright-mcp` was being denied at the `/opt/...` target without this rule

### Changed
- New `/opt/playwright-mcp/launch.sh` wrapper does the discovery on each MCP spawn. The `playwright_cdp_host` add-on option is forwarded as the `PLAYWRIGHT_CDP_HOST` env var on the MCP server config; the wrapper prefers it over auto-detect when set
- Removed the startup-time auto-detect block in the CMD; the wrapper handles it dynamically

## [1.2.63-con.4] - 2026-05-10

### Fixed
- Playwright MCP server failing to start with a misleading "Permission denied" error: the previous `npx --no-install @playwright/mcp` approach relied on an npx cache that wasn't actually populated at build time. Now installs `@playwright/mcp` to `/opt/playwright-mcp` and invokes `/opt/playwright-mcp/bin/mcp` by absolute path — no PATH conflict with `hass-mcp`'s `/usr/local/bin/mcp`, no npx surprises
- Playwright Browser hostname auto-detect fallback was silent. When detection fails it now logs explicit guidance ("restart this add-on after installing playwright-browser, or set `playwright_cdp_host`") instead of just falling through to a literal that won't resolve

### Documentation
- README notes that Playwright Browser must be installed *and running* before claudecode starts; restart claudecode if installed afterward

## [1.2.63-con.3] - 2026-05-10

### Fixed
- Supervisor warning "App has full device access, and selective device access in the configuration": dropped `uart: true` since `full_access: true` (added in 1.2.61) already grants UART access
- Supervisor warning "App config 'arch' uses deprecated values ['armv7', 'armhf', 'i386']": removed those archs from `config.yaml`, leaving `amd64` and `aarch64`

## [1.2.63-con.2] - 2026-05-10

### Added
- `auto_launch_claude` option (`off` | `new` | `continue`, default `continue`): runs `claude` (or `claude --continue`) automatically when the terminal opens, falling back to a bash login shell when Claude exits
- `enable_remote_control` option (default `false`): when true, appends `--remote-control` to all Claude launches (auto-launch + the `c`/`cc` aliases) so [Claude Code Remote Control](https://code.claude.com/docs/en/remote-control) is on by default. Requires Claude Code v2.1.51+, claude.ai OAuth login (not API key), and a Pro/Max/Team/Enterprise plan
- `/usr/local/bin/claude-auto-launch` wrapper script: refreshes the MCP token, runs Claude with runtime flags, then drops to bash on exit

## [1.2.63-con.1] - 2026-05-10

### Added
- `default_permission_mode` option to set Claude Code's default permission mode on startup
- Defaults to `auto` (classifier-based approve/deny, requires Claude Code v2.1.83+ on Max/Team/Enterprise/API plan with Sonnet 4.6+/Opus 4.6+); falls back silently to `default` if requirements aren't met
- All five modes selectable: `default`, `auto`, `acceptEdits`, `plan`, `bypassPermissions`
- Applied unconditionally (independent of `enable_mcp`) by patching `~/.claude/settings.json` at container start

## [1.2.63] - 2026-02-23

### Fixed
- Build failure due to `/usr/local/bin/mcp` conflict between hass-mcp (pip) and @playwright/mcp (npm)
- Switched from `npm install -g @playwright/mcp` to npx cache approach (pre-cache during build, `npx --no-install` at runtime)

### Changed
- Playwright Browser add-on: added aarch64 (ARM64) architecture support

## [1.2.62] - 2026-01-26

### Fixed
- MCP token now auto-updates when starting Claude via `c` or `cc` aliases
- Fixes "HTTP error: 500" when SUPERVISOR_TOKEN changes after addon restart

## [1.2.61] - 2026-01-16

### Added
- Full hardware access (`full_access: true`) for Docker socket mounting

## [1.2.60] - 2026-01-16

### Added
- Docker CLI (`docker` command) to use the Docker API

## [1.2.59] - 2026-01-16

### Added
- Docker API access (`docker_api: true`)

## [1.2.58] - 2026-01-16

### Added
- UART/serial port access (`uart: true`)

## [1.2.57] - 2026-01-16

### Added
- `socat` for bidirectional data transfer between channels

## [1.2.56] - 2026-01-16

### Added
- `pyserial` Python library for serial port communication

## [1.2.55] - 2026-01-16

### Fixed
- Removed `unrar` package (not available in Alpine 3.21)
- Use `7z x file.rar` instead for RAR extraction

## [1.2.54] - 2026-01-16

### Added
- Archive tools: `p7zip` for 7-Zip and RAR archives (use `7z` command)
- Modbus tools: `mbpoll` command line Modbus master, `pymodbus` Python library
- Useful for industrial automation and device communication tasks

## [1.2.53] - 2026-01-15

### Added
- Auto-detect Playwright Browser hostname using Supervisor API
- No need to manually configure `playwright_cdp_host` anymore
- Finds any add-on with slug ending in `playwright-browser`

## [1.2.52] - 2026-01-15

### Fixed
- Changed Playwright CDP endpoint from `ws://` to `http://` protocol
- Playwright auto-discovers the WebSocket path via `/json/version`
- Fixes 404 Not Found error when connecting to Chrome CDP

## [1.2.51] - 2026-01-15

### Added
- Configurable `playwright_cdp_host` option for custom Playwright Browser hostname
- Useful when default hostname doesn't resolve (e.g., use `1016f397-playwright-browser`)

## [1.2.50] - 2026-01-15

### Fixed
- Playwright MCP CDP endpoint hostname corrected to `playwright-browser` (was `local-playwright-browser`)
- Fixes "ENOTFOUND local-playwright-browser" connection error

## [1.2.49] - 2026-01-15

### Added
- GitHub CLI (`gh`) for GitHub operations (PRs, issues, repos, etc.)

## [1.2.48] - 2026-01-15

### Changed
- Playwright MCP now connects to external "Playwright Browser" add-on via CDP
- Removed Chromium from this add-on (keeps image small ~100MB vs ~2GB)
- Alpine + Chromium sandbox issues resolved by using separate Ubuntu-based add-on

### Note
- Requires "Playwright Browser" add-on to be installed and running for browser automation

## [1.2.47] - 2026-01-15

### Fixed
- Created `/usr/local/bin/chromium-wrapper` script that always passes `--no-sandbox`
- Playwright MCP config now points to wrapper script
- Should resolve EACCES and sandbox errors when running as root

## [1.2.46] - 2026-01-15

### Fixed
- Playwright MCP now uses config file with system Chromium
- Added `--no-sandbox` and `--disable-dev-shm-usage` flags for container compatibility
- Uses `/usr/bin/chromium-browser` instead of downloaded Chromium

## [1.2.45] - 2026-01-15

### Fixed
- MCP servers now configured at user scope (`-s user`) instead of project scope
- MCPs are now globally available regardless of working directory

## [1.2.44] - 2026-01-14

### Added
- Playwright MCP server for browser automation (opt-in via `enable_playwright_mcp`)
- Headless Chromium browser pre-installed
- Allows Claude to navigate web pages, fill forms, click elements, and take screenshots

## [1.2.43] - 2026-01-14

### Changed
- Upgraded `hassio_role` from `homeassistant` to `manager`
- Enables access to other add-ons' logs via `ha addons logs <slug>`

## [1.2.42] - 2026-01-14

### Added
- `hassio_role: homeassistant` permission for reading core logs
- Fixes 403 error when using `ha core logs`

## [1.2.41] - 2026-01-14

### Added
- Installed Home Assistant CLI (`ha` command) in the container
- `ha core logs`, `ha core restart`, etc. now available

## [1.2.40] - 2026-01-14

### Fixed
- Updated log commands in CLAUDE.md (`ha` CLI not available in add-on containers)
- Now uses `/homeassistant/home-assistant.log` and Supervisor API

## [1.2.39] - 2026-01-14

### Added
- CLAUDE.md now includes Home Assistant logging instructions
  - Log levels explanation (debug, info, warning, error)
  - Commands to read and filter logs
  - How to enable debug logging for integrations

## [1.2.38] - 2026-01-14

### Added
- Pre-authorized read-only hass-mcp tools (no confirmation needed):
  - `get_version`, `get_entity`, `list_entities`, `search_entities_tool`
  - `domain_summary_tool`, `list_automations`, `get_history`, `get_error_log`
- Pre-authorized file read operations:
  - `Read`, `Glob`, `Grep` for `/homeassistant/**`, `/config/**`, `/share/**`, `/media/**`
- Write operations still require confirmation: `entity_action`, `call_service_tool`, `restart_ha`

## [1.2.37] - 2026-01-14

### Added
- Auto-generated `~/.claude/CLAUDE.md` with path mapping instructions
- Claude Code now knows `/config` → `/homeassistant` translation

## [1.2.36] - 2026-01-14

### Fixed
- Reverted `/config` symlink that caused 502 startup errors

## [1.2.35] - 2026-01-14

### Added
- Symlink `/config` → `/homeassistant` for HA path compatibility (reverted in 1.2.36)

## [1.2.34] - 2026-01-14

### Added
- Auto-update Claude Code option (`auto_update_claude`) - checks for updates on startup
- Keeps Claude Code current without requiring add-on version bumps

## [1.2.33] - 2026-01-14

### Added
- Brazilian Portuguese translation (pt-BR)
- Spanish translation (es)

## [1.2.32] - 2026-01-14

### Fixed
- Added .profile to source .bashrc (tmux login shells need this for aliases)

## [1.2.31] - 2026-01-14

### Fixed
- Version bump to force rebuild (1.2.30 may have been cached before alias fix)

## [1.2.30] - 2026-01-14

### Changed
- Reorganized documentation: DOCS.md renamed to README.md
- Simplified root README.md
- Added Quick Start and Requirements sections

### Fixed
- Added .bashrc with aliases (`c`, `cc`, `ha-config`, `ha-logs`) - they were documented but not working

### Removed
- Deleted unused run.sh (Dockerfile CMD has everything inline)

## [1.2.29] - 2026-01-14

### Fixed
- hass-mcp expects `HA_URL` not `HA_HOST`

## [1.2.28] - 2026-01-14

### Changed
- Export HA_TOKEN/HA_HOST as environment variables instead of baking into MCP config
- hass-mcp now reads token from inherited environment (cleaner approach)

## [1.2.27] - 2026-01-14

### Fixed
- hass-mcp expects `HA_TOKEN` and `HA_HOST` (not `HASS_TOKEN`/`HASS_HOST`)

## [1.2.26] - 2026-01-14

### Fixed
- MCP now configured using `claude mcp add-json` command (proper Claude Code API)
- Previous settings.json approach was not recognized by Claude Code

### Documentation
- Added detailed copy/paste instructions for tmux mode (Ctrl+Shift to select, Shift+Insert to paste)

## [1.2.25] - 2026-01-14

### Fixed
- MCP configuration was never created - hass-mcp integration now works
- Added MCP setup to Dockerfile CMD (run.sh was not being executed)
- `/mcp` command now shows Home Assistant MCP server when `enable_mcp: true`

## [1.2.24] - 2026-01-14

### Added
- Improved tmux mouse wheel scrolling support
- Disable alternate screen buffer for better scrollback (`smcup@:rmcup@`)
- Mouse wheel bindings for scrolling in tmux copy mode

### Note
- Mouse scrolling now enabled; use middle-click or Shift+Insert to paste

## [1.2.23] - 2026-01-14

### Added
- Configure tmux with 20,000 line scrollback buffer (`history-limit`)
- Use `Ctrl+b [` then arrow keys/Page Up/Down to scroll in tmux

## [1.2.22] - 2026-01-14

### Added
- Increased terminal scrollback buffer to 20,000 lines (xterm.js)

## [1.2.21] - 2026-01-14

### Reverted
- Removed tmux mouse mode (breaks paste functionality)

### Documentation
- Added section explaining scrolling and session persistence trade-offs

## [1.2.20] - 2026-01-14

### Fixed
- Persist /root/.claude.json file (stores theme/onboarding state)
- Enable tmux mouse support for scroll wheel (`set -g mouse on`)

## [1.2.19] - 2026-01-14

### Fixed
- Store Claude Code data in /homeassistant/.claudecode (truly persistent)
- Survives addon uninstall/reinstall/rebuild
- Symlink ~/.claude and ~/.config/claude-code to HA config directory

## [1.2.18] - 2026-01-14

### Changed
- Sidebar icon changed to mdi:brain

### Fixed
- Persist both ~/.claude and ~/.config/claude-code directories
- Ensures all Claude Code auth and config survives restarts

## [1.2.17] - 2026-01-14

### Fixed
- Persist Claude Code authentication across restarts
- Symlink /root/.claude to /data/claude for persistent storage
- Restored config reading for font size, theme, and session persistence

## [1.2.16] - 2026-01-14

### Fixed
- Restored config reading for font size, theme, and session persistence
- ttyd now applies terminal_font_size, terminal_theme, and session_persistence settings

## [1.2.15] - 2026-01-14

### Fixed
- Refined AppArmor profile with focused permissions for HA config access
- Added dac_read_search capability for directory listing
- Full access to /homeassistant, /share, /media, /config directories
- Read-only access to system files, SSL, backups

## [1.2.14] - 2026-01-14

### Fixed
- Add /etc/** read permissions to AppArmor profile
- Fixes "bash: /etc/profile: Permission denied" error

## [1.2.13] - 2026-01-14

### Fixed
- Add PTY permissions to AppArmor profile (sys_tty_config, /dev/ptmx, /dev/pts/*)
- Fixes "pty_spawn: Permission denied" error when spawning terminal

## [1.2.12] - 2026-01-14

### Fixed
- Use static ttyd binary from GitHub releases instead of Alpine package
- Fixes "failed to load evlib_uv" libwebsockets error

## [1.2.11] - 2026-01-14

### Changed
- Simplified startup: run ttyd directly in CMD without script file
- Minimal configuration for debugging startup issues

## [1.2.10] - 2026-01-14

### Fixed
- Create run.sh inline via heredoc to avoid file permission issues

## [1.2.9] - 2026-01-14

### Fixed
- Add .gitattributes to enforce LF line endings for shell scripts
- Force Docker cache bust for permission fixes

## [1.2.8] - 2026-01-14

### Changed
- Use Docker's tini init system (`init: true`) instead of s6-overlay
- Simplified entrypoint configuration

## [1.2.7] - 2026-01-14

### Fixed
- Use bash instead of bashio in s6-overlay run script
- Add chmod +x /init to fix permission issues

## [1.2.6] - 2026-01-14

### Changed
- Properly configure s6-overlay v3 service structure
- Add service files in /etc/s6-overlay/s6-rc.d/ttyd

## [1.2.5] - 2026-01-14

### Changed
- Attempted switch to pure Alpine base image (reverted due to HA format requirements)

## [1.2.4] - 2026-01-14

### Fixed
- Set `init: false` for s6-overlay v3 compatibility

## [1.2.3] - 2026-01-14

### Fixed
- Force bash entrypoint to bypass s6-overlay init issues

## [1.2.2] - 2026-01-14

### Fixed
- Remove s6-overlay dependency, use plain bash with jq
- Fixes "/init: Permission denied" startup error

## [1.2.1] - 2026-01-14

### Fixed
- Corrected hass-mcp package name (was homeassistant-mcp)
- Upgraded to Python 3.13 base image for hass-mcp compatibility

## [1.2.0] - 2026-01-14

### Changed
- **Security improvement**: Removed API key from add-on config - Claude Code now handles authentication itself
- Simplified Dockerfile - use Alpine's ttyd package instead of architecture-specific downloads
- Removed model selection from config (Claude Code manages this)

### Fixed
- Docker build failure due to BUILD_ARCH variable not being passed correctly

## [1.1.0] - 2026-01-14

### Added
- Model selection option (sonnet, opus, haiku)
- Terminal font size configuration (10-24px)
- Terminal theme selection (dark/light)
- Session persistence using tmux
- s6-overlay service definitions for better process management
- Shell aliases and shortcuts (c, cc, ha-config, ha-logs)
- Welcome banner with configuration info
- Health check for container monitoring

### Changed
- Upgraded to Python 3.12 Alpine base image
- Improved architecture-specific ttyd binary installation
- Enhanced run.sh with better configuration handling
- Better error messages and validation

### Fixed
- Proper ingress base path handling

## [1.0.0] - 2026-01-14

### Added
- Initial release
- Web terminal interface using ttyd
- Claude Code integration via npm package
- Home Assistant MCP server integration for entity/service access
- Read-write access to Home Assistant configuration
- Multi-architecture support (amd64, aarch64, armv7, armhf, i386)
- Ingress support for seamless sidebar integration
