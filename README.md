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

## 最新版本：`v5.3.87`（`versionCode = 684`）

- **安装包下载**：请前往本仓库右侧 **Releases** 页面下载 `NikonFlow-v5.3.87-release.apk`（32.08 MB），或从 `v5.3.87` 起在 App「设置 → 检查更新」直接下载并校验安装。
- **配套功能包**：建议在设置顶部卡片直接拉取或导入 `wl-builder-v1.2.10`（[nikon-flow-feature-packs](https://github.com/linxibuyanwu-droid/nikon-flow-feature-packs/releases/tag/wl-builder-v1.2.10)）。
- **系统要求**：Android 8.0（API 26）及以上，推荐 Android 10–15。
- **SHA-256 校验值**：见 [SHA256SUMS.txt](SHA256SUMS.txt)
  - `cfc6f2dc8ed6d7bdf016d5e97c752d6ade70c04b447adb8f666081b4017022b3  NikonFlow-v5.3.87-release.apk`

## `v5.3.87` 主要更新

- **`WL.PATCH` 原生稳定性与构建器体验升级（`T-131`）**：
  - 配合 `wl_builder v1.2.10`（回退 `shared_ks` 单例复用 + 8 MB 栈独立 `pthread` `libwlpybridge.so` + 非易失 `WL_ASM_CACHE`），消除原生崩溃面并新增逐汇编写入面包屑。
  - 顶部「相机扩展资源」卡片置顶新增 **「从仓库拉取构建器（最新版）」**；未连机编完后可点击 **「前往连接相机 ›」** 无损返回并自动勾选推送；构建/导出完毕自动清理临时缓存；二级弹窗增加异常兜底。
- **应用内更新下载与校验安装**：
  - 「检查更新」支持应用内进度条下载、`size` + `SHA-256` + 包名 + 防降级 + **同官方签名证书**校验后拉起系统安装器（新增 `REQUEST_INSTALL_PACKAGES` 权限）；「历史版本与更新说明」保留打开项目发布页。
- **P1 安全加固与实锤 Bug 修复（`T-130 Batch 2`）**：
  - 启用 `usesCleartextTraffic="false"` + `network_security_config.xml`；收敛导出组件/WebView/DeepLink；加固自动配对、远控权限（前置到 `PTP1`）、FTP 受信校验、更新/商店域名白名单与手动重定向。
  - 修复快门音 `.wav.wav` Bug 与 `FeaturePackSharing` 漏 `"wl_builder"`；修复多处线程/轮询/弹窗泄漏及 `FilterActivity` 有界 `LruCache`。
- **构建与审计**：官方签名 `v2/v3` 校验通过，单元测试 `1724 passed / 0 failed / 0 errors / 2 skipped`，`forbiddenInApk: []`。

## 历史版本

- `v5.3.86`（`versionCode = 683`）：`T-130 Batch 1` R8 JNI 防删与 P0 安全稳定性加固、`WL.PATCH` 两段式流程升级。
- `v5.3.85`（`versionCode = 682`）：WL 构建器两阶段进度与 UI 优化（`T-129`），新增功能包在线拉取客户端（`FeaturePackStoreClient`）与就绪状态语义绿高亮。
- `v5.3.84`（`versionCode = 681`）：修复 WL 构建器跨线程 GIL 死锁与 `DT_SONAME` 问题；清理旧版 `.nflut` 导入入口。
- `v5.3.83`（`versionCode = 680`）：WL 构建器桥接诊断、取消标记与输出弹窗默认值优化。
- `v5.3.69`（`versionCode = 666`）：修复 HyperOS / 夜间模式开关样式与后台守护恢复顺序。

## 使用与免责声明

- 本项目为第三方工具，与尼康公司（Nikon Corporation）无官方关联。
- 下载后请核对 `SHA256SUMS.txt` 与 Release 页面一致再安装。
