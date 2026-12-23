# The living character in code

Every layer is a picture on a mesh of about 30×30 cells that bends. Order: hair behind, body with the face, patches of
the face (lids, mouth), hair in front. Everything runs on **one clock**: a single time `t` that can be set from outside.
Without it there is no smooth video. The smallest version of all this is `example/index.html`.

**Weights of the mesh points:**
- the head leans on the top of the neck (the axis at the jaw) with a smooth fall-off, no seam;
- the clothes do not bend at all below the collar line. Mark that line by hand, 5 to 13 points from one shoulder round
  the neck to the other, and the points where the shoulder turns into the arm;
- the body follows with a third of the head's angle on a slower spring; the bottom edge stands still.

**Parameters** after Live2D's standard ones (head angle, body angle, breath, shoulders), each on its own damped spring.

**Numbers we accepted after trials:**
- at rest: breath and a slight sway;
- blink: shut in 55 ms, open in 110 ms, about every 4 s, every seventh one double. The lid comes down from above; shut
  eyes must not just appear;
- a change of face only behind shut lids: two faces blended show double features;
- glances: held for 0.5 to 1.8 s, the jump takes about 45 ms, mostly at the viewer;
- speech: head and chin still, only the lips live. Phrases of 2 to 5 words, a syllable is a consonant and a vowel, a
  stressed vowel lasts 180 to 230 ms, no shape under 70 ms, calm lips between phrases;
- "yes": a short dip, a small hop of the whole body with no squash, the landing, a happy face. A high hop where the body
  lags behind the shoulders looks like jelly;
- "no": a flinch on the calm face first, then the hurt face with the lips arriving in two in-between pictures, 75 ms
  each; the body sinks and turns aside, the eyes lead the head;
- after a reaction a blink hides the way back to the calm face, and the head returns with a small overshoot;
- a wink: the eye shut for about 0.22 s, the head tilts a little;
- hair: each lock is a chain of spring pendulums. Mark the centre line from the root (the crown stays stiff) to the tip
  and the half-width at each point. The root's acceleration drives it, the swing travels down with a delay, the limit is
  soft (`tanh`). Short hair and sideburns do not swing;
- with `prefers-reduced-motion` show the calm picture.

**Check the mesh** on a page with the grid drawn over extreme poses: no flipped triangles, areas between 0.5 and 1.8 of
the original, the length of a lock within 8 %.

**On a web page:** desktop Chrome keeps 16 live WebGL contexts and drops the rest. Create the canvas when the portrait
is visible and release it (`WEBGL_lose_context`) when it leaves. Small faces in lists are plain images.

**A test page** apart from the main screen: a long line of speech and the full scenario (rest, speech, yes, no, their
own gesture). When it is accepted, put the character into its place.

## 60 fps video, frame by frame

A screen recording stutters. Step the clock instead:

1. With Playwright, before the page loads, set `window.__clock = { t: 0 }`; the character reads its time from there. In
   an engine use a fixed time step and save the frames.
2. For frame `i` set `t = i * 1000 / 60`, wait for two `requestAnimationFrame`, take a screenshot of the canvas with a
   `deviceScaleFactor` of 2 to 4.
3. Assemble: `ffmpeg -framerate 60 -i out/f%04d.png -c:v libx264 -pix_fmt yuv420p -crf 15 -preset slow -tune animation
   -movflags +faststart video.mp4`.
4. Take eight frames out of the finished video and look at them before you show it. Then delete the frames.
