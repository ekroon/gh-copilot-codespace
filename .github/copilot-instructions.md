# Copilot Instructions

<sub>🤖 Remote-native guidance drafted with AI assistance</sub>

## Build, test, and lint

The project is written in [Blood](https://github.com/anomalyco/blood); `.github/actions/setup-blood/action.yml` pins the compiler version.

```bash
blood pkg fetch
blood check
blood lint
blood test
blood test -k "parse input"
blood build gh_copilot_codespace.main --release -o gh-copilot-codespace
```

`blood lint` must report no warnings (advice is allowed). Tests live in sibling `*_tests.blood` files.

Integration tests require a real Codespace and `gh` authentication. Run `./scripts/integration-test.sh` locally, then use `gh signoff integration`.

## Architecture

The single binary (`cmd/gh-copilot-codespace/main.blood`, entry `gh_copilot_codespace.main`) operates in four modes, plus the `filesystem` and `helper-info` helper subcommands:

1. **Launcher** (`gh-copilot-codespace [flags]`) — `internal/launcher/` (`run_launcher`)
   - Selects zero or more Codespaces, starts them when needed, detects their repository working directories, and establishes multiplexed SSH connections.
   - Deploys the helper binary and runs provisioners for initially connected Codespaces.
   - By default, keeps Copilot in the caller's current checkout with local context and built-in tools.
   - `--remote-native` instead uses a non-repository local host directory, pins ordinary source tools to one initial Codespace, and excludes host Git context and ambient native skills (profile `ignoredSkillsLocations` plus the excluded `skill` tool).
   - Native launches scope UI settings with a private `COPILOT_HOME` profile, hide local Git/cwd/navigation indicators, and retain host MCP, model/context/usage and permission preferences without rewriting global settings.
   - Installs the stable user-scoped extension, creates a token-protected per-session manifest, and execs Copilot.
   - Default mode forwards unconsumed arguments, including Copilot's `--resume`; remote-native mode rejects context-changing arguments it cannot safely support and forwards only `--model`, `--reasoning-effort`, and the user's explicit valueless Copilot permission flags (`--allow-all`, `--yolo`, `--allow-all-tools|paths|urls`).
   - Falls back to `gh copilot` when the standalone `copilot` binary is unavailable.

2. **Exec agent** (`gh-copilot-codespace exec`) — `internal/daemon/exec.blood` (`exec_command`)
   - Is deployed to each Codespace for structured process execution with working-directory and environment setup.
   - Replaces fragile remote shell-command assembly with structured argv handling; the `ExecReplace` service replaces the process image.

3. **Extension host** (`gh-copilot-codespace extension-host`) — `internal/exthost/` (`run_extension_host`)
   - Is spawned locally by the user-scoped Copilot extension.
   - Owns the shared `mcp.ToolRuntime`, exposing its first-party remote and lifecycle tools through a small stdio JSON protocol. Remote-native mode wraps it in `mcp.WorkspaceRuntime` for pinned ordinary tools, scoped local artifacts, and explicit remote skills.
   - Returns `{tools, systemMessage, customAgents}` from `list_tools`; the JavaScript extension forwards these values to `joinSession`.
   - Builds mode-specific guidance: default mode uses local context and explicit `remote_*` operations; remote-native mode uses the remote source workspace and separates the local host/artifact surfaces.
   - Supplies `@remote-explorer` as an inline custom agent whenever at least one Codespace is connected; no project agent file is generated.
   - Each connected Codespace is a `transport.Conn`: its `ssh.Client` plus, by default, a `daemonclient.Client`. Dial failures fall back transparently to direct SSH through the per-call helper.
   - Native status samples actual Git metadata once per second through the existing pinned live daemon connection into an atomic local cache, with a two-second deadline and no overlapping samples. The one-second renderer never queries local Git or opens SSH per repaint, and reports age/staleness/errors explicitly. Status never wakes/reconnects/replays; only ordinary tools retain recovery. Direct-SSH fallback or executors without passive-query support have no live status.

4. **Sandbox daemon** (`gh-copilot-codespace daemon`) — `internal/daemon/` (`run_daemon`)
   - Runs as a long-lived stdio JSON server inside each connected Codespace.
   - Implements every `remote.Remote` operation natively; file content travels in JSON frames rather than through a base64 shell hop.
   - One reader task feeds a dispatcher that hands requests to a worker pool; a single writer task serializes response lines.
   - Starts bash children in their own process group so cancellation terminates the full command tree.
   - Refreshes process environment from `/workspaces/.codespaces/shared/.env-secrets` for every request.

## Context and tool routing

- In default mode, Copilot stays in the current local checkout. In `--remote-native` mode, it runs in a separate non-repository local host directory, and ordinary source/command tool names route to the pinned remote workspace.
- After remote-native extension readiness, use only `workspace_skill` from explicit remote `--skill-root` directories; native `/skills` is not that catalog. The stock CLI may still enumerate ambient skill metadata, so do not claim zero ambient reads. Extension connections may not set skill, instruction, Git, hook, or tool-filter session options; put such restrictions in launcher flags.
- Remote-native local output uses scoped artifact tools and explicit import/export. Its `remote_copy` local root is the artifact directory, not the source checkout.
- Stock CLI `!`, `/cwd`, `/diff`, worktree UI, and `@` attachments are not a remote filesystem API. Do not represent them as remote; consult the README for supported host controls and limitations.
- Native `footer`, `tabs`, and `statusLine` configuration is supported independently of `session.ui`. Hiding the local navigation bar does not disable its commands or the local `!` shell. Keep ordinary-mode UI unchanged.
- Preserve local MCP servers and normal permissions. Never bulk-forward local credentials, bypass approval, or assume local sandbox rules enforce remote shell access.
- Ordinary remote-native names are custom extension tools, not locally executing built-ins; retain truthful remote labels and custom-tool permission prompts. Global host startup hooks may still run, so this is not a clean-room profile.
- Local project components are context only and are not synchronized with a Codespace.
- In default mode, local tools remain enabled, but repository implementation work belongs in the remote working copy.
- Use `remote_view`, `remote_edit`, `remote_create`, `remote_apply_patch`, `remote_grep`, and `remote_glob` for repository files.
- Use `remote_bash`, `remote_write_bash`, `remote_read_bash`, `remote_list_bash`, and `remote_stop_bash` for builds, tests, linters, dependency operations, repository scripts, Git, and interactive diagnostics.
- Start with `list_codespaces`, use each target repository's `workdir` as the initial base, and pass explicit `cwd` on every `remote_bash`/`remote_grep`/`remote_glob` call.
- Do not rely on `remote_cd`; it is unavailable to `@remote-explorer`.
- Use `remote_copy` only for an explicit one-time file transfer between the local checkout and `cs://<alias>/<path>`; it is not synchronization.
- Use the inline `@remote-explorer` agent for remote codebase exploration.

## Key packages

- `internal/remote` — the `Remote` service: every remote operation tool handlers use, its `RemoteError` variants, and the scripted `Remote.Fake` test layer.
- `internal/ssh` — `Client` runs commands over multiplexed `gh codespace ssh` and the deployed helper (`Remote.HelperSsh`); asynchronous sessions use tmux.
- `internal/daemonproto` — newline-delimited JSON protocol shared by the daemon and daemon client, including cancellation and error envelopes.
- `internal/daemontransport` — the `Transport` service. `Transport.Ssh` is production, `Transport.Local` runs a local daemon, `Transport.InProcess` (tests) serves an in-process daemon, and `Transport.DevContainer`/`Transport.Wsl` are future seams.
- `internal/daemonclient` — multiplexes requests over a transport, demultiplexes responses by ID, and provides `Remote.Daemon`.
- `internal/transport` — `Conn` (SSH client plus optional daemon) and the production `Remote.Live` layer.
- `internal/registry` — maps Codespace aliases to `ManagedCodespace` instances and their backends.
- `internal/mcp` — retains the shared tool definitions, handlers, lifecycle state, and transport-neutral `ToolRuntime` used by the extension host.
- `internal/provisioner` — applies built-in and user-defined setup when Codespaces are connected.
- `internal/fsops` — filesystem operations shared by the daemon and the `filesystem` helper subcommand.
- `internal/codespaceenv` — the Codespaces secrets bootstrap for shells and long-lived processes.
- `internal/gotext` — Go-compatible text (`%q`, errno and exec error messages) that keeps tool output identical to earlier releases.

## Conventions

- The `remote.Remote` service is the testing seam for tool handlers; tests provide `Remote.Fake` rather than real SSH. Effects are services and layers (`needs`/`provide`); tests provide std test layers such as `std.sys.MemFs`, `std.sys.Env.Test` and `std.sys.Clock.Test`.
- Test-only constructors and inspectors live in `*_tests.blood` files so `blood lint` reports no unwired exports.
- Extension-host tool calls return transport-neutral `RuntimeCallResult` values.
- Tool handlers report operational failures as tool results instead of protocol errors.
- Async bash sessions use tmux names prefixed with `copilot-`.
- `remote_view` mirrors local `view` capabilities for ranges, directory listings, large-file overrides, and image metadata.
- `remote_bash`, `remote_grep`, and `remote_glob` should receive explicit working directories when parallel ordering matters.
- `@remote-explorer` can use the command-capable exploration set (`remote_grep`, `remote_glob`, `remote_view`, `remote_bash`, `remote_write_bash`, `remote_read_bash`, `remote_stop_bash`, `remote_list_bash`, `remote_cwd`, `list_codespaces`) and does not use `remote_cd` or lifecycle/mutation tools such as `list_available_codespaces`, `get_codespace_options`, `create_codespace`, `connect_codespace`, `delete_codespace`, `remote_edit`, `remote_create`, `remote_copy`, `remote_apply_patch`, or `open_shell`.
- The launcher replaces its process image with Copilot (`ExecReplace`), so it does not remain resident after Copilot starts.
- The user-scoped extension activates only when its per-session manifest and token validate; unrelated Copilot sessions receive no tools from it.
- Daemon-backed remote tools probe connections on demand. A stopped Codespace is automatically woken, its SSH multiplexing is refreshed, and the daemon reconnects.
- Never replay an operation after an in-flight connection loss because its remote outcome may be unknown. Only a preflight failure before the operation is sent may recover transparently and execute once.
- Comments that cite Go names (for example `runDaemonIO` or `internal/mcp/server.go`) refer to the pre-Blood implementation in Git history; Go-compatible output is intentional.

## Installation

Install as a `gh` extension with `gh extension install ekroon/gh-copilot-codespace`, or with mise using `mise use -g github:ekroon/gh-copilot-codespace`.

## Release flow

Every push to `main` runs check, lint, tests, and cross-platform builds (macOS arm64/amd64, static musl Linux amd64/arm64) and creates a `dev-{sha}` pre-release on success. Semantic-version tags create extension releases. Promote to `latest` only after integration signoff by running the **Promote to Latest** workflow.
