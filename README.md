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

## 最新版本：`v5.3.84`（`versionCode = 681`）

- **安装包下载**：请前往本仓库右侧 **Releases** 页面下载 `NikonFlow-v5.3.84-release.apk`（31.60 MB）。
- **系统要求**：Android 8.0（API 26）及以上，推荐 Android 10–15。
- **配套功能包**：使用 WL 构建器请同步更新至 [`wl-builder-v1.2.5`](https://github.com/linxibuyanwu-droid/nikon-flow-feature-packs/releases/tag/wl-builder-v1.2.5)。
- **SHA-256 校验值**：见 [SHA256SUMS.txt](SHA256SUMS.txt)
  - `330ecea5e389d94906c8db9c5201edc8360ba448f87b696c12e9cbdf584437e2  NikonFlow-v5.3.84-release.apk`

## `v5.3.84` 主要更新

- **修复 WL 构建器跨线程 GIL 死锁与 `DT_SONAME` 问题**（配套 `wl-builder-v1.2.5` 功能包）：
  - 在 `Py_InitializeEx(0)` 完成后立即调用 `PyEval_SaveThread` 释放主 GIL，彻底解决切换页面后在 `PyGILState_Ensure()` 处永久死锁的问题。
  - 修复 `libpython3.12.so` 缺少 `DT_SONAME`，避免加载时报 `libpython3.12.so not found`。
- **清理旧版 `.nflut` 导入入口**：
  - 移除设置页「导入同源 LUT 更新」按钮与滤镜页 `.nflut` 分支（内置 `11` 款同源 LUT 保留只读查询与 `Z30WhiteboxEngine` `65³` 回退）；完整保留自定义 `.cube` / `.vlt` / `.ncp` / `.np2` / `.np3` / `.json` 导入。
- 延续 `v5.3.83` 直传函数指针、`wl-cancel.flag` 取消标记、`last-stderr.log` 诊断捕获与导出弹窗默认「推送到相机」。

## 历史版本

- `v5.3.83`（`versionCode = 680`）：WL 构建器桥接诊断、取消标记与输出弹窗默认值优化。
- `v5.3.69`（`versionCode = 666`）：修复 HyperOS / 夜间模式开关样式与后台守护恢复顺序。

## 使用与免责声明

- 本项目为第三方工具，与尼康公司（Nikon Corporation）无官方关联。
- 下载后请核对 `SHA256SUMS.txt` 与 Release 页面一致再安装。
