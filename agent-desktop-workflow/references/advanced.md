# Targeted observation and optional workflows

Read only the section relevant to the current obstacle. Confirm command flags through the installed help.

## Thin, partial, or ambiguous trees

| Observation | Targeted response |
|---|---|
| `complete: false`, truncation, or identity unproven | Narrow the observation scope or raise its time budget, then obtain a complete identity check before acting |
| Boundary containers have `children_count` | Drill with `snapshot --root` or adjust depth |
| A fresh Chromium/Electron read exposes only a small shell | Follow the installed platform guide for accessibility settling and take a fresh snapshot with an appropriate budget |
| Window metadata confirms minimization, sometimes with coordinates near `-32000` on Windows | Restore the intended window, then take a fresh snapshot |
| The platform guide identifies occlusion during accessibility settling | Make the target visible within the task's focus authorization, then observe again |
| Interactive-only output loses labels or row context | Read that region with static text included |
| Identical controls remain ambiguous in a complete observation | Select a semantically unique route or an already-authorized supported physical/visual route |

Read only the needed bundled reference, such as `agent-desktop skills get desktop commands-observation` or `agent-desktop skills get windows chromium-and-electron`, when the installed skill list provides it. Use returned evidence to distinguish settling, depth limits, and absent accessibility exposure. A longer wait addresses settling, while drill-down addresses depth.

Apply `Recover from evidence` in [../SKILL.md](../SKILL.md) across these branches. Set observation timeouts for the expected initialization period within any task deadline. For explicit monitoring, follow the user's completion condition and a suitable poll interval, retaining the failure record across polls.

## Electron and CDP

Use accessibility for the running app and native menus, dialogs, and windows. For dense web content, evaluate CDP when the installed `launch` help supports it and a compatible client is available.

For a custom-rendered region with missing accessibility, assess the visual route. Enter CDP after confirming Chromium/Electron content and a compatible endpoint or supported fresh launch. Window class names and sparse trees alone leave that support unconfirmed.

1. Discover an installed client, such as `agent-browser`, or an existing host-provided CDP integration. Read its own instructions and capabilities.
2. Check application state and the approved task scope. Fresh-launch CDP requires preserving existing work before any authorized close or restart. Reuse a compatible endpoint already provided by the host when available.
3. When using `agent-desktop launch --cdp`, capture the actual endpoint and port from its result. Follow the installed guide for app identifiers and launch arguments.
4. Hand web content to the discovered client. Keep native dialogs and window operations on the desktop path. Keep each tool's refs in its own namespace.
5. Inspect the launch delivery state on failure. An endpoint timeout can leave the application running. Account for task-created debugging exposure when concluding the task, preserving the user's application state.

Client installation and persistent connection setup require authorization covering that work. With the basic CLI environment, continue through supported accessibility operations where possible.

## Images, coordinates, and Canvas

Prefer semantic alternatives such as a layer panel when they identify the intended object. For visual targeting, start with an `agent-desktop` window screenshot and the host's image reader. When the installed version and platform permit the needed physical input, use the CLI's headed gesture, such as `--headed mouse-click --xy X,Y`, within the user's authorization. Computer Use or another compatible visual tool is an optional supplement for a concrete capability gap.

Keep the installed guide's support limits. For example, v1.1.0 Windows troubleshooting lists fully custom-rendered UI as out of scope for its accessibility workflow. Raw coordinate input can be evaluated and verified in a specific scene; it does not restore missing semantics or establish general Canvas support. A screenshot alone proves no interaction capability. Reject a capture that disagrees with the intended visible scene before selecting coordinates.

For screenshot verification, obtain a task-local image through a documented screenshot command and open it with the current host's image-reading capability. An image path or base64 string becomes visual evidence only after the host has actually displayed or interpreted its pixels. If that capability is unavailable, use accessible state or task output for verification and report the remaining gap.

For an authorized visual interaction route, establish all of the following before input.

- A fresh screenshot shows the intended target and window.
- The visual tool's coordinate system is known. When it uses `agent-desktop` absolute screen coordinates, map screenshot origin and scale to physical screen pixels using live window/display information.
- Account for crop offsets, resized previews, invisible window borders, display scaling, negative coordinates, and multiple monitors. Corroborate capture origin and scale; window bounds alone may not establish them. Do not multiply pixels by DPI again when the capture already uses physical screen pixels.
- Confirm the intended window and visibility. Raw `--xy` input carries screen coordinates and relies on separately established window state.
- Take a fresh screenshot and recheck mapping after moving or resizing the window, changing zoom or display scaling, crossing displays, scrolling, or any other geometry change.

Choose short, observable interactions and verify each meaningful result with a fresh image or accessible post-state. Reuse that post-action image for the next step only while geometry remains current. Capture and expand evidence on demand; avoid continuous screenshot or full-tree loops. Use visible task outcomes for Canvas work. Report a verification gap when the image or output cannot establish the effect. Keep OS input restrictions and each tool's operating instructions in force.
