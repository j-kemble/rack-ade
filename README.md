# Rack ADE

Rack ADE is a planned, terminal-first agent development environment built with Rust and GPUI. The goal is to open a project, run shells and coding agents together, and manage every meaningful app action from desktop or the agent-focused `rack` CLI. The daemon and protocol are also being designed for future self-hosted remote clients over SSH, LAN, or Tailscale; no hosted relay is planned. Optional modules will add orchestration, tasks, notes, and editing.

The repository is in the design phase. It has no application build or installable CLI yet.

- [Product notes](thoughts.md) capture the original direction and integration candidates.
- [Specification](SPEC.md) defines planned behavior and acceptance criteria.
- [Architecture](ARCHITECTURE.md) describes component ownership and implementation decisions ([Rust core design](docs/rust-core-design.md), [GPUI hydration design](docs/gpui-hydration-design.md)).
- [Implementation tasks](docs/tasks.md) breaks the roadmap into bite-sized, single-PR tasks.
- [Contributing](CONTRIBUTING.md) covers coding conventions and pull requests.
- [Project documentation](docs/README.md) indexes guides and integration research.
- [Feature maps](LOCATIONS/README.md) identify the repository files behind each feature.
- [Acknowledgments](ACKNOWLEDGMENTS.md) records dependency attribution.

Rack ADE is licensed under [Apache License 2.0](LICENSE).
