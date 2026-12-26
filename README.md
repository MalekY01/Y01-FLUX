<p align="center">
  <img src="docs/images/logo.png" width="112" alt="Y01 FLUX logo">
</p>

<h1 align="center">Y01 FLUX</h1>

<p align="center">
  Rebuild a video file's container on your own device — no upload, no account, no re-encoding.
</p>

<p align="center">
  <a href="https://y01flux.pages.dev/en/"><b>Website</b></a> ·
  <a href="https://y01flux.pages.dev/en/optimize"><b>Online optimizer</b></a> ·
  <a href="https://github.com/MalekY01/Y01-FLUX/releases/latest"><b>Download for Windows</b></a> ·
  <a href="README.ar.md"><b>العربية</b></a>
</p>

<p align="center">
  <a href="https://github.com/MalekY01/Y01-FLUX/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/MalekY01/Y01-FLUX?label=release&color=1658CF"></a>
  <img alt="Platform" src="https://img.shields.io/badge/Windows-10%20%7C%2011%20(x64)-113B97">
  <img alt="Price" src="https://img.shields.io/badge/price-free-2763DB">
</p>

<p align="center">
  <img src="docs/images/banner.png" alt="Y01 FLUX — your video, layer by layer">
</p>

## What it is

Y01 FLUX takes an MP4 or MOV video and writes a new copy with a rebuilt container. The compressed picture and sound inside the file are copied as they are — nothing is re-encoded, so there is no generation loss. The original file is never modified.

It comes in two forms that share the same two engines:

| | Windows application | Online optimizer |
|---|---|---|
| Where it runs | On your PC | In your browser, on your device |
| Uploads your video | Never | Never — processing is local |
| Engines | Lite, Classic | Lite, Classic |
| Extras | Batch queue, file analysis, file comparison, history, deep verification | Nothing to install |
| Best for | Large files and many files | A quick single file |

> **What it does not do.** Y01 FLUX does not improve picture quality, does not upscale, and does not promise how any platform will treat your upload. It changes the container, and it shows you exactly what changed.

## Engines

| Engine | What it writes | Good to know |
|---|---|---|
| **Lite** | The same video and audio streams in an MPEG-TS container, saved with an `.mp4` name | Accepts H.264 or HEVC with AAC audio (mono or stereo) or no audio. MPEG-TS cannot carry the rotation flag, so the app warns you for rotated clips. |
| **Classic** | A rebuilt MP4: index first, the original audio plus two structural audio tracks | Requires exactly one stereo AAC-LC audio track. Keeps rotation. |

Both engines verify their own output before reporting success. If verification fails, no output is kept.

## Screenshots

| Optimize | Result |
|---|---|
| ![Optimize page](docs/images/app-optimize.png) | ![Result and comparison](docs/images/app-result.png) |

| About and updates | Online optimizer |
|---|---|
| ![About page](docs/images/app-about.png) | ![Online optimizer](docs/images/web-optimize.png) |

## Features of the Windows application

- Single-file optimization with preview, real file properties, real progress and cancel.
- Batch queue with ordering, per-file engine, pause, resume and retry.
- Video analysis (simple and advanced views, MP4 box tree, export to JSON / CSV / TXT).
- File comparison, including a deep comparison of the compressed data.
- Local history and settings. Arabic (RTL) and English (LTR) interface.
- Safe output: temporary file → verification → move without overwriting.
- Built-in update check through GitHub Releases, with signed update information.

## Requirements

- Windows 10 or Windows 11, 64-bit (x64).
- No .NET installation needed — the runtime is included.
- Input files: MP4 or MOV with one H.264 or HEVC video track. See the engine table for audio.

## Install

1. Open the [latest release](https://github.com/MalekY01/Y01-FLUX/releases/latest).
2. Download one of:
   - `Y01-FLUX-Setup-<version>-win-x64.exe` — installer (Start menu shortcut, uninstaller).
   - `Y01-FLUX-<version>-win-x64-portable.zip` — portable; unzip anywhere and run `Y01-FLUX.exe`.
3. Optional but recommended: verify the download.

```powershell
Get-FileHash .\Y01-FLUX-Setup-<version>-win-x64.exe -Algorithm SHA256
```

Compare the result with `SHA256SUMS.txt` in the same release.

The application is not signed with a Windows publisher certificate, so Windows SmartScreen may show a warning the first time you run it. The checksum is how you confirm that your copy is the published one.

## Use

1. Add a video (drag and drop, or **Add video**).
2. Check the properties and choose **Lite** or **Classic**. The app tells you if an engine does not fit the file, and why.
3. Press **Start**. When it finishes, compare the result with the original and open the output folder.

A step-by-step guide with pictures is on the website: [How to use Y01 FLUX](https://y01flux.pages.dev/en/guides/how-to-use-y01-flux).

## Updates

The application checks GitHub Releases for a newer stable version when it starts (you can turn this off in Settings) and from **About → Check for updates**. Nothing is installed without your consent. Update information is signed, and the app verifies the signature and the SHA-256 of the download before it installs anything. Pre-releases and drafts are ignored.

## Privacy

- Your videos never leave your device — in the Windows application and in the online optimizer alike.
- The Windows application contacts only GitHub, only to check for and download updates.
- No account, no telemetry about your files, no ads inside the application.

Full details: [Privacy policy](https://y01flux.pages.dev/en/privacy).

## FAQ

**Is it free?** Yes. The Windows application is free, and Lite on the website is always free with no daily limit.

**Will my video look better after processing?** No. The picture and sound data are identical to the original; only the container changes.

**Why is the output a slightly different size?** The container changed. Lite adds transport packet headers; Classic stores a second copy of the audio. Details: [Why video file size changes](https://y01flux.pages.dev/en/guides/why-video-file-size-changes).

**A Lite output looks rotated in some players.** MPEG-TS cannot carry the rotation flag. Use Classic for rotated clips.

More: [Frequently asked questions](https://y01flux.pages.dev/en/faq).

## Changelog

See [CHANGELOG.md](CHANGELOG.md) and the notes on each [release](https://github.com/MalekY01/Y01-FLUX/releases).

## Report a problem

Open an issue: [github.com/MalekY01/Y01-FLUX/issues](https://github.com/MalekY01/Y01-FLUX/issues/new/choose). Please do **not** attach private videos. The application version, Windows version, the engine you chose and the error text are usually enough; the issue form tells you how to copy the file's technical properties without its content.

## Links

- Website: https://y01flux.pages.dev
- Online optimizer: https://y01flux.pages.dev/en/optimize
- Releases: https://github.com/MalekY01/Y01-FLUX/releases
- Developer on Facebook: https://www.facebook.com/share/1FpNjztkMh/

## Rights and license

Copyright © 2026 MalekY01. All rights reserved.

This repository distributes the official builds and documentation of Y01 FLUX. The application is free to download and use; its source code is not published here. See [LICENSE.md](LICENSE.md). Third-party components and their licenses are listed in the `Licenses` folder shipped with the application.
