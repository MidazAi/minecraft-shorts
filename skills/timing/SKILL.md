---
description: Step 7 of 17 - Voice-over, music and timing. After the user records or generates the voice-over (script/voiceover.mp3) and downloads a Pixabay track into the music folder, Claude lines every shot up with the voice-over, finds the beats, the quiet parts and the biggest moment (script/music-map.md), moves the cuts onto the beats and puts the biggest moment on the drop.
argument-hint: "(no arguments)"
---

# Step 7 of 17: Voice-over, music and timing

## By hand first (show the user these steps)

**The voice-over**
1. Record `script/voiceover.txt` yourself (a phone voice memo is fine, in a quiet room), or generate it with an AI voice (for example ElevenLabs, https://elevenlabs.io, Text to Speech).
2. Save it as **`script/voiceover.mp3`** (one file for the whole voice-over).

**The music**
1. On Pixabay (https://pixabay.com/music/), search the 3 words Claude gave you in step 6 (they're at the end of `script/shots.md`).
2. Pick a track that fits the mood and is **at least as long as the Short**.
3. Download it into the **`music`** folder.

## Claude: check first

- `script/shots.md` must exist. If not, point the user to `/minecraft-shorts:script` and stop.
- If `script/voiceover.mp3` is missing, or `music/` is empty, say which one, show the steps above and stop. They run `/minecraft-shorts:timing` again when the files are in. (If the voice file has another name or format, offer to convert or rename it with FFmpeg.)

## The prompt (word for word from the video)

Carry out this prompt now, exactly as if the user had pasted it:

```
The voice-over is in script/voiceover.mp3 and the music is in the music folder. Line every shot in script/shots.md up with the voice-over, so the picture changes exactly when the words do. Then find the beats in the music, where it gets quiet, and the biggest moment. Save it as script/music-map.md. Move the cuts onto the beats, put the biggest moment on the drop, and end the video when the music ends.
```

How to do it well:
- Find the time of every spoken word with Whisper (`pip install faster-whisper`, word timestamps on) and save it as `script/word-times.json`. Each shot starts on the first word of its line.
- Find the beats with Python (for example `librosa` beat tracking, `pip install librosa`), the quiet parts from the loudness, and the drop (the biggest jump in loudness).
- Move each cut to the nearest beat, but never more than a few frames away from its word. If the music is longer than the voice-over, trim it so the video ends when the music ends (with a short fade).
- Update the times in `script/shots.md` and keep the old version as `script/shots-v1.md`.

## When it's done

Show the user the new shot times and where the drop lands (which shot, which line).

Next: **Step 8, the 3D models** → `/minecraft-shorts:models`

Stop here. Don't start the next step yourself.
