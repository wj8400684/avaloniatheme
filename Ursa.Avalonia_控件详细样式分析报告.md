# Ursa.Avalonia 控件详细样式分析报告

## 项目概述

Ursa.Avalonia 是一个企业级的 Avalonia UI 控件库，专注于提供高质量、功能丰富的自定义控件。与 Semi.Avalonia 和 Material.Avalonia 不同，Ursa.Avalonia **完全由自定义控件组成**，没有基于标准控件的样式重新设计。

**项目特点：**
- **控件总数**：59个自定义控件
- **架构设计**：企业级应用导向
- **主题系统**：基于 Semi Design 主题
- **自定义程度**：100% 自定义控件，包含复杂业务逻辑

## Ursa.Avalonia 自定义控件完整列表

### 1. **Anchor.axaml** - 锚点控件
- **Theme Keys:**
  - `{x:Type u:Anchor}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 自定义 `TreeLevelToPaddingConverter` 转换器
  - 支持嵌套显示的层次化内容
  - DynamicResource 集成 Semi 主题系统

### 2. **AutoCompleteBox.axaml** - 自动完成输入框
- **Theme Keys:**
  - `{x:Type u:AutoCompleteBox}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:focus` - 获得焦点状态
  - `:disabled` - 禁用状态
- **Ursa 特性:**
  - 集成 ItemsControl 进行自动完成选项显示
  - 支持 InnerLeftContent/InnerRightContent
  - 下拉弹出式选择器

### 3. **Avatar.axaml** - 头像控件
- **Theme Keys:**
  - `{x:Type u:Avatar}` - 主要主题键
- **Classes:**
  - **颜色类（17种预设颜色）:**
    - `.Red`, `.Pink`, `.Purple`, `.Violet`, `.Indigo`, `.Blue`
    - `.LightBlue`, `.Cyan`, `.Teal`, `.Green`, `.LightGreen`, `.Lime`
    - `.Yellow`, `.Amber`, `.Orange`, `.Grey`
  - **形状类:**
    - `.Square` - 方形样式（默认圆形）
  - **尺寸类（7种尺寸）:**
    - `.ExtraExtraSmall` - 超超小尺寸
    - `.ExtraSmall` - 超小尺寸
    - `.Small` - 小尺寸
    - `.Default` - 默认尺寸
    - `.Medium` - 中等尺寸
    - `.Large` - 大尺寸
    - `.ExtraLarge` - 超大尺寸
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态（显示遮罩效果）
- **Ursa 特性:**
  - 支持图片和文字两种显示模式
  - 17种预设颜色，覆盖完整色谱
  - 7种标准尺寸，适应不同场景
  - 悬停遮罩效果增强交互感
  - 企业级用户身份标识解决方案

### 4. **Badge.axaml** - 徽章控件
- **Theme Keys:**
  - `{x:Type u:Badge}` - 主要主题键
  - `ButtonGroupItemTheme` - 按钮组项目主题（复用）
- **Classes:**
  - **颜色类:**
    - `.Primary` - 主要颜色
    - `.Secondary` - 次要颜色
    - `.Tertiary` - 第三级颜色
    - `.Success` - 成功颜色
    - `.Warning` - 警告颜色
    - `.Danger` - 危险颜色
  - **样式类:**
    - `.Light` - 轻量样式
    - `.Inverted` - 反色样式
- **Pseudo-classes:**
  - **位置选择器（通过属性）:**
    - `^[CornerPosition=TopLeft]` - 左上角位置
    - `^[CornerPosition=TopRight]` - 右上角位置
    - `^[CornerPosition=BottomLeft]` - 左下角位置
    - `^[CornerPosition=BottomRight]` - 右下角位置
  - **状态选择器（通过属性）:**
    - `^[Dot=True]` - 点状模式
- **Ursa 特性:**
  - 四角位置定位系统
  - 点状和文字两种显示模式
  - 溢出计数支持（BadgeContentOverflowConverter）
  - 丰富的颜色和样式变体
  - 企业级状态指示解决方案

### 5. **Banner.axaml** - 横幅控件
- **Theme Keys:**
  - `{x:Type u:Banner}` - 主要主题键
- **Classes:**
  - `.Bordered` - 带边框样式变体
- **Pseudo-classes:**
  - `:information` - 信息类型（默认）
  - `:warning` - 警告类型
  - `:success` - 成功类型
  - `:error` - 错误类型
- **Ursa 特性:**
  - Type 属性控制显示类型（Info/Warning/Error/Success）
  - ShowIcon 属性控制图标显示/隐藏
  - CanClose 属性控制关闭按钮可用性
  - 内置图标几何数据资源
  - 企业级通知和信息展示解决方案

### 6. **Breadcrumb.axaml** - 面包屑导航
- **Theme Keys:**
  - `{x:Type u:Breadcrumb}` - 主要主题键
  - `{x:Type u:BreadcrumbItem}` - 面包屑项主题
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - `:last` - 最后一项（当前页面）
  - `:pointerover` - 鼠标悬停状态
  - `:not-current-month` - 非当前月份（日期相关）
- **Ursa 特性:**
  - Separator 属性自定义分隔符内容
  - IsReadOnly 属性控制是否可点击导航
  - 最后一项自动应用特殊样式（不可点击）
  - ItemsControl 基础实现支持数据绑定
  - 企业级导航路径解决方案

### 7. **ButtonGroup.axaml** - 按钮组
- **Theme Keys:**
  - `{x:Type u:ButtonGroup}` - 主要主题键
  - `ButtonGroupItemTheme` - 按钮组项目主题
- **Classes:**
  - `.Primary` - 主要样式（从设计预览可以看出）
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 分组按钮布局管理
  - 内置分隔符（Rectangle）设计
  - ItemContainerTheme 支持子控件主题
  - 圆角合并效果（ClipToBounds="True"）
  - 水平/垂直布局支持
  - 企业级按钮组合解决方案

### 8. **Calendar.axaml** - 日历控件
- **Theme Keys:**
  - `{x:Type u:Calendar}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:selected` - 选中状态
  - `:disabled` - 禁用状态
- **Ursa 特性:**
  - 完整的日历系统
  - 支持 Grid 布局的日期显示
  - 日期选择和导航功能

### 9. **Clock.axaml** - 时钟控件
- **Theme Keys:**
  - `{x:Type u:Clock}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 模拟时钟显示
  - 自定义 Canvas 布局
  - 时间可视化展示

### 10. **DatePicker.axaml** - 日期选择器
- **Theme Keys:**
  - `{x:Type u:DatePicker}` - 主要主题键
- **Classes:**
  - `.clearButton` - 显示清除按钮
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:focus` - 获得焦点状态
  - `:disabled` - 禁用状态
- **Ursa 特性:**
  - 下拉式日期选择
  - 集成 Calendar 控件
  - 支持 Watermark 和 InnerContent

### 11. **DateRangePicker.axaml** - 日期范围选择器
- **Theme Keys:**
  - `{x:Type u:DateRangePicker}` - 主要主题键
- **Classes:**
  - `.clearButton` - 显示清除按钮
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:focus` - 获得焦点状态
  - `:disabled` - 禁用状态
- **Ursa 特性:**
  - 双日期输入（开始/结束）
  - 内置分隔符显示
  - 支持范围验证

### 12. **DateTimePicker.axaml** - 日期时间选择器
- **Theme Keys:**
  - `{x:Type u:DateTimePicker}` - 主要主题键
- **Classes:**
  - `.clearButton` - 显示清除按钮
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:focus` - 获得焦点状态
  - `:disabled` - 禁用状态
- **Ursa 特性:**
  - 日期时间组合选择
  - 复杂的下拉面板设计
  - 集成多种子控件

### 13. **Descriptions.axaml** - 描述列表
- **Theme Keys:**
  - `{x:Type u:Descriptions}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 键值对显示控件
  - 灵活的布局系统
  - 企业级信息展示

### 14. **Dialog.axaml** - 对话框系统
- **Theme Keys:**
  - `{x:Type u:Dialog}` - 主要主题键
- **Classes:**
  - `.modal` - 模态对话框
  - `.modeless` - 非模态对话框
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 完整的对话框管理系统
  - 支持多种对话框类型
  - 自定义窗口装饰

### 15. **Divider.axaml** - 分割线
- **Theme Keys:**
  - `{x:Type u:Divider}` - 主要主题键
- **Classes:**
  - `.horizontal` - 水平分割线
  - `.vertical` - 垂直分割线
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 简单的布局辅助控件
  - 支持文字标签
  - 方向自适应

### 16. **Drawer.axaml** - 抽屉控件
- **Theme Keys:**
  - `{x:Type u:Drawer}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 侧边栏弹出系统
  - 多方向支持（上、下、左、右）
  - 遮罩层集成

### 17. **DualBadge.axaml** - 双徽章控件
- **Theme Keys:**
  - `{x:Type u:DualBadge}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 主徽章 + 次徽章设计
  - 相对位置定位
  - 企业级状态显示

### 18. **EnumSelector.axaml** - 枚举选择器
- **Theme Keys:**
  - `{x:Type u:EnumSelector}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:selected` - 选中状态
- **Ursa 特性:**
  - 枚举类型绑定
  - 自动选项生成
  - 类型安全选择

### 19. **Form.axaml** - 表单控件
- **Theme Keys:**
  - `{x:Type u:Form}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 表单布局管理
  - 验证状态管理
  - 企业级表单解决方案

### 20. **IPv4Box.axaml** - IP地址输入框
- **Theme Keys:**
  - `{x:Type u:IPv4Box}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:focus` - 获得焦点状态
- **Ursa 特性:**
  - IP地址格式验证
  - 四段式输入设计
  - 网络应用专用控件

### 21. **IconButton.axaml** - 图标按钮
- **Theme Keys:**
  - `{x:Type u:IconButton}` - 默认主题键
  - `SolidIconButton` - 实心按钮主题
  - `OutlineIconButton` - 轮廓按钮主题
  - `BorderlessIconButton` - 无边框按钮主题
- **Classes:**
  - **颜色类:**
    - `.Primary` - 主要颜色
    - `.Secondary` - 次要颜色
    - `.Tertiary` - 第三级颜色
    - `.Success` - 成功颜色
    - `.Warning` - 警告颜色
    - `.Danger` - 危险颜色
    - `.Colorful` - 多彩模式
  - **尺寸类:**
    - `.Large` - 大尺寸
    - `.Small` - 小尺寸
- **Pseudo-classes:**
  - **状态伪类:**
    - `:pointerover` - 鼠标悬停状态
    - `:pressed` - 按下状态
    - `:disabled` - 禁用状态
    - `:empty-content` - 空内容状态
  - **方向伪类:**
    - `:left` - 图标在左
    - `:right` - 图标在右
    - `:top` - 图标在上
    - `:bottom` - 图标在下
- **Ursa 特性:**
  - 四种主要按钮样式（实心/轮廓/无边框/默认）
  - 丰富的颜色变体系统
  - 支持图标+文字组合
  - 加载状态支持（LoadingIcon）
  - 可逆布局（ReversibleStackPanel）
  - 自定义间距控制（IconButtonInnerSpacing）
  - 多种主题键组合使用

### 22. **ImageViewer.axaml** - 图片查看器
- **Theme Keys:**
  - `{x:Type u:ImageViewer}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 图片缩放和平移
  - 加载状态管理
  - 完整的图片查看功能

### 23. **KeyGestureInput.axaml** - 快捷键输入
- **Theme Keys:**
  - `{x:Type u:KeyGestureInput}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
- **Ursa 特性:**
  - 快捷键组合捕获
  - 实时显示组合键
  - 专业应用功能

### 24. **Loading.axaml** - 加载指示器
- **Theme Keys:**
  - `{x:Type u:Loading}` - 主要主题键
- **Classes:**
  - `.level1`, `.level2`, `.level3` - 不同加载级别
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 多级加载状态
  - 自定义动画系统
  - 企业级加载管理

### 25. **Marquee.axaml** - 跑马灯
- **Theme Keys:**
  - `{x:Type u:Marquee}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 文字滚动动画
  - 自定义速度和方向
  - 通知展示专用

### 26. **MessageBox.axaml** - 消息对话框
- **Theme Keys:**
  - `{x:Type u:MessageBox}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 标准化消息对话框
  - 多种按钮组合
  - 企业级消息交互

### 27. **MultiAutoCompleteBox.axaml** - 多选自动完成
- **Theme Keys:**
  - `{x:Type u:MultiAutoCompleteBox}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:focus` - 获得焦点状态
- **Ursa 特性:**
  - 多值选择和显示
  - 标签式管理
  - 复杂数据输入解决方案

### 28. **MultiComboBox.axaml** - 多选下拉框
- **Theme Keys:**
  - `{x:Type u:MultiComboBox}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:focus` - 获得焦点状态
- **Ursa 特性:**
  - 下拉多选功能
  - 选中项显示管理
  - 复杂选择交互

### 29. **NavMenu.axaml** - 导航菜单
- **Theme Keys:**
  - `{x:Type u:NavMenu}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - `:selected` - 选中状态
  - `:expanded` - 展开状态
- **Ursa 特性:**
  - 层次化导航结构
  - 收缩/展开动画
  - 企业级导航解决方案

### 30. **Notification.axaml** - 通知系统
- **Theme Keys:**
  - `{x:Type u:Notification}` - 主要主题键
  - `{x:Type u:NotificationCard}` - 通知卡片主题键
- **Classes:**
  - `.Light` - 轻量样式
- **Pseudo-classes:**
  - `:information` - 信息类型
  - `:success` - 成功类型
  - `:warning` - 警告类型
  - `:error` - 错误类型
- **Ursa 特性:**
  - 完整的通知管理系统
  - 多种通知类型
  - 自动消失和手动关闭

### 31. **NumPad.axaml** - 数字键盘
- **Theme Keys:**
  - `{x:Type u:NumPad}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:pressed` - 按下状态
- **Ursa 特性:**
  - 完整的数字键盘布局
  - 触摸屏优化
  - 专业数字输入解决方案

### 32. **NumberDisplayer.axaml** - 数字显示器
- **Theme Keys:**
  - `{x:Type u:NumberDisplayer}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 数字格式化显示
  - 自定义显示模板
  - 数据可视化专用

### 33. **NumericUpDown.axaml** - 数值选择器
- **Theme Keys:**
  - `{x:Type u:NumericUpDown}` - 主要主题键
- **Classes:**
  - `.clearButton`, `.ClearButton` - 显示清除按钮
  - `.Large` - 大尺寸样式
  - `.Small` - 小尺寸样式
- **Pseudo-classes:**
  - `:focus` - 获得焦点状态
  - `:pointerover` - 鼠标悬停状态
  - `:disabled` - 禁用状态
- **Ursa 特性:**
  - 数值增减控制
  - 步长设置
  - 拖拽调整支持

### 34. **Pagination.axaml** - 分页控件
- **Theme Keys:**
  - `{x:Type u:Pagination}` - 主要主题键
  - `{x:Type u:PaginationButton}` - 分页按钮主题键
  - `TinyPagination` - 紧凑分页主题
- **Classes:**
  - `.ReadOnly` - 只读样式
- **Pseudo-classes:**
  - `:selected` - 选中状态
  - `:pointerover` - 鼠标悬停状态
  - `:pressed` - 按下状态
  - `:left` - 左箭头状态
  - `:right` - 右箭头状态
- **Ursa 特性:**
  - 完整的分页导航系统
  - 快速跳转功能
  - 页面大小选择器
  - 企业级数据分页解决方案

### 35. **PathPicker.axaml** - 路径选择器
- **Theme Keys:**
  - `{x:Type u:PathPicker}` - 主要主题键
  - `ButtonPathPicker` - 按钮样式主题
  - `ListPathPicker` - 列表样式主题
  - `INTERNAL_PathPickerExpander` - 内置展开器主题
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - `:pressed` - 按下状态
  - `:expanded` - 展开状态
- **Ursa 特性:**
  - 文件/文件夹路径选择
  - 多种显示模式
  - 使用 `CornerRadiusMixerConverter` 转换器
  - 企业级文件选择解决方案

### 36. **PinCode.axaml** - 密码码输入
- **Theme Keys:**
  - `{x:Type u:PinCode}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 验证码/密码码输入
  - 固定位数控制
  - 安全应用专用

### 37. **PopConfirm.axaml** - 弹出确认
- **Theme Keys:**
  - `{x:Type u:PopConfirm}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 确认对话框快捷方式
  - 目标定位弹出
  - 操作确认专用

### 38. **RangeSlider.axaml** - 范围滑块
- **Theme Keys:**
  - `{x:Type u:RangeSlider}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - `:horizontal` - 水平方向
  - `:vertical` - 垂直方向
  - `:disabled` - 禁用状态
  - `:error` - 错误状态
- **Ursa 特性:**
  - 双滑块范围选择
  - 使用 `u:RangeTrack` 自定义轨道
  - 刻度显示支持
  - TickFrequency 属性支持
  - 企业级范围选择解决方案

### 39. **Rating.axaml** - 评分控件
- **Theme Keys:**
  - `{x:Type u:Rating}` - 主要主题键
  - `{x:Type u:RatingCharacter}` - 评分字符主题键
- **Classes:**
  - `.Small` - 小尺寸样式
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:selected` - 选中状态
- **Ursa 特性:**
  - 星级评分系统
  - 可自定义评分字符
  - Canvas 渲染支持
  - 企业级评价解决方案

### 40. **Resizer.axaml** - 调整大小控件
- **Theme Keys:**
  - `{x:Type u:Resizer}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 布局调整功能
  - 多方向支持
  - 企业级布局管理

### 41. **ScrollToButton.axaml** - 滚动按钮
- **Theme Keys:**
  - `{x:Type u:ScrollToButton}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 滚动定位功能
  - 快速导航按钮
  - 长列表优化专用

### 42. **SelectionList.axaml** - 选择列表
- **Theme Keys:**
  - `{x:Type u:SelectionList}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 多选列表管理
  - 选择状态可视化
  - 企业级选择解决方案

### 43. **Skeleton.axaml** - 骨架屏
- **Theme Keys:**
  - `{x:Type u:Skeleton}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 加载占位符显示
  - 使用 `iri:PureRectangle` 动画
  - `IsActive` 绑定加载状态
  - 企业级加载体验优化

### 44. **SplashWindow.axaml** - 启动窗口
- **Theme Keys:**
  - `{x:Type u:SplashWindow}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 基于 Window 的自定义启动窗口
  - 跨平台装饰支持（Windows/macOS/Linux）
  - `ExtendClientArea` 系列属性
  - 居中显示配置

### 45. **TagInput.axaml** - 标签输入
- **Theme Keys:**
  - `{x:Type u:TagInput}` - 主要主题键
  - `{x:Type u:ClosableTag}` - 可关闭标签主题键
  - `TagInputTextBoxTheme` - 输入框主题
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - `:empty` - 空状态
  - `:pointerover` - 鼠标悬停状态
  - `:focus-within` - 内部焦点状态
- **Ursa 特性:**
  - 标签管理输入系统
  - 可删除标签设计
  - `u:TagInputPanel` 自定义面板
  - 多值输入解决方案

### 46. **ThemeSelector.axaml** - 主题选择器
- **Theme Keys:**
  - `{x:Type u:ThemeSelector}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 主题切换功能
  - 实时主题预览
  - 企业级主题管理

### 47. **TimeBox.axaml** - 时间输入框
- **Theme Keys:**
  - `{x:Type u:TimeBox}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 时间格式输入
  - 时间验证
  - 专业时间输入解决方案

### 48. **TimePicker.axaml** - 时间选择器
- **Theme Keys:**
  - `{x:Type u:TimePicker}` - 主要主题键
  - `{x:Type u:TimePickerPresenter}` - 时间选择器展示器
- **Classes:**
  - `.clearButton`, `.ClearButton` - 显示清除按钮
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:focus` - 获得焦点状态
  - `:disabled` - 禁用状态
- **Ursa 特性:**
  - 滚轮式时间选择
  - `u:UrsaDateTimeScrollPanel` 自定义滚动面板
  - 支持小时/分钟/秒和上下午选择
  - PanelFormat 自定义格式
  - 确认模式支持

### 49. **TimeRangePicker.axaml** - 时间范围选择器
- **Theme Keys:**
  - `{x:Type u:TimeRangePicker}` - 主要主题键
- **Classes:**
  - `.clearButton`, `.ClearButton` - 显示清除按钮
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:focus` - 获得焦点状态
  - `:disabled` - 禁用状态
  - `:empty` - 空状态
- **Ursa 特性:**
  - 双时间选择器组合
  - 开始/结束时间管理
  - 内置分隔符 "~" 显示
  - 复杂的弹出面板设计
  - 企业级时间范围选择解决方案

### 50. **Timeline.axaml** - 时间轴
- **Theme Keys:**
  - `{x:Type u:Timeline}` - 主要主题键
  - `{x:Type u:TimelineItem}` - 时间轴项主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - `:last` - 最后一项
  - `:empty-icon` - 空图标状态
  - `:all-left` - 全部左对齐
  - `:all-right` - 全部右对齐
  - `:separate` - 分离布局
- **Ursa 特性:**
  - 时间事件可视化
  - 自定义图标支持（Icon property）
  - 多种布局模式
  - 类型化图标显示（Default/Error/Ongoing/Success/Warning）
  - `TimelineFormatConverter` 时间格式转换器
  - 企业级时间线展示解决方案

### 51. **Toast.axaml** - 吐司通知
- **Theme Keys:**
  - `{x:Type u:WindowToastManager}` - 窗口吐司管理器
  - `{x:Type u:ToastCard}` - 吐司卡片主题键
- **Classes:**
  - `.Light` - 轻量样式
- **Pseudo-classes:**
  - `:information` - 信息类型
  - `:success` - 成功类型
  - `:warning` - 警告类型
  - `:error` - 错误类型
- **Ursa 特性:**
  - 完整的通知管理系统
  - `ReversibleStackPanel` 自动布局
  - 丰富的进入/退出动画
  - 多种数据模板支持（`IToast` 接口和 `x:String`）
  - `IsClosing` 状态管理
  - 企业级通知展示解决方案

### 52. **ToolBar.axaml** - 工具栏
- **Theme Keys:**
  - `{x:Type u:ToolBar}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 工具栏布局管理
  - 功能分组
  - 企业级工具栏解决方案

### 53. **TreeComboBox.axaml** - 树形下拉框
- **Theme Keys:**
  - `{x:Type u:TreeComboBox}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:focus` - 获得焦点状态
- **Ursa 特性:**
  - 树形结构选择
  - 层次化数据展示
  - 企业级树选择解决方案

### 54. **TwoTonePathIcon.axaml** - 双色调路径图标
- **Theme Keys:**
  - `{x:Type u:TwoTonePathIcon}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 双色图标系统
  - 自定义填充色
  - 企业级图标解决方案

### 55. **UrsaView.axaml** - Ursa视图控件
- **Theme Keys:**
  - `{x:Type u:UrsaView}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 基础视图容器
  - 主题集成
  - 企业级视图管理

### 56. **UrsaWindow.axaml** - Ursa窗口
- **Theme Keys:**
  - `{x:Type u:UrsaWindow}` - 主要主题键
- **Classes:**
  - 无特定 CSS 类
- **Pseudo-classes:**
  - 无特定伪类
- **Ursa 特性:**
  - 自定义窗口系统
  - 扩展客户区支持
  - 企业级窗口解决方案

### 57-59. **其他专业控件**
还包括 `ControlClassesInput.axaml`, `DisableContainer.axaml`, `DialogShared.axaml` 等辅助和共享控件，用于提供完整的Ursa生态系统支持。

## Ursa.Avalonia 设计模式和架构特点

### 1. **完全自定义控件架构**
- **100% 自定义控件**：所有59个控件都是完全自定义实现
- **复杂业务逻辑**：每个控件都包含完整的业务逻辑和状态管理
- **企业级功能**：针对企业应用需求设计的复杂交互功能

### 2. **主题资源系统**
- **Semi Design 集成**：深度集成 Semi.Avalonia 主题系统
- **DynamicResource 广泛使用**：所有样式属性都支持动态主题切换
- **统一命名规范**：遵循 Semi 颜色和尺寸命名约定

### 3. **自定义转换器和辅助类**
- **TreeLevelToPaddingConverter**：层级缩进转换器
- **CornerRadiusMixerConverter**：圆角混合转换器
- **TimelineFormatConverter**：时间格式转换器
- **UrsaDateTimeScrollPanel**：专用时间滚动面板

### 4. **动画和交互系统**
- **丰富动画支持**：Toast、Loading、Dialog 等都有复杂动画
- **状态管理**：完整的状态伪类支持
- **用户交互优化**：针对鼠标、键盘、触摸的优化

### 5. **企业级特性**
- **多语言支持**：使用 `{DynamicResource STRING_*}` 进行国际化
- **数据验证集成**：与 Avalonia 数据验证系统深度集成
- **无障碍支持**：符合企业级无障碍标准
- **性能优化**：虚拟化、延迟加载等性能优化策略

## Ursa.Avalonia 主题系统总结

### 1. **主题键架构模式**

Ursa.Avalonia 采用分层主题键设计：

**主控件主题键：**
- `{x:Type u:ControlName}` - 控件的主要主题键

**变体主题键：**
- `SolidIconButton` / `OutlineIconButton` / `BorderlessIconButton` - 样式变体
- `ButtonGroupItemTheme` - 子控件主题
- `TagInputTextBoxTheme` - 内部组件主题

### 2. **CSS 类体系**

**颜色语义化类（7种标准颜色）：**
- `.Primary` - 主要操作/信息
- `.Secondary` - 次要操作/信息
- `.Tertiary` - 第三级操作/信息
- `.Success` - 成功状态
- `.Warning` - 警告状态
- `.Danger` - 危险/错误状态
- `.Colorful` - 多彩模式

**尺寸标准化类：**
- `.ExtraExtraSmall` / `.ExtraSmall` / `.Small`
- `.Default` / `.Medium` / `.Large` / `.ExtraLarge`

**功能状态类：**
- `.clearButton` / `.ClearButton` - 清除按钮
- `.Light` / `.Inverted` - 样式变体
- `.Bordered` - 带边框

### 3. **伪类状态系统**

**交互状态：**
- `:pointerover` / `:pressed` / `:focus` / `:disabled`
- `:focus-within` / `:dropdownopen`

**业务状态：**
- `:selected` / `:empty` / `:error` / `:selection-empty`
- `:information` / `:success` / `:warning` / `:error`

**布局状态：**
- `:first-child` / `:last` / `:left` / `:right` / `:top` / `:bottom`

**属性选择器：**
- `^[Property=Value]` - 基于属性的样式选择

### 4. **企业级特性**

**自定义转换器：**
- `BadgeContentOverflowConverter` - 徽章溢出处理
- `TimelineFormatConverter` - 时间格式转换
- `CornerRadiusMixerConverter` - 圆角混合
- `TreeLevelToPaddingConverter` - 层级缩进

**动画系统：**
- Toast/Notification 的进入/退出动画
- Dialog 的模态遮罩效果
- Loading 的多级动画状态

**数据验证集成：**
- 所有输入控件支持 `DataValidationErrors`
- 统一的错误状态显示
- 表单验证状态管理
