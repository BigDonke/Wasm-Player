# Wasm-Player

Wasm-Player is a video player that runs in your browser and plays files the browser can't open on its own, like an MKV with TrueHD or DTS audio.

**Try it at https://bigdonke.github.io/Wasm-Player/**, or open one of the samples:

- [HEVC HDR10 with TrueHD, DTS, E-AC-3, AAC, SRT and ASS](https://bigdonke.github.io/Wasm-Player/#url=samples/hevc-hdr10-truehd-dts-eac3-subs.mkv)
- [HEVC with DTS, AAC, SRT and PGS](https://bigdonke.github.io/Wasm-Player/#url=samples/hevc-dts-pgs-3min.mkv)

Each audio track in the samples is a tone at its own pitch, so you can hear which one is playing.

Your files aren't uploaded anywhere. Local files are read in the browser, and links are fetched straight from their server.

## How to use

Paste a link to a video and press Play, or open a file from your computer. You can also drop a file or a link onto the page. Brave and Safari block autoplay with sound, so there you have to press the big play button first.

The link can also go in the address, like `https://bigdonke.github.io/Wasm-Player/#url=https://example.com/movie.mkv`.

| Key | Action |
|---|---|
| Space, K | Play or pause |
| Left, Right | Back or forward 5 seconds |
| J, L | Back or forward 10 seconds |
| Up, Down | Volume |
| M | Mute |
| F | Fullscreen |
| A | Next audio track |
| C | Next subtitle track |

### If a link doesn't play

The server has to send CORS headers (`Access-Control-Allow-Origin`), otherwise the browser won't let the player read the file. It should also support HTTP Range requests, which let the player download only the parts it needs. Most file hosts and CDNs do both.

Without Range, the player has to download the whole file into memory before it starts. It refuses files over 256 MB in that case, because a phone or a low-memory device could run out of memory. You can still download the file and open it from your computer.

## What it plays

| | Formats | Notes |
|---|---|---|
| Containers | MKV, WebM, MP4/MOV, MPEG-TS/M2TS, AVI, FLV, Ogg and raw audio files | |
| Video | H.264, HEVC (8 and 10 bit, HDR10, HLG), AV1, VP9 | Your browser has to support the codec. MPEG-2 and VC-1 don't play. |
| Audio played as it is | AAC, MP3, Opus, FLAC, AC-3, E-AC-3 | Only where the browser supports the codec. Safari and Edge on Windows play E-AC-3. |
| Audio converted to AAC | TrueHD, DTS (core, HD MA, HRA, DTS:X), PCM, ALAC, Vorbis, MP2 and anything above that the browser can't play | Up to 5.1 channels. 7.1 is mixed down to 5.1. |
| Subtitles | SRT, ASS/SSA, WebVTT, MP4 text, PGS, VobSub, DVB | ASS subtitles show as plain text, without their styling. |

### HEVC in Firefox

Firefox can't seek in some HEVC files. It only starts HEVC video on a type of keyframe called IDR, and many x265 encodes have just one, at the very beginning. Those files play fine from the start, but after a seek you only get the audio and a message about it. Blu-ray remuxes have an IDR frame every few seconds and seek normally. Chromium browsers don't have this problem.

### Dolby Vision

Profiles 5 and 8 play natively if the browser supports Dolby Vision, which Safari does on Apple devices and Edge does on some Windows machines. Everywhere else, profile 8 plays as HDR10 or HLG. Profile 5 has nothing to fall back to, so its colors are wrong there. Profile 7 always plays as HDR10.

### Atmos and DTS:X

No open decoder renders the sound objects, so you get the channel bed mixed down to 5.1. The exception is E-AC-3 Atmos in a browser that plays E-AC-3, because the browser then gets the track unchanged.

## How it works

FFmpeg, compiled to WebAssembly, reads the file in a Web Worker and repackages it as fragmented MP4. The browser plays that through Media Source Extensions and decodes the video with its own hardware decoder. FFmpeg never has to do that part, which is why 4K HDR plays at full speed.

The wasm module is 2.0 MB, or 1.0 MB gzipped. It only has the parts of FFmpeg the player needs.

- **Reading:** The worker requests the file in pieces of up to 8 MB. For links it also downloads ahead and keeps the next 60 seconds in memory, at least 32 MB and at most 256 MB. That gets you through network drops longer than the browser's own buffer can cover.
- **Audio:** If the browser can play the codec, the audio goes through unchanged. Otherwise FFmpeg converts it to AAC. The limit is 5.1 because Chrome rejects 7.1 AAC in Media Source Extensions.
- **Buffering:** Browsers throw data away once a buffer gets too big, at about 150 MB of video in Chromium and 100 MB in Firefox. The player measures the bitrate and stays under 80 MB in Chromium and 60 MB in Firefox. That's up to 45 seconds ahead for normal files and 6 to 15 seconds for a 4K Blu-ray remux.
- **Seeking:** A seek inside the buffer is instant. Outside it, the player starts again from the nearest keyframe before the target. For HEVC in Firefox it looks for an IDR frame in the 30 seconds before the target, and if there isn't one, the video comes back at the next IDR frame.
- **Switching tracks:** Text subtitles switch instantly. A new audio track or image subtitles (PGS, VobSub, DVB) make the player start again from the current position.

## Tested

Chromium and Firefox play both samples. They also played 4K HDR files of up to 85 GB over HTTPS without dropped frames or stalls, including after seeking. Those files covered:

- HEVC 10-bit in MKV, H.264 in MP4 and TS, and VP9 with Opus in WebM
- TrueHD, DTS, E-AC-3, AC-3 and AAC audio
- SRT, ASS and PGS subtitles

Chromium also played a 4K UHD Blu-ray remux with Dolby Vision profile 7, TrueHD Atmos and PGS subtitles over HTTPS.

Safari is untested. Native Dolby Vision and profiles 5 and 8 were only checked on the muxer output, with an injected Dolby Vision configuration.

## Running it locally

Serve the folder with any static server, for example:

```
python -m http.server
```

Opening `index.html` directly doesn't work, because browsers don't start a worker from `file://`.

## Building the wasm module

You only need this if you change `build/src/ffcore.c` or `build/build.sh`. On macOS or Linux, run:

```
build/build.sh
```

It writes `ff.js` and `ff.wasm` to the repository root. The first run downloads Emscripten (1.9 GB) and the FFmpeg source (113 MB) into `build/`, then compiles FFmpeg in about two minutes. After that only `ffcore.c` is recompiled, until you change a version or the FFmpeg configuration in `build.sh`.

The `ff.js` and `ff.wasm` in this repository are built by GitHub Actions. Every push to main rebuilds them, commits them if they changed and deploys the page. On a pull request you can download them as a build artifact.

The Emscripten and FFmpeg versions are pinned at the top of `build.sh`. Renovate opens a pull request once a new version has been out for 7 days.

`build/tools/make_samples.sh` generates the files in `samples/`. It needs `ffmpeg` with libx265, and Python for the PGS track.

## Files

| File | What's in it |
|---|---|
| `index.html` | The page, controls, buffering and subtitles |
| `worker.js` | Reading and downloading the file, and the calls into the wasm module |
| `build/src/ffcore.c` | The C wrapper around FFmpeg |
| `ff.js`, `ff.wasm` | The compiled wrapper and FFmpeg |

## License

The player code (`index.html`, `worker.js`, `build/`) is MIT, see [LICENSE](LICENSE).

`ff.wasm` and `ff.js` contain FFmpeg, which is licensed under the LGPL 2.1 or later, see [licenses/FFmpeg-LGPL-2.1.txt](licenses/FFmpeg-LGPL-2.1.txt). The build has no GPL or nonfree parts. The exact FFmpeg version and configuration are in `build/build.sh`, and the source is at https://ffmpeg.org/releases/. To use a modified FFmpeg, point `build.sh` at it and rebuild. `ff.js` also contains the Emscripten runtime (MIT) and zlib (zlib license).
