---
description: Step 3a of 17 - The look and the editing. Claude studies every reference video frame by frame (faces, acting, lighting, cuts, camera, text, music and sound effects), with numbers, and saves rules/style.md.
argument-hint: "(no arguments)"
---

# Step 3a of 17: Study every video frame by frame

If you just tell Claude to "analyze this video", it won't look at every frame. And the reason most of these look cheap is the tiny stuff: an eyebrow that moves, a blink, a little light. So we make Claude study every video frame by frame, and check everything.

The tip: don't ask Claude what it thinks of a video. Make it **measure**. You can't recreate an opinion. You can recreate a number.

## Claude: check first

`references/videos` must have the videos. If it's empty, stop and point the user to `/minecraft-shorts:references`.

## The prompt (word for word from the video)

Carry out this prompt now, exactly as if the user had pasted it:

```
Study every video in references/videos frame by frame. Tell me exactly how they're made:
- the characters and how their faces show emotion (eyes, eyebrows, mouth, blinking)
- how the characters move and act
- the lighting, colours, shadows, glow and background blur
- how often it cuts to a new shot, and how the camera moves and zooms
- any text on screen
- where the music changes and where the sound effects land
Use numbers where you can (for example: a new shot every 2 seconds).
Save it as rules/style.md.
```

How to do it well:
- You can't watch video directly, so use FFmpeg to pull frames (for example 4–6 per second, plus scene-change detection for the cut times: `ffmpeg -i video1.mp4 -vf "select='gt(scene,0.3)',showinfo" -f null -`), and look at the frames closely, including close-ups of the faces.
- Count the small things: blinks per 10 seconds, how many frames an eyebrow move takes, how far the camera zooms per second, seconds per shot.
- Use FFmpeg's audio tools (or Whisper on the audio) to find where the music changes and where the sound effects land.
- Give real numbers, and the average across all the videos, not just one.

## When it's done

Show the user the short version: the 5–8 things every one of these Shorts has in common (with the numbers).

Next: **Step 3b, the scripts** → `/minecraft-shorts:script-formula`

Stop here. Don't start the next step yourself.
