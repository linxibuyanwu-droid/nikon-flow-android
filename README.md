# Nikon Flow - 安卓版（闭源发布） / Nikon Flow Android (Releases Only)

> **本仓库为闭源发布仓库，不包含任何 Android 源代码。**  
> 仅用于发布已封装签名的官方 APK 安装包、校验值（`SHA256SUMS.txt`）与软件说明文档。

## 软件简介

**Nikon Flow** 是一款面向尼康 Z 系列相机（以 **Nikon Z30** 为主要实测机型，兼顾 Z6II / Z6III / Z8 / Z9 / Zf / Z50II / Z5II / ZR 等）的相机伴侣应用：

- **三通道连接与高速传输**：支持 Wi-Fi AP、Wi-Fi STA 与 USB 有线连接，分块高速备份照片与视频。
- **实时取景与远程控制**：LiveView 监看、触摸对焦、拍照、录像、连拍与常用参数控制。
- **灵活色彩跨端桥接**：配合 [Nikon Flow - 灵活色彩（Windows V5）](https://github.com/linxibuyanwu-droid/nikon-flow-flexible-color) 或 [Linux ARM64 服务端](https://github.com/linxibuyanwu-droid/nikon-flow-linux-arm64)，实现 RAW + 原 `.NP3` 官方 SDK 显影与自动返图。
- **色彩、水印与实况工具**：支持 `.NP3` / 3D LUT 即刻预览（内置 11 款 `33³` 同源 LUT 与非商用白盒 `65³→33³` 引擎）、水印合成、1–5 星 `.xmp` 无损评级、后台 GPS 写入及实况照片导出。
- **WonderLantern Z30 扩展支持**：兼容 Z30 `WL.PATCH` 实况扩展协议（`0x9FA0` / `0x9FA2` / `0x9FA1` / `0x9FA9`）与端上构建器（基于 [WonderLantern/wonder-lantern-z30](https://github.com/WonderLantern/wonder-lantern-z30)，遵循上游 MIT / MIT-NC 非商用 / Community License 许可）。

## 最新版本：`v5.3.95`（`versionCode = 692`）

- **安装包下载**：请前往本仓库右侧 **Releases** 页面下载 `NikonFlow-v5.3.95-release.apk`（`32.15 MB` / `33,707,648 B`），或在 App「设置 → 检查更新」通过智能测速选线直接下载并校验安装。
- **配套功能包**：建议在 App「设置 → 功能包管理」或「从仓库拉取构建器（最新版）」在线拉取 `watermark-v1.4.0` 与 **`wl-builder-v1.2.11`**（[nikon-flow-feature-packs](https://github.com/linxibuyanwu-droid/nikon-flow-feature-packs/releases)）。本仓库及配套公开功能包仓库不分发人像参考照片包与独立云创 `.NP3` 滤镜合集包。
- **系统要求**：Android 8.0（API 26）及以上，推荐 Android 10–15。
- **SHA-256 校验值**：见 [SHA256SUMS.txt](SHA256SUMS.txt)
  - `9e9ef6fbfac75173c8fe666f8c1430f471e721685483bdd5d847421c73c4c356  NikonFlow-v5.3.95-release.apk`
- **测试说明**：已完成离线构建、专项单元测试（`T100` `13/13`、`T105` `7/7`、`T123` `3/3`、`T125` `4/4`、`T139` `4/4`，`0 failed / 0 errors`）、`lintVitalRelease`、R8 混淆与官方正式签名 `apksigner verify` 校验；**本版本尚未连接 Android 真机实测**。
- **配套补丁说明**：删除相机 `LVP_nnnn.JPG` 需同步将 Z30 `WL.PATCH` 升级至支持 `0x9FA9`（`flags = 7` / `NFLOWLVPDEL1`）的新版本（手机端拉取 `wl-builder-v1.2.11` 重新构建或导入外部补丁自动升级，电脑端见 [nikon-flow-z30-lvp-bridge `v2026.12.28`](https://github.com/linxibuyanwu-droid/nikon-flow-z30-lvp-bridge/releases/tag/v2026.12.28)）。

## `v5.3.95` 主要更新

- **补齐外部 `WL.PATCH` 自动升级检测 `NFLOWLVPDEL1`**：
  - `WonderLanternAssetProtocol.PatchInfo` 新增 `lvpDelete` 字段，`validateWlPatch()` 增加 `NFLOWLVPDEL1` 检测并将跨 64 KB 读块重叠窗口扩至 `16` 字节。
  - 「导入外部 `WL.PATCH`」入口改为检测 `!info.lvp() || !info.assets() || !info.lvpDelete()`：即使导入的是**旧版已注入过 `NFLOWLVP1 + NFLOWASSET1` 的 `WL.PATCH`**，也会自动升级补齐 `0x9FA9 DeleteLvp`。
  - 相机补丁导入确认框新增 `NFLOWLVPDEL1` 状态与缺失提示；两处构建器文案同步更新为 `0x9FA0..0x9FA9`。

## 历史版本

- `v5.3.94`（`versionCode = 691`）：新增通过 Z30 `WL.PATCH` `0x9FA9 DeleteLvp` 删除相机实况 `LVP_nnnn.JPG`（手动/自动/备份后弹窗及 5 个入口可选连带删除配对实况）。

- `v5.3.93`（`versionCode = 690`）：辅助构图快捷栏降噪与稳定性收口、功能包管理优化、暗/浅色主题与挖孔屏边距修复、本地即刻 LUT 链路一致性修复。

- `v5.3.92`（`versionCode = 689`）：辅助构图缓存/目录与姿态指导相关修复。
- `v5.3.91`（`versionCode = 688`）：适配 `watermark-v1.4.0`（24 节气 + 20 节日模板推荐）。
- `v5.3.90`（`versionCode = 687`）：智能下载系统第二阶段升级（两阶段测速、连接复用、8s 看门狗）与 `WL.PATCH` 互斥校验。
- `v5.3.89`（`versionCode = 686`）：智能下载系统第一阶段升级（7 节点并行测速、跨线路断点续传）。
- `v5.3.88`（`versionCode = 685`）：P2 安全/隐私/泄漏/缓存与热路径性能加固。
- `v5.3.87`（`versionCode = 684`）：应用内 APK 下载安装、构建器仓库拉取与 P1 安全收口。
- `v5.3.86`（`versionCode = 683`）：R8 JNI 防删、P0 安全稳定性加固与 `WL.PATCH` 两段式流程。
- `v5.3.85`（`versionCode = 682`）：WL 构建器两阶段进度与功能包在线拉取客户端。
- `v5.3.84`（`versionCode = 681`）：修复 WL 构建器跨线程 GIL 死锁与 `DT_SONAME` 问题；清理旧版 `.nflut` 导入入口。
- `v5.3.83`（`versionCode = 680`）：WL 构建器桥接诊断、取消标记与输出弹窗默认值优化。
- `v5.3.69`（`versionCode = 666`）：修复 HyperOS / 夜间模式开关样式与后台守护恢复顺序。

## 使用与免责声明

- 本项目为第三方非商用工具，与尼康公司（Nikon Corporation）无官方关联。
- 下载后请核对 `SHA256SUMS.txt` 与 Release 页面一致再安装。
