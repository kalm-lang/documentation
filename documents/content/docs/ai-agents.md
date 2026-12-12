---
{"title":"AI agent setup","order":0,"group":"AI tools","description":"Set up the Kalm skill in Codex, Claude Code, OpenCode, or any assistant."}
---

## Automatic setup

```text Setup prompt
Set up the Kalm skill for this project. Download {{skill-url}} and identify the project skill directory for the agent I am using. Save it as kalm/SKILL.md there, keeping any existing project instructions intact. If you cannot install a skill, read {{agent-url}} and follow its Kalm workflow for this session. Tell me what you installed and how I can confirm it is active.
```

## Codex

1. Save [SKILL.md](/skills/kalm/SKILL.md) as `.agents/skills/kalm/SKILL.md` in your project.
2. Open the project in a fresh Codex session and ask “Use the Kalm skill to identify this project's Kalm version and how to check it.”

[Codex project skill locations](https://developers.openai.com/api/reference/cli)

## Claude Code

1. Save [SKILL.md](/skills/kalm/SKILL.md) as `.claude/skills/kalm/SKILL.md` in your project.
2. Start Claude Code from the project directory and invoke `/kalm` with a task, such as checking the project's Kalm version.

[Claude Code skills](https://code.claude.com/docs/en/skills)

## OpenCode

1. Save [SKILL.md](/skills/kalm/SKILL.md) as `.opencode/skills/kalm/SKILL.md` in your project.
2. Start OpenCode in the project and ask it to load the `kalm` skill and identify the project's check command.

[OpenCode skills](https://opencode.ai/docs/skills/)

## Any assistant

Give the assistant the [Kalm agent guide](/agent.md) and ask it to follow the workflow. If it cannot open links, attach the file. The guide includes a sitemap with direct links to the raw Markdown references.
