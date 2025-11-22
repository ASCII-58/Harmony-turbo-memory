---
title: HdsNavDestination-ArkTS组件-UI Design Kit（UI设计套件）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdsnavdestination
generated: '2025-10-18 10:58:33'
---

作为子页面的根容器，用于显示[HdsNavigation](ui-design-hdsnavigation.md)的内容区，默认支持标题栏随内容区滚动的动态模糊样式。6.0.0(20)版本以后，推荐使用[bindToScrollable](ui-design-hdsnavdestination.md#section14512122441412)、[bindToNestedScrollable](ui-design-hdsnavdestination.md#section1375318442179)属性绑定导航组件和可滚动容器组件后，再使用导航组件滚动相关的功能，从而获得更优的体验。如滚动生效动态模糊样式，标题栏随内容区滚动动态显隐功能等。

**起始版本：**5.1.0(18)

## 导入模块

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```typescript
1. import { HdsNavDestination, HdsNavDestinationAttribute }
from '@kit.UIDesignKit';
```

## 子组件

支持设备PhonePC/2in1TabletTV

- 子组件类型：系统组件和自定义组件，支持渲染控制类型（[if/else](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-ifelse)、[ForEach](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-foreach)和[LazyForEach](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-lazyforeach)）。
- 子组件个数：多个。

## 接口

支持设备PhonePC/2in1TabletTV

HdsNavDestination()

创建[HdsNavigation](ui-design-hdsnavigation.md)子页面的根容器。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**5.1.0(18)

## 属性

支持设备PhonePC/2in1TabletTV

支持[通用属性](ts-component-general-attributes.md)。

不推荐设置位置、大小等布局相关属性，可能会造成页面显示异常。

### titleBar

支持设备PhonePC/2in1TabletTV

titleBar(options?: HdsNavigationTitleBarOptions)

设置HdsNavDestination组件titleBar区域（包括返回图标区域、标题区域、菜单区域、背景板）样式以及内容。

标题字符串超长时，如果不设置副标题，先缩小再换行（2行）最后以"..."截断。如果设置副标题，先缩小后以"..."截断。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**5.1.0(18)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [HdsNavigationTitleBarOptions](ui-design-hdsnavigation.md#section1867665412513) | 否 | 标题栏配置信息。 |

### hideTitleBar

支持设备PhonePC/2in1TabletTV

hideTitleBar(hide: boolean, animated?: boolean)

设置是否隐藏标题栏，并且可设置在标题栏显示隐藏的状态变化中是否使用动画。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**5.1.0(18)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| hide | boolean | 是 | 是否隐藏标题栏。  默认值：false。  true：隐藏标题栏。  false：显示标题栏。 |
| animated | boolean | 否 | 设置是否使用动画显隐标题栏。  默认值：false。  true：使用动画显示隐藏标题栏。  false：不使用动画显示隐藏标题栏。 |

### hideBackButton

支持设备PhonePC/2in1TabletTV

hideBackButton(value: boolean)

设置是否隐藏标题栏中的返回键。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**5.1.0(18)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 是否隐藏标题栏中的返回键。  默认值：false。  true：隐藏返回键。  false：显示返回键。 |

### mode

支持设备PhonePC/2in1TabletTV

mode(value: NavDestinationMode)

设置HdsNavDestination类型，不支持动态修改。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**5.1.0(18)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [NavDestinationMode](ts-basic-components-navdestination.md#navdestinationmode枚举说明11) | 是 | HdsNavDestination类型。  默认值：NavDestinationMode.STANDARD。 |

### toolbarConfiguration

支持设备PhonePC/2in1TabletTV

toolbarConfiguration(toolbarParam: Array<ToolbarItem> | CustomBuilder, options?: NavigationToolbarOptions)

设置工具栏内容。未调用本接口时不显示工具栏。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**5.1.0(18)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| toolbarParam | Array<[ToolbarItem](ts-basic-components-navigation.md#toolbaritem10)> | [CustomBuilder](ts-types.md#custombuilder8) | 是 | 工具栏内容。  使用Array<[ToolbarItem](ts-basic-components-navigation.md#toolbaritem10)>写法设置的工具栏有如下特性：   - 工具栏所有选项均分底部工具栏，在每个均分内容区布局文本和图标。  - 文本超长时，若工具栏选项个数小于5个，优先拓展选项的宽度，工具栏最大宽度与屏幕等宽，其次逐级缩小，缩小之后换行，最后截断。  - 竖屏最多支持显示5个图标，多余的图标会被放入自动生成的更多图标中，点击更多图标，可以展示剩余内容。横屏时，如果为[Split](ts-basic-components-navigation.md#navigationmode9枚举说明)模式，仍按照竖屏规则显示，如果为[Stack](ts-basic-components-navigation.md#navigationmode9枚举说明)模式，不支持合并工具栏到菜单栏。   使用[CustomBuilder](ts-types.md#custombuilder8)写法为用户自定义工具栏选项，仅支持均分底部工具栏。 |
| options | [NavigationToolbarOptions](ts-basic-components-navigation.md#navigationtoolbaroptions11) | 否 | 工具栏选项。 |

说明

不支持通过SymbolGlyphModifier对象的fontSize属性修改图标大小、effectStrategy属性修改动效、symbolEffect属性修改动效类型。

### hideToolBar

支持设备PhonePC/2in1TabletTV

hideToolBar(hide: boolean, animated?: boolean)

设置是否隐藏工具栏，并且可设置在工具栏显示隐藏的状态变化中是否使用动画。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**5.1.0(18)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| hide | boolean | 是 | 是否隐藏工具栏。  默认值：false。  true：隐藏工具栏。  false：显示工具栏。 |
| animated | boolean | 否 | 设置是否使用动画显隐工具栏。  默认值：false。  true：使用动画显示隐藏工具栏。  false：不使用动画显示隐藏工具栏。 |

### ignoreLayoutSafeArea

支持设备PhonePC/2in1TabletTV

ignoreLayoutSafeArea(types?: Array<LayoutSafeAreaType>, edges?: Array<LayoutSafeAreaEdge>)

控制组件的布局，使其扩展到非安全区域。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**5.1.0(18)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| types | Array <[LayoutSafeAreaType](ts-universal-attributes-expand-safe-area.md#layoutsafeareatype12)> | 否 | 配置扩展安全区域的类型。  默认值：[LayoutSafeAreaType.SYSTEM]。 |
| edges | Array <[LayoutSafeAreaEdge](ts-universal-attributes-expand-safe-area.md#layoutsafeareaedge12)> | 否 | 配置扩展安全区域的方向。  默认值：[LayoutSafeAreaEdge.TOP, LayoutSafeAreaEdge.BOTTOM]。 |

说明

组件设置LayoutSafeArea之后生效的条件为：

设置LayoutSafeAreaType.SYSTEM时，组件的边界与非安全区域重合时组件能够延伸到非安全区域下。例如：设备顶部状态栏高度100，组件在屏幕中纵向方位的绝对偏移需要在0到100之间。

若组件延伸到非安全区域内，此时在非安全区域里触发的事件（例如：点击事件）等可能会被系统拦截，优先响应状态栏等系统组件。

### systemBarStyle

支持设备PhonePC/2in1TabletTV

systemBarStyle(originalStyle: Optional<SystemBarStyle>, scrollEffectStyle: Optional<SystemBarStyle>)

当HdsNavigation中显示当前HdsNavDestination时，设置对应系统状态栏的样式。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**5.1.0(18)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| originalStyle | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<[SystemBarStyle](arkts-apis-window-i.md#systembarstyle12)> | 是 | 系统状态栏初始样式。未设置systemBarStyle属性时，颜色默认值同主标题栏字体颜色。 |
| scrollEffectStyle | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<[SystemBarStyle](arkts-apis-window-i.md#systembarstyle12)> | 是 | HdsNavDestination动态样式生效后，系统状态栏对应的最终动态样式。未设置systemBarStyle属性时，颜色默认值同主标题栏字体颜色。 |

说明

1. 必须配合HdsNavigation使用，作为其HdsNavigation目的页面的根节点时才能生效。
2. 其他使用限制请参考HdsNavigation对应的[systemBarStyle](ui-design-hdsnavigation.md#section122478710329)属性说明。

### recoverable

支持设备PhonePC/2in1TabletTV

recoverable(recoverable: Optional<boolean>)

配置HdsNavDestination是否可恢复。如配置为可恢复，当应用进程异常退出并重新冷启动时，可自动创建该HdsNavDestination。该功能需HdsNavDestination对应的HdsNavigation也配置了可恢复属性使用。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**5.1.0(18)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| recoverable | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<boolean> | 是 | HdsNavDestination是否可恢复，默认为不可恢复。  默认值：false。  true：页面栈可恢复。  false：页面栈不可恢复。 |

### dynamicHideTitleBar

支持设备PhonePC/2in1TabletTV

dynamicHideTitleBar(value: DynamicHideParams)

设置标题栏跟随内容区动态显隐配置，推荐搭配[bindToScrollable](ui-design-hdsnavigation.md#section14512122441412)/[bindToNestedScrollable](ui-design-hdsnavigation.md#section1375318442179)体验更佳的滑动效果。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [DynamicHideParams](ui-design-hdsnavigation.md#section453532817500) | 是 | 标题栏跟随内容区滚动动态显隐配置。  当配置了标题栏动态显隐时，不支持配置标题栏模式动态切换。  当标题栏模式为HdsNavDestinationTitleMode.MODAL时该接口设置无效。  不支持在显隐过程中动态切换属性。 |

### bindToScrollable

支持设备PhonePC/2in1TabletTV

bindToScrollable(scrollers: Array<Scroller>)

绑定导航组件和可滚动容器组件，动态显隐标题区域，状态栏及底部自定义区域，使能动态显隐更优体验。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| scrollers | Array<[Scroller](ts-container-scroll.md#scroller)> | 是 | 可滚动容器组件的控制器。 |

### bindToNestedScrollable

支持设备PhonePC/2in1TabletTV

bindToNestedScrollable(scrollers: Array<NestedScrollInfo>)

绑定导航组件和嵌套的可滚动容器组件，动态显隐标题区域，状态栏及底部自定义区域，使能动态显隐更优体验。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| scrollers | Array<[NestedScrollInfo](ui-design-hdsnavigation.md#section28581254125712)> | 是 | 嵌套的可滚动容器组件的控制器。 |

说明

当多个可滚动容器组件绑定了同一个导航组件时，滚动任何一个容器都会触发标题栏显示或隐藏效果。且当任何一个可滚动容器组件滑动到底部或顶部位置时，会立即触发标题栏显示动效。因此，为了获得最佳用户体验，不建议同时触发多个可滚动容器组件的滚动事件。

### systemTransition

支持设备PhonePC/2in1TabletTV

systemTransition(type: NavigationSystemTransitionType)

设置HdsNavDestination系统转场动画，支持分别设置系统标题栏动画和内容动画。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | [NavigationSystemTransitionType](ts-basic-components-navdestination.md#navigationsystemtransitiontype14枚举说明) | 是 | 系统转场动画类型。  默认值：NavigationSystemTransitionType.DEFAULT。 |

### customTransition

支持设备PhonePC/2in1TabletTV

customTransition(delegate: NavDestinationTransitionDelegate)

设置HdsNavDestination自定义转场动画。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| delegate | [NavDestinationTransitionDelegate](ts-basic-components-navdestination.md#navdestinationtransitiondelegate15) | 是 | HdsNavDestination自定义动画的代理函数。 |

### titleMode

支持设备PhonePC/2in1TabletTV

titleMode(value: HdsNavDestinationTitleMode)

设置页面标题栏显示模式。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [HdsNavDestinationTitleMode](ui-design-hdsnavdestination.md#section195465713522) | 是 | 页面标题栏显示模式。默认值：HdsNavDestinationTitleMode.MINI。 |

## 事件

支持设备PhonePC/2in1TabletTV

### onShown

支持设备PhonePC/2in1TabletTV

onShown(callback: Callback<void>)

当该HdsNavDestination页面显示时触发此回调。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**5.1.0(18)

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](ts-types.md#callback12)<void> | 是 | 当该HdsNavDestination页面显示时触发的回调。 |

### onHidden

支持设备PhonePC/2in1TabletTV

onHidden(callback: Callback<void>)

当该HdsNavDestination页面隐藏时触发此回调。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**5.1.0(18)

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](ts-types.md#callback12)<void> | 是 | 当该HdsNavDestination页面隐藏时触发的回调。 |

### onReady

支持设备PhonePC/2in1TabletTV

onReady(callback: Callback<NavDestinationContext>)

当HdsNavDestination即将构建子组件之前会触发此回调。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**5.1.0(18)

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](ts-types.md#callback12)<[NavDestinationContext](ts-basic-components-navdestination.md#navdestinationcontext11)> | 是 | 当该HdsNavDestination即将构建子组件之前会触发的回调。 |

### onWillAppear

支持设备PhonePC/2in1TabletTV

onWillAppear(callback: Callback<void>)

当该HdsNavDestination挂载之前触发此回调。在该回调中允许修改页面栈，当前帧生效。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**5.1.0(18)

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](ts-types.md#callback12)<void> | 是 | 当该HdsNavDestination挂载之前触发的回调。 |

### onWillDisappear

支持设备PhonePC/2in1TabletTV

onWillDisappear(callback: Callback<void>)

当该HdsNavDestination卸载之前触发的生命周期（有转场动画时，在转场动画开始之前触发）。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**5.1.0(18)

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](ts-types.md#callback12)<void> | 是 | 当该HdsNavDestination卸载之前触发的生命周期（有转场动画时，在转场动画开始之前触发）。 |

### onWillShow

支持设备PhonePC/2in1TabletTV

onWillShow(callback: Callback<void>)

当该HdsNavDestination显示之前触发此回调。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**5.1.0(18)

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](ts-types.md#callback12)<void> | 是 | 当该HdsNavDestination显示之前触发的回调。 |

### onWillHide

支持设备PhonePC/2in1TabletTV

onWillHide(callback: Callback<void>)

当该HdsNavDestination隐藏之前触发此回调。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**5.1.0(18)

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](ts-types.md#callback12)<void> | 是 | 当该HdsNavDestination隐藏之前触发的回调。 |

### onBackPressed

支持设备PhonePC/2in1TabletTV

onBackPressed(callback: Callback<void, boolean>)

当与HdsNavigation绑定的页面栈中存在内容时，此回调生效。当点击返回键时，触发该回调。

返回值为true时，表示重写返回键逻辑，返回值为false时，表示回退到上一个页面。不推荐同时设置返回键自定义事件与onBackPressed回调。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](ts-types.md#callback12)<void, boolean> | 是 | 当与HdsNavigation绑定的页面栈中存在内容时，并且点击返回键时，触发的回调。 |

## HdsNavDestinationTitleMode

支持设备PhonePC/2in1TabletTV

标题栏显示模式枚举。

**系统能力：**SystemCapability.UIDesign.HDSComponent.Core

**起始版本：**6.0.0(20)

| 名称 | 值 | 说明 |
| --- | --- | --- |
| MINI | 100 | 固定为小标题模式。标题栏高度为56vp。 |
| MODAL | 101 | 固定为半模态模式。背板高度64vp，标题栏高度为56vp，上padding为8vp。 |

## 示例

支持设备PhonePC/2in1TabletTV

通过titleBar属性，自定义设置标题栏随内容区滚动的动态模糊样式。

收起

自动换行

深色代码主题

复制

```typescript
1. import { HdsNavDestination, HdsNavDestinationAttribute, ScrollEffectType } from '@kit.UIDesignKit';
2. import { LengthMetrics } from '@kit.ArkUI';

4. const  TITLE_BAR_HEIGHT_MINI: number = 56;

6. @Entry
7. @Component
8. struct PageOne {
9. scroller: Scroller = new Scroller()

11. build() {
12. HdsNavDestination() {
13. Scroll(this.scroller) {
14. Column() {
15. Blank().height(TITLE_BAR_HEIGHT_MINI)
16. Image($r('app.media.scenery')).width('100%') // scenery为自定义资源，开发者需替换本地资源
17. }
18. }.edgeEffect(EdgeEffect.Spring).scrollBar(BarState.Off)
19. }
20. .titleBar({
21. padding: {
22. start: LengthMetrics.vp(2),
23. end: LengthMetrics.vp(2)
24. },
25. style: {
26. scrollEffectOpts: {
27. enableScrollEffect: true,
28. scrollEffectType: ScrollEffectType.COMMON_BLUR,
29. blurEffectiveStartOffset: LengthMetrics.vp(0),
30. blurEffectiveEndOffset: LengthMetrics.vp(20)
31. },
32. originalStyle: {
33. backgroundStyle: {
34. backgroundColor: $r('sys.color.ohos_id_color_background'),
35. },
36. contentStyle: {
37. titleStyle: { mainTitleColor: $r('sys.color.font_primary'), subTitleColor: $r('sys.color.font_secondary') },
38. menuStyle: { backgroundColor: $r('sys.color.comp_background_tertiary'), iconColor: $r('sys.color.icon_primary') },
39. backIconStyle: { backgroundColor: $r('sys.color.comp_background_tertiary'), iconColor: $r('sys.color.icon_primary') }
40. }
41. },
42. scrollEffectStyle: {
43. backgroundStyle: {
44. backgroundColor: $r('sys.color.ohos_id_color_background_transparent'),
45. },
46. contentStyle: {
47. titleStyle: { mainTitleColor: $r('sys.color.font_primary'), subTitleColor: $r('sys.color.font_secondary') },
48. menuStyle: { backgroundColor: $r('sys.color.comp_background_tertiary'), iconColor: $r('sys.color.icon_primary') },
49. backIconStyle: { backgroundColor: $r('sys.color.comp_background_tertiary'), iconColor: $r('sys.color.icon_primary') }
50. }
51. }
52. },
53. content: {
54. title: {
55. mainTitle: "PageOne",
56. },
57. menu: {
58. value: [{
59. content: {
60. label: 'menu1',
61. icon: 'resources/base/media/startIcon.png',
62. isEnabled: true,
63. action: () => {
64. console.info("HdsNavDestination menu1");
65. }
66. }
67. }, {
68. content: {
69. label: 'menu2',
70. icon: 'resources/base/media/startIcon.png',
71. isEnabled: true,
72. action: () => {
73. console.info("HdsNavDestination menu2");
74. }
75. }
76. }]
77. },
78. }
79. })
80. .systemBarStyle({ statusBarContentColor: '#0A59F7' }, { statusBarContentColor: '#C7C7CD' })
81. .hideBackButton(false)
82. }
83. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163340.19766234261933400437865936332381:50001231000000:2800:5C369BB7FE1CD08E3CE13B03AB7BFB890A438F1FB90237FA530BCEB5B9460F96.gif "点击放大")

HdsNavDestination更多示例可以参考HdsNavigation[示例代码](ui-design-hdsnavigation.md#section86814120266)。
