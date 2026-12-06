---
name: copy-style
description: "Copies the editing style of a reference video (YouTube, Instagram or TikTok link, or a file): studies it frame by frame (first minute by default, up to 10 min), writes a style card (palette, type, motion, rhythm, layout, signature moves), builds and renders an original example in that style with HyperFrames saves it as a reusable preset, and can put the style's graphics over the user's own clip. Use when the user pastes a video and says copy/steal/study this style, reverse engineer this edit, or make my videos look like this."
---

# Copy a video's style

The person gives you one video whose editing they love. You study it like an editor would, write down what makes the style,
and prove you got it by making a short, brand new example video in that style. They get two things:

1. **`style-card.md`**: one page that names the style: colours, fonts, how things move, how fast it cuts, where things sit, and its
   signature moves.
2. **`renders/example.mp4`**: an original example of up to 20 seconds, new words and new graphics, built in that style.

**Who you're talking to:** usually a creator, not a coder. Talk like a friend who edits: short, plain words, no jargon. Don't
explain code, file formats or commands unless they ask. Say what you're doing in one line ("Reading the video frame by frame
now"), do it, show the result.

`SKILL_DIR` below means the folder this file is in. The tool is `SKILL_DIR/kit/style.mjs`.

## Scope

- Studies the first minute by default; pass `--seconds` (up to 600) to study more.
- Example videos go up to 120 s; five renders per project before `--more "why"` is needed.
- Every style card is saved as a preset in `~/copy-style/presets/`, and Step 7 can lay a style over the person's own clip.

## Step 1: is this computer ready? (always first, once per computer)

```bash
node --version
ffmpeg -version
```

- **Node missing or older than v22**, or **ffmpeg missing**: stop and tell them: "Before we can copy a style, your computer needs
  two free tools that handle video. I'll walk you through it, it takes about 5 minutes." Then follow [setup.md](setup.md) for their
  system, one step at a time. Offer to run the install commands for them; ask before you do.
- Both there: run the full check.

```bash
node SKILL_DIR/kit/style.mjs check
```

Every line should be ✅ (the yt-dlp line can be ⚠️: it only matters for links). For a ❌, do what its arrow says, then run the check
again until it says "All set". The first run downloads HyperFrames (the free engine that turns the example into video), about a
minute. If the render browser is missing, tell them it's a one-time download of about 200 MB, then run
`node SKILL_DIR/kit/style.mjs check --fix`.

HyperFrames is pinned to the version this kit was tested on (0.9.40). If anything says a newer version is available, ignore it:
never upgrade it. The tools print a lot of technical output; don't pass it on, just say what happened in a line.

## Step 2: the reference, and what the example is about

1. **The reference.** A link (YouTube, Instagram, TikTok) or a file they drag into the chat. Links need yt-dlp (Step 1 checks it).
   If a download fails (Instagram and TikTok sometimes block it), ask them to save the video to their computer and drag the file in.
2. **Which part.** Default: the first minute (`--seconds` up to 600 for more) (that's usually the hook, the most edited part).
   If they say "the part at 2:10", start there.
3. **What the example is about**, in one short question: "What should the example video be about? A topic from your niche, a
   line you'd say, or should I pick?" If they don't care, pick a topic that suits their niche (or a neutral one) and say so.
   Never use the reference's own topic, script, names or numbers.
4. **Make a project** (default: `~/copy-style/<style-name>`), named after the reference in a few words
   (the creator or the video: `money-explainer-reel`, `podcast-clip-style`):
   ```bash
   node SKILL_DIR/kit/style.mjs init ~/copy-style/<style-name>
   cd ~/copy-style/<style-name>
   node style.mjs reference "<link or file>" [--from 2:10]
   ```
   Every command after this runs inside that folder (or by its full path from anywhere:
   `node ~/copy-style/<style-name>/style.mjs sheet`). A mistyped option stops with the options it takes.

## Step 3: study it like an editor

You can't watch video, so you read it as stills. Go wide first, then close. Every time the tools print is seconds into the
studied minute: when they started with `--from`, add that start before you tell the person a moment ("at 0:34 in the video").

```bash
node style.mjs cuts
node style.mjs sheet
node style.mjs colors
```

1. **Read every sheet**, every tile (they're in time order, left to right, top to bottom; the terminal says which seconds each sheet
   covers). Write down, in plain words, what happens: what's on screen, when it changes, what keeps coming back. The `cuts` numbers
   tell you the pace.
2. **Pick the signature moves: three at most.** The things a viewer would recognise this editor by (a zoom that slams in, a
   number that counts up on a blue card, captions that pop word by word, a paper texture, a flash between shots).
3. **Get close on each one.** A burst of stills through its entrance and exit, then full-size frames of it settled:
   ```bash
   node style.mjs sheet --from 3 --to 4.5 --fps 12
   node style.mjs frames --at 3.9
   ```
   From the burst: how long it takes to arrive, in seconds (count tiles: at 12 fps each tile is 1/12 s, so 10 tiles is 0.83 s;
   write every timing in seconds from here on), whether it eases out, bounces,
   slides or pops, and how it leaves. From the frame: the type (heavy or light, rounded or sharp, all caps or not, tracking), sizes
   as a share of the frame height, margins, corner radius, shadow, glow, texture.
4. **Colours** come from `study/colors.json`, read against the sheets: footage (skin, a room) counts too, so name which hex is the
   background, the type, the accent. The small bold colours are often the accent.
5. **Fonts:** you can't know the exact font from a still. Name what it looks like and pick the closest of the fonts the example can
   use by name: Inter, Montserrat, Outfit, Nunito, Oswald, League Gothic, Archivo Black, Space Mono, IBM Plex Mono, JetBrains Mono,
   EB Garamond, Playfair Display, Source Code Pro, Roboto, Open Sans, Lato, Poppins. Say it's a close match, not the original.

## Step 4: write the style card

Copy [style-card.md](style-card.md) to `style-card.md` in the project and fill it in. Real numbers where you measured them (hex
codes, frames, shares of the frame, cuts a minute), plain words everywhere else. One page: if a section has nothing real in it,
say so in one line rather than padding it. Show them the style card's key lines before you build ("Here's what I found: ..."),
then keep going without waiting.

## Step 5: build the example

```bash
node style.mjs example --seconds 15
```

It writes `example/index.html`, shaped like the reference (landscape 1920 x 1080, vertical 1080 x 1920 or square), already
rendering as a plain sample. Rewrite it in the style:

- **Two or three graphics, each one a signature move**, on new words about the topic from Step 2. 10 to 20 seconds by default; longer (up to 120 s) if asked.
- **New content only.** Different words, different numbers, a different number of items, so the layout has to work for real.
  Nothing from the reference goes in: no frames, no screenshots, no logos, no people, no footage, no lines from its script.
- **Where the reference shows a person or camera footage,** keep the stand-in panel ("YOU, TALKING HERE") and restyle it to fit:
  the example shows the graphics, not anyone's footage.
- **The look is the card's look:** palette as CSS variables, the fonts you picked, sizes in `var(--u)` units (one unit is a pixel on
  a 1080 px frame height), the measured timings in seconds, and the eases.
- **A number that counts up** (a price, a view count, a percent): the template's `count()` helper does it, already used on the sample's
  number.
- Keep the rules listed at the top of the template (every timed element is a `.clip` with `data-start` and `data-duration`, animate
  a child of the clip, no CSS transform on what GSAP moves, no randomness or timers). The root's `data-duration` is the length.

Then look before you render. Stills cost nothing:

```bash
node style.mjs snap
```

Open `renders/snaps/contact-sheet.jpg` and actually look, next to a reference sheet. Same palette, same type feel, same amount of
air, same kind of motion? Anything cut off, overlapping or unreadable? Would someone who knows the reference say the same editor
made it, while it's clearly not a copy of the reference's graphics? Fix the HTML and snap again until it's right. `--at 2.1,2.4`
takes stills at the seconds you pick (use it on entrances). If `snap` lists lint problems, fix those first.

```bash
node style.mjs render
```

Five renders per project; a sixth needs `--more "why"`. Each render is a new file (`example.mp4`, `example-2.mp4`, ...).

## Step 6: hand it over

Tell them, in a few short lines (and that the style is saved as a preset):

- where the example is (the full path to the newest render) and where the style card is
- the style in one sentence, and the two or three moves you rebuilt
- anything you couldn't copy and why (a 3D shot, real footage, a font you could only match closely)

## Step 7: save the preset, and use it on their own clip (optional)

1. **Always save the preset:** copy `style-card.md` to `~/copy-style/presets/<style-name>.md` (make the folder if needed).
   Next time they say "use my <style-name> style", read that preset instead of studying the reference again.
2. **On their own clip** (when they ask): make a new project with `init`, skip `reference`, and run
   `node style.mjs example --seconds <clip length, up to 120>`. Copy their clip into `example/assets/` and replace the stand-in
   panel with a `<video class="clip">` of it (`data-start="0"`, `data-duration` = its length, `muted` off so their voice stays).
   Then place the preset's signature moves on the moments that need them (a number they say, a list, a key word), timed to their
   words. Ask them for the lines or read them from the clip (`ffmpeg` audio plus a transcript if one is available).
3. Be honest about what this does: it adds the style's graphics and motion over their clip. It doesn't cut out pauses or retakes,
   so ask for a clip that's already trimmed.

## When something goes wrong

- **The download fails:** some sites block downloaders. Ask them to save the video another way (their phone's screen recorder
  works) and drag the file in.
- **The sheets look black or empty at the start:** the video opens on black. Study from a later point with `--from`.
- **`cuts` finds almost nothing but the sheets clearly change:** the changes are soft (slides, fades over one shot). Trust the sheets;
  `node style.mjs cuts --threshold 0.15` catches softer ones.
- **The snapshot shows a black frame or nothing moves:** open `example/index.html` in a browser and read the console for the error.
- **A render fails on the first try:** run `node style.mjs check` (the render browser may be missing) and try again. Fails twice:
  tell them what the error says, in plain words.
- **A font won't show:** only the fonts listed in the template work by name. Pick the closest one, or download a free font file
  (Google Fonts) into `example/assets/fonts/` and add an `@font-face` for it.
