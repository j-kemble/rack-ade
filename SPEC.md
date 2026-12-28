# Rack ADE product specification

Rack ADE gives users a workspace for running local shells and coding agents side by side, managing shared project work, and directing Rack through the desktop, a companion CLI, or optional orchestration. The [architecture](ARCHITECTURE.md) describes the proposed implementation.

## First milestone

| Capability | Acceptance criteria |
| --- | --- |
| Open a workspace | The desktop and `rack` can open a selected directory. A missing or inaccessible directory produces an actionable error. |
| Use a terminal grid | The user can create, focus, resize, and close panes. Four simultaneous panes support scrolling, selection, keyboard input, IME, and paste. Sustained output in one pane leaves the other panes responsive. |
| Automate workspace actions | The CLI can open a workspace and create, list, launch processes in, and close panes using the same actions as the desktop. List output is available as JSON, and failed operations yield a nonzero exit status and a useful error. |
| Discover and launch agents | Rack can report supported executables found locally and launch their interactive CLI with the workspace as the working directory. Missing tools are reported individually. Installed tools and skill libraries change only with the user's approval. |
| Reconnect and restore | Closing or restarting the desktop allows reattachment to live service-owned sessions. After a full service restart, Rack restores saved layouts and identifies sessions that ended or could not be recovered. |
| Manage process lifecycle | A pane reports process exit status, keeps an actionable error after a failed launch, and cleans up managed processes when stopped. A failed item in a batch leaves successful items visible and allows retrying the failed item. |

## Tasks, kanban, and notes

- Users can create, read, edit, and move workspace tasks through desktop and CLI workflows. Tasks have stable IDs, status, and optional assignees and dependencies. Notes belong to the workspace and can be associated with a task.
- Concurrent attempts to assign the same task have one winner and a clear conflict for the other caller. When an agent disconnects, its assignment can be recovered or reassigned.
- Given T47 through T51, Rack can identify blocked tasks and offer independent tasks to different available agents. It reports each launch and assignment outcome. Where tasks might edit overlapping files, the plan should surface the conflict or use an explicitly isolated working directory.
- Review the existing Paseo Taskview plugin before choosing storage or migration behavior. See [integration research](docs/integration-research.md).

## Orchestrator

- A desktop button and a hotkey open a text prompt. When dictation is enabled, users can inspect or edit the transcript before submission.
- A user can request a workspace in a specified directory and ask Rack to open a chosen number of panes for each installed agent. The orchestrator reports the resulting workspace, panes, and failures.
- With the tasks module enabled, a user can request task assignments by ID. Rack shows the plan, honors dependencies and workspace scope, and reports blocked tasks and partial outcomes.
- Users can see which actions need confirmation and what those actions will affect. Launches, commands, and bulk assignment require a plan preview and approval. Destructive actions require explicit confirmation. Users can cancel a pending plan before execution.
- OpenRouter is the first planned provider. ChatGPT sign-in depends on verification of an authorized integration path. Normal terminal work and local CLI actions remain available with the orchestrator disabled or its provider unavailable.

## Editor and extensions

- Users can open, edit, and save workspace files with conventional default shortcuts and configurable bindings. Language server support should cover diagnostics, completion, and navigation for the first supported languages.
- The editor prototype should verify keyboard routing, IME, accessibility, and clipboard behavior with both an editor pane and terminal panes visible.
- Agent-specific skill installation is opt-in. Rack shows where it will write and reports installation results per agent.
- Future user-built plugins and connectors get documented capabilities, examples, a compatibility policy, and a way to report failures independently of the terminal workspace.

## Open decisions

The first supported platform, terminal state strategy, task store, initial editor runtime, connector contract, and dictation provider are pending research or prototypes. [Integration research](docs/integration-research.md) tracks the adoption questions.
