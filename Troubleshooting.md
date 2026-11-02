# Troubleshooting

## Starting

**"ScreenRec is already running"**
Another copy is running; look for its icon by the clock (click **^**). Quit it from its menu first.

**Windows says the app is from an unknown publisher**
The exe isn't code-signed. Click **More info → Run anyway**.

**The hotkey does nothing**
Another program may use Ctrl+Alt+R. Change `hotkey` in [[Settings Reference]] and restart
ScreenRec.

## Recording

**"Microphone failed to open – recording without sound"**
The microphone in the tray menu isn't connected or is busy. Plug it in or pick another one under
**Microphone**, then record again.

**"Could not start recording"**
ffmpeg couldn't start. From source, check `ffmpeg` is on `PATH`. If Intel Quick Sync is the problem,
ScreenRec retries with `libx264` automatically; you can set `capture_encoder` to `"libx264"`.

**The control bar or frame shows up in the video**
Hiding them needs Windows 10 version 2004 or later. Move the bar outside the recorded area, or
update Windows.

**The recording is in the wrong place on a high-resolution screen**
ScreenRec works in physical pixels. If a monitor uses a scale other than 100%, record the area
again after changing the scale, and restart ScreenRec after display changes.

## Making the video or document

**"That didn't work" / Failed in the review window**
Open the recording; the error is shown with a **Try again** button. The full details are in
`error.txt` in the recording's folder.

**The first video takes a long time**
The speech model is being downloaded (about 460 MB for `small`). Later videos are faster.

**No captions or written steps**
Nothing was heard: check the microphone and its volume, and that `language` matches what you speak.

**The WhatsApp message is very plain**
The local model isn't available, so the message was built from the transcript. Install Ollama (see
[[Claude and Local Model]]), or just edit the message.

**The guide says "Click as shown" or uses my words as steps**
Neither Claude Code nor Ollama was available. See [[Claude and Local Model]], then use
**↻ Re-make** in the Document tab.

**The video is blurry**
Long videos are shrunk to fit `target_mb`. Raise `target_mb`, or keep recordings short.

## Review window

**It doesn't open**
It needs Microsoft Edge or Google Chrome; otherwise it opens in your default browser. Open it from
the tray menu → **Review recordings…**.

**Copy video doesn't paste into WhatsApp**
Paste into WhatsApp Desktop or WhatsApp Web with Ctrl+V while the chat is open. Some versions only
accept files by drag and drop: use **Show in folder** and drag the `.mp4` in.

**Delete fails**
The video is open somewhere else (a player, Explorer preview). Close it and try again.
