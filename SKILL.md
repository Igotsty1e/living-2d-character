---
name: living-2d-character
description: >
  Makes a living 2D character in the current project: pictures drawn in parts by an image generator, cut into layers by
  scripts, brought to life on a bending mesh in code (breathing, blinking, glances, lip movement, reactions, locks of
  hair), and 60 fps video frame by frame. Use when asked for a living or talking character, an animated portrait,
  2D character animation, or "like Live2D but in code". Triggers: "living character", "talking character", "animate a
  2D character", "animated portrait", "living portrait", "живой персонаж", "оживи персонажа", "говорящий персонаж".
---

# A living 2D character in this project

The character breathes, blinks, looks around, speaks with the lips, is glad or hurt, and the hair swings in locks. An
image generator draws it, scripts cut it into layers, and the project's own code moves it. The numbers and mistakes come
from a released browser game.

Read each file before its step:
- `references/pictures.md`: what to draw, prompts, keeping one face;
- `references/cutting.md`: cutting into layers;
- `references/motion.md`: the character in code, all timings, video;
- `references/mistakes.md`: check it before you show anything;
- `example/index.html`: the smallest working version, one page of WebGL.

## Rules

1. **One character at a time.** Start the second when the first is accepted.
2. **The person approves every step:** the style, each picture, each video. A yes for one is not a yes for the next.
3. **Show it as a player will see it:** the real size, an enlarged piece, a short video.
4. **Look at every picture yourself** before you show it, and measure what can be measured. Do not offer variants that
   share the same fault.
5. **Do not invent.** If you do not know how a movement is done, see "When you do not know" below.
6. **Keep notes on the character** in the project's documents: decisions, numbers, sources, mistakes.
7. **Leave accepted work alone.** A fix touches only what the person named.
8. Follow the project's rules. Delete and install nothing without asking. Keep 5 GB free before rendering video and
   delete the frames right after.
9. Speak the person's language, briefly. Ask for decisions with two to four options and a recommendation.

## Step 1. The project first, then the questions

Find out what it is built with (web, React, PixiJS, Phaser, Unity, Godot, video), where pictures and code live, whether
there is a style and other characters, and what is installed. Then say in one message what you understood, and ask only
what the project did not answer:

1. Who is the character: name, age, occupation, temper, clothes? Is there a drawing or a photo?
2. Style: examples they like?
3. Where does it live: screen or scene, size on screen? Is a video needed too?
4. Framing: face, waist up or full height? Waist up is proven; full height goes through research and trials.
5. Movements: breath, blink, glances, speech (from text or a voice), joy, anger, a gesture of their own, hair, arms.
6. How many characters? Several means one style and one scale.
7. Which image generator, is there a subscription, and may you install missing programs?

If there is no answer, propose a default.

## Step 2. Who leads, who draws

Check that names and terms are current, then propose:
- **leads:** the strongest coding model at hand (we used Claude Opus 5.5 in Claude Code);
- **draws:** ChatGPT's image generation, handy through the Codex CLI on a subscription: `codex exec` with a request to
  call the built-in image generation once, references with `-i file.png`, the result in `~/.codex/generated_images/`.
  Sign in with ChatGPT: with an API key every picture is billed. Without Codex, write the prompt and the list of
  references and let the person draw it in ChatGPT;
- **another generator:** any that draws from one or two references and gives a flat background. Test it on the "change
  only the mouth" edit first: that is where generators fail;
- **the bending mesh:** your own WebGL or PixiJS `MeshPlane` on the web, the 2D Animation package in Unity, `Polygon2D`
  with `Skeleton2D` in Godot. Cutting: Python with Pillow. Video: ffmpeg.

## Step 3. Style and proportions

1. Three to five pictures of the style and one to three free photos of a similar person; note the sources. They are for
   understanding, not for copying somebody's character.
2. **Style paragraph:** how the face, eyes, nose, mouth, hair, clothes, shadows and outline are drawn. Word for word in
   every prompt.
3. **Proportions as numbers:** head, eye line, chin, shoulder width in percent of the frame. Without them you get a big
   head on narrow shoulders.
4. **A sample:** one character in the style, approved by the person. For every later character this picture is the only
   reference. It sets how things are drawn, never whose face it is.

## Steps 4 to 7

4. **Pictures** (`references/pictures.md`): complete, bald, hair alone; then every mouth, eye and expression as a small
   change of the bald frame. Never a new drawing of the whole face.
5. **Cutting** (`references/cutting.md`): key out the background, one frame size for all, marks by hand.
6. **The living character** (`references/motion.md`): layers on one mesh, one clock, weights, timings. A test page
   first, then its place in the project.
7. **Video** (`references/motion.md`): frame by frame on a virtual clock, never a screen recording.

## When you do not know how to do a movement

Arms, legs, a walk, a turn, clothes, a tail, wings:
1. Read the primary sources: Live2D Cubism (standard parameters, physics), Spine (bones, meshes, IK, physics
   constraints), Rive, Disney's twelve principles, Richard Williams' "The Animator's Survival Kit", Preston Blair's
   mouth chart.
2. Write three to seven rules with numbers and links into the notes and show them to the person.
3. Try one part, make a video, show it. Do the rest only after a yes.
4. Draw new pictures by the rules in `references/pictures.md`.

For full height: body parts as separate layers that overlap at the joints, each on its own bending mesh, bones with IK
for the legs. Stiff pieces on hinges look wooden. A complex hand gesture is often easier as a few drawn poses changed
during a quick movement.

## Begin

Look at the project, then write one message: what you understood and the questions of step 1 that remain.
