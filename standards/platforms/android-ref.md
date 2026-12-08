# Android 官方设计体系与工程规范（Jetpack Compose Material 3）

> 官方权威来源：`developer.android.com` Jetpack Compose Material 3、Dynamic Color、Adaptive Layouts（`WindowSizeClass` / `NavigationSuiteScaffold`）、Edge-to-Edge & WindowInsets、Predictive Back。  
> 对应子门禁：`<YISOW_TOOLCHAIN_ROOT>/gates/Check-Android.ps1`

## 1. Material 3 主题与色彩体系
- 使用 `androidx.compose.material3`（`MaterialTheme.colorScheme`、`MaterialTheme.typography`），**严禁混用已废弃 Material 2**（`androidx.compose.material.*`，仅图标库 `material.icons` 除外）。
- API 31+（Android 12+）优先支持动态取色：`dynamicLightColorScheme(context)` / `dynamicDarkColorScheme(context)`，并在 `isSystemInDarkTheme()` 下提供完整 Light/Dark 回退。
- 界面控件与文字颜色统一从 `MaterialTheme.colorScheme.*` 取值，禁止在业务页面大面积硬编码 `Color(0xFF...)`。

## 2. 自适应布局与导航结构
- **窗口尺寸分级（`WindowSizeClass`）**：通过 `currentWindowAdaptiveInfo().windowSizeClass`（`androidx.compose.material3.adaptive`）区分 Compact / Medium / Expanded 断点。
- **自适应导航（`NavigationSuiteScaffold`）**：引入 `androidx.compose.material3:material3-adaptive-navigation-suite`，随屏幕尺寸自动在底部 `NavigationBar`、侧边 `NavigationRail` 或永久抽屉间切换；双栏内容优先用 `ListDetailPaneScaffold`。
- **结构与反馈控件**：顶栏用 `TopAppBar` / `MediumTopAppBar` / `LargeTopAppBar`；底部弹层用 M3 `ModalBottomSheet`（原生支持系统预测性返回 **Predictive Back** 缩放预览手势）。

## 3. Edge-to-Edge 与 WindowInsets
- `Activity.onCreate()` 在 `setContent` 前调用 `enableEdgeToEdge()`，自动处理状态栏与三键/手势导航栏透明与极性对比。
- `AndroidManifest.xml` 对应 Activity 配置 `android:windowSoftInputMode="adjustResize"`，确保软键盘避让。
- 使用 M3 `Scaffold` 时必须把 `innerPadding` 传给滚动列表/内容容器；自定义容器须显式使用 `WindowInsets`（`systemBars`、`statusBars`、`navigationBars`、`displayCutout`、`ime`），避免内容被挖孔或手势条遮挡。

## 4. 液态玻璃与工程底线
- **液态玻璃**：启用时**唯一复用本机 `<YISOW_MATERIALS_ROOT>`**；**严禁引入已否决第三方库**（`chrisbanes.haze`、`AndroidLiquidGlass`、`kyant`），仅独立对比 Demo（`glass-benchmark-demo`）除外。
- **升级与持久化**：严禁私改 `applicationId` 或签名配置；Room / SQLite 表结构变更必须附带无损 `Migration`。
