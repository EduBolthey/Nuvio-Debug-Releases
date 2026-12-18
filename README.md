<p align="center">
  <img src="https://edubolthey.github.io/Nuvio-Debug/assets/nuvio-icon.png" alt="Nuvio-Debug" width="128" height="128"/>
</p>

<h1 align="center">Nuvio-Debug Releases</h1>

<p align="center">
  <strong>Official public Windows x64 and Android Universal APK releases for Nuvio-Debug, maintained by @EduBolthey — featuring Combined Season Files, Universal Auto-Skip fixes, real-time Audio DSP &amp; Loudness Normalization, Dual Subtitles, GPU Shaders, and CloudStream <code>.cs3</code> extensions on both Android and Windows PC.</strong>
</p>

<p align="center">
  <a href="https://edubolthey.github.io/Nuvio-Debug/"><img src="https://img.shields.io/badge/Website-edubolthey.github.io%2FNuvio--Debug-0369a1?style=for-the-badge" alt="Official Website"/></a>
  <a href="https://github.com/EduBolthey/Nuvio-Debug-Releases/releases/tag/v0.4.16"><img src="https://img.shields.io/badge/Release-v0.4.16-059669?style=for-the-badge&logo=github&logoColor=white" alt="Latest Release"/></a>
  <img src="https://img.shields.io/badge/Windows-10%2F11%20x64-00C2FF?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11 x64"/>
  <img src="https://img.shields.io/badge/Android-7.0%E2%80%9316%20Universal-22C55E?style=for-the-badge&logo=android&logoColor=white" alt="Android 7.0-16 Universal"/>
  <img src="https://img.shields.io/badge/License-GPL%20v3.0-d97706?style=for-the-badge" alt="GPL v3.0"/>
</p>

---

## Official Website & Companion Hub

- **Website & Download Portal:** [edubolthey.github.io/Nuvio-Debug](https://edubolthey.github.io/Nuvio-Debug/)
- **All Releases & Checksums:** [github.com/EduBolthey/Nuvio-Debug-Releases/releases](https://github.com/EduBolthey/Nuvio-Debug-Releases/releases)
- **Windows Setup EXE (`v0.4.16`):** [`Nuvio-0.4.16-Setup.exe`](https://github.com/EduBolthey/Nuvio-Debug-Releases/releases/latest/download/Nuvio-0.4.16-Setup.exe)
- **Android Universal APK (`v0.4.16`, Build `121`):** [`Nuvio-Debug.apk`](https://github.com/EduBolthey/Nuvio-Debug-Releases/releases/latest/download/Nuvio-Debug.apk)

---

## Download Matrix (`v0.4.16`)

| Platform | Asset | Size | Notes | SHA-256 |
|---|---|---:|---|---|
| **Windows 10 / 11 (x64)** | [`Nuvio-0.4.16-Setup.exe`](https://github.com/EduBolthey/Nuvio-Debug-Releases/releases/latest/download/Nuvio-0.4.16-Setup.exe) | `229.10 MB` | Per-user installer (Java 21 runtime + `libmpv-2.dll` + `libtorrent4j.dll` + `.cs3` DEX runtime) | `7CF0640A998A51F623D5A8497103A53A8CABEAE64377EDD95FA10571FC6E74B3` |
| **Android (Phone / Tablet / TV)** | [`Nuvio-Debug.apk`](https://github.com/EduBolthey/Nuvio-Debug-Releases/releases/latest/download/Nuvio-Debug.apk) | `157.59 MB` | Universal APK (`com.nuviodebug.com`, v0.4.16 build `121`, `arm64-v8a` / `armeabi-v7a` / `x86` / `x86_64`, API 24–36, CloudStream + `libmpv` + ExoPlayer DSP) | `C14CBD2D8603CA911BAF985B5DF206FD2114E6C402DA527610B446985E630C9F` |

---

## Verified Capabilities in `v0.4.16` (Build `51ebe32`)

- **Audio DSP & Loudness Normalization (Windows & Android):** Real-time `dynaudnorm` / gated RMS loudness normalization (`-15 dBFS` target), Night Mode dynamic range compression (`Light` / `Medium` / `Strong`), `0–10 dB` audio amplification with `alimiter` / soft-knee peak limiting, stereo downmix with center-channel boost, pitch correction, reverse stereo, and A/V sync assistant across Windows `libmpv`, Android `libmpv`, and Android `ExoPlayer`.
- **Accurate Single-Episode & Movie Skip Timing (Windows & Android):** Disabled forced auto-skip by default (`forceAutoSkipEnabled=false`), enforced strict word-boundary movie detection, dropped unbounded/heuristic skip segments (`>240s` chapters & legacy cache entries), and guarded combined-series chapter prefetches so regular episodes and movies play without unwanted skips.
- **Desktop CloudStream `.cs3` & Plugin Support (Windows & Android):** Added `Dex2jar` DEX-to-JVM bytecode translation, Android compatibility shims, and `URLClassLoader` plugin loading on Windows PC alongside QuickJS platform tag fixes, matching Android Full's native `.cs3` runtime.
- **Dual Subtitles, Charset Auto-Detection & GPU Shaders (Windows & Android):** Simultaneous secondary subtitle rendering (`secondary-sid`), subtitle speed & auto/manual charset reload (`sub-codepage`), `Anime4K` upscaling & `hdr-toys` HDR tone-mapping GLSL shaders (Windows OpenGL FBO + Android `libmpv` `gpu`/`gpu-next`), CPU/GPU debanding, color presets, picture tuning, and zoom/pan/flip controls.
- **Episode 2+ Subtitle Sync & Multi-Monitor Desktop Ergonomics:** Enforces clean decoder and sidecar subtitle flushes across combined-episode transitions and long seeks (`>= 15s`), paired with Win32 borderless multi-monitor fullscreen stability on Windows.

## Licensing & Attributions

Distributed under the **GNU GPL v3.0** — see [LICENSE](LICENSE) and [NOTICE](NOTICE).
