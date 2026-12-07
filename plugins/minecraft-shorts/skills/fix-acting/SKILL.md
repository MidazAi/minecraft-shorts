---
description: Step 11 fix-up - The characters look stiff. Sends "The characters look stiff. Add more face and body movement." and renders a new acting test.
argument-hint: "(optional) what looks stiff"
---

# Step 11 fix-up: the characters look stiff

What looks stiff, if the user said: $ARGUMENTS

## The prompt (word for word from the video)

Carry out this prompt now, exactly as if the user had typed it:

```
The characters look stiff. Add more face and body movement.
```

Notes:
- Focus on what the user named above, if anything. Otherwise: blinks, eyes that move before the head turns, eyebrows on every line, faces that react to every line, a breath when standing, bigger arm and body moves on key words, a little squash when landing.
- Compare with the reference frames and the numbers in `rules/style.md`: theirs move a lot more.
- Render a new test as the next version (`renders/acting-test-v2.mp4`, `-v3` …), never overwriting the last one, and tell the user the file name.

When it feels alive, next: **Step 12, the camera** → `/minecraft-shorts:camera`
