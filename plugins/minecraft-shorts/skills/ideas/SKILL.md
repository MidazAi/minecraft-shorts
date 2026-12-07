---
description: Step 5 of 17 (first half) - Five ideas. Using rules/script-formula.md and rules/world.md, Claude gives 5 new video ideas for a 60-90 second Short, each with the title, the story in 2 sentences, the hook in the first second and the ending, and saves them to ideas/ideas.md.
argument-hint: "(optional) the length in seconds, e.g. 60-90"
---

# Step 5 of 17: Five ideas

The length the user asked for: `$ARGUMENTS`. If it's empty, use **60-90** (as in the video).

## Claude: check first

`rules/script-formula.md` and `rules/world.md` must exist. If one is missing, name the step (`/minecraft-shorts:script-formula` or `/minecraft-shorts:world`) and stop.

## The prompt (word for word from the video)

Fill [60-90] with the length above, then carry it out as if the user had pasted it:

```
Using rules/script-formula.md and rules/world.md, give me 5 new video ideas for a [60-90] second Short. For each one: the title, the story in 2 sentences, the hook in the first second and the ending. Don't copy any of the reference videos.
```

With the default it reads: "… give me 5 new video ideas for a 60-90 second Short. …"

Notes:
- Number the ideas 1–5.
- Save them to `ideas/ideas.md` too, so the next step can find them.
- Every idea uses the characters and places from `rules/world.md`.

## When it's done

Ask the user to pick the one they like most.

Next: **Pick one** → `/minecraft-shorts:pick-idea <number>` (for example `/minecraft-shorts:pick-idea 3`)

Stop here. Don't start the next step yourself.
