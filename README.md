<p align="center">
  <img src="https://edubolthey.github.io/Nuvio-Debug/assets/nuvio-icon.png" alt="Nuvio-Debug" width="128" height="128"/>
</p>

<h1 align="center">Nuvio-Debug Releases</h1>

<p align="center">
  <strong>Official public Windows x64 and Android Universal APK releases for Nuvio-Debug, maintained by @EduBolthey — featuring safe in-place auto-updates, separated user data, Combined Season Files, Universal Auto-Skip fixes, real-time Audio DSP &amp; Loudness Normalization, Dual Subtitles, GPU Shaders, and CloudStream <code>.cs3</code> extensions on both Android and Windows PC.</strong>
</p>

<p align="center">
  <a href="https://edubolthey.github.io/Nuvio-Debug/"><img src="https://img.shields.io/badge/Website-edubolthey.github.io%2FNuvio--Debug-0369a1?style=for-the-badge" alt="Official Website"/></a>
  <a href="https://github.com/EduBolthey/Nuvio-Debug-Releases/releases/tag/v0.4.17"><img src="https://img.shields.io/badge/Release-v0.4.17-059669?style=for-the-badge&logo=github&logoColor=white" alt="Latest Release"/></a>
  <img src="https://img.shields.io/badge/Windows-10%2F11%20x64-00C2FF?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11 x64"/>
  <img src="https://img.shields.io/badge/Android-7.0%E2%80%9316%20Universal-22C55E?style=for-the-badge&logo=android&logoColor=white" alt="Android 7.0-16 Universal"/>
  <img src="https://img.shields.io/badge/License-GPL%20v3.0-d97706?style=for-the-badge" alt="GPL v3.0"/>
</p>

---

## Official Website & Companion Hub

- **Website & Download Portal:** [edubolthey.github.io/Nuvio-Debug](https://edubolthey.github.io/Nuvio-Debug/)
- **All Releases & Checksums:** [github.com/EduBolthey/Nuvio-Debug-Releases/releases](https://github.com/EduBolthey/Nuvio-Debug-Releases/releases)
- **Windows Setup EXE (`v0.4.17`):** [`Nuvio-0.4.17-Setup.exe`](https://github.com/EduBolthey/Nuvio-Debug-Releases/releases/latest/download/Nuvio-0.4.17-Setup.exe)
- **Android Universal APK (`v0.4.17`, Build `122`):** [`Nuvio-Debug.apk`](https://github.com/EduBolthey/Nuvio-Debug-Releases/releases/latest/download/Nuvio-Debug.apk)

---

## Download Matrix (`v0.4.17`)

| Platform | Asset | Size | Notes | SHA-256 |
|---|---|---:|---|---|
| **Windows 10 / 11 (x64)** | [`Nuvio-0.4.17-Setup.exe`](https://github.com/EduBolthey/Nuvio-Debug-Releases/releases/latest/download/Nuvio-0.4.17-Setup.exe) | `191.35 MB` | Safe in-place Inno Setup installer (user data in `%APPDATA%\Nuvio`, auto-updater, Java 21 + `libmpv-2.dll` + `libtorrent4j.dll` + `.cs3`) | `437B1C9401D199D955E3E931CD272375D3F7A0EF16A46FA250AF828A1EE4E103` |
| **Android (Phone / Tablet / TV)** | [`Nuvio-Debug.apk`](https://github.com/EduBolthey/Nuvio-Debug-Releases/releases/latest/download/Nuvio-Debug.apk) | `157.60 MB` | Universal APK (`com.nuviodebug.com`, v0.4.17 build `122`, `arm64-v8a` / `armeabi-v7a` / `x86` / `x86_64`, API 24–36, auto-update + CloudStream + `libmpv` + ExoDSP) | `58353058C060F0F7C4D46A76CA0E1F7856D04097B2DC6601ED82E3BE7E8C5AEF` |

---

## Verified Capabilities in `v0.4.17`

- **Safe In-Place Windows Installer & Separated User Data:** Replaces the legacy `jpackage`/WiX `RemoveFolderEx` upgrade (which wiped `%LOCALAPPDATA%\Nuvio\` during upgrades) with a per-user Inno Setup installer using the same install folder and `AppId`. User data now lives in `%APPDATA%\Nuvio\` (cache in `%LOCALAPPDATA%\NuvioCache\`), with verified one-time migration before any legacy MSI cleanup. Upgrades and uninstalls never delete user data.
- **Automatic In-App Updates (Windows & Android):** Automatically checks `Nuvio-Debug-Releases`, downloads new releases with SHA-256 integrity verification, defers installs while video is playing, and exposes an **Automatic updates** toggle in Settings. Windows installs silently in-place and relaunches automatically; Android auto-downloads and triggers the system install prompt.
- **Audio DSP & Loudness Normalization (Windows & Android):** Real-time `dynaudnorm` / gated RMS loudness normalization, Night Mode dynamic range compression (`Light` / `Medium` / `Strong`), `0–10 dB` audio amplification with peak limiting, stereo downmix with center-channel boost, pitch correction, reverse stereo, and A/V sync assistant.
- **Accurate Single-Episode & Movie Skip Timing (Windows & Android):** Disabled forced auto-skip by default, enforced strict word-boundary movie detection, dropped unbounded/heuristic skip segments, and guarded combined-series chapter prefetches so regular episodes and movies play peacefully.
- **Desktop CloudStream `.cs3`, Dual Subtitles & GPU Shaders:** Full `.cs3` extension runtime on Windows (`Dex2jar` + shims) alongside Android Full, simultaneous dual subtitles (`secondary-sid`), charset auto-detection, `Anime4K` / `hdr-toys` GLSL shaders, debanding, color presets, zoom/pan/flip controls, and Win32 borderless multi-monitor fullscreen.

## Licensing & Attributions

Distributed under the **GNU GPL v3.0** — see [LICENSE](LICENSE) and [NOTICE](NOTICE).
