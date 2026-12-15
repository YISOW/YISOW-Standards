# HarmonyOS 官方设计体系与工程规范（API 26+）

> 官方权威来源：华为开发者联盟 HarmonyOS Design System（HDS）、`@kit.UIDesignKit`、`@kit.ArkUI` API 26（`uiMaterial`）、`@kit.FormKit`、`@kit.AssetStoreKit`、本机 SDK `<DEVECO_SDK_ROOT>/`。  
> 对应子门禁：`<YISOW_TOOLCHAIN_ROOT>/gates/Check-HarmonyOS.ps1`

## 1. 工程前提与响应式断点
- **Stage 模型**：仅限 Stage 模型（禁用老旧 FA 模型）；HDS 核心沉浸视效自 API 23 铺开，API 26 补全 `uiMaterial.ImmersiveMaterial`。
- **响应式 `vp` 断点与安全区（含挖孔全边界铁律）**：按窗口宽度断点（Compact < 600vp / Medium 600–840vp / Expanded ≥ 840vp）与系统避让区（状态栏、挖孔、底部导航条）自适应布局，禁止按特定机型像素写死。计算 `TYPE_CUTOUT` 避让时**严禁只取 `height`/`width`**：顶部必须取 `rect.height > 0 ? (rect.top + rect.height) : 0`、左侧取 `rect.width > 0 ? (rect.left + rect.width) : 0`、底部/右侧按窗口尺寸减 `rect.top`/`rect.left`；沉浸全屏页外层避让区底色必须与内容底色一致，严禁露灰带。
- **地区与设备差异**：`@kit.UIDesignKit` 仅支持中国境内；沉浸光感材质/多窗/取色器主要限定手机与平板，跨端部署须用 `canIUse` 做系统能力判空降级。
- **模拟器边界**：x86 模拟器可测结构、文字与防重叠，但**无法渲染**点光源、按压阴影、双边边缘流光、背景流光与沉浸光感材质，光影效果必须上真机（PXV）验证。

## 2. 官方组件与精确接口规范（`@kit.UIDesignKit` + `@kit.ArkUI`）
- **顶栏导航（`HdsNavigation` / `HdsNavDestination`）**：
  - 标题栏支持 `Mini (56vp)` / `Full (112vp)`；纯浅色列表/首页必须用 `ScrollEffectType.COMMON_BLUR` 并同时配 `originalStyle`（根背景色）+ `scrollEffectStyle`（透明底）；`ScrollEffectType.IMMERSIVE_GRADIENT_BLUR` 仅限顶部带深色海报/横幅图的沉浸详情页，严禁套在浅色列表页；配合 `systemMaterialEffect: { materialType: hdsMaterial.MaterialType.ADAPTIVE, materialLevel: hdsMaterial.MaterialLevel.ADAPTIVE }` 实现滚动模糊联动；
  - **必设 `avoidLayoutSafeArea: true`**，否则浮动标题栏会压住首行内容并拦截点击。
- **底栏页签（`HdsTabs`）**：
  - 多页签应用须以根级 `HdsTabs` 包裹各 Tab 独立 `HdsNavigation`；悬浮页签高度 `56vp`（平铺 `48vp`），每项配 `24vp` `SymbolGlyph` 图标 + 2–4 字短标签；
  - 必须通过 `HdsTabs` + `.barOverlap(true)` + `.barFloatingStyle({ barBottomMargin, gradientMask, systemMaterialEffect: { materialType: ADAPTIVE, materialLevel: ADAPTIVE } })`（禁将 `IMMERSIVE` 与 `ADAPTIVE` 级别混配）+ `HdsTabsController` 实现，禁写死 `barWidth`，滚动列表底部预留避让内边距；**严禁退回实心贴底普通 `Tabs`**。
- **操作栏（`HdsActionBar`）**：
  - `@ComponentV2 struct HdsActionBar` 为 V2 组件，**严禁在 V1 `@Component` 中将 `this.xxxBuilder` `@Builder` 直接传给 `primaryButtonBuilder`**（必崩 `Cannot read property bind of undefined`）。
- **列表、侧栏与辅助组件**：
  - 列表用 `HdsListItem` / `HdsListItemCard` / `ListItemGroup` + `swipeAction`（表意图标、≤ 3–4 项）或长按菜单，禁右侧常驻大块文字按钮；
  - 侧栏 `HdsSideBar` / `HdsSideMenu`，轻反馈 `HdsSnackBar`，取色 `HdsColorPicker`，应用内多窗 `MultiWindowEntryInAPP`。
- **API 26 系统沉浸材质（`uiMaterial.ImmersiveMaterial`）**：
  - V1 通用属性 `.systemMaterial(new uiMaterial.ImmersiveMaterial({ style: uiMaterial.ImmersiveStyle.REGULAR, applyShadow: true, interactive: true }))`（可选 `ULTRA_THIN|THIN|REGULAR|THICK|ULTRA_THICK`、`lightEffect`），系统不支持或关闭光感时自动优雅降级；正文区保持实底可读（`hdsMaterial` / `comp_background_list_card`）。

## 3. 语义色、图标与安全存储
- **系统语义色**：全部界面色值优先使用 `$r('sys.color.*')`（如 `background_secondary`、`comp_background_list_card`、`font_primary`/`font_secondary`/`font_tertiary`、`ohos_id_color_text_primary_activated`），**严禁大面积手写 Hex 色板或 `if-else` 手动切深浅**。
- **矢量图标**：`SymbolGlyph($r('sys.symbol.*'))`，固定图标单位写 `'vp'`，触控热区 `≥ 40vp`。`symbolRegister` 单次最多注册 1 组（≤ 10 个自定义 Symbol）；图标批处理单次上限 500 个（最大并发 10）。
- **凭据安全**：Token/Cookie/密钥统一存入 `@kit.AssetStoreKit`（`asset` 模块），严禁日志打印或明文落盘。

## 4. 服务卡片（`@kit.FormKit`）
- `onAddForm` **严禁** `async/await` 网络请求，必须在 **5 秒内同步返回**本地缓存 `formBindingData.createFormBindingData(...)`，再异步调 `formProvider.updateForm(formId, ...)`；
- `updateDuration` 最小为 `1`（30 分钟）；`FormExtensionAbility` 属独立短生命周期进程，`formId` 与快照须持久化到共享 `Preferences`。

## 5. CLI 构建与真机安装避坑
- `hvigorw` 同步与构建默认加 `--no-daemon`，避免守护进程模式超时。
- `DEVECO_SDK_HOME` 指向 `<DEVECO_STUDIO_ROOT>/sdk`（不要指向 `sdk/default`）。
- `PackageHap` 签名阶段必须配置有效 `JAVA_HOME`（JDK / JBR）并加入 `PATH`，否则报 `spawn java ENOENT`。
- Windows Git Bash 下 `hdc install` 传入绝对路径易被错误拼接，应切换到 HAP 目录用相对路径或改用 PowerShell 执行。
