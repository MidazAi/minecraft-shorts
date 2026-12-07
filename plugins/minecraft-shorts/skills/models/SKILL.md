---
description: Step 8 of 17 - The 3D models. Explains how to get free models from Sketchfab (tick Downloadable, check the licence, download as GLB) and a sky from Poly Haven, then checks every model, makes heavy ones lighter, shows each next to a blocky character and writes models/credits.txt.
argument-hint: "(no arguments)"
---

# Step 8 of 17: The 3D models

Claude is really good at the technical part, the code. But it's nowhere near as good at the creative part: making 3D models from scratch. So use what it's good at. The rule: **if a real model exists, download it. Never build it by hand.** (The blocky characters are the exception: they're simple boxes, so Claude builds them in code in step 9.)

## By hand first (show the user these steps)

Look at `script/shots.md` to see which places and props the Short needs.

**Sketchfab** (https://sketchfab.com), houses, trees and props:
1. Search for what your shot script needs, e.g. "minecraft house", "voxel tree", "minecraft village".
2. Tick **Downloadable**.
3. Open a model and **check the licence**: it should say **CC Attribution** or **CC0**.
4. Click **Download 3D Model** and download it as **GLB**. Put it in the `models` folder.

**Poly Haven** (https://polyhaven.com), the sky:
1. Open **HDRIs**.
2. Grab a sky that fits the video (sunny, sunset or night) and download it at **2K** into `models/sky`. Completely free (CC0).

## Claude: check first

- Create `models/sky` if it doesn't exist.
- If `models/` has no `.glb` or `.gltf` files yet, read `script/shots.md`, suggest 5–8 search words for Sketchfab, show the steps above and stop. They run `/minecraft-shorts:models` again when the files are in.

## The prompt (word for word from the video)

Carry out this prompt now, exactly as if the user had pasted it:

```
Check every model in the models folder. Make any model that's too heavy lighter, show me each one next to a blocky character so I can see the size and style, and list each model's creator and license in models/credits.txt.
```

Notes:
- Load the files directly with Three.js (GLTFLoader). No Blender needed. To make a heavy model lighter, use a tool like `@gltf-transform/cli` (simplify, compress textures) and keep the original.
- Save the size pictures in `stills/models/`.
- Take the creator and licence from each model's Sketchfab page (the download often includes a license file; Poly Haven skies are CC0). If something is missing, write `UNKNOWN, check on the website` and tell the user.
- Warn about any model whose licence isn't CC Attribution or CC0, and about any model that uses Minecraft's own textures, logos or characters (fan models sometimes do). Those are risky on a monetized channel: suggest a model with its own textures instead.

## When it's done

Ask the user to look at the pictures in `stills/models/`.

Next: **Step 9, the characters and their faces** → `/minecraft-shorts:characters`

Stop here. Don't start the next step yourself.
