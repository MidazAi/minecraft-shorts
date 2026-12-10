---
description: Step 15 of 17 (first half) - The sound effects list. From script/shots.md, Claude lists every sound effect the video needs (footsteps, hits, explosions, doors, animal sounds, whooshes), each with a Pixabay search word, so the user can download them into the sfx folder.
argument-hint: "(no arguments)"
---

# Step 15 of 17: Sound effects (part 1, the list)

## Claude: check first

`script/shots.md` must exist. If not, point the user to `/minecraft-shorts:script` and stop. Create the `sfx` folder if it doesn't exist.

## The prompt (word for word from the video)

Carry out this prompt now, exactly as if the user had pasted it:

```
Make a list of every sound effect the video needs from script/shots.md (footsteps, hits, explosions, doors, animal sounds, whooshes) with a Pixabay search word for each.
```

Notes:
- For each sound: the shot and time, what it's for, the Pixabay search word, and the file name to save it as (e.g. `sfx/footsteps-grass.mp3`, `sfx/whoosh.mp3`).
- One file can be reused for the same kind of sound across the video.
- Save the list as `script/sfx-list.md` too.

## By hand next (show the user these steps)

1. On Pixabay (https://pixabay.com/sound-effects/), open **Sound Effects**.
2. Search each word from the list and pick a short, clean sound.
3. Download the sounds into the `sfx` folder, with the file names from the list.

When the sounds are in: `/minecraft-shorts:sound`

Stop here. Don't add the sounds yet.
