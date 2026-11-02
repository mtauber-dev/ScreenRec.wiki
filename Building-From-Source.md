# Building From Source

## Run from source

Needs Windows 10 (2004 or later), Python 3.13 and [ffmpeg](https://ffmpeg.org) on `PATH`
(for example `scoop install ffmpeg`).

```bash
git clone https://github.com/mtauber-dev/ScreenRec.git
cd ScreenRec
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\python -m screenrec
```

`Start ScreenRec.cmd` starts it without a console window.

## Command line

```bash
python -m screenrec                                   # tray app
python -m screenrec process <recording folder>        # (re)make from a recording
python -m screenrec record --seconds 10 [--no-mic]    # record, then make, without the tray
```

`process` and `record` take `--output video|document|both` (default: the `output` setting).
`record` also takes `--region x,y,w,h`.

## Build the exe

```bash
powershell -ExecutionPolicy Bypass -File packaging\build.ps1
```

This makes:

- `dist\ScreenRec\ScreenRec.exe`: run it from that folder, keeping the folder together;
- `dist\ScreenRec.zip`: the same folder zipped, to share (about 310 MB).

The build uses PyInstaller (`packaging\ScreenRec.spec`). It's a one-folder build, because a
single-file exe would unpack hundreds of MB on every start. It bundles the `ffmpeg.exe` and
`ffprobe.exe` found on `PATH`.

If you distribute the zip publicly, note that it contains ffmpeg, which has its own license; check
the terms of the ffmpeg build you bundle.
