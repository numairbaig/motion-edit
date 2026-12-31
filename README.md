# motion-edit

A Claude skill that turns raw footage (talking head, voiceover, documentary or explainer) into a motion-graphics video for YouTube or Shorts. The original narration and meaning stay; the visuals serve the sentence being spoken.

> [!IMPORTANT]
> ## ⭐ Get my premium skills on Agensi
> Premium skills for AI agents such as Claude and ChatGPT.
>
> ### 👉 **[Visit my Agensi creator page](https://www.agensi.io/creators/numair-baig)**

[![Premium skills on Agensi](https://img.shields.io/badge/Premium_Skills-Agensi-F5C542?style=for-the-badge)](https://www.agensi.io/creators/numair-baig)

## Contents
- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage with Claude](#usage-with-claude)
- [Manual usage](#manual-usage)
- [timeline.json reference](#timelinejson-reference)
- [Design system](#design-system)
- [Quality checklist](#quality-checklist)
- [Extending](#extending)
- [Limitations](#limitations)
- [Troubleshooting](#troubleshooting)

## Features
- Kinetic typography, lower thirds, floating image cards, collages and pixel-art accents
- Animated numbers and comparison stacks
- Transitions: push, whip, zoom, circle, wipe, blur (or a hard cut)
- Film grain, synthesised sound effects, optional music ducked under the voice
- Frame-repeatable rendering: every frame is a function of time
- Resumable renders for long videos

## Requirements
| Tool | Purpose |
|---|---|
| FFmpeg and FFprobe | Analysis, frame extraction, encoding |
| Python 3 | Runs the scripts |
| `numpy` | Sound effects |
| `playwright` with Chromium | Draws the frames |
| `faster-whisper` or `whisper` (optional) | Transcription |

```bash
pip install numpy playwright
playwright install chromium
```

Node.js and npm are not needed. Installing the tools needs internet; rendering does not. Transcription may download a model the first time.

## Installation
**Claude app:** upload `SKILL.md` where you manage skills.

**Claude Code:**
```bash
mkdir -p ~/.claude/skills/motion-edit
cp SKILL.md ~/.claude/skills/motion-edit/
```

### Unpack the code
The scripts and engine are bundled inside `SKILL.md`. The skill unpacks them itself; to do it by hand:

```bash
python3 - SKILL.md ./motion-edit-code <<'PY'
import sys,re,pathlib
t=pathlib.Path(sys.argv[1]).read_text(encoding='utf-8')
for name,body in re.findall(r'^<!-- file: (\S+) -->\n~~~~\w*\n(.*?)^~~~~$',t,re.M|re.S):
    p=pathlib.Path(sys.argv[2])/name;p.parent.mkdir(parents=True,exist_ok=True);p.write_text(body,encoding='utf-8');print(p)
PY
```

This creates:
```
motion-edit-code/
├── assets/engine.html
├── assets/engine.js
└── scripts/
    ├── analyze.py
    ├── render.py
    └── audio.py
```

## Usage with Claude
Send your video and ask, for example:
- "Edit this into a YouTube Short with captions and motion graphics."
- "Make it like this reference video."
- "edit kar do"

| Input | Needed? |
|---|---|
| Raw video | Required |
| Script or SRT with timings | Recommended, especially without a speech model |
| Images you have rights to | Optional |
| Reference video | Optional; its editing style is followed, not its content |
| Music | Optional |

## Manual usage
Run these with `SKILL` set to the unpacked folder.

**1. Analyse**
```bash
python $SKILL/scripts/analyze.py raw.mp4 --work work --transcribe
```
Writes `work/analysis.json` and `work/contact.jpg`. Add `--tighten` to remove long pauses (creates `work/tight.mp4`; all timings then refer to that file). `--noise` (default `-32dB`) and `--min-pause` (default `0.6`) control pause detection.

**2. Write `timeline.json`** (see below).

**3. Check still frames**
```bash
python $SKILL/scripts/render.py timeline.json --stills 1.2,4.8
```

**4. Preview, then render**
```bash
python $SKILL/scripts/render.py timeline.json --preview -o preview.mp4
python $SKILL/scripts/render.py timeline.json -o final.mp4
```
If it prints `PARTIAL` or asks you to run again, repeat the same command until it prints `DONE`. `--budget` (default 270 seconds) limits each run.

## timeline.json reference
```json
{
  "source": "work/tight.mp4",
  "width": 1080,
  "height": 1920,
  "fps": 30,
  "grain": 0.05,
  "auto_sfx": true,
  "sfx": [{"type": "riser", "at": 2.5}],
  "scenes": [
    {"type": "talking", "start": 0, "end": 3.2, "keyword": "BIG IDEA", "keywordAt": 1.4},
    {"type": "title", "start": 3.2, "end": 6, "lines": ["ONE", "IDEA"], "accent": 1, "transition": "zoom"}
  ]
}
```

Rules:
- Scenes start at 0, have no gaps or overlaps, and end at the video's end (within 0.25 s).
- Paths are relative to the JSON file.
- Times inside a scene (`at`, `keywordAt`, `punch`) count from that scene's start. `sfx` times count from the start of the video.
- Optional `music` (file path) and `music_volume` (default 0.12) add a music bed.
- Any scene may have `transition` and `subtitle`.

| Scene type | Fields |
|---|---|
| `talking` | `zoom` [from,to], `punch`, `fx`, `fy`, `keyword`, `keywordAt` |
| `title` | `kicker`, `lines`, `at`, `accent` |
| `cards` | `heading`, `bg`, `items` (2-4): `image`, `label`, `badge`, `crown`, `gray`, `at` |
| `lowerthird` | `name`, `role`, `image`, `gray` |
| `bignumber` | `value`, `prefix`, `suffix`, `decimals`, `label`, `source`, `countFor` |
| `stacks` | `heading`, `items` (2-5): `label`, `value`, `display`, `color`; `source` |
| `montage` | `images` (6-12), `bg` |
| `image` | `src`, `gray`, `framed`, `caption`, `magnify` {`x`,`y`,`at`} |
| `year` | `year`, `image`, `caption`, `gray` |
| `versus` | `left` and `right`: `label`, `image` |

Sound effect types: `whoosh`, `pop`, `click`, `impact`, `riser`.

## Design system
| Colour | Hex |
|---|---|
| bg | `#F7F7F4` |
| teal | `#007F79` |
| bright | `#00A69A` |
| yellow | `#F5C542` |
| red | `#E74C3C` |
| ink | `#252525` |
| grey | `#E5E5E5` |
| pink (montage only) | `#FF5C9A` |

- **Type:** heavy condensed display for headlines (Anton, Bebas, Oswald or a fallback), spaced uppercase sans for labels. Fonts are not bundled.
- **Pacing:** a meaningful change per new idea, usually every 2-5 seconds.
- **Transitions:** 0.3-0.5 s; mostly hard cuts.
- **Sound:** voice first; about one accent per 2 seconds at most.
- **Priority:** storytelling over effects, composition over presets, sync over random timing.

## Quality checklist
- Every scene's still viewed: no clipped or overlapping text, faces not covered
- On-screen text matches the spoken words
- Every number and name is supported by your material
- No stretched faces, wrong images or empty frames
- Final length matches the source; audio present and not clipping

## Extending
Add a scene by writing a function on `S` in `assets/engine.js`. Draw only from `(g, t, scene, T)` and use `tw()` for motion. Do not use CSS transitions or timers.

## Limitations
- No background removal or speaker cutout
- No real 3D camera or true motion blur
- No video-clip B-roll inside scenes (stills only)
- Simple synthesised sound effects
- No built-in word-by-word caption scene
- Long renders are slow: roughly 5x the video length or more

## Troubleshooting
| Message | Fix |
|---|---|
| `missing asset` | Check the path relative to `timeline.json` |
| `first scene must start at 0` | Set the first `start` to 0 |
| `gap/overlap between scenes` | Make each `start` equal the previous `end` |
| `last scene ends ... but video is` | Match the last `end` to the video length |
| `transcribe_error` in `analysis.json` | Install a Whisper package or supply an SRT |
| Boxes instead of Urdu or Hindi text | Install or supply a font with those glyphs |
