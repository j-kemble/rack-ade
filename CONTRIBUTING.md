# Contributing to Rack ADE

Read the [specification](SPEC.md) and [architecture](ARCHITECTURE.md) before changing behavior. The repository currently contains planning documents. Build prerequisites and setup commands will be added to [docs/](docs/README.md) with the first runnable workspace.

## Choose a contribution

Small documentation corrections and focused bug fixes can go straight to a PR. Discuss new integrations, architecture changes, changes to defaults, and significant dependencies in an issue first. Describe the user workflow, the proposed change, and how a reviewer can verify it. Include reproduction steps for a bug and before-and-after screenshots or recordings for visible UI changes.

Keep a PR to one logical change. Review AI-assisted code and documentation before submitting it, and be prepared to explain the decisions and verification.

## Branches and commits

Branch from `main`. Use a short kebab-case branch name with a purpose prefix, such as `feat/pane-resize`, `fix/session-cleanup`, `docs/terminal-setup`, or `chore/dependency-audit`. Prefer focused commits with imperative subjects. Use a PR title in the form `type(scope): summary`, such as `fix(terminal): preserve input after resize`.

## Code and layout

- Use idiomatic Rust, descriptive names, typed errors at component boundaries, and rustfmt defaults. Document safety invariants where the terminal adapter uses FFI.
- Follow the ownership and dependency direction in the [architecture](ARCHITECTURE.md). Keep process management in the core and GPUI presentation in the desktop app.
- Extend existing implementation paths and preserve documented CLI output and persisted state when changing internals. Include migration notes when a persisted or public contract changes.
- Add a regression test when changing session cleanup, authorization, persisted state, or another boundary where existing tests would miss the failure. Verify UI and CLI changes through both entry points when they share an action.

## Checks before review

For documentation changes, check relative links, spelling, and terminology across the Markdown files. For Rust changes once the Cargo workspace exists, run the checks configured by the repository, including formatting, Clippy, and the workspace tests. Record the exact checks you ran and the steps someone can use to reproduce manual checks.

Every change must review project Markdown and update affected documents. Update the applicable [feature maps](LOCATIONS/README.md) and dependency [acknowledgments](ACKNOWLEDGMENTS.md) in the same PR. Dependency changes should explain the need, the upstream source, licensing and notices, and any impact on supported platforms.

When the build and CI are introduced, add checks for dependency inventory coverage against the resolved manifests and lockfiles, and for broken links in feature maps. PR review verifies that each map covers the files touched by its feature.

## Pull request body

```markdown
## What changed

## Why

## Verification

## Docs and feature maps

## Dependencies and licensing
```
