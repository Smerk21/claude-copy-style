# copy-style: copy any video's editing style with Claude

Paste a video whose editing you love (a YouTube, Instagram or TikTok link, or a video file). Claude studies it frame by frame,
writes down exactly what makes the style, saves it as a preset, and makes a brand new example video in that style.

No editing skills or code needed. Claude does the work and explains anything you need to do in plain words.

## What you get

- **A style card:** the colours (exact hex codes), fonts, how things move on and off screen, how fast it cuts, where things sit,
  and the editor's signature moves.
- **A preset:** every style is saved in `~/copy-style/presets/`, so next time just say "use my <name> style".
- **An example video:** brand new words and graphics in that style (up to 2 minutes). Your topic, their look.
- **Your own clip, styled:** give it a trimmed clip of you and it lays the style's graphics and motion over it.

## What you need

- **Claude Code** (the Code tab in the Claude desktop app, or `claude` in a terminal). Needs a paid Claude plan.
- A Mac, Windows PC or Linux.
- Free video tools: Node.js 22+, ffmpeg, and yt-dlp for links. If they're missing, Claude walks you through installing them (about 5 minutes, once).

## Install

Open Claude Code and paste:

```
Install the copy-style skill from https://github.com/Smerk21/claude-copy-style for me, then check my computer is ready.
```

(Or download the zip from the green **Code** button, unzip it, drag the folder into Claude Code and say "install this skill".)

Then give it a video:

```
Copy this style: https://www.instagram.com/reel/...
```

Or drag a video file in and say "copy this style". Give it 15 to 30 minutes.

**By hand:** copy `.claude/skills/copy-style` from the folder into `~/.claude/skills/` (Windows: `C:\Users\<you>\.claude\skills\`).
The `.claude` folder is hidden: on a Mac press Cmd+Shift+. in Finder to see it.

## How it works

1. **Brings the video in:** downloads it (or reads your file) and takes the first minute to study, or the part you name, up to 10 minutes.
2. **Reads it frame by frame:** contact sheets every second, then 12 stills a second through the key moments to measure timing. Measures cuts and pulls the real colours.
3. **Writes the style card** and saves it as a preset.
4. **Builds the example** with [HyperFrames](https://github.com/heygen-com/hyperframes), checks stills against the original, then renders an MP4.

Nothing is uploaded anywhere. The example never uses the original's footage, words, logos or people: it copies the style, not the content.

Want a tweak? Say "make the text bigger", "use my brand colours", "faster". Claude changes it and renders again.

## If something goes wrong

Tell Claude what happened. If a link won't download (Instagram and TikTok sometimes block it), save the video and drag the file in.
The full check is `node ~/.claude/skills/copy-style/kit/style.mjs check`.

## For Claude: installing this skill

1. Download: `git clone --depth 1 https://github.com/Smerk21/claude-copy-style ~/claude-copy-style` (no git? download
   `https://github.com/Smerk21/claude-copy-style/archive/refs/heads/main.zip` and unzip it there). If the user gave you the folder, use that.
2. Copy `.claude/skills/copy-style` to `~/.claude/skills/copy-style`. Ask first.
3. Read `~/.claude/skills/copy-style/SKILL.md` and do its Step 1 (the setup check) right away.
4. To update: pull (or download) again and copy the folder over the old one (presets in `~/copy-style/presets/` are untouched).

## Credits

Based on [claude-copy-style](https://github.com/jasonc00person/claude-copy-style) by Jason Cooperson (MIT), extended with
presets, longer studies and examples, and styling your own clips. Rendering by [HyperFrames](https://github.com/heygen-com/hyperframes)
(Apache 2.0). Downloads by [yt-dlp](https://github.com/yt-dlp/yt-dlp). MIT licensed. Not affiliated with Anthropic.
Copy styles, not content: use what you make on your own videos.
