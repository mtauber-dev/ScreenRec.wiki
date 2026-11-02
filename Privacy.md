# Privacy

## What is recorded

| Recorded | Not recorded |
|---|---|
| The screen (or the area you chose) | The control bar and area frame |
| Your microphone | Other apps' sound |
| Where and when you click, and the name of what you clicked (e.g. "Manage") | Anything while paused |
| Shortcut keys: combinations with Ctrl, Alt or Win, and Enter, Esc, Tab, Delete, F2, F5, F11, F12 | **Ordinary typing**, including passwords |
| Window titles, and the address of web pages shown (from the browser's address bar) | ScreenRec's own windows |

All of it is saved only in the recording's folder on your PC.

Remember that **the screen itself is recorded**: anything visible, such as emails, names or a
password shown in plain text, ends up in the video and screenshots. Check before sharing.

## What leaves your PC

| When | What | Where to |
|---|---|---|
| First use of a speech model | The model file is downloaded | Hugging Face |
| Writing a guide with **Claude** | The transcript, step list and screenshots | Anthropic, through Claude Code |
| Optional **Send to …** | The video and message, after you approve | WhatsApp, through Claude Code |

Nothing else is sent anywhere. Transcription, video making and the local model (Ollama) all run on
your PC. To keep guides fully local, choose **Local model** in **⚙ Settings** (see
[[Claude and Local Model]]).

## The review window

The review window is a web page served by ScreenRec on `127.0.0.1` (your own PC only). Each run
uses a new random key, so other web pages and other people on the network can't open it.

## Deleting

**Delete** in the review window moves a recording's whole folder to the Recycle Bin. Set
`keep_raw` to `false` to delete the original recording automatically once the video is made
(you then can't re-make it or make a document from it).
