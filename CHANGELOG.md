# Changelog

All notable changes to the Y01 FLUX Windows application are listed here.
Versions follow [Semantic Versioning](https://semver.org/). Each version has a matching
[GitHub release](https://github.com/MalekY01/Y01-FLUX/releases) with the installer, the portable build and their checksums.

سجل التغييرات بالعربية: [CHANGELOG.ar.md](CHANGELOG.ar.md)

## 1.1.0 — 2026-12-26

First public release.

### Added
- About page: GitHub, Facebook, Official Website and Check for Updates buttons.
- App updates through GitHub Releases: manual check from the About page, and an automatic check once every 24 hours that can be turned off in Settings.
- Update download with real progress, cancel and resume; installation only after your consent, followed by an app restart.
- Every update is verified before it is installed: the signature of the update information, then the size and SHA-256 of the download. Installation never starts while a video is being processed.
- Per-user installer (no administrator rights needed) alongside the portable build.

### Unchanged
- The Lite and Classic engines produce exactly the same output as in 1.0.0.

## 1.0.0 — 2026-12-26

Internal version; not published as a release.

- **Lite engine:** re-wraps H.264/HEVC + AAC into MPEG-TS without re-encoding.
- **Classic engine:** rebuilds the MP4 header (index first, the original audio plus two structural audio tracks) without re-encoding; large files supported.
- Mandatory structural verification of every output, optional deep verification of every compressed sample.
- Safe output pipeline: temporary file → verification → move without overwriting; the original is never modified.
- Dark WPF interface in Arabic (RTL) and English (LTR): Optimize, Batch, Video analysis, File comparison, History, Settings, About.
- Batch queue, video analysis with export (JSON / CSV / TXT), file comparison, local history.
- Portable single-file build that does not need a .NET installation.
