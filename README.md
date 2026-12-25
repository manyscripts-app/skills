# Video transcript skills for AI agents: TikTok, Instagram, YouTube and more

[![skills.sh](https://skills.sh/b/manyscripts-app/skills)](https://skills.sh/manyscripts-app/skills)

Claude, Cursor and Codex can't watch a video from its link. These skills let them read it: every word that was said, the caption and the numbers. Then they can find the hooks, study a creator or turn the video into your next post.

**Free account. No API key. 9 platforms.** The transcripts come from [ManyScripts](https://www.manyscripts.com).

![A table of the real opening lines of 5 NASA TikToks, made with the video-hooks skill](assets/video-hooks-example.png)

*A real result from `video-hooks`, shortened. December 2026.*

## Install

```bash
npx skills add manyscripts-app/skills
```

It works with Claude Code, Cursor, Codex, Gemini CLI and every other agent the [skills CLI](https://github.com/vercel-labs/skills) supports. Then connect ManyScripts once:

```bash
npx -y github:manyscripts-app/cli init
```

Restart your AI app. It opens a page to sign in the first time.

**Claude Code**, skills and connection in 1 step:

```
/plugin install manyscripts --marketplace manyscripts-app/skills
```

**Not a developer?** You don't need this page. Add ManyScripts to [Claude](https://claude.ai/directory/manyscripts) or [ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6acf94e2dfa481919aa33f87e8de0e26) and paste a video link.

## What to ask

Copy one and put in your own link:

```text
What does this TikTok say? [link]
```

```text
Get the text from every slide of this Instagram carousel: [link]
```

```text
Put the opening lines of these 5 Reels in a table, then write me 5 hooks like them for my bakery: [links]
```

```text
This is my video. Turn it into a LinkedIn post and a 40 second script: [link]
```

```text
Why do @handle's TikToks do so well? What do the hits do that the others don't?
```

## Skills

| Skill | Use it to | You get |
|---|---|---|
| [`tiktok-transcript`](skills/tiktok-transcript/SKILL.md) | Read a TikTok, a photo post or a creator's recent videos | The words with times, the caption, the views |
| [`instagram-transcript`](skills/instagram-transcript/SKILL.md) | Read a Reel or a carousel | The words or the text on each slide, and the caption |
| [`video-transcript`](skills/video-transcript/SKILL.md) | Read a YouTube, X, Facebook, LinkedIn, RedNote or Bluesky video, or a Threads post | The words, the caption and the numbers. Also has the REST API for your own code |
| [`video-hooks`](skills/video-hooks/SKILL.md) | Collect the opening lines of several videos | A table of real hooks, what they share, and 5 new ones |
| [`repurpose-video`](skills/repurpose-video/SKILL.md) | Turn 1 video into new content | A script, post, thread, caption, carousel or article |
| [`creator-analysis`](skills/creator-analysis/SKILL.md) | Study how a creator makes videos | A report on their hooks, structure, length and best videos, plus new ideas |
| [`manyscripts-setup`](skills/manyscripts-setup/SKILL.md) | Connect ManyScripts, or set up an API key | A working connection |

To install only 1 skill:

```bash
npx skills add manyscripts-app/skills --skill video-hooks
```

## Platforms

| Platform | What it reads |
|---|---|
| TikTok | Videos and photo posts |
| Instagram | Reels, video posts and carousels |
| YouTube | Shorts, long videos and livestreams |
| Facebook | Videos, Reels, Watch and Live replays |
| X (Twitter) | Video posts |
| LinkedIn (beta) | Public video, document and picture posts |
| Threads | Text posts and the author's follow-ups, or the speech in a video |
| Xiaohongshu (RedNote) | Video notes and photo notes |
| Bluesky | Video posts |

Photo posts, carousels and documents are read through MCP. The REST API reads videos and Threads posts only.

## FAQ

### Is it free?

Yes. A free account gets 5 transcripts a day, for videos up to 20 minutes. Pro ($10 a month) gives 500 a day. The REST API needs its own API plan (from $7 a month) or a credit top-up; Pro and Studio do not include it. See the [API plans](https://www.manyscripts.com/developers#api-plans).

### Do I need an API key?

No. Your AI app opens a sign-in page the first time it uses ManyScripts. Only the REST API, for your own code, uses a key.

### Does it work when a video has no captions?

Yes. ManyScripts uses the captions when the video has them and transcribes the audio when it does not.

### What can't it do?

It reads words, not pictures: it does not see what happens on screen in a video. It can't open private posts, Stories or files on your computer. It can list the videos of a TikTok or YouTube creator, but not an Instagram profile.

### Can it search YouTube?

Yes, on Pro and Studio, with the `searchYouTubeVideos` tool.

### Which tools does it use?

The ManyScripts MCP server has 4. `extractTranscript` reads 1 link. `startBulkTranscriptJob` runs a list of links as 1 batch. `listCreatorVideos` lists a TikTok or YouTube creator's recent videos. `searchYouTubeVideos` finds YouTube videos on a topic.

## Links

- MCP server: `https://www.manyscripts.com/api/mcp`, with setup for each app in [video-transcript-mcp](https://github.com/manyscripts-app/video-transcript-mcp)
- 1 command to set up all your AI apps: [manyscripts-app/cli](https://github.com/manyscripts-app/cli)
- Developer page (API keys, plans, examples): https://www.manyscripts.com/developers
- REST API spec: https://www.manyscripts.com/api/v1/openapi.json
- Docs for AI tools: https://www.manyscripts.com/llms.txt

## License

The skill files in this repo are under the [MIT License](LICENSE). The ManyScripts website, server and name are not.
