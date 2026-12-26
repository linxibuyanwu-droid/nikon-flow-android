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

## 最新版本：`v5.3.88`（`versionCode = 685`）

- **安装包下载**：请前往本仓库右侧 **Releases** 页面下载 `NikonFlow-v5.3.88-release.apk`（32.09 MB），或在 App「设置 → 检查更新」直接下载并校验安装。
- **配套功能包**：建议配合 `wl-builder-v1.2.10`（[nikon-flow-feature-packs](https://github.com/linxibuyanwu-droid/nikon-flow-feature-packs/releases/tag/wl-builder-v1.2.10)）与 `watermark-v1.2.0`。
- **系统要求**：Android 8.0（API 26）及以上，推荐 Android 10–15。
- **SHA-256 校验值**：见 [SHA256SUMS.txt](SHA256SUMS.txt)
  - `3bc08a9521f6edb80104acc0e024a20a38e86ee58cfaa1879f0cf4d091b8b34e  NikonFlow-v5.3.88-release.apk`

## `v5.3.88` 主要更新（`T-132`）

- **安全与隐私加固**：
  - 新增公网 HTTPS SSRF 校验与逐跳安全重定向工具（`PublicUrlGuard`），统一接入自定义在线滤镜目录与在线水印模板导入；
  - `ReleaseIntegrity` 强化单签名完整性校验，拒绝多签名与异常证书；
  - `LocationAddressResolver` 地理位置缓存增加 7 天 TTL、64 条上限与清空接口；
  - 消除 5 处直调 `android.util.Log`，统一纳入 `AppLogger` 脱敏链路。
- **临时缓存、泄漏与性能治理**：
  - 修复 `FilterActivity` 退出未导出时的临时照片副本泄漏；
  - `WonderLanternBuilderRuntime` 制品缓存支持 `SHA-256` 去重复用与 `index.json` 原子写盘；
  - 修复 `WatermarkEngine` 持有非 Application `Resources` 与 `ImmediateNotice` 销毁兜底及 API 30+ `WindowInsets` 适配；
  - `ReleaseLogPrivacy` 预编译热路径正则，`AppLogger` 单线程复用 `BufferedWriter` 降低高频日志开销。
- **构建与审计**：官方单签名 `v2/v3` 校验通过，权限零增删，单元测试 `314 suites / 1,737 passed / 0 failed / 0 errors / 2 skipped`，`11/11` R8 JNI 防删通过，`forbiddenInApk: []`。

## 历史版本

- `v5.3.87`（`versionCode = 684`）：`T-131` + `T-130 Batch 2`，应用内 APK 下载安装、顶部构建器仓库拉取、未连机无损跳转连机、自动清理临时缓存及 P1 安全收口。
- `v5.3.86`（`versionCode = 683`）：`T-130 Batch 1` R8 JNI 防删与 P0 安全稳定性加固、`WL.PATCH` 两段式流程升级。
- `v5.3.85`（`versionCode = 682`）：WL 构建器两阶段进度与 UI 优化（`T-129`），新增功能包在线拉取客户端（`FeaturePackStoreClient`）与就绪状态语义绿高亮。
- `v5.3.84`（`versionCode = 681`）：修复 WL 构建器跨线程 GIL 死锁与 `DT_SONAME` 问题；清理旧版 `.nflut` 导入入口。
- `v5.3.83`（`versionCode = 680`）：WL 构建器桥接诊断、取消标记与输出弹窗默认值优化。
- `v5.3.69`（`versionCode = 666`）：修复 HyperOS / 夜间模式开关样式与后台守护恢复顺序。

## 使用与免责声明

- 本项目为第三方工具，与尼康公司（Nikon Corporation）无官方关联。
- 下载后请核对 `SHA256SUMS.txt` 与 Release 页面一致再安装。
