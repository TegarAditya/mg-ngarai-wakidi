# Lembah Ngarai — Motion Graphics Edukasi Seni Rupa

Interactive, single-file **16:9 (1920×1080 responsive)** web motion graphics explaining the fine art elements (*unsur seni rupa*) in the landscape painting **Lembah Ngarai**, synchronized to a **01:48 (108-second)** voiceover narration track.

This repository provides **two distinct visual editions** built with zero build tooling (pure HTML, internal CSS, and vanilla JavaScript):

1. **Dark Gallery / Glassmorphism Edition** (`index.html`) — museum-inspired dark stage with glassmorphic HUD callouts.
2. **Scrapbook / Art Journal Edition** (`scrapbook.html`) — tactile kraft-paper collage journal with washi tape, torn paper labels, sticky notes, tracing paper, crayon/marker line animations, paint swatches, texture cut-outs, and mini Polaroid comparisons.

---

## Project Structure

| File | Description |
| :--- | :--- |
| [`index.html`](index.html) | Dark Gallery / Glassmorphism edition (`74,027` bytes, starts ready at `00:00`, includes fullscreen toggle). |
| [`scrapbook.html`](scrapbook.html) | Scrapbook / Art Journal edition (`79,826` bytes, auto-plays on load with browser autoplay-unlock pill). |
| [`Lembah Ngarai Landscape.avif`](Lembah%20Ngarai%20Landscape.avif) | Source landscape painting artwork (3:2 aspect ratio) loaded by both HTML editions. |
| [`VO test.webm`](VO%20test.webm) | Indonesian voiceover narration audio (`01:48` timeline) synchronized with animations and subtitles. |
| [`README.md`](README.md) | Project documentation. |

---

## Visual Editions Comparison

| Aspect | Dark Gallery (`index.html`) | Scrapbook Journal (`scrapbook.html`) |
| :--- | :--- | :--- |
| **Aesthetic** | Dark gallery vignette (`#0a0e12`–`#14191f`), subtle canvas weave, glassmorphic cards & overlays | Warm kraft paper desk (`#f4efe6`) with CSS speckle/SVG noise grain, journal spine stitches, postcard frame & washi tape |
| **Typography** | `Plus Jakarta Sans` | `Caveat`, `Patrick Hand`, `Lora`, and `Plus Jakarta Sans` (via Google Fonts) |
| **Annotation Style** | Sleek vector pins, glowing contours, floating glass pills, zoom loupes | Pushpins, hand-drawn SVG marker arrows (`#crayon-rough` / `#marker-rough`), torn paper notes, paperclipped pastel sticky notes, tracing paper (*kertas kalkir*), Pantone-style swatches, circular cut-out loupes, mini Polaroids |
| **Initial Playback State** | Ready at `00:00` (press **Play** or `Space` to start) | Auto-starts at `00:00` (shows **Klik untuk Aktifkan Audio VO** pill if browser blocks unmuted autoplay) |
| **Layout & Controls** | Overlay HUD controls inside the 16:9 stage + **Fullscreen (`F`)** | Minimalist bottom playback dock outside the 16:9 stage (zero obstruction when capturing) |

---

## Timeline & Educational Choreography (`00:00 – 01:48`)

Both editions follow the same 108-second deterministic narration timeline:

| Time | Segment | Visual Highlights & Concepts Covered |
| :--- | :--- | :--- |
| **00:00 – 00:09** | **Pembukaan & Pengenalan Karya** | Artwork enters and settles on stage with title attribution (*Lembah Ngarai*). |
| **00:10 – 00:19** | **Identifikasi Objek** | Light zoom-out revealing sequential markers for **Perbukitan & Gunung**, **Sungai Berkelok**, **Persawahan**, and **Rumah-rumah Kecil**. |
| **00:20 – 00:41** | **Bab 1: Garis & Bentuk** | Tracing overlay & progressive orange contour strokes (`#e76f51`) tracing mountain ridges, cliff edges, and winding river curves. |
| **00:42 – 01:04** | **Bab 2: Warna & Gelap Terang** | Color swatches linked to objects (**Langit** `#5B9BD5`, **Pepohonan** `#386641`, **Batuan Tebing** `#C9A679`, **Tanah** `#A7C957`), followed by a cliff zoom-in highlighting **Area Terang (Cahaya)** and **Area Gelap (Bayangan)**. |
| **01:05 – 01:23** | **Bab 3: Tekstur** | Dual magnified circular cutouts contrasting **Tekstur Kasar** (thick rock & foliage brushwork) vs. **Tekstur Halus** (smooth sky & meadow strokes). |
| **01:24 – 01:48** | **Bab 4: Ruang & Perspektif + Penutup** | Converging perspective guidelines toward the vanishing point (*Titik Hilang*) comparing **Zona Depan (Foreground)** vs. **Zona Jauh (Background)**; annotations fade at `01:41 – 01:48` to leave the clean artwork. |

---

## How to Run & Screen-Record

### Option 1: Open Directly in a Browser
Open [`index.html`](index.html) or [`scrapbook.html`](scrapbook.html) directly in a modern Chromium-based browser (Chrome, Edge) or Firefox with **AVIF** image and **WebM** audio support. Keep all files (`*.html`, `Lembah Ngarai Landscape.avif`, `VO test.webm`) in the same folder.

### Option 2: Serve via Local HTTP Server (Recommended)
Running over `localhost` avoids browser `file://` media/autoplay quirks:

```powershell
# Using Python
python -m http.server 8080

# Or using Node.js
npx serve .
```

Then open `http://localhost:8080/scrapbook.html` or `http://localhost:8080/index.html`.

### Screen-Recording Tips (`1920×1080`)
- Maximize your browser window (or press `F11` / `F` in `index.html`) and enable **Clean / Hide Controls** (`H`) to record a clean 16:9 frame without playback bars.
- In `scrapbook.html`, if your browser blocks unmuted autoplay on initial load, click **Klik untuk Aktifkan Audio VO** (or click anywhere on the canvas), then press **`R`** to restart cleanly from `00:00` with synchronized audio.
- Toggle subtitles off via the **Subtitle** button (`C` in `index.html`, `S` in `scrapbook.html`) if you plan to render external captions during video editing.

---

## Playback Controls & Keyboard Shortcuts

| Action | `index.html` | `scrapbook.html` |
| :--- | :---: | :---: |
| **Play / Pause / Replay** | `Space` | `Space` |
| **Restart (`00:00`)** | `R` | `R` |
| **Seek ±2 seconds** | `←` / `→` | `←` / `→` |
| **Toggle Audio (Mute / Unmute)** | `M` | `M` |
| **Toggle Subtitles (ON / OFF)** | `C` | `S` |
| **Hide / Show Controls (Record Mode)** | `H` | `H` |
| **Toggle Fullscreen** | `F` | — |

---

## Technical Architecture

- **Deterministic Timeline Engine:** Both files use a `requestAnimationFrame` loop driving a pure `renderAt*(t)` state function over `DURATION = 108` seconds. All transforms, opacity transitions, camera pans/zooms, and SVG stroke progress (`getTotalLength()` / `stroke-dashoffset`) are computed directly from `t`, making forward/backward scrubbing instant and drift-free.
- **Audio-Master Clock Sync:** During active playback of `VO test.webm`, `currentTime` locks to `voAudio.currentTime` for tight lip/narration alignment, seamlessly falling back to frame `dt` timing when muted, autoplay-blocked, or past the end of the audio track (`01:41 – 01:48`).
- **Responsive 16:9 Scaling:** The stage uses `aspect-ratio: 16 / 9` with CSS container query units (`cqw` / `cqh`) and fixed `viewBox` SVG coordinate layers so pins, arrows, tracing contours, and callouts stay locked to exact image percentages at any viewport resolution.
