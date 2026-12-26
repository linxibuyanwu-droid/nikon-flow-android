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

## 最新版本：`v5.3.86`（`versionCode = 683`）

- **安装包下载**：请前往本仓库右侧 **Releases** 页面下载 `NikonFlow-v5.3.86-release.apk`（32.07 MB）。
- **配套功能包**：建议在设置中在线拉取或导入 `wl-builder-v1.2.9`（[nikon-flow-feature-packs](https://github.com/linxibuyanwu-droid/nikon-flow-feature-packs/releases/tag/wl-builder-v1.2.9)）。
- **系统要求**：Android 8.0（API 26）及以上，推荐 Android 10–15。
- **SHA-256 校验值**：见 [SHA256SUMS.txt](SHA256SUMS.txt)
  - `f3d42a20b6738f4d354c1f85f87047ae26ab714c1d0c1560b845f093d5e64a0c  NikonFlow-v5.3.86-release.apk`

## `v5.3.86` 主要更新

- **Release R8 JNI 防删与 P0 安全稳定性加固**（`T-130 Batch 1`）：
  - 补齐 ONNX Runtime / MediaPipe / 自研 JNI R8 保留规则（`11/11` 防删门禁通过），恢复 Release 正式包人像与 AI 推理能力。
  - 加固 `FilterStore` 路径穿越拦截、`AppBackupManager` 敏感配置白名单导出与 `WonderLanternUpstreamClient` HTTPS 优先及 ZipSlip/体积上限校验。
  - 修复未装包提前退出 NPE、24–45MP 大图主线程解码 OOM、Android 14/15 前台服务启动/停止契约与锁残留；取消开启 VPN 强杀进程；新增未捕获崩溃同步脱敏落盘。
- **WL 构建器 `WL.PATCH` 稳定性与两段式流程升级**（配套 `wl_builder v1.2.9`）：
  - 修复二次构建崩溃与 `libkeystone.so` 无害 stderr 误报红警，新增进程级 Python JNI 互斥锁与构建单飞锁。
  - 统一「步骤 1/2 构建基础 `WL.PATCH` → 步骤 2/2 刷入本地 `nikonflow-lvp-bridge` 补丁 → 二级弹窗推送相机或保存本地」两段式流程，实时汇报汇编进度并支持汇编缓存提速。
- **构建与审计**：官方签名 `v2/v3` 校验通过，单元测试 `1715 passed / 0 failed / 0 errors / 2 skipped`，`forbiddenInApk: []`。

## 历史版本

- `v5.3.85`（`versionCode = 682`）：WL 构建器两阶段进度与 UI 优化（`T-129`），新增功能包在线拉取客户端（`FeaturePackStoreClient`）与就绪状态语义绿高亮。
- `v5.3.84`（`versionCode = 681`）：修复 WL 构建器跨线程 GIL 死锁与 `DT_SONAME` 问题；清理旧版 `.nflut` 导入入口。
- `v5.3.83`（`versionCode = 680`）：WL 构建器桥接诊断、取消标记与输出弹窗默认值优化。
- `v5.3.69`（`versionCode = 666`）：修复 HyperOS / 夜间模式开关样式与后台守护恢复顺序。

## 使用与免责声明

- 本项目为第三方工具，与尼康公司（Nikon Corporation）无官方关联。
- 下载后请核对 `SHA256SUMS.txt` 与 Release 页面一致再安装。
