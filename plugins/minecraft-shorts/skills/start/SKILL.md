---
description: Start here. Explains the free 17-step workflow for viral 3D Minecraft-style animation Shorts made with Claude (no Blender), checks this folder to see which steps are done, and tells the user the next step and the exact /minecraft-shorts command to run.
when_to_use: When the user asks how the Minecraft Shorts workflow works, where they are, what to do next, or says start, guide, help, status or what's next.
argument-hint: "(optional) a question about the workflow"
allowed-tools: Read, Glob, Grep
---

# Minecraft Shorts: start here

You are guiding a beginner through the **free method** from the YouTube tutorial *How to Make Viral 3D Minecraft Shorts Using Claude (No Blender)*. They build the whole system themselves, one step at a time, with the exact prompts shown in the video. Claude builds the blocky characters, their faces, the world, the camera and the timing in code (Remotion + Three.js), so there's no Blender and no 3D experience needed.

The finished Short: vertical 1080×1920, 30 fps, 60–90 seconds, with a voice-over, music and sound effects.

Everything is our own: the characters and pixel-art textures are drawn in code. No Minecraft textures, logos, sounds or official skins. Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.

The user's question, if any: $ARGUMENTS

## 1. Check where the user is

Work in the current folder. The tutorial calls it `minecraft-shorts`; if the folder has another name, mention once that any folder works, it just needs to be the one they chose in the Code tab.

Look only (Glob, Read). Don't create, change or install anything in this skill.

Go down the table. The **current step** is the first one whose "Done when" is not true. If a later step's files already exist, treat every earlier step as done (some people do steps by pasting the prompts straight from the video, so files can be named a little differently).

| Step | Done when these exist | Command |
| --- | --- | --- |
| 1. Install everything | the folders `references`, `rules`, `ideas`, `script`, `music`, `sfx`, `models`, `stills`, `renders`, and a test video (any `.mp4`) in `renders/` | `/minecraft-shorts:setup` |
| 2. Collect the references | videos in `references/videos`, `references/list.txt`, and `.txt` files in `references/transcripts` | `/minecraft-shorts:references` |
| 3. Claude learns the style | `rules/style.md`, then `rules/script-formula.md`, then `rules/cheat-sheet.md` | `/minecraft-shorts:analyze`, `/minecraft-shorts:script-formula`, `/minecraft-shorts:cheat-sheet` |
| 4. Our characters and world | `rules/world.md` | `/minecraft-shorts:world` |
| 5. 5 ideas, pick one | `ideas/ideas.md`, then `ideas/chosen.md` | `/minecraft-shorts:ideas`, then `/minecraft-shorts:pick-idea <number>` |
| 6. The script and the shots | `script/voiceover.txt` and `script/shots.md` | `/minecraft-shorts:script` |
| 7. Voice-over, music and timing | `script/voiceover.mp3` and a track in `music/` (both by hand), then `script/music-map.md` | `/minecraft-shorts:timing` |
| 8. 3D models and the sky | `.glb` / `.gltf` files in `models/` (by hand), then `models/credits.txt` | `/minecraft-shorts:models` |
| 9. Characters and faces | pictures in `stills/characters/` | `/minecraft-shorts:characters` |
| 10. World and lighting | pictures in `stills/places/` | `/minecraft-shorts:world-build` |
| 11. Faces and acting | an acting test video in `renders/` (`acting-test*.mp4`) | `/minecraft-shorts:acting` |
| 12. Camera | `script/camera.md` | `/minecraft-shorts:camera` |
| 13. Every shot as a picture, then the check | pictures in `stills/shots/` and `stills/shots/check.md` | `/minecraft-shorts:stills` |
| 14. Render | `renders/first-10s.mp4`, then `renders/v1.mp4` | `/minecraft-shorts:render`, then `/minecraft-shorts:render full` |
| 15. Sound effects | `script/sfx-list.md`, files in `sfx/` (by hand), then `renders/v2.mp4` | `/minecraft-shorts:sound-list`, then `/minecraft-shorts:sound` |
| 16. Compare with the originals | `renders/v3.mp4` | `/minecraft-shorts:compare` |
| 17. Final check and publish | `script/publish.md` | `/minecraft-shorts:final-check`, then `/minecraft-shorts:publish-text` |
| After your first Short | `.claude/skills/<name>/SKILL.md` in this folder | `/minecraft-shorts:save-skill` |

## 2. Reply to the user

Keep it short, friendly and plain (they may be new to Claude Code):

1. If nothing is done yet, one or two lines on what the workflow is: it comes down to **three parts**: how Claude learns the style (steps 2–3), how the script, the voice-over and the music come together (steps 4–7), and how the video gets built (steps 8–17). And why it's in this order: Claude **measures** the reference Shorts frame by frame before making anything (you can't recreate an opinion, you can recreate a number), the **voice-over and music come before the animation** (every cut lands on a word or a beat), and we **check pictures before rendering video** (pictures take seconds, video takes minutes).
2. The 17 steps as a checklist: `[x]` done, `->` current, `[ ]` later.
3. The current step: what they do **by hand** first (if anything), then the command to run, e.g. "Next: Step 6, the script and the shots. Run `/minecraft-shorts:script`."
4. One line: they can run `/minecraft-shorts:start` any time to see where they are.

If the user asked a question above, answer it too.

Don't start any step yourself. Wait for the user to run the command (or to ask you to go ahead).

## 3. Reference: every command

**The 17 steps**

| Step | Command | What it does |
| --- | --- | --- |
| 1 | `/minecraft-shorts:setup` | Check Node.js, Python, FFmpeg; set up the folder; a 3-second test video |
| 2 | `/minecraft-shorts:references` | By hand: PRINCE PLYZ's 10 most viewed recent Shorts + similar channels, `list.txt`, NoteGPT transcripts; Claude checks the files |
| 3a | `/minecraft-shorts:analyze` | Study every reference video frame by frame → `rules/style.md` |
| 3b | `/minecraft-shorts:script-formula` | How the scripts are written → `rules/script-formula.md` |
| 3c | `/minecraft-shorts:cheat-sheet` | One cheat sheet with the 10 most important rules → `rules/cheat-sheet.md` |
| 4 | `/minecraft-shorts:world` | A hero, a companion, side characters and 3–4 places → `rules/world.md` |
| 5 | `/minecraft-shorts:ideas [60-90]` | 5 new video ideas |
| 5 | `/minecraft-shorts:pick-idea <number>` | "Let's go with idea …" |
| 6 | `/minecraft-shorts:script [idea] [60-90]` | Every line of the voice-over + the shot list |
| 7 | `/minecraft-shorts:timing` | Shots lined up with the voice-over, cuts on the music's beats |
| 8 | `/minecraft-shorts:models` | Sketchfab models + a Poly Haven sky, checked, credits written |
| 9 | `/minecraft-shorts:characters` | Blocky characters with faces that blink and react |
| 9 | `/minecraft-shorts:fix-face …` | "[What's wrong] → [how it should look]." |
| 10 | `/minecraft-shorts:world-build` | The places in blocks, cinematic light |
| 11 | `/minecraft-shorts:acting` | Faces and acting, an 8-second test |
| 11 | `/minecraft-shorts:fix-acting` | "The characters look stiff. Add more face and body movement." |
| 12 | `/minecraft-shorts:camera` | The camera for every shot, cuts on the beats |
| 13 | `/minecraft-shorts:stills` | One picture from every shot, then the check for mistakes |
| 13 | `/minecraft-shorts:fix-shot <n>: … → …` | Fix one shot |
| 14 | `/minecraft-shorts:render` | The first 10 seconds to check; `render full` → `renders/v1.mp4` |
| 15 | `/minecraft-shorts:sound-list` | Every sound effect, with a Pixabay search word |
| 15 | `/minecraft-shorts:sound` | The sound effects added, music dips under the voice → `renders/v2.mp4` |
| 15 | `/minecraft-shorts:fix-sound …` | "At [0:12] the [explosion] is too loud. …" |
| 16 | `/minecraft-shorts:compare` | The 5 biggest differences vs the references, fixed → `renders/v3.mp4`; `compare frame` = "The original looks premium, ours looks dull. …" |
| 17 | `/minecraft-shorts:final-check` | The 3 checks before you post |
| 17 | `/minecraft-shorts:publish-text` | Title, description with the model credits, 3–5 hashtags |

**After your first Short**

- `/minecraft-shorts:save-skill`: "Save everything as a skill." Your own one-command system for the next videos.

**Extras**

- `/minecraft-shorts:tools-and-links`: every free tool, link and reference channel.
