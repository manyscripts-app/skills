---
description: Study a creator's videos with ManyScripts: hooks, structure, top videos and new ideas in their style
argument-hint: <creator name or 5-10 video links>
---
Study this creator's videos with the ManyScripts tools.

1. Videos: use the links given (5 to 10 is right). For a YouTube creator name, call `searchYouTubeVideos` with the name, sorted by views, and keep that channel's videos. For a TikTok, Instagram or X creator, ask for 5 to 10 links from their profile. Say first how many videos you will read: each one uses 1 transcript from the user's ManyScripts daily allowance.
2. Call `extractTranscript` once per link. Keep the transcript, caption, length, date and view counts. A missing count is unknown, not zero. Skip a video that fails and say which.
3. Report, quoting the creator's own words: the format they repeat; a table of the videos (first line, length, views, hook type); their hooks, structure, length, topics, voice and calls to action; what their most-viewed videos share (say if the pattern is weak); then 3 new video ideas in their style, each with a hook line, 3 to 5 beats and a call to action. Never invent numbers or quotes.
- If the ManyScripts tools are not available, tell the user to run `npx -y github:manyscripts-app/cli init` and restart this app.

Creator or video links: $ARGUMENTS
