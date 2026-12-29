# Rack ADE product specification

Rack ADE gives users a workspace for running local shells and coding agents side by side, managing shared project work, and directing Rack through the desktop, a companion CLI, or optional orchestration. The [architecture](ARCHITECTURE.md) describes the proposed implementation.

## First milestone

| Capability | Acceptance criteria |
| --- | --- |
| Open a workspace | The desktop and `rack` can open a selected directory. A missing or inaccessible directory produces an actionable error. |
| Use a terminal grid | The user can create, focus, resize, and close panes. Four simultaneous panes support scrolling, selection, keyboard input, IME, and paste. The daemon owns terminal emulation and streams structured terminal state to clients; the desktop renders it. Sustained output in one pane leaves the other panes responsive. |
| Automate workspace actions | The agent-focused CLI can perform every meaningful app action and read through the same typed action interface as the desktop. List output is available as JSON, and failed operations yield a nonzero exit status and a useful error. |
| Discover and launch agents | Rack can report supported executables found locally and launch their interactive CLI with the workspace as the working directory. Missing tools are reported individually. Installed tools and skill libraries change only with the user's approval. |
| Reconnect and restore | Closing or restarting the desktop allows reattachment to live service-owned sessions. After a full service restart, Rack restores saved layouts and identifies sessions that ended or could not be recovered. |
| Manage process lifecycle | A pane reports process exit status, keeps an actionable error after a failed launch, and cleans up managed processes when stopped. A failed item in a batch leaves successful items visible and allows retrying the failed item. |

## Tasks, kanban, and notes

- Users can create, read, edit, and move workspace tasks through desktop and CLI workflows. Tasks have stable IDs, status, and optional assignees and dependencies. Notes belong to the workspace and can be associated with a task.
- Concurrent attempts to assign the same task have one winner and a clear conflict for the other caller. When an agent disconnects, its assignment can be recovered or reassigned.
- Given T47 through T51, Rack can identify blocked tasks and offer independent tasks to different available agents. It reports each launch and assignment outcome. Where tasks might edit overlapping files, the plan should surface the conflict or use an explicitly isolated working directory.
- Review the existing Paseo Taskview plugin before choosing storage or migration behavior. See [integration research](docs/integration-research.md).

## Terminal authority and performance

- The Rack daemon owns each live process session's PTY and authoritative terminal state, including cells, cursor, modes, and scrollback. It sends structured snapshots and deltas; clients draw the terminal locally. Rack does not stream rendered pixels.
- Path A (daemon-side VT emulation) is the target. Path B (desktop-side VT emulation with bounded replay) is the fallback if Path A fails the headless build, terminal-read accuracy, performance, or detach/reattach gates in [R-09](docs/tasks.md).
- Agent and CLI terminal writes are discrete, source-attributed input transactions serialized per process session. They do not acquire sustained keyboard or mouse control. If a human client holds a session's terminal control lease, input to that session returns a structured control-conflict error; other sessions remain usable.
- Initial performance gates are: four idle panes keypress-to-frame p95 <= 16 ms; during a flood, sibling keypress p95 <= 25 ms, control RPC p99 <= 10 ms, frame p99 <= 16.6 ms, and Path A IPC <= 15 MiB/s; <= 32 MiB per pane with 10,000 scrollback rows; a 100-step resize storm has no crash or deadlock and settles within 100 ms; detach/reattach is a 100% state match; and headless screen reads are accurate. These are initial prototype targets, not measured results.

## Permissions, scratch, and artifacts

- A process permission profile applies to every launched shell or agent. Until a global profile is selected in Settings, Rack prompts on each new launch. A selected global profile applies to new launches and suppresses those prompts. Whether a launch can override that global choice is open.
- The accepted profiles are Observe (read-only workspace access with process writes confined to the session's assigned scratch area), Workspace (workspace-changing Rack actions with normal approvals), and Auto (automatically approve authorized Rack actions within the process's workspace scope, including destructive actions). Advanced controls group read state, terminal input, pane/process management, workspace changes, integrations/settings, and bulk/destructive actions.
- Direct process filesystem access is OS-enforced for Observe. The direct write scope for Workspace and Auto processes remains open; Rack API approval rules do not automatically govern file writes performed directly by a child process.
- Each process session receives a persistent scratch area outside the workspace, with separate `work/` and `artifacts/` directories. Temporary files stay out of the app-wide artifact library. Only completed artifacts explicitly published from `artifacts/` become visible. File-change notifications update the library promptly; periodic reconciliation (initial target: every 30–60 seconds) recovers missed notifications.
- Publishing through `rack artifact publish <path>` validates the publishing process and path, then creates an immutable artifact version. Re-publishing the same relative path within a run creates a new version of that artifact; the same filename in another run creates a new artifact unless the caller explicitly reuses its ArtifactId. The library shows text diffs and binary version metadata or previews where supported. Rack uses a lightweight version store, not a Git repository. Hashes may help integrity checks or deduplication after publish, but do not authorize writes.

## Remote access and future phone client

- The daemon is designed for self-hosted access from paired devices over a direct SSH connection/tunnel, LAN, or Tailscale VPN. There is no hosted relay and Rack does not embed an SSH server. Remote transport and the phone client are later work; the core protocol and device identity model remain transport-independent.
- Pairing uses a short-lived code, QR code, or both, and creates an owner-managed, revocable device identity. The future shared-workspace baseline has Owner (including device and role management), Collaborator (workspace actions without device/role management), and Observer (workspace, terminal output, and artifact reads) roles. Multiplayer is not part of the initial implementation.
- One human client can hold a terminal control lease per process session, with any number of observers. The holder can hand it off; the workspace owner can revoke it; disconnect releases it. The lease does not block work in other sessions or workspaces.

## Orchestrator

- A desktop button and a hotkey open a text prompt. When dictation is enabled, users can inspect or edit the transcript before submission.
- A user can request a workspace in a specified directory and ask Rack to open a chosen number of panes for each installed agent. The orchestrator reports the resulting workspace, panes, and failures.
- With the tasks module enabled, a user can request task assignments by ID. Rack shows the plan, honors dependencies and workspace scope, and reports blocked tasks and partial outcomes.
- Users can see which actions require approval under the active process permission profile and what those actions will affect. Under the Workspace profile, launches, commands, and bulk assignment require a plan preview and approval, and destructive actions require explicit confirmation. Under Auto, all actions authorized within the process's workspace scope are approved without pausing, including destructive actions. Users can cancel a pending plan before execution.
- OpenRouter is the first planned provider. ChatGPT sign-in depends on verification of an authorized integration path. Normal terminal work and local CLI actions remain available with the orchestrator disabled or its provider unavailable.

## Editor and extensions

- Users can open, edit, and save workspace files with conventional default shortcuts and configurable bindings. Language server support should cover diagnostics, completion, and navigation for the first supported languages.
- The editor prototype should verify keyboard routing, IME, accessibility, and clipboard behavior with both an editor pane and terminal panes visible.
- Agent-specific skill installation is opt-in. Rack shows where it will write and reports installation results per agent.
- Future user-built plugins and connectors get documented capabilities, examples, a compatibility policy, and a way to report failures independently of the terminal workspace.

## Open decisions

- **First prototype platform:** Linux (`x86_64`, Wayland/X11) is the initial prototype target, behind portable traits for macOS and Windows later.
- **Pending spike/prototype gates:** Path A is the target and Path B is its fallback; `R-09` must still demonstrate the accepted budgets and accurate headless reads/reattachment before the implementation is locked. Also pending are the `libghostty-vt` Linux build/package path, standalone `gpui` `0.3.x` Wayland/IME verification, initial editor runtime, connector contract, and dictation provider.
- **Open design details:** OS-level sandbox mechanisms by platform; exact artifact immutable-version storage path; remote listener/gateway placement and pairing flow; collaborator invitation UI; and whether a one-launch profile can override a saved global profile.
- **Proposed milestone directions:** Atomic JSON for Milestone 1 workspace metadata; clean-room Taskview-inspired task module with per-workspace transactional SQLite (WAL) + optional Markdown export for Milestone 3 (pending license note in [integration research](docs/integration-research.md)). See [Rust core design](docs/rust-core-design.md), [GPUI hydration design](docs/gpui-hydration-design.md), and [implementation tasks](docs/tasks.md).
