# Nikon Flow - 安卓版（闭源发布） / Nikon Flow Android (Releases Only)

> **本仓库为闭源发布仓库，不包含任何 Android 源代码。**  
> 仅用于发布已封装签名的官方 APK 安装包、校验值（`SHA256SUMS.txt`）与软件说明文档。

## 软件简介

**Nikon Flow** 是一款面向尼康 Z 系列相机（以 **Nikon Z30** 为主要实测机型，兼顾 Z6II / Z6III / Z8 / Z9 / Zf / Z50II / Z5II / ZR 等）的相机伴侣应用：

- **三通道连接与高速传输**：支持 Wi-Fi AP、Wi-Fi STA 与 USB 有线连接，分块高速备份照片与视频。
- **实时取景与远程控制**：LiveView 监看、触摸对焦、拍照、录像、连拍与常用参数控制。
- **灵活色彩跨端桥接**：配合 [Nikon Flow - 灵活色彩（Windows V5）](https://github.com/linxibuyanwu-droid/nikon-flow-flexible-color) 或 [Linux ARM64 服务端](https://github.com/linxibuyanwu-droid/nikon-flow-linux-arm64)，实现 RAW + `.NP3` 显影与自动返图。
- **色彩、水印与实况工具**：支持 `.NP3` / 3D LUT、水印合成、1–5 星 `.xmp` 无损评级、后台 GPS 写入及实况照片导出。
- **WonderLantern Z30 扩展支持**：兼容 Z30 `WL.PATCH` 只读实况扩展协议（`0x9FA0` / `0x9FA2` / `0x9FA1`）。

## 最新版本：`v5.3.83`（`versionCode = 680`）

- **安装包下载**：请前往本仓库右侧 **Releases** 页面下载 `NikonFlow-v5.3.83-release.apk`（31.61 MB）。
- **系统要求**：Android 8.0（API 26）及以上，推荐 Android 10–15。
- **配套功能包**：使用 WL 构建器请同步更新至 [`wl-builder-v1.2.4`](https://github.com/linxibuyanwu-droid/nikon-flow-feature-packs/releases/tag/wl-builder-v1.2.4)。
- **SHA-256 校验值**：见 [SHA256SUMS.txt](SHA256SUMS.txt)
  - `f4d738afa1a757b11a757ce20f3f17ecadc385fbbeb498d60dc72964a98f4037  NikonFlow-v5.3.83-release.apk`

## `v5.3.83` 主要更新

- **WL 构建器桥接诊断与可靠性增强**（需配套 `wl_builder v1.2.4` 功能包）：
  - 移除 `ctypes.CDLL(libwlpybridge.so)`，改为直传函数指针地址 + `ctypes.CFUNCTYPE`，避免部分机型加载冲突。
  - 增加取消标记文件 `wl-cancel.flag`，支持在 LUT 编译 / 构建期间安全中断。
  - 全程捕获 Python `stderr` 至 `last-stderr.log`，失败时在日志区与弹窗直接回显真实报错摘要。
- **输出弹窗默认值优化**：`WL.PATCH` 构建、外部补丁注入及 LUT / NP3 / 快门音导出弹窗统一改为「推送到相机」在上方（Z30 就绪时默认勾选）、「保存到本地」在下方（默认不勾选）。
- 延续 `v5.3.82` 静默检查更新与 R8 混淆规则修复（`JniLogAdapter.onLog` 保留）。

## 历史版本验证

- `v5.3.69`（`versionCode = 666`）：修复 HyperOS / 夜间模式开关样式与后台守护恢复顺序。

## 使用与免责声明

- 本项目为第三方工具，与尼康公司（Nikon Corporation）无官方关联。
- 下载后请核对 `SHA256SUMS.txt` 与 Release 页面一致再安装。
