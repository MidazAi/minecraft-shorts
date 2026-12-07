---
description: Step 14 of 17 - Render. First the first 10 seconds with the voice-over and the music to check; then, with /minecraft-shorts:render full, the full video, vertical 1080x1920, with the voice-over and the music, to renders/v1.mp4.
argument-hint: "(optional) full  - render the full video after the 10-second check"
---

# Step 14 of 17: Render

Render the first ten seconds with the voice-over and the music, check it, then render the full video.

Which part: `$ARGUMENTS`
- empty → **the first 10 seconds** (prompt 1);
- `full` → **the full video** (prompt 2).

## Claude: check first

The shot pictures from step 13 should be checked (`stills/shots/check.md` exists). If not, ask whether to run `/minecraft-shorts:stills` first: it's much faster to fix things in pictures. Go ahead if the user says so.

## Prompt 1, the first 10 seconds (word for word from the video)

Carry out this prompt now, exactly as if the user had pasted it:

```
Render the first 10 seconds with the voice-over and the music so I can check it.
```

Notes:
- Vertical 1080×1920, 30 fps: frames 0–299 to `renders/first-10s.mp4`. If it exists, save `first-10s-v2.mp4` and so on.
- If the 3D doesn't render on Windows, render with `--gl=angle`.

Then ask the user to watch it. To fix something, they say it in plain words or use `/minecraft-shorts:fix-shot`. When it looks right, they run `/minecraft-shorts:render full`. **Stop here** after the 10 seconds.

## Prompt 2, the full video (word for word from the video)

Only with `full`. Carry out this prompt, exactly as if the user had pasted it:

```
Render the full video, vertical 1080x1920, with the voice-over and the music, to renders/v1.mp4.
```

Notes:
- If `renders/v1.mp4` already exists, don't overwrite it: ask whether to save this render as `renders/v1b.mp4` instead.
- Rendering can take a while; tell the user it's running. Render one video at a time.
- Afterwards, check the file with `ffprobe`: 1080×1920, 30 fps, and the length (60–90 s is the target). Tell the user the numbers.

## When it's done

Ask the user to watch `renders/v1.mp4`.

Next: **Step 15, sound effects** → `/minecraft-shorts:sound-list`

Stop here. Don't start the next step yourself.
