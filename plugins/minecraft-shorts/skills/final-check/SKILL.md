---
description: Step 17 of 17 (first half) - Final check before you post (a checklist, no prompt). The 3 checks - does the first second grab you, does the voice-over match the picture, does the ending land on the music - with Claude helping to check the newest render.
argument-hint: "(no arguments)"
---

# Step 17 of 17: Final check

This part has **no prompt**: it's a checklist. Before you post, check three things. The user watches the video and answers.

## 1. The checklist

Show the user this checklist for the newest render (`renders/v3.mp4`, or the newest version) and ask them to answer each one:

- [ ] Does the first second grab you?
- [ ] Does the voice-over match the picture?
- [ ] Does the ending land on the music?

## 2. Claude: help check

Don't change the video or the project files in this skill (check frames can go in a new `renders/check/` folder). Help like this, and report each item as pass, fail, or "you need to check this by eye":
- **The first second:** pull frames from the first second (`ffmpeg -i renders/v3.mp4 -t 1 -vf fps=10 renders/check/first-%02d.png`) and look: is there a face, an action or a question right away, not a slow empty shot? Compare it with the hook in `script/shots.md`.
- **The voice-over matches the picture:** for each shot, compare its start time with its first word in `script/word-times.json` (if it exists). A cut more than a few frames away from its word is a fail; name the shot.
- **The ending lands on the music:** compare the video's length (`ffprobe`) with the end of the music in `script/music-map.md`. The last shot should end on the music's last beat, not cut it off.
- With `ffprobe`, also confirm 1080×1920, 30 fps and the length (60–90 s).
- The model credits from `models/credits.txt` are ready for the description.

If an answer is "no", suggest the fix and offer to do it before publishing. Wait for the user.

## 3. Next

When all three checks pass: **Claude writes the title, the description and the hashtags** → `/minecraft-shorts:publish-text`

Stop here. Don't start the next step yourself.
