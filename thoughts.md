# Rack ADE planning notes

Rack ADE is a modular agent development environment built in Rust with a GPUI front end. It should work as a terminal workspace on its own and let users add orchestration, planning, editing, and integrations as their workflow grows.

## Terminal and workspace

- The Rust core owns workspace state, terminal sessions, and process lifecycle. Libghostty handles terminal emulation, subject to an integration and licensing review.
- A workspace opens in a user-selected directory and can contain a grid of terminal panes. A pane can run a regular shell or an installed coding agent.
- A companion `rack` CLI should expose the same workspace operations as the GUI. Users should be able to open a workspace, create panes, launch agents, and manage tasks from scripts and other tools.

## Orchestrator and coding agents

- The orchestrator is an optional Rust module. A button or hotkey opens a prompt for typed commands or dictation. A user might ask it to open a workspace in a given directory with two Claude Code panes and two Codex panes.
- The orchestrator should be able to use the same application actions as the user, with authority scoped to the selected workspace and the user's permissions. It should report which actions succeeded and which need attention.
- Start with OpenRouter API-key support. Investigate whether OpenAI offers a documented and permitted ChatGPT sign-in flow for this use case before committing to it.
- Discover locally installed coding tools. Candidates include Claude Code, Codex CLI, Antigravity CLI, Cursor CLI, Grok Build CLI, Pi, Oh My Pi, OpenCode, Crush, Goose, OpenHands, and Hermes Agent. Start with ordinary terminal launch and add tool-specific integrations where supported. Ask before installing Rack ADE skills in any agent's skill library.

## Tasks, kanban, and notes

- Provide workspace tasks, a kanban board, and notes. The GUI, CLI, orchestrator, and coding agents should work with the same records.
- A user might ask the orchestrator to assign T47 through T51 to different agents. The orchestrator should read the tasks and their dependencies, distribute work that can run independently, and show blocked or unassigned tasks with the reason.
- Review the existing Paseo Taskview plugin at `~/Projects/paseoplugins/taskview` before implementation. Identify behaviors and data conventions worth carrying over and check what can be reused under its license.

## Editor and extensibility

- Add an editor with language server support, conventional default shortcuts, and configurable keybindings. Evaluate CodeMirror alongside native options. A CodeMirror prototype should check how its web runtime fits into GPUI and whether focus, keyboard input, and accessibility work across panes.
- Design module and plugin boundaries from the start. Document how users and their coding agents can build plugins and connectors, including extension capabilities, configuration, compatibility, and examples.

## Repository and research

- Use [ARCHITECTURE.md](ARCHITECTURE.md) for component boundaries and data flow, [SPEC.md](SPEC.md) for behavior and acceptance criteria, [CONTRIBUTING.md](CONTRIBUTING.md) for development and PR conventions, and [docs/](docs/README.md) for user and integration guides.
- Keep shared coding-agent instructions in `RACK.md`. `AGENTS.md` and `CLAUDE.md` should direct agents there. Every change must include a review of project Markdown and updates wherever the change makes it stale.
- Record every dependency in `ACKNOWLEDGMENTS.md`, including its name, creator or maintainers, license, and required notices or other attribution. Review licenses, terms of service, documented integration paths, and distribution requirements before adopting an integration.
- Maintain feature maps under `LOCATIONS/`. A future `LOCATIONS/AI/signinwithchatgpt.md`, for example, would list the source, configuration, tests, and documentation owned by ChatGPT sign-in. Treat the path as an example until the feature exists.
- Use the [Terax AI contribution guide](https://github.com/crynta/terax-ai/blob/main/CONTRIBUTING.md) and [Terax project notes](https://github.com/crynta/terax-ai/blob/main/TERAX.md) as references when discussing contribution conventions and product design.
