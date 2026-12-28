# Rack ADE architecture

This is the proposed architecture for the behavior in [SPEC.md](SPEC.md). The first implementation should validate the terminal boundary before committing to a Cargo workspace layout, IPC encoding, or persistence format.

## Components

| Component | Ownership |
| --- | --- |
| Action protocol | Typed commands, queries, results, errors, subscriptions, and version negotiation shared by all clients. |
| Rust core service | The authoritative workspace and pane registry, action validation and dispatch, PTYs, child processes, and persistence. Runs as a local per-user service so clients can detach and reconnect. |
| Terminal adapter | Libghostty integration, terminal state and input encoding, and the FFI boundary. Its public interface keeps upstream types out of the app protocol. |
| GPUI desktop | Pane layout presentation, focus, keyboard and pointer input, terminal drawing, and action dispatch. |
| `rack` CLI | Scriptable client for workspace, pane, agent, and task actions. Exposes structured output and stable exit behavior for automation. |
| Tasks module | Task, kanban, notes, and assignment rules, integrated into the core's write path. |
| Agent adapters | Local discovery, executable and argument construction, supported capability reporting, and tool-specific request or status integration where available. |
| Rust orchestrator | Optional client that turns user prompts into proposed actions and uses a provider adapter for model requests. Execution goes through the same core action interface. |
| Editor and extension modules | Editor buffers, language server sessions, and eventually versioned extension capabilities. |

## Action and terminal paths

1. The desktop, CLI, or orchestrator sends a typed action to the local service. The service validates caller authority and workspace scope before changing state.
2. The service serializes writes for each workspace and emits results and state updates. A reconnecting client fetches a fresh snapshot and resumes updates, including when it has missed events.
3. The core creates and resizes PTYs, launches child processes with executable paths and explicit arguments, and tracks exit status. PTY traffic uses a bounded stream with per-pane flow control so a busy pane cannot block workspace commands or other panes.
4. The terminal adapter consumes output and exposes terminal state for GPUI drawing. Its process placement is the first prototype decision.

Use one versioned local IPC protocol. For a Unix socket prototype, restrict the endpoint to the user and verify peer identity where supported. Scope automation authority to the intended workspace and actions. Local processes running as the same OS user share that user's underlying privileges. Rack action permissions govern the API, and launched shells or agents have the OS permissions they inherit.

## Lifecycle and persistence

- Give workspaces, panes, sessions, and tasks distinct stable identifiers. A pane can remain visible after its process exits, and a relaunch creates a new session identity.
- Persist workspace metadata and layout independently of terminal sessions. Desktop or CLI exits detach clients while the service continues draining PTYs. A service restart restores the layout and marks interrupted sessions as unavailable.
- Closing a running pane ends its managed process group and reaps its child. After an abrupt service crash, cleanup depends on platform supervision. Verify orderly shutdown and crash recovery separately on each supported platform.
- Return per-item results for batch operations. Carry a request ID for retryable mutations so a lost response does not start duplicate panes or duplicate task assignments.
- Serialize task writes through the core, with revision checks and atomic assignment claims. Give claims a way to expire or be released when a worker disappears. After reviewing Taskview, compare a transactional database with Markdown export against canonical Markdown with a rebuildable index. Evaluate atomic updates, recovery, repository diffs, and external editing before choosing.

## Orchestrator and integrations

Use typed application actions for orchestration. Repository text, task descriptions, provider responses, and terminal output can inform plans. The core derives authority from the caller and the user's approvals. Routine actions such as empty pane creation may execute under a user's configured policy. Preview agent launches, command execution, and bulk assignment before running them, and request specific approval for destructive actions.

Store provider credentials in the host's credential store when supported. Keep them out of child process environments, CLI output, and logs. Start with OpenRouter and gate ChatGPT sign-in on a supported, documented integration path. Prefer agent-provided structured events for semantic states such as waiting for approval. Base generic terminal status on process state and surface richer status only when an adapter can substantiate it.

Use internal module interfaces from the start. Publish a plugin contract after built-in modules have exercised the action and event model. Evaluate CodeMirror against a native editor using focus, IME, accessibility, shortcut routing, and LSP behavior. Track adoption decisions in [integration research](docs/integration-research.md).

## Terminal prototype

Claude Opus 5.6 and Antigravity Gemini Neon 4 agreed on starting with a local core service, a terminal grid, and CLI parity. Opus favored putting terminal state in the service for reattachment and headless access. Neon initially favored retaining emulation in the desktop to keep terminal state updates off the IPC path. The prototype will test both placements.

Use the same service-owned PTY implementation and GPUI renderer for both paths. In the service-side path, Libghostty runs headlessly and sends terminal state updates to GPUI. In the desktop-side path, the service sends PTY bytes and the desktop reconstructs terminal state from bounded replay after reconnecting.

Set performance budgets before measuring input latency, frame timing, memory, and update traffic. Exercise four panes under sustained output, resizing, IME, alternate-screen applications, and desktop reattachment mid-output. Compare screen contents, cursor, terminal modes, and retained scrollback after reattachment. Choose service-side emulation if Libghostty supports headless use through its embedding interface, meets those budgets, and delivers accurate screen reads to headless clients. Choose desktop-side emulation if service-side misses those criteria and bounded replay meets the reconnect requirements. If replay loses state needed to reconstruct a terminal, prototype a recovery mechanism before committing to that path.

## Proposed implementation order

1. Prototype GPUI, Libghostty, and a service-owned PTY. Validate input, resize, output load, screen reattachment, and process cleanup on the first target platform.
2. Deliver the terminal workspace and companion CLI, including basic installed-agent discovery and launch.
3. Review Taskview, then deliver shared tasks, kanban, notes, and assignment.
4. Add OpenRouter-backed orchestration with typed prompts, action previews, and workspace-scoped permissions. Evaluate dictation and ChatGPT sign-in separately.
5. Prototype the editor and language servers, then use experience from the built-in modules to design an external plugin contract.
