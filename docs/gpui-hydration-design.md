# Rack ADE GPUI frontend and hydration design

This document defines the lightweight standalone **GPUI** desktop client (`rack-desktop`), its runtime-free IPC bridge, entity hydration state machine, custom `TerminalElement` renderer, and shared action contract with [rust-core-design.md](rust-core-design.md).

> **Status:** Design-phase specification. No `Cargo.toml` or desktop code exists yet. Upstream crate details, exact GPUI `0.3.x` signatures, and Linux Wayland/IME behavior marked *verify during spike* must be confirmed during Phase 3 (`R-26`–`R-44` in [tasks.md](tasks.md)) and recorded in [ACKNOWLEDGMENTS.md](../ACKNOWLEDGMENTS.md) once adopted.

---

## 1. Lightweight GPUI principles and crate footprint

- **Standalone `gpui` (`0.3.x` track, Apache-2.0):** Pin an exact version/rev; verify official crates.io availability of `gpui_platform` (avoid unofficial repackagings) and explicit Linux `wayland`/`x11` feature flags + `wgpu` backend during `R-26`.
- **Zero heavy component suites in Milestone 1:** Do not pull in `gpui-component` / `gpui-kit`, webview/CEF, HTTP/TLS (`reqwest`), `tokio`, `syntect`/`tree-sitter`, icon fonts, or markdown parsers. Hand-roll a ~120-line `rack-theme` token module (`RackTheme`: surfaces, borders, text, semantic colors, ANSI 16 palette, mono/UI font metrics, spacing) and 4–8 minimal inline SVG/procedural icons.
- **Tokio-free desktop:** `rack-desktop` depends on runtime-free `rack-protocol` and default-feature `rack-ipc` (`std` UDS + codecs), keeping **zero** Tokio crates in `rack-desktop` (enforced by `xtask`).
- **Build hygiene:** Set `opt-level = 2/3` for `gpui`/`taffy`/text shaping deps in `[profile.dev.package]` so debug 4-pane frame pacing stays realistic; use `lto = "thin"`, `codegen-units = 1`, `panic = "abort"`, `strip = "symbols"` in release; recommend `mold`/`lld` on Linux.
- **Linux/Wayland caveats to verify in spike:** multi-seat `wl_seat` input binding on Hyprland/Omarchy, `zwp_text_input_v3` candidate popup positioning under Fcitx5/IBus, physical-pixel snapping (`(v * scale).round() / scale`) for crisp 1px hairlines/cell edges at fractional HiDPI, minimal compositor-friendly chrome, and native Wayland `CLIPBOARD` + `PRIMARY` selection.

---

## 2. Async IPC bridge and backend hydration

### 2.1 One dedicated OS I/O thread polling both sockets

```text
┌──────────────────────────────────────────────────────────────────────┐
│                         rack-desktop process                         │
│                                                                      │
│  ┌─────────────────────────────────┐   ┌──────────────────────────┐  │
│  │  GPUI Foreground (UI) Thread    │   │  IPC I/O Thread (1 OS    │  │
│  │                                 │   │  thread, `polling`,      │  │
│  │  ctrl_tx (bounded: 64) ─────────┼──►│  NO Tokio)               │  │
│  │  input_tx (bounded: 256) ───────┼──►│   ├─ fd 1: Control UDS   │  │
│  │                                 │   │   │   (JSON, <= 1 MiB)   │  │
│  │  cx.spawn drain loop            │   │   └─ fd 2: Stream UDS    │  │
│  │  ◄─ ctrl_rx (bounded: 256) ─────┼───┤       (postcard)         │  │
│  │  ◄─ wake_rx (cap: 1) +          │   │                          │  │
│  │     per-pane coalescing slot    │   │  Priority outbound:      │  │
│  │     Mutex<HashMap<PaneId,       │   │   Credit/Key/Commit/     │  │
│  │       PendingPaneUpdate>>       │   │   Paste > Mouse/Scroll   │  │
│  └─────────────────────────────────┘   └──────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

- **Control lane (`ctrl_rx`):** Ordered workspace snapshots, lifecycle events, `PaneResized`, `ActionResult`. If `ctrl_rx` ever saturates, transition `Live -> Rehydrating` rather than silently dropping events.
- **Terminal stream coalescing slot:** If Pane 0 emits 500 deltas while GPUI renders 1 frame, the I/O thread keeps draining the socket, folds Pane 0's dirty rows into its slot, sends a single wake token (`cap: 1`), never blocks, never OOMs, and never delays Panes 1–3 or `ctrl_rx`.
- **Credits:** Client grants `+1` credit per pane when draining its coalesced update (Path A frame budget: e.g., 2 frames/pane in flight).

### 2.2 Normalized `Entity<T>` hierarchy (strict update isolation)

```text
AppConnection (root — NO terminal cell buffers)
 ├── conn_state, daemon_epoch, protocol_version
 ├── pending_requests: HashMap<RequestId, PendingRequest>
 ├── reconnect_attempt, toasts: VecDeque<UiNotice>

WorkspaceEntity (layout & pane metadata — NO cell buffers)
 ├── workspace_id, store_id, root_dir, layout: SplitNode
 ├── optimistic_ratios: HashMap<SplitNodeId, f32>
 ├── pane_meta: HashMap<PaneId, PaneMeta>     // title, cwd, agent, ProcessState, SessionId
 ├── focused_pane, pane_entities: HashMap<PaneId, Entity<PaneEntity>>
 ├── last_workspace_seq: u64
 └── active_overlay: Option<Entity<OverlayHost>> // future Orchestrator / Palette

PaneEntity (per-pane chrome & interaction state)
 ├── pane_id, focus_handle: FocusHandle
 ├── content: PaneContent // Terminal(Entity<TerminalBufferEntity>) — extensible later
 ├── selection, ime_preedit, hover_hyperlink, pending_close, last_bounds
 ├── terminal_control_lease: current human controller + pending handoff state

TerminalBufferEntity (hot terminal state — ONLY entity notified by row deltas!)
 ├── session_id, grid: TerminalGrid (flat Vec<Cell>, 16 B/cell)
 ├── row_meta: Vec<RowMeta> (gen, wrapped, is_ascii)
 ├── row_extras: Vec<Option<Box<RowExtras>>> // grapheme/link/underline-color freed on overwrite!
 ├── link_cache: LruCache<u32, String> (max 1,024 entries, reset on session_id change)
 ├── scrollback: LruCache<PageIdx, Vec<WireRow>> (128 rows/page, max 16 pages)
 ├── scrollback_base, scrollback_gen, total_scrollback_rows, viewport_offset
 ├── cursor, modes, kitty_kb_flags, confirmed_daemon_epoch, last_pane_seq
 └── render_cache: RowShapeCache (ShapedLine per row keyed by generation)
```

**Isolation guarantee:** A delta for `PaneId(2)` calls `cx.notify()` **only** on `PaneId(2)`'s `TerminalBufferEntity`. `WorkspaceEntity`, the split tree, status bar, and sibling panes incur **zero** re-renders. OSC 0/2 title and OSC 7 cwd updates to `WorkspaceEntity.pane_meta` are throttled (~4 Hz) and ignored if unchanged.

### 2.3 Hydration and reconnect state machine

`Disconnected -> Connecting -> Handshaking -> HydratingSnapshot -> Live`
- `Handshaking`: `ClientHello`/`ServerHello` (2 s timeout). Major version mismatch transitions to `Incompatible` (no retry storm; actionable upgrade message).
- `HydratingSnapshot`: Subscribe + fetch `WorkspaceSnapshot`; buffer concurrent live deltas and apply only those with `workspace_seq > snapshot_seq`. Fetch visible pane viewports only (zero bulk scrollback push).
- `Live -> Rehydrating`: Triggered on workspace `seq` gap or `ctrl_rx` overflow. Keeps last valid rendered frame visible while swapping in the fresh snapshot (no blank flash).
- **Per-pane delta gap (`pane_seq > last_pane_seq + 1`):** Issues targeted `GetPaneViewport` for that pane only (does not rehydrate the whole workspace).
- **Daemon restart (`daemon_epoch` changed):** Keeps restored layout geometry, clears stale dead buffers, surfaces `ProcessState::EndedOnRestart` distinctly from `Exited` and `FailedToLaunch`, and fails old in-flight `pending_requests` (`LostOnRestart`).
- `Reconnecting`: Exponential backoff with jitter (`100ms -> 250ms -> 500ms -> 1s -> 2s -> 4s`, cap `5s`), reset on `Live`. Manual "Reconnect now" cancels timer immediately.
- **Optimistic vs authoritative updates:**
  - *Optimistic (reversible/visual only):* split-divider ratio preview (`optimistic_ratios`), GPUI focus move, local scrollback offset pan, `pending_close` dimming (keep leaf mounted until `PaneClosed` confirms).
  - *Always wait for server ack:* `OpenWorkspace`, `SplitPane`, `LaunchInPane`, `RestartPane`, bulk actions.

---

## 3. Ultra-lightweight `TerminalElement` rendering

At 4 panes × 120×40 = **19,200 cells**, nested `div()` grids allocate thousands of Taffy layout nodes and cause severe relayout churn. `TerminalElement` implements `gpui::Element` directly — **1 Taffy layout node per pane**.

### Local 16-byte POD cell & zero-leak row extras

```rust
#[repr(C)]
#[derive(Clone, Copy, PartialEq, Eq)]
pub struct Cell {
    /// bit 31 == 0: Unicode scalar fast path.
    /// bit 31 == 1: index into this row's `Option<Box<RowExtras>>` grapheme list.
    pub codepoint_or_sym: u32,
    pub fg: PackedColor,
    pub bg: PackedColor,
    pub flags: CellFlags, // u16 (style + wide flags + 3-bit underline style)
    pub extra_idx: u16,   // 0 = none; 1.. = index into row's sparse extras
}
```

Using `Option<Box<RowExtras>>` per row (instead of a pane-lifetime arena) means overwriting or scrolling off a row frees grapheme/hyperlink/underline-color data immediately — **zero memory leak across long sessions** while 99.9% of rows stay `None`.

### `request_layout` / `prepaint` / `paint` pipeline

1. **`request_layout`:** Fill pane bounds (`relative(1.) × relative(1.)`), zero child nodes.
2. **`prepaint`:**
   - Recompute physical-pixel-snapped `(cell_w, cell_h, baseline)` only on font or DPI change.
   - Check `(visible_cols, visible_rows)` against last reported size and feed the resize debouncer (§4.3).
   - **Per-row `ShapedLine` cache:** Keyed by `(row_meta.gen, palette_epoch, font_epoch, scale_bits, cols, selection_hash)`. Clean rows skip string assembly and `text_system().shape_line(...)` completely (*verify exact GPUI `0.3.x` signature in `R-33`*).
   - Build merged non-default background runs, merged underline/strikethrough segments, selection quads, cursor rect, and optional IME preedit `ShapedLine`.
   - Register `ElementInputHandler` and pointer hitbox.
3. **`paint`:**
   - Pass 1: 1 base background quad (`default_bg`). Default-bg cells emit **0** quads.
   - Pass 2: Horizontally merged non-default background quads (typically 0–12 quads/row instead of 120).
   - Pass 3: Selection overlay quads.
   - Pass 4: Cached row `ShapedLine` glyphs.
   - Pass 5: Merged underlines, strikethroughs, hovered hyperlink underline.
   - Pass 6: IME preedit overlay patch + underline (never mutates PTY grid).
   - Pass 7: Cursor quad (blink timer scoped to focused pane only; toggling blink never invalidates `ShapedLine` cache).

### Frame-rate coalescing & estimated memory (4 panes @ 120×40)

- Flush dirty `TerminalBufferEntity` slots no faster than display cadence (min `8.33 ms` for 120 Hz / `16.67 ms` for 60 Hz) so a flood in 1 pane cannot starve the UI thread or sibling panes.
- Keystrokes bypass coalescing and go straight to the I/O writer.
- **Estimated live-tailing terminal data (4 panes @ 120×40):**
  - Flat `Vec<Cell>`: `4 × 120 × 40 × 16 B` ≈ **307 KB**
  - `RowMeta` + sparse extras: **~32–64 KB**
  - `ShapedLine` row cache: **~160–480 KB** (*measure in `R-35`*)
  - Idle scrollback LRU cache (at bottom): **0 B** (max worst-case when scrolled up: 16 × 128 × 120 × 16 B ≈ 3.93 MB/pane)
  - Shared GPUI + `wgpu` + font atlas baseline: **~40–120 MB** (*measure in `R-35`*)

---

## 4. Input, IME, selection, scrollback, and resize

### 4.1 Input & IME (`EntityInputHandler`)

- Each `PaneEntity` owns a `FocusHandle`. Uncommitted IME composition lives solely in `PaneEntity.ime_preedit` and renders as an overlay at the cursor cell (`bounds_for_range` returns HiDPI-scaled window bounds for Wayland Fcitx5/IBus candidate placement).
- On commit (`replace_text_in_range`), clear preedit and emit `CommitText` over `TerminalStream`. On focus loss or `session_id` change, call `unmark_text()`.
- Normal keys normalize to `SemanticKeyEvent { action: Press|Repeat|Release, key, mods, consumed_mods, utf8, unshifted_codepoint, composing }` and route to the daemon's `libghostty-vt` `KeyEncoder`.

### 4.2 Mouse tracking, selection, copy & paste

- When any mouse-tracking mode (`X10 | BTN | ANY`) is active in `TermModes`, forward normalized cell-space `MouseEvent`s (coalesce consecutive `MouseMove`s) unless `Shift` is held to force local selection.
- Local selection anchors to **absolute row indices** (`scrollback_base + row`) so selections stay pinned as live output scrolls. Double-click = word, triple-click = logical line (joining `wrapped` rows), edge-drag auto-scrolls.
- Copy joins soft-wrapped rows and trims trailing padding. Paste sends `PasteText` to the daemon for authoritative bracketed-paste wrapping and `\x1b[201~` breakout sanitization.

### 4.3 Scrollback paging & resize-epoch sync

- **Scrollback:** 128-row LRU page cache, max 16 pages/pane (2,048 rows). Evict on `session_id` change, `ALT_SCREEN`, `scrollback_gen` change (resize reflow), or 5 s idle at `viewport_offset == 0`. Discard cached pages where `page_end <= scrollback_base`. Proportional scrollbar thumb with **20 px minimum height** (hidden in `ALT_SCREEN`).
- **Resize:** Debounce `ResizePane { cols, rows, cell_w_px, cell_h_px, client_resize_seq }` at **33–50 ms** during continuous drag + flush immediately on drag-end. Track `expected_epoch = max(expected_epoch, daemon_resize_epoch)`. Ignore/clip frames with `frame_epoch < expected_epoch` (no blank flash, no OOB panic, never overwrite a newer grid). External CLI resizes with higher `frame_epoch` are accepted seamlessly.

### 4.4 Terminal control lease

- A human client may hold the terminal control lease for one `session_id`; other clients can continue rendering structured terminal state and request control.
- The current holder may accept a handoff or release the lease. The workspace owner can revoke it. Disconnect releases the lease, and leases on other sessions or workspaces remain independent.
- Only the holder forwards sustained keyboard and mouse input. Agent and CLI input stays discrete; a request targeting a human-controlled session returns `SessionControlled`, which the caller can surface to its user.

---

## 5. Split-pane grid, chrome, and shared action dispatch

- **Split tree:** `SplitNode::Leaf(PaneId) | SplitNode::Split { id, axis: Horizontal | Vertical, ratio (0.1..=0.9), first, second }` rendered via minimal flex containers + 4 px hit-target divider (double-click resets to `0.5`). Completely decoupled from terminal frame updates.
- **Shortcut precedence:** (1) active overlay (future Orchestrator/dialogs) -> (2) Rack chrome chords (`RackWindow`) -> (3) active IME preedit -> (4) `SemanticKeyEvent` forwarded to PTY.
- **Minimal pane chrome (~24 px header):** throttled title/cwd, grounded agent badge (only when launched via adapter), distinct pills/banners for `Running`, `Exited(code)`, `FailedToLaunch(err)` (inline Retry/Close), and `EndedOnRestart` (Relaunch/Close).
- **Status bar (~22 px):** workspace name, connection state (`Live` / `Reconnecting…` / `Offline` / `Version mismatch`), focused pane dims, `↑N` scroll offset badge, transient error toast slot.
- **Shared actions:** Every workspace/session action routes through `RackAction` -> `rack-protocol` command (1:1 parity with `rack` CLI). Only pure view ops (`ZoomFont`, `CopySelection`, `JumpToBottom`, `TriggerReconnect`) stay client-local.
- **Future hooks (zero hot-path cost):**
  ```rust
  pub enum PaneContent {
      Terminal(Entity<TerminalBufferEntity>),
      // #[cfg(feature = "tasks")] Tasks(Entity<TasksView>),
      // #[cfg(feature = "editor")] Editor(Entity<EditorView>),
  }
  ```
  Plus an optional `Option<Entity<OverlayHost>>` on `WorkspaceEntity` for the Orchestrator prompt and plan confirmations.
