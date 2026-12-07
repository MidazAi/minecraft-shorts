---
description: Step 15 of 17 (second half) - Add the sound effects. Claude adds the sounds from the sfx folder at the right moments following script/shots.md and rules/style.md, keeps the voice-over clear, dips the music under the voice and the big hits, and saves renders/v2.mp4.
argument-hint: "(no arguments)"
---

# Step 15 of 17: Sound effects (part 2, add them)

For these Shorts, the sound has to land exactly on the picture.

## Claude: check first

- `renders/v1.mp4` must exist. If not, point the user to `/minecraft-shorts:render` and stop.
- If `sfx/` is empty, point the user to `/minecraft-shorts:sound-list` (the list and the Pixabay steps) and stop. If some sounds from `script/sfx-list.md` are missing, name them and ask whether to go ahead without them.

## The prompt (word for word from the video)

Carry out this prompt now, exactly as if the user had pasted it:

```
Add the sound effects from the sfx folder to the video at the right moments, following script/shots.md and rules/style.md. Keep the voice-over clear and make the music dip under the voice and big sound effects. Save it as renders/v2.mp4.
```

Notes:
- Place each sound on its frame: a hit on the frame of the impact, footsteps on the feet, a whoosh just before a fast camera move. Use `script/word-times.json` and the shot times.
- Trim and fade each sound so it doesn't click; keep the levels sensible (voice loudest, music under it).
- Write a short list of every sound and its time (e.g. `0:12 explosion`) into `script/sfx-list.md`, so the user can ask for changes by time.
- Never overwrite `renders/v1.mp4`.

## When it's done

Ask the user to **listen**, ideally on a phone. To fix something, by time:

`/minecraft-shorts:fix-sound At 0:12 the explosion is too loud. At 0:40 add a wolf whine when he gets hurt.`

When it sounds right, next: **Step 16, compare with the originals** → `/minecraft-shorts:compare`

Stop here. Don't start the next step yourself.
