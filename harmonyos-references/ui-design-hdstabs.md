---
title: HdsTabs-ArkTS组件-UI Design Kit（UI设计套件）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdstabs
generated: '2025-10-18 10:59:13'
---

说明

该组件暂不支持TV设备。

本模块提供Tabs容器组件的分割线样式，模糊样式和页签侧边栏半屏居中对齐样式的效果。

HdsTabs组件是根视图容器，一般作为Page页面的根容器使用。HdsTabs组件包含了内容区和页签栏，其中内容区默认显示第一个页签内容，开发者可以通过翻页滑动或者点击页签切换内容区。

**起始版本：**6.0.0(20)

## 导入模块

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```typescript
1. import { HdsTabs, HdsTabsAttribute, HdsTabsController }
from '@kit.UIDesignKit';
```

## 子组件

支持设备PhonePC/2in1Tablet

子组件为[TabContent](ts-container-tabcontent.md)。

## 接口

支持设备PhonePC/2in1Tablet

HdsTabs(options?: HdsTabsOptions)

创建HdsTabs容器。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [HdsTabsOptions](ui-design-hdstabs.md#section194091491257) | 否 | HdsTabs组件参数。 |

## HdsTabsOptions

支持设备PhonePC/2in1Tablet

HdsTabs组件参数，继承自[TabsOptions](ts-container-tabs.md#tabsoptions15)。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| controller | [HdsTabsController](ui-design-hdstabs.md#section13103111423616) | 否 | 是 | HdsTabs控制器。  默认值：undefined。 |

## HdsTabsController

支持设备PhonePC/2in1Tablet

HdsTabs组件的控制器，用于控制HdsTabs组件进行页签切换。不支持一个HdsTabsController控制多个HdsTabs组件，继承自[TabsController](ts-container-tabs.md#tabscontroller)。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

### bindScroller

支持设备PhonePC/2in1Tablet

bindScroller(value: number, scroller: Scroller, parentScroller?: Scroller): void

HdsTabs的控制器绑定内容区的滚动组件。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | 是 | 页签的索引，索引从0开始计算。 |
| scroller | [Scroller](ts-container-scroll.md#scroller) | 是 | 滚动组件的控制器。 |
| parentScroller | [Scroller](ts-container-scroll.md#scroller) | 否 | 滚动组件的父控制器。 |

### unbindScroller

支持设备PhonePC/2in1Tablet

unbindScroller(scroller: Scroller): void

HdsTabs的控制器解除绑定内容区的滚动组件。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| scroller | [Scroller](ts-container-scroll.md#scroller) | 是 | 滚动组件的控制器。 |

## 属性

支持设备PhonePC/2in1Tablet

除支持[通用属性](ts-component-general-attributes.md)外，还支持以下属性：

### vertical

支持设备PhonePC/2in1Tablet

vertical(value: boolean)

设置是否为纵向Tab。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 是否为纵向Tab。  true：纵向Tabs；false：横向Tabs。  默认值：false。  当横向Tabs设置height为auto时，HdsTabs组件高度自适应子组件高度，即为tabBar高度+divider线宽+TabContent高度+上下padding值+上下border宽度。  当纵向Tabs设置width为auto时，HdsTabs组件宽度自适应子组件宽度，即为tabBar宽度+divider线宽+TabContent宽度+左右padding值+左右border宽度。  尽量保持每一个页面中的子组件尺寸大小一致，避免滑动页面时出现页面切换动画跳动现象。 |

### barPosition

支持设备PhonePC/2in1Tablet

barPosition(value: BarPosition)

设置Tabs的页签位置。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [BarPosition](ts-container-tabs.md#barposition枚举说明) | 是 | 设置Tabs的页签位置。  默认值：BarPosition.Start。 |

### scrollable

支持设备PhonePC/2in1Tablet

scrollable(value: boolean)

设置是否可以通过滑动页面进行页面切换。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 是否可以通过滑动页面进行页面切换。  true：可以通过滑动页面来切换页面；false：不可通过滑动页面来切换页面。  默认值：true。 |

### barWidth

支持设备PhonePC/2in1Tablet

barWidth(value: Length)

设置TabBar的宽度值。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Length](ts-types.md#length) | 是 | TabBar的宽度值，单位：vp。若设置值小于0或大于Tabs宽度值时，按默认值显示。  默认值：   - 未设置[SubTabBarStyle](ts-container-tabcontent.md#subtabbarstyle9)和[BottomTabBarStyle](ts-container-tabcontent.md#bottomtabbarstyle9)的TabBar且vertical属性为false时，默认值为Tabs的宽度。 - 未设置SubTabBarStyle和BottomTabBarStyle的TabBar且vertical属性为true时，默认值为56vp。 - 设置SubTabBarStyle样式且vertical属性为false时，默认值为Tabs的宽度。 - 设置SubTabBarStyle样式且vertical属性为true时，默认值为56vp。 - 设置BottomTabBarStyle样式且vertical属性为true时，默认值为96vp。 - 设置BottomTabBarStyle样式且vertical属性为false时，默认值为Tabs的宽度。 |

### barHeight

支持设备PhonePC/2in1Tablet

barHeight(value: Length)

设置TabBar的高度值。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Length](ts-types.md#length) | 是 | TabBar的高度值。单位：vp。设置为'auto'时，TabBar自适应子组件高度，仅在横向Tabs下有效。设置为小于0或大于Tabs高度值时，按默认值显示。  默认值：   - 未设置带样式的TabBar且vertical属性为false时，默认值为48vp。 - 未设置带样式的TabBar且vertical属性为true时，默认值为Tabs的高度。 - 设置[SubTabBarStyle](ts-container-tabcontent.md#subtabbarstyle9)样式且vertical属性为false时，默认值为48vp。设置SubTabBarStyle样式且vertical属性为true时，默认值为Tabs的高度。 - 设置[BottomTabBarStyle](ts-container-tabcontent.md#bottomtabbarstyle9)样式且vertical属性为true时，默认值为Tabs的高度。 - 设置BottomTabBarStyle样式且vertical属性为false时，默认值为48vp。 |

### animationDuration

支持设备PhonePC/2in1Tablet

animationDuration(value: number)

设置点击TabBar页签或调用HdsTabsController的changeIndex接口时切换TabContent的动画时长。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | number | 是 | 点击TabBar页签或调用TabsController的changeIndex接口切换TabContent的动画时长。  默认值：   - 不设置该属性或设置为异常值情况下，若存在BottomTabBarStyle样式的TabBar时，默认值为0。 - 设置所有TabBar为非BottomTabBarStyle样式时，默认值为300。   单位：ms。  取值范围：[0, +∞)。 |

### barOverlap

支持设备PhonePC/2in1Tablet

barOverlap(value: boolean)

设置TabBar是否背后变模糊并叠加在TabContent之上。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | TabBar是否背后变模糊并叠加在TabContent之上。  true：TabBar背后变模糊并叠加在TabContent之上，并且barBackgroundBlurStyle属性默认模糊材质的BlurStyle值修改为'BlurStyle.COMPONENT_THICK'。  false：无模糊和叠加效果。  默认值：false。 |

### barBackgroundColor

支持设备PhonePC/2in1Tablet

barBackgroundColor(value: ResourceColor)

设置TabBar的背景颜色。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ResourceColor](ts-types.md#resourcecolor) | 是 | TabBar的背景颜色。  默认值：Color.Transparent。 |

### barBackgroundBlurStyle

支持设备PhonePC/2in1Tablet

barBackgroundBlurStyle(style: BlurStyle, options?: BackgroundBlurStyleOptions)

为TabBar提供一种在背景和内容之间的模糊能力，通过枚举值的方式封装了不同的模糊半径、蒙版颜色、蒙版透明度、饱和度、亮度。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| style | [BlurStyle](ts-universal-attributes-background.md#blurstyle9) | 是 | 背景模糊样式。 |
| options | [BackgroundBlurStyleOptions](ts-universal-attributes-background.md#backgroundblurstyleoptions10对象说明) | 否 | 背景模糊选项。 |

### barBackgroundEffect

支持设备PhonePC/2in1Tablet

barBackgroundEffect(options: BackgroundEffectOptions)

设置TabBar背景属性，包含背景模糊半径，亮度，饱和度，颜色等参数。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [BackgroundEffectOptions](ts-universal-attributes-background.md#backgroundeffectoptions11) | 是 | 设置TabBar背景属性包括：模糊半径、亮度、饱和度、颜色等。 |

### barMode

支持设备PhonePC/2in1Tablet

barMode(value: HdsBarMode, options?: ScrollableBarModeOptions)

设置TabBar的布局模式。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [HdsBarMode](ui-design-hdstabs.md#section880135003119) | 是 | 所有TabBar都使用实际布局宽度，当设置为BarMode.Scrollable时，若实际布局宽度超过总宽度（横向Tabs的barWidth，纵向Tabs的barHeight），则具有滑动效果；当设置为HALF_SCREEN_FIXED时，所有页签总高度之和为HdsTabs组件高度的四分之一，且处在二分之一屏的居中位置。  说明  当设置为HALF_SCREEN_FIXED样式时：   1. 依赖页签位于侧边栏，vertical设置为true。 2. 依赖页签使用BottomTabBarStyle样式。 |
| options | [ScrollableBarModeOptions](ts-container-tabs.md#scrollablebarmodeoptions10对象说明) | 否 | Scrollable模式下的TabBar的布局样式。  说明  仅横向tabs（vertical为false）下有效。 |

### divider

支持设备PhonePC/2in1Tablet

divider(value: Optional<HdsDividerStyle>)

设置区分TabBar和TabContent的分割线样式。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<[HdsDividerStyle](ui-design-hdstabs.md#section9535642152319)> | 是 | 分割线样式，默认跟手渐变。  mode：分割线模式，可以设置为常隐，常显和跟手渐变显隐（当内容区超过页签栏）。  style：分割线的样式。 |

说明

1.依赖页签栏位于容器底部，barPosition设置为BarPosition.End，vertical设置为false。

2.跟手滑动效果仅限支持滚动的通用接口的组件，其他类型组件由开发者自己实现。

3.跟手滑动效果依赖HdsTabs控制器绑定需要设置的list滑动控制器。

### barBackgroundStyle

支持设备PhonePC/2in1Tablet

barBackgroundStyle(backgroundStyle: Optional<HdsTabsBackgroundStyle>)

设置模糊样式为渐变模糊。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| backgroundStyle | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<[HdsTabsBackgroundStyle](ui-design-hdstabs.md#section86661977269)> | 是 | 设置模糊的颜色和高度，默认模糊效果失效。 |

说明

1.依赖页签栏位于容器底部，barPosition设置为BarPosition.End，vertical设置为false。

2.TabBar叠加在TabContent之上，barOverlap设置为true。

3.去掉TabBar节点默认设置的模糊值barBackgroundBlurStyle的值为BlurStyle.NONE。

### blurStrategy

支持设备PhonePC/2in1Tablet

blurStrategy(value: BlurStrategy)

设置页签栏的模糊生效策略。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [BlurStrategy](ui-design-hdsnavigation.md#section1086755971212) | 是 | 设置页签栏的模糊生效策略。  默认值：BlurStrategy.ADAPTIVE。 |

## HdsDividerStyle

支持设备PhonePC/2in1Tablet

页签栏分割线配置。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| mode | [DividerMode](ui-design-hdstabs.md#section186781730153111) | 否 | 否 | 页签栏分割线显示类型。  默认值：DividerMode.FOLLOW_SCROLL。 |
| style | [DividerStyle](ts-container-tabs.md#dividerstyle10对象说明) | 否 | 是 | 页签栏分割线样式。  默认值：  {strokeWidth: '1px'，color: '#33000000'}。 |

## HdsTabsBackgroundStyle

支持设备PhonePC/2in1Tablet

渐变模糊样式。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| maskColor | [ResourceColor](ts-types.md#resourcecolor) | 否 | 是 | 渐变模糊的颜色设置。  默认值：#CCFFFFFF。 |
| maskHeight | number | 否 | 是 | 渐变模糊的高度设置。  默认值：组件高度（包含底部TabBar高度）+32vp。 |

## 事件

支持设备PhonePC/2in1Tablet

### onChange

支持设备PhonePC/2in1Tablet

onChange(event: Callback<number>)

底部页签切换时触发该事件。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [Callback](ts-types.md#callback12)<number> | 是 | 底部页签切换时触发该事件，获取切换后的页签下标。 |

### onAnimationStart

支持设备PhonePC/2in1Tablet

onAnimationStart(handler: OnTabsAnimationStartCallback)

切换动画开始时触发该回调。当[animationDuration](ui-design-hdstabs.md#section13511122142)为0时动画关闭，不触发该回调。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handler | [OnTabsAnimationStartCallback](ts-container-tabs.md#ontabsanimationstartcallback18) | 是 | 切换的动画开始时触发该事件。 |

### onContentWillChange

支持设备PhonePC/2in1Tablet

onContentWillChange(handler: OnTabsContentWillChangeCallback)

自定义Tabs页面切换拦截事件能力，新页面即将显示时触发该回调。

满足以下任一条件，即可触发该事件：

1、滑动TabContent切换新页面时触发。

2、通过TabsController.changeIndex接口切换新页面时触发。

3、通过动态修改index属性值切换新页面时触发。

4、通过点击TabBar页签切换新页面时触发。

5、TabBar页签获焦后，通过键盘左右方向键等切换新页面时触发。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handler | [OnTabsContentWillChangeCallback](ts-container-tabs.md#ontabscontentwillchangecallback18) | 是 | 自定义Tabs页面切换拦截事件能力。 |

### onTabBarClick

支持设备PhonePC/2in1Tablet

onTabBarClick(event: Callback<number>)

Tab页签点击后触发的事件。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

参数：

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [Callback](ts-types.md#callback12)<number> | 是 | 被点击的index索引，索引从0开始计算。 |

## ExtendBarMode

支持设备PhonePC/2in1Tablet

页签栏布局模式枚举。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HALF_SCREEN_FIXED | 100 | 页签栏布局模式：半屏居中布局。 |

## DividerMode

支持设备PhonePC/2in1Tablet

页签栏分割线显示类型枚举。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| VISIBLE | 0 | 页签栏分割线显示类型：常显。 |
| NONE | 1 | 页签栏分割线显示类型：常隐。 |
| FOLLOW_SCROLL | 2 | 页签栏分割线显示类型：跟手渐变。 |

## HdsBarMode

支持设备PhonePC/2in1Tablet

type HdsBarMode= ExtendBarMode | BarMode

HdsBarMode页签栏的布局模式和扩展模式设置。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

| 类型 | 说明 |
| --- | --- |
| [ExtendBarMode](ui-design-hdstabs.md#section15758214103115) | TabBar扩展的布局模式。 |
| [BarMode](ts-container-tabs.md#barmode枚举说明) | TabBar布局模式。 |

## bleedIconStyle

支持设备PhonePC/2in1Tablet

bleedIconStyle(builder: CustomTabBuilder): void

在TabsContent组件上设置自定义的出血图标。

**装饰器类型：**@Builder

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.UIDesign.HDSPattern.Standard

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| builder | [CustomTabBuilder](ui-design-hdstabs.md#section1434192490) | 是 | 设置自定义组件出血效果。 |

## CustomTabBuilder

支持设备PhonePC/2in1Tablet

type CustomTabBuilder= () => void

自定义组件。

**模型约束：**此接口仅可在Stage模型下使用。

**系统能力：**SystemCapability.UIDesign.HDSPattern.Standard

**起始版本：**6.0.0(20)

## 示例

支持设备PhonePC/2in1Tablet

### 支持分割线出现和消失

支持设备PhonePC/2in1Tablet

通过设置分割线属性中的类型 ，控制分割线的常显、常隐、跟手效果。

收起

自动换行

深色代码主题

复制

```typescript
1. import { HdsTabs, HdsTabsController, DividerMode, HdsTabsAttribute } from '@kit.UIDesignKit';

3. @Entry
4. @Component
5. struct Index {
6. private controller: HdsTabsController = new HdsTabsController();
7. private arr: number[] = [0, 1, 2, 3, 4, 5, 6, 7, 8];
8. @State mode: DividerMode = DividerMode.FOLLOW_SCROLL;
9. listScroller0: ListScroller = new ListScroller();
10. listScroller1: ListScroller = new ListScroller();

12. aboutToAppear(): void {
13. this.controller.bindScroller(0, this.listScroller0);
14. this.controller.bindScroller(1, this.listScroller1);
15. }

17. aboutToDisappear(): void {
18. this.controller.unbindScroller(this.listScroller0);
19. this.controller.unbindScroller(this.listScroller1);
20. }

22. build() {
23. Column() {
24. Column() {
25. Row() {
26. Text('分割线展示:')
27. .width('25%')
28. Button('Visible')
29. .onClick(() => {
30. this.mode = DividerMode.VISIBLE; // 将分割线显示类型设置为常显
31. })
32. Button('None')
33. .onClick(() => {
34. this.mode = DividerMode.NONE; // 将分割线显示类型设置为常隐
35. })
36. Button('Follow Scroll')
37. .onClick(() => {
38. this.mode = DividerMode.FOLLOW_SCROLL;  // 将分割线显示类型设置为跟手
39. })
40. }
41. }
42. .justifyContent(FlexAlign.Center)
43. .width('100%')
44. .height('10%')

46. HdsTabs({ controller: this.controller }) {
47. TabContent() {
48. this.ContentBuilder(this.listScroller0)
49. }
50. .tabBar({ icon: $r('app.media.startIcon'), text: '页签1' })

52. TabContent() {
53. this.ContentBuilder(this.listScroller1)
54. }
55. .tabBar({ icon: $r('app.media.startIcon'), text: '页签2' })
56. }
57. .barOverlap(true)
58. .barPosition(BarPosition.End)
59. .vertical(false)
60. .divider({
61. mode: this.mode,
62. style: {
63. color: Color.Black,
64. strokeWidth: 1,
65. startMargin: 0,
66. endMargin: 0
67. }
68. })
69. .width('100%')
70. .height('90%')
71. }
72. }

74. @Builder
75. ContentBuilder(listScroller: Scroller) {
76. List({ scroller: listScroller }) {
77. ForEach(this.arr, (item: number) => {
78. ListItem() {
79. Text("item" + item)
80. .height(96)
81. .width('100%')
82. .backgroundColor(item % 2 === 0 ? Color.Pink : Color.Yellow)
83. .textAlign(TextAlign.Center)
84. }
85. }, (item: string) => item)
86. }
87. .width('100%')
88. .height('100%')
89. }
90. }
```

**表1** 效果

| 常显 | 常隐 | 跟手 |
| --- | --- | --- |
|  |  |  |

### 支持渐变模糊

支持设备PhonePC/2in1Tablet

通过设置HdsTabs组件的barBackgroundStyle样式，可以自定义模糊的颜色和高度，实现渐变模糊。

收起

自动换行

深色代码主题

复制

```typescript
1. import { HdsTabs, HdsTabsController, HdsTabsAttribute } from '@kit.UIDesignKit';

3. @Entry
4. @Component
5. struct Index {
6. private controller: HdsTabsController = new HdsTabsController();

8. build() {
9. Column() {
10. HdsTabs({ controller: this.controller }) {
11. TabContent() {
12. Column().width('100%').height('100%').backgroundColor(Color.White)
13. }
14. .tabBar({ icon: $r('app.media.startIcon'), text: '页签1' })

16. TabContent() {
17. Column().width('100%').height('100%').backgroundColor(Color.White)
18. }
19. .tabBar({ icon: $r('app.media.startIcon'), text: '页签2' })
20. }
21. .barOverlap(true)
22. .barPosition(BarPosition.End)
23. .vertical(false)
24. .barBackgroundStyle({
25. maskColor: Color.Orange,
26. maskHeight: 80
27. })
28. }
29. }
30. }
```

效果：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163404.37098176439258949370162859785599:50001231000000:2800:7DCD4DBBD9010372FAD392C6C94C33E5054F09E3686AFFB08F0ADEF9E8E2C773.png "点击放大")

### 支持出血效果

支持设备PhonePC/2in1TabletTV

通过设置HdsTabs组件TabContent的tabBar样式，可以实现出血效果。

收起

自动换行

深色代码主题

复制

```typescript
1. import { HdsTabs, HdsTabsAttribute, bleedIconStyle } from '@kit.UIDesignKit';

3. @Entry
4. @Component
5. struct Index {
6. build() {
7. Column() {
8. HdsTabs() {
9. TabContent() {
10. Column().width('100%').height('100%').backgroundColor(Color.Yellow)
11. }
12. .tabBar(bleedIconStyle(() => {
13. this.tabBuilder()
14. }))
15. TabContent() {
16. Column().width('100%').height('100%').backgroundColor(Color.Blue)
17. }
18. .tabBar(this.tabBuilder())
19. }
20. .vertical(false)
21. .barPosition(BarPosition.End)
22. }
23. }
24. @Builder
25. tabBuilder() {
26. Column() {
27. Image($r('app.media.startIcon'))
28. .width(48)
29. .height(48)
30. .borderRadius(24)
31. }
32. }
33. }
```

效果：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163404.64745716839026753688552137250326:50001231000000:2800:698F097955ABA75102B388107010E6C30FB722A39B6805018B745EC6EF27BB5F.jpg)

### 页签半屏居中对齐布局

支持设备PhonePC/2in1TabletTV

通过设置HdsTabs组件的barMode样式为ExtendBarMode.HALF_SCREEN_FIXED，页签高度是Tabs高度的四分之一均分，并且半屏居中对齐。

收起

自动换行

深色代码主题

复制

```typescript
1. import { HdsTabs, HdsTabsAttribute, ExtendBarMode } from '@kit.UIDesignKit';

3. @Entry
4. @Component
5. struct Index {
6. @State isVertical: boolean = true;

8. build() {
9. Column(){
10. HdsTabs({ barPosition: BarPosition.End }) {
11. TabContent() {
12. Column().width('100%').height('100%').backgroundColor(Color.Yellow)
13. }
14. .tabBar(new BottomTabBarStyle($r('sys.media.ohos_app_icon'), 'Yellow'))
15. TabContent() {
16. Column().width('100%').height('100%').backgroundColor(Color.Blue)
17. }
18. .tabBar(new BottomTabBarStyle($r('sys.media.ohos_app_icon'), 'Blue'))
19. TabContent() {
20. Column().width('100%').height('100%').backgroundColor(Color.Pink)
21. }
22. .tabBar(new BottomTabBarStyle($r('sys.media.ohos_app_icon'), 'Pink'))
23. }
24. .vertical(this.isVertical)
25. .barMode(ExtendBarMode.HALF_SCREEN_FIXED)
26. .width('100%')
27. .height('100%')
28. }
29. }
30. }
```

效果：

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163404.01717658685220373376655161821984:50001231000000:2800:7FA47662C2EEC9D635A2B5049F93C494D1269087B4738EB67B5A04558BF27972.jpg "点击放大")
