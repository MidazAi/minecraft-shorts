---
description: Step 6 and 13 fix-up - Your note on one shot, e.g. /minecraft-shorts:fix-shot 3: the camera is inside the house → move it back. Changes that shot in the script, or fixes it and shows a new picture of it.
argument-hint: "<shot number>: [what's wrong] → [how it should look]"
---

# Fix-up: a note on one shot

The user's note: `$ARGUMENTS`
- The first number is the **shot number** (as in `script/shots.md` and `stills/shots/`).
- The rest is **what's wrong → how it should look** (or, while the script is still on paper, just **what to change**).
- If the shot number or the note is missing, ask for it. Stop until they answer.

## The prompt (word for word from the workflow)

The user's note fills in this prompt:

```
Shot [number]: [what's wrong] → [how it should look].
```

While you're still on the script (step 6), the short form works too: "Shot [number]: [what to change]."

For example, `/minecraft-shorts:fix-shot 3: the camera is inside the house → move it back` means: "Shot 3: the camera is inside the house → move it back."

Do it:
1. **Script stage** (no pictures in `stills/shots/` yet): change that shot in `script/shots.md` (and its line in `script/voiceover.txt` if the words change). Keep the old version as `script/shots-v1.md` the first time.
2. **Picture stage**: fix only that shot. Keep its start and end times so it still lands on the voice-over and the beat. Render a new picture of it as the next version (`stills/shots/shot03-v2.png`, never overwrite) and tell the user where it is.

The user can send several notes, one per command or all in one line separated by `;`.

When all the shots look right: **Step 14, render** → `/minecraft-shorts:render`
