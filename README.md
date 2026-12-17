# Coding Style

A portable [Agent Skill](https://agentskills.io) — an open standard, not tied to
any single agent — holding shared coding conventions with per-language details
under `references/`. See [`SKILL.md`](.agents/skills/coding-style/SKILL.md).

Currently covers Python and Rust; more languages (C++, ...) can be added as new
files under `references/`.

## Installing

A skill is a folder containing a `SKILL.md`; the folder name must match the
`name` field in the frontmatter. Drop this folder into whichever skills
directory your agent reads, for example:

- goose: `.agents/skills/` (or `~/.agents/skills/`)
- Claude Code: `.claude/skills/` (or `~/.claude/skills/`)

```
<your-project>/
└── .agents/skills/coding-style/
        ├── SKILL.md
        └── references/
            ├── python.md
            └── rust.md
```

Supported by many agent products, including Claude Code, Cursor, Gemini CLI,
GitHub Copilot, VS Code, OpenCode, and goose — see the
[client list](https://agentskills.io/clients).
