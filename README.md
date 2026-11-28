# hurry-up

Move faster. Avoid overengineering.

[![MIT License](https://img.shields.io/github/license/KageRyo/hurry-up.skill)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/KageRyo/hurry-up.skill)](https://github.com/KageRyo/hurry-up.skill/commits/main/)

`hurry-up` is a small behavior skill for AI coding agents. It keeps work focused on the smallest correct change, favors existing project patterns, limits exploration and validation to what the task needs, and leaves unrelated issues for a brief note.

## Install

### Ask your agent to install it

Open your project and paste the prompt below into a coding agent with access to your project files.

```text
Install hurry-up from https://github.com/KageRyo/hurry-up.skill for my current project.
Read the repository's installation instructions and use your client's documented project-level install method.
Install the repository's root SKILL.md as hurry-up.
If this agent uses project rules, follow the README's rules setup.
Keep any existing installation or instructions and tell me if the destination is already in use.
Verify the installed file and, if available, check the agent's skill list.
Report the installed path and how to invoke it. If you can't install it here, give me the manual steps.
```

### Install manually

Copy this repository's root `SKILL.md` to the location your coding agent uses.

| Agent | Setup |
| --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/hurry-up/SKILL.md` in your project. Invoke with `$hurry-up` or let Codex select it when relevant. |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/hurry-up/SKILL.md` in your project. Invoke with `/hurry-up` or let Claude Code load it when relevant. |
| [Google Antigravity CLI (`agy`)](https://antigravity.google/docs/skills/#cli-skill-locations) | `.agents/skills/hurry-up/SKILL.md` in your project or `~/.gemini/config/skills/hurry-up/SKILL.md` for all projects. Run `/skills reload` in an open session and invoke with `/hurry-up`. |
| [Claude.ai](https://code.claude.com/docs/en/skills) | Upload the skill folder through Claude's Skills settings, or paste the instructions into a [Project](https://support.anthropic.com/en/articles/9517075-what-are-projects). |
| [Grok Build](https://docs.x.ai/build/features/skills-plugins-marketplaces) | `.grok/skills/hurry-up/SKILL.md` in your project. Invoke with `/hurry-up` or let Grok load it when relevant. |
| [Cursor](https://docs.cursor.com/context/rules-for-ai) | Copy the instructions into `.cursor/rules/hurry-up.mdc` or the root `AGENTS.md`. |
| DeepSeek | In a coding client that uses DeepSeek, add the instructions to the client's repository rules. With the [Chat Completions API](https://api-docs.deepseek.com/api/create-chat-completion/), put them in the system message. |

For Codex or Antigravity CLI, run this from your project root. Replace the source path with the location of your clone.

```sh
mkdir -p .agents/skills/hurry-up
cp /path/to/hurry-up.skill/SKILL.md .agents/skills/hurry-up/SKILL.md
```

For Cursor, start `.cursor/rules/hurry-up.mdc` with this rule metadata, then paste the instructions from `SKILL.md` below it:

```md
---
description: Keep coding tasks focused and avoid overengineering.
alwaysApply: true
---
```

Other agents can use the same instructions through their native skill directory, repository instructions, custom rules, or a system or developer prompt. See your agent's documentation for where to put them.

## License
Released under the [LICENSE](LICENSE). Copyright © 2026 Chien-Hsun Chang.
