# Rack ADE

This glossary defines the core concepts shared by Rack ADE's daemon, desktop, CLI, and future remote clients.

## Terminal workspace

**Workspace**:
A project directory opened in Rack together with its panes and Rack-managed state.

**Rack Daemon**:
The per-user service that owns workspace state, process sessions, and authoritative terminal state while desktop, CLI, or remote clients connect and disconnect.

**Rack CLI**:
The agent-focused command line client for reading and performing meaningful app actions through the same typed core action protocol as desktop.

**Paired Device**:
A remote client device registered with a Rack principal for authenticated connections.

**Workspace Role**:
A set of capabilities assigned to a principal for one **Workspace**.

**Workspace Observer**:
A **Workspace Role** that permits reading workspace state, terminal output, and artifacts.

**Workspace Collaborator**:
A **Workspace Role** that permits workspace actions while excluding device pairing and role management.

**Workspace Owner**:
A **Workspace Role** with full workspace actions and authority to manage paired devices and collaborators.

**Pane**:
A stable terminal slot in a **Workspace** that can hold successive **Process Sessions**.

**Process Session**:
One launched shell or agent process together with its PTY, **Terminal State**, permission profile, and assigned scratch area.

**Terminal State**:
The authoritative emulated view of a terminal, including its cells, cursor, modes, and scrollback.
_Avoid_: Rendered frame

**Terminal Rendering**:
The client's drawing of **Terminal State** for display.
_Avoid_: Terminal state stream

**Terminal Input Transaction**:
A discrete, source-attributed agent or CLI input to a terminal pane, such as committed text or a paste, that the core serializes for its **Process Session**.
_Avoid_: Sustained control lease

**Terminal Control Lease**:
The temporary right for one human client to send ongoing keyboard and mouse input to a **Process Session**.

**Session Control Conflict**:
A rejected input request caused by another client holding the **Process Session**'s **Terminal Control Lease**.

**Process Permission Profile**:
A set of Rack actions and process file-access bounds assigned to a process launched in a pane.

**Global Process Profile**:
The profile selected in Settings and applied to new shell and agent processes; selecting it suppresses per-launch prompts.

**Observe Profile**:
A **Process Permission Profile** that permits reading workspace data, prevents workspace changes, and permits writes only in an assigned scratch area.

**Workspace Profile**:
A **Process Permission Profile** that permits workspace-changing Rack actions with normal approvals.

**Scratch Area**:
A persistent directory outside the workspace assigned to one **Process Session**, with separate `work/` and `artifacts/` folders. Under the **Observe Profile**, process writes are confined to this area; temporary files do not enter the artifact library.

**Artifact**:
A completed output explicitly published from a process run's **Artifact Folder** and available in the app-wide **Artifact Library**.

**Artifact ID**:
The stable identity that groups immutable **Artifact Versions** of one logical artifact.

**Artifact Version**:
An immutable, published instance of an **Artifact**.

**Artifact Folder**:
A process run's designated subdirectory within its **Scratch Area**; only explicitly published files appear in the **Artifact Library**.

**Artifact Library**:
The app-wide catalog of completed artifacts produced by Rack-managed processes.

**Auto Profile**:
A **Process Permission Profile** under which Rack automatically approves every authorized Rack action within the process's workspace scope, including destructive actions.
_Avoid_: Permission bypass

**Remote Access**:
Self-hosted client access to the Rack Daemon over a direct SSH connection or tunnel, LAN, or Tailscale VPN, without a hosted relay.
