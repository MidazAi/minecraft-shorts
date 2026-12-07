---
description: Step 2 of 17 - Collect the references. Explains how to take PRINCE PLYZ's 10 most viewed recent Shorts (Shorts tab sorted by Latest) plus a few from similar channels like VIOToons and Element Animation, list them in references/list.txt, and get each voice-over as text with NoteGPT, then checks the references folders are complete.
argument-hint: "(no arguments)"
---

# Step 2 of 17: Collect the references

You need references. A lot of them. This step is done **by hand** by the user. Claude's job: explain it, make the folders, and check the files afterwards.

## Claude: first

Create `references/videos` and `references/transcripts` if they don't exist yet.

## By hand (show the user these steps)

1. Open PRINCE PLYZ's Shorts and sort by **Latest**. His newest ones show the style he uses now.
2. Take his **10 most viewed recent** Shorts. Add a few (3–5) from similar channels like VIOToons and Element Animation (or search YouTube for "minecraft animation" and filter by Shorts).
3. Download them into `references/videos`, named `video1`, `video2` …
4. In `references`, make a file called `list.txt` with each video's name, link, title and views, one per line. For example:
   `video1 | https://www.youtube.com/shorts/… | He Sacrificed Everything | 51M views`
5. Run each link through NoteGPT (https://notegpt.io/youtube-transcript-generator) to get the voice-over as text: paste the link, click **Generate**, copy the text and save it in `references/transcripts` with the same name (`video1.txt` …). If a transcript only says `[Music]`, skip it: Claude reads that story from the pictures in step 3.

That way, Claude can study exactly how they tell the story, word by word.

Reference channels (from the tutorial), Shorts tab links:

| Channel | Shorts | Sort by |
| --- | --- | --- |
| PRINCE PLYZ | https://www.youtube.com/@PRINCE_PLYZ/shorts | Latest, then take the 10 most viewed |
| VIOToons | https://www.youtube.com/@VIOToons/shorts | Popular or Latest, a few of the best |
| Element Animation | https://www.youtube.com/@elementanimation/shorts | Popular or Latest, a few of the best |

Tip: only keep Shorts you're allowed to use as private study material; they're for Claude to learn from, never to re-upload.

## Claude: check the files

When the user says they're done (or if files are already there), list the folders and report:
- how many videos there are (aim: 10 from PRINCE PLYZ + 3–5 from similar channels);
- whether `references/list.txt` exists and has one line per video (name, title, views);
- any video without a matching transcript (e.g. `video3.mp4` but no `video3.txt`) or the other way round. A missing transcript is fine if that Short has no voice-over (only music);
- any file that's named differently (offer to rename it to the `videoN` pattern, and update `list.txt` to match);
- any transcript that is empty.

If everything matches: **Step 2 is done.**

Next: **Step 3a, Claude studies every video frame by frame** → `/minecraft-shorts:analyze`

Stop here. Don't start the next step yourself.
