---
description: Step 15 fix-up - Change the sound at a given time, e.g. /minecraft-shorts:fix-sound At 0:12 the explosion is too loud. At 0:40 add a wolf whine when he gets hurt.
argument-hint: "At [0:12] the [explosion] is too loud. At [0:40] add [a wolf whine] when [he gets hurt]."
---

# Step 15 fix-up: the sound

The user's notes: `$ARGUMENTS`

If there are no notes, ask what to change and at which time. Stop until they answer.

## The prompt (word for word from the workflow)

The user's notes fill in this prompt (any number of "At [time] …" notes):

```
At [0:12] the [explosion] is too loud. At [0:40] add [a wolf whine] when [he gets hurt].
```

Do it:
1. Make each change at the time given. If a sound the user asks for isn't in `sfx/`, say so and give a Pixabay search word for it (https://pixabay.com/sound-effects/), so they can download it into `sfx/`.
2. Keep the voice-over clear, and the music dipping under the voice and the big hits.
3. Save the result as the next version (`renders/v2b.mp4`, `v2c.mp4` …), never overwriting, and tell the user the file name.

Tip from the video: community members also get the AI video editor, where you type what's wrong ("the explosion at 0:12 is too loud") and the AI fixes it on the timeline, with no re-rendering. Link: `/minecraft-shorts:tools-and-links`.

When it sounds right, next: **Step 16, compare with the originals** → `/minecraft-shorts:compare`
