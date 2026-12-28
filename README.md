# Glow-up 3D

A skill for improving 3D scenes one effect at a time, including a nine-step player movement pipeline.

This repository contains the Claude export of Glowup 3d v11.

[Read the skill](skills/glowup-3d/SKILL.md)

[Claude plugin manifest](.claude-plugin/plugin.json)

## Example outcomes

These are illustrative directions based on the skill, not screenshots or claims of completed projects. Apply one effect at a time and check the result.

- **Pirate cove:** add light caustics in shallow water, wet-sand reflections and haze between distant rocks.
- **Jungle:** add shafts of light through the canopy and ground mist to separate the background.
- **Miniature station:** focus depth of field on the train while softly blurring the surroundings.
- **Player movement:** use the nine-step pipeline to inspect timing, body weight and foot contact.
## Installation

### Claude (web or desktop)

Download and extract this repository. ZIP the `skills/glowup-3d` folder itself, so the archive contains `glowup-3d/SKILL.md`.

In Claude, open **Plugins > Add > Upload plugin**, select the ZIP and enable it. Code execution and file creation must be enabled.

[Claude's skill guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

### Coding agents

The [skills CLI](https://github.com/vercel-labs/skills) requires Node.js 22.20 or later. Run this in your project folder:

`npx skills add NaimFr0132/glowup-3d --skill glowup-3d`

Select your agent in the prompt. This installs to the project by default; add `-g` for a user-wide install.

To target one agent, add `-a` and its ID. Example: `npx skills add NaimFr0132/glowup-3d --skill glowup-3d -a codex`

Agent IDs: Claude Code `claude-code`; Codex `codex`; Cursor `cursor`; GitHub Copilot `github-copilot`; Gemini CLI `gemini-cli`; OpenCode `opencode`; Windsurf `windsurf`; Cline `cline`.

For other supported agents, use their IDs from the [full agent list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) with `-a`, or select them interactively.

Open the project in your agent and ask it to use `glowup-3d`. Behavior may vary by agent and version.
