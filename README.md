# Nikon Flow - 安卓版（闭源发布） / Nikon Flow Android (Releases Only)

> **本仓库为闭源发布仓库，不包含任何 Android 源代码。**  
> 仅用于发布已封装签名的官方 APK 安装包、校验值（`SHA256SUMS.txt`）与软件说明文档。

## 软件简介

**Nikon Flow** 是一款面向尼康 Z 系列相机（以 **Nikon Z30** 为主要实测机型，兼顾 Z6II / Z6III / Z8 / Z9 / Zf / Z50II / Z5II / ZR 等）的相机伴侣应用：

- **三通道连接与高速传输**：支持 Wi-Fi AP、Wi-Fi STA 与 USB 有线连接，分块高速备份照片与视频。
- **实时取景与远程控制**：LiveView 监看、触摸对焦、拍照、录像、连拍与常用参数控制。
- **灵活色彩跨端桥接**：配合 [Nikon Flow - 灵活色彩（Windows V5）](https://github.com/linxibuyanwu-droid/nikon-flow-flexible-color) 或 [Linux ARM64 服务端](https://github.com/linxibuyanwu-droid/nikon-flow-linux-arm64)，实现 RAW + 原 `.NP3` 官方 SDK 显影与自动返图。
- **色彩、水印与实况工具**：支持 `.NP3` / 3D LUT 即刻预览（内置 11 款 `33³` 同源 LUT 与非商用白盒 `65³→33³` 引擎）、水印合成、1–5 星 `.xmp` 无损评级、后台 GPS 写入及实况照片导出。
- **WonderLantern Z30 扩展支持**：兼容 Z30 `WL.PATCH` 只读实况扩展协议（`0x9FA0` / `0x9FA2` / `0x9FA1`）与端上构建器（基于 [WonderLantern/wonder-lantern-z30](https://github.com/WonderLantern/wonder-lantern-z30)，遵循上游 MIT / MIT-NC 非商用 / Community License 许可）。

## 最新版本：`v5.3.93`（`versionCode = 690`）

- **安装包下载**：请前往本仓库右侧 **Releases** 页面下载 `NikonFlow-v5.3.93-release.apk`（`32.14 MB` / `33,705,657 B`），或在 App「设置 → 检查更新」通过智能测速选线直接下载并校验安装。
- **配套功能包**：建议在 App「设置 → 功能包管理」在线拉取已公开发布的功能包 `watermark-v1.4.0` 与 `wl-builder-v1.2.10`（[nikon-flow-feature-packs](https://github.com/linxibuyanwu-droid/nikon-flow-feature-packs/releases)）。本仓库及配套公开功能包仓库不分发人像参考照片包与独立云创 `.NP3` 滤镜合集包。
- **系统要求**：Android 8.0（API 26）及以上，推荐 Android 10–15。
- **SHA-256 校验值**：见 [SHA256SUMS.txt](SHA256SUMS.txt)
  - `b033bfb497ea68c412f455bdc4c69edb30262105ba5529f181c8ae79390589ea  NikonFlow-v5.3.93-release.apk`
- **测试说明**：已完成离线构建、单元测试（`323 suites / 1,801 passed / 0 failed / 0 errors / 2 skipped`）、`lintVitalRelease`、官方单签名 `v2/v3` 与 `11/11` R8 JNI 防删核验；**本版本尚未连接 Android 真机实测**（HyperOS 深浅色、字体缩放、挖孔横屏、语音/姿态识别精度、帧率与功耗待真机验证）。

## `v5.3.93` 主要更新

- **辅助构图界面降噪与稳定性收口**：
  - 顶部快捷栏恢复宽敞的 **4 按钮布局**（`＋ 本地照片` / `小红书 / 在线` / `管理` / `关叠加`）；「实时指导与推荐」收口至右上角 `⋮ 更多` 菜单。
  - 修复 `>1400px` 降采样参考图骨骼缓存尺寸失配；`catalog.json` 异常时独立兜底不隐藏用户 `pose_imports/`；修正缺包空态弹窗条件与透明度刻度排版；清理隐藏死分支并加固弹窗销毁防 `WindowLeaked`。
  - 将 `PoseCoach` 推理拆至独立单线程后台执行器，停止时清理静态状态并加固语音枚举判空。
- **功能包管理与设置页体验优化**：
  - 保留未来功能包 ID 自动发现能力，同时在展示层对当前版本不支持的新包标注「需升级 App」并在下载前 fail-fast 拦截，避免浪费流量。
  - 功能包体积统计移至后台线程并按目录时间戳缓存，减少 `onResume()` 卡顿；替换旧版 `ProgressDialog`；修复布局回调重入与 `WL 构建器` 说明文案。
- **主题、挖孔屏、更新弹窗与健壮性**：
  - 辅助构图、在线姿势与设置页统一接入暗/浅色主题色与系统栏图标极性；修复横屏监看挖孔屏左右安全留白。
  - 更新弹窗 SHA-256 改为紧凑显示（`前 10…后 8` + 点击复制完整校验值）并加固生命周期销毁清理；主页顶栏按钮扩大至 `48dp` 并补齐无障碍描述；`MotionEditExporter` 增强视频时长异常提示。
- **本地即刻 LUT 与远端 SDK 渲染链路一致性**：
  - 修复 `FlexibleColorEngine.applyToBitmap()` 3 参重载、`NativeRawDecoder.decodeAndApplyFlexible()` 与 `LivePhotoRecipeStore` 绕过 `SdkLutRuntime` 的问题，并明确预览文案区分「本地即刻预览」与「发送电脑传原 `.NP3` 走官方 SDK」。

## 历史版本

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
