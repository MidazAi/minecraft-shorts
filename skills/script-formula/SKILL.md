---
description: Step 3b of 17 - The scripts. Claude breaks down how the reference Shorts are written (how they start, how they grab you in the first second, how the voice-over tells the story, how they end, which topics get the most views) and saves rules/script-formula.md.
argument-hint: "(no arguments)"
---

# Step 3b of 17: The scripts

## Claude: check first

`references/list.txt` and the transcripts in `references/transcripts` should exist. If `list.txt` is missing, stop and point the user to `/minecraft-shorts:references` (it holds the titles and views this step needs). Missing transcripts for music-only Shorts are fine.

## The prompt (word for word from the video)

Carry out this prompt now, exactly as if the user had pasted it:

```
Using the videos, references/list.txt and the transcripts, break down how these scripts are written: how they start, how they grab you in the first second, how the voice-over tells the story, how they end, and what kinds of topics get the most views. Save it as rules/script-formula.md.
```

How to do it well:
- Read every transcript in `references/transcripts` line by line, and use the views in `list.txt` to see which kinds of stories win.
- For Shorts without a voice-over, read the story from the pictures (the frames from step 3a).
- Quote the first line of each Short and say why it works. Measure the voice-over too: words per second and how long each line is.

## When it's done

Show the user the formula in 5–6 lines.

Next: **Step 3c, one cheat sheet** → `/minecraft-shorts:cheat-sheet`

Stop here. Don't start the next step yourself.
