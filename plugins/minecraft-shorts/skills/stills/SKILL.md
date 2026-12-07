---
description: Step 13 of 17 - Every shot as a picture, then the check. Claude builds every shot from script/shots.md timed to the voice-over and the music, shows one picture from every shot (no video yet), then checks every shot for mistakes (camera inside a character or block, characters out of frame or walking through things, hidden or dark faces, the wrong expression, a picture that doesn't match the voice-over), lists them and fixes them.
argument-hint: "(optional) pictures | check  - run only that part"
---

# Step 13 of 17: Every shot as a picture, then the check

Before rendering any video, Claude checks still frames: one picture from every shot. In the video, 32 of the 43 shots had a problem: a camera inside a character, characters out of the frame, faces with the wrong expression. It fixed all of that before the long render. This is exactly the part other tutorials skip.

Which part to run: `$ARGUMENTS`
- empty → run both prompts below, in order;
- `pictures` or `check` → run only that one.

## Claude: check first

`script/shots.md`, the characters (step 9), the places (step 10) and the camera plan (step 12, `script/camera.md`) must exist. If one is missing, name the step and its command and stop.

## Prompt 1, every shot as a picture (word for word from the video)

Carry out this prompt now, exactly as if the user had pasted it:

```
Build every shot from script/shots.md, timed to the voice-over and the music. Don't make the video yet. Show me one picture from every shot, with the shot number on each.
```

Notes:
- Render one still per shot (the middle of the shot is a good moment) to `stills/shots/shot01.png`, `shot02.png` … with the shot number on each (on the picture only, not in the video).
- Pictures take seconds; video takes minutes. Don't render any video in this step.

## Prompt 2, the check (word for word from the video)

Then carry out this prompt, exactly as if the user had pasted it:

```
Check every shot for mistakes: the camera inside a character or a block, characters out of the frame, characters walking through things, hidden faces, the wrong expression, dark faces, or a picture that doesn't match the voice-over. List them, then fix them.
```

Notes:
- Check more than one moment per shot (start, middle and end), because a camera can move into a block halfway through.
- Compare each shot's face and action with its line in `script/voiceover.txt` and its row in `script/shots.md`.
- List the mistakes as a numbered table (shot, time, mistake, fix) **before** fixing, and save it as `stills/shots/check.md`. Then fix them and render new pictures of the fixed shots as new versions (`shot03-v2.png`, never overwrite).
- Run the check again on the fixed shots until the table is empty.

## When it's done

Ask the user to look at the pictures in `stills/shots/`. To change one shot:

`/minecraft-shorts:fix-shot <number>: [what's wrong] → [how it should look]`

When every picture looks right, next: **Step 14, render** → `/minecraft-shorts:render`

Stop here. Don't render any video yet.
