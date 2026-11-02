# Video Mode

The default: tray menu → **After recording, make** → **Video**. The result is
`howto_<date_time>.mp4` in the recording's folder, plus captions (`.srt`) and the WhatsApp message
(`whatsapp.txt`).

## What happens to the recording

| Step | What it does | Setting |
|---|---|---|
| **Transcribe** | Speech is turned into text with word timings, on your PC ([faster-whisper](https://github.com/SYSTRAN/faster-whisper), `small` model). | `whisper_model`, `language` |
| **Cut idle time** | Stretches with no movement on screen, no clicks, no keys and no speech that last longer than 1.5 s are cut, keeping 0.5 s either side. | `trim_idle`, `min_idle_gap`, `idle_pad` |
| **Zoom** | Zooms in to 1.5× just before a burst of clicks, follows the clicks, then eases back out. | `zoom_enabled`, `zoom` |
| **Click circles** | A ring pulses where you clicked: orange-yellow for left clicks, blue for right clicks. | `click_highlights` |
| **Shortcut keys** | Shortcuts like **Ctrl + C**, **Enter** or **Esc** appear at the top for a moment. Ordinary typing is never shown. | `key_overlay` |
| **Captions** | Your words, a few at a time, at the bottom of the video. | `captions` |
| **Compress** | 720p at 15 frames a second. If the file is bigger than 15 MB it's re-encoded to fit (down to 540p for long videos). | `out_height`, `out_fps`, `target_mb` |

All settings are in [[Settings Reference]]. You can also switch most of them off for one
recording with **Re-make the video** in the [[Review Window]].

## The WhatsApp message

`whatsapp.txt` holds:

- a bold title, a one-line summary and numbered steps, written from your narration by the local
  model (Ollama), or built from the transcript when Ollama isn't available; and
- **Links**: every web page shown in the video, with the time it appears. Links always come from the
  browser's address bar, never from the model, so they're real.

Check and edit it in the [[Review Window]] before you send it.

## Audio

The microphone is cleaned up a little (low hum and hiss filtered, volume evened out) and stays in
sync after pauses and cuts.

## Both at once

**After recording, make** → **Video and document** makes the video first and then the guide,
reusing the same transcript. See [[Document Mode]].
