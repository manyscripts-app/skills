# ManyScripts skills

Agent skills for [ManyScripts](https://www.manyscripts.com): transcripts of TikTok, YouTube, Instagram, X, Facebook, Xiaohongshu (RedNote), Bluesky and LinkedIn videos, for AI agents and app code.

## Install

```bash
npx skills add manyscripts-app/skills
```

Works with Claude Code, Codex, Cursor, Gemini CLI and the other agents the [skills CLI](https://github.com/vercel-labs/skills) supports.

## Skills

| Skill | What it does |
|---|---|
| [`manyscripts-setup`](skills/manyscripts-setup/SKILL.md) | Connects the ManyScripts MCP server to your AI app, or sets up an API key for your code |
| [`manyscripts-transcribe`](skills/manyscripts-transcribe/SKILL.md) | Gets the transcript, timings, caption and stats from a video link, through MCP or the REST API |

## Links

- MCP server: `https://www.manyscripts.com/api/mcp` (OAuth, works on the Free plan)
- REST API spec: https://www.manyscripts.com/api/v1/openapi.json (Pro or Studio)
- Docs for AI tools: https://www.manyscripts.com/llms.txt

## License

Copyright (c) 2026 ManyScripts. All rights reserved.
