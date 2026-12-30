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

## 最新版本：`v5.3.100`（`versionCode = 697`）

- **安装包下载**：请前往本仓库右侧 **Releases** 页面下载 `NikonFlow-v5.3.100-release.apk`（`32.21 MB` / `33,774,270 B`），或在 App「设置 → 使用说明与系统 → 检查更新」通过两阶段智能测速选线直接下载并校验安装。
- **配套功能包**：建议在 App「设置 → 功能包管理」或「从仓库拉取构建器（最新版）」在线拉取 `watermark-v1.4.0` 与 **`wl-builder-v1.2.11`**（[nikon-flow-feature-packs](https://github.com/linxibuyanwu-droid/nikon-flow-feature-packs/releases)）。本仓库及配套公开功能包仓库不分发人像参考照片包与独立云创 `.NP3` 滤镜合集包。
- **系统要求**：Android 8.0（API 26）及以上，推荐 Android 10–15。
- **SHA-256 校验值**：见 [SHA256SUMS.txt](SHA256SUMS.txt)
  - `baabd0d8507f123090464c136fc4a601a983d30462242a8de6e2a33961adf907  NikonFlow-v5.3.100-release.apk`
- **测试说明**：已完成离线构建、`lintVitalRelease`、R8 混淆与官方正式签名 `apksigner verify --print-certs` 校验（exit `0`），权限数保持 **`23`** 项不变；22 套单测 **`116 / 116` 全过**（含 `T145` / `T146` / `T147` / `T148` 与 `BackupDeletePolicyTest` / `T100` / `T139` / `T124`）；**本版本尚未连接 Android 真机实测**。
- **配套补丁说明**：无需改动相机 `WL.PATCH` 或 `wl-builder-v1.2.11`（沿用支持 `0x9FA9 DeleteLvp` 的版本即可）。

## `v5.3.100` 主要更新

- **界面与滤镜优化（T-145）**：相机页多巴胺 `MaterialCardView` 统一去阴影（`elevation = 0`）；修复简洁监看面板暗黑直角底框，改用圆角同色系底色板；在「灵活色彩」新增「☁ 同步云创」按需 HTTPS 在线拉取 `.NP3`（严格白名单、禁重定向、SHA-256 校验，安装包零内置 `.NP3`），自动匹配同源 `3D LUT 33³` 覆盖预览与 16-bit RAW 显影；悬浮搜索按钮覆盖「滤镜目录」并精简为单个圆形放大镜。
- **实时取景与传输体验（T-146）**：顶栏延迟数值切换为具体实时 `FPS`；新增无线卡顿提醒弹窗（「降低画质」/「切换网络」+「不再提醒」+「确认应用」）；新增 `VGA 温和压缩 / 均衡` 与 6 档快捷画质预设；启动或返回监看时暂停后台传输并保留任务与断点，离开或停止取景后自动续传。
- **简洁监看面板交互升级（T-147）**：补齐随上下滑动方向的阻尼位移、轻弹回正与数值滚动淡入淡出过渡动画；增大 `[ 简洁 | 完全 ]` 分段标签页（`36dp × min 58dp`）与工具栏高度（`46dp`）；竖屏 2 行模式面板下移并与单格高度重新平衡；编辑页支持扩展为 **`6–9` 格（`3×3`）**（新增「＋ 添加格子」与行内「×」移除）。
- **防误删安全修复（T-148）**：`BackupDeletePolicy.formatAllowed` 严格排除 `LVP_nnnn.JPG` 及虚拟句柄；`queueBackupDelete` / `scheduleBackupDelete` 关闭时静默返回并双重拦截实况 `LVP`；视频转实况自动清理严格遵守全局「备份后删除」开关与策略。

## 历史版本

- `v5.3.99`（`versionCode = 696`）：取景参考图按钮对调、方形化与长按/调透明/左滑取消手势；`[ 简洁 | 完全 ]` 多皮肤对比度保护；`灵活色彩` 防抖、`sdk33` 同源 LUT 覆盖与 `.NP3` 内容去重；排除实况照片进入滤镜页；竖图完整展示与预览返回原目录滚动位置。
- `v5.3.98`（`versionCode = 695`）：构图预览弹窗修复与双入口取消应用；`2×3` 简洁 6 格监看模式（单次上下滑动 + 震动 + 平板常驻白平衡小卡）；一体化白平衡弹窗（预设 / 手动色温 K / 坐标轴拖动震动）；双模式编辑与排序页。
- `v5.3.97`（`versionCode = 694`）：修复「检查更新」误分组 Bug 并置顶至「使用说明与系统」；4 级增大红点更新引导；重构更新/历史/线路弹窗质感与防裁切。
- `v5.3.96`（`versionCode = 693`）：相机资源写入分块进度升级（`1/11` / `1/16` / MB/s）与严格扩展名多选文件选择器（`.yf4` / `.cube` / `.np3`）。
- `v5.3.95`（`versionCode = 692`）：补齐外部 `WL.PATCH` 自动升级检测 `NFLOWLVPDEL1` 与确认框提示，文案更新为 `0x9FA0..0x9FA9`。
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

## 致谢上游项目

感谢以下开源项目与创作者：

- [WonderLantern/wonder-lantern-z30](https://github.com/WonderLantern/wonder-lantern-z30) & [WonderLantern/WonderLantern-z6](https://github.com/WonderLantern/WonderLantern-z6)（Z30 固件扩展生态、构建器、自定义快门音与 `.YF4` 格式契约；MIT / MIT-NC / Community License）
- [Miku-Z/z30-direct-isp-tool](https://github.com/Miku-Z/z30-direct-isp-tool)（EXPEED 6 Direct-ISP 转换引擎与离线灵活色彩白盒引擎；MIT-NC）
- [LibRaw/LibRaw](https://github.com/LibRaw/LibRaw)（RAW 解码）、[keystone-engine/keystone](https://github.com/keystone-engine/keystone)（GPL-2.0，端上 `WL.PATCH` 汇编）
- [opencv/opencv_zoo](https://github.com/opencv/opencv_zoo)（PP-HumanSeg，Apache-2.0）、[google-ai-edge/mediapipe](https://github.com/google-ai-edge/mediapipe)（Apache-2.0）、[microsoft/onnxruntime](https://github.com/microsoft/onnxruntime)（MIT）
- [copicseal/copicseal](https://github.com/copicseal/copicseal)（Apache-2.0）、[printlin/OnlineImageWatermark](https://github.com/printlin/OnlineImageWatermark)（MIT）、[tabler/tabler-icons](https://github.com/tabler/tabler-icons)（MIT）（水印模板与矢量图标）
- [OpenShot/openshot-qt](https://github.com/OpenShot/openshot-qt/tree/develop/src/colors)（freshLUTs，CC0）、[t0saki/lumix-original-looks](https://github.com/t0saki/lumix-original-looks)（MIT）
- [zxing/zxing](https://github.com/zxing/zxing)（Apache-2.0）、[BigBadaboom/androidsvg](https://github.com/BigBadaboom/androidsvg)（Apache-2.0）

## 使用与免责声明

- 本项目为第三方非商用工具，与尼康公司（Nikon Corporation）无官方关联。
- 下载后请核对 `SHA256SUMS.txt` 与 Release 页面一致再安装。
