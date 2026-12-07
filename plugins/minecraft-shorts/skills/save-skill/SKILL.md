---
description: Optional, after your first Short - "Save everything as a skill." Saves everything you built (the rules, the world, the characters, the places, the camera, the steps and the lessons) as your own Claude skill in this folder, so the next videos take one command each.
argument-hint: "(optional) a name for your skill"
disable-model-invocation: true
---

# After your first Short: save everything as a skill

Once you've made one video at this quality, you can turn it into a system. Save everything as a skill, and you have that system forever. The same system, a new video every day.

A name for the skill, if the user gave one: `$ARGUMENTS` (default: `minecraft-short`)

## Claude: check first

This works best after a finished Short (`renders/v3.mp4` or newer, and `script/publish.md`). If they don't exist, say so and ask whether to go ahead anyway.

## The prompt (word for word from the video)

Carry out this prompt now, exactly as if the user had typed it:

```
Save everything as a skill.
```

How to do it:
1. Create `.claude/skills/<name>/SKILL.md` in this project folder (it then works in every chat opened here as `/<name>`).
2. In it, write the full process for a **new video**, in order: 5 ideas → pick one → the script and the shots → the user records or generates the voice-over and downloads the music → timing and the music map → models (only if new places need them) → camera → every shot as a picture → the check → the first 10 seconds → the full render → the sound effects list → the user downloads the sounds → the sound mix → compare → the final check → title, description and hashtags. Use the exact prompts from this project. Point to the files that already exist instead of copying them: `rules/style.md`, `rules/script-formula.md`, `rules/cheat-sheet.md`, `rules/world.md`, the character, face, place and camera code, `models/credits.txt`.
3. Write down what we learned on this Short (fixes the user asked for, settings that worked, the mistakes the shot check found most) under "Lessons", so the next one starts better.
4. Keep the stops where the user checks: the script, the voice-over and music, the shot pictures, the 10 seconds, the sound, the final checks.
5. Show the user the new command and how to use it, e.g. `/minecraft-short new video`.
