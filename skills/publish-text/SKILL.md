---
description: Step 17 of 17 (second half) - Title, description and hashtags. Claude writes a title in the same style as references/list.txt, a description with the model credits from models/credits.txt, and 3-5 hashtags, saved to script/publish.md.
argument-hint: "(no arguments)"
---

# Step 17 of 17: Title, description and hashtags

## Claude: check first

`references/list.txt` should exist (for the title style). If `models/credits.txt` is missing, say so: the description needs the model credits (CC Attribution models must be credited). Offer to run `/minecraft-shorts:models` first, or go ahead if no downloaded models were used.

## The prompt (word for word from the video)

Carry out this prompt now, exactly as if the user had pasted it:

```
Write a title in the same style as references/list.txt, a description with the model credits from models/credits.txt, and 3-5 hashtags for this Short.
```

Notes:
- Base it on `script/voiceover.txt` and `ideas/chosen.md`; look at the titles in `references/list.txt` for the style (length, emojis, the `|` format).
- Put every credit from `models/credits.txt` in the description, as it is (creator, model name, licence).
- Don't use "Minecraft" in a way that suggests it's official; add the line "Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft." at the end of the description.
- Save it all to `script/publish.md` and show it.

## When it's done

The Short is ready to upload, with the text from `script/publish.md`.

After your first Short: turn it into your own system → `/minecraft-shorts:save-skill`

For the next video, start again from `/minecraft-shorts:ideas`: the rules, the world and the characters are already done.
