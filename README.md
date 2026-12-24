<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme/hero-dark.svg">
    <img src="docs/readme/hero-light.svg" alt="BestOfBurst. Ten thousand frames. Circle the best." width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/IHANsaja/BestOfBurst/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/IHANsaja/BestOfBurst?style=flat-square&label=release&labelColor=121211&color=D42A1C"></a>
  <a href="https://github.com/IHANsaja/BestOfBurst/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/IHANsaja/BestOfBurst/total?style=flat-square&label=downloads&labelColor=121211&color=FF5A40"></a>
  <img alt="Windows 10 and 11" src="https://img.shields.io/badge/Windows-10%20%C2%B7%2011-E6E4DE?style=flat-square&labelColor=121211">
  <img alt="64-bit and 32-bit" src="https://img.shields.io/badge/builds-64--bit%20%C2%B7%2032--bit-E6E4DE?style=flat-square&labelColor=121211">
  <img alt="Works offline" src="https://img.shields.io/badge/works-100%25%20offline-E6E4DE?style=flat-square&labelColor=121211">
  <img alt="GPU accelerated" src="https://img.shields.io/badge/GPU-DirectX%2012%20%C2%B7%20Vulkan-D9A441?style=flat-square&labelColor=121211">
  <img alt="Written in Rust" src="https://img.shields.io/badge/made%20with-Rust-D9A441?style=flat-square&labelColor=121211&logo=rust&logoColor=E6E4DE">
  <a href="LICENSE"><img alt="Proprietary license" src="https://img.shields.io/badge/license-proprietary-5C5A55?style=flat-square&labelColor=121211"></a>
</p>

<p align="center"><b>BestOfBurst culls a shoot for you.</b> Drop in a folder of thousands of photos and it stacks every burst, sets aside the out-of-focus and badly exposed frames, and circles the best photo of each moment. You only look where it's a genuine close call.</p>

---

## Download

Get the latest version from the **[Releases page](https://github.com/IHANsaja/BestOfBurst/releases/latest)**.

| File | Choose this if |
| --- | --- |
| `BestOfBurst-<version>-Setup-64bit.exe` | **Most people.** Installs BestOfBurst with a Start Menu shortcut. For 64-bit Windows. |
| `BestOfBurst-<version>-Setup-32bit.exe` | Your PC runs 32-bit Windows (older machines). Also works on 64-bit. |
| `BestOfBurst-<version>-Portable-64bit.exe` | You'd rather not install anything: one file, double-click to run. |
| `BestOfBurst-<version>-Portable-32bit.exe` | Portable, for 32-bit Windows. |

> **Not sure which?** Open *Settings › System › About* and look at *System type*. "64-bit operating system" means the 64-bit files. Almost every PC from the last decade is 64-bit.
>
> The files aren't code-signed yet, so Windows SmartScreen may ask you to confirm the first time (*More info › Run anyway*).

## Activation

BestOfBurst is licensed software. The first time you open it, it asks for your **license key** —
paste the key you were given and the app unlocks. The check is done entirely on your computer;
nothing is uploaded. Your key is remembered, so you only enter it once.

If your key is tied to a specific computer, the activation screen shows a short **machine code**
for that machine; give it to the publisher when you buy, and you'll get a key bound to it.

Keys are cryptographically signed, so only keys issued by the publisher are accepted. To buy a
license, contact the publisher.

## How it works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/readme/pipeline-dark.svg">
    <img src="docs/readme/pipeline-light.svg" alt="Find photos, check quality, stack bursts, pick the best" width="100%">
  </picture>
</p>

1. **Choose a shoot**: drop a folder on the window. Set how many photos you want to keep (a number like `300`, or a share like `10%`) and the type of shoot.
2. **Start culling**: every photo is checked for focus, exposure, contrast, noise and colour. Photos of the same moment are stacked together.
3. **Look at the close calls**: open the loupe to see the subject at 100 % and decide in a keystroke.
4. **Deliver**: your keepers land in a `picks` folder inside the shoot, numbered best-first, ready for Lightroom, Capture One or your client.
5. **Find originals** *(when a client replies)*: drop the previews they chose and get the matching originals in a `found originals` folder.

Your original files are **never** changed, moved, renamed or deleted, and nothing ever leaves your computer.

## The marks

Every decision is a hand-drawn mark, readable at a glance, like grease pencil on a light table.

<p align="center"><img src="docs/readme/marks.svg" alt="Keeper: circled. Maybe: wave. Set aside: cross. Close call: question mark." width="100%"></p>

## Screens

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/contact-sheet.png" alt="Contact sheet on the light table"><br><sub><b>Contact sheet</b>: your shoot over time, bursts stacked, keepers circled.</sub></td>
    <td width="50%"><img src="docs/screenshots/loupe.jpg" alt="Loupe on a close call"><br><sub><b>Loupe</b>: one moment at a time, with the subject at 100 %.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/compare.jpg" alt="Compare two frames with a slider"><br><sub><b>Compare</b>: slide or flip between the circled frame and the runner-up.</sub></td>
    <td><img src="docs/screenshots/processing.png" alt="Processing with live hardware readings"><br><sub><b>Culling</b>: live progress, plus what your processor and graphics card are doing.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/contact-sheet-night.png" alt="Contact sheet on the night table"><br><sub><b>Night table</b>: one switch for dim rooms.</sub></td>
    <td><img src="docs/screenshots/glims-corner.png" alt="Glim's corner"><br><sub><b>Glim</b>: a small helper who earns treats for every close call you settle.</sub></td>
  </tr>
</table>

<sub>Screens shown with synthetic test photos.</sub>

## Features

- **Burst stacking**: photos of the same moment are grouped, even when you return to the same pose a minute later. By default only the best frame of each moment becomes a keeper.
- **Take a photo out of a burst**: press **T** when a photo deserves to stand on its own. It stops competing with the rest of the burst, so both can be keepers; **T** again puts it back.
- **Sharp where it matters**: within a burst, frames are compared on the subject, so a busy background never beats a sharp face.
- **Honest set-asides**: out of focus or shaken, blown highlights, too dark, flat. Every reason is shown, and you can overrule any decision.
- **Blinks, not poses**: faces are found in every photo and their eyes measured with Google's MediaPipe face landmark model (2.8 MB, built in, runs offline). Eyes shut in one frame while they are open in the rest of the burst, or on one person while everyone else's are open, are a blink: that frame is set aside when the moment has a cleaner one. Eyes held shut through the burst, or shut by most of the people together (a prayer, a kiss, a laugh), are a pose and are left alone.
- **Find originals**: after the selection, drop the photos a client sent back (small previews, with or without your watermark, or full photos under new names) and each is matched to its original in the shoot. The watermark is worked out from what the previews share and left out of the comparison.
- **Watermark remover**: rebuilds the picture under your watermark from the original of the same frame, keeping the preview's own edit, size and crop. Inside the culler (tick *Remove the watermark* when copying found originals) and as its own tool on the start page. Without originals, it learns the watermark from the previews themselves and un-blends it.
- **Lists of names**: save the chosen photos' file names to a `.txt` and a `.csv`, with the file ending you choose (`nef` to find the RAW files in Lightroom, or none).
- **Close calls only**: frames that are nearly equal get a **?**. Press **N** to walk through them, **Z** for 100 %, **Enter** to keep.
- **Fast**: uses your graphics card when it helps (DirectX 12 or Vulkan) and every processor core you allow, and shows you exactly what it's doing.
- **Resumable**: pause at any time; progress is saved and picked up where you left off. Changing how many to keep re-ranks in under a second.
- **RAW, HEIC and more**: JPEG, PNG, TIFF, WebP, JPEG XL, HEIC/HEIF, AVIF and RAW from Canon, Nikon, Sony, Fujifilm, Olympus, Panasonic, Pentax, Leica, DNG and others.
- **Plain-language help** on every option, keyboard shortcuts for everything, light and dark tables, and a short break reminder after 20 minutes of reviewing.

## Speed

Opening each photo file always happens on the processor. The graphics card then takes over the rest of the work: resizing, checking quality, burst matching and the thumbnail. Results match the processor-only path.

Measured on an Intel Core i5-3330 (4 cores) with an NVIDIA GeForce GTX 650 Ti, culling 40 photos of 24 megapixels:

| Speed setting | Photos at once | Photos per second |
| --- | :---: | :---: |
| Processor only | 3 (default) | 4.6 |
| Graphics card | 3 (default) | **5.7** |
| Processor only | 4 | 6.5 |
| Graphics card | 4 | **7.0** |

Home shows how many photos at once your computer allows (for example **3 / 4**) and explains the choice.

## Supported formats

| Format | How it's opened |
| --- | --- |
| JPEG, PNG, TIFF (8/16-bit), WebP, BMP, GIF, TGA, QOI, PNM, JPEG XL | Built in |
| RAW: CR2, CR3, CRW, NEF, NRW, ARW, SR2, DNG, RAF, ORF, RW2, PEF, IIQ, 3FR, X3F and more | The full-size preview inside the RAW file |
| HEIC / HEIF (iPhone) | Windows, with the free *HEIF Image Extensions* and *HEVC Video Extensions* |
| AVIF | Windows, with the free *AV1 Video Extension* |
| RAW without a usable preview | Windows, with the free *Raw Image Extension* |

If an add-on is missing, BestOfBurst tells you which one to get from the Microsoft Store. Afterwards, tick *Try again on photos that couldn't be opened*.

## Keyboard

| Where | Key | Action |
| --- | --- | --- |
| Everywhere | F1 | Help |
| | Ctrl+Z / Ctrl+Y | Undo / redo (50 steps) |
| | Esc | Back |
| Contact sheet | Arrows | Move |
| | P / U / X / 0 | Keeper / maybe / set aside / reset |
| | Space | Open the loupe on this burst |
| | N | Next close call |
| | C | Compare |
| | G | Spread out or stack this burst |
| | T | Take this photo out of its burst, or put it back (also in the loupe) |
| | 1 / 2 / 3 / 4 | Keepers / Maybe / Set aside / All |
| | Ctrl+E | Deliver |
| | Ctrl+O | Find originals |
| Loupe | Left / Right, 1–4 | Another photo of the burst |
| | P | Move the circle |
| | Enter | Keep & next close call |
| | Z | Bigger loupe |
| Compare | 1 / 2 | Keep A / keep B |
| | W / B / Space | Slider / flip / swap |
| | Z | Zoom to 100 % |

## Delivery

**Deliver** (Ctrl+E) writes into `<your shoot>\_bestofburst\`:

| Folder or file | Contents |
| --- | --- |
| `picks\` | Your keepers, numbered best-first: `0001_IMG_4821.CR3`, `0002_...` |
| `maybe\` | *(optional)* good photos that didn't make the cut |
| `rejects\<reason>\` | *(optional)* set-aside photos, one folder per reason |
| `report.csv` | Every photo with its quality and decision; opens in Excel |

Files in these folders are shortcuts (hard links) by default: they open like the real photos but take no extra disk space, and deleting one never deletes your original. **If you plan to edit photos inside `picks`, tick *Make full copies***, because saving over a shortcut changes the original too.

## Find originals

Clients usually choose from small previews and send those back, because they download quickly; sometimes they send the full photo under another name. On the contact sheet press **Ctrl+O**, then drop what they sent: one photo, several, or a whole folder.

| Result | Meaning |
| --- | --- |
| Circle | Found: one original, clearly |
| **?** | Two frames of a burst are nearly the same; pick the right one (*This is it* / *Use the other*) |
| Cross | Not a photo from this shoot |

It copes with resizing, re-saving, brightness and contrast edits, quarter turns and watermarks. A watermark is learned from the matches themselves (the part of the previews that differs from the originals in the same place every time) and ignored on a second pass, so it cannot blur the match. Light crops (up to about a fifth off each edge) are lined up too; a cropped match is shown with a **?** for a look unless its file name agrees with the original's. Heavy crops and collages can't be matched.

**Copy originals** (Ctrl+E) fills `<your shoot>\_bestofburst\found originals\` with the originals under their own names and writes `found.csv` (sent file, original, how alike). Nothing is ever written to the photos you were sent or to your originals.

## Watermark remover

The start page offers two tools: **Choose the best shots** and **Watermark remover**.

The remover takes watermarked previews and the folder with their originals. Each preview is matched to its original (as in *Find originals*), the original is brought into the preview's frame and given the preview's tones, and it replaces the preview only where the two disagree: under the mark. The rest of the preview is left as it is. Results are JPEGs in a `watermark removed` folder beside the previews (or `clean previews` inside `_bestofburst` when run from *Find originals*). A preview with no sure original is left alone.

**Without originals.** Leave the originals folder out and the mark is learned from the watermarked photos themselves. A see-through mark (a word or logo stamped on every preview, scaled with the photo's width and centred) is the only thing that stays put across many different pictures: the median of the photos' edges, read in a space where such a mark is a step of the same height whatever is behind it, is added up into the mark's opacity map, and its exact opacity and colour are measured just inside against just outside its edge. Each photo is then un-blended (`real = (seen - opacity x colour) / (1 - opacity)`), and the thin anti-aliased rim of the mark is filled smoothly from both sides. It needs at least 3 different photos with the same mark (10 or more is better); photos where the learned mark isn't found are left alone. A fully opaque mark hides what is under it, so that needs the originals.

**AI edge clean-up (built in, offline).** JPEG previews smear the mark's edge over 8 x 8 blocks, keep colour at half resolution and leave a ringing halo just outside it, so the smooth fill can leave a faint pale outline, most visible on dark suits and on leaves or fabric. The built-in **LaMa** inpainting model paints over that edge band (widened to at least one JPEG block) and any part of the mark so opaque that un-blending only boosts noise. LaMa works on 512 px tiles: they overlap by 64 px and are laid at the photo's own resolution over just the areas to paint, so the thin outline is never shrunk away; it sees the already un-blended photo, only the painted pixels are put back (faded in over 3 px), and each result is checked: if the outline still shows, the band is widened once more, and if it still shows, the smooth fill is kept and the photo is listed. The model (about 200 MB, Apache-2.0) is part of `bestofburst.exe`: there is nothing to download or install. It runs on the processor with tract and nothing leaves the computer; it is much slower: about 9 minutes for one pass over a 14-megapixel photo on a 4-core laptop (35 tiles), and twice that when the second pass runs. Tiles run in parallel as far as free memory allows. The step is on unless you turn it off (*Clean edges with AI* on the remover screen; `--no-ai` on the command line); if the model cannot be loaded, the smooth fill does the edges.

---

## For developers

<details>
<summary><b>Build from source</b></summary>

Requirements: Windows 10/11, [Rust](https://rustup.rs) stable (MSVC), Visual Studio Build Tools with *Desktop development with C++*, and [Inno Setup 6](https://jrsoftware.org/isinfo.php) for the installers.

The AI model is built into the exe but is too big for git. Fetch it once (about 200 MB, hash-checked, into `assets\models\`):

```bash
powershell -ExecutionPolicy Bypass -File scriptsetch-lama.ps1
```

```bash
cargo build --release
```

Every release file (64-bit and 32-bit installers and portable exes):

```bash
rustup target add i686-pc-windows-msvc
```

```bash
powershell -ExecutionPolicy Bypass -File installer\build.ps1
```

Output lands in `installer\Output\`.

</details>

<details>
<summary><b>Command line</b></summary>

The same exe has a command line for scripting and batch use:

```text
bestofburst run <FOLDER> [--keep <N> | --keep-percent <P>] [--preset <general|portrait|sports|landscape>]
                  [--out <DIR>] [--threads <N>] [--max-per-group <N>]
                  [--maybe] [--rejects] [--copy] [--keep-names] [--retry-failed]
                  [--engine <auto|gpu|cpu>] [--no-eyes]
bestofburst rank <FOLDER> [same ranking and output flags as run]   # re-rank from state.json only
bestofburst status <FOLDER> [--out <DIR>]
bestofburst ui [FOLDER]
bestofburst probe <FILE>                                            # format, metrics, faces and eyes, timing
bestofburst find <FOLDER> <SENT FILES OR FOLDERS>... [--copy] [--list] [--clean] [--names <ENDING>] [--out <DIR>]
bestofburst clean <ORIGINALS FOLDER> <WATERMARKED FILES OR FOLDERS>... [--out <DIR>]   # watermark remover
bestofburst unmark <WATERMARKED FILES OR FOLDERS>... [--out <DIR>] [--no-ai]   # watermark remover, no originals
```

</details>

<details>
<summary><b>Architecture</b></summary>

| Path | Role |
| --- | --- |
| `src/scan.rs` | Folder walk, skip rules, format detection by file signature |
| `src/decode/` | Decoders: zune-jpeg, image, jxl-oxide, embedded RAW preview, Windows Imaging Component |
| `src/analyze.rs` | Eight metrics over an 8 × 8 tile grid, 64-bit dHash, capture time |
| `src/gpu.rs` | wgpu compute shaders: Catmull-Rom resize, tile sums, dHash cells, thumbnail |
| `src/faces.rs` | Faces and eye openness: MediaPipe BlazeFace + 478-point face mesh (`assets/models`), run by tract |
| `src/rank.rs` | Burst grouping with look-back, rejects, blink-or-pose, percentile scoring, subject sharpness, selection |
| `src/clean.rs` | Watermark remover: frame the original like the preview, match tones, rebuild under the mark |
| `src/unmark.rs` | Watermark remover without originals: learn the mark from the photos, un-blend it |
| `src/inpaint.rs` | AI edge clean-up for `unmark`: LaMa on full-resolution tiles, paste-back, outline check |
| `crates/lama-model` | The LaMa model file, built into the exe |
| `scripts/fetch-lama.ps1` | For building: downloads the LaMa model into `assets/models` and checks its SHA-256 |
| `src/find.rs` | Preview-to-original matching: coarse shortlist, exact comparison, learned watermark mask |
| `src/state.rs` | `state.json`: resumable progress, rankings and your choices (atomic saves) |
| `src/output.rs` | Picks / maybe / rejects folders (hard links or copies), `report.csv` |
| `src/engine.rs` | The pipeline shared by the window and the CLI |
| `src/sysmon.rs` | Live CPU and GPU readings (Windows counters, NVML) |
| `src/ui/` | The egui window in the Grease Pencil design system ([DESIGN.md](DESIGN.md)) |

Grouping constants, set-aside thresholds and the eye thresholds live at the top of `src/rank.rs`; matching thresholds at the top of `src/find.rs`. Tune them against a real shoot.

</details>

<details>
<summary><b>Tests</b></summary>

```bash
cargo test
```

24 tests cover the metrics, GPU-vs-CPU agreement, the RAW preview path, every pure-Rust format, ranking, state saving and resume, output safety (originals hashed before and after) and the whole window, driven offscreen with egui_kittest. Set `BOB_UI_SNAPSHOTS=<dir>` to save a render of each screen.

The README artwork in `docs/readme/` is generated by `python docs/readme/make_svgs.py`.

</details>

<details>
<summary><b>Notes against the original build spec</b></summary>

- The package has a library target next to the binary so `tests/` can reach the engine; the build still produces one `bestofburst.exe`.
- The shared run loop lives in `src/engine.rs` instead of `main.rs`, so the window and the CLI call one implementation.
- A second, data-only crate (`crates/lama-model`) holds the built-in AI model, so its 200 MB are compiled once.
- The `image` crate also enables `jpeg`, to encode the 320 px thumbnails.
- Rejected files get percentiles interpolated against the eligible set, so their report scores stay comparable.
- GPU analysis (out of scope in the prototype spec) is optional and falls back to the CPU per photo.

</details>

## Design

The interface follows **Grease Pencil**, BestOfBurst's design system: a light table by day and a darkroom by night, with photos as the only colourful things on screen. See **[DESIGN.md](DESIGN.md)** for the tokens, type, marks, components and screens.

The logo is a burst of twelve frames around an aperture, with one frame lit and circled: the best of the burst. Source files are in `assets/logo/` (SVG, PNG 16–512 px and ICO).

## License

Proprietary software. Copyright © 2026 Ihan Hansaja. All rights reserved. Use is governed by the [End User License Agreement](LICENSE); a license key is required beyond any trial period.

Bundles **Archivo** and **Martian Mono** under the SIL Open Font License 1.1 (`assets/fonts/OFL-*.txt`), instanced from [google/fonts](https://github.com/google/fonts). Built with [egui](https://github.com/emilk/egui), [wgpu](https://github.com/gfx-rs/wgpu), [image](https://github.com/image-rs/image), [zune-jpeg](https://github.com/etemesi254/zune-image), [jxl-oxide](https://github.com/tirr-c/jxl-oxide), [rayon](https://github.com/rayon-rs/rayon) and [tract](https://github.com/sonos/tract) (MIT/Apache-2.0). The face models (MediaPipe, Apache-2.0) and the inpainting model, [LaMa](https://github.com/advimman/lama) as exported by [Carve/LaMa-ONNX](https://huggingface.co/Carve/LaMa-ONNX) (Apache-2.0), are built in (see `assets/models/README.md`).
