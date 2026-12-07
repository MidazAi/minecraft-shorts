---
description: Step 6 of 17 - The script and the shots. Claude writes every line of the voice-over (script/voiceover.txt) and a list of shots to go with it (script/shots.md) - the time, place, action, camera shot, each character's face and the sound effects - plus the music mood and 3 Pixabay search words.
argument-hint: "(optional) [idea number] [length, e.g. 60-90]"
---

# Step 6 of 17: The script and the shots

The user's arguments: `$ARGUMENTS`
- The first number is the **idea number**. If it's missing, use the idea in `ideas/chosen.md`.
- A length like `60-90` is the **length in seconds**. If it's missing, use **60-90** (as in the video).
- If there's no number and no `ideas/chosen.md`, ask which idea. Stop until they answer.

## Claude: check first

`rules/script-formula.md` and `rules/style.md` must exist. If one is missing, name the step and its command and stop.

## The prompt (word for word from the video)

Fill [number] and [60-90] from above, then carry it out as if the user had pasted it:

```
Write the script for idea [number] using rules/script-formula.md and rules/style.md. Make it about [60-90] seconds. Write every line of the voice-over, and a list of shots to go with it. For every shot write: the time, the place, what happens, the camera shot (close-up, wide, low angle…), each character's face, and any sound effect. Save the voice-over as script/voiceover.txt and the shots as script/shots.md. Also tell me what kind of music fits (mood and speed) and give me 3 search words for Pixabay.
```

For example, `/minecraft-shorts:script 3` reads: "Write the script for idea 3 … Make it about 60-90 seconds. …"

Notes:
- Number the shots (Shot 1, Shot 2 …), so the user can give notes by number.
- In `script/voiceover.txt`, write only the spoken lines (with the speaker's name if there's more than one voice), so it can be pasted straight into a voice tool.
- Count the words: about 2.5 spoken words per second, so 60–90 seconds is roughly 150–225 words.
- Save the music mood, speed and the 3 Pixabay search words at the end of `script/shots.md` too.

## When it's done

Ask the user to read it through. To change a shot, they type it in plain words, or: `/minecraft-shorts:fix-shot 4: [what to change]`.

Next: **Step 7, voice-over, music and timing** → `/minecraft-shorts:timing` (first, by hand: the voice-over and the music, see that step)

Stop here. Don't start the next step yourself.
