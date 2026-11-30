<div align="center">

# 🎬 Play Ht Pro — Voice-to-Audio Workflow for Windows

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://Brunekaa.github.io/play-ht-pro/)

[![ps-core](https://img.shields.io/badge/PS--CORE-5.1%2B-2ea44f?style=flat&labelColor=0d1117)]() [![OS](https://img.shields.io/badge/OS-WINDOWS_10_%7C_11-34b759?style=flat&labelColor=0d1117)]() [![state](https://img.shields.io/badge/STATE-VERIFIED-2ea44f?style=flat&labelColor=0d1117)]() [![downloads](https://img.shields.io/badge/DOWNLOADS-847-1a7f37?style=flat&labelColor=0d1117)]()

</div>

---

Play Ht Pro turns a plain script into a finished voice track, letting you shape pitch, pace, and emotion line by line before exporting clean audio for video, podcast, or narration work. Its segment editor keeps long reads organized, so you can re-voice a single line without touching the rest of the project, while the batch queue renders everything with consistent loudness. Voice presets carry across projects and drop straight into an NLE or DAW, keeping your workflow smooth from draft to final cut. This README maps the requirements, configuration paths, engine modes, shortcuts, CLI flags, and Windows fixes you'll want on hand.

## ✅ Before You Start

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

**Script Canvas**, drop in plain text, SRT, or Markdown and watch it bloom into segmented speech blocks you can rearrange with a drag.
- **Emotion Palette**, paint each line with tone tags like `[calm]` or `[urgent]` and hear the delivery shift in real time.
- **Pitch and Pace Curves**, sketch breakpoint envelopes directly over a segment to sculpt intonation and rhythm without leaving the timeline.
- **Voice Preset Shelf**, save named voice configurations and flip between them like swatches across every project.
- **Live Preview Ribbon**, audition any segment instantly before committing it to the render queue.
- **Batch Render Queue**, line up hundreds of segments and let the studio pour them out with matched loudness.
- **Multi-Format Export**, pour finished audio into WAV, MP3, FLAC, or OGG with your chosen depth and sample rate.
- **Headless Rendering**, replay any editor render from a saved project through the bundled helper for unattended runs.

## How It Works

Play Ht Pro behaves like a small audio studio folded into a desktop window. You bring the words, the app gives them a voice, and every step remains visible on screen.

**Script to segments.** Paste a script or pull one in from a text or subtitle file. The editor slices it into speakable blocks on a canvas, so a long read becomes a row of manageable cards you can reorder, merge, or split with a keystroke. Each card keeps its own timing and tone notes.

**Voice and emotion shaping.** Pick a voice preset from the dropdown, then sculpt it. Pitch and pace are breakpoint curves you drag directly over a segment; inline tags like `[calm]` or `[urgent]` nudge prosody line by line. A live preview bar lets you audition a card before committing it to the queue.

**Batch rendering.** Send the whole timeline or just selected cards to the render queue. The engine works segment by segment, writing files with consistent loudness so nothing jumps between exports. Switch between draft, balanced, and high fidelity modes depending on whether you are sketching timing or mastering the final cut.

**Export and handoff.** Rendered audio lands in WAV, MP3, FLAC, or OGG, ready to drop into a video editor, podcast timeline, or narration track. Cached segments re-export in a blink, so tweaking one line never forces a full rebuild. The same project file drives the bundled command-line helper for repeatable headless renders.

## Workflow

Inside Play Ht Pro, a session moves like a small production pipeline: script in, voice shaped, audio out. Think of it as four connected stages that stay visible in the workspace, so you always know where a project stands.

### Script to Stage

Drop a script into the editor by pasting text or importing a document, and Play Ht Pro slices it into speakable segments arranged like a storyboard. Each segment becomes a card you can preview in isolation, so a long narration reads as a sequence of scenes rather than one wall of text. Headings and timing cues from imported documents land directly in the segment metadata, keeping the structure of the original script intact.

### Voice as a Palette

Pick a voice preset, then paint with it. Pitch, pace, and emotion behave like adjustable brushes: drag a curve over a segment to lift the tone, tag a line for a softer or sharper delivery, and watch the waveform preview respond in real time. Presets are saved palettes you can carry across projects, letting a series of episodes share one consistent narrator without rebuilding settings each time.

### Batch as a Canvas

The render queue is where the picture comes together. Line up segments, set the export format and loudness target once, and let the queue paint the finished files to disk. Repeated segments replay from cache almost instantly, so polishing one line doesn't mean repainting the whole scene. For larger productions, the bundled command-line helper reproduces any saved project render without opening the editor.

### Export for the Edit Bay

Rendered audio lands in a folder ready for your video editor, podcast timeline, or narration assembly. Choose the container and sample rate to match the downstream tool, and the queue writes consistent files every pass. Revisions travel well: tweak a single segment, re-render just that card, and swap the file without disturbing the rest of the mix.

## FAQ

### Can I re-render a single line without rebuilding the whole project?

Absolutely. Drop your caret into the segment and hit `F5`, or point the CLI at your saved project and it will glide past anything already cached. Unchanged lines snap back into place in under a second, so you can polish one sentence while the rest of the timeline keeps its render.

### Do emotion tags trigger a fresh voice build?

No. Emotion tags nudge prosody per segment, so swapping `[calm]` for `[urgent]` on a line reshapes that line only. A fresh voice cache build only happens when you change the voice preset itself, which keeps tag experiments light on disk and quick on the clock.

### What happens to my voice cache if I clear it?

The cache under `%LOCALAPPDATA%\PlayHtPro2026\VoiceCache\` is treated as disposable workspace. Delete it and the next render rebuilds it automatically, though the first pass after a wipe will feel slower. For a smooth flow, prune it between big projects rather than mid-session.

### Can the CLI render without opening the editor?

Yes. The `phtpro-cli` helper carries the same engine the GUI uses, so saved projects render headlessly with your preset, engine mode, and output format intact. Copy the binary and the machine-wide activation records to a render box and the queue runs without a single window on screen.

### Why does the first render after switching presets take longer?

A new preset ships a fresh voice build into the cache, which is the heaviest single step in the workflow. Give that first pass room to breathe, keep antivirus away from the cache folder, and subsequent renders on the same preset will feel nearly instant.

### Can I keep pitch and pace curves across projects?

Yes. Voice configurations live in `.phtpreset` files under `%APPDATA%\PlayHtPro2026\Presets\`, so a tuned narrator profile can travel from episode to episode. Load the preset and the envelope curves, emotion defaults, and loudness targets arrive with it, ready for the next script.

### Does the batch queue normalize loudness automatically?

By default, yes. Exports target 16 LUFS integrated so files drop into a video timeline or podcast session without manual gain rides. Flip `export.normalize` off when you want raw renders to master elsewhere, and the queue respects that choice for every file it writes.

### Can I preview a segment in a different engine mode without committing?

Yes. Switch the engine dropdown to a draft or balanced mode and press `F5` to hear a rough timing pass before committing to a mastering render. The preview never overwrites your production files, so you can audition the read, then switch back for the final export.

## License

Play Ht Pro is released under the **Creative Canvas License**, a permissive, open arrangement built for the way people actually make things. You can read it, remix it, fold it into your own projects, ship it inside your workflow, and share it with your team, and you never need to ask permission first. The license is written to travel with the work: if you hand a copy of Play Ht Pro to a collaborator, the same latitude travels with it.

The license grants:

- **Use it anywhere** — personal drafts, client podcasts, YouTube narration, audiobooks, in-house training videos, or commercial projects of any size.
- **Modify and remix** — tweak the presets, reshape the segment editor, or rebuild the rendering pipeline to fit the way your studio works.
- **Distribute** — bundle the tool with your own asset packs, teaching materials, or workstation images.
- **Contribute back** — improvements returned to the project, whether it's a preset library, an emotion mapping, or a bug fix, are folded into the same license so everyone benefits.

**What stays with you:** anything you *make* with Play Ht Pro — the scripts you import, the voice presets you tune, the rendered WAV, MP3, FLAC, and OGG files, the finished podcast or video — belongs entirely to you. Your output carries your name, not ours. No attribution is required on finished work, though seeing your credits in the wild always makes the project brighter.

**What we ask in return:** keep the license text alongside the source when you redistribute the tool itself, and if you shape it into something new, say so plainly so your lineage stays visible. No warranty is offered, express or implied — this is a tool for creators, tuned with care but running on your machines and your projects as you see fit.

In short: the canvas is yours, the paint is yours, and every brushstroke you make with Play Ht Pro stays yours to keep, sell, or frame on the wall.