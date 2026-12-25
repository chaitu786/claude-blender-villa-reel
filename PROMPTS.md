# The prompts

These are tidied-up versions of the brief and the fixes from our build. Use them in order and change the words in [brackets].

## 1. The brief
```
Write a Blender Python script that builds and animates a [two-storey villa]
rising from an empty plot. Vertical video, 1080x1920, 30 frames a second,
20 seconds. No people and no voice.
Style: a small model on a square block of soil, plain warm background, soft
daylight that turns to evening at the end with the lights on.
Build everything in the script, with no downloaded models.
Do not invent engineering values. Choose sizes by eye and say so in the script.
```

## 2. The order and movement
```
Use this order, two seconds each: empty plot with a glowing outline of the
house, foundation, plinth, columns, beams and slab, upper floor, brick walls,
plaster and windows, roof and garden. End on an evening shot.
Parts should grow or drop into place one after another, not all at once.
Lay the bricks row by row and leave gaps for the windows and doors.
```

## 3. The camera
```
Use one slow camera move around the house, with no cuts. Start high enough to
see into the foundation, then come down lower for the last shot. The house
should fill about two thirds of the width. Keep the top 12% and the bottom 20%
of the frame free of important details.
```

## 4. Test pictures
```
Before rendering the video, render one small test picture from the middle of
each step. Put them on one sheet and list everything that looks wrong.
```

## 5. The opening
```
Render the final shot again as a plain grey model. For the first two seconds,
show the grey model on the left and the finished house on the right, with a
line that slides across to reveal the finished house.
Title: ["This house doesn't exist"].
```

## 6. Step titles
```
Add a title card for each step: a number, the step name and one short line in
plain words. Add a progress bar with one part per step. Use calm colours that
match the scene, and show "Simplified, not a building guide" on screen.
```

## 7. Sound
```
Generate a simple 120 beats-per-minute track in code, with a soft hit when each
step starts. No samples and no copyrighted music.
```

## 8. The preview
```
Render a quick preview at half size, every third frame, with titles and sound.
Then stop and wait for my changes.
```

## 9. The final
```
Render the final version. If the render stops, carry on from the last finished
picture. When it is done, check the size, length and sound, and look at frames
from every step before you show me.
```

## 10. Cover and caption
```
Make a cover picture that matches the first frame, and keep the text readable
when it is cropped for the profile grid. Write a caption with a one-line hook,
the steps, one question for the comments and up to five hashtags.
```
