# obs-multi-rtmp for OBS for Android

[English](README.md) · **简体中文** · [插件目录](https://keee7.github.io/OBS-for-Android-Plugins/?lang=zh)

[sorayuki/obs-multi-rtmp](https://github.com/sorayuki/obs-multi-rtmp) 的 Android arm64-v8a 移植版，适配 [OBS for Android](https://github.com/Keee7/OBS-for-Android)。

- 版本：`0.8.0.1`
- 上游提交：`cf733de`
- 插件级别：Qt UI / Tier 2，需匹配宿主 Qt 6.12.x、ABI v1、NDK r30
- 许可证：GPL-2.0-or-later

## 安装

从 [Releases](https://github.com/Keee7/obs-multi-rtmp-android/releases) 下载 `.obsplugin` 安装包：

1. 直接点击 `.obsplugin` 文件，选择 OBS for Android 打开导入。
2. 在 OBS for Android「工具 → 插件管理器 → 导入插件」中选择该文件。

导入后重启 OBS for Android，在「停靠窗口」中启用多路推流面板。

## 从源码构建

1. 拉取上游源码到 `src/` 并检出 `cf733de`：
   ```bash
   git clone https://github.com/sorayuki/obs-multi-rtmp.git src
   git -C src checkout cf733de
   ```
2. 使用 Android NDK r30、OBS for Android Plugin SDK 与 Qt 6.12 Android 工具链配置并编译 `CMakeLists.txt`。
3. 使用主仓 `scripts/pack-obsplugin.py` 打包 `obs-multi-rtmp.so` 与 `src/data/`。
