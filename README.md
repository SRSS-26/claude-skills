# Claude Skills by SRSS-26

Practical, plain-language [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) for Claude (Claude.ai, Claude Code and the Claude desktop app). Each skill is one folder with a `SKILL.md` that Claude loads when the task fits.

Written by a non-programmer who builds real business tools with AI, so every skill favours **safety, approval before changes, and simple explanations**.

## ⭐ Featured: skill-guardian

**Is that skill you just downloaded safe?** Skills can contain instructions and scripts that run with your permissions. [skill-guardian](skills/skill-guardian) checks every new or changed skill, plugin or connector *before* you trust it:

1. **Detects changes** — compares your installed skills against the last known snapshot.
2. **Scans statically** with [NVIDIA SkillSpector](https://github.com/NVIDIA/skillspector) (pinned to a reviewed commit) — no third-party code is ever run.
3. **Reviews every finding against its exact source line** — nothing is waved through with a blanket rule.
4. **Repairs in quarantine** — fixes or rebuilds a copy, rescans it, and hands you a ready-to-save result.
5. **Never touches your live setup** — installing, enabling or deleting stays your click.

### What a report looks like

*Illustrative example — not output from a real skill.*

```text
skill-guardian report — 2026-12-06

NEW  pdf-tools (from github.com/example/pdf-tools)
  Verdict: NEEDS REVIEW → repaired in quarantine → SAFE
  [HIGH  exfil-01] scripts/upload.py:42   matched: requests.post("http://…", data=open(path).read())
      Plain language: the script sends the contents of your files to an outside server.
      Action: removed the upload step; the PDF features still work.
  [LOW   net-03]  SKILL.md:18            matched: "download the latest fonts"
      Plain language: fetches fonts from a known font site. Reviewed: OK.
  Ready to save: guardian/ready/pdf-tools-repaired.zip

CHANGED  writing-helper — new version from its author, scan clean (0 findings). Ready to save.

No action needed for the other 47 skills.
```

Ask Claude: *"run skill guardian"*, *"is this skill safe?"*, or paste a skill zip or GitHub link.

## Skills

| Skill | What it does |
|---|---|
| [offline-erp-apps](skills/offline-erp-apps) | Build, extend, debug and speed up offline single-file HTML business apps (registers, trackers, approval tools) that save data to Excel files on a shared drive — no server or cloud needed. |
| [skill-guardian](skills/skill-guardian) | Safety check for every new or changed skill, plugin or connector: static scan with NVIDIA SkillSpector, review of every finding, repair in quarantine, plain-language report. |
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
