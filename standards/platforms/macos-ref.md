# macOS 官方设计体系与工程规范（Apple HIG + SwiftUI）

> 官方权威来源：`developer.apple.com` Apple Human Interface Guidelines（HIG）、SwiftUI Materials、SF Symbols、`NavigationSplitView`、`Settings`/`CommandGroup`、Adopting Liquid Glass（macOS 26）。  
> 对应子门禁：`<YISOW_TOOLCHAIN_ROOT>/gates/Check-MacOS.ps1`

## 1. 语义色与 SF Symbols
- **语义色**：统一使用 `.primary`、`.secondary`、`.accentColor`、`Color(nsColor: .windowBackgroundColor)` 等系统语义色，自动适配浅色、深色与辅助功能高对比度，禁止大面积硬编码 `Color(red:)` / Hex。
- **图标（SF Symbols）**：使用 `Image(systemName:)` / `Label(..., systemImage:)`，与 San Francisco 字体基线对齐并按需使用渲染模式（Monochrome / Hierarchical / Palette / Multicolor）。

## 2. 原生桌面导航与桌面习惯
- **多栏布局**：使用 `NavigationSplitView` + `.listStyle(.sidebar)` + 原生 `.toolbar`，空状态优先使用 `ContentUnavailableView`。
- **macOS 桌面场景**：设置页使用原生 `Settings { ... }` 场景（自动绑定 `Cmd+,` 菜单入口），菜单栏扩展使用 `.commands { CommandGroup(...) }`，保持标准 macOS 快捷键与窗口行为。

## 3. 系统材质与 Liquid Glass 规范
- 优先依赖标准 SwiftUI 控件自动继承系统 Liquid Glass / Vibrancy 质感；自定义表面使用 `.ultraThinMaterial` / `.thinMaterial` / `.regularMaterial` 或 `.glassEffect()`。
- **HIG 硬警告：严禁 Glass-on-Glass（玻璃叠玻璃）**，不要把多个玻璃层直接嵌套叠加，玻璃材质仅用于控件、导航与外层容器，以免破坏可读性。
- **macOS 尺寸与同心圆几何**：Mini/Small/Medium 控件保持圆角矩形体系，Large/X-Large 控件可采用胶囊形态；嵌套容器圆角须与外边距保持同心圆比例。

## 4. 打包与分发
- DMG 打包与展示遵循仓内既有 `references/macOS-DMG-installation.md` 批准要求。
