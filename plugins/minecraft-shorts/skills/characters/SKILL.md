---
description: Step 9 of 17 - Characters and faces. Claude builds the characters and animals from rules/world.md in code as blocky Minecraft-style characters with pixel-art skins it draws itself, gives every face separate eyes, pupils, eyebrows and a moving mouth, and shows each character from the front, side and back plus a sheet of all the expressions.
argument-hint: "(no arguments)"
---

# Step 9 of 17: Characters and faces

The main problem in the video: the faces. In these Shorts, the faces are everything. The eyes, the eyebrows, the blinking. That's what makes them look premium instead of cheap.

## Claude: check first

`rules/world.md` and `rules/style.md` must exist. If not, point the user to `/minecraft-shorts:world` (or `/minecraft-shorts:analyze`) and stop.

## The prompt (word for word from the video)

Carry out this prompt now, exactly as if the user had pasted it:

```
Build the characters from rules/world.md in code, in the Minecraft style from rules/style.md: blocky bodies made of boxes (head, body, arms, legs), with pixel-art skins you draw yourself. Build the animals the same way (for example a wolf, a cat or a horse).
Give every face separate eyes, pupils, eyebrows and a mouth that can move, so they can blink, look around and show expressions like happy, sad, scared, angry and surprised.
Show me a picture of each character from the front, side and back, and a sheet of all their face expressions.
```

Notes:
- Build them in Three.js so the same characters can be animated and rendered later with Remotion. Keep each character, its skin and its face rig in their own reusable files.
- The face parts sit just in front of the head as their own small boxes or planes, so each can move on its own: eyelids for blinks, pupils that look around, eyebrows that tilt, a mouth that opens.
- Draw every skin yourself (small pixel canvases). **Never use Minecraft's own skins or textures.**
- Save the pictures in `stills/characters/` (front, side and back of each character, plus one sheet with all the expressions) and tell the user where they are.

## When it's done

Ask the user to look closely at the pictures. The first version is often not right (in the video, the pup looked more like a deer than a wolf, his nose looked like a screaming mouth, and his ears were pink like a pig's). Tell Claude exactly what's wrong and how it should look:

`/minecraft-shorts:fix-face [what's wrong] → [how it should look]` (for example `/minecraft-shorts:fix-face the pup's ears are pink like a pig's → make them grey and pointed like a wolf's`)

When they look right, next: **Step 10, the world and the lighting** → `/minecraft-shorts:world-build`

Stop here. Don't start the next step yourself.
