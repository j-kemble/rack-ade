# Rack ADE documentation

Rack ADE is in the design phase. The [specification](../SPEC.md) describes the workflows planned for initial releases and the [architecture](../ARCHITECTURE.md) describes the proposed implementation.

- [Glossary](../GLOSSARY.md) defines the core, terminal, permission, artifact, and remote-access concepts shared by the service and clients.
- [Rust core design](rust-core-design.md) details the Cargo workspace, core actor model, dual-socket IPC, PTY supervision, `libghostty-vt` boundary, and persistence strategy.
- [GPUI hydration design](gpui-hydration-design.md) details the lightweight standalone GPUI client, async socket bridge, entity hydration, custom `TerminalElement`, and input/scrollback/resize contracts.
- [Implementation tasks](tasks.md) breaks Phases 0–6 down into bite-sized, single-PR tasks synced to OmaTask.
- [Integration research](integration-research.md) tracks open questions and findings about third-party components and services.
- [Contributing](../CONTRIBUTING.md) covers repository conventions and verification.
- [Feature locations](../LOCATIONS/README.md) maps functionality to repository files.

Add user guides as the relevant workflows become runnable. Put build and platform setup instructions here once they can be verified from a clean checkout.
