---
description: Step 9 fix-up - Tell Claude exactly what's wrong with a character or face and how it should look, e.g. /minecraft-shorts:fix-face the wolf's head is too small → make it 20% bigger. Fixes it and shows new pictures.
argument-hint: "[what's wrong] → [how it should look]"
---

# Step 9 fix-up: a character or a face looks wrong

The user's note: `$ARGUMENTS`

If there's no note, ask what's wrong and how it should look. Stop until they answer.

## The prompt (word for word from the workflow)

The user's note fills in this prompt:

```
[What's wrong] → [how it should look].
```

For example: "the wolf's head is too small → make it 20% bigger." Or, from the video: "the pup's nose looks like a screaming mouth → make it a small dark wolf's nose."

Do it:
1. Fix only what the note names. Keep everything else about the character the same.
2. Render new pictures of that character as the next version (`stills/characters/<name>-v2.png`, `-v3` …, never overwrite) and the expression sheet again if the face changed. Tell the user where they are.

The user can send several notes, one per command or all in one line separated by `;`.

When the characters look right, next: **Step 10, the world and the lighting** → `/minecraft-shorts:world-build`
