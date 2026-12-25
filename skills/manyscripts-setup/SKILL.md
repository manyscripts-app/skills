---
name: manyscripts-setup
description: Connect ManyScripts to an AI agent or an app so it can get transcripts of TikTok, YouTube, Instagram, X, Facebook, Xiaohongshu (RedNote), Bluesky and LinkedIn videos, and the text of Threads posts. Use when the user wants to add the ManyScripts MCP server to Claude Code, Claude Desktop, ChatGPT, Cursor, Windsurf, VS Code, Codex or Gemini CLI, when an app needs `MANYSCRIPTS_API_KEY`, or when a ManyScripts call answers 401, 402 or 403.
license: MIT
metadata:
  author: manyscripts
  version: "0.1.2"
  homepage: https://www.manyscripts.com
  source: https://github.com/manyscripts-app/skills
inputs:
  - name: MANYSCRIPTS_API_KEY
    description: A ManyScripts API key (starts with msk_). Only needed for the REST API, not for MCP.
    required: false
---

# ManyScripts setup

ManyScripts can be reached two ways. Pick one before doing anything.

| Way | Best for | Sign-in | Plan needed |
|---|---|---|---|
| MCP server | An AI agent or chat app that should fetch transcripts itself | OAuth in the browser, no key to copy | Free works (daily limit), Pro and Studio raise it |
| REST API | App code, scripts, n8n, Make, Zapier | API key `msk_...` | An API plan (from $7 a month) or a credit top-up. Pro and Studio do not include it: without credits a key signs in but `POST /v1/transcript` answers 403 |

If the user only wants their agent to read videos, use MCP. Use the REST API only when code they own will call ManyScripts.

## Option A: MCP server

Server URL (Streamable HTTP; the older SSE flow also works):

```
https://www.manyscripts.com/api/mcp
```

The client opens a browser window to sign in to ManyScripts the first time it uses the server. Do not ask the user for a key for MCP.

Quickest way, for every supported app at once:

```bash
npx -y github:manyscripts-app/cli init
```

It finds the AI apps on the machine, backs up each config file, and adds the server.

Single app, by hand:

- **Claude Code:** `claude mcp add --transport http --scope user manyscripts https://www.manyscripts.com/api/mcp`
- **Claude (web and Desktop):** open https://claude.ai/directory/manyscripts and press Connect.
- **ChatGPT:** install the "ManyScripts Video Transcripts" plugin from https://chatgpt.com/plugins/plugin_asdk_app_6acf94e2dfa481919aa33f87e8de0e26 and sign in.
- **Other MCP apps:** add a remote (HTTP) server named `manyscripts` with the URL above, using that app's own MCP settings.

After adding it, tell the user to restart the app. The tools are `extractTranscript` (any supported link), `startBulkTranscriptJob` (a list of links as one batch), `listCreatorVideos` (a TikTok or YouTube creator's recent videos) and `searchYouTubeVideos` (YouTube videos on a topic, Pro and Studio).

## Option B: REST API key

1. The user creates a key at https://www.manyscripts.com/dashboard in the **API** tab. Never invent or guess a key.
2. Put it in the project's `.env`, and make sure `.env` is in `.gitignore`:

   ```
   MANYSCRIPTS_API_KEY=msk_...
   ```

3. Check the key. This costs nothing and runs no extraction:

   ```bash
   curl -s https://www.manyscripts.com/api/v1/me \
     -H "Authorization: Bearer $MANYSCRIPTS_API_KEY"
   ```

   It returns `plan` (`free`, `pro` or `studio`), `apiAccess` and the `credits` left. If `apiAccess` is `false`, the key is real but the account has no API plan: tell the user the REST API needs an API plan or a credit top-up (https://www.manyscripts.com/developers#api-plans), which Pro and Studio do not include, or suggest MCP, which works on Free.

## When something fails

| Answer | Meaning | What to do |
|---|---|---|
| 401 | No key, or a wrong or deleted key | Check the `Authorization: Bearer msk_...` header and the key in the dashboard |
| 402 | Not enough API credits for this call | Buy a top-up, or wait until the plan's credits reset |
| 403 with `API_PLAN_REQUIRED` | Key is fine, account has no API plan | Get an API plan or a top-up, or use MCP |
| 429 with `limitReached: true` | Daily limit reached | Wait until the time in `message` |
| 429 without it | Over 60 requests a minute | Slow down and retry |

Next step: to fetch a transcript, use the `video-transcript` skill.
