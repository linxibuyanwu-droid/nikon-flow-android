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

## 最新版本：`v5.3.69`（`versionCode = 666`）

- **安装包下载**：请前往本仓库右侧 **Releases** 页面下载 `NikonFlow-v5.3.69-release.apk`（31.54 MB）。
- **系统要求**：Android 8.0（API 26）及以上，推荐 Android 10–15。
- **SHA-256 校验值**：见 [SHA256SUMS.txt](SHA256SUMS.txt)
  - `5abefcced4eebc213c52807ecc70e0f9f3f8b15f47cf545d991041cac89ff428  NikonFlow-v5.3.69-release.apk`

## `v5.3.69` 主要更新

- 修复 HyperOS / 夜间模式下「相机后台连接保护」开关样式、整栏点击与弹窗对比度、卡片间距。
- 优化 `CameraConnectionService` 杀进程后的后台守护恢复顺序与并发同步安全性。
- 强化省电模式 / 关闭 GPS 后的权限与后台策略一致性。

## 使用与免责声明

- 本项目为第三方工具，与尼康公司（Nikon Corporation）无官方关联。
- 下载后请核对 `SHA256SUMS.txt` 与 Release 页面一致再安装。
