# Claude Skills by SRSS-26

Practical, plain-language [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) for Claude (Claude.ai, Claude Code and the Claude desktop app). Each skill is one folder with a `SKILL.md` that Claude loads when the task fits.

Written by a non-programmer who builds real business tools with AI, so every skill favours **safety, approval before changes, and simple explanations**.

## Skills

| Skill | What it does |
|---|---|
| [offline-erp-apps](skills/offline-erp-apps) | Build, extend, debug and speed up offline single-file HTML business apps (registers, trackers, approval tools) that save data to Excel files on a shared drive — no server or cloud needed. |
| [skill-guardian](skills/skill-guardian) | Safety check for every new or changed skill, plugin or connector: static scan with NVIDIA SkillSpector, review of every finding, repair in quarantine, plain-language report. |
| [resource-scout](skills/resource-scout) | Monthly check of your AI resource list: flags archived, stale or vulnerable repos and finds new skills, MCP servers and free AI APIs — recommendations only, nothing installed. |
| [project-memory](skills/project-memory) | Keeps a `PROJECT_MEMORY.md` of dated decisions, fixes and handoffs so any AI coding tool can pick up past work. |
| [bangladesh-monetization-check](skills/bangladesh-monetization-check) | Checks whether an income program, platform or payment route actually works for a creator living in Bangladesh, using dated official sources. |

## Install

**Claude.ai / desktop app:** download a skill folder, zip it (with `SKILL.md` at the top of the zip), then upload it under *Settings → Capabilities → Skills*.

**Claude Code:** copy a folder into `~/.claude/skills/` (personal) or `.claude/skills/` in your project:

```bash
git clone https://github.com/SRSS-26/claude-skills
cp -r claude-skills/skills/project-memory ~/.claude/skills/
```

## Safety

These skills never install, delete, pay for or connect anything without asking first. Read any skill before you install it — including these.

## Contributing

Issues and pull requests are welcome: bug reports, clearer wording, new country checks for `bangladesh-monetization-check`, or new skills that follow the same "ask before changing anything" rule. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT — see [LICENSE](LICENSE).
