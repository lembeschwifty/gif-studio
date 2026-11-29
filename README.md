# GIF Studio

**Prototype Demo GIF Studio** — turn any project's prototype into an animated GIF walkthrough. Pick a template, edit the demo script (JSON), preview, render, and download — all in one portable HTML file. Zero dependencies, fully offline, works straight from `file://`.

![zero dependencies](https://img.shields.io/badge/dependencies-0-blue) ![format](https://img.shields.io/badge/format-GIF89a-informational) ![offline](https://img.shields.io/badge/offline-yes-green)

## What it is

A single `index.html` that contains everything:

- a **script editor** (JSON) describing your demo as scenes
- a **live preview** canvas that plays your demo like a screencast
- a hand-written **GIF89a + LZW encoder** (no libraries) that renders each scene to frames and assembles a real animated GIF
- templates for several real projects (SandCastle, ImaPort, ImaDeco, the League harness) plus a blank one to write your own

## Quick start

1. Open `index.html` in any browser (double-click it; no server needed).
2. Pick a template or paste your own script into the editor, then press **Load script from editor**.
3. Press **▶ Preview** to watch it.
4. Choose width, frame rate, pace and loop count, then press **⚙ Render GIF**.
5. Press **⬅ Download GIF**. Done.

## Demo script format

Top level: `project`, `subtitle`, `version` (sidebar), `nav` (sidebar items), `theme` (optional, e.g. `{ "accent": "green" }`), `scenes`.

Each scene: `label`, `nav` (highlighted sidebar item), `title` (panel heading), `duration` (seconds, ≤ 20), optional `caption` (`{ "t": 0.5, "text": "..." }`), and `elements`:

| kind | what it draws |
|---|---|
| `panel` | bordered panel with a title (`x, y, w, h, title`) |
| `list` | rows that appear one by one (`rows[{text, tag, tagColor}]`, `start`, `step`, `rowH`, `tagX`) |
| `code` | typing source code (`cps`, `lines`, optional `badges`) |
| `term` | terminal with `cmd`, `dim`, `ok`, `bad`, `amber` line types, optional exit badge |
| `rows` | a failure table (`rows[{fail, col1, col2, col3}]`, `cols`) |
| `chips` | small status pills (`items[{x, y, text, fg, bg}]`) |
| `callout` | highlighted takeaway box (`lines[{text, size, color, bold}]`) |
| `advice` | numbered advice list |
| `highlight` | dashed, pulsing focus box |
| `arrow` | animated pointer |

Colors: `bright dim amber lamber green red blue lblue lgreen lred`.

Scripts are plain JSON — save them, share them, import them (**↑ Import .json**) or hand one to someone else on the team. The script reference is also available in the app under *Script reference*.

## Example

[`examples/sandcastle-demo.html`](examples/sandcastle-demo.html) is a sample self-contained output: a rendered demo of SandCastle (a Docker-like sandbox with full network lockdown) showing blocked-egress attempts, exit codes and attribution — a good reference for what a finished demo script can express.

## Technical notes

- Logical scene resolution is 480×270; output scales to 480/640/800 px wide.
- The GIF encoder quantizes to a fixed 16-color palette and compresses with hand-written variable-width LZW (verified round-trip against independent GIF decoders).
- Rendering is chunked and yielded so the UI stays responsive on long demos.
- One HTML file, no build step, no CDN, no telemetry.

## License

MIT — see [LICENSE](LICENSE).
