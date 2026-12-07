---
description: Step 1 of 17 - Install everything. Shows how to install the Claude desktop app, Node.js, Python 3 (with Add python.exe to PATH) and FFmpeg, and make free Sketchfab and Pixabay accounts, then sets up the minecraft-shorts folder (Remotion, Three.js, the project folders) and makes a 3-second test video of a blocky character on grass blocks.
argument-hint: "(no arguments)"
---

# Step 1 of 17: Install everything (once)

## First, by hand (the user does this)

Install these programs. They're all free: search for each one, go to the official website, download it and install it.

1. **Claude desktop app** from https://claude.ai/download . Sign in. You work in the **Code** tab. The video used **Opus 5.5**: pick it in the model menu. (Fable 5.2 costs a lot more in tokens for this kind of task, and the small bump in quality isn't worth it.)
2. **Node.js** (the LTS version) from https://nodejs.org
3. **Python 3** from https://www.python.org/downloads/ . On Windows, tick **"Add python.exe to PATH"** during install.
4. **FFmpeg.**
   - Windows: open Command Prompt and type `winget install Gyan.FFmpeg`
   - Mac: open Terminal and type `brew install ffmpeg` (no Homebrew yet? Install it first from https://brew.sh)
5. **Restart the computer.**

Make free accounts on **Sketchfab** (https://sketchfab.com) and **Pixabay** (https://pixabay.com).

Create a folder called `minecraft-shorts`. In the Claude app, open the **Code** tab and choose that folder.

## Claude: check before running the prompt

1. Check the three programs: `node -v`, `python --version` (on Mac `python3 --version`) and `ffmpeg -version`.
   - If one is missing, tell the user which one, show its install line from the list above, remind them to restart the computer afterwards, and stop. They run `/minecraft-shorts:setup` again when it's installed.
   - On Windows, if `python` opens the Microsoft Store or isn't found, Python was installed without "Add python.exe to PATH": ask them to run the Python installer again, choose **Modify**, and tick it.
2. If the folders below already exist and `renders/` already has a test video, tell the user step 1 is already done and point them to `/minecraft-shorts:references`. Don't redo it.

## The prompt (word for word from the video)

Carry out this prompt now, exactly as if the user had pasted it:

```
Set up this folder for making cinematic 3D Minecraft-style animated Shorts without Blender. Install Remotion, Three.js and anything else you need for 3D animation, soft shadows, glow and background blur. Create these folders: references, rules, ideas, script, music, sfx, models, stills, renders.
Then make a 3-second test video of a blocky Minecraft-style character standing on grass blocks in warm sunlight, with the camera slowly zooming in.
```

Notes for doing it well:
- Install everything locally in this folder with npm: Remotion, `three`, `@remotion/three` and `@react-three/fiber` (they let Remotion render Three.js scenes frame by frame), and `@react-three/drei` / `@react-three/postprocessing` for soft shadows, glow (bloom) and background blur (depth of field).
- No Blender and no 3D program: everything 3D is code.
- Draw the character and the grass blocks yourself, in code: boxes for the head, body, arms and legs, and small pixel-art textures you generate (for example 16×16 canvases with a little noise). **Never use Minecraft's own textures, skins, logos or sounds.**
- Save the test video as `renders/test.mp4` (vertical 1080×1920, 30 fps, 3 seconds), so the next steps can find it.
- If the 3D doesn't render on Windows, render with `--gl=angle`.
- Explain any error in plain words, fix it, and keep going.

## When it's done

You should see: a short test video in the renders folder. Ask the user to open `renders/test.mp4` and check it plays: a blocky character on grass blocks in warm sunlight, with the camera slowly zooming in. If you get that test, you're ready.

Next: **Step 2, collect the references** → `/minecraft-shorts:references`

Stop here. Don't start the next step yourself.
