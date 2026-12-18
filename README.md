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
| **Windows 10 / 11 (x64)** | [`Nuvio-0.4.15-Setup.exe`](https://github.com/EduBolthey/Nuvio-Debug-Releases/releases/latest/download/Nuvio-0.4.15-Setup.exe) | `229.10 MB` | Per-user installer (Java 21 + `libmpv-2.dll` + `libtorrent4j.dll` + `.cs3` DEX runtime) | `0B5834F79A41A4D9EFC95BBA286157C129851E137354030B40B0C75E5C90F4B8` |
| **Android 7.0+ Universal** | [`Nuvio-Debug.apk`](https://github.com/EduBolthey/Nuvio-Debug-Releases/releases/latest/download/Nuvio-Debug.apk) | `158.45 MB` | `com.nuviodebug.com` · `arm64-v8a / v7a / x86 / x86_64` (API 24–36, CloudStream + `libmpv` + ExoPlayer DSP) | `5F9E7118498E2ED15CFC03CA90F4F087BB7945F0152F9F7516934117AFE31C09` |

## What's New & Fixed in Latest Build (`ce48fff`)

- **Audio DSP & Loudness Normalization (Windows & Android)**: Added real-time `dynaudnorm` / gated RMS loudness normalization, Night Mode dynamic range compression (Light/Medium/Strong), `0–10 dB` audio amplification with `alimiter` / soft-knee peak limiting, stereo downmix with center-channel boost, reverse stereo, pitch correction, and A/V sync assistant across Windows `libmpv`, Android `libmpv`, and Android `ExoPlayer`.
- **Single-Episode & Movie Skip Timing Fixes (Windows & Android)**: Disabled forced auto-skip by default (`forceAutoSkipEnabled=false`), restricted movie detection to strict word boundaries, dropped unbounded/heuristic skip segments (`>240s` chapters / legacy cache purge), and guarded combined-series chapter prefetches so single episodes and movies play smoothly.
- **Desktop CloudStream `.cs3` & Plugin Installation Fix (Windows)**: Added `Dex2jar` DEX-to-JVM translation, Android compatibility shims, and `URLClassLoader` runtime on Windows alongside QuickJS platform tag fixes so extensions install and execute on laptops/desktops too.
- **Dual Subtitles, Charset Auto-Detection & GPU Shaders (Windows & Android)**: Added simultaneous secondary subtitles (`secondary-sid`), subtitle speed & auto/manual charset reload (`sub-codepage`), `Anime4K` upscaling & `hdr-toys` HDR tone-mapping GLSL shaders (Windows OpenGL FBO + Android `libmpv` `gpu`/`gpu-next`), CPU/GPU debanding, color presets, picture tuning, and zoom/pan/flip controls.
- **Combined-Episode Subtitle Drop & Multi-Monitor Fixes (Windows & Android)**: Enforces clean decoder/sidecar subtitle flushes across episode transitions and long seeks (`>= 15s`), paired with Win32 borderless multi-monitor fullscreen stability on Windows.

## Licensing & Attributions

Distributed under the GNU GPL v3.0 — see [LICENSE](LICENSE) and [NOTICE](NOTICE).