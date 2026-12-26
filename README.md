# Nikon Flow - 安卓版（闭源发布） / Nikon Flow Android (Releases Only)

> **本仓库为闭源发布仓库，不包含任何 Android 源代码。**  
> 仅用于发布已封装签名的官方 APK 安装包、校验值（`SHA256SUMS.txt`）与软件说明文档。

## 软件简介

**Nikon Flow** 是一款面向尼康 Z 系列相机（以 **Nikon Z30** 为主要实测机型，兼顾 Z6II / Z6III / Z8 / Z9 / Zf / Z50II / Z5II / ZR 等）的相机伴侣应用：

- **三通道连接与高速传输**：支持 Wi-Fi AP、Wi-Fi STA 与 USB 有线连接，分块高速备份照片与视频。
- **实时取景与远程控制**：LiveView 监看、触摸对焦、拍照、录像、连拍与常用参数控制。
- **灵活色彩跨端桥接**：配合 [Nikon Flow - 灵活色彩（Windows V5）](https://github.com/linxibuyanwu-droid/nikon-flow-flexible-color) 或 [Linux ARM64 服务端](https://github.com/linxibuyanwu-droid/nikon-flow-linux-arm64)，实现 RAW + `.NP3` 显影与自动返图。
- **色彩、水印与实况工具**：支持 `.NP3` / 3D LUT、水印合成、1–5 星 `.xmp` 无损评级、后台 GPS 写入及实况照片导出。
- **WonderLantern Z30 扩展支持**：兼容 Z30 `WL.PATCH` 只读实况扩展协议（`0x9FA0` / `0x9FA2` / `0x9FA1`）与端上构建器。

## 最新版本：`v5.3.90`（`versionCode = 687`）

- **安装包下载**：请前往本仓库右侧 **Releases** 页面下载 `NikonFlow-v5.3.90-release.apk`（`32.11 MB`），或在 App「设置 → 检查更新」通过智能测速选线直接下载并校验安装。
- **配套功能包**：建议在 App「设置 → 功能包管理」在线拉取 `wl-builder-v1.2.10`、`watermark-v1.3.0`、`portrait-v2.1.0`（[nikon-flow-feature-packs](https://github.com/linxibuyanwu-droid/nikon-flow-feature-packs/releases)）。
- **系统要求**：Android 8.0（API 26）及以上，推荐 Android 10–15。
- **SHA-256 校验值**：见 [SHA256SUMS.txt](SHA256SUMS.txt)
  - `8a212ccaaab5671caef852203e7c81b6e92e48ebdc655844b26504bf7c27e747  NikonFlow-v5.3.90-release.apk`

## `v5.3.90` 主要更新（`T-134`）

- **智能下载系统第二阶段升级（软件更新 + 全部现有/未来功能包统一加速）**：
  - **两阶段智能测速**：Stage-1 7 节点全并行 Range 初测（Wi-Fi `512 KB` / 移动 `128 KB`，无前 2 节点早停截断）+ Stage-2 前 2 名普通 `GET` 真实复测（Wi-Fi `1.5 MiB` / 移动 `512 KB`，小文件自动跳过复测），识破 Range 缓存假高速与瞬时突发限速。
  - **优胜连接实时复用**：第二阶段优胜节点通过全部安全校验后直接保留活跃连接与 `1.5 MiB / 512 KB` 已读有效数据移交正式下载，落选连接立即关闭，消除重连掉速。
  - **8 秒阻塞读停滞看门狗**：新增按单次连接绑定的独立看门狗，阻塞读取无数据满 8 秒或用户取消即刻断开唤醒，切换新节点前彻底解除旧看门狗，防误杀新连接；建连超时容灾与低速切线上限解耦。
  - **多因子评分与 3 分钟缓存**：综合持续吞吐量、后半段持续速度、TTFB、速度波动度与按网络指纹隔离的历史真实下载 EWMA；`< 200 KB/s` 不缓存；下载弹窗支持展开查看各节点初测/复测速度详情。
- **WL.PATCH 构建器功能冲突拦截、自动联动与错误原因透传**：
  - 补齐 `focus-lock` vs `battery-percent` 互斥、`level-type-a` 依赖 `focus-lock`、`oversampled-1080p` 依赖 `open-gate` 校验及最新上游 4 项中文名；
  - 勾选互斥项（如「电量百分比」）自动取消「对焦范围锁」并提示，失败弹窗直接展示 Python 真实异常与中文说明。
- **构建与审计**：官方单签名 `v2/v3` 校验通过，权限零增删，单元测试 `317 suites / 1,768 passed / 0 failed / 0 errors / 2 skipped`，`11/11` R8 JNI 防删通过，`forbiddenInApk: []`。

## 历史版本

- `v5.3.89`（`versionCode = 686`）：`T-133` 智能下载系统第一阶段升级，软件更新与全部现有/未来功能包统一接入 7 节点并行测速、动态低速切换与跨线路 HTTP 206 断点续传。
- `v5.3.88`（`versionCode = 685`）：`T-132` P2 安全/隐私/泄漏/缓存与热路径性能加固（`PublicUrlGuard`、单签名完整性校验、地理缓存 TTL、正则预编译等）。
- `v5.3.87`（`versionCode = 684`）：`T-131` + `T-130 Batch 2`，应用内 APK 下载安装、顶部构建器仓库拉取、未连机无损跳转连机、自动清理临时缓存及 P1 安全收口。
- `v5.3.86`（`versionCode = 683`）：`T-130 Batch 1` R8 JNI 防删与 P0 安全稳定性加固、`WL.PATCH` 两段式流程升级。
- `v5.3.85`（`versionCode = 682`）：WL 构建器两阶段进度与 UI 优化（`T-129`），新增功能包在线拉取客户端与就绪状态语义绿高亮。
- `v5.3.84`（`versionCode = 681`）：修复 WL 构建器跨线程 GIL 死锁与 `DT_SONAME` 问题；清理旧版 `.nflut` 导入入口。
- `v5.3.83`（`versionCode = 680`）：WL 构建器桥接诊断、取消标记与输出弹窗默认值优化。
- `v5.3.69`（`versionCode = 666`）：修复 HyperOS / 夜间模式开关样式与后台守护恢复顺序。

## 使用与免责声明

- 本项目为第三方工具，与尼康公司（Nikon Corporation）无官方关联。
- 下载后请核对 `SHA256SUMS.txt` 与 Release 页面一致再安装。
