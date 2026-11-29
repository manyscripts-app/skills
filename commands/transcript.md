---
description: Get the transcript of a TikTok, YouTube, Instagram, X or other video link with ManyScripts
argument-hint: <video link> [what to do with it]
---
Get the transcript of the video link with the ManyScripts `extractTranscript` tool.

- If no video link was given, ask for one.
- Show the transcript. If the user asked for more (a summary, quotes, a translation, a new script), do that from the transcript.
- If the ManyScripts tools are not available, tell the user to run `npx -y github:manyscripts-app/cli init` and restart this app.

Video link and request: $ARGUMENTS
