---
description: Step 16 of 17 - Compare with the originals. Claude compares our video with the reference Shorts (shot length, camera movement, faces, lighting, colours, sound effects), names the 5 biggest differences, fixes them and saves renders/v3.mp4. With "frame" it puts one of our frames next to an original and sends "The original looks premium, ours looks dull. Analyze it frame by frame, and make ours as close as you possibly can."
argument-hint: "(optional) frame  - the frame-by-frame premium vs dull pass"
---

# Step 16 of 17: Compare with the originals

Which part: `$ARGUMENTS`
- empty → **the 5 biggest differences** (prompt 1);
- `frame` → **one of our frames next to the original** (prompt 2).

## Claude: check first

Our newest video (`renders/v2.mp4`, or its newest version) and the videos in `references/videos` must exist. If not, name the missing step and its command and stop.

## Prompt 1, the 5 biggest differences (word for word from the workflow)

Carry out this prompt now, exactly as if the user had pasted it:

```
Compare our video with the videos in references/videos: shot length, camera movement, faces, lighting, colours and sound effects. Tell me the 5 biggest differences, then fix them and save renders/v3.mp4.
```

Notes:
- Measure our video the same way the references were measured in step 3a (frames with FFmpeg, the same numbers as `rules/style.md`), so the comparison is numbers, not opinions.
- Show the 5 differences as a table (what the references do, what ours does, the fix) **before** fixing.
- Save `renders/v3.mp4`; never overwrite `v2.mp4`.

## Prompt 2, premium vs dull (word for word from the video)

Only with `frame`. In the video: "I put one of our frames next to the original, and ours looked cheap." So first:
1. Pull one frame from our newest render and one similar frame (same kind of shot: a face close-up, a wide shot) from a reference video, and put them side by side in `renders/compare/side-by-side.png`. Show the user.

Then carry out this prompt, exactly as if the user had typed it:

```
The original looks premium, ours looks dull. Analyze it frame by frame, and make ours as close as you possibly can.
```

Notes:
- Look at the small things first: light and shadow on the faces, colour and contrast, glow, background blur, haze, how much the faces move.
- List what's different, fix it in the code, render a new side-by-side, and repeat until they're close. Then render the full video as the next version (`renders/v4.mp4`), never overwriting.

## When it's done

Ask the user to watch the new render. They can run `/minecraft-shorts:compare frame` any time the video still looks cheap next to the originals.

Next: **Step 17, final check and publish** → `/minecraft-shorts:final-check`

Stop here. Don't start the next step yourself.
