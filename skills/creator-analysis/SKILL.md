---
name: creator-analysis
description: Study a TikTok, YouTube, Instagram or X creator's videos with ManyScripts and explain what makes them work (hooks, structure, length, topics, calls to action and which videos got the most views), then suggest new video ideas in the same style. Use when the user names a creator or pastes several of their video links and asks how they make content, why their videos do well, what format they use, or for ideas or scripts like theirs.
metadata:
  author: manyscripts
  version: "0.1.0"
  homepage: https://www.manyscripts.com
  source: https://github.com/manyscripts-app/skills
---

# Creator analysis (ManyScripts)

Read a creator's videos with the ManyScripts `extractTranscript` tool, then explain the patterns behind them.

If the `extractTranscript` tool is not available, use the `manyscripts-setup` skill first.

## 1. Get the videos

- **The user pasted video links:** use them. 5 to 10 videos is the right size.
- **The user named a YouTube creator:** call `searchYouTubeVideos` with the creator's name (sort by views) and keep only videos from that channel. If the tool is not available or answers that it needs a paid plan, ask for links instead.
- **The user named a TikTok, Instagram or X creator:** ask them to paste 5 to 10 video links from the profile, mixing their most viewed and their newest. Say why: these tools read videos from links.

Before you start, tell the user how many videos you will read. Each video uses 1 transcript from their ManyScripts daily allowance (5 a day on the Free plan).

## 2. Read each video

Call `extractTranscript` once per link. Keep, for each video: the transcript, the caption, the duration, the upload date and the view, like, comment and share counts. A missing count is unknown, not zero. If a video fails, skip it, say which one, and go on.

## 3. Analyse

Work only from what the videos show. Quote the creator's own words as evidence.

- **Hooks:** the first 1 or 2 spoken sentences of every video. Group them by type (question, bold claim, story start, number, "you" problem). Which type do the most-viewed videos use?
- **Structure:** the order of parts in a typical video (hook, setup, main points, payoff, call to action) and how long each part runs.
- **Length:** the usual duration, and whether shorter or longer videos got more views.
- **Topics and angles:** what they talk about, and the angle they take on it.
- **Voice:** sentence length, words and phrases they repeat, how they address the viewer.
- **Calls to action:** what they ask viewers to do, and where in the video.
- **Captions and hashtags:** how the written caption differs from what is said.
- **What the top videos share:** sort by views and name 2 or 3 things the top third have that the rest do not. With fewer than 5 videos, or missing view counts, say the pattern is weak.

## 4. Report

Keep it short and concrete:

1. One paragraph: who this creator is and the format they repeat.
2. A table of the videos: title or first line, length, views, hook type.
3. The patterns above, each with 1 or 2 quotes.
4. **3 new video ideas in their style.** For each: the hook line, 3 to 5 beats, and the call to action. Do not copy their scripts word for word.

## Good habits

- Never invent numbers, quotes or videos you did not read.
- If the user asks for a script, write it in the creator's structure and pace, in the user's own topic.
- ManyScripts' website also has Creator Mode, which lists a TikTok or YouTube creator's videos to pick from: https://www.manyscripts.com
