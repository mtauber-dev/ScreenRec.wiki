# Settings Reference

Settings live in `config.json`:

- **The exe:** `%APPDATA%\ScreenRec\config.json`
- **From source:** `config.json` in the project folder

Open it from the tray menu → **Edit settings**. It's created with the defaults on first run.
Changes apply to the next recording; the microphone, the **After recording, make** choice and the
document writer can also be changed from the tray menu and the review window.

## Recording

| Setting | Default | What it does |
|---|---|---|
| `output_dir` | `Videos\ScreenRec` | Where recordings are saved, one folder each |
| `mic` | first microphone found | Microphone name as Windows lists it, or `null` for no sound |
| `hotkey` | `"<ctrl>+<alt>+r"` | Start/stop hotkey ([pynput format](https://pynput.readthedocs.io/en/latest/keyboard.html#global-hotkeys), e.g. `"<ctrl>+<shift>+<f9>"`). Restart ScreenRec after changing it. |
| `capture_fps` | `30` | Frames per second while recording |
| `capture_encoder` | `"h264_qsv"` | Encoder while recording. Intel Quick Sync is light on the CPU; ScreenRec falls back to `libx264` when it isn't available. |
| `keep_raw` | `true` | Keep the original recording (`raw.mkv`). Needed to re-make a video or make a document later. |
| `output` | `"video"` | What to make after recording: `"video"`, `"document"` or `"both"` |

## Video

| Setting | Default | What it does |
|---|---|---|
| `out_fps` | `15` | Frames per second of the final video |
| `out_height` | `720` | Height of the final video in pixels |
| `target_mb` | `15` | Largest file size; bigger videos are re-encoded to fit |
| `trim_idle` | `true` | Cut stretches where nothing happens |
| `min_idle_gap` | `1.5` | Only cut idle stretches longer than this (seconds) |
| `idle_pad` | `0.5` | Seconds kept either side of activity |
| `zoom_enabled` | `true` | Zoom in on clicks |
| `zoom` | `1.5` | How far to zoom in |
| `click_highlights` | `true` | Show a circle where you click |
| `key_overlay` | `true` | Show shortcut keys (never ordinary typing) |
| `captions` | `true` | Burn captions into the video and write an `.srt` file |

## Speech

| Setting | Default | What it does |
|---|---|---|
| `whisper_model` | `"small"` | Speech model: `"tiny"`, `"base"`, `"small"`, `"medium"`, `"large-v3"`. Bigger is more accurate and slower. |
| `language` | `"en"` | Language you speak, e.g. `"he"` for Hebrew; `null` to detect it |

## Writing

| Setting | Default | What it does |
|---|---|---|
| `guide_writer` | `"claude"` | Who writes guides: `"claude"` (Claude Code) or `"ollama"`. See [[Claude and Local Model]]. |
| `guide_quotes` | `true` | In guides, show what you said under each step |
| `ollama_url` | `"http://localhost:11434"` | Where Ollama runs |
| `ollama_model` | `"qwen2.5:3b"` | Local model for messages and guides |

## WhatsApp sending (optional)

| Setting | Default | What it does |
|---|---|---|
| `whatsapp_chat_id` | `null` | Chat to send to; `null` hides the **Send to …** button |
| `whatsapp_chat_name` | `""` | That chat's title |

See [[WhatsApp Sending]].
