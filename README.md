# Agent Skills

Reusable agent skills for Codex and compatible agents. Each skill lives in its own directory and has a required `SKILL.md` entrypoint.

**Bahasa Indonesia:** [README.id.md](README.id.md)

## Available skills

| Skill | Purpose |
| --- | --- |
| [`atomic-commits`](skills/atomic-commits/SKILL.md) | Split task-related code changes into focused, reviewable, traceable Git commits with safety checks. |
| [`audit-to-subtasks`](skills/audit-to-subtasks/SKILL.md) | Convert audit findings into an indexed folder of agent-ready Markdown task briefs with dependencies and verification. |

## Install in Codex

Inside Codex, ask the skill installer:

```text
$skill-installer install https://github.com/yawpie/agent-skills/tree/main/skills/atomic-commits
$skill-installer install https://github.com/yawpie/agent-skills/tree/main/skills/audit-to-subtasks
```

If the skill is not detected after installation, restart Codex.

Alternatively, clone this repository and copy the desired folder from `skills/` into `~/.codex/skills/` (Windows: `%USERPROFILE%\.codex\skills\`).

## Usage

Explicitly invoke `$atomic-commits` when asking Codex to organize changes into separate commits, or describe a task that matches the skill's metadata. The skill does not commit changes unless you authorize commits.

Example:

```text
$atomic-commits Organize these changes into logical Conventional Commits, run appropriate checks, and commit only files belonging to this task.
```

Use `$audit-to-subtasks` to turn an existing audit into a remediation folder (planning only by default):

```text
$audit-to-subtasks Convert docs/audit.md into audit-remediation/, with an index and one independently verifiable Markdown file per task. Preserve finding IDs and dependencies.
```

## Repository layout

```text
agent-skills/
├── README.md
├── README.id.md
├── LICENSE
├── CONTRIBUTING.md
└── skills/
    ├── atomic-commits/
    │   └── SKILL.md
    └── audit-to-subtasks/
        ├── SKILL.md
        ├── agents/openai.yaml
        └── references/
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Each proposed skill should have a narrow responsibility, valid YAML frontmatter with `name` and `description`, and clear guardrails.

## License

MIT, see [LICENSE](LICENSE).
