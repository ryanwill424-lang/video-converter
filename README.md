# Video Converter

A client-side web app that converts videos between formats using **FFmpeg.wasm**
(FFmpeg compiled to WebAssembly). Everything runs in your browser — **no uploads,
no server, no accounts.**

![Video Converter](assets/screenshot.png)

## What it does

- Drag & drop (or browse) one or many video files.
- **Input:** any video FFmpeg can read — MP4, MOV, WEBM, MKV, AVI, and more.
- **Output:** pick **MP4 | WEBM | MOV | MKV | GIF | AVI** with a button.
- A **quality (CRF) slider** for the H.264/VP9 formats (MP4, MOV, MKV, WEBM) —
  lower = better quality / bigger file.
- Per-file **progress bar**, original → converted size, and a Download button.
- **Download all** bundles every result into a `.zip` (built in-browser, no libs).
- Rejects non-video files and files over 500 MB with a clear message.

> Output codecs: MP4/MOV/MKV = H.264 + AAC, WEBM = VP9 + Opus, AVI = MPEG-4 + MP3,
> GIF = palette-based (no audio).

## ⚠️ Important differences from a normal static page

Video transcoding is heavy, so this isn't quite "double-click and go":

- **First conversion downloads the FFmpeg core (~30 MB)**, once per session. You
  need an internet connection for that initial load (it's fetched from a CDN).
- **It must be served over http(s)** — module workers + wasm don't run from a
  `file://` path. Use a tiny local server (below).
- **It's slower than native** and bounded by browser memory. Large/long videos
  can be slow or run out of memory. Files convert **one at a time** (queued).

This build uses the **single-threaded** FFmpeg core, so it works on a plain
static host with **no special COOP/COEP headers**.

## How to run locally

From this folder, start any static server, then open the printed URL:

```bash
# Python (already on most machines)
python -m http.server 8080
# → open http://localhost:8080

# or Node
npx serve .
```

## How to deploy

Host the three files (`index.html`, `styles.css`, `app.js`) on any static host —
GitHub Pages, Netlify, Vercel, Cloudflare Pages. No build step. (Optional: host
the FFmpeg core files yourself instead of the CDN for full offline use — see
`CORE_BASE` in `app.js`.)

## Files

| File | Purpose |
|------|---------|
| `index.html` | Layout + loads FFmpeg.wasm (UMD) |
| `styles.css` | Dark theme, progress bars |
| `app.js` | FFmpeg loading, conversion queue, progress, dependency-free ZIP writer |

## How it works (quick)

1. On the first conversion, `@ffmpeg/ffmpeg` loads the single-threaded
   `@ffmpeg/core` wasm via blob URLs.
2. Each file is written into FFmpeg's virtual FS, transcoded with `ffmpeg.exec`
   using format-appropriate codec args, then read back out as bytes.
3. Conversions run sequentially (FFmpeg.wasm is a single instance); progress is
   reported per file.
4. Single files download directly; multiple outputs are packed into a ZIP with a
   small built-in "store" encoder (CRC-32) — video files are already compressed.
