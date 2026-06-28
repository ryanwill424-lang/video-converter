# Video Converter — Project Memory

A client-side video converter built on **FFmpeg.wasm**. Drop videos, pick an output
format, download. Nothing is uploaded — transcoding runs in the browser.

## How to run

**Must be SERVED over http** (module workers + wasm don't run from `file://`):

```bash
python -m http.server 8080   # then open http://localhost:8080
# or: npx serve .
```

The **first conversion lazy-loads the ~30 MB FFmpeg core from a CDN (unpkg)** — needs
an internet connection once per session.

## Layout

| File | Role |
|---|---|
| `index.html` | Dropzone, format buttons, CRF slider; loads FFmpeg.wasm UMD scripts |
| `styles.css` | Dark theme + progress bars |
| `app.js` | FFmpeg load, conversion queue, progress, dependency-free ZIP writer |

## How it works

- Loads `@ffmpeg/ffmpeg` + `@ffmpeg/util` (UMD globals `FFmpegWASM` / `FFmpegUtil`)
  and the **single-threaded** `@ffmpeg/core` (avoids COOP/COEP header requirements).
- Per file: `writeFile` → `exec(['-i', in, ...codecArgs, out])` → `readFile` → Blob.
- **Output:** MP4, WEBM, MOV, MKV, GIF, AVI (`FORMATS` map → container + codec args).
- CRF slider shows for the H.264/VP9 formats. Progress comes from `ffmpeg.on('progress')`.

## Gotchas (add a line whenever I get something wrong)

- **Serve over http; `file://` will not work** (module workers + wasm).
- **First run downloads ~30 MB from the CDN** — needs network. Self-host the core
  (see `CORE_BASE` in `app.js`) for full offline use.
- **FFmpeg.wasm is a single instance** → conversions must be QUEUED one at a time, not
  run in parallel. The code does this with a `queue` + `pump()`.
- **Use the single-threaded core**, not `core-mt`, to avoid SharedArrayBuffer/COOP-COEP.
- **Surface ffmpeg's per-file error** (a missing codec, bad input) rather than failing
  the whole batch silently.
- Same hand-rolled ZIP writer as `image-convertor` — re-validate if changed.

## Testing approach

- `node --check app.js` for syntax. The actual transcode can't run headless here.
- **Validate the ZIP writer cross-tool** (extract `crc32`/`buildZip`, build in Node,
  verify with Python `zipfile`) using **binary** payloads — video bytes are binary.
- Confirm HTML element IDs match the `getElementById` references in `app.js`.
