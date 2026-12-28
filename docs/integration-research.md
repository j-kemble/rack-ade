# Integration research

Record findings here or link a focused decision document. Capture the upstream source, version or revision reviewed, supported platforms, license and notice requirements, provider terms where applicable, and any prototype results. The items below are open design questions.

| Integration | What to verify before adoption |
| --- | --- |
| GPUI and Libghostty | Supported embedding APIs, build and packaging requirements, revision pinning, ownership of renderer state and input encoding, and behavior under rapid output and resizing. |
| Local coding agents | Published launch syntax, version detection, terminal behavior, structured session interfaces, supported skill directories, and whether an adapter may submit prompts or read task status. |
| OpenRouter | Documented API and model selection, credential storage, streaming and cancellation, and errors or rate limits visible in the orchestrator. |
| ChatGPT sign-in | Whether OpenAI documents an authorized sign-in mechanism for Rack ADE's intended orchestration use. Record supported scopes, token lifecycle, and terms before committing to a design. |
| Paseo Taskview | Review `~/Projects/paseoplugins/taskview` for its data model, state transitions, UX patterns, and applicable reuse license. Record what Rack ADE will carry over before implementing the tasks module. |
| CodeMirror and language servers | Compare embedded web and native editor approaches. Test focus, IME, accessibility, shortcuts, clipboard, packaging, and LSP lifecycle with representative languages. |
| Dictation | Compare OS dictation and an explicit capture integration. Verify microphone permissions, where audio is processed, and how a user edits dictated text before submission. |
| Plugins and connectors | Decide which capabilities need an external extension contract, how extensions declare requirements, and how compatibility and failure isolation will be tested. |
