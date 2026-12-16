# Python Coding Style

A portable [Agent Skill](https://agentskills.io) — an open standard, not tied to
any single agent — capturing a project-wide Python coding style. See
[`SKILL.md`](.agents/skills/python-coding-style/SKILL.md) for the conventions.

## Installing

A skill is a folder containing a `SKILL.md`; the folder name must match the
`name` field in the frontmatter. Drop this folder into whichever skills
directory your agent reads, for example:

`.agents/skills/` (or `~/.agents/skills/`)

```
<your-project>/
└── .agents/skills/python-coding-style/
        └── SKILL.md
```

Supported by many AI agents, including Claude Code, Copilot, OpenCode, Goose, gptel-agent, and even more — see the
[client list](https://agentskills.io/clients).
