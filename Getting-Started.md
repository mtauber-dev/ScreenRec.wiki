# Getting Started

## 1. Get ScreenRec

**The packaged app.** Unzip `ScreenRec.zip` anywhere (for example `C:\Tools\ScreenRec`) and keep
the whole folder together: `ScreenRec.exe` needs the files next to it. ffmpeg is included.
The zip is made with [[Building From Source]].

The first time you run it, Windows SmartScreen may say the publisher is unknown, because the exe
isn't code-signed. Click **More info → Run anyway**.

**From source.** See [[Building From Source]].

## 2. Start it

Run `ScreenRec.exe`. A grey record icon appears by the clock (click **^** if it's hidden), with a
"ScreenRec is ready" message. Only one copy can run at a time.

To start it with Windows, put a shortcut to `ScreenRec.exe` in the Startup folder
(`Win+R` → `shell:startup`).

## 3. Check the microphone

Right-click the tray icon → **Microphone** and pick the one you'll talk into. On first run ScreenRec
picks the first microphone it finds. Choose **No microphone** to record silently.

## 4. Record

1. Press **Ctrl+Alt+R**. The icon turns red and a small control bar appears.
2. Do the task and explain each step out loud, as if someone were next to you.
3. Press **Ctrl+Alt+R** again, or **Finish** on the control bar.

The review window opens and shows progress while the video is made. A short recording takes
about a minute. The first one takes longer, because the speech model (about 460 MB) is downloaded.

## 5. Send it

In the review window:

1. Watch the video and read the message. Fix anything that's wrong.
2. **Copy video**, then press Ctrl+V in the WhatsApp chat.
3. **Confirm & copy message**, then paste it as the caption and send.

Want a written guide instead? Tray menu → **After recording, make** → **Document**.
See [[Document Mode]].

## Where things are saved

Each recording gets its own folder in `Videos\ScreenRec`, named by date and time, for example
`2026-11-02_110343`. See [[How It Works]] for what each file is.
