# Skills

This repository holds composable agent skills for each stage of the software development lifecycle (SDLC). It is a Claude Code plugin marketplace with one plugin, `sdlc-skills`.

The base skill is `agent-writing-style`. It combines Amazon-style narrative writing with ASD-STE100 Simplified Technical English (STE). Other skills in the plugin name it as their writing standard, so the plugin ships all skills together.

## Skills

| Skill | Purpose |
| :- | :- |
| `agent-writing-style` | The shared writing standard for specs, design docs, pull requests, commit messages, release notes, runbooks and incident reviews. |

## Before and after

Before: "We significantly improved the robustness of the CI pipeline by utilizing various caching strategies, which should help developers move faster."

After: "We added dependency caching to the continuous integration (CI) pipeline. Median build time fell from 14 minutes to 6 minutes over 300 builds. Each engineer now waits about 40 fewer minutes each day."

## Install in Claude Code

Add the marketplace, then install the plugin:

```
/plugin marketplace add TemperateGrassland/skills
/plugin install sdlc-skills@temperategrassland-skills
```

You can also run the same steps from your shell:

```bash
claude plugin marketplace add TemperateGrassland/skills
claude plugin install sdlc-skills@temperategrassland-skills
```

Claude Code prefixes plugin skills with the plugin name. Run the base skill as `/sdlc-skills:agent-writing-style`.

## Install on claude.ai

1. Download the `plugins/sdlc-skills/skills/agent-writing-style` folder and compress it as a zip file. The zip must contain the `agent-writing-style` folder with `SKILL.md` inside it.
2. In claude.ai, open Settings, then Capabilities.
3. Upload the zip file under Skills.

## Write a skill that uses the writing standard

Add this line to the new skill's `SKILL.md`:

> Write all prose to the `agent-writing-style` skill.

The calling skill sets the document type and structure. The writing skill controls the words and sentences.

## Versions

Each release has a git tag, such as `v0.1.0`. The plugin version is in `plugins/sdlc-skills/.claude-plugin/plugin.json`.

## License

MIT. See [LICENSE](LICENSE).
