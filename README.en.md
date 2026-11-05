<p align="center">
  <img src="docs/assets/logo.png" alt="Agent Desktop Workflow logo" width="108" />
</p>

<h1 align="center">Agent Desktop Workflow</h1>

<p align="center">
  <strong>A practical desktop workflow for AI agents.</strong><br>
  Semantic first · Visual when needed · Verify results · Bounded recovery
</p>

<p align="center"><a href="README.md">简体中文</a> · English</p>

<p align="center">
  <img src="docs/assets/workflow.png" alt="Observe, act, verify: read the accessibility tree or a window screenshot, act through semantic controls or physical input, then check live state or saved output" width="960" />
</p>

**Agent Desktop Workflow** is a lightweight skill for use with [agent-desktop](https://github.com/vercel-labs/agent-desktop). It helps an agent work through a few questions: Is the local environment ready? How should it read the interface? Which action route fits? How will it check the result?

After clicking Export, for example, the agent still needs to check that the file was saved. If a UI read is incomplete, it should try another way to observe it. If recovery attempts produce no progress, it should stop that route.

This is an independent community workflow, not an official Vercel project. The illustration explains the workflow; it is not a runtime screenshot or evidence of results.

## Quick start

### 1. Send this to your agent

Copy the entire prompt below to an agent that can run local commands. Ask it to check the environment, install what is missing, and verify the setup. Desktop operation also requires access to your local graphical session; the visual route needs image-reading capability.

```text
Install and configure Agent Desktop Workflow for the current agent:
https://github.com/Aenvo/agent-desktop-workflow

1. Check for a working local agent-desktop CLI and reuse it.
   If it is missing, install it following the official instructions:
   https://github.com/vercel-labs/agent-desktop
2. Install the workflow repository's complete agent-desktop-workflow/
   directory where the current agent discovers skills. Preserve any
   existing customizations.
3. Read the installed SKILL.md, run agent-desktop version and
   agent-desktop status, and check whether the host discovers the skill.
4. Report the CLI version, skill location, and verification results.
   Explain any system permission grants or session refresh I need to do.
```

<details>
<summary>Manual installation and troubleshooting</summary>

**Step 1: Install the CLI.** Reuse a working installation. With Node.js 18+ and npm available, you can use the upstream command:

```bash
npm install -g agent-desktop
```

See the [agent-desktop installation guide](https://agent-browser.dev/desktop/installation) for other installation methods, platform requirements, and install-script restrictions.

**Step 2: Install the skill.** Download or clone this repository. Copy the entire **`agent-desktop-workflow/` directory** into a skill directory supported by the current agent, keeping `SKILL.md`, `agents/`, and `references/`. Compare an existing directory with the same name and preserve customizations before updating it.

**Step 3: Check the result.** Read the installed `SKILL.md` and run:

```bash
agent-desktop version
agent-desktop status
```

Then check whether the host discovers the skill. Copying the files and loading the skill need separate checks; refresh the skill list or start a new session if needed. Desktop permissions and supported actions follow the version-matched guides returned by your local CLI. Complete any system permission grants as required by your platform.

No extra global `AGENTS.md` rules or mandatory MCP setup are required. The host needs skill loading and local command execution; the visual route also needs image-reading capability.

</details>

### 2. Give it a concrete task

Once installed, you can start an export task like this:

```text
Use agent-desktop-workflow to inspect the current drawing application,
find its export action, export this test design as a PNG to the desktop,
and verify that the file was saved successfully.
```

Hosts with explicit skill invocation can also use `$agent-desktop-workflow`.

### 3. Check and update the skill

Send this prompt to your agent to check the project repository for updates:

```text
Check agent-desktop-workflow for updates using its project repository:
https://github.com/Aenvo/agent-desktop-workflow
Compare the local installation with the remote content. Report versions,
changes, and local modifications. Only check; do not change files.
```

When the conversation already identifies this skill, "check for updates" is enough. If the target is unclear, first establish which application or skill the request concerns.

To install an update, send:

```text
Update agent-desktop-workflow and preserve existing customizations.
Report the source version, installation location, and discovery results.
```

Checks prefer the latest published, non-prerelease Release. Without one, they compare the default branch and report its commit. File contents are compared even when version numbers match; older installations without a version are reported as unversioned. Network failures or missing information are reported as incomplete checks, not as proof that no update exists.

Updates follow the existing installation method: use recorded manager provenance when available, or update the relevant manual-copy directory with a recoverable copy and retained customizations. This entrypoint maintains the skill itself; ask separately to upgrade the agent-desktop CLI. Ordinary desktop tasks do not trigger background update checks.

The detailed workflow lives in the on-demand [update module](agent-desktop-workflow/references/updates.md), with only a short route in `SKILL.md`.

## What it asks the agent to check

The upstream tool already provides scoped observation, semantic actions, and retry guidance. This skill brings environment discovery, route selection, result verification, and failure recovery into a reusable workflow for the agent to follow throughout a task.

1. **Check the environment.** Resolve the CLI from the current shell and check its version, permissions, and bundled guides. Reuse loaded guides while the executable, version, and platform remain unchanged.

2. **Read the relevant part of the UI.** Use `find` for a known control. Start with a skeleton or scoped region for a complex UI, preserving completeness, truncation, and target identity evidence so an incomplete read is not mistaken for absence.

3. **Choose a suitable route.** Prefer accessibility semantics for ordinary controls. Evaluate window screenshots with supported physical input or a compatible CDP client when needed.

4. **Verify the actual result.** After a command succeeds, check fresh UI state, images, or the actual saved file. Verify action delivery and task completion separately.

5. **Recover from evidence.** Inspect effects and safe-retry conditions first. Stop a route after two recovery attempts without material progress. Reconsider it only after a relevant state or prerequisite change has been verified.

## When the agent needs to see the screen

**Window screenshot → Read the image → Check coordinates and window → One physical action → Verify**

Evaluate semantic alternatives, such as a layer panel, when available. When visual targeting is needed, prefer `agent-desktop` window screenshots and the host's image reader. Choose physical input according to the installed version, platform support, and task authorization.

Before input, establish how image positions map to screen coordinates, accounting for capture offsets, display scaling, negative coordinates, and multiple displays. If the capture already uses physical pixels, do not multiply by DPI again. After each meaningful action, check a fresh image or accessible state.

Capture again and recheck mapping after moving or resizing a window, changing canvas zoom or display scaling, crossing displays, scrolling, or other geometry changes. A post-action image can support the next step while the scene and window geometry remain current. Capture on demand; a continuous screenshot loop or extra OCR is not required.

Computer Use is an optional supplement for a concrete capability gap. CDP also needs a compatible app, endpoint, and client. Confirm these conditions before choosing a route; see [visual and advanced routes](agent-desktop-workflow/references/advanced.md) for details.

## Requirements and validation scope

- **Portable across hosts, with setup checks.** The skill uses Markdown and CLI commands; `agents/openai.yaml` is optional Codex UI metadata. Each host determines how skills are loaded, so confirm discovery in the target environment.
- **No additional runtime dependencies in the skill itself.** The core consists of five text files, with a short entrypoint and three references covering runtime details, visual work, and updates, read as needed. Desktop operation still requires agent-desktop, host capabilities, and the relevant system permissions.
- **Environment details are resolved at runtime.** CLI, app, window, session, and temporary file locations are not fixed to one machine's paths. Check the prerequisites again when moving to another machine.
- **Canvas still has limits.** Raw coordinate input applies only to a scene with established window identity and coordinate mapping. It does not add Canvas semantics or guarantee access to arbitrary custom-rendered interfaces.
- **Validation is currently limited.** Local experiments used Windows and agent-desktop `1.1.0`. They did not cover macOS, Linux, multiple displays, or other scaling combinations, and establish no general success rate or token savings.
- **Task authorization still applies.** The skill grants no desktop permissions and bypasses no host policy. The README provides setup instructions; the skill's everyday operation workflow excludes CLI installation and persistent configuration.

## Contents and license

The installable directory is [agent-desktop-workflow/](agent-desktop-workflow/), with [SKILL.md](agent-desktop-workflow/SKILL.md) as its entrypoint. Experimental screenshots, logs, test files, and machine configuration are excluded from the repository.

Command behavior comes from the upstream [agent-desktop documentation](https://agent-browser.dev/desktop) and local bundled guides.

[MIT License](LICENSE)
