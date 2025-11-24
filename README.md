# Avalonia UI 控件库详细分析报告

本仓库包含对三大Avalonia UI控件库的深入分析，为开发者提供完整的控件使用指南和样式系统参考。

## 📚 分析报告概览

| 控件库 | 控件数量 | 设计理念 | 报告文件 |
|--------|----------|----------|----------|
| **Semi.Avalonia** | 64个控件 | Semi Design 系统 | [Semi.Avalonia_控件详细样式分析报告.md](./Semi.Avalonia_控件详细样式分析报告.md) |
| **Material.Avalonia** | 77个控件 (13自定义+64标准) | Material Design 原则 | [Material.Avalonia_控件详细样式分析报告.md](./Material.Avalonia_控件详细样式分析报告.md) |
| **Ursa.Avalonia** | 59个控件 (100%自定义) | 企业级业务场景 | [Ursa.Avalonia_控件详细样式分析报告.md](./Ursa.Avalonia_控件详细样式分析报告.md) |

## 🚀 快速开始

### 1. 环境要求

- **.NET**: 6.0 或更高版本
- **Avalonia**: 11.0 或更高版本
- **IDE**: Visual Studio 2022, Visual Studio Code, 或 JetBrains Rider

### 2. 安装控件库

#### Semi.Avalonia

```bash
dotnet add package Semi.Avalonia
```

```xml
<!-- 在 App.axaml 中引用 -->
<Application xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:semi="https://irihi.tech/semi">
    <Application.Styles>
        <semi:SemiTheme Locale="zh-CN" />
        <semi:SemiPopupAnimations />
        <semi:ColorPickerSemiTheme />
        <semi:DataGridSemiTheme />
        <semi:TreeDataGridSemiTheme />
    </Application.Styles>
</Application>
```

#### Material.Avalonia

```bash
dotnet add package Material.Avalonia
# 可选：图标支持
dotnet add package Material.Icons.Avalonia
```

```xml
<!-- 在 App.axaml 中引用 -->
<Application xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:themes="clr-namespace:Material.Styles.Themes;assembly=Material.Styles"
             xmlns:avalonia="clr-namespace:Material.Icons.Avalonia;assembly=Material.Icons.Avalonia">
    <Application.Styles>
        <!-- 基础主题（推荐） -->
        <themes:MaterialTheme PrimaryColor="Purple" SecondaryColor="Indigo" />

        <!-- 或使用自定义颜色 -->
        <!-- <themes:CustomMaterialTheme PrimaryColor="#4BEB59" SecondaryColor="#04C9F0" /> -->

        <!-- 图标支持（需要安装Material.Icons.Avalonia包） -->
        <avalonia:MaterialIconStyles />
    </Application.Styles>
</Application>
```

#### Ursa.Avalonia

```bash
dotnet add package Ursa.Avalonia
# 根据需要选择主题包
dotnet add package Ursa.Themes.Semi  # Semi主题（推荐）
dotnet add package Ursa.Themes.Simple  # Simple主题
```

```xml
<!-- 在 App.axaml 中引用 -->
<Application xmlns="https://github.com/avaloniaui"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:semi="https://irihi.tech/semi"
             xmlns:u-semi="https://irihi.tech/ursa/themes/semi">
    <Application.Styles>
        <!-- 先引用Semi基础主题 -->
        <semi:SemiTheme Locale="zh-CN" />
        <semi:SemiPopupAnimations />

        <!-- 然后引用Ursa的Semi主题 -->
        <u-semi:SemiTheme Locale="zh-CN" />
    </Application.Styles>
</Application>
```

### 3. 基础使用示例

#### 使用Semi.Avalonia控件

```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:semi="clr-namespace:Semi.Avalonia.Controls;assembly=Semi.Avalonia">

    <StackPanel Spacing="10" Margin="20">
        <!-- 主要按钮 -->
        <semi:Button Content="Primary Button" Classes="Primary" />

        <!-- 输入框 -->
        <semi:TextBox Watermark="请输入内容" />

        <!-- 卡片 -->
        <semi:Card>
            <TextBlock Text="卡片内容" />
        </semi:Card>
    </StackPanel>
</Window>
```

#### 使用Material.Avalonia控件

```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:material="clr-namespace:Material.Avalonia.Controls;assembly=Material.Avalonia">

    <StackPanel Spacing="10" Margin="20">
        <!-- Material卡片 -->
        <material:Card>
            <TextBlock Text="Material Design Card" />
        </material:Card>

        <!-- 时间选择器 -->
        <material:TimePicker />

        <!-- 数据表格 -->
        <material:DataTable ItemsSource="{Binding Data}" />
    </StackPanel>
</Window>
```

#### 使用Ursa.Avalonia控件

```xml
<Window xmlns="https://github.com/avaloniaui"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:u="https://irihi.tech/ursa">

    <StackPanel Spacing="10" Margin="20">
        <!-- 图标按钮 -->
        <u:IconButton Content="图标按钮" Classes="Primary" />

        <!-- 徽章 -->
        <u:Badge Header="5">
            <u:Avatar Content="A" />
        </u:Badge>

        <!-- 分页控件 -->
        <u:Pagination CurrentPage="1" PageCount="10" />

        <!-- 时间范围选择器 -->
        <u:TimeRangePicker />
    </StackPanel>
</Window>
```

## 🎨 样式系统详解

### CSS类系统

三大控件库都采用语义化的CSS类命名：

```xml
<!-- 颜色变体 -->
<Button Classes="Primary" />      <!-- 主要操作 -->
<Button Classes="Success" />      <!-- 成功状态 -->
<Button Classes="Warning" />      <!-- 警告状态 -->
<Button Classes="Danger" />       <!-- 危险操作 -->

<!-- 尺寸变体 -->
<Button Classes="Large" />        <!-- 大尺寸 -->
<Button Classes="Small" />        <!-- 小尺寸 -->

<!-- 状态变体 -->
<Button Classes="Loading" />      <!-- 加载状态 -->
<Button Classes="Disabled" />     <!-- 禁用状态 -->
```

### 主题键使用

```xml
<!-- 直接使用命名主题 -->
<Button Theme="SolidIconButton" />
<Button Theme="OutlineIconButton" />
<Button Theme="BorderlessIconButton" />

<!-- 使用类型主题键 -->
<Style Selector="u|CustomButton">
    <Setter Property="Theme" Value="{DynamicResource {x:Type u:CustomButton}}" />
</Style>
```

### 伪类状态

```xml
<Style Selector="Button:pointerover">
    <Setter Property="Background" Value="Red" />
</Style>

<Style Selector="Button:pressed">
    <Setter Property="Background" Value="DarkRed" />
</Style>

<Style Selector="Button:disabled">
    <Setter Property="Background" Value="Gray" />
</Style>
```

## 🔧 高级特性

### Ursa.Avalonia企业级特性

Ursa.Avalonia提供丰富的企业级功能：

```xml
<!-- 自定义转换器 -->
<StackPanel>
    <StackPanel.Resources>
        <u:TreeLevelToPaddingConverter x:Key="LevelToPadding" />
    </StackPanel.Resources>

    <TreeViewItem Margin="{Binding Level,
                         Converter={StaticResource LevelToPadding}}" />
</StackPanel>

<!-- 复杂业务控件 -->
<u:TagInput Watermark="输入标签..." />
<u:MultiAutoCompleteBox Watermark="多选自动完成" />
<u:TimeRangePicker StartWatermark="开始时间" EndWatermark="结束时间" />
<u:RangeSlider Minimum="0" Maximum="100" LowerValue="20" UpperValue="80" />
```

### 动画系统

```xml
<!-- Toast通知 -->
<u:ToastCard Classes="Light"
              Content="操作成功！"
              NotificationType="Success" />

<!-- Loading状态 -->
<u:Loading Classes="level2" />

<!-- 对话框 -->
<u:DialogWindow Title="确认操作">
    <TextBlock Text="是否确认执行此操作？" />
</u:DialogWindow>
```

## 📋 控件选择指南

| 使用场景 | 推荐控件库 | 主要优势 |
|----------|------------|----------|
| **快速原型开发** | Material.Avalonia | 成熟的设计系统，丰富的预置控件 |
| **统一设计语言** | Semi.Avalonia | 完整的设计规范，中文优化 |
| **企业级应用** | Ursa.Avalonia | 100%自定义控件，专业业务场景支持 |
| **混合使用** | 多库组合 | 取各家之长，灵活搭配 |

## 📖 详细分析报告

### 报告内容结构

每个分析报告包含以下详细内容：

1. **控件概览**：控件数量、设计理念、架构特点
2. **主题键分析**：完整的Theme Keys列表
3. **CSS类系统**：颜色类、尺寸类、功能类
4. **伪类状态**：交互状态、业务状态、布局状态
5. **Ursa特性**：自定义转换器、动画系统、企业级功能
6. **对比分析**：三大控件库的详细对比

### 源码参考

本分析基于以下源码仓库：

- **Semi.Avalonia**: https://github.com/irihitech/Semi.Avalonia
- **Material.Avalonia**: https://github.com/AvaloniaUI/Material.Avalonia
- **Ursa.Avalonia**: https://github.com/irihitech/Ursa.Avalonia

### 分析方法

1. **源码扫描**：系统性分析所有.axaml样式文件
2. **主题提取**：提取所有主题键和CSS类定义
3. **功能分析**：分析控件特性和企业级功能
4. **对比总结**：横向对比三大控件库的差异和优势

## 🤝 贡献

欢迎提交问题和改进建议！

### 如何贡献

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

## 📄 许可证

本分析报告基于MIT许可证开源。

## 🔗 相关链接

- [Avalonia UI 官网](https://avaloniaui.net/)
- [Semi.Avalonia 文档](https://irihi.tech/semi-avalonia/)
- [Material.Avalonia 文档](https://github.com/AvaloniaUI/Material.Avalonia)
- [Ursa.Avalonia 文档](https://irihi.tech/ursa/)
- [Avalonia UI 主题开发指南](https://docs.avaloniaui.net/docs/getting-started/styling)

---

**🎯 本仓库的目标**：为Avalonia开发者提供最完整的控件库使用指南和样式参考，加速应用开发进程！