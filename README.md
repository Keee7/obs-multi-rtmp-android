# obs-multi-rtmp for OBS for Android

**English** · [简体中文](README_CN.md) · [Plugin Directory](https://keee7.github.io/OBS-for-Android-Plugins/?lang=en)

Android arm64-v8a port of [sorayuki/obs-multi-rtmp](https://github.com/sorayuki/obs-multi-rtmp) for [OBS for Android](https://github.com/Keee7/OBS-for-Android).

- Version: `0.8.0.1`
- Upstream commit: `cf733de`
- Tier: Qt UI / Tier 2, requires host Qt 6.12.x, ABI v1, NDK r30
- License: GPL-2.0-or-later

## Installation

Download the `.obsplugin` archive from [Releases](https://github.com/Keee7/obs-multi-rtmp-android/releases):

1. Open the `.obsplugin` file directly with OBS for Android.
2. Or import it inside OBS for Android via **Tools → Plugin Manager → Import Plugin**.

Restart OBS for Android, then enable the Multiple output dock in the **Docks** menu.

## Building from Source

1. Clone upstream into `src/` at commit `cf733de`:
   ```bash
   git clone https://github.com/sorayuki/obs-multi-rtmp.git src
   git -C src checkout cf733de
   ```
2. Configure and build `CMakeLists.txt` with Android NDK r30, OBS for Android Plugin SDK, and Qt 6.12 Android kit.
3. Package `obs-multi-rtmp.so` and `src/data/` using `scripts/pack-obsplugin.py` from OBS for Android.
