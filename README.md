# Minecraft Shorts: free Claude plugin

The free plugin from the YouTube tutorial **How to Make Viral 3D Minecraft Shorts Using Claude (No Blender)**.

It walks you through the whole 17-step workflow from the video, one command per step, with every prompt word for word. You build the system yourself, step by step: the "free method". Claude builds the blocky characters, their faces, the world, the camera and the timing in code (Remotion + Three.js), so you never open Blender and you don't need any 3D experience.

The finished Short: vertical 1080×1920, 30 fps, 60–90 seconds, with a voice-over, music and sound effects.

Works in the **Claude desktop app (Code tab)** and in the **Claude Code CLI**. Already have the free Town Shorts or Map Shorts plugin? This one installs next to them.

## The 3 parts

1. **How Claude learns the style** (steps 1–3): set up the folder, collect the reference Shorts, and make Claude study them frame by frame, measure everything, and write one cheat sheet.
2. **How the script, the voice-over and the music come together** (steps 4–7): your own characters and world, 5 ideas, the script and the shots, then every shot lined up with the voice-over and every cut on the beat.
3. **How the video gets built** (steps 8–17): models, characters and faces, the world and the light, the acting, the camera, every shot checked as a picture before the render, sound effects, a comparison with the originals, and the final check.

## Install (no download needed)

You need **Claude Code**: the **Code** tab of the Claude desktop app, or the `claude` command in a terminal.

**1. Inside Claude Code** (easiest): type these one at a time:

```
/plugin marketplace add MidazAi/minecraft-shorts
/plugin install minecraft-shorts@midaz-minecraft-free
/reload-plugins
```

**2. In a terminal** (PowerShell, Command Prompt or Mac Terminal):

```
claude plugin marketplace add MidazAi/minecraft-shorts
claude plugin install minecraft-shorts@midaz-minecraft-free
```

Claude downloads the plugin from this page for you. No GitHub account needed.

**3. From the zip:** [download it here](https://github.com/MidazAi/minecraft-shorts/archive/refs/heads/main.zip) (no account needed), unzip it, and follow **[INSTALL.md](INSTALL.md)**.

In the Claude desktop app you can also upload that zip as it is: **Customize → Plugins → Add → Upload plugin** (don't unzip it).

## Quick start

1. Create a folder called `minecraft-shorts`. In the Claude app, open the **Code** tab and choose that folder.
2. Run these three commands, one at a time:

```
/minecraft-shorts:start
/minecraft-shorts:setup
/minecraft-shorts:references
```

`/minecraft-shorts:start` shows where you are and which command is next, any time.

## All commands

### Part 1: Claude learns the style

| Step | Command | What happens |
| --- | --- | --- |
| Start | `/minecraft-shorts:start` | Explains the workflow, checks your folder, tells you the next step |
| 1 | `/minecraft-shorts:setup` | Checks Node.js, Python, FFmpeg; sets up the folder; a 3-second test video |
| 2 | `/minecraft-shorts:references` | You collect PRINCE PLYZ's 10 most viewed recent Shorts + similar channels and the NoteGPT transcripts; Claude checks them |
| 3a | `/minecraft-shorts:analyze` | Every reference studied frame by frame, with numbers → `rules/style.md` |
| 3b | `/minecraft-shorts:script-formula` | How the scripts are written → `rules/script-formula.md` |
| 3c | `/minecraft-shorts:cheat-sheet` | One cheat sheet, the 10 most important rules at the top |

### Part 2: The script, the voice-over and the music

| Step | Command | What happens |
| --- | --- | --- |
| 4 | `/minecraft-shorts:world` | A hero, a companion, side characters and 3–4 places → `rules/world.md` |
| 5 | `/minecraft-shorts:ideas` | 5 new video ideas (optional length: `/minecraft-shorts:ideas 60-90`) |
| 5 | `/minecraft-shorts:pick-idea 3` | "Let's go with idea 3." |
| 6 | `/minecraft-shorts:script` | Every line of the voice-over + the shot list + 3 Pixabay music words |
| 7 | `/minecraft-shorts:timing` | You add the voice-over and the music; Claude lines the shots up and puts the cuts on the beats |

### Part 3: The build

| Step | Command | What happens |
| --- | --- | --- |
| 8 | `/minecraft-shorts:models` | Sketchfab models + a Poly Haven sky, checked, credits written |
| 9 | `/minecraft-shorts:characters` | Blocky characters with faces that blink, look around and react |
| 9 | `/minecraft-shorts:fix-face` | `/minecraft-shorts:fix-face the wolf's head is too small → make it 20% bigger` |
| 10 | `/minecraft-shorts:world-build` | The places in blocks, warm sunlight or blue moonlight, glow, blur |
| 11 | `/minecraft-shorts:acting` | Faces and acting, an 8-second test |
| 11 | `/minecraft-shorts:fix-acting` | "The characters look stiff. Add more face and body movement." |
| 12 | `/minecraft-shorts:camera` | Close-ups when they react, slow motion on the biggest moment, cuts on the beats |
| 13 | `/minecraft-shorts:stills` | One picture from every shot, then the check for mistakes, fixed before the render |
| 13 | `/minecraft-shorts:fix-shot` | `/minecraft-shorts:fix-shot 3: the camera is inside the house → move it back` |
| 14 | `/minecraft-shorts:render` | The first 10 seconds to check; then `/minecraft-shorts:render full` → `renders/v1.mp4` |
| 15 | `/minecraft-shorts:sound-list` | Every sound effect, with a Pixabay search word |
| 15 | `/minecraft-shorts:sound` | The sound effects added, the music dips under the voice → `renders/v2.mp4` |
| 15 | `/minecraft-shorts:fix-sound` | `/minecraft-shorts:fix-sound At 0:12 the explosion is too loud.` |
| 16 | `/minecraft-shorts:compare` | The 5 biggest differences vs the references, fixed → `renders/v3.mp4` |
| 16 | `/minecraft-shorts:compare frame` | "The original looks premium, ours looks dull. Analyze it frame by frame, and make ours as close as you possibly can." |
| 17 | `/minecraft-shorts:final-check` | The 3 checks: the first second, the voice-over vs the picture, the ending on the music |
| 17 | `/minecraft-shorts:publish-text` | A title, a description with the model credits, 3–5 hashtags |

### After your first Short

| Command | What it does |
| --- | --- |
| `/minecraft-shorts:save-skill` | "Save everything as a skill." Your own one-command system for the next videos |
| `/minecraft-shorts:tools-and-links` | Every free tool, link and reference channel |

## What you need

- The Claude desktop app (https://claude.ai/download) with a plan that includes Claude Code. The video used Opus 5.5.
- Node.js, Python 3 and FFmpeg (step 1 shows how). A normal computer is enough.
- Free accounts on Sketchfab and Pixabay.
- A voice-over: your own recording, or an AI voice.

Every tool link: `/minecraft-shorts:tools-and-links`.

## Good to know

- This plugin is a guide: it runs the video's prompts for you in the right order, checks that each step's files exist, and tells you what to do next. Claude writes the code on your computer, so results vary from run to run and with your plan's limits.
- The characters, faces and block textures are drawn in code by Claude. Don't use Minecraft's own textures, skins, logos or sounds.

## Want it done for you? The Pro kit

The **3D Minecraft Shorts kit** and the **Pro Claude plugin** are in the community **Midaz | Ai Animation Lab**: download the kit, drop it into Claude, paste one message and hit enter. Claude checks your computer and installs everything it needs. Pick an idea, and Claude builds every scene, checks every single one, and fixes its own mistakes. You get the custom-made assets, the full automation workflow and the Pro plugin.

Every prompt from the video, and this free plugin, are in the community's free section.

👉 https://www.skool.com/midaz-ai-animation-lab-7255/about

## License

MIT. See [LICENSE](LICENSE). Made by Midaz.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
