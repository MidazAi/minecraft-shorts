---
description: Step 11 of 17 - Faces and acting. Claude makes the characters act like in the reference videos (blinking, eyes looking before the head turns, eyebrows that move with every line, breathing, walking, running, jumping, falling, fighting), every face reacting to the voice-over, and renders an 8-second test of two characters reacting to each other.
argument-hint: "(no arguments)"
---

# Step 11 of 17: Faces and acting

## Claude: check first

The characters from step 9 (`stills/characters/`) and `script/shots.md` must exist. If not, name the step and its command and stop.

## The prompt (word for word from the video)

Carry out this prompt now, exactly as if the user had pasted it:

```
Make the characters act like in the reference videos: blinking, eyes looking before the head turns, eyebrows that move with every line, breathing when they stand still, walking, running, jumping, falling and fighting where the story needs it. Every face should react to the voice-over in script/shots.md.
Show me an 8-second test of two characters reacting to each other.
```

Notes:
- Use the numbers in `rules/style.md` (how often they blink, how fast the eyebrows move).
- Eyes move first, then the head follows a few frames later. Nothing is ever completely still: a small breath, a blink every few seconds.
- If `script/word-times.json` exists (step 7), open the speaking character's mouth on their words.
- Save the test as `renders/acting-test.mp4` (vertical 1080×1920, 30 fps), and tell the user the file name.

## When it's done

Ask the user to watch `renders/acting-test.mp4`. Compare it with a reference Short. In the video's first version, the characters barely moved; theirs move a lot more. If ours look stiff:

`/minecraft-shorts:fix-acting`

When it feels alive, next: **Step 12, the camera** → `/minecraft-shorts:camera`

Stop here. Don't start the next step yourself.
