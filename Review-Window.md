# Review Window

The review window opens by itself when you stop recording. Open it any time from the tray menu →
**Review recordings…**. It's a small web page served by ScreenRec on your own PC, shown in an Edge
(or Chrome) app window.

## Sidebar

All your recordings, newest first, with their title, time and length.

| Label | Meaning |
|---|---|
| **Making…** / **Waiting** | Being made now / queued behind another one |
| **Confirmed** | You confirmed its WhatsApp message |
| **Doc** | It has a written guide |
| **Not made** | Recorded, but no video or document was made yet |
| **Failed** | Making it failed. Open it to see why and try again. |

**⚙ Settings** at the bottom is where you choose who writes documents (see
[[Claude and Local Model]]).

## Video tab

- The video, with captions you can turn on and off. Below it: length, file size, and how much idle
  time was cut.
- **Re-make the video with different options**: switch off cutting idle parts, zoom on clicks,
  captions, click circles or shortcut keys, and make it again. Your edited message is kept unless
  you tick **Also rewrite the message**. Needs the original recording (`keep_raw`).

### WhatsApp message

- Edit the message on the left; the bubble below shows how WhatsApp will display it
  (`*bold*`, `_italic_`, `~strike~`). **B** / **I** (or Ctrl+B / Ctrl+I) add the marks.
- **↻ Rewrite** writes a fresh message from the narration.
- Changes save by themselves.
- To send:
  1. **Copy video**, then Ctrl+V in the WhatsApp chat (desktop or web).
  2. **Confirm & copy message**, then paste it as the caption and send.

There is also an optional **Send to …** button that hands the video and message to Claude Code to
post in a WhatsApp chat. It's off by default; see [[WhatsApp Sending]].

## Document tab

Shown when the recording has a written guide. See [[Document Mode]].

- **Preview** shows the guide with its screenshots; **Edit** shows the Markdown. Edits save by
  themselves.
- **Copy Markdown** copies the text. The pictures stay in the guide's `images` folder.
- **Open file** opens `guide.md` in your default Markdown app; **Show folder** opens its folder.
- **↻ Re-make** writes the guide again from the recording (replaces your edits).

## Making what's missing

- **+ Make document** / **+ Make video** next to the tabs make the other kind for an existing
  recording.
- A recording with nothing made yet shows **Make video**, **Make document** and **Both**.

## Other buttons

- **Show in folder** opens the recording's folder in Explorer.
- **Delete** moves the whole recording to the Recycle Bin.

You can close the review window at any time. Videos keep being made in the background, and a
notification says when each one is ready.
