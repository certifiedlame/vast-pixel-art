# Pixel Art Converter

Turn images and videos into pixel art, right in your browser.

**▶ Live tool: https://certifiedlame.github.io/vast-pixel-art/**

Nothing is uploaded — all processing happens locally in your browser.

## Why this one

Most converters shrink the image first and then look for edges on the tiny version, so lines flicker on and off whenever you nudge a setting. This tool detects lines **once, on the full-resolution original**, and only then maps them onto the pixel grid. Changing the width, palette or colours never moves the lines.

## Features

- **Stable lines** — separate controls for **outlines** (main shapes) and **inner lines** (details), each with smoothing, threshold, minimum line length and colour. Outlines can be 1 or 2 px thick.
- **Sharp pixels** — each pixel takes the most common colour in its area instead of an average, so there are no blurry in-between tones.
- **Palettes** — automatic palette from the image (2–128 colours), or a custom palette: pick from 12 built-in palettes, edit swatches, paste hex codes, or copy the automatic palette and tweak it.
- **Presets** — 17 built-in looks (Ink comic, Thick outlines, Retro handheld, Sepia photo, …) plus your own saved presets.
- **Video** — load mp4 / webm / mov, preview with playback and scrubbing. An anti-flicker setting keeps pixels and lines steady between frames, and the automatic palette is built from the whole clip.
- **Export** — PNG at 1×, 2×, 4× or 8×; for video, an exact PNG frame sequence (zip) or a real-time WebM recording.

## Usage

1. Open the [live tool](https://certifiedlame.github.io/vast-pixel-art/).
2. Drop in an image or video (or use the file picker / paste with Ctrl+V).
3. Pick a preset or adjust the sliders.
4. Export.

Settings and saved presets are stored in your browser, per site.

## Running locally

It's a single `index.html` with no build step — just open it in a browser. (The PNG-zip export loads JSZip from cdnjs, so that one needs an internet connection.)
