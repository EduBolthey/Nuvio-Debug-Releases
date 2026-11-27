<div align="center">

# Nuvio-Debug — Official Public Releases (Windows & Android)

Official Windows x64 installers and Android Universal APKs for **Nuvio-Debug**, maintained by **EduBolthey**.

- **Website & Download Portal:** [edubolthey.github.io/Nuvio-Debug](https://edubolthey.github.io/Nuvio-Debug/)
- **All Releases:** [github.com/EduBolthey/Nuvio-Debug-Releases/releases](https://github.com/EduBolthey/Nuvio-Debug-Releases/releases)

</div>

---

## Download Matrix (`v0.4.15`)

| Platform | Asset | Size | Notes | SHA-256 |
|---|---|---:|---|---|
| **Windows 10 / 11 (x64)** | [`Nuvio-0.4.15-Setup.exe`](https://github.com/EduBolthey/Nuvio-Debug-Releases/releases/latest/download/Nuvio-0.4.15-Setup.exe) | `219.03 MB` | Per-user installer (Java 21 + `libmpv-2.dll` + `libtorrent4j.dll`) | `E3F68B9A003D06F78A7DAB855CEC145F5E8413E178BF055A1FF9C6446E34FC79` |
| **Android 7.0+ Universal** | [`Nuvio-Debug.apk`](https://github.com/EduBolthey/Nuvio-Debug-Releases/releases/latest/download/Nuvio-Debug.apk) | `161.17 MB` | `com.nuviodebug.com` · `arm64-v8a / v7a / x86 / x86_64` (API 24–36) | `5AA7E0908554C9AAA1921431615E589CA35B8523B586B42C7932BCABF3F4A6B3` |

## What's Fixed in Latest Build (`1f29e57`)

- **Permanent Combined-Episode Subtitle Drop Fix (Windows & Android)**: Subtitles no longer stop showing on Episode 2+ in combined multi-episode files (continuous playback, Auto-Skip Outro, chapter click, and seeks >= 15s). Enforces decoder/sidecar flush (`sid=no` -> `60ms` -> restore + `sub-reload` on Windows `libmpv`; `TextRenderer` reset on ExoPlayer; `50ms` cycle on Android `libmpv`; `forceResyncAtCurrentPosition()` for addon subs) with `demuxer-mkv-subtitle-preroll=yes` and `sub-fix-timing=yes`.
- **Multi-Monitor Borderless Fullscreen Fix (Windows)**: Native Win32 borderless fullscreen (`MONITORINFO.rcMonitor`) keeps Nuvio visible when interacting with apps on a second monitor.
- **Smooth 60 FPS Hardware Video Pipeline (Windows)**: Resolved Skiko hardware layer & playback stalls.

## Licensing & Attributions

Distributed under the GNU GPL v3.0 — see [LICENSE](LICENSE) and [NOTICE](NOTICE).