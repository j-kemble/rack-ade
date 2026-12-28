# Rack ADE agent instructions

Read the [specification](SPEC.md) and [architecture](ARCHITECTURE.md) before implementing a feature. Follow [CONTRIBUTING.md](CONTRIBUTING.md) for coding, validation, and pull requests. Start with the relevant [feature map](LOCATIONS/README.md) when modifying existing functionality.

- For every repository change, review the project Markdown and update every affected document in the same change. Keep behavior in the specification, component ownership in the architecture, and user workflows in [docs/](docs/README.md) current. Report which docs you reviewed and what changed.
- Maintain a feature map for every implemented feature. Update its file list alongside code, test, configuration, or documentation changes that affect the map.
- Record every dependency in [ACKNOWLEDGMENTS.md](ACKNOWLEDGMENTS.md). Check runtime, build, development, platform-specific, vendored, and transitive dependencies when their resolved inventory changes.
- Check applicable upstream documentation, licenses, and provider terms before implementing or enabling an integration. Keep findings and open questions in the relevant documentation. Ask the user before installing Rack skills into external agent directories.
- Preserve the core as the owner of workspace and session state. Route application actions through the shared interface and keep optional features outside terminal hot paths.
- Validate through the normal entry point for the change. Report commands run, manual checks performed, and any remaining verification in the PR.
