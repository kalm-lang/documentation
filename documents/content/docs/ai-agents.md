---
{"title":"AI agent setup","order":0,"group":"AI tools","description":"Set up the Kalm skill in Codex, Claude Code, OpenCode, or any assistant."}
---

## Automatic setup

Copy this prompt and paste it into your coding agent. It will set up the Kalm skill for the current project.

```text Setup prompt
Set up the Kalm {{site-version}} skill for this project. Download {{skill-url}} and identify the project skill directory for the agent I am using. Save it as kalm/SKILL.md there, keeping any existing project instructions intact. If you cannot install a skill, read {{agent-url}} and follow its Kalm workflow for this session. Tell me what you installed and how I can confirm it is active.
```

## Install in your project

1. Download [SKILL.md]({{skill-url}}){download}.
2. Save it in your project's folder listed below.
3. Open a new session in that project and ask: “Use the Kalm skill. Which Kalm version does this project use, and how should I check it?”

| Agent | Save the skill here |
| --- | --- |
| [Codex](https://developers.openai.com/api/reference/cli) | `.agents/skills/kalm/SKILL.md` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/kalm/SKILL.md` |
| [OpenCode](https://opencode.ai/docs/skills/) | `.opencode/skills/kalm/SKILL.md` |
| [GitHub Copilot](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills) | `.github/skills/kalm/SKILL.md` |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `.agents/skills/kalm/SKILL.md` |

## Website

Paste the prompt below into an online assistant with web access. Include your Kalm version and any code you want it to inspect. A hosted assistant needs a public URL to fetch the guide. A link to localhost is only reachable from your own machine.

```text Website prompt
Read {{agent-url}} and follow the Kalm workflow for this conversation. Use the Markdown links in the guide to look up the relevant syntax. Ask me for my Kalm version if I haven't supplied it. Explain any checks I need to run locally.
```

## Any assistant

Attach the [Kalm agent guide]({{agent-url}}) or paste its contents into the conversation. If the assistant cannot fetch links, also attach the Markdown references for your task.
