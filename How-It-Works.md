# How It Works

## The pieces

```
 tray.py ──────────── hotkey, tray menu, starts/stops everything
   │
   ├─ recorder.py ─── ffmpeg screen + mic capture, one segment per pause
   │                  logs clicks (+ clicked element name), shortcuts, windows/pages
   ├─ overlay.py ──── control bar + area frame (Tk), hidden from capture
   │
   └─ review.py ───── local web server (127.0.0.1) + review.html
        └─ Jobs ───── makes videos/documents one at a time in the background
              ├─ process.py ── video: transcribe, cut, zoom, overlays, compress
              │     └─ describe.py ── WhatsApp message (Ollama or transcript)
              └─ document.py ── guide: steps, screenshots, instructions
                    └─ claude_link.py ── finds Claude Code
```

## Recording

- **Capture**: ffmpeg's `gdigrab` records the screen region at 30 fps, encoded with Intel Quick
  Sync (or `libx264`), with the microphone through DirectShow.
- **Pause**: ends the current ffmpeg segment; **resume** starts a new one. On stop the segments are
  joined into `raw.mkv`, and every logged event is on that joined timeline.
- **Input log**: mouse and keyboard hooks (pynput) record clicks and shortcuts. A separate thread
  asks Windows UI Automation what was under each click. Another thread samples the foreground
  window and, in browsers, reads the address bar.
- **Overlays**: Tk windows marked with `WDA_EXCLUDEFROMCAPTURE`, so screen capture skips them, and
  with styles that stop them taking focus (the frame is also click-through).

## Making a video

1. Extract and align the audio; transcribe it with faster-whisper (word timings).
2. Measure on-screen motion at 5 fps; combine it with speech, clicks and keys to find active spans;
   cut the rest.
3. Decode frame by frame: zoom and pan towards clicks, draw click rings, the shortcut label and the
   caption; encode.
4. Compress with x264 to fit `target_mb` (two passes if needed).
5. Write the captions (`.srt`) and the WhatsApp message.

## Making a document

1. Reuse the video's transcript, or transcribe.
2. Turn clicks, shortcuts and new pages into steps; attach whole sentences of narration to each.
3. Grab a frame just before each step, scale it, and circle the click.
4. Ask the writer (Claude Code, which may only read the screenshots, or Ollama) for a title, intro,
   one instruction per step and tips, as JSON.
5. Write `guide.md`.

## A recording's folder

| File | What it is |
|---|---|
| `raw.mkv` | The original recording (kept if `keep_raw`) |
| `events.json` | Clicks, shortcuts, windows and pages, with times |
| `howto_<date_time>.mp4` | The finished video |
| `howto_<date_time>.srt` | Its captions |
| `whatsapp.txt` | The WhatsApp message |
| `analysis.json` | Transcript and the kept time spans (for rewriting the message) |
| `result.json` | Video length and size |
| `review.json` | Whether you confirmed the message |
| `guide\` | The written guide (see [[Document Mode]]) |
| `error.txt` | Details when making it failed |

## The review window

`review.py` serves `review.html` and a small JSON API on `127.0.0.1`, normally port 8765. Every
request must carry a random key created at start-up and the exact host name, so other web pages
can't use it. It opens as an Edge or Chrome app window.
