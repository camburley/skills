# Agent Skills

Drop-in skill files for AI agents. Install with one command or copy paste into your agent's chat.

## Install

```bash
npx skills add camburley/skills
```

Or copy any SKILL.md and paste it into your agent's conversation (Slack, WhatsApp, SMS, terminal).

## Available Skills

| Skill | What It Does | Quick Install |
|-------|-------------|---------------|
| [gemma4-local](./gemma4-local/) | Run Google's Gemma 4 locally. No API, no cloud, no cost. | `npx skills add camburley/skills@gemma4-local` |
| [qwen35-local](./qwen35-local/) | Run Alibaba's Qwen 3.5 locally. Near-Opus reasoning on consumer hardware. | `npx skills add camburley/skills@qwen35-local` |

## How to Use

**Option A: Install via CLI (recommended)**
```bash
npx skills add camburley/skills@gemma4-local
```

**Option B: Copy paste**
1. Open the skill folder
2. Copy the contents of SKILL.md
3. Paste into your agent's chat
4. Your agent reads the instructions and sets things up

Works with: Claude Code, Cursor, Codex, Copilot, Cline, Windsurf, Gemini, OpenCode, Roo, and any agent that reads markdown.

## About

Built by [Cam Burley](https://www.linkedin.com/in/camburley/). More skills coming.

Follow for agent-native content: skills, tools, and the shift to local AI.
