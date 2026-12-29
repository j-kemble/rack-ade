# Rack ADE architecture

This is the proposed architecture for the behavior in [SPEC.md](SPEC.md). The first implementation validates the terminal boundary before locking the full Cargo workspace layout. Detailed designs live in [docs/rust-core-design.md](docs/rust-core-design.md) and [docs/gpui-hydration-design.md](docs/gpui-hydration-design.md), with bite-sized implementation tasks in [docs/tasks.md](docs/tasks.md).

## Components

| Component | Ownership |
| --- | --- |
| Action protocol (`rack-protocol`) | Runtime-free typed IDs, commands, queries, results, errors, subscriptions, `WireCellRun`/`TerminalDelta` structs, `SemanticKeyEvent`, `ProcessState`, and version negotiation shared by all clients. |
| Local IPC (`rack-ipc`) | 8-byte framed transport (Unix sockets with `0700`/`0600` perms and `SO_PEERCRED`/`getpeereid`; portable trait for Windows named pipes), dual codec (`Control` JSON, `TerminalStream` `postcard`), `StreamToken` pairing, and `flock(2)` daemon auto-spawn helper. Default features are Tokio-free; `server-tokio` is enabled only by the daemon. |
| Rust core service (`rack-core`, `rack-daemon`) | Authoritative workspace, pane-slot, and process-session state; per-workspace serialized mutations (`WorkspaceActor`); client subscriptions; permission policy; and PTY supervision. Runs as a single-instance local per-user service. |
| PTY layer (`rack-pty`) | `PtyBackend` trait (`portable-pty` default + Unix `killpg` helper), validated `cwd`, scrubbed env, `setsid`/PGID lifecycle, `SIGTERM` -> grace -> `SIGKILL` + `waitpid` reaping, and bounded reader threads. |
| Terminal adapter (`rack-vt`) | Pure Rust `TerminalEngine` trait wrapping `libghostty-vt` (with `stub` feature for CI without Zig and `alacritty_terminal` documented as fallback). Dedicated single-threaded `!Send` `VtWorker` actor owning `Terminal`, `RenderState`, `KeyEncoder`, and scrollback reads. |
| GPUI desktop (`rack-desktop`, `rack-theme`) | Thin, Tokio-free standalone GPUI client with a single `polling` I/O thread, normalized `Entity<T>` hydration (`AppConnection`, `WorkspaceEntity`, `PaneEntity`, `TerminalBufferEntity`), custom `TerminalElement` (1 Taffy node/pane, row-generation `ShapedLine` cache, merged `paint_quad` spans), and shared `RackAction` dispatch. |
| `rack` CLI (`rack-cli`) | Agent-focused, scriptable client for every meaningful app read and action across terminal, task, orchestration, editor, integration, and settings modules, using the same typed action protocol as desktop. Exposes `--json` output and stable exit/error behavior. |
| Permission and artifact services | Apply process permission profiles and per-session scratch bounds; validate explicit artifact publication and maintain immutable artifact versions for the app-wide library. |
| Tasks module (`rack-tasks`) | Optional clean-room task, kanban, notes, DAG cycle check, and atomic claim/lease rules integrated behind the `tasks` feature through `WorkspaceActor`. |
| Agent adapters (`rack-agents`) | Local discovery, exact `(executable, args)` launch construction, capability reporting, and future opt-in skill installation. |
| Rust orchestrator (`rack-orchestrator`) | Optional client that turns user prompts into proposed actions via OpenRouter. Execution routes through the same `rack-ipc` action interface. |
| Remote access | Future self-hosted transports over SSH, LAN, or Tailscale; paired-device identity and workspace roles. No hosted relay or embedded SSH server is planned. |
| Editor and extension modules | Future editor buffers (`rack-editor`), language server sessions, and versioned extension capabilities kept outside terminal hot paths. |

## Action and terminal paths

1. Clients connect over **two Unix socket connections** (`Control` in length-prefixed JSON and `TerminalStream` in length-prefixed `postcard`, paired via a single-use `StreamToken` and verified by peer UID). This eliminates kernel send-buffer head-of-line blocking between bulk PTY output and control RPCs.
2. Each `WorkspaceActor` serializes writes for its workspace, increments monotonic `workspace_seq`, records bounded idempotency receipts (with cached `ReceiptSummary`), and publishes immutable `Arc<WorkspaceSnapshot>` views via `watch`. Reconnecting clients hydrate from a snapshot and resume deltas, falling back to `ResyncRequired` on sequence gaps or slow queues.
3. `rack-pty` creates and resizes PTYs, launches child processes with explicit `(program, args)` and scrubbed environments, and tracks `ProcessState`. Bounded per-pane reader channels apply kernel PTY backpressure rather than dropping arbitrary bytes mid-stream.
4. `VtWorker` consumes PTY bytes on a dedicated thread and emits coalesced `TerminalDelta` frames (run-length encoded `WireCellRun` + row-local graphemes/links, `scroll_hint`, `scrollback_base`, `scrollback_gen`, and daemon-owned `frame_epoch`) over a per-pane credited stream.
5. In Path A, the desktop sends `SemanticKeyEvent`, `CommitText`, `PasteText`, and `MouseEvent` on the full-duplex `TerminalStream` client→server direction so the daemon's `libghostty-vt` `KeyEncoder` and bracketed-paste sanitizer stay authoritative (zero mode-desync races, no Zig dependency in `rack-desktop`). Scrollback loads on demand via paginated `GetScrollbackRange`.
6. Resize requests carry a per-client `client_resize_seq`; the daemon assigns a monotonic `resize_epoch`, resizes PTY and VT, and echoes `frame_epoch` so stale pre-resize frames never overwrite newer grids.

**Terminal placement:** Path A is the target: the daemon's VT worker owns the authoritative grid, cursor, modes, and scrollback, then streams structured snapshots/deltas for client-side rendering. Clients send semantic key, committed text, paste, and mouse actions so daemon-side encoding and paste handling follow the active terminal mode. Path B keeps VT emulation in the desktop and uses bounded replay; it is a fallback only if Path A misses the headless-build, accuracy, performance, or reattachment gates. The accepted initial budgets are recorded in [R-09](docs/tasks.md).

**Hot-path isolation:** `WorkspaceActor` serializes workspace mutations and publishes read snapshots. Blocking PTY I/O, process supervision, VT parsing/render-state extraction, and persistence writes stay in per-session workers or dedicated services. Per-session PTY/VT workers and bounded input queues prevent a flood in one pane from holding up sibling panes or control RPCs.

**Input ownership:** Each agent or CLI input is a discrete, source-attributed `TerminalInputTransaction`, ordered per `ProcessSession`. Agent/CLI callers never hold sustained keyboard or mouse control. A human client may hold one `TerminalControlLease` for a session. Programmatic input to a leased session receives a typed `SessionControlled` conflict that the caller can surface to its user; other sessions remain available.

Local processes running as the same OS user share that user's underlying privileges. Rack action permissions govern API calls. Observe additionally requires OS-enforced read-only access to the workspace and write access only to that process session's scratch. The direct filesystem write scope for Workspace and Auto processes remains open; Rack API approval rules do not automatically govern file writes performed directly by a child process. The concrete sandbox mechanism and supported-platform matrix remain open; the design must not treat API scope alone as filesystem enforcement.

## Lifecycle and persistence

- A workspace owns stable pane slots. Every launched shell or agent gets a new `ProcessSession` with a PTY and terminal state; relaunch preserves `PaneId` and mints a new `SessionId`. Permission profile and scratch/artifact directories attach to that process session.
- Persist workspace metadata and `SplitNode` layout independently of terminal sessions using atomic JSON (`fsync` file, `rename`, `fsync` dir) with corruption quarantine in Milestone 1. Desktop or CLI exits detach clients while the service continues draining PTYs. A full daemon restart restores layout and marks interrupted sessions `EndedOnRestart`; terminal output and scrollback are not persisted to disk.
- Closing a running pane ends its managed process group and reaps its child. After an abrupt service crash, cleanup depends on platform supervision. Verify orderly shutdown and crash recovery separately on each supported platform.
- Return per-item results (`BatchResult<T>`) for batch operations. Carry a `RequestId` + `MutationOrigin` receipt guard for retryable mutations so a lost response does not start duplicate panes or duplicate task assignments.
- Serialize task writes through the core, with `expect` revision checks, immutable UIDs, and atomic assignment claims with `SessionId`-linked lease expiry. After reviewing Taskview (no license file present; clean-room behavioral reference only), the proposed Milestone 3 store is per-workspace transactional SQLite (WAL) with optional deterministic Markdown export.

## Orchestrator and integrations

Use typed application actions for orchestration. Repository text, task descriptions, provider responses, and terminal output can inform plans. The core derives authority from the caller, workspace role, process permission profile, and any required user approval. Under the Workspace profile, preview agent launches, command execution, and bulk assignment, and request specific approval for destructive actions. Auto approves every action authorized within the caller's workspace scope, including destructive actions; Observe permits reads and denies writes. None of these profiles grant authority outside the caller's workspace scope.

Store provider credentials in the host's credential store when supported. Keep them out of child process environments, CLI output, and logs. Start with OpenRouter and gate ChatGPT sign-in on a supported, documented integration path. Prefer agent-provided structured events for semantic states such as waiting for approval. Base generic terminal status on process state and surface richer status only when an adapter can substantiate it.

Use internal module interfaces from the start. Publish a plugin contract after built-in modules have exercised the action and event model. Evaluate CodeMirror against a native editor using focus, IME, accessibility, shortcut routing, and LSP behavior. Track adoption decisions in [integration research](docs/integration-research.md).

## Process permission profiles, scratch, and artifacts

- Until the user chooses a global profile in Settings, prompt when each shell or agent process is launched. A global selection applies to later launches and suppresses those prompts. Per-launch override semantics remain undecided.
- **Observe** allows read-only Rack actions and read-only workspace access, with process writes restricted to the assigned scratch. **Workspace** permits workspace-changing Rack actions with normal approvals. **Auto** automatically approves authorized Rack actions within the process's workspace scope, including destructive actions. Advanced action groups are read state, terminal input, pane/process management, workspace changes, integrations/settings, and bulk/destructive actions.
- Each process session receives a persistent scratch area outside the workspace, containing `work/` and `artifacts/`. Temporary files do not enter the library. The app-wide library accepts an artifact only after an explicit publish/completion signal. File-change notifications update the library promptly, with periodic folder reconciliation (initial cadence 30–60 seconds) to recover missed notifications. `rack artifact publish <path>` validates the source session and path, then records an immutable version. Hashes can support post-publication integrity or deduplication, not authorization. The exact immutable storage layout is open.
- Within a run, the same relative artifact path identifies the same logical artifact and republishing creates a new version. A same-named artifact in a later run gets a new ArtifactId unless one is explicitly reused. Text artifacts expose diffs; binary artifacts expose version metadata and previews where supported. Rack versions artifacts without requiring a Git repository.

## Remote readiness and control leases

Keep the action protocol and device identity transport-neutral so a future phone client can connect to the daemon over a direct SSH connection/tunnel, LAN, or Tailscale VPN. Rack does not host a relay or embed an SSH server. Exact listener/gateway placement, pairing flow, and invitation UI are open follow-up design tasks.

Pair devices to the same owner first, with short-lived code/QR pairing and revocable per-device identities. Leave room for future workspace roles: Owner (full access including device/role management), Collaborator (workspace actions without device/role management), and Observer (workspace state, terminal output, and artifact reads). These roles and mobile UI are future architecture support, not initial implementation scope.

One human client may hold a `TerminalControlLease` per `ProcessSession`, while multiple clients can observe. The holder may hand off control and the workspace owner may revoke it. Disconnect releases the lease. A lease is session-scoped, so it does not block another session or workspace.

## Terminal prototype

Claude Opus 5.6 and Antigravity Gemini Neon 4 agreed on starting with a local core service, a terminal grid, and CLI parity. Opus favored putting terminal state in the service for reattachment and headless access. Neon initially favored retaining emulation in the desktop to keep terminal state updates off the IPC path. The prototype will test both placements.

Use the same service-owned PTY implementation and GPUI renderer for both paths. Path A is the target: Libghostty runs headlessly and sends structured terminal state updates to GPUI. Path B keeps the desktop VT and reconstructs terminal state from bounded replay after reconnecting; retain it as fallback if Path A fails the gates below.

The initial budgets are: four idle panes keypress-to-frame p95 <= 16 ms; under a one-pane flood, sibling keypress p95 <= 25 ms, control RPC p99 <= 10 ms, frame p99 <= 16.6 ms, and Path A IPC <= 15 MiB/s; combined daemon/desktop <= 32 MiB per pane with 10,000 scrollback rows; a 100-step resize storm has zero crashes/deadlocks and settles <= 100 ms; detach/reattach has a 100% match for viewport, cursor, modes, and retained scrollback; and headless reads are accurate. Exercise IME, alternate-screen applications, and wide/Unicode text as well. These are acceptance targets awaiting measured evidence. Keep Path B available as fallback only if it meets the required reconnect behavior when Path A fails a gate.

## Proposed implementation order

1. Prototype GPUI, Libghostty, and a service-owned PTY. Validate input, resize, output load, screen reattachment, and process cleanup on the first target platform.
2. Deliver the terminal workspace and companion CLI, including basic installed-agent discovery and launch.
3. Review Taskview, then deliver shared tasks, kanban, notes, and assignment.
4. Add OpenRouter-backed orchestration with typed prompts, action previews, and workspace-scoped permissions. Evaluate dictation and ChatGPT sign-in separately.
5. Prototype the editor and language servers, then use experience from the built-in modules to design an external plugin contract.
