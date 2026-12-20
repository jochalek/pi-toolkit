# pi-toolkit

Personal Pi coding agent toolkit. It contains reusable skills for project setup and maintenance.

## Install

Install the package from Git:

```bash
pi install git:github.com/jochalek/pi-toolkit
```

Update installed packages with:

```bash
pi update --extensions
```

Run `/reload` in a running Pi session after an install or update.

## Skills

- `new-project-harness` — Bootstrap a new or existing project with the agent harness files. Invoke it with `/skill:new-project-harness` or ask Pi to set up the project for agent work. The harness templates are based on the MIT-licensed [Walking Labs templates](https://github.com/walkinglabs/learn-harness-engineering/tree/main/skills/harness-creator/templates).
- `project-scope-audit` — Audit and simplify over-specified projects, redundant agent-facing Markdown, and unnecessary comments. Invoke it with `/skill:project-scope-audit` or ask Pi to audit the project scope.

## Add resources

Pi reads resources from standard directories at the package root. Add a directory only when the package needs it:

- `skills/` — reusable skills. Each skill is a directory with a `SKILL.md` file and optional resources.
- `extensions/` — executable Pi extensions.
- `prompts/` — reusable prompt templates.
- `agents/` — subagent definitions for a future orchestration extension.
- `workflows/` — workflow definitions for a future orchestration extension.

`package.json` points Pi to `./skills` through the `pi.skills` field.
