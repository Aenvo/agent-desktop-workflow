# Runtime and portability

Read this for command discovery, launcher notices, shell adaptation, window identity, session scope, or desktop sharing.

## Discover and preserve the environment

Use the current shell's discovery mechanism, such as `Get-Command agent-desktop` in PowerShell or `command -v agent-desktop` in a POSIX shell. Resolve multiple matches before mixing observations and actions. If a PowerShell launcher is blocked, inspect discovered sibling executable or command launchers and the host policy before choosing one.

Obtain application names, window ids, and launch identifiers from live app/window listings and the installed platform guide. Use system installation metadata for an executable path when launching requires one. Carry returned values as arguments through the host's safe quoting or argument-list mechanism.

Reuse a recently confirmed window id within a continuous short workflow. Refresh `list-windows` after window recreation, app restart, a long interruption, or `WINDOW_NOT_FOUND`. Match the intended app and window again, then take a fresh snapshot for its refs. Windows ids derive from window handles and follow the window's lifecycle.

Respect existing `AGENT_DESKTOP_HOME` and session context. Read the effective state root from `status`. Scope any necessary environment changes to the task's command processes. A variable set in one shell invocation may disappear before the next invocation.

Keep the resolved executable identity, guide/help content, and stable capability findings in the active task context. Reuse documentation across tasks while that identity and content remain available. Refresh live permissions, window state, and endpoint availability when relevant. After context loss, reload only the missing guidance needed for the pending operation.

## Launcher overhead

On a Node-launcher notice or unexpected repeated-call latency, inspect the resolved entry once. Windows npm can have native `.ps1` and `.cmd` launchers alongside an extensionless POSIX shim that still starts Node. Establish install-script status from the relevant installed launchers. A notice from one path establishes that path's use of Node.

Prefer an existing verified native entry for repeated calls. Discover its location from the selected launcher or local package metadata and check its version. For a POSIX shell on Windows, use a compatible runner for that discovered native or command entry. Retain the selection in task context. Consider authorized package repair when the required launcher is missing or broken. Measure latency only when it matters, with repeated comparable read-only commands.

## Session scope across command processes

For independent multi-step tasks, create an isolated snapshot namespace. When supported, `session start --no-trace` provides a task session with minimal recording. Read the installed help for optional flags. Capture `data.session_id` and pass `--session` on each subsequent command.

PowerShell example, after confirming the flags in the installed help.

```powershell
$reply = agent-desktop session start --no-trace | ConvertFrom-Json
if (-not $reply.ok) {
    throw 'Session creation failed. Inspect the JSON error.'
}
$sessionId = $reply.data.session_id
agent-desktop --session $sessionId status
```

Retain that id in task context when later commands use fresh shells. Parse activation fields as data and construct the command arguments yourself. Keep snapshots, `find`, actions, and verification in the same session. A snapshot-qualified ref still requires its owning session.

End sessions created by this task when their work finishes. Leave shared sessions under their owner's lifecycle. Apply cleanup only to task-owned disposable artifacts within the user's authorized scope.

## Shell and path handling

- Quote refs in PowerShell, for example `'@s8f3k2p9:e1'`. Replace the example with a returned ref. Use `ConvertFrom-Json` when extracting structured values.
- POSIX hosts can inspect JSON through their existing tools or agent output reader. Additional parsers are optional.
- Resolve this skill's resources relative to its loaded directory. Obtain machine and application paths at runtime.
- Put screenshots and temporary artifacts in a unique task-owned directory supplied by the host, or created under the system temporary directory. Pass a resolved path when a command requires an absolute one.
- Keep screenshot scope to the needed window or region. Enable diagnostic tracing when it serves the task. Handle artifacts under the host's data rules.

## Shared desktop

Give independent tasks distinct session namespaces. In an existing multi-agent session, follow the installed `--agent-id` rules. Prefer full qualified refs from each agent's own observations.

The tool's interaction lock coordinates individual actions. Coordinate a multi-step read, edit, and verify sequence at the host/task level, especially when several agents target one window. Reobserve after another actor changes shared UI state. Plan focus-sensitive and physical-input work sequentially with other desktop users.

Discover platform differences from the installed platform guide. Confirm desktop-session access, permission states, elevation compatibility, and any X11 or Wayland input limits before the relevant operation.
