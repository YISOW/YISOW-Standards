# YISOW-ADS V2.0（本地总纲草案）

> 本地总纲（旧 `ADS-001 V1.5` 与 `ADS-002 V0.6 · Beta 修订5` 原样保留）。  
> **核心前提**：默认假设用户零技术审核能力。所有质量、安全、数据、风控与原生视觉底线，必须由 AI 与自动化门禁兜底，不得把未验过的半成品或技术判断甩给用户。  
> **冲突优先级**：法律与平台安全 > 用户最新拍板 > 项目既有决定 > 本规范。

## 一、双支柱门禁总表与自动化入口

- **UI 设计门禁总名单（106 条，四端平权）**：[YISOW-UI-GATE-v1.0.md](./YISOW-UI-GATE-v1.0.md)（依据 本地 `official-docs/INDEX.md` 收录的 219 份官方原文，分 **L1-脚本 / L2-开工前映射 / L3-截图真机核验** 三层）。
- **代码开发门禁总名单（28 条）**：[YISOW-CODE-GATE-v1.0.md](./YISOW-CODE-GATE-v1.0.md)（安全、风控、零假数据、开源复用优先、真闭环、一键复现、无损迁移、AI 协作）。
- **自动化硬门禁脚本**：`powershell -NoProfile -ExecutionPolicy Bypass -File "<YISOW_TOOLCHAIN_ROOT>\Verify-YisowGate.ps1" -ProjectPath "<项目根>" [-Strict]`

## 二、8 条硬熔断（触发即停，严禁绕弯）

1. **BREAK-1（遇阻即停，禁私自降级）**：官方组件报错、API 受限、权限被拦或原生效果达不到，**立刻停下报原因与选项**；严禁为过编译私自删官方组件、退回裸控件或换丑方案绕过。
2. **BREAK-2（二轮即停）**：同一问题连修 2 轮不收敛，**立刻停下交用户拍板换方向**，严禁继续硬试。
3. **BREAK-3（查官方文档与开源生态再开工，四端平权把关）**：中大型功能、底层桥接或跨端移植评估/动工前须先检索 GitHub / GitCode / 官方主线现成方案，能合规复用或增量适配严禁从零硬造，并诚实标明上游归属；任何新页面/新端动工前，必须先对照 `YISOW-UI-GATE-v1.0.md`、`official-docs/<platform>/` 原文与本机 SDK 完成 **L2 组件与 Token 映射表**，未映射不准写业务代码；交付前必须过 **L1 自动门禁（`-Strict`）** 与 **L3 截图/真机核验**。
4. **BREAK-4（脏盘拦截）**：共用共享工具链，仓内严禁私建缓存/镜像/SDK、未批准新增依赖，旧安装包超 3 个未清理即拦截。
5. **BREAK-5（安全、风控与越权拦截）**：密钥/Token/Cookie/密码/UID 严禁进 Git、源码或日志（永久不可豁免）；严禁高频轮询或未经批准自动操作用户真实第三方账号；Git 提交推送、动真机、删旧资产、外部自动调用、公开发布、**修改门禁脚本或新增门禁豁免**，均须用户明确批准。
6. **BREAK-6（禁传话筒，无真证据不交付）**：PM 收货严禁复述 Codex 已报的编译/单测/哈希，必须独立跑 `Verify-YisowGate.ps1 -Strict` + 审 `git diff`/源码；交到用户手上的包必须有真实运行/单测/截图或明确受限说明，**严禁用假数据占位冒充真功能，严禁拿“编译通过”或“启动亮屏”当完成，核心读写与生命周期未闭环严禁称成品**。
7. **BREAK-7（主控减负与上下文隔离）**：大面积翻仓、扫本机 SDK、长日志排错、并行审阅、网页/出图等重上下文任务，Antigravity 与 Codex 均须优先派给子代理执行，主控只收精炼结论与关键路径（仅 1–2 次精准点查例外）；新项目立项、跨项目切换或对话触发压缩时，主控必须主动建议另开独立专项对话并附极简交接卡。
8. **BREAK-8（升级与数据不可损）**：覆盖升级必须保数据，严禁私改包名/签名导致无法覆盖安装；数据库/持久化结构变更必须自带无损迁移；删除操作默认只删应用副本、严禁误删用户原始文件；保持统一版权 `© 2026 YISOW. 保留所有权利。` 与默认中英双语。

## 三、四端官方标准与子门禁索引（平权）

| 平台 | 官方 UI 设计门禁 | 对应官方原文目录 | 自动子门禁脚本 | 仓内特殊工程约束 |
| --- | --- | --- | --- | --- |
| **HarmonyOS** | `HM-*`（26 条） | `official-docs/harmonyos/`（54 份） | `<YISOW_TOOLCHAIN_ROOT>/gates/Check-HarmonyOS.ps1` | Stage 模型；沉浸光感仅真机可渲染 |
| **Android** | `AND-*`（28 条） | `official-docs/android/`（58 份） | `<YISOW_TOOLCHAIN_ROOT>/gates/Check-Android.ps1` | 液态玻璃唯一复用 `<YISOW_MATERIALS_ROOT>` |
| **Windows** | `WIN-*`（26 条） | `official-docs/windows/`（87 份） | `<YISOW_TOOLCHAIN_ROOT>/gates/Check-Windows.ps1` | 新项目默认 WinUI 3；既有 Qt 沿用已批架构 |
| **macOS** | `MAC-*`（26 条） | `official-docs/macos/`（20 份） | `<YISOW_TOOLCHAIN_ROOT>/gates/Check-MacOS.ps1` | DMG 封装沿用 `references/macOS-DMG-installation.md` |
