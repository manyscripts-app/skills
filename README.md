# Video transcript skills for AI agents (TikTok, YouTube, Instagram, X)

These agent skills let Claude Code, Cursor, Codex, Gemini CLI and other AI agents get the transcript of a video from its link. They work with TikTok, YouTube (Shorts, long videos and livestreams), Instagram Reels, X, Facebook, Xiaohongshu (RedNote), Bluesky and LinkedIn, and they read the text of Threads posts. The transcripts come from [ManyScripts](https://www.manyscripts.com), through its MCP server or its REST API.

## Install

```bash
npx skills add manyscripts-app/skills
```

This works with every agent the [skills CLI](https://github.com/vercel-labs/skills) supports.

### Claude Code plugin

The plugin adds the skills, the MCP server and 2 slash commands in one step:

```
/plugin install manyscripts --marketplace manyscripts-app/skills
```

On older Claude Code versions:

```
/plugin marketplace add manyscripts-app/skills
/plugin install manyscripts@manyscripts-app
```

Then type `/manyscripts:transcript` and a video link, or `/manyscripts:creator` and a creator's name or video links.

## Skills

| Skill | What it does |
|---|---|
| [`video-transcript`](skills/video-transcript/SKILL.md) | Gets the transcript, timings, caption and stats from a video link, through MCP or the REST API |
| [`creator-analysis`](skills/creator-analysis/SKILL.md) | Reads 5 to 10 of a creator's videos and explains their hooks, structure, length and top videos, then suggests new ideas in their style |
| [`manyscripts-setup`](skills/manyscripts-setup/SKILL.md) | Connects the ManyScripts MCP server to your AI app, or sets up an API key for your code |

## Platforms

| Platform | What it reads |
|---|---|
| TikTok | Videos and photo posts |
| YouTube | Shorts, long videos and livestreams |
| Instagram | Reels, video posts and carousels |
| X (Twitter) | Video posts |
| Facebook | Videos, Reels, Watch and Live replays |
| Xiaohongshu (RedNote) | Video notes and photo notes |
| Bluesky | Video posts |
| LinkedIn (beta) | Public video, document and picture posts |
| Threads | Text posts and the author's follow-ups, or the speech in a video |

Photo posts, carousels and documents are read through MCP. The REST API reads videos and Threads posts only.

## FAQ

### Does it work when a video has no captions?

Yes. ManyScripts uses the captions when the video has them and transcribes the audio when it does not.

### Do I need an API key?

Not for MCP. Your AI app opens a sign-in page the first time it uses ManyScripts. The REST API, for your own code, uses a key from your ManyScripts dashboard.

### Is there a free plan?

Yes. A free account gets 5 transcripts a day through MCP, for videos up to 20 minutes. Pro ($10 a month) gives 500 a day. The REST API needs its own API plan (from $7 a month) or a credit top-up; Pro and Studio do not include it. See the [API plans](https://www.manyscripts.com/developers#api-plans).

### Can it search YouTube?

Yes, on Pro and Studio, with the `searchYouTubeVideos` tool.

### What else can the MCP server do?

It has 4 tools. `extractTranscript` reads one link. `startBulkTranscriptJob` runs a list of links as one batch. `listCreatorVideos` lists a TikTok or YouTube creator's recent videos. `searchYouTubeVideos` finds YouTube videos on a topic.

## Links

- Developer page (API keys, plans, examples): https://www.manyscripts.com/developers
- MCP server: `https://www.manyscripts.com/api/mcp` (OAuth, works on the Free plan)
- One-command setup for your AI apps: [manyscripts-app/cli](https://github.com/manyscripts-app/cli)
- REST API spec: https://www.manyscripts.com/api/v1/openapi.json (needs an API plan or a credit top-up)
- Docs for AI tools: https://www.manyscripts.com/llms.txt

## License

Copyright (c) 2026 ManyScripts. All rights reserved.
