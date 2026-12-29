# Rack ADE Rust core design

This document captures the detailed Rust core, IPC, PTY, terminal engine, and persistence design synthesized from our architecture review and cross-component design debate. It refines [ARCHITECTURE.md](../ARCHITECTURE.md) and stays aligned with [SPEC.md](../SPEC.md).

> **Status:** Design-phase specification. No `Cargo.toml` or application code exists yet. Path A is the terminal target and Path B is its fallback; the initial performance budgets below are acceptance gates whose evidence must be recorded during Phase 0 (`R-01`–`R-09`). Upstream crate versions and exact C header signatures still require spike verification before being locked into `Cargo.toml` and recorded in [ACKNOWLEDGMENTS.md](../ACKNOWLEDGMENTS.md).

---

## 1. Workspace layout and crate boundaries

Start Phase 0 with the smallest slice needed to validate the terminal boundary (`rack-protocol`, `rack-pty`, `rack-vt`, `rack-ipc`, `rack-daemon`, `rack-desktop`). Promote to the full acyclic workspace below once the dual-path prototype benchmark (`R-09`) concludes:

```text
Cargo.toml                    # Workspace manifest, shared deps, lints, dev/release profiles
crates/
  rack-protocol/              # Pure types, IDs, commands, events, errors, wire terminal/input structs
  rack-ipc/                   # 8-byte framing, size caps, JSON/postcard codecs, UDS/peercred, auto-spawn
  rack-core/                  # Pure workspace/pane/session state, receipts, WorkspaceActor, JSON store
  rack-pty/                   # PtyBackend trait, PGID spawn, env scrubbing, escalation, reader threads
  rack-vt/                    # TerminalEngine trait, libghostty-vt FFI adapter, !Send VtWorker
  rack-daemon/                # Local per-user service binary (uses rack-ipc/server-tokio)
  rack-cli/                   # Companion `rack` CLI binary (Tokio-free, sync UDS)
  rack-desktop/               # Thin GPUI frontend binary (Tokio-free; see gpui-hydration-design.md)
  rack-theme/                 # Minimal shared design tokens for GPUI (no runtime parser in M1)

  # Optional milestone crates (kept strictly off the terminal hot path)
  rack-agents/                # Local coding agent discovery & argv launch builders (Milestone 1+)
  rack-tasks/                 # Clean-room task/kanban/note reducer, leases, SQLite store (Milestone 3)
  rack-orchestrator/          # Optional OpenRouter client & plan builder (Milestone 4)
  rack-editor/                # Future editor buffers & LSP client (Milestone 5)

xtask/                        # Checks: ACKNOWLEDGMENTS vs Cargo.lock, Markdown links, no-tokio audit
```

### Strict acyclic dependency rules

- **`rack-protocol` has zero I/O, zero FFI, and zero async runtime dependencies** (`serde` and `bitflags` only).
- **`rack-ipc` defaults to runtime-free (`std`)** — synchronous `std::os::unix::net::UnixStream` client, framing header, codecs, `peer_cred` helper, and `flock(2)` daemon launcher. Async Tokio listener/stream support lives strictly behind the opt-in **`server-tokio`** feature enabled only by `rack-daemon`. Both `rack-cli` and `rack-desktop` remain **Tokio-free** (audited by `xtask`).
- **No FFI leakage:** `libghostty-vt` / `ghostty-vt-sys` types exist only inside `crates/rack-vt/src/ghostty/`. Neither `rack-protocol` nor `rack-core` may depend on `rack-vt` or `rack-pty`.
- **Optional modules stay outside terminal hot paths:** `rack-pty` and `rack-vt` never depend on `rack-tasks`, `rack-agents`, `rack-orchestrator`, or `rack-editor`. `rack-orchestrator` operates strictly as a client over `rack-ipc` using the same typed actions as `rack-cli` and `rack-desktop`.
- **Workspace lints:** Set `unsafe_code = "forbid"` at the workspace root; relax only inside `rack-vt` (FFI seam) and `rack-ipc`/`rack-pty` where direct OS calls require it, paired with `#![deny(unsafe_op_in_unsafe_fn)]` and `// SAFETY:` comments per [CONTRIBUTING.md](../CONTRIBUTING.md).

---

## 2. Authoritative core state machine

### 2.1 Distinct typed identifiers and canonical terminology

All IDs are strongly typed newtypes in `rack-protocol` so distinct entities cannot be mixed at compile time:

| Concept | Type / Field | Representation & Lifetime |
| --- | --- | --- |
| Daemon instance | `DaemonEpoch` | UUIDv4 generated on every daemon start. Clients detect restarts unambiguously. |
| Persisted store | `StoreId` | UUIDv4 stored with workspace state; changes on store reset or backup restore. |
| Workspace | `WorkspaceId` | UUIDv7 internally, prefixed display string `w_<id>` (CLI supports unique-prefix match). |
| Pane slot | `PaneId` | UUIDv7 internally, prefixed `p_<id>`. Survives process exit and relaunch. |
| Process execution | `SessionId` | UUIDv7 internally, prefixed `s_<id>`. Every relaunch allocates a new `SessionId`. |
| Task / Note | `TaskId` / `NoteId` + `TaskUid` / `NoteUid` | Human workspace-scoped key (`T-12`, `N-3`) paired with immutable UUIDv7 UID for rollback safety. |
| Idempotency key | `RequestId` | Client-generated UUIDv7 / opaque string (max 100 bytes). |
| Client connection | `ClientId` | Daemon-assigned UUIDv4 during IPC handshake. |
| Stream pairing | `StreamToken` | 128-bit CSPRNG, single-use, 5 s TTL. |
| Actor attribution | `ActorId` | `User`, `Client { client_id, label }`, `Agent { pane_id, session_id, tool, name }`, `Orchestrator { run_id }`. |
| Device identity | `DeviceId` | Revocable identity for a paired remote client; transport-independent. |
| Terminal control | `TerminalControlLeaseId` | Lease scoped to one `SessionId`, held by at most one human client at a time. |
| Published artifact | `ArtifactId` / `ArtifactVersionId` | Stable logical artifact identity and immutable published version identity. |
| Control sequence | `workspace_seq: u64` | Monotonic per workspace (starts at 1; 0 = empty). |
| Terminal sequence | `pane_seq: u64` | Monotonic per `SessionId` (resets to 1 on relaunch). |
| Resize generation | `resize_epoch: u64` / `frame_epoch: u64` | Monotonic per `SessionId`, **assigned solely by `WorkspaceActor`**. |
| Scrollback generation | `scrollback_gen: u64` | Bumped on resize reflow so clients invalidate cached scrollback pages cleanly. |

`ProcessState` transitions: `Starting` -> `Running { pid, started_at }` -> `Closing` -> `Exited { code, signal, finished_at }`, or `Starting` -> `FailedToLaunch { error }`, or (on restart) `EndedOnRestart { reason }`.

### 2.2 Per-workspace serialized write actor

- **`DaemonRegistry`** holds only a short-lived map of `WorkspaceId -> WorkspaceHandle` (touched only on open/close/lookup).
- **One `WorkspaceActor` per open workspace** owns mutable `WorkspaceState` (persisted `SplitNode` layout tree, pane metadata, active sessions, optional tasks/notes state, `workspace_seq`, bounded receipt log, and event replay ring).
- The workspace owns stable pane slots; each shell or agent launch creates a `ProcessSession` with a new `SessionId`, PTY, and terminal state. Relaunch preserves the `PaneId`. Process permission profile and scratch/artifact directory are associated with that session.
- **Bounded command queue** (`mpsc`, e.g., capacity 256): saturation returns `ActionError::Busy` rather than growing memory unboundedly.
- **Lock-free read snapshots:** After each mutation, the actor publishes `Arc<WorkspaceSnapshot>` via a `watch` channel so read queries (`ListPanes`, `GetWorkspace`, `ListTasks`) never block writes or PTY I/O.
- **Hot-path isolation:** PTY spawn/signal/resize and disk `fsync` run outside the actor's blocking path, reconciling completion events through its inbox. Each process session has isolated PTY/VT workers and bounded input queues. A slow disk, terminal flood, or stubborn process must not stall control RPCs or other sessions.

### 2.3 Snapshot + delta subscriptions and `seq`-gap recovery

Each `WorkspaceActor` retains a bounded event replay ring (e.g., 512 events or 4 MiB, whichever hits first).

1. **Fresh subscribe or `DaemonEpoch`/`StoreId` mismatch:** Emit `WorkspaceEvent::Snapshot { daemon_epoch, store_id, workspace_seq, state }`, then stream deltas starting at `workspace_seq + 1`.
2. **Valid catch-up (`last_seq` in ring):** Replay `(last_seq + 1)..=current_seq`, then switch to live delivery.
3. **Gap or slow subscriber:** When `last_seq` falls behind the ring oldest entry or a subscriber's bounded control queue (`128` items) fills, emit `ResyncRequired` / fresh `Snapshot` rather than blocking the actor or buffering unbounded memory.

### 2.4 Idempotency receipts and rollback / stale-target guards

Adapting Taskview's concurrency model into clean-room Rust, every retryable mutation carries `MutationOrigin { request_id, store_id, daemon_epoch, since_seq, targets: Vec<TargetGuard { id, uid }> }`.

Each workspace maintains a bounded receipt ring (`K = 512`, `VecDeque` + `HashMap` index) storing compact `ReceiptSummary` values (including created IDs so retrying a lost `CreatePane`/`CreateTask` returns the exact original ID) and `forgotten_seq: u64`.

Checks inside `WorkspaceActor` before executing any mutation:
1. `origin.store_id != state.store_id` -> reject (`Conflict::StoreReplaced`).
2. `origin.daemon_epoch != daemon_epoch && origin.since_seq > loaded_seq` -> reject (`Conflict::StoreRolledBack`).
3. Any `TargetGuard` whose display ID exists with a different immutable `uid` -> reject (`Conflict::TargetIdentityMismatch`).
4. `request_id` present in receipt ring -> return cached `ReceiptSummary` (`replayed: true`, zero side effect).
5. `origin.since_seq < state.forgotten_seq` -> reject (`Conflict::IdempotencyWindowExpired`; caller must refresh first).
6. Otherwise apply op, append receipt, advance `forgotten_seq` when evicting.

### 2.5 Per-item batch results

Multi-item operations (launching multiple agents, assigning `T-47`–`T-51`, archiving multiple tasks) return `BatchResult<T>` containing `BatchItemResult<T>` per item (`index`, `target`, deterministic child `request_id`, `outcome: Result<T, ActionError>`, `retryable`). A failed item never hides successful items and can be retried independently. `rack` CLI exits nonzero when any item fails while still printing the full JSON `BatchResult`.

### 2.6 Process permissions and launch policy

Permission profiles apply to every launched shell and agent. If no app-wide profile has been selected, the client prompts for a profile on each new process launch. After the user selects a global profile in Settings, new launches inherit it and no longer prompt. Whether a one-launch choice can override that global setting remains open.

Accepted profiles:

- **Observe:** permits read-only Rack actions, enforces read-only access to workspace contents, and permits process writes only inside that session's scratch area.
- **Workspace:** permits workspace-changing Rack actions subject to normal approvals.
- **Auto:** automatically approves authorized Rack actions in its workspace scope, including destructive actions.

The advanced action groups are read state, terminal input, pane/process management, workspace changes, integrations/settings, and bulk/destructive actions. Rack action authorization and operating-system file isolation are separate layers. API checks alone cannot enforce Observe's workspace read-only boundary. Under Observe, direct process writes are confined to the assigned per-session scratch area. Direct filesystem write scope for Workspace and Auto processes remains open; their Rack action approval policy does not automatically intercept writes from child tools. The OS sandbox API and supported-platform implementation remain open.

### 2.7 Terminal input ordering and control leases

Desktop clients send semantic key events, finalized text commits, paste text, and mouse events. The daemon's active terminal engine resolves mode-dependent key encoding and sanitizes bracketed paste. IME preedit remains local until committed.

Agent and CLI input is a discrete, source-attributed `TerminalInputTransaction`, serialized per `SessionId`; it does not grant sustained keyboard or mouse control. A human client may hold a `TerminalControlLease` for a session, with multiple other clients observing. Input from an agent or CLI to a leased session returns a structured `SessionControlled` conflict so the caller can notify its user. Other sessions remain independently available. The human holder may hand off the lease, the workspace owner may revoke it, and disconnect releases it.

---

## 3. Local IPC transport and wire contract

### 3.1 Security and runtime directories

- **Primary transport (Linux/macOS):** Unix domain socket (`AF_UNIX`, `SOCK_STREAM`).
  - Runtime dir: `$XDG_RUNTIME_DIR/rack/` on Linux (fallback `~/.local/state/rack/run/`); verify socket path length stays under `SUN_LEN` (108 B Linux, 104 B macOS).
  - Create dir with mode `0700` (verify owner matches `geteuid()`, refuse symlinks/world-writable dirs); bind socket with mode `0600`.
  - Verify peer identity via `SO_PEERCRED` on Linux (`getpeereid` / `LOCAL_PEERCRED` on macOS) requiring `uid == geteuid()`.
- **Portable trait:** `LocalTransport` / `PeerIdentity` in `rack-ipc` allows adding Windows Named Pipes with user-only DACL later without touching core, CLI, or desktop logic.
- **Same-user privilege note:** OS peer credentials prove same-user access; `workspace_scope` in the handshake enforces API-level scoping for CLI and orchestrator automation.

### 3.2 Two Unix socket connections, dual codec, and `StreamToken` pairing

Even with userspace priority queues, multiplexing bulk PTY output and RPCs on one fd risks kernel send-buffer head-of-line blocking. Rack uses **two dedicated Unix socket connections** (both polled by a single `polling` I/O thread in `rack-desktop`):

| Connection | Codec | Client -> Server | Server -> Client | Flow Control |
| --- | --- | --- | --- | --- |
| **`Control`** | Length-prefixed UTF-8 **JSON** (cap **1 MiB**) | `ClientHello`, workspace/pane/session/task RPCs, `ResizePane`, `Ping` | `ServerHello { stream_token, ... }`, `ActionResult`, `WorkspaceEvent`, `PaneResized`, `Pong` | Bounded subscriber queue (128); overflow triggers `ResyncRequired` |
| **`TerminalStream`** | Length-prefixed **`postcard`** (caps: **64 KiB** PTY, **512 KiB** `ScrollbackPage`, **4 MiB** `TerminalSnapshot`) | `StreamHello { stream_token }`, `SubscribePane`, `GrantCredit`, `SemanticKeyEvent`, `CommitText`, `PasteText`, `MouseEvent`, `GetScrollbackRange` | `TerminalSnapshot`, `TerminalDelta`, `ScrollbackPage`, `StreamError` | Per-pane credit window (Path A: e.g., 2 frames/pane) + round-robin fairness; `ScrollbackPage` lower priority than live deltas |

- **Why input rides `TerminalStream` client->server:** Unix sockets are full-duplex, so a server->client PTY flood cannot block client->server keystrokes. `Control` stays pure human-inspectable JSON, and `TerminalStream` avoids JSON overhead on typing/mouse events while the client I/O thread prioritizes `GrantCredit`, `SemanticKeyEvent`, `CommitText`, and `PasteText` ahead of `MouseMove` and `GetScrollbackRange`.
- **Pairing security:** Both sockets verify `SO_PEERCRED`. `ServerHello` on `Control` returns a single-use, 128-bit CSPRNG `StreamToken` (5 s TTL, constant-time compare, bound to `ClientId` + `workspace_scope`). `TerminalStream` must present it in `StreamHello` before any stream traffic is accepted.
- **8-byte LE frame header:** `length: u32 LE | lane: u8 | flags: u8 | version: u16 LE`. Hard per-lane caps are enforced **before** allocating payload buffers.

### 3.3 Handshake and daemon auto-spawn policy

- `ClientHello` / `ServerHello` negotiate `protocol_major` (exact match), `protocol_minor` (additive), `capabilities`, `daemon_epoch`, `client_id`, `max_*_frame_bytes`, and `terminal_mode` (`HeadlessVtDeltas` | `RawPtyReplay`). Incompatible major version closes cleanly with an actionable error.
- **Auto-spawn policy (Milestone 1):**
  - **`rack-desktop`** auto-spawns `rack-daemon` safely using the shared `flock(2)` helper in `rack-ipc` (acquire `spawn.lock`, re-check socket to avoid races, spawn detached, poll connect up to 3 s). Never replaces an incompatible running daemon.
  - **`rack-cli`** defaults to **fail-fast** with an actionable error (`"rack-daemon is not running. Run 'rack daemon start' or pass --autostart."`) so scripts/CI never spawn surprise daemons; `--autostart` shares the same `flock(2)` helper. `rack daemon stop` never auto-starts.

---

## 4. Shared terminal wire contract (`rack-protocol`)

All wire cell/row data uses **run-length encoded `WireCellRun` + row-local `graphemes` and `links`** so daemon-internal arena indices never leak onto the wire and scrolling off a row frees memory immediately:

```rust
#[repr(transparent)]
#[derive(Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
pub struct PackedColor(pub u32); // 0x00=Default, 0x01=Indexed(0..=255), 0x02=Rgb(r,g,b)

// CellFlags (u16): BOLD, ITALIC, DIM, INVERSE, HIDDEN, BLINK, STRIKETHROUGH,
//                  WIDE_HEAD, WIDE_CONTINUATION, HAS_HYPERLINK, bits 10..=12 UnderlineStyle

pub struct WireCellRun {
    pub fg: PackedColor,
    pub bg: PackedColor,
    pub flags: CellFlags,
    pub cell_count: u16,
    pub underline_color: Option<PackedColor>,
    pub link_idx: u16,                // 0 = none, 1.. = 1-based index into WireRow.links
    pub text: String,                 // scalar UTF-8 fast path (empty for WIDE_CONTINUATION)
}

pub struct WireGrapheme { pub col: u16, pub text: String }
pub struct WireLinkRef  { pub id: u32, pub uri: Option<String> }

pub struct WireRow {
    pub row: u16,                     // viewport row or relative offset in ScrollbackPage
    pub wrapped: bool,
    pub is_ascii: bool,
    pub runs: Vec<WireCellRun>,
    pub graphemes: Vec<WireGrapheme>, // empty for 99.9% of rows
    pub links: Vec<WireLinkRef>,      // empty for 99.9% of rows
}

pub struct TerminalSnapshot {
    pub pane_id: PaneId, pub session_id: SessionId,
    pub frame_epoch: u64, pub pane_seq: u64,
    pub cols: u16, pub rows: u16,
    pub scrollback_base: u64, pub scrollback_gen: u64,
    pub total_scrollback_rows: u64, pub viewport_offset: u64,
    pub cursor: CursorState, pub modes: TerminalModeFlags, pub kitty_kb_flags: u8,
    pub palette_override: Option<Vec<(u8, [u8; 3])>>,
    pub rows_data: Vec<WireRow>,
}

pub struct TerminalDelta {
    pub pane_id: PaneId, pub session_id: SessionId,
    pub frame_epoch: u64, pub pane_seq: u64,
    pub scrollback_base: u64, pub scrollback_gen: u64,
    pub total_scrollback_rows: u64, pub viewport_offset: u64,
    pub cursor: CursorState, pub modes: TerminalModeFlags, pub kitty_kb_flags: u8,
    pub scroll_hint: Option<i32>,     // +N/-N scroll hint avoids resending full screen
    pub dirty_rows: Vec<WireRow>,
}
```

### Key encoding, paste, scrollback, and resize contracts

- **Daemon-owned `KeyEncoder` (Path A):** Desktop sends `SemanticKeyEvent { pane_id, session_id, action: Press|Repeat|Release, key, mods, consumed_mods, utf8, unshifted_codepoint, composing }`. One one-way UDS hop — zero mode-desync races, full Kitty keyboard protocol support, and no Zig/`libghostty-vt` dependency in `rack-desktop`. **Pitfall:** `ghostty_key_encoder_set_from_terminal()` resets `option_as_alt` to default (`FALSE`), so the daemon must explicitly re-apply it after syncing from the terminal (*verify exact enum name during `R-07`*).
- **IME commits & paste:** Uncommitted IME preedit stays local on the desktop. Finalized text sends `CommitText { pane_id, session_id, text }`. Clipboard paste sends `PasteText { pane_id, session_id, text }` (chunked in 32 KiB slices if > 64 KiB); the daemon checks authoritative `BRACKETED_PASTE` mode, strips embedded `\x1b[201~` breakout sequences, and wraps in `\x1b[200~...\x1b[201~` when active.
- **Scrollback paging:** `GetScrollbackRange { request_id, pane_id, session_id, start_abs_row, count (<= 128) }` -> `ScrollbackPage` over `TerminalStream`. Uses monotonic `scrollback_base` (incremented on eviction) and `scrollback_gen` (bumped on resize reflow). Returns `alt_screen: true` immediately when `ALT_SCREEN` is active.
- **Resize-epoch handshake:** Client sends `ResizePane { request_id, pane_id, cols, rows, cell_w_px, cell_h_px, client_resize_seq }`. `WorkspaceActor` validates bounds (`cols: 2..=1000`, `rows: 1..=500`), increments daemon-owned `resize_epoch = E`, replies `ResizeAck`, broadcasts `PaneResized`, and forwards `ResizeCmd` to `PtySupervisor` (`TIOCSWINSZ`) and `VtWorker`. After `engine.resize()`, `VtWorker` emits a `TerminalSnapshot` stamped `frame_epoch = E` (with bumped `scrollback_gen`).

---

## 5. PTY and process lifecycle (`rack-pty`)

- **Backend trait:** `PtyBackend` defaults to **`portable-pty`** (MIT, cross-platform path to macOS and Windows ConPTY) plus a small Unix `killpg` helper (`rustix`) for reliable process-group signal escalation. Swap to direct `rustix` only if the Linux spike hits `portable-pty` quirks.
- **Safe spawning & env hygiene:** Spawn exact `(program, args)` (`execvp` semantics — no implicit shell interpolation). Validate `cwd` exists and is accessible before allocating a PTY. Create a new session (`setsid`) so `pgid == child_pid`. Build child env from a scrubbed copy explicitly stripping provider credentials (`OPENROUTER_API_KEY`, `RACK_ORCHESTRATOR_*`, etc.). Set `TERM=xterm-256color` (switch to `xterm-ghostty` only after verifying terminfo), `COLORTERM=truecolor`, `TERM_PROGRAM=rack`, and non-secret `RACK_WORKSPACE_ID` / `RACK_PANE_ID` / `RACK_SESSION_ID`.
- **Orderly close & reaping:** Mark `Closing` -> `SIGTERM` to `-pgid` -> configurable grace (default 3 s) -> `SIGKILL` to `-pgid` if alive -> always `waitpid` (zero zombies). Relaunch keeps `PaneId` and mints a new `SessionId`.
- **Crash recovery (M1):** Rely on kernel PTY master closure (`SIGHUP` for interactive apps) rather than unconditional `PR_SET_PDEATHSIG(SIGKILL)`. Persist workspace/layout metadata and enough process identity to mark prior sessions `EndedOnRestart`; do not persist terminal output or scrollback. Offer explicit stale-PG cleanup only after matching PID + process start time.
- **Backpressure:** Dedicated blocking reader thread per PTY (16–64 KiB buffer) writing to a bounded channel (e.g., 64 chunks = max 4 MiB). Never drop arbitrary bytes mid-stream (corrupts CSI/OSC/UTF-8 state); apply PTY backpressure or coalesce render frames.

---

## 6. Terminal emulation boundary (`rack-vt` & `libghostty-vt`)

- **Upstream facts (verify exact release tag/crates during `R-07`):** `libghostty-vt` (MIT; transitive `simdutf`, Google `highway`, `wuffs` — verify exact versions/licenses before adopting) provides a stable C ABI (`1.0+`) covering `Terminal`, `RenderState` dirty-row iterators, `KeyEncoder` (legacy + Kitty), and `grid_ref` reads. Building from source strictly requires the exact pinned **Zig** version (`0.17.x` reported for recent releases); Linux has no official upstream prebuilt tarball (use distro package via `pkg-config` or build from source with `-deps.tar.gz`).
- **Host baseline note:** Current dev machine has `rustc`/`cargo` `1.100.1` via `rustup`/`mise`, and neither `zig` nor system `libghostty-vt` installed yet.
- **`!Send` / `!Sync` actor design:** Because `libghostty-vt` handles are not thread-safe, `VtWorker` owns each `TerminalEngine` instance on a dedicated OS thread (1 thread/pane in M1; shard pool of `min(num_cpus, 4)` threads if pane count grows large later). `VtWorker` drains incoming PTY byte chunks up to a 4–8 ms / 128 KiB budget before extracting one coalesced `TerminalDelta`.
- **Scrollback read caveat:** Untracked `GhosttyGridRef` handles invalidate on the next `vt_write`/`resize`, so `VtWorker` copies up to 128 rows synchronously between writes. Verify exact `ghostty_grid_ref_row` C signatures during `R-08`; fallback inside `VtWorker` is a bounded ring of scroll-off `WireRow`s.
- **Escape hatch:** Keep **`alacritty_terminal`** (pure Rust, Apache-2.0) documented strictly as a fallback behind `TerminalEngine` if `libghostty-vt` fails the Phase 0 spike. Provide a `stub` feature in `rack-vt` for CI/unit tests without Zig.

### Path A target and Path B fallback benchmark (`R-09`)

Compare **Path A** (service-side headless VT sending `postcard` dirty-row deltas) against **Path B** (desktop-side VT receiving raw PTY bytes + 2 MiB replay ring) using the same `rack-pty` and GPUI `TerminalElement`:

| Workload | Metric | Initial Pass Budget |
| --- | --- | --- |
| W1: 4 panes idle + typing | Keypress-to-frame p95 | <= 16 ms |
| W2: 1 pane flood (`yes`/`cat 50MB`) + typing in pane 2 | Sibling keypress p95 / Control RPC p99 / Frame time p99 / Path A IPC BW | <= 25 ms / <= 10 ms / <= 16.6 ms / <= 15 MiB/s |
| W3: 100-step resize storm (`htop`/`vim`) | Crashes, deadlocks, settle time | 0 crashes, 0 deadlocks, converges <= 100 ms |
| W4: Alt-screen TUIs (`htop`, `vim`) | Mouse, bracketed paste, Kitty kbd, colors | Clean rendering & input |
| W5: IME + Unicode + 100 KiB paste | CJK/emoji, wide chars, grapheme placement | Accurate placement, no breakout |
| W6: Mid-output desktop detach & reattach | Viewport cells, cursor, active modes, scrollback | 100% match |
| W7: Headless `rack pane read` (no desktop) | Plain text + cursor + exit status | Accurate without GUI |

Also measure combined daemon + desktop RSS per pane (target <= 32 MiB/pane with 10k scrollback). Path A is the target and must meet these budgets, support accurate headless reads, and produce a 100% state match after detach/reattach before implementation is locked. Path B remains the fallback if Path A fails a gate and bounded replay meets reconnect requirements. These are accepted initial targets, not measured results.

---

## 7. Persistence and Paseo Taskview takeaways

### Milestone 1: Atomic JSON workspace metadata

- Store under `~/.local/state/rack/workspaces/<workspace-id>/workspace.json` + global `index.json` (`0700` dir, `0600` file).
- Atomic write sequence: same-dir temp file (`O_CREAT | O_EXCL`, `0600`) -> write -> `file.sync_all()` -> `rename()` -> `dir.sync_all()`.
- Single-instance daemon guard: persistent `daemon.lock` (never unlinked, `realpath` parent) locked with **`flock(2)`**.
- Corruption quarantine: copy invalid file to `.corrupt-<timestamp>` (`0600`), start clean with a persistent dismissible `notice`. Refuse to overwrite unreadable (`EACCES`) files.

### Paseo Taskview review (`/home/josh/Projects/paseoplugins/taskview`)

> **License finding:** No `LICENSE` file exists in `/home/josh/Projects/paseoplugins/taskview`, and neither `package.json` nor `paseo-plugin.json` declares a license. Treat Taskview strictly as a **behavioral/conceptual reference** — write clean-room Rust code without copying source or verbatim schemas unless the author grants a compatible license.

- **Patterns to adopt (clean-room):** pure op reducer, `former_ids` + retired IDs, `expect` optimistic preconditions, delta list ops (`add_labels`/`remove_labels`, `add_blockers`/`remove_blockers`), anchor-based ordering (`before_id`/`after_id`), bounded `applied` receipts + `forgotten_seq`, rollback & stale-target guards, blocker DAG cycle detection, `completed_from` reopen memory, corruption quarantine + dismissible `notice`, note `append`, non-destructive backup before size compaction.
- **Changes for Rack ADE:** per-workspace scoping (not one global host board), immutable `TaskUid`/`NoteUid` (stronger than `createdAt` string checks), `ReceiptSummary` return on replay, dedicated atomic `TaskClaim`/`ReleaseClaim`/`RenewClaim` ops with lease TTL tied to `SessionId` liveness, optional `task_id` association on notes, optional `paths_hint` for overlap warnings on batch orchestration (`T-47`–`T-51`), and **per-workspace transactional SQLite (WAL)** for Milestone 3 (with `BEGIN IMMEDIATE` atomic commits of state + `seq` + receipts + leases) plus optional deterministic Markdown export (`rack task export`).

## 8. CLI action surface

`rack` is the primary automation interface for users and agents. Every meaningful app read and action across terminal, tasks, orchestration, editor, integrations, and settings goes through the same typed core action protocol used by the desktop. Keep the CLI output contract stable: machine-readable `--json`, stable exit codes, and structured errors. The CLI follows the same caller authorization and approval policy as desktop; it does not automate the GUI with keystrokes. A pure view operation may remain client-local when it does not mutate or read application state.

Terminal input is sent as discrete, source-attributed `TerminalInputTransaction` actions and is ordered per `SessionId`. The CLI does not take a sustained terminal control lease. When a human holds the session lease, the daemon returns a typed `SessionControlled` error. Artifact publication is exposed through the provisional command form `rack artifact publish <path>`.

## 9. Scratch and artifact lifecycle

Each `ProcessSession` owns a persistent scratch area outside the workspace. Process writes are confined to that assigned area. The run has separate `work/` and `artifacts/` subdirectories; intermediate files in `work/` never enter the artifact library. The session and scratch remain available after process exit until the user cleans them up; no automatic retention interval has been chosen.

An artifact becomes visible only after an explicit completion signal from `rack artifact publish <path>` or an equivalent typed action. The daemon validates the calling process identity and canonicalized source path under that session's `artifacts/` directory. It then creates an immutable `ArtifactVersion` in an app-wide Rack artifact store. The precise on-disk store layout remains open. File-change notifications update the library promptly, and a periodic 30–60 second folder reconciliation recovers missed notifications; seeing a changed file alone does not publish it.

Within one process run, a relative artifact path maps to one logical `ArtifactId`; publishing it again creates another immutable version. A matching filename in another run gets a new `ArtifactId` unless the caller explicitly names an existing ID. Text versions expose a diff. Binary versions expose metadata and previews when supported. Rack's store is a lightweight versioning system and is not a Git repository. Hashes may be used for deduplication or post-publication integrity, never as write authorization.

## 10. Remote transport and shared-access model

The core action protocol and device identity remain transport-neutral. Later clients may connect to the self-hosted daemon over a direct SSH connection/tunnel, LAN, or Tailscale VPN. There is no hosted relay and no embedded Rack SSH server. The exact listener/gateway placement, pairing flow, and collaborator invitation UI are open tasks. A phone client is future work; its requirements inform the protocol now, but no phone UI is in the initial implementation.

Device pairing initially creates another device for the same owner, using a short-lived code, QR code, or both. The owner can revoke a device identity. Leave a future per-workspace grant model for **Owner** (all actions, including device/role management), **Collaborator** (workspace actions, without device/role management), and **Observer** (reads workspace state, terminal output, and artifacts). These future roles do not imply multiplayer is implemented now.

One human client holds a `TerminalControlLease` per `SessionId`; additional clients may observe. The current holder can hand off the lease and the workspace owner can revoke it. Disconnect releases it. A lease is scoped to its process session and does not prevent the holder from working in another session or workspace.
