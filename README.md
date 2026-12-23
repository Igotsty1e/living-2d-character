# living-2d-character

A talking 2D character in your game, without Live2D or Spine: pictures drawn in parts, one mesh that bends, and a page
of WebGL. Here is a working example and a skill that lets a coding agent make your own character in your own project.

![Max, a young bank teller in a blue suit, says a line and blinks](example/max.webp)

По-русски: [ru/README.md](ru/README.md).

## Start here: run the example

```bash
git clone https://github.com/Igotsty1e/living-2d-character
cd living-2d-character/example
python3 -m http.server 8000
```

Open `http://localhost:8000`, type a line, press **Say it**. It is one HTML file and nine pictures, no build step. To try
your own character, replace the pictures in `example/max/` with square WebP files of the same size and names: every one is
the same full frame with one part in its place. Then set `NECK` and `LIDS` at the top of the script.

## Then: let an agent make your character

Claude Code, for all your projects:

```bash
git clone https://github.com/Igotsty1e/living-2d-character ~/.claude/skills/living-2d-character
```

Codex CLI:

```bash
git clone https://github.com/Igotsty1e/living-2d-character ~/.codex/skills/living-2d-character
```

Restart the agent, open it in your project and write: **"Make a living character"**. In Cursor or another agent, clone
the repository into the project and write: "Read living-2d-character/SKILL.md and follow it".

The agent looks at your project, asks what it could not find out, then goes step by step: style, pictures, cutting,
animation. It stops for your approval after each one. A character takes from an evening to a couple of days.

You need an agent that works with files and a terminal, an image generator that draws from a reference picture (we use
ChatGPT through the Codex CLI), and Python 3 with Pillow. For video, ffmpeg and Playwright.

## What is inside

- [`example/`](example/): Max, who breathes, blinks and says what you type;
- [`SKILL.md`](SKILL.md): the order of work and the questions the agent asks;
- [`references/pictures.md`](references/pictures.md): what to draw, with prompts, and how to keep one face;
- [`references/cutting.md`](references/cutting.md): from pictures to layers;
- [`references/motion.md`](references/motion.md): the mesh, every timing, video frame by frame;
- [`references/mistakes.md`](references/mistakes.md): what we got wrong.

## Where it comes from

The clients of our browser game [Bankster](https://actuallyshipped.com/games/bankster/) are made this way, 66 people so
far, all from the waist up and facing the viewer. Arms, legs and walking are not solved here: the skill tells the agent
to look up how they are done and try one part first.

MIT licence, Max's pictures included.
