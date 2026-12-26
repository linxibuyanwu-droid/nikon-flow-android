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

## 最新版本：`v5.3.89`（`versionCode = 686`）

- **安装包下载**：请前往本仓库右侧 **Releases** 页面下载 `NikonFlow-v5.3.89-release.apk`（32.10 MB），或在 App「设置 → 检查更新」直接智能测速下载并校验安装。
- **配套功能包**：建议配合 `wl-builder-v1.2.10`（[nikon-flow-feature-packs](https://github.com/linxibuyanwu-droid/nikon-flow-feature-packs/releases/tag/wl-builder-v1.2.10)）与 `watermark-v1.3.0`。
- **系统要求**：Android 8.0（API 26）及以上，推荐 Android 10–15。
- **SHA-256 校验值**：见 [SHA256SUMS.txt](SHA256SUMS.txt)
  - `952e3458f71e1289d4564a7ee400d9ec8e58c801a8f7a311495864ae284925fb  NikonFlow-v5.3.89-release.apk`

## `v5.3.89` 主要更新（`T-133`）

- **Android 端智能下载系统升级**：
  - 软件在线更新（`.apk`）与功能包在线商店（所有当前及未来 `.nflowpack` 功能包与更新）统一接入 `com.nikonflow.app.download` 智能下载引擎；
  - 7 节点并行 HTTP Range 真实数据测速（`<= 3 秒`，Wi-Fi 最多 `256 KB` / 移动网络 `96 KB`），支持早停收敛、立即释放其余连接及全失败回退；
  - 下载过程 4 秒滑动窗口速度监控，持续低速（`< 200 KB/s` 满 8 秒）或异常时自动评估切换更快线路（单次最多 3 次），支持 10 分钟优选缓存、5 分钟失败冷却及网络切换自动清缓存；
  - 支持跨线路 `HTTP 206` + `Content-Range` 严格校验断点续传（`200` / 范围不匹配 / `416` 安全重置）与完整文件 `SHA-256` 重校验；
  - 统一升级下载进度弹窗（实时显示节点、速度、进度与预计剩余时间）并新增「设置 → 软件更新与加速线路」手动选线与重新测速入口。
- **构建与审计**：官方单签名 `v2/v3` 校验通过，权限零增删，单元测试 `315 suites / 1,747 passed / 0 failed / 0 errors / 2 skipped`，`11/11` R8 JNI 防删通过，5 个核心锁定文件零变动。

## 历史版本

- `v5.3.88`（`versionCode = 685`）：`T-132` P2 安全、隐私、泄漏、缓存与热路径性能加固（`PublicUrlGuard`、单签名校验、地理缓存 TTL、日志正则预编译与缓冲写盘）。
- `v5.3.87`（`versionCode = 684`）：`T-131` + `T-130 Batch 2`，应用内 APK 下载安装、顶部构建器仓库拉取、未连机无损跳转连机、自动清理临时缓存及 P1 安全收口。
- `v5.3.86`（`versionCode = 683`）：`T-130 Batch 1` R8 JNI 防删与 P0 安全稳定性加固、`WL.PATCH` 两段式流程升级。
- `v5.3.85`（`versionCode = 682`）：WL 构建器两阶段进度与 UI 优化（`T-129`），新增功能包在线拉取客户端（`FeaturePackStoreClient`）与就绪状态语义绿高亮。
- `v5.3.84`（`versionCode = 681`）：修复 WL 构建器跨线程 GIL 死锁与 `DT_SONAME` 问题；清理旧版 `.nflut` 导入入口。
- `v5.3.83`（`versionCode = 680`）：WL 构建器桥接诊断、取消标记与输出弹窗默认值优化。
- `v5.3.69`（`versionCode = 666`）：修复 HyperOS / 夜间模式开关样式与后台守护恢复顺序。

## 使用与免责声明

- 本项目为第三方工具，与尼康公司（Nikon Corporation）无官方关联。
- 下载后请核对 `SHA256SUMS.txt` 与 Release 页面一致再安装。
