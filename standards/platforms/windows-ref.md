# Windows 官方设计体系与工程规范（WinUI 3 + Fluent Design）

> 官方权威来源：`learn.microsoft.com` Windows App SDK、WinUI 3、Fluent Design System（Mica、Acrylic、`ThemeResource`、`NavigationView`、`AppWindow.TitleBar`、`ContentDialog`、`InfoBar`）。  
> 对应子门禁：`<YISOW_TOOLCHAIN_ROOT>/gates/Check-Windows.ps1`

## 1. 技术栈与背景材质（Mica / Acrylic）
- 新建 Windows 应用默认采用 **WinUI 3 + Windows App SDK**；既有已批准 Qt 架构项目沿用既有架构并保留工程安全门禁。
- **窗口背景材质（`Window.SystemBackdrop`）**：
  - 主窗口默认使用 **`MicaBackdrop`**（随桌面壁纸与主题变化的不透明动态材质）；
  - 浮层、侧边面板、菜单与瞬态表面使用 **`DesktopAcrylicBackdrop`** 或 `{ThemeResource AcrylicInAppFillColorDefaultBrush}`。
- **官方常见坑（严禁遮挡 Backdrop）**：**严禁**在根 `Window`、`Page` 或顶级 `Grid` 上写死不透明纯色 `Background="White"` / `"Black"` / `"#FF..."`，否则会完全盖住 Mica/Acrylic；页面背景保持透明，层次容器与卡片使用 `{ThemeResource LayerFillColorDefaultBrush}` 或 `{ThemeResource CardBackgroundFillColorDefaultBrush}`。

## 2. ThemeResource 语义资源
- 颜色、文本层级、边框全部使用 **`{ThemeResource ...}`** 语义画刷（如 `ApplicationPageBackgroundThemeBrush`、`LayerFillColorDefaultBrush`、`TextFillColorPrimaryBrush`、`TextFillColorSecondaryBrush`）及系统字阶样式（`SubtitleTextBlockStyle`、`BodyTextBlockStyle`），自动响应浅色/深色/高对比度系统主题，禁止硬编码 Hex 色值。

## 3. 窗口标题栏、导航与反馈控件
- **自定义标题栏（`AppWindow.TitleBar`）**：先检测 `AppWindowTitleBar.IsCustomizationSupported()`，再设置 `ExtendsContentIntoTitleBar = true` 并将系统标题栏按钮背景设为透明（`Microsoft.UI.Colors.Transparent`），配合 `Window.SetTitleBar()` 指定拖拽区；
- **主导航**：采用 `NavigationView`（桌面默认 `PaneDisplayMode="Left"`，≤ 5 个平级项可选 `Top`）+ `CommandBar`；
- **弹窗与内联反馈**：模态确认用 `ContentDialog`（WinUI 3 **必须设置 `XamlRoot = this.Content.XamlRoot`**）；非阻塞内联提示优先用 `InfoBar`（`Success` / `Warning` / `Error` / `Informational`）。

## 4. 工程与安装包底线
- 启用 `PerMonitorV2` 高 DPI 感知；普通桌面应用以标准权限运行（`asInvoker`，**禁用 `requireAdministrator`**）；安装包优先 Inno Setup，保证覆盖升级无损保留用户数据。
