---
description: Step 10 of 17 - World and lighting. Claude builds the places from script/shots.md out of Minecraft-style blocks with pixel-art textures it draws itself, adds the downloaded models and the Poly Haven sky, and makes it cinematic (warm sunlight or blue moonlight, soft shadows, glow, haze, a blurred background), with a picture of each place.
argument-hint: "(no arguments)"
---

# Step 10 of 17: World and lighting

## Claude: check first

`script/shots.md` must exist. The models from step 8 (`models/`, `models/sky`) and `models/credits.txt` should exist; if they don't, say so and ask whether to go ahead without them (Claude can build everything from blocks) or run `/minecraft-shorts:models` first.

## The prompt (word for word from the video)

Carry out this prompt now, exactly as if the user had pasted it:

```
Build the places from script/shots.md out of Minecraft-style blocks (grass, dirt, stone, wood planks, cobblestone, leaves) with pixel-art textures you draw yourself. Add the models from the models folder and use the sky in models/sky.
Make it look cinematic like rules/style.md: warm sunlight or blue moonlight, soft shadows, glow around lights and torches, a little haze, and a blurred background behind the characters.
Show me a picture of each place.
```

Notes:
- Draw every block texture yourself (small pixel canvases with a little noise, nearest-neighbour filtering so the pixels stay crisp). **Never use Minecraft's own textures.**
- Use instanced meshes for the blocks, so big places still render fast.
- Glow: bloom on lanterns and torches. Blur: depth of field focused on where the characters stand. Haze: a little fog.
- Put a character in each picture for scale, and save the pictures in `stills/places/`.

## When it's done

Ask the user to look at the pictures in `stills/places/`. To change something, they say it in plain words ("the forest is too dark → make it warmer").

Next: **Step 11, faces and acting** → `/minecraft-shorts:acting`

Stop here. Don't start the next step yourself.
