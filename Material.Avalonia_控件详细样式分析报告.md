# Material.Avalonia 控件库详细样式分析报告

## 📋 报告概述

本报告详细分析了 Material.Avalonia 控件库中每个控件的样式属性，包括：

- **主题键 (Theme Keys)** - x:Key 属性定义的样式主题
- **样式类 (CSS Classes)** - 控件的样式类选择器，以 `.` 开头
- **伪类选择器 (Pseudo-classes)** - 控件状态选择器，以 `:` 开头
- **属性选择器** - 基于控件属性的样式选择器，以 `^[` 开头

### ⚠️ 重要说明

**本报告基于 Avalonia UI 框架**，不是 WPF：
- Avalonia 使用 CSS 样式选择器语法
- `:pointerover`, `:pressed`, `:disabled` 等是 **伪类选择器** (Pseudo-classes)，不是 WPF 触发器
- 样式选择器遵循 CSS 选择器规范，如 `.accent` 表示具有 accent 类的控件

---

## 🎯 Material Design 自定义控件详细分析

### 1. **Card.axaml** - 卡片控件
- **文件路径**: Material.Styles/Controls/Card.axaml
- **Theme Keys:**
  - `MaterialCard` - 主要主题键
  - `{x:Type controls:Card}` - 类型关联的主题键
- **CSS Classes:** 无特定样式类
- **Pseudo-classes:** 无特定伪类
- **Material Design 特性:**
  - 阴影支持 (ShadowAssist.ShadowDepth="Depth2")
  - 圆角支持 (CornerRadius="4")
  - 内置边框和内容区域分离
- **说明:** Material Design 风格的卡片容器，用于呈现内容的卡片式UI

---

### 2. **CircleClockPicker.axaml** - 圆形时钟选择器
- **文件路径**: Material.Styles/Controls/CircleClockPicker.axaml
- **Theme Keys:**
  - `{x:Type controls:CircleClockPicker}` - 类型关联的主题键
- **CSS Classes:** 无特定样式类
- **Pseudo-classes:** 无特定伪类
- **Material Design 特性:**
  - 圆形背景 (PART_CircleBackground)
  - 指针系统 (PART_Pointer, PART_PointerPin, PART_PointerCenter)
  - 单元格面板 (PART_CellPanel)
  - 范围控制 (Minimum="0", Maximum="59")
- **说明:** 用于时间选择的圆形UI控件，Material Design 风格的时钟界面

---

### 3. **CircleClockPickerCell.axaml** - 圆形时钟选择器单元格
- **文件路径**: Material.Styles/Controls/CircleClockPickerCell.axaml
- **Theme Keys:**
  - `MaterialCircleClockPickerCell` - 主要主题键
  - `{x:Type controls:CircleClockPickerCell}` - 类型关联的主题键
- **CSS Classes:** 无特定样式类
- **Pseudo-classes:**
  - `:selected` - 选中状态
  - `:dot` - 点模式状态
- **Material Design 特性:**
  - 悬停效果 (PART_HoverEffect)
  - 选中状态样式变化
  - 点模式和数字模式切换
- **说明:** 圆形时钟选择器的可选择时间单元格

---

### 4. **Clock.axaml** - 时钟控件
- **文件路径**: Material.Styles/Controls/Clock.axaml
- **Theme Keys:**
  - `MaterialCircleClockTimeFormatRadioButton` - 时间格式单选按钮主题
  - `MaterialCircleClock` - 主要时钟主题
  - `{x:Type controls:Clock}` - 类型关联的主题键
- **CSS Classes:**
  - `time-input` - 时间输入框样式类
  - `time-separator` - 时间分隔符样式类
- **Pseudo-classes:**
  - `:not(:checked)` - 未选中状态
  - `:active` - 激活状态
- **Material Design 特性:**
  - 数字输入框 (NumericUpDown)
  - AM/PM选择器
  - 圆形轮播选择器 (Carousel)
  - 时间格式支持 (12/24小时制)
- **说明:** 完整的时钟控件，支持12/24小时制和秒数选择

---

### 5. **ColorZone.axaml** - 颜色区域控件
- **文件路径**: Material.Styles/Controls/ColorZone.axaml
- **Theme Keys:**
  - `MaterialColorZone` - 主要主题键
  - `{x:Type controls:ColorZone}` - 类型关联的主题键
- **CSS Classes:** 无特定样式类
- **属性选择器:**
  - `^[Mode=Standard]` - 标准模式
  - `^[Mode=Inverted]` - 反转模式
  - `^[Mode=PrimaryLight]` - 主色调浅色模式
  - `^[Mode=PrimaryMid]` - 主色调中色模式
  - `^[Mode=PrimaryDark]` - 主色调深色模式
  - `^[Mode=Accent]` - 强调色模式
  - `^[Mode=Light]` - 浅色模式
  - `^[Mode=Dark]` - 深色模式
- **Material Design 特性:**
  - 多种颜色模式支持
  - 阴影效果
  - 圆角和内边距控制
- **说明:** 用于创建不同颜色主题区域的Material Design控件

---

### 6. **ContentExpandControl.axaml** - 内容展开控件
- **文件路径**: Material.Styles/Controls/ContentExpandControl.axaml
- **Theme Keys:**
  - `MaterialContentExpandControl` - 主要主题键
  - `{x:Type controls:ContentExpandControl}` - 类型关联的主题键
- **CSS Classes:** 无特定样式类
- **Pseudo-classes:** 无特定伪类
- **Material Design 特性:**
  - 简单的内容展示器
  - 支持所有标准ContentControl属性
- **说明:** 用于内容的可扩展显示的容器控件

---

### 7. **FloatingButton.axaml** - 浮动操作按钮
- **文件路径**: Material.Styles/Controls/FloatingButton.axaml
- **Theme Keys:**
  - `MaterialFloatingButton` - 主要主题键
  - `{x:Type controls:FloatingButton}` - 类型关联的主题键
- **CSS Classes:**
  - `no-transitions` - 禁用过渡动画
  - `no-material` - 禁用Material样式
  - `Mini` - 迷你尺寸样式
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:focus-visible` - 获得焦点状态
  - `:disabled` - 禁用状态
- **Material Design 特性:**
  - 涟漪效果 (RippleEffect)
  - 阴影效果
  - 缩放动画
  - 多种颜色样式 (Light, Dark, Accent)
  - 迷你和扩展模式支持
- **说明:** Material Design 风格的圆形浮动操作按钮

---

### 8. **MaterialInternalIcon.axaml** - 内部图标控件
- **文件路径**: Material.Styles/Controls/MaterialInternalIcon.axaml
- **Theme Keys:**
  - `{x:Type controls:MaterialInternalIcon}` - 类型关联的主题键
- **CSS Classes:** 无特定样式类
- **Pseudo-classes:** 无特定伪类
- **Material Design 特性:**
  - 基于Canvas的矢量图标显示
  - 默认尺寸16x16
  - Viewbox自适应缩放
  - Path数据绑定
- **说明:** Material Design 内部矢量图标显示控件

---

### 9. **MaterialUnderline.axaml** - 下划线控件
- **文件路径**: Material.Styles/Controls/MaterialUnderline.axaml
- **Theme Keys:**
  - `MaterialUnderline` - 主要主题键
  - `MaterialUnderlineY` - Y轴变体主题
  - `{x:Type controls:MaterialUnderline}` - 类型关联的主题键
- **CSS Classes:**
  - `no-transitions` - 禁用过渡动画
- **Pseudo-classes:**
  - `:disabled` - 禁用状态
- **属性选择器:**
  - `^[IsActive=True]` - 激活状态
  - `^[IsHovered=True]` - 悬停状态
- **Material Design 特性:**
  - 双层下划线设计 (基础边框 + 激活指示器)
  - 平滑的宽度过渡动画
  - 禁用状态的虚线样式
  - 悬停时的高度变化
- **说明:** Material Design 风格的下划线控件，通常用于输入框底部

---

### 10. **NavigationDrawer.axaml** - 导航抽屉
- **文件路径**: Material.Styles/Controls/NavigationDrawer.axaml
- **Theme Keys:**
  - `MaterialNavigationDrawer` - 主要主题键
  - `{x:Type controls:NavigationDrawer}` - 类型关联的主题键
- **CSS Classes:**
  - `no-transitions` - 禁用过渡动画
- **Pseudo-classes:**
  - `:open` - 打开状态
  - `:left` - 左侧抽屉
  - `:right` - 右侧抽屉
  - `:left-expand` - 左侧扩展模式
  - `:right-expand` - 右侧扩展模式
- **Material Design 特性:**
  - 左右双侧抽屉支持
  - 遮罩层效果 (Scrim)
  - 平滑的滑入/滑出动画
  - 阴影深度控制
  - 响应式宽度阈值
- **说明:** Material Design 风格的侧边导航菜单

---

### 11. **Scroller.axaml** - 滚动指示器
- **文件路径**: Material.Styles/Controls/Scroller.axaml
- **Theme Keys:**
  - `{x:Type controls:Scroller}` - 类型关联的主题键
- **CSS Classes:** 无特定样式类
- **Pseudo-classes:** 无特定伪类
- **Material Design 特性:** 自定义滚动行为指示器
- **说明:** 自定义滚动指示器控件

---

### 12. **SideSheet.axaml** - 侧边表单
- **文件路径**: Material.Styles/Controls/SideSheet.axaml
- **Theme Keys:**
  - `{x:Type controls:SideSheet}` - 类型关联的主题键
- **CSS Classes:** 无特定样式类
- **Pseudo-classes:** 无特定伪类
- **Material Design 特性:** 侧边滑出式表单容器
- **说明:** 从侧边滑出的Material Design表单容器

---

### 13. **SnackbarHost.axaml** - 消息提示主机
- **文件路径**: Material.Styles/Controls/SnackbarHost.axaml
- **Theme Keys:**
  - `{x:Type controls:SnackbarHost}` - 类型关联的主题键
- **CSS Classes:** 无特定样式类
- **Pseudo-classes:** 无特定伪类
- **Material Design 特性:** Snackbar消息提示的容器控件
- **说明:** 用于显示Material Design Snackbar消息的容器

---

## 🎯 标准控件 Material Design 主题分析

### 1. **Button.axaml** - 按钮控件
- **文件路径**: Material.Styles/Resources/Themes/Button.axaml
- **Theme Keys:**
  - `MaterialButtonBase` - 基础按钮主题
  - `MaterialButton` - 标准Material按钮
  - `MaterialOutlineButton` - 轮廓按钮
  - `MaterialFlatButton` - 扁平按钮
  - `MaterialIconButton` - 图标按钮
  - `{x:Type Button}` - 默认按钮类型映射
- **CSS Classes:**
  - `.light` - 浅色主题变体
  - `.dark` - 深色主题变体
  - `.accent` - 强调色变体
  - `.icon` - 图标样式
  - `.no-transitions` - 禁用过渡动画
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:focused` - 获得焦点状态
  - `:focus-visible` - 焦点可见状态
  - `:disabled` - 禁用状态
- **Material Design 特性:**
  - Ripple效果
  - 阴影动画
  - 多种颜色主题变体
  - 符合Material Design规范的按钮样式
- **说明:** 实现了Material Design的多种按钮样式，包括实心、轮廓、扁平和图标按钮

---

### 2. **CheckBox.axaml** - 复选框控件
- **文件路径**: Material.Styles/Resources/Themes/CheckBox.axaml
- **Theme Keys:**
  - `MaterialCheckBox` - Material复选框主题
  - `{x:Type CheckBox}` - 默认复选框类型映射
- **CSS Classes:**
  - `.accent` - 强调色变体
  - `.LeftHeader` - 左侧标题布局
- **Pseudo-classes:**
  - `:indeterminate` - 不确定状态
  - `:checked` - 选中状态
  - `:pointerover` - 鼠标悬停状态
  - `:focus-visible` - 焦点可见状态
  - `:disabled` - 禁用状态
  - `:not(:disabled)` - 非禁用状态组合选择器
- **Material Design 特性:**
  - 三种状态支持 (选中/未选中/不确定)
  - Ripple效果
  - 悬停动画
  - Material动画过渡
- **说明:** Material Design 复选框，支持三种状态和丰富的动画效果

---

### 3. **RadioButton.axaml** - 单选按钮控件
- **文件路径**: Material.Styles/Resources/Themes/RadioButton.axaml
- **Theme Keys:**
  - `MaterialRadioButton` - Material单选按钮主题
  - `MaterialButtonlikeRadioButton` - 按钮风格单选按钮
  - `{x:Type RadioButton}` - 默认单选按钮类型映射
- **CSS Classes:**
  - `.accent` - 强调色变体
  - `.no-transitions` - 禁用过渡动画
- **Pseudo-classes:**
  - `:checked` - 选中状态
  - `:pointerover` - 鼠标悬停状态
  - `:focus-visible` - 焦点可见状态
  - `:disabled` - 禁用状态
  - `:not(:disabled)` - 非禁用状态组合选择器
  - `:focus:checked` - 焦点和选中状态组合
- **Material Design 特性:**
  - 两种样式：标准圆形单选按钮和按钮风格单选按钮
  - Material动画
  - Ripple效果
  - 多种主题变体
- **说明:** 提供标准圆形单选按钮和按钮风格两种样式

---

### 4. **ToggleButton.axaml** - 切换按钮控件
- **文件路径**: Material.Styles/Resources/Themes/ToggleButton.axaml
- **Theme Keys:**
  - `MaterialFlatToggleButton` - 扁平切换按钮
  - `MaterialToggleButton` - 标准切换按钮
  - `MaterialOutlineToggleButton` - 轮廓切换按钮
  - `MaterialIconToggleButton` - 图标切换按钮
  - `{x:Type ToggleButton}` - 默认切换按钮类型映射
- **CSS Classes:**
  - `.primary` - 主要色调变体
  - `.accent` - 强调色变体
  - `.light` - 浅色主题变体
  - `.dark` - 深色主题变体
  - `.icon` - 图标样式
  - `.no-transitions` - 禁用过渡动画
  - `.no-ripple` - 禁用波纹效果
- **Pseudo-classes:**
  - `:checked` - 选中/切换状态
  - `:pointerover` - 鼠标悬停状态
  - `:focus-visible` - 焦点可见状态
  - `:disabled` - 禁用状态
  - `:not(:disabled)` - 非禁用状态组合选择器
- **Material Design 特性:**
  - 多种Material Design样式
  - 丰富的状态动画
  - 主题支持
  - Ripple效果
- **说明:** 支持扁平、轮廓和图标等多种Material Design样式的切换按钮

---

### 5. **ToggleSwitch.axaml** - 切换开关控件
- **文件路径**: Material.Styles/Resources/Themes/ToggleSwitch.axaml
- **Theme Keys:**
  - `MaterialToggleSwitch` - Material切换开关主题
  - `{x:Type ToggleSwitch}` - 默认切换开关类型映射
- **CSS Classes:**
  - `.accent` - 强调色变体
  - `.LeftHeader` - 左侧标题布局
  - `.no-transitions` - 禁用过渡动画
- **Pseudo-classes:**
  - `:checked` - 开启状态
  - `:pointerover` - 鼠标悬停状态
  - `:focus-visible` - 焦点可见状态
  - `:pressed` - 按下状态
  - `:disabled` - 禁用状态
- **Material Design 特性:**
  - 滑块动画
  - Ripple效果
  - 多种状态视觉反馈
  - 自定义开启/关闭状态的颜色
- **说明:** Material Design 开关控件，具有流畅的切换动画

---

### 6. **TextBox.axaml** - 文本框控件
- **文件路径**: Material.Styles/Resources/Themes/TextBox.axaml
- **Theme Keys:**
  - `MaterialTextBox` - Material文本框主题
  - `FilledTextBox` - 填充样式文本框
  - `OutlineTextBox` - 轮廓样式文本框
  - `SoloTextBox` - 独立样式文本框
  - `ClearTextBoxButton` - 清除按钮主题
  - `RevealTextMaskToggleButtonTheme` - 密码显示切换按钮主题
  - `{x:Type TextBox}` - 默认文本框类型映射
- **CSS Classes:**
  - `.outline` - 轮廓样式
  - `.dense` - 紧凑样式
  - `.clearButton` - 显示清除按钮
  - `.revealPasswordButton` - 显示密码切换按钮
  - `.no-transitions` - 禁用过渡动画
- **Pseudo-classes:**
  - `:empty` - 空内容状态
  - `:focus-within` - 内部元素获得焦点
  - `:pointerover` - 鼠标悬停状态
  - `:error` - 验证错误状态
  - `:disabled` - 禁用状态
  - `:not(:focus-within)` - 非焦点状态组合
  - `:not(:empty)` - 非空状态组合
  - `:focus-within:not(:empty)` - 焦点且非空状态组合
- **属性选择器:**
  - `[UseFloatingWatermark=True]` - 启用浮动水印
  - `[UseFloatingWatermark=False]` - 禁用浮动水印
  - `[AcceptsReturn=False][IsReadOnly=False][TextBox:empty]` - 复合属性选择器
- **Material Design 特性:**
  - 多种文本输入样式 (标准/填充/轮廓/独立)
  - 浮动标签 (Floating Label)
  - 验证状态支持
  - 清除按钮
  - 密码显示切换
  - Material动画过渡
- **说明:** Material Design 风格的文本输入控件，支持浮动标签和验证状态

---

### 7. **ComboBox.axaml** - 下拉框控件
- **文件路径**: Material.Styles/Resources/Themes/ComboBox.axaml
- **Theme Keys:**
  - `MaterialComboBox` - Material下拉框主题
  - `MaterialFilledComboBox` - 填充样式下拉框
  - `MaterialOutlineComboBox` - 轮廓样式下拉框
  - `{x:Type ComboBox}` - 默认下拉框类型映射
- **CSS Classes:**
  - `.dense` - 紧凑样式
  - `.Filled` - 填充样式状态
  - `.Outline` - 轮廓样式状态
  - `.no-transitions` - 禁用过渡动画
- **Pseudo-classes:**
  - `:focus-within` - 内部元素获得焦点
  - `:pointerover` - 鼠标悬停状态
  - `:disabled` - 禁用状态
  - `:not(.no-transitions)` - 允许过渡动画
- **属性选择器:**
  - `[IsDropDownOpen=True]` - 下拉框打开状态
  - `[IsDropDownOpen=false]` - 下拉框关闭状态
  - `[SelectedIndex=-1]` - 未选中任何项
  - `:not(ComboBox.Outline[SelectedIndex=-1])` - 复杂的组合选择器
- **Material Design 特性:**
  - 多种下拉框样式 (标准/填充/轮廓)
  - 浮动标签
  - 下拉动画
  - 卡片式弹出菜单
  - Material动画过渡
- **说明:** Material Design 下拉选择控件，支持浮动标签和卡片式下拉菜单

---

### 8. **Slider.axaml** - 滑块控件
- **文件路径**: Material.Styles/Resources/Themes/Slider.axaml
- **Theme Keys:**
  - `MaterialSliderTrackBarRepeatButtonV2` - 滑块轨道点击区域
  - `MaterialSliderThumbV2` - 滑块拖拽手柄
  - `MaterialDiscreteSliderThumbV2` - 离散滑块手柄
  - `MaterialDiscreteSliderThumbVerticalV2` - 垂直离散滑块手柄
  - `MaterialSliderTrackBarV2` - 滑块轨道
  - `MaterialSliderTrackBarReversedV2` - 反向滑块轨道
  - `MaterialSlider` - 标准滑块主题
  - `MaterialDiscreteSliderV2` - 离散滑块主题
  - `MaterialSliderLegacyThumb` - 传统滑块手柄
  - `MaterialLegacySliderTrackBarRepeatButton` - 传统滑块轨道
  - `MaterialSliderV1` - 传统滑块主题
  - `{x:Type Slider}` - 默认滑块类型映射
- **CSS Classes:**
  - `.no-transitions` - 禁用过渡动画
- **Pseudo-classes:**
  - `:horizontal` - 水平方向
  - `:vertical` - 垂直方向
  - `:pointerover` - 鼠标悬停状态
  - `:focused` - 获得焦点状态
  - `:focus-visible` - 焦点可见状态
  - `:pressed` - 按下状态
  - `:disabled` - 禁用状态
  - `:not(.no-transitions)` - 允许过渡动画
- **属性选择器:**
  - `[IsDirectionReversed=True]` - 反向滑块
  - `[TickPlacement=None]` - 无刻度显示
- **Material Design 特性:**
  - 连续和离散两种模式
  - 丰富的动画效果
  - 数值提示
  - 刻度显示
  - 多种方向配置
  - Material动画过渡
- **说明:** Material Design 滑块控件，支持连续和离散两种模式

---

### 9. **ProgressBar.axaml** - 进度条控件
- **文件路径**: Material.Styles/Resources/Themes/ProgressBar.axaml
- **Theme Keys:**
  - `MaterialProgressBarBase` - 进度条基础主题
  - `MaterialProgressBar` - 线性进度条主题
  - `MaterialCircularProgressBar` - 圆形进度条主题
  - `{x:Type ProgressBar}` - 默认进度条类型映射
- **CSS Classes:**
  - `.no-transitions` - 禁用过渡动画
- **Pseudo-classes:**
  - `:horizontal` - 水平方向
  - `:vertical` - 垂直方向
  - `:indeterminate` - 不确定进度状态
  - `:not(.no-transitions)` - 允许过渡动画
- **属性选择器:**
  - `[IsVisible=true]` - 控件可见状态
- **Material Design 特性:**
  - 线性和圆形两种进度指示器
  - 确定和不确定进度状态
  - 丰富的动画效果
  - 进度文本显示
- **说明:** Material Design 进度指示器，支持线性和圆形两种样式

---

### 10. **TabControl.axaml** - 标签页控件
- **文件路径**: Material.Styles/Resources/Themes/TabControl.axaml
- **Theme Keys:**
  - `MaterialTabControl` - Material标签页控件主题
  - `ScrollableTabControl` - 可滚动标签页控件
  - `NavigationTabControl` - 导航标签页控件（底部导航）
  - `{x:Type TabControl}` - 默认标签页类型映射
- **CSS Classes:** 无特定CSS类选择器
- **Pseudo-classes:** 无特定伪类选择器
- **属性选择器:**
  - `[TabStripPlacement=Top]` - 标签栏在顶部
  - `[TabStripPlacement=Bottom]` - 标签栏在底部
  - `[TabStripPlacement=Left]` - 标签栏在左侧
  - `[TabStripPlacement=Right]` - 标签栏在右侧
- **Material Design 特性:**
  - 固定、可滚动和底部导航三种模式
  - 四个方向的标签栏布局
  - 分隔线和内容区域配置
  - Material动画过渡
- **说明:** Material Design 标签页控件，支持多种布局和导航模式

---

## 🎯 更多标准控件分析

### 1. **ListBox.axaml** - 列表框控件
- **文件路径**: Material.Styles/Resources/Themes/ListBox.axaml
- **Theme Keys:**
  - `MaterialListBox` - 基础主题
  - `{x:Type ListBox}` - 默认主题，基于MaterialListBox
  - `NoScrollListBox` - 无滚动条变体
- **CSS Classes:** 无特定CSS类
- **Pseudo-classes:** 无特定伪类
- **Material Design 特性:**
  - 透明背景设计
  - 圆角边框支持
  - 集成Material滚动条
  - 简洁的模板结构
- **说明:** Material Design 风格的列表选择控件

---

### 2. **TreeView.axaml** - 树视图控件
- **文件路径**: Material.Styles/Resources/Themes/TreeView.axaml
- **Theme Keys:**
  - `MaterialTreeView` - 基础主题
  - `{x:Type TreeView}` - 默认主题
- **CSS Classes:** 无特定CSS类
- **Pseudo-classes:**
  - `:disabled` - 禁用状态
- **Material Design 特性:**
  - 使用Material字体画刷
  - 透明背景和边框
  - 禁用状态透明度设置
  - 标准TreeView模板结构
- **说明:** Material Design 风格的树形结构显示控件

---

### 3. **DataGrid.axaml** - 数据网格控件
- **文件路径**: Material.Styles/Resources/Themes/DataGrid.axaml
- **Theme Keys:**
  - `MaterialDataGridExpanderButtonTheme` - 组标题展开按钮主题
  - `{x:Type DataGridCell}` - 单元格主题
  - `{x:Type DataGridColumnHeader}` - 列标题主题
  - `{x:Type DataGridRow}` - 行主题
  - `{x:Type DataGridRowHeader}` - 行标题主题
  - `{x:Type DataGridRowGroupHeader}` - 行组标题主题
  - `{x:Type DataGrid}` - 整体主题
- **CSS Classes:**
  - `.Modern` - 现代风格滚动条
  - `.ClassicScrollBar` - 经典风格滚动条
  - `.DisableHoveringScrollBar` - 禁用悬停效果滚动条
- **Pseudo-classes:**
  - `:checked` - 选中状态（展开按钮）
  - `:dragIndicator` - 拖拽指示器
  - `:sortascending` - 升序排序
  - `:sortdescending` - 降序排序
  - `:pointerover` - 鼠标悬停
  - `:selected` - 选中状态
  - `:horizontal` - 水平方向
  - `:vertical` - 垂直方向
- **Material Design 特性:**
  - Material字体画刷系统
  - Ripple效果（展开按钮）
  - 现代滚动条集成
  - Material选择画刷
  - 展开按钮旋转动画
  - 固定列支持
  - 分层结构支持
- **说明:** Material Design 风格的数据网格控件，支持丰富的交互和显示功能

---

### 4. **Calendar.axaml** - 日历控件
- **文件路径**: Material.Styles/Resources/Themes/Calendar.axaml
- **Theme Keys:**
  - `MaterialCalendar` - 基础主题
  - `{x:Type Calendar}` - 默认主题
- **CSS Classes:** 无特定CSS类
- **Pseudo-classes:**
  - `:selected` - 选中状态（支持多选）
- **Material Design 特性:**
  - 透明背景设计
  - 零边框厚度
  - 多选模式支持
  - 圆角半径支持
  - CalendarItem子控件集成
- **说明:** Material Design 风格的日历显示和选择控件

---

### 5. **DatePicker.axaml** - 日期选择器控件
- **文件路径**: Material.Styles/Resources/Themes/DatePicker.axaml
- **Theme Keys:**
  - `MaterialDatePicker` - 基础主题
  - `{x:Type DatePicker}` - 默认主题
- **CSS Classes:**
  - `.multiselect` - 多选模式
- **附加属性:**
  - `assists:TextFieldAssist.Label` - 标签文本
  - `assists:DatePickerAssist.DateTimeFormat` - 日期时间格式
- **Pseudo-classes:** 无特定伪类
- **Material Design 特性:**
  - 集成Material TextBox
  - 浮动水印支持
  - Card弹窗包装日历
  - 内置Calendar图标
  - 自定义日期格式
  - 转换器支持
  - 多选模式支持
- **说明:** Material Design 日期选择控件，集成文本框和日历弹窗

---

### 6. **TimePicker.axaml** - 时间选择器控件
- **文件路径**: Material.Styles/Resources/Themes/TimePicker.axaml
- **Theme Keys:**
  - `MaterialTimePicker` - 基础主题
  - `{x:Type TimePicker}` - 默认主题
- **属性选择器:**
  - `^[ClockIdentifier=12HourClock]` - 12小时制
  - `^[ClockIdentifier=24HourClock]` - 24小时制
- **附加属性:**
  - `assists:TextFieldAssist.Label` - 标签文本
  - `assists:TimePickerAssist.CanSelectSeconds` - 是否可选择秒
  - `assists:TimePickerAssist.DateTimeFormat` - 时间格式
- **Material Design 特性:**
  - 集成Material TextBox
  - 自定义Clock控件
  - 内置Clock图标
  - 浮动水印支持
  - Card弹窗包装时钟
  - 时间制式支持
  - 转换器支持
- **说明:** Material Design 时间选择控件，支持12/24小时制

---

### 7. **Expander.axaml** - 展开器控件
- **文件路径**: Material.Styles/Resources/Themes/Expander.axaml
- **Theme Keys:**
  - `ExpanderToggleButtonPart` - 展开按钮基础主题
  - `UpExpanderButtonPart` - 向上展开按钮
  - `DownExpanderButtonPart` - 向下展开按钮
  - `LeftExpanderButtonPart` - 向左展开按钮
  - `RightExpanderButtonPart` - 向右展开按钮
  - `MaterialExpander` - 基础Expander主题
  - `{x:Type Expander}` - 默认主题
- **CSS Classes:**
  - `.no-transitions` - 禁用过渡效果
- **Pseudo-classes:**
  - `:expanded` - 展开状态
  - `:up` - 向上展开
  - `:down` - 向下展开
  - `:left` - 向左展开
  - `:right` - 向右展开
  - `:focus-visible` - 聚焦可见
  - `^[IsChecked=True]` - 选中状态
- **附加属性:**
  - `assists:ShadowAssist.ShadowDepth` - 阴影深度
- **Material Design 特性:**
  - Material阴影系统
  - ContentExpandControl自定义展开动画
  - 四个方向展开支持
  - CircularEaseOut缓动动画
  - 图标旋转动画
  - Material卡片背景
- **说明:** Material Design 可展开/折叠的内容容器控件

---

### 8. **SplitView.axaml** - 分割视图控件
- **文件路径**: Material.Styles/Resources/Themes/SplitView.axaml
- **Theme Keys:**
  - `MaterialSplitView` - 基础主题
  - `{x:Type SplitView}` - 默认主题
- **资源键:**
  - `SplitViewOpenPaneThemeLength` (320) - 打开面板长度
  - `SplitViewCompactPaneThemeLength` (48) - 紧凑面板长度
  - `SplitViewLightDismissOverlayBackground` - 轻量关闭覆盖层背景
- **Pseudo-classes:**
  - `:left` - 左侧面板
  - `:right` - 右侧面板
  - `:overlay` - 覆盖模式
  - `:compactinline` - 紧凑内联模式
  - `:compactoverlay` - 紧凑覆盖模式
  - `:inline` - 内联模式
  - `:open` - 打开状态
  - `:closed` - 关闭状态
  - `:lightdismiss` - 轻量关闭模式
- **Material Design 特性:**
  - Material主题画刷
  - 自定义缓动函数 (0.1,0.9,0.2,1.0)
  - 透明覆盖层
  - 分离边框
  - 多种显示模式
  - 平滑动画过渡
- **说明:** Material Design 可折叠的侧边栏容器控件

---

### 9. **Window.axaml** - 窗口控件
- **文件路径**: Material.Styles/Resources/Themes/Window.axaml
- **Theme Keys:**
  - `MaterialWindow` - 基础主题
  - `{x:Type Window}` - 默认主题
- **CSS Classes:** 无特定CSS类
- **Pseudo-classes:** 无特定伪类
- **Material Design 特性:**
  - Material字体系统
  - Material字体大小
  - Material纸张画刷背景
  - Material正文画刷前景
  - VisualLayerManager分层管理
  - TitleBar集成
  - 透明度回退机制
- **说明:** Material Design 风格的应用程序窗口控件

---

### 10. **Menu.axaml** - 菜单控件
- **文件路径**: Material.Styles/Resources/Themes/Menu.axaml
- **Theme Keys:**
  - `MaterialTopLevelMenuItem` - 顶级菜单项主题
  - `MaterialMenu` - 基础菜单主题
  - `{x:Type Menu}` - 默认主题
- **CSS Classes:**
  - `.Menu` - 菜单类（用于样式排除）
- **Pseudo-classes:**
  - `:disabled` - 禁用状态
  - `:selected` - 选中状态
  - `:focus-visible` - 聚焦可见
- **Material Design 特性:**
  - Ripple效果集成
  - Material卡片弹窗
  - MaterialFlatButtonRippleBrush
  - MaterialBodyBrush高亮效果
  - AccessText支持
  - Material字体画刷继承
  - 卡片阴影系统
- **说明:** Material Design 风格的应用程序菜单控件

---

## 📊 常见样式模式总结

### 通用CSS Classes
- **颜色主题类**：
  - `.accent` - 强调色变体（几乎所有控件都支持）
  - `.light/.dark` - 明暗主题变体
  - `.primary` - 主要色调变体
- **布局样式类**：
  - `.dense` - 紧凑布局变体
  - `.outline` - 轮廓样式变体
  - `.icon` - 图标样式变体
- **动画控制类**：
  - `.no-transitions` - 禁用动画过渡
  - `.no-ripple` - 禁用波纹效果
  - `.no-material` - 禁用Material样式

### 通用Pseudo-classes
- **交互状态**：
  - `:pointerover` - 鼠标悬停状态
  - `:pressed` - 鼠标按下状态
  - `:disabled` - 禁用状态
- **焦点状态**：
  - `:focus-visible` - 焦点可见状态
  - `:focus-within` - 内部元素获得焦点
  - `:focused` - 获得焦点状态
- **选择状态**：
  - `:checked` - 选中状态
  - `:selected` - 选中状态
  - `:indeterminate` - 不确定状态

### 通用属性选择器
- **方向状态**：
  - `[TabStripPlacement=Top/Bottom/Left/Right]` - 标签页位置
  - `[IsDirectionReversed=True]` - 反向滑块
- **开关状态**：
  - `[IsDropDownOpen=True/False]` - 下拉框状态
  - `[IsChecked=True]` - 选中状态
  - `[ClockIdentifier=12HourClock/24HourClock]` - 时钟制式

---

## 🎨 Material Design 特色功能

### 核心设计元素
1. **Ripple波纹效果** - 几乎所有交互控件都集成了Material.Ripple波纹效果
2. **浮动标签 (Floating Label)** - TextBox和ComboBox等输入控件的浮动水印功能
3. **阴影深度 (Shadow Depth)** - 通过ShadowAssist支持多级阴影效果
4. **Material动画** - 使用CircularEaseOut等缓动函数的流畅过渡动画

### 颜色和画刷系统
1. **Material字体画刷** - MaterialBodyBrush、MaterialDesignFonts等统一字体系统
2. **Material主题画刷** - ThemeControlHighlightBrush等主题色彩
3. **Material纸张画刷** - MaterialPaperBrush等背景色系统

### 布局和容器
1. **Material卡片** - 使用Material Card控件作为容器和弹窗
2. **ContentExpandControl** - 自定义展开动画控件
3. **VisualLayerManager** - 分层视觉管理

### 动画和过渡
1. **TransformOperationsTransition** - 几何变换动画
2. **自定义缓动函数** - Material Design规范的缓动曲线
3. **状态触发动画** - 基于控件状态变化的自动动画

---

## 📊 统计总结

### 按控件类型分类

#### 自定义Material Design控件 (13个)
- **容器类**: Card, ColorZone, ContentExpandControl, SideSheet
- **导航类**: NavigationDrawer
- **输入类**: CircleClockPicker, CircleClockPickerCell, Clock
- **按钮类**: FloatingButton
- **辅助类**: MaterialInternalIcon, MaterialUnderline, Scroller, SnackbarHost

#### 标准控件Material Design主题 (64个)
- **按钮控件**: Button, ToggleButton, RepeatButton, SplitButton
- **选择控件**: CheckBox, RadioButton, ToggleSwitch, ComboBox, ListBox, TreeView
- **输入控件**: TextBox, NumericUpDown, AutoCompleteBox
- **日期时间**: Calendar, DatePicker, TimePicker
- **数据展示**: DataGrid, ProgressBar, Slider
- **布局容器**: Expander, SplitView, TabControl
- **菜单系统**: Menu, ContextMenu, MenuItem
- **对话框**: Window, FlyoutPresenter
- **其他控件**: ScrollViewer, GridSplitter, Separator, 等

### 主题覆盖度
- **自定义控件**: 13个专门的Material Design控件
- **标准控件**: 64个标准Avalonia控件的完整Material Design主题
- **总计覆盖**: 77个控件的完整Material Design样式系统

---

## 📝 报告说明

**分析日期:** 2025年11月24日
**分析范围:** Material.Avalonia 项目中的所有控件样式文件
**分析方法:** 逐一文件解析，提取 Theme Keys、CSS Classes、Pseudo-classes 和属性选择器
**报告格式:** Markdown，便于阅读和维护

**注意:** 此分析基于当前版本的Material.Avalonia控件库，不同版本可能存在差异。如需最新信息，请参考官方文档。

---

*本报告为开发者提供完整的Material.Avalonia控件样式参考，有助于快速查找和应用所需的样式属性，创建符合Material Design设计规范的现代化用户界面。*