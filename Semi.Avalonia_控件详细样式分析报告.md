# Semi.Avalonia 控件库详细样式分析报告

## 📋 报告概述

本报告详细分析了 Semi.Avalonia 控件库中每个控件的样式属性，包括：

- **主题键 (Theme Keys)** - x:Key 属性定义的样式主题
- **样式类 (CSS Classes)** - 控件的样式类选择器，以 `.` 开头
- **伪类选择器 (Pseudo-classes)** - 控件状态选择器，以 `:` 开头

### ⚠️ 重要说明

**本报告基于 Avalonia UI 框架**，不是 WPF：
- Avalonia 使用 CSS 样式选择器语法
- `:pointerover`, `:pressed`, `:disabled` 等是 **伪类选择器** (Pseudo-classes)，不是 WPF 触发器
- 样式选择器遵循 CSS 选择器规范，如 `^.Primary` 表示具有 Primary 类的控件

---

## 🎯 控件详细分析

### 1. **AdornerLayer.axaml** - 装饰层控件
- **Theme Keys:**
  - `{x:Type AdornerLayer}` - 装饰层控件默认主题
  - `AdornerLayerBorder` - 装饰层边框主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 用于管理装饰器层的布局和渲染

---

### 2. **AutoCompleteBox.axaml** - 自动完成文本框
- **Theme Keys:**
  - `{x:Type AutoCompleteBox}` - 自动完成文本框默认主题
- **CSS Classes:**
  - `Large` - 大尺寸样式
  - `Small` - 小尺寸样式
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:focus` - 获得焦点状态
  - `:disabled` - 禁用状态
  - `:dropdownopen` - 下拉框打开状态
- **说明:** 提供自动完成功能的文本输入控件

---

### 3. **Border.axaml** - 边框控件
- **Theme Keys:**
  - `CardBorder` - 卡片边框主题
- **CSS Classes:**
  - `Primary` - 主要颜色样式
  - `Secondary` - 次要颜色样式
  - `Tertiary` - 第三颜色样式
  - `Success` - 成功颜色样式
  - `Warning` - 警告颜色样式
  - `Danger` - 危险颜色样式
  - `Bordered` - 带边框样式
- **Pseudo-classes:** 无
- **说明:** 用于创建带边框的容器控件

---

### 4. **Button.axaml** - 按钮控件
- **Theme Keys:**
  - `{x:Type Button}` - 按钮控件默认主题
  - `SolidButton` - 实心按钮主题
  - `OutlineButton` - 轮廓按钮主题
  - `BorderlessButton` - 无边框按钮主题
  - `InnerIconButton` - 内部图标按钮主题
- **CSS Classes:**
  - **颜色类:** `Primary`, `Secondary`, `Tertiary`, `Success`, `Warning`, `Danger`
  - **样式类:** `Colorful` - 多彩样式
  - **尺寸类:** `Large`, `Small`
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:pressed` - 鼠标按下状态
  - `:disabled` - 禁用状态
  - `:focus` - 获得焦点状态
- **说明:** 最常用的交互控件，支持多种主题和样式

---

### 5. **ButtonSpinner.axaml** - 按钮旋转器
- **Theme Keys:**
  - `{x:Type ButtonSpinner}` - 按钮旋转器默认主题
  - `ButtonSpinnerRepeatButton` - 旋转按钮主题
- **CSS Classes:** 无
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:pressed` - 鼠标按下状态
  - `:disabled` - 禁用状态
- **说明:** 用于数值增减的旋转按钮控件

---

### 6. **Calendar.axaml** - 日历控件
- **Theme Keys:**
  - `{x:Type Calendar}` - 日历控件默认主题
  - `{x:Type CalendarItem}` - 日历项主题
  - `{x:Type CalendarButton}` - 日历按钮主题
  - `{x:Type CalendarDayButton}` - 日历日期按钮主题
- **CSS Classes:** 无
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:pressed` - 鼠标按下状态
  - `:disabled` - 禁用状态
  - `:selected` - 选中状态
  - `:today` - 今天状态
  - `:othermonth` - 其他月份状态
- **说明:** 完整的日历显示和选择控件

---

### 7. **CalendarDatePicker.axaml** - 日历日期选择器
- **Theme Keys:**
  - `{x:Type CalendarDatePicker}` - 日历日期选择器默认主题
- **CSS Classes:**
  - `Large` - 大尺寸样式
  - `Small` - 小尺寸样式
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:focus` - 获得焦点状态
  - `:disabled` - 禁用状态
  - `:dropdownopen` - 下拉框打开状态
- **说明:** 结合文本框和日历的日期选择控件

---

### 8. **CaptionButtons.axaml** - 标题栏按钮
- **Theme Keys:**
  - `{x:Type CaptionButtons}` - 标题栏按钮默认主题
  - `CaptionButton` - 单个标题栏按钮主题
- **CSS Classes:** 无
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:pressed` - 鼠标按下状态
  - `:active` - 激活状态
- **说明:** 窗口标题栏的最小化、最大化、关闭按钮

---

### 9. **Carousel.axaml** - 轮播控件
- **Theme Keys:**
  - `{x:Type Carousel}` - 轮播控件默认主题
  - `CarouselIndicatorDotListBoxItem` - 轮播指示器点主题
- **CSS Classes:** 无
- **Pseudo-classes:**
  - `:selected` - 选中状态
  - `:pointerover` - 鼠标悬停状态
- **说明:** 用于创建图片或内容轮播展示

---

### 10. **CheckBox.axaml** - 复选框
- **Theme Keys:**
  - `{x:Type CheckBox}` - 复选框默认主题
  - `SimpleCheckBox` - 简单复选框主题
  - `CardCheckBox` - 卡片复选框主题
  - `PureCardCheckBox` - 纯卡片复选框主题
- **CSS Classes:**
  - `Primary` - 主要颜色样式
  - `Secondary` - 次要颜色样式
  - `Tertiary` - 第三颜色样式
  - `Success` - 成功颜色样式
  - `Warning` - 警告颜色样式
  - `Danger` - 危险颜色样式
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:pressed` - 鼠标按下状态
  - `:disabled` - 禁用状态
  - `:focus` - 获得焦点状态
  - `:checked` - 选中状态
  - `:unchecked` - 未选中状态
  - `:indeterminate` - 不确定状态
- **说明:** 多选控件，支持三种状态

---

### 11. **ComboBox.axaml** - 组合框
- **Theme Keys:**
  - `{x:Type ComboBox}` - 组合框默认主题
  - `SemiSplitButtonElement` - Semi 分割按钮元素主题
- **CSS Classes:**
  - `Primary` - 主要颜色样式
  - `Secondary` - 次要颜色样式
  - `Tertiary` - 第三颜色样式
  - `Success` - 成功颜色样式
  - `Warning` - 警告颜色样式
  - `Danger` - 危险颜色样式
  - `Large` - 大尺寸样式
  - `Small` - 小尺寸样式
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:focus` - 获得焦点状态
  - `:disabled` - 禁用状态
  - `:dropdownopen` - 下拉框打开状态
- **说明:** 下拉选择控件

---

### 12. **ContextMenu.axaml** - 上下文菜单
- **Theme Keys:**
  - `{x:Type ContextMenu}` - 上下文菜单默认主题
- **CSS Classes:** 无
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:pressed` - 鼠标按下状态
  - `:disabled` - 禁用状态
- **说明:** 右键菜单控件

---

### 13. **DataValidationErrors.axaml** - 数据验证错误
- **Theme Keys:**
  - `{x:Type DataValidationErrors}` - 数据验证错误默认主题
  - `SilentDataValidationErrors` - 静默数据验证错误主题
  - `TooltipDataValidationErrors` - 工具提示数据验证错误主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 用于显示数据验证错误信息

---

### 14. **DatePicker.axaml** - 日期选择器
- **Theme Keys:**
  - `{x:Type DatePicker}` - 日期选择器默认主题
- **CSS Classes:**
  - `Large` - 大尺寸样式
  - `Small` - 小尺寸样式
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:focus` - 获得焦点状态
  - `:disabled` - 禁用状态
- **说明:** 专用日期选择控件

---

### 15. **DateTimePickerShared.axaml** - 日期时间选择器共享样式
- **Theme Keys:** 无 (包含共享样式定义)
- **CSS Classes:** 无
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:focus` - 获得焦点状态
  - `:disabled` - 禁用状态
- **说明:** 日期时间选择器的共享样式定义

---

### 16. **DropDownButton.axaml** - 下拉按钮
- **Theme Keys:**
  - `{x:Type DropDownButton}` - 下拉按钮默认主题
- **CSS Classes:**
  - `Primary` - 主要颜色样式
  - `Secondary` - 次要颜色样式
  - `Tertiary` - 第三颜色样式
  - `Success` - 成功颜色样式
  - `Warning` - 警告颜色样式
  - `Danger` - 危险颜色样式
  - `Large` - 大尺寸样式
  - `Small` - 小尺寸样式
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:pressed` - 鼠标按下状态
  - `:disabled` - 禁用状态
  - `:dropdownopen` - 下拉框打开状态
- **说明:** 带下拉菜单的按钮

---

### 17. **EmbeddableControlRoot.axaml** - 可嵌入控件根
- **Theme Keys:**
  - `{x:Type EmbeddableControlRoot}` - 可嵌入控件根默认主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 用于可嵌入控件的根容器

---

### 18. **Expander.axaml** - 展开器
- **Theme Keys:**
  - `{x:Type Expander}` - 展开器默认主题
- **CSS Classes:**
  - `Primary` - 主要颜色样式
  - `Large` - 大尺寸样式
  - `Small` - 小尺寸样式
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:expanded` - 展开状态
  - `:collapsed` - 折叠状态
- **说明:** 可展开/折叠的内容容器

---

### 19. **FlyoutPresenter.axaml** - 弹出框展示器
- **Theme Keys:**
  - `{x:Type FlyoutPresenter}` - 弹出框展示器默认主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 弹出框内容的展示器

---

### 20. **GridSplitter.axaml** - 网格分割器
- **Theme Keys:**
  - `{x:Type GridSplitter}` - 网格分割器默认主题
- **CSS Classes:** 无
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:pressed` - 鼠标按下状态
  - `:disabled` - 禁用状态
  - `:horizontal` - 水平方向状态
  - `:vertical` - 垂直方向状态
- **说明:** 用于分割网格布局的控件

---

### 21. **HeaderedContentControl.axaml** - 标题内容控件
- **Theme Keys:**
  - `{x:Type HeaderedContentControl}` - 标题内容控件默认主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 带标题的内容控件基类

---

### 22. **HyperlinkButton.axaml** - 超链接按钮
- **Theme Keys:**
  - `{x:Type HyperlinkButton}` - 超链接按钮默认主题
- **CSS Classes:**
  - `Primary` - 主要颜色样式
  - `Secondary` - 次要颜色样式
  - `Success` - 成功颜色样式
  - `Warning` - 警告颜色样式
  - `Danger` - 危险颜色样式
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:pressed` - 鼠标按下状态
  - `:disabled` - 禁用状态
  - `:visited` - 已访问状态
- **说明:** 具有超链接外观和行为的按钮

---

### 23. **ItemsControl.axaml** - 项控件
- **Theme Keys:**
  - `{x:Type ItemsControl}` - 项控件默认主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 显示项目集合的控件基类

---

### 24. **Label.axaml** - 标签
- **Theme Keys:**
  - `{x:Type Label}` - 标签默认主题
- **CSS Classes:**
  - **基础颜色类:** `Primary`, `Secondary`, `Tertiary`, `Success`, `Warning`, `Danger`
  - **扩展颜色类:** `Red`, `Pink`, `Purple`, `Violet`, `Indigo`, `Blue`, `LightBlue`, `Cyan`, `Teal`, `Green`, `LightGreen`, `Lime`, `Yellow`, `Amber`, `Orange`, `Grey`
  - **尺寸类:** `Large`, `Small`
  - **样式类:** `Code`, `Mark`
- **Pseudo-classes:** 无
- **说明:** 用于显示文本标签的控件

---

### 25. **ListBox.axaml** - 列表框
- **Theme Keys:**
  - `{x:Type ListBox}` - 列表框默认主题
  - `{x:Type ListBoxItem}` - 列表框项主题
- **CSS Classes:**
  - `Primary` - 主要颜色样式
  - `Secondary` - 次要颜色样式
  - `Tertiary` - 第三颜色样式
  - `Success` - 成功颜色样式
  - `Warning` - 警告颜色样式
  - `Danger` - 危险颜色样式
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:pressed` - 鼠标按下状态
  - `:disabled` - 禁用状态
  - `:selected` - 选中状态
  - `:focus` - 获得焦点状态
- **说明:** 显示可选择项目列表的控件

---

### 26. **ManagedFileChooser.axaml** - 托管文件选择器
- **Theme Keys:**
  - `{x:Type ManagedFileChooser}` - 托管文件选择器默认主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 文件选择对话框控件

---

### 27. **Menu.axaml** - 菜单
- **Theme Keys:**
  - `{x:Type Menu}` - 菜单默认主题
- **CSS Classes:** 无
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:pressed` - 鼠标按下状态
  - `:disabled` - 禁用状态
  - `:selected` - 选中状态
- **说明:** 应用程序菜单控件

---

### 28. **MenuFlyoutPresenter.axaml** - 菜单弹出框展示器
- **Theme Keys:**
  - `{x:Type MenuFlyoutPresenter}` - 菜单弹出框展示器默认主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 菜单弹出框内容的展示器

---

### 29. **NotificationCard.axaml** - 通知卡片
- **Theme Keys:**
  - `{x:Type NotificationCard}` - 通知卡片默认主题
- **CSS Classes:**
  - `Primary` - 主要颜色样式
  - `Secondary` - 次要颜色样式
  - `Tertiary` - 第三颜色样式
  - `Success` - 成功颜色样式
  - `Warning` - 警告颜色样式
  - `Danger` - 危险颜色样式
  - `Info` - 信息样式
- **Pseudo-classes:** 无
- **说明:** 用于显示通知信息的卡片控件

---

### 30. **NumericUpDown.axaml** - 数值上下控件
- **Theme Keys:**
  - `{x:Type NumericUpDown}` - 数值上下控件默认主题
- **CSS Classes:**
  - `Large` - 大尺寸样式
  - `Small` - 小尺寸样式
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:focus` - 获得焦点状态
  - `:disabled` - 禁用状态
- **说明:** 用于输入数值的控件，带增减按钮

---

### 31. **PathIcon.axaml** - 路径图标
- **Theme Keys:**
  - `{x:Type PathIcon}` - 路径图标默认主题
  - `InnerPathIcon` - 内部路径图标主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 基于路径矢量数据的图标控件

---

### 32. **Popup.axaml** - 弹出框
- **Theme Keys:**
  - `{x:Type Popup}` - 弹出框默认主题
  - `{x:Type PopupRoot}` - 弹出框根主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 弹出框容器控件

---

### 33. **ProgressBar.axaml** - 进度条
- **Theme Keys:**
  - `{x:Type ProgressBar}` - 进度条默认主题
  - `ProgressRing` - 进度环主题
- **CSS Classes:**
  - `Primary` - 主要颜色样式
  - `Secondary` - 次要颜色样式
  - `Tertiary` - 第三颜色样式
  - `Success` - 成功颜色样式
  - `Warning` - 警告颜色样式
  - `Danger` - 危险颜色样式
  - `Large` - 大尺寸样式
  - `Small` - 小尺寸样式
- **Pseudo-classes:**
  - `:indeterminate` - 不确定状态
  - `:disabled` - 禁用状态
- **说明:** 显示进度信息的控件

---

### 34. **RadioButton.axaml** - 单选按钮
- **Theme Keys:**
  - `{x:Type RadioButton}` - 单选按钮默认主题
  - `ButtonRadioButton` - 按钮式单选按钮主题
  - `CardRadioButton` - 卡片单选按钮主题
  - `PureCardRadioButton` - 纯卡片单选按钮主题
  - `RadioButtonGroupBorder` - 单选按钮组边框主题
- **CSS Classes:**
  - `Primary` - 主要颜色样式
  - `Secondary` - 次要颜色样式
  - `Tertiary` - 第三颜色样式
  - `Success` - 成功颜色样式
  - `Warning` - 警告颜色样式
  - `Danger` - 危险颜色样式
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:pressed` - 鼠标按下状态
  - `:disabled` - 禁用状态
  - `:focus` - 获得焦点状态
  - `:checked` - 选中状态
  - `:unchecked` - 未选中状态
- **说明:** 单选控件，一组中只能选择一个

---

### 35. **RefreshContainer.axaml** - 刷新容器
- **Theme Keys:**
  - `{x:Type RefreshContainer}` - 刷新容器默认主题
  - `{x:Type RefreshVisualizer}` - 刷新可视化器主题
- **CSS Classes:** 无
- **Pseudo-classes:**
  - `:refreshing` - 刷新状态
  - `:pointerover` - 鼠标悬停状态
- **说明:** 支持下拉刷新的容器控件

---

### 36. **RepeatButton.axaml** - 重复按钮
- **Theme Keys:**
  - `{x:Type RepeatButton}` - 重复按钮默认主题
- **CSS Classes:** 无
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:pressed` - 鼠标按下状态
  - `:disabled` - 禁用状态
- **说明:** 按住时重复触发的按钮

---

### 37. **ScrollViewer.axaml** - 滚动查看器
- **Theme Keys:**
  - `{x:Type ScrollViewer}` - 滚动查看器默认主题
  - `{x:Type ScrollContentPresenter}` - 滚动内容呈现器主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 提供滚动功能的容器控件

---

### 38. **SelectableTextBlock.axaml** - 可选择文本块
- **Theme Keys:**
  - `{x:Type SelectableTextBlock}` - 可选择文本块默认主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 可选择文本的文本块控件

---

### 39. **Slider.axaml** - 滑块
- **Theme Keys:**
  - `{x:Type Slider}` - 滑块默认主题
  - `SliderHorizontalRepeatButton` - 滑块水平重复按钮主题
  - `SliderVerticalRepeatButton` - 滑块垂直重复按钮主题
  - `SliderThumbTheme` - 滑块拇指主题
- **CSS Classes:** 无
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:pressed` - 鼠标按下状态
  - `:disabled` - 禁用状态
  - `:horizontal` - 水平方向状态
  - `:vertical` - 垂直方向状态
- **说明:** 用于调整数值的滑块控件

---

### 40. **SplitButton.axaml** - 分割按钮
- **Theme Keys:**
  - `{x:Type SplitButton}` - 分割按钮默认主题
- **CSS Classes:**
  - `Primary` - 主要颜色样式
  - `Secondary` - 次要颜色样式
  - `Tertiary` - 第三颜色样式
  - `Success` - 成功颜色样式
  - `Warning` - 警告颜色样式
  - `Danger` - 危险颜色样式
  - `Large` - 大尺寸样式
  - `Small` - 小尺寸样式
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:pressed` - 鼠标按下状态
  - `:disabled` - 禁用状态
- **说明:** 分割式按钮，左侧执行主要操作，右侧显示下拉菜单

---

### 41. **SplitView.axaml** - 分割视图
- **Theme Keys:**
  - `{x:Type SplitView}` - 分割视图默认主题
- **CSS Classes:** 无
- **Pseudo-classes:**
  - `:open` - 打开状态
  - `:closed` - 关闭状态
  - `:compactinline` - 紧凑内联模式状态
  - `:compactoverlay` - 紧凑覆盖模式状态
  - `:overlay` - 覆盖模式状态
  - `:inline` - 内联模式状态
- **说明:** 可折叠的侧边栏容器控件

---

### 42. **TabControl.axaml** - 选项卡控件
- **Theme Keys:**
  - `{x:Type TabControl}` - 选项卡控件默认主题
  - `BaseTabControl` - 基础选项卡控件主题
  - `LineTabControl` - 线条选项卡控件主题
  - `CardTabControl` - 卡片选项卡控件主题
  - `ButtonTabControl` - 按钮选项卡控件主题
  - `BaseScrollTabControl` - 基础滚动选项卡控件主题
  - `ScrollTabControl` - 滚动选项卡控件主题
  - `ScrollLineTabControl` - 滚动线条选项卡控件主题
  - `ScrollCardTabControl` - 滚动卡片选项卡控件主题
  - `ScrollButtonTabControl` - 滚动按钮选项卡控件主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 多页面选项卡容器控件

---

### 43. **TabItem.axaml** - 选项卡项
- **Theme Keys:**
  - `{x:Type TabItem}` - 选项卡项默认主题
  - `BaseTabItem` - 基础选项卡项主题
  - `LineTabItem` - 线条选项卡项主题
  - `CardTabItem` - 卡片选项卡项主题
  - `ButtonTabItem` - 按钮选项卡项主题
- **CSS Classes:** 无
- **Pseudo-classes:**
  - `:selected` - 选中状态
  - `:pointerover` - 鼠标悬停状态
- **说明:** 单个选项卡项控件

---

### 44. **TabStrip.axaml** - 选项卡条
- **Theme Keys:**
  - `{x:Type TabStrip}` - 选项卡条默认主题
  - `LineTabStrip` - 线条选项卡条主题
  - `CardTabStrip` - 卡片选项卡条主题
  - `ButtonTabStrip` - 按钮选项卡条主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 选项卡条控件

---

### 45. **TextBlock.axaml** - 文本块
- **Theme Keys:**
  - `{x:Type TextBlock}` - 文本块默认主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 用于显示静态文本的控件

---

### 46. **TextBox.axaml** - 文本框
- **Theme Keys:**
  - `{x:Type TextBox}` - 文本框默认主题
  - `NonErrorTextBox` - 非错误文本框主题
  - `LooklessTextBox` - 无外观文本框主题
  - `DefaultTextBoxContextFlyout` - 默认文本框上下文菜单主题
- **CSS Classes:**
  - `Primary` - 主要颜色样式
  - `Secondary` - 次要颜色样式
  - `Tertiary` - 第三颜色样式
  - `Success` - 成功颜色样式
  - `Warning` - 警告颜色样式
  - `Danger` - 危险颜色样式
  - `Large` - 大尺寸样式
  - `Small` - 小尺寸样式
  - `TextArea` - 文本区域样式
  - `clearButton` - 清除按钮样式
  - `RevealPasswordButton` - 显示密码按钮样式
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:focus` - 获得焦点状态
  - `:focus-within` - 内部获得焦点状态
  - `:disabled` - 禁用状态
  - `:empty` - 内容为空状态
  - `:error` - 验证错误状态
  - `^[AcceptsReturn=False][IsReadOnly=False]:not(:empty)` - 非空且可编辑状态
- **说明:** 文本输入控件，支持多种样式和状态

---

### 47. **ThemeVariantScope.axaml** - 主题变体范围
- **Theme Keys:**
  - `{x:Type ThemeVariantScope}` - 主题变体范围默认主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 用于定义主题变体作用域的控件

---

### 48. **TimePicker.axaml** - 时间选择器
- **Theme Keys:**
  - `{x:Type TimePicker}` - 时间选择器默认主题
  - `{x:Type TimePickerPresenter}` - 时间选择器展示器主题
- **CSS Classes:**
  - `Large` - 大尺寸样式
  - `Small` - 小尺寸样式
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:focus` - 获得焦点状态
  - `:disabled` - 禁用状态
  - `:dropdownopen` - 下拉框打开状态
- **说明:** 时间选择控件

---

### 49. **TitleBar.axaml** - 标题栏
- **Theme Keys:**
  - `{x:Type TitleBar}` - 标题栏默认主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 窗口标题栏控件

---

### 50. **ToggleButton.axaml** - 切换按钮
- **Theme Keys:**
  - `{x:Type ToggleButton}` - 切换按钮默认主题
  - `InputToggleButton` - 输入切换按钮主题
- **CSS Classes:**
  - `Primary` - 主要颜色样式
  - `Secondary` - 次要颜色样式
  - `Tertiary` - 第三颜色样式
  - `Success` - 成功颜色样式
  - `Warning` - 警告颜色样式
  - `Danger` - 危险颜色样式
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:pressed` - 鼠标按下状态
  - `:disabled` - 禁用状态
  - `:checked` - 选中状态
  - `:unchecked` - 未选中状态
- **说明:** 可切换状态的按钮控件

---

### 51. **ToggleSwitch.axaml** - 切换开关
- **Theme Keys:**
  - `{x:Type ToggleSwitch}` - 切换开关默认主题
  - `SimpleToggleSwitch` - 简单切换开关主题
  - `ButtonToggleSwitch` - 按钮切换开关主题
- **CSS Classes:** 无
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:pressed` - 鼠标按下状态
  - `:disabled` - 禁用状态
  - `:focus` - 获得焦点状态
  - `:checked` - 开启状态
  - `:unchecked` - 关闭状态
- **说明:** 开关式切换控件

---

### 52. **Tooltip.axaml** - 工具提示
- **Theme Keys:**
  - `{x:Type Tooltip}` - 工具提示默认主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 工具提示控件

---

### 53. **TransitioningContentControl.axaml** - 过渡内容控件
- **Theme Keys:**
  - `{x:Type TransitioningContentControl}` - 过渡内容控件默认主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 支持内容过渡动画的控件

---

### 54. **TreeView.axaml** - 树视图
- **Theme Keys:**
  - `{x:Type TreeView}` - 树视图默认主题
  - `{x:Type TreeViewItem}` - 树视图项默认主题
  - `ToggleButtonTreeViewItemIconButton` - 切换按钮树视图项图标按钮主题
- **CSS Classes:** 无
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:selected` - 选中状态
  - `:expanded` - 展开状态
  - `:disabled` - 禁用状态
- **说明:** 分层结构数据显示控件

---

### 55. **Window.axaml** - 窗口
- **Theme Keys:**
  - `{x:Type Window}` - 窗口默认主题
  - `{x:Type OverlayPopupHost}` - 覆盖弹出框主机主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 应用程序主窗口控件

---

### 56. **WindowNotificationManager.axaml** - 窗口通知管理器
- **Theme Keys:**
  - `{x:Type WindowNotificationManager}` - 窗口通知管理器默认主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 窗口级别的通知管理器

---

### 57. **_index.axaml** - 控件索引文件
- **Theme Keys:** 无 (资源字典索引文件)
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 用于引入其他控件样式文件的索引

---

### 58. **ColorPicker.axaml** - 颜色选择器
- **Theme Keys:**
  - `{x:Type ColorPicker}` - 颜色选择器默认主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 颜色选择控件，属于 Semi.Avalonia.ColorPicker 组件


---

### 59. **ColorPreviewer.axaml** - 颜色预览器
- **Theme Keys:**
  - `{x:Type ColorPreviewer}` - 颜色预览器默认主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 颜色预览显示控件，属于 Semi.Avalonia.ColorPicker 组件

---

### 60. **ColorSpectrum.axaml** - 颜色光谱
- **Theme Keys:**
  - `{x:Type ColorSpectrum}` - 颜色光谱默认主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 颜色光谱选择控件，属于 Semi.Avalonia.ColorPicker 组件

---

### 61. **ColorSlider.axaml** - 颜色滑块
- **Theme Keys:**
  - `{x:Type ColorSlider}` - 颜色滑块默认主题
- **CSS Classes:** 无
- **Pseudo-classes:** 无
- **说明:** 颜色调节滑块控件，属于 Semi.Avalonia.ColorPicker 组件

---

### 62. **ColorView.axaml** - 颜色视图
- **Theme Keys:**
  - `{x:Type ColorView}` - 颜色视图默认主题
- **CSS Classes:**
  - `Small` - 小尺寸样式
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:selected` - 选中状态
  - `:checked` - 选中状态
  - `:unchecked` - 未选中状态
  - `:pressed` - 鼠标按下状态
- **说明:** 颜色视图显示控件，属于 Semi.Avalonia.ColorPicker 组件

---

### 63. **TreeDataGrid.axaml** - 树形数据网格
- **Theme Keys:**
  - `{x:Type TreeDataGrid}` - 树形数据网格默认主题
- **CSS Classes:** 无
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:pressed` - 鼠标按下状态
- **特殊选择器:**
  - `^[SortDirection=Ascending]` - 升序排序状态
  - `^[SortDirection=Descending]` - 降序排序状态
- **说明:** 树形结构的数据网格控件，属于 Semi.Avalonia.TreeDataGrid 组件

---

### 64. **DataGrid.axaml** - 数据网格
- **Theme Keys:**
  - `{x:Type DataGrid}` - 数据网格默认主题
  - `{x:Type DataGridCell}` - 数据网格单元格主题
  - `DataGridCellTextBlockTheme` - 数据网格单元格文本块主题
  - `DataGridCellTextBoxTheme` - 数据网格单元格文本框主题
- **CSS Classes:** 无
- **Pseudo-classes:**
  - `:pointerover` - 鼠标悬停状态
  - `:pressed` - 鼠标按下状态
  - `:focus` - 获得焦点状态
  - `:focus-visible` - 焦点可见状态
  - `:current` - 当前状态
  - `:invalid` - 无效状态
  - `:error` - 错误状态
  - `:dragIndicator` - 拖拽指示器状态
- **说明:** 数据网格控件，属于 Semi.Avalonia.DataGrid 组件

---

## 📊 总结统计

### 按控件类型分类

#### 交互控件 (14个)
- Button, CheckBox, RadioButton, ToggleButton, ToggleSwitch
- RepeatButton, DropDownButton, HyperlinkButton, SplitButton
- AutoCompleteBox, ComboBox, TextBox, NumericUpDown, TimePicker

#### 选择控件 (6个)
- ListBox, TreeView, TabControl, TabItem, TabStrip, Calendar

#### 容器控件 (12个)
- Border, Expander, SplitView, ScrollViewer, GridSplitter
- Carousel, ContentControl, ItemsControl, HeaderedContentControl
- Panel, UserControl, TransitioningContentControl

#### 对话框和弹出控件 (8个)
- Window, Popup, ContextMenu, FlyoutPresenter, MenuFlyoutPresenter
- CalendarDatePicker, DatePicker, ManagedFileChooser

#### 进度和状态控件 (4个)
- ProgressBar, Slider, RefreshContainer, NotificationCard

#### 显示控件 (6个)
- Label, TextBlock, SelectableTextBlock, PathIcon, DataValidationErrors
- ThemeVariantScope

#### 辅助控件 (7个)
- AdornerLayer, CaptionButtons, EmbeddableControlRoot, Menu
- ButtonSpinner, Tooltip, WindowNotificationManager

### 常见的样式模式

#### 标准颜色类 (应用于大多数交互控件)
- `Primary`, `Secondary`, `Tertiary`, `Success`, `Warning`, `Danger`

#### 标准尺寸类 (应用于大多数输入控件)
- `Large`, `Small`

#### 标准伪类选择器 (应用于大多数交互控件)
- `:pointerover`, `:pressed`, `:disabled`, `:focus`

#### 特殊伪类选择器
- `:checked`, `:unchecked`, `:indeterminate` - 选择状态
- `:dropdownopen` - 下拉状态
- `:selected` - 选中状态
- `:horizontal`, `:vertical` - 方向状态

---

## 7. 颜色资源键分析

### 7.1 颜色系统概述
Semi.Avalonia 提供了完整的颜色调色板系统，包含多种颜色变体和状态相关的颜色定义。

### 7.2 静态颜色资源键

#### 7.2.1 基础颜色资源键 (Color)
- **基本颜色**: SemiWhiteColor, SemiBlackColor
- **红色系**: SemiRed0Color - SemiRed9Color (10个级别)
- **粉色系**: SemiPink0Color - SemiPink9Color (10个级别)
- **紫色系**: SemiPurple0Color - SemiPurple9Color (10个级别)
- **紫罗兰系**: SemiViolet0Color - SemiViolet9Color (10个级别)
- **靛蓝系**: SemiIndigo0Color - SemiIndigo9Color (10个级别)
- **蓝色系**: SemiBlue0Color - SemiBlue9Color (10个级别)
- **浅蓝系**: SemiLightBlue0Color - SemiLightBlue9Color (10个级别)
- **青色系**: SemiCyan0Color - SemiCyan9Color (10个级别)
- **蓝绿系**: SemiTeal0Color - SemiTeal9Color (10个级别)
- **绿色系**: SemiGreen0Color - SemiGreen9Color (10个级别)
- **浅绿系**: SemiLightGreen0Color - SemiLightGreen9Color (10个级别)
- **青柠系**: SemiLime0Color - SemiLime9Color (10个级别)
- **黄色系**: SemiYellow0Color - SemiYellow9Color (10个级别)
- **琥珀系**: SemiAmber0Color - SemiAmber9Color (10个级别)
- **橙色系**: SemiOrange0Color - SemiOrange9Color (10个级别)
- **灰色系**: SemiGrey0Color - SemiGrey9Color (10个级别)
- **背景色**: SemiBackground0Color - SemiBackground4Color (5个级别)
- **AI紫色系**: SemiAIPurple0Color - SemiAIPurple9Color (10个级别)

#### 7.2.2 画刷资源键 (SolidColorBrush)
每个颜色都有对应的 SolidColorBrush 资源，命名规则为：
- SemiWhite, SemiBlack
- SemiRed0 - SemiRed9
- SemiPink0 - SemiPink9
- ... (其他颜色系类似)
- SemiAIPurple0 - SemiAIPurple9

#### 7.2.3 AI 渐变资源键 (LinearGradientBrush)
- **通用AI渐变**: SemiAIGeneral0 - SemiAIGeneral9 (10个级别)
- 每个渐变都有特定的 StartPoint 和 EndPoint 设置

### 7.3 动态颜色资源键 (主题色)

#### 7.3.1 基础色板
- SemiColorWhite, SemiColorBlack

#### 7.3.2 主要颜色 (Primary Colors)
- **Primary**: SemiColorPrimary, SemiColorPrimaryPointerover, SemiColorPrimaryActive, SemiColorPrimaryDisabled
- **Primary Light**: SemiColorPrimaryLight, SemiColorPrimaryLightPointerover, SemiColorPrimaryLightActive

#### 7.3.3 次要颜色 (Secondary Colors)
- **Secondary**: SemiColorSecondary, SemiColorSecondaryPointerover, SemiColorSecondaryActive, SemiColorSecondaryDisabled
- **Secondary Light**: SemiColorSecondaryLight, SemiColorSecondaryLightPointerover, SemiColorSecondaryLightActive

#### 7.3.4 第三色 (Tertiary Colors)
- **Tertiary**: SemiColorTertiary, SemiColorTertiaryPointerover, SemiColorTertiaryActive
- **Tertiary Light**: SemiColorTertiaryLight, SemiColorTertiaryLightPointerover, SemiColorTertiaryLightActive

#### 7.3.5 功能性颜色
- **Information**: SemiColorInformation, SemiColorInformationPointerover, SemiColorInformationActive, SemiColorInformationDisabled
- **Information Light**: SemiColorInformationLight, SemiColorInformationLightPointerover, SemiColorInformationLightActive
- **Success**: SemiColorSuccess, SemiColorSuccessPointerover, SemiColorSuccessActive, SemiColorSuccessDisabled
- **Success Light**: SemiColorSuccessLight, SemiColorSuccessLightPointerover, SemiColorSuccessLightActive
- **Warning**: SemiColorWarning, SemiColorWarningPointerover, SemiColorWarningActive
- **Warning Light**: SemiColorWarningLight, SemiColorWarningLightPointerover, SemiColorWarningLightActive
- **Danger**: SemiColorDanger, SemiColorDangerPointerover, SemiColorDangerActive
- **Danger Light**: SemiColorDangerLight, SemiColorDangerLightPointerover, SemiColorDangerLightActive

#### 7.3.6 AI 专用颜色
- **AI General**: SemiColorAIGeneral, SemiColorAIGeneralPointerover, SemiColorAIGeneralActive, SemiColorAIGeneralDisabled
- **AI Purple**: SemiColorAIPurple, SemiColorAIPurplePointerover, SemiColorAIPurpleActive, SemiColorAIPurpleDisabled
- **AI Background**:
  - Bottom: SemiColorAIBackgroundBottom, SemiColorAIBackgroundBottomPointerover, SemiColorAIBackgroundBottomActive
  - Top: SemiColorAIBackgroundTop, SemiColorAIBackgroundTopPointerover, SemiColorAIBackgroundTopActive

#### 7.3.7 文本和图标颜色
- **Text**: SemiColorText0, SemiColorText1, SemiColorText2, SemiColorText3 (不同透明度)

#### 7.3.8 链接颜色
- SemiColorLink, SemiColorLinkPointerover, SemiColorLinkActive, SemiColorLinkVisited

#### 7.3.9 背景颜色
- **Background**: SemiColorBackground0, SemiColorBackground1, SemiColorBackground2, SemiColorBackground3, SemiColorBackground4

#### 7.3.10 填充颜色
- **Fill**: SemiColorFill0, SemiColorFill1, SemiColorFill2 (不同透明度)

#### 7.3.11 边框颜色
- **Border**: SemiColorBorder, SemiColorFocusBorder

#### 7.3.12 禁用状态颜色
- **Disabled**: SemiColorDisabledText, SemiColorDisabledBorder, SemiColorDisabledBackground, SemiColorDisabledFill

#### 7.3.13 其他特殊颜色
- **Others**: SemiColorNavBackground, SemiColorOverlayBackground, SemiColorHighlightBackground, SemiColorHighlight
- **Shadow**: SemiColorShadow, SemiShadowElevated

### 7.4 颜色资源键使用特点

#### 7.4.1 命名规则
- 静态颜色以 `Semi[ColorName][Level]Color` 格式命名
- 画刷资源以 `Semi[ColorName][Level]` 格式命名
- 主题色以 `SemiColor[Purpose][State]` 格式命名

#### 7.4.2 状态变体
每个功能性颜色都包含多种状态：
- **默认**: 无后缀
- **悬停**: Pointerover 后缀
- **激活**: Active 后缀
- **禁用**: Disabled 后缀
- **轻量**: Light 后缀 (通常有透明度)

#### 7.4.3 级别系统
- **0-4级别**: 较暗色调 (在深色主题中使用较浅颜色)
- **5-9级别**: 较亮色调 (在浅色主题中使用较深颜色)
- **5级别**: 通常作为标准色调使用

#### 7.4.4 透明度变化
- 文本颜色通过透明度区分重要性 (100%, 80%, 60%, 35%)
- 填充颜色通过透明度创造层次感 (12%, 16%, 20%)
- 轻量主题色通常使用 20% 透明度

#### 7.4.5 AI 主题特色
- 专门的紫色系配色方案
- 复杂的渐变背景效果
- 多层渐变叠加实现深度感

---

## 📝 报告说明

**分析日期:** 2025年11月24日
**分析范围:** Semi.Avalonia Controls 目录下所有 64 个 .axaml 文件 (包含 ColorPicker、TreeDataGrid 和 DataGrid 组件)
**分析方法:** 逐一文件解析，提取 Theme Keys、CSS Classes 和 Pseudo-classes
**颜色资源分析:** 深入分析了浅色和深色主题的完整颜色调色板系统
**报告格式:** Markdown，便于阅读和维护

**注意:** 此分析基于当前版本的控件库，不同版本可能存在差异。如需最新信息，请参考官方文档。

---
*本报告为开发者提供完整的 Semi.Avalonia 控件样式参考，有助于快速查找和应用所需的样式属性。*