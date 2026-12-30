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

- **安装包下载**：请前往本仓库右侧 **Releases** 页面下载 `NikonFlow-v5.3.100-release.apk`（`32.19 MB` / `33,758,773 B`），或在 App「设置 → 使用说明与系统 → 检查更新」通过两阶段智能测速选线直接下载并校验安装。
- **配套功能包**：建议在 App「设置 → 功能包管理」或「从仓库拉取构建器（最新版）」在线拉取 `watermark-v1.4.0` 与 **`wl-builder-v1.2.11`**（[nikon-flow-feature-packs](https://github.com/linxibuyanwu-droid/nikon-flow-feature-packs/releases)）。本仓库及配套公开功能包仓库不分发人像参考照片包与独立云创 `.NP3` 滤镜合集包。
- **系统要求**：Android 8.0（API 26）及以上，推荐 Android 10–15。
- **SHA-256 校验值**：见 [SHA256SUMS.txt](SHA256SUMS.txt)
  - `baabd0d8507f123090464c136fc4a601a983d30462242a8de6e2a33961adf907  NikonFlow-v5.3.100-release.apk`
- **测试说明**：已完成离线构建、`lintVitalRelease`、R8 混淆与官方正式签名 `apksigner verify --print-certs` 校验（exit `0`），权限数保持 **`23`** 项不变；离线回归测试全过（末轮增量回归 `T144` `5/5`、`T016` `3/3`、`T052` `8/8`、`T090` `5/5`、`T137` `2/2` 共 `23/23` 全过）；**本版本尚未连接 Android 真机实测**。
- **配套补丁说明**：无需改动相机 `WL.PATCH` 或 `wl-builder-v1.2.11`（沿用支持 `0x9FA9 DeleteLvp` 的版本即可）。

## `v5.3.100` 主要更新

- **取景参考图按钮对调、方形化与新手势**：移除右上角 `× 取消参考图`；左下角放 `↻` 旋转按钮，右下角放 `46×46dp` 圆角方框 `长按 / 原图`（长按 `260ms` 看原图、上下拖调透明度 `1%–100%` + 每 `5%` 震动、左滑 `≥44dp` 取消姿势引导）。
- **`[ 简洁 | 完全 ]` 多皮肤配色优化**：保护分段开关与简洁 6 格面板免受纯白底/红字压粉底污染，保证 **WCAG AA ≥ 4.5:1** 可读对比度，加粗 `＋` 与 `编辑`。
- **`灵活色彩` 滚动防抖、`sdk33` 同源 LUT 覆盖与 `.NP3` 内容去重**：修复 `updateSearchDock` 隐藏/重显无限抖动（加溢出判定、高阈值与 `380ms` 冷却）；按文件 SHA-256 去重并保留丰富元数据、阻止同目录重复导入；支持原始 `.NP3` 字节直算 SHA-256 与规范化名称匹配覆盖同源 `33³` LUT；统一 `灵活色彩` RAW 预览至 16-bit LibRaw。
- **排除实况照片进入滤镜页**：在 `FilterActivity` 入口（含后台扫描剔除）、`+` 导入及图库/预览入口自动排除不支持 LUT / 灵活色彩的实况照片。
- **竖直照片卡片完整展示 & 预览后返回原列表与滚动位置**：改用 `FIT_CENTER` 并为双列竖图增高卡片至 `1.18× width`（上限 `280dp`）；`NavStack` 记忆 `scrollY`，预览页左下角 **`返回列表`** 与返回键均直达原目录与滚动位置。

## 历史版本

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
