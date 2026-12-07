---
description: Step 12 of 17 - Camera. Claude sets up the camera for every shot in script/shots.md following rules/style.md (slow zoom-ins, close-ups on faces when they react, low angles for hero moments, slow motion on the biggest moment, a small shake on hits) and cuts on the beats in script/music-map.md.
argument-hint: "(no arguments)"
---

# Step 12 of 17: Camera

## Claude: check first

`script/shots.md` and `script/music-map.md` must exist. If `music-map.md` is missing, point the user to `/minecraft-shorts:timing` and stop.

## The prompt (word for word from the video)

Carry out this prompt now, exactly as if the user had pasted it:

```
Set up the camera for every shot in script/shots.md, following rules/style.md: slow zoom-ins, close-ups on faces when they react, low angles for big hero moments, slow motion on the biggest moment, and a small shake on hits and explosions. Cut on the beats in script/music-map.md.
```

Notes:
- Write the camera plan as a table in `script/camera.md` (shot, start and end time, camera position and target, lens, move, focus distance for the background blur), and put it in the code.
- Every move starts and ends softly (ease in and out). Keep the zoom speeds from `rules/style.md`.
- Slow motion goes on the drop from `script/music-map.md`.

## When it's done

Show the user the camera plan in a few lines (how many close-ups, where the slow motion is).

Next: **Step 13, every shot as a picture, then the check** → `/minecraft-shorts:stills`

Stop here. Don't start the next step yourself.
