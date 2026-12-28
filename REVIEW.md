# Rack ADE review guidance

Review only behavior introduced by the pull request. Comment on changed lines when they create a concrete defect or regression. Prefer findings that explain the user impact and a practical correction. Do not report style preferences, speculative risks, pre-existing issues, or missing implementation for behavior that is still explicitly planned. The repository is currently in the design phase, so documentation consistency is often the main review surface.

## Project contracts

Use `SPEC.md` for user-visible behavior and acceptance criteria, `ARCHITECTURE.md` for component ownership and boundaries, and `RACK.md` plus `CONTRIBUTING.md` for repository rules. Treat these as the review baseline:

- The Rust core owns workspace and pane state, action validation and dispatch, PTYs, child processes, persistence, and serialized task writes. Desktop, CLI, and orchestrator use the shared typed action interface; optional modules must not put work on terminal hot paths.
- Enforce caller authority and workspace scope at the core boundary. Preview agent launches, command execution, and bulk assignment; destructive actions need explicit confirmation. Keep provider credentials out of child environments, CLI output, and logs.
- Keep terminal output bounded and flow-controlled per pane so one busy process cannot stall other panes or workspace commands. Check reconnect snapshots, missed-event recovery, orderly process-group cleanup, and restart recovery where touched.
- Preserve stable workspace, pane, session, and task identities; distinguish a pane from its process session. Batch operations return per-item outcomes. Retryable mutations need request identity or equivalent duplicate protection.
- Task assignment writes must be atomic and revision-aware. Check dependency blocking, workspace scope, recovery after agent disconnect, and overlapping-file conflicts when task planning changes.
- CLI and desktop actions should share semantics. Preserve structured CLI output and documented exit/error behavior. Agent discovery and launch should use explicit executable paths/arguments and report unavailable tools individually.
- Keep integrations optional and evidence-based. Before adding or enabling one, check the upstream API, supported platforms, license/notices, provider terms, credentials, and failure behavior. Record dependencies in `ACKNOWLEDGMENTS.md`.

## Review focus

For terminal, IPC, or process changes, look for authorization gaps, cross-workspace access, unbounded output or blocking work, input/resize/reconnect state loss, orphaned processes, duplicate launches, and platform-specific lifecycle failures.

For persistence or task changes, look for partial writes, races, stale revision handling, duplicate retries, interrupted-session recovery, and mismatches between stored state and the UI/CLI. Verify task dependencies and assignment conflict behavior against the specification.

For orchestration, agent adapters, or integrations, check that plans are previewed and scoped before execution, cancellation and partial failure are visible, secrets stay protected, and unavailable providers do not break ordinary terminal or CLI work. Do not assume an integration is authorized merely because a library or endpoint exists.

For editor, language-server, or UI changes, inspect keyboard routing and focus across editor and terminal panes, IME, clipboard, accessibility, and lifecycle/cleanup. Expect manual verification when automated tests cannot establish these behaviors.

For documentation-only changes, check links, terminology, and consistency across `SPEC.md`, `ARCHITECTURE.md`, `README.md`, `docs/`, and `LOCATIONS/`. `SPEC.md` owns behavior, `ARCHITECTURE.md` owns component boundaries, `docs/` owns user workflows and integration research, and feature maps should list affected files. Update relevant docs and maps together when behavior or file ownership changes. Do not require build commands while the repository has no runnable workspace; once one exists, expect the configured formatting, lint, and test checks plus relevant desktop/CLI verification.

## Severity and evidence

- **P1**: likely security/authorization breach, data loss, or core workflow failure with broad impact.
- **P2**: concrete correctness or lifecycle bug affecting a meaningful workflow; use this for most actionable findings.
- **P3**: limited edge case or lower-impact regression worth fixing before merge.

Report only findings with a specific changed path and line, severity, confidence, evidence, and user impact. State assumptions where behavior depends on an open design decision. Do not turn an unverified concern into a finding; ask for evidence or omit it. Avoid duplicate comments and praise-only comments.

## Sub-agent use

Use no sub-agents for docs-only, formatting-only, dependency-file-only, or small isolated changes. Use one or two targeted reviewers when a focused change touches a risky boundary (for example process cleanup, authorization, persistence, task assignment, or credential handling). Use all six only for large cross-cutting changes, security-sensitive work spanning multiple components, or changes over about 800 lines; assign independent areas rather than asking everyone to reread the same diff. Sub-agents stay read-only and return candidate findings with path, line, severity, rationale, and confidence. The main reviewer must verify every candidate against the diff and repository context before reporting it.
