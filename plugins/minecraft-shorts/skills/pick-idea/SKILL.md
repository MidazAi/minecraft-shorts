---
description: Step 5 of 17 (second half) - Pick one of the 5 ideas, e.g. /minecraft-shorts:pick-idea 3 sends Let's go with idea 3. Saves the choice to ideas/chosen.md for the script step.
argument-hint: "<idea number>"
---

# Step 5 of 17: Pick one

The idea number: `$ARGUMENTS`

If no number was given, show the ideas from `ideas/ideas.md` (or from this chat) and ask which one. Stop until they answer.

## The prompt (word for word from the video)

Fill [number] with the idea number above, then carry it out as if the user had typed it:

```
Let's go with idea [number].
```

For example, `/minecraft-shorts:pick-idea 3` means: "Let's go with idea 3."

Then:
1. Find that idea in this chat or in `ideas/ideas.md`. If it can't be found, say so and ask the user to run `/minecraft-shorts:ideas` again.
2. Save it to `ideas/chosen.md`: the number, the title, the story, the hook in the first second, the ending and the characters and places it uses.
3. Confirm the idea back to the user in two or three lines.

## Next

**Step 6, the script and the shots** → `/minecraft-shorts:script` (it uses the idea in `ideas/chosen.md`)

Stop here. Don't start the next step yourself.
