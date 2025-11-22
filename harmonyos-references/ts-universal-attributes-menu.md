---
title: 菜单控制-弹窗控制-通用属性-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-menu
generated: '2025-10-18 05:00:57'
---

为组件绑定弹出式菜单，支持长按、点击或鼠标右键来触发菜单的弹出，菜单项以垂直列表形式显示。

说明

- 从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
- CustomBuilder不支持使用bindMenu和bindContextMenu弹出菜单。可以使用[Menu组件](ts-basic-components-menu.md)来实现多级菜单。
- 弹出菜单的文本内容不支持长按选中。
- 当窗口大小发生变化以及点击菜单内容区时，菜单自动隐藏。
- 如果组件是可拖动节点且未指定bindContextMenu的preview，菜单弹出时会显示拖拽预览图，且菜单选项和预览图不会相互避让。开发者可根据使用场景设置preview或将目标节点设置为不可拖动。
- 从API version 12开始，菜单支持长按500ms弹出子菜单，支持按压态跟随手指移动。

  1. 仅支持使用[Menu组件](ts-basic-components-menu.md)且子组件包含[MenuItem](ts-basic-components-menuitem.md)或[MenuItemGroup](ts-basic-components-menuitemgroup.md)的场景。
  2. 仅支持[MenuPreviewMode](ts-universal-attributes-menu.md#menupreviewmode11)设置为NONE的菜单。
- 菜单最大宽度受设备所占栅格限制，即使设置宽度100%，也不会占满屏幕。
- 菜单绑定的组件对象销毁时，菜单消失。
- [bindContextMenu](ts-universal-attributes-menu.md#bindcontextmenu8)仅支持在子窗中显示，[bindMenu](ts-universal-attributes-menu.md#bindmenu)可以通过配置[MenuOptions](ts-universal-attributes-menu.md#menuoptions10)中的showInSubWindow属性设置是否在子窗中显示。

## bindMenu

支持设备PhonePC/2in1TabletTVWearable

bindMenu(content: Array<MenuElement> | CustomBuilder, options?: MenuOptions): T

给组件绑定菜单，点击后弹出菜单。弹出的菜单项支持图标+文本排列以及自定义组件两种功能。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| content | Array<[MenuElement](ts-universal-attributes-menu.md#menuelement)> | [CustomBuilder](ts-types.md#custombuilder8) | 是 | 配置菜单项图标和文本的数组，或者自定义组件。 |
| options | [MenuOptions](ts-universal-attributes-menu.md#menuoptions10) | 否 | 配置弹出菜单的参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## bindMenu11+

支持设备PhonePC/2in1TabletTVWearable

bindMenu(isShow: boolean, content: Array<MenuElement> | CustomBuilder, options?: MenuOptions): T

给组件绑定菜单，菜单的显隐通过控制绑定的isShow触发。弹出的菜单项支持图标+文本排列以及自定义组件两种功能。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isShow | boolean | 是 | 支持开发者通过状态变量控制显隐，值为true时弹出菜单，值为false时关闭菜单，默认值为false。菜单必须等待页面全部构建才能展示，因此不能在页面构建中设置为true，否则会导致显示位置及形状错误，该参数从API version 18开始支持[!!语法](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-binding#系统组件参数双向绑定)双向绑定变量。 |
| content | Array<[MenuElement](ts-universal-attributes-menu.md#menuelement)> | [CustomBuilder](ts-types.md#custombuilder8) | 是 | 配置菜单项图标和文本的数组，或者自定义组件。 |
| options | [MenuOptions](ts-universal-attributes-menu.md#menuoptions10) | 否 | 配置弹出菜单的参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## bindContextMenu8+

支持设备PhonePC/2in1TabletTVWearable

bindContextMenu(content: CustomBuilder, responseType: ResponseType, options?: ContextMenuOptions): T

给组件绑定菜单，控制菜单显隐的触发方式为长按或右键点击，弹出的菜单项需自定义。若需通过代码逻辑控制菜单显隐，请使用[bindContextMenu12+](ts-universal-attributes-menu.md#bindcontextmenu12)。

说明

不支持在输入法类型窗口中使用bindContextMenu(默认子窗实现)，详情见输入法框架的约束与限制说明[createPanel](js-apis-inputmethodengine.md#createpanel10-1)。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| content | [CustomBuilder](ts-types.md#custombuilder8) | 是 | 自定义菜单内容构造器。 |
| responseType | [ResponseType](ts-appendix-enums.md#responsetype8) | 是 | 菜单弹出条件，长按或者右键点击。不支持鼠标长按。 |
| options | [ContextMenuOptions](ts-universal-attributes-menu.md#contextmenuoptions10) | 否 | 配置弹出菜单的参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## bindContextMenu12+

支持设备PhonePC/2in1TabletTVWearable

bindContextMenu(isShown: boolean, content: CustomBuilder, options?: ContextMenuOptions): T

给组件绑定菜单，菜单的显隐通过控制绑定的isShown触发。

当isShown为true时，弹出菜单；为false时，隐藏菜单。菜单项支持自定义。

菜单弹出位置仅有placement设置决定，与点击位置无关。

说明

不支持在输入法类型窗口中使用bindContextMenu(默认子窗实现)，详情见输入法框架的约束与限制说明[createPanel](js-apis-inputmethodengine.md#createpanel10-1)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isShown | boolean | 是 | 支持开发者通过状态变量控制显隐，值为true时弹出菜单，值为false时关闭菜单，默认值为false。菜单必须等待页面全部构建完成后才能展示，如果在页面构建前或构建中设置为true，可能导致显示位置及形状错误、无法正常弹出显示等问题。不支持长按触发拖拽。该参数从API version 18开始支持[!!语法](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-binding#系统组件参数双向绑定)双向绑定变量。 |
| content | [CustomBuilder](ts-types.md#custombuilder8) | 是 | 自定义菜单内容构造器。 |
| options | [ContextMenuOptions](ts-universal-attributes-menu.md#contextmenuoptions10) | 否 | 配置弹出菜单的参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## MenuElement

支持设备PhonePC/2in1TabletTVWearable

菜单项的图标、文本和交互信息。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| value | [ResourceStr](ts-types.md#resourcestr) | 否 | 否 | 菜单项文本。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| icon10+ | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 菜单项图标。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| enabled11+ | boolean | 否 | 是 | 菜单条目是否可进行交互。  默认值：true，菜单条目可以进行交互。  值为false时，菜单条目不可以进行交互。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| action | () => void | 否 | 否 | 点击菜单项的事件回调。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| symbolIcon12+ | [SymbolGlyphModifier](ts-universal-attributes-text-style.md#symbolglyphmodifier12) | 否 | 是 | 设置菜单项图标。通过Modifier配置菜单项图标，若同时配置symbolIcon和icon的情况下，icon图标不显示。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |

## MenuOptions10+

支持设备PhonePC/2in1TabletTVWearable

继承自[ContextMenuOptions](ts-universal-attributes-menu.md#contextmenuoptions10)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| title | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 菜单标题。  **说明：**  仅在content设置为Array<[MenuElement](ts-universal-attributes-menu.md#menuelement)> 时生效。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| showInSubWindow11+ | boolean | 否 | 是 | 是否在子窗口显示菜单。值为true表示在子窗口显示菜单，值为false表示不在子窗显示菜单。  默认值：2in1设备上为true，其他设备为false。  **说明：**  仅对2in1设备生效。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |

## ContextMenuOptions10+

支持设备PhonePC/2in1TabletTVWearable

菜单项的信息。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| offset | [Position](ts-types.md#position) | 否 | 是 | 菜单弹出位置的偏移量，不会导致菜单显示超出屏幕范围。  默认值：{ x: 0, y: 0 }，不支持设置百分比。  **说明：**  菜单类型为相对⽗组件区域弹出时，⾃动根据菜单位置属性 (placement)将区域的宽或⾼计⼊偏移量中。  offset最终取值与placement设置值的关系参见表1：同时设置offset与placement时菜单的偏移位置。  未设置、异常值或者undefined时按默认{ x: 0, y: 0 }处理。若传入偏移量超出屏幕范围外，则会就近约束到屏幕范围内。  如果菜单调整了显示位置（与placement初始值主方向不⼀致），则偏移值 (offset) 失效。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| placement | [Placement](ts-appendix-enums.md#placement8) | 否 | 是 | 菜单组件优先显示的位置，当前位置显示不下时，会自动调整位置。  **说明：**  placement值设置为undefined、null或没有设置此选项时，按未设置placement处理，当使用[bindMenu](ts-universal-attributes-menu.md#bindmenu11)，按默认值：Placement.BottomLeft设置，当使用[bindContextMenu8+](ts-universal-attributes-menu.md#bindcontextmenu8)，菜单跟随点击位置弹出；当使用[bindContextMenu12+](ts-universal-attributes-menu.md#bindcontextmenu12)，按默认值：Placement.BottomLeft设置。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| enableArrow | boolean | 否 | 是 | 是否显示箭头。如果菜单的大小和位置不足以放置箭头时，不会显示箭头。  默认值：false，不显示箭头。  **说明：**  enableArrow为true时，placement未设置或者值为非法值，默认在目标物上方显示，否则按照placement的位置优先显示。当前位置显示不下时，会自动调整位置，enableArrow为undefined时，不显示箭头。bindContextMenu从API version 10开始支持该属性；bindMenu从API version 12开始支持该属性。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| enableHoverMode18+ | boolean | 否 | 是 | 菜单组件是否响应悬停态（半折叠状态）变化，即在悬停态下是否触发避让折痕区域。  默认值：false，2in1设备默认为true。未设置或者值为非法值时，生效默认值。  **说明：**  1. 如果菜单的弹出位置在悬停态折痕区域，菜单组件不会响应悬停态。  2. 2in1设备从API version 20开始生效。  3. 2in1设备仅在窗口瀑布模式下生效。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |
| arrowOffset | [Length](ts-types.md#length) | 否 | 是 | 箭头在菜单处的偏移。偏移量必须合法且转换为具体数值时大于0才会生效，另外该值生效时不会导致箭头超出菜单四周的安全距离。  默认值：0  单位：vp  **说明：**  箭头距菜单四周的安全距离为菜单圆角大小与箭头宽度的一半之和。  根据配置的placement来计算是在水平还是垂直方向上偏移。  箭头在菜单水平方向时，偏移量为箭头至最左侧箭头安全距离处的距离。箭头在菜单垂直方向时，偏移量为箭头至最上侧箭头安全距离处的距离。  根据配置的placement的不同，箭头展示的默认位置不同：  在菜单不发生避让的情况下，箭头最终位置与placement设置值的关系参见表2：同时设置arrowOffset与placement时菜单箭头的默认位置。  bindContextMenu从API version 10开始支持该属性；bindMenu从API version 12开始支持该属性。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| preview11+ | [MenuPreviewMode](ts-universal-attributes-menu.md#menupreviewmode11) | [CustomBuilder](ts-types.md#custombuilder8) | 否 | 是 | 长按悬浮菜单或使用[bindContextMenu12+](ts-universal-attributes-menu.md#bindcontextmenu12)显示菜单的预览内容样式，可以为目标组件的截图，也可以为用户自定义的内容。  默认值：MenuPreviewMode.NONE，无预览内容。  **说明：**  - 不支持responseType为ResponseType.RightClick时触发，如果responseType为ResponseType.RightClick，则不会显示预览内容。  - 当未设置preview参数或preview参数设置为MenuPreviewMode.NONE时，enableArrow参数生效。  - 当preview参数设置为MenuPreviewMode.IMAGE或CustomBuilder时，enableArrow为true时也不显示箭头。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| previewAnimationOptions11+ | [ContextMenuAnimationOptions](ts-universal-attributes-menu.md#contextmenuanimationoptions11) | 否 | 是 | 控制长按预览的显示效果。  默认值：{ scale: [0.95, 1.1], transition: undefined, hoverScale: undefined }。  **说明：**  倍率设置参数小于等于0时，不生效。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| onAppear | () => void | 否 | 是 | 菜单弹出时的事件回调。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| onDisappear | () => void | 否 | 是 | 菜单消失时的事件回调。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| aboutToAppear11+ | () => void | 否 | 是 | 菜单显示动效前的事件回调。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| aboutToDisappear11+ | () => void | 否 | 是 | 菜单退出动效前的事件回调。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| backgroundColor11+ | [ResourceColor](ts-types.md#resourcecolor) | 否 | 是 | 菜单背板颜色。  默认值：Color.Transparent。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| backgroundBlurStyle11+ | [BlurStyle](ts-universal-attributes-background.md#blurstyle9) | 否 | 是 | 菜单背板模糊材质。  默认值：BlurStyle.COMPONENT_ULTRA_THICK。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| transition12+ | [TransitionEffect](ts-transition-animation-component.md#transitioneffect10对象说明) | 否 | 是 | 设置菜单显示和退出的过渡效果。  **说明：**  菜单退出动效过程中，进行横竖屏切换，菜单会避让。二级菜单不继承自定义动效。弹出过程可以点击二级菜单，退出动效执行过程不允许点击二级菜单。  详细描述见[TransitionEffect](ts-transition-animation-component.md#transitioneffect10对象说明)对象说明。  动效曲线使用弹簧曲线，在动效退出时，由于弹簧曲线的回弹震荡，菜单消失后有较长的拖尾，使得其他事件无法响应。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| borderRadius12+ | [Length](ts-types.md#length) | [BorderRadiuses](ts-types.md#borderradiuses9) | [LocalizedBorderRadiuses](ts-types.md#localizedborderradiuses12) | 否 | 是 | 设置菜单的边框圆角半径。  默认值：2in1设备上默认值8vp，其他设备上默认值20vp。  **说明：**  支持百分比。  当水平方向两个圆角半径之和的最大值超出菜单宽度或垂直方向两个圆角半径之和的最大值超出菜单高度时，采用菜单默认圆角半径值。  当设置Length类型且传参为异常值时，菜单圆角取默认值。  当设置BorderRadiuses或LocalizedBorderRadiuses类型且传参为异常值时，菜单默认没有圆角。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| previewBorderRadius19+ | [BorderRadiusType](ts-universal-attributes-menu.md#borderradiustype19) | 否 | 是 | 设置预览图边框圆角半径。  默认值：16vp  **说明：**  当水平方向上两个圆角半径之和的最大值超过预览图的宽度，或者垂直方向上两个圆角半径之和的最大值超过预览图的高度时，应采用预览图所能允许的最大圆角半径值。  圆角设置越大，圆角动画变化越快。  **元服务API：** 从API version 19开始，该接口支持在元服务中使用。 |
| layoutRegionMargin13+ | [Margin](ts-types.md#margin) | 否 | 是 | 设置预览图与菜单布局时距上下左右边界的最小边距。  **说明：**  仅支持vp、px、fp、lpx、百分比。  当margin设置异常值或负值时，按默认值处理。  若preview为CustomBuilder，设置margin.left或margin.right时，预览图取消最大栅格的宽度限制。  注意应避免设置过大的margin导致布局区域变小，使得预览图和菜单无法正常布局。  当水平方向上margin之和超过布局最大宽度时，margin.left和margin.right均不生效，按默认值处理。  当垂直方向上margin之和超过布局最大高度时，margin.top和margin.bottom均不生效，按默认值处理。  距左右和上下的最小边距默认分别为12vp和16vp。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |
| backgroundBlurStyleOptions18+ | [BackgroundBlurStyleOptions](ts-universal-attributes-background.md#backgroundblurstyleoptions10对象说明) | 否 | 是 | 背景模糊效果。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |
| backgroundEffect18+ | [BackgroundEffectOptions](ts-universal-attributes-background.md#backgroundeffectoptions11) | 否 | 是 | 背景效果参数。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |
| hapticFeedbackMode18+ | [HapticFeedbackMode](ts-universal-attributes-menu.md#hapticfeedbackmode18) | 否 | 是 | 菜单弹出时振动效果。  默认值：HapticFeedbackMode.DISABLED，菜单弹出时不振动。  **说明：**  只有一级菜单可配置弹出时振动效果。  仅当用户启用系统触感反馈且在工程的[module.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)中配置requestPermissions字段开启ohos.permission.VIBRATE振动权限时，方可生效。配置如下：    **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |
| outlineWidth20+ | [Dimension](ts-types.md#dimension10) | [EdgeOutlineWidths](ts-types.md#edgeoutlinewidths11对象说明) | 否 | 是 | 设置菜单边框外描边宽度。  默认值：0vp  **说明：**  不支持百分比，若需要外描边效果outlineWidth为必填项。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| outlineColor20+ | [ResourceColor](ts-types.md#resourcecolor) | [EdgeColors](ts-types.md#edgecolors9) | 否 | 是 | 设置菜单边框外描边颜色。  **说明：**  默认值：'#19ffffff'  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| mask20+ | boolean | [MenuMaskType](ts-universal-attributes-menu.md#menumasktype20类型说明) | 否 | 是 | 设置菜单是否有蒙层及蒙层样式。如果设置为false，则没有蒙层；如果设置为true，则有蒙层；如果设置为MenuMaskType，则自定义蒙层的样式。  默认值：菜单有预览图时默认显示蒙层，否则不显示。  **说明：**  当设备配置不显示菜单蒙层时，该接口不生效。如当前在2in1设备上该接口不生效。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| modalMode20+ | [ModalMode](ts-universal-attributes-menu.md#modalmode20枚举说明) | 否 | 是 | 设置菜单的模态模式。  **说明：**  默认值：ModalMode.AUTO  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| anchorPosition20+ | [Position](ts-types.md#position) | 否 | 是 | 通过设定水平与垂直偏移量，控制菜单相对于绑定组件左上角的弹出位置，与单独使用offset接口不同的是可以覆盖显示在绑定组件上。  默认值：{ x: 0, y: 0 }，不支持设置百分比。  **说明：**  1. 当菜单处于预览状态时，设定的定位偏移量将无法生效。  2. 预设的placement对齐参数将不再生效。  3. 叠加offset参数的偏移量，最终确定菜单的精确显示位置。  4.当水平与垂直偏移量均设为负值时，菜单以绑定组件左下角为基准点进行显示。  5.当水平或垂直偏移量存在负值时，组件将以绑定组件的左上角为定位基准点，通过叠加偏移量参数实现反向偏移。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| onWillAppear20+ | [Callback<void>](ts-types.md#callback12) | 否 | 是 | 菜单显示动效前的事件回调。  **说明：**  1. 正常时序依次为：aboutToAppear>>onWillAppear>>onAppear>>onDidAppear>>aboutToDisappear>>onWillDisappear>>onDisappear>>onDidDisappear。  2. aboutToAppear是初始化时触发调用，onWillAppear是在动画执行前触发调用，onWillAppear在aboutToAppear之后执行。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| onDidAppear20+ | [Callback<void>](ts-types.md#callback12) | 否 | 是 | 菜单弹出时的事件回调。  **说明：**  1. 正常时序依次为：aboutToAppear>>onWillAppear>>onAppear>>onDidAppear>>aboutToDisappear>>onWillDisappear>>onDisappear>>onDidDisappear。  2. 快速点击弹出，消失菜单时，存在onWillDisappear在onDidAppear前生效。  3. 当菜单入场动效未完成时关闭菜单，该回调不会触发。  4.onAppear和onDidAppear触发时机相同，onDidAppear在onAppear后生效。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| onWillDisappear20+ | [Callback<void>](ts-types.md#callback12) | 否 | 是 | 菜单退出动效前的事件回调。  **说明：**  1. 正常时序依次为：aboutToAppear>>onWillAppear>>onAppear>>onDidAppear>>aboutToDisappear>>onWillDisappear>>onDisappear>>onDidDisappear。  2. 快速点击弹出，消失菜单时，存在onWillDisappear在onDidAppear前生效。  3. aboutToDisappear和onWillDisappear触发时机相同，onWillDisappear在aboutToDisappear后生效。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| onDidDisappear20+ | [Callback<void>](ts-types.md#callback12) | 否 | 是 | 菜单消失时的事件回调。  **说明：**  1. 正常时序依次为：aboutToAppear>>onWillAppear>>onAppear>>onDidAppear>>aboutToDisappear>>onWillDisappear>>onDisappear>>onDidDisappear。  2. onDisappear和onDidDisappear触发时机相同，onDidDisappear在onDisappear后生效。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| previewScaleMode20+ | [PreviewScaleMode](ts-universal-attributes-menu.md#previewscalemode20枚举说明) | 否 | 是 | 预览图缩放方式。  默认值：PreviewScaleMode.AUTO  **说明：**  布局空间不足时，控制预览图的缩放方式。未设置或设置undefined按照PreviewScaleMode.AUTO处理。当设置成PreviewScaleMode.CONSTANT时，如果预览图过大，剩余的空间不足以放置菜单时，菜单将重叠显示在预览图之下。  预览图的最大宽高不会超过预览图最大可布局区域（窗口大小减去上下左右的安全边距）。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| availableLayoutArea20+ | [AvailableLayoutArea](ts-universal-attributes-menu.md#availablelayoutarea20枚举说明) | 否 | 是 | 设置预览图宽高的可布局区域，预览图的百分比依据此设置计算，最终可能因安全区限制而被压缩或裁剪。  **说明：**  未设置或设置为undefined时，百分比依据窗口大小计算。若设置为AvailableLayoutArea.SAFE_AREA，预览图的可布局区域为窗口大小减去上下左右的安全边距。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |

**表1：同时设置offset与placement时菜单的偏移位置**

| placement设置的值 | 菜单的偏移量说明 |
| --- | --- |
| Placement.TopLeft、Placement.Top、Placement.TopRight | offset的x为正数，菜单相对组件向右进行偏移，offset的y为正数，菜单相对组件向上进行偏移。 |
| Placement.BottomLeft、Placement.Bottom、Placement.BottomRight | offset的x为正数，菜单相对组件向左进行偏移，offset的y为正数，菜单相对组件向下进行偏移。 |
| Placement.RightTop、Placement.Right、Placement.RightBottom | offset的x为正数，菜单相对组件向右进行偏移，offset的y为正数，菜单相对组件向下进行偏移。 |

**表2：同时设置arrowOffset与placement时菜单箭头的默认位置**

| placement设置的值 | 菜单箭头的位置说明 |
| --- | --- |
| Placement.Top、Placement.Bottom | 箭头显示在水平方向且默认居中，且距离菜单左侧边缘距离为箭头安全距离。 |
| Placement.Left、Placement.Right | 箭头显示在垂直方向且默认居中，且距离菜单上侧距离为箭头安全距离。 |
| Placement.TopLeft、Placement.BottomLeft | 箭头默认显示在水平方向，且距离菜单左侧边缘距离为箭头安全距离。 |
| Placement.TopRight、Placement.BottomRight | 箭头默认显示在水平方向，且距离菜单右侧距离为箭头安全距离。 |
| Placement.LeftTop、Placement.RightTop | 箭头默认显示在垂直方向，且距离菜单上侧距离为箭头安全距离。 |
| Placement.LeftBottom、Placement.RightBottom | 箭头默认显示在垂直方向，且距离菜单下侧距离为箭头安全距离。 |

## MenuPreviewMode11+

支持设备PhonePC/2in1TabletTVWearable

菜单的预览样式。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| NONE | 0 | 不显示预览内容。 |
| IMAGE | 1 | 预览内容为触发长按悬浮菜单组件的截图。 |

## ContextMenuAnimationOptions11+

支持设备PhonePC/2in1TabletTVWearable

长按预览时显示的样式信息。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| scale | [AnimationRange](ts-universal-attributes-menu.md#animationrange11)<number> | 否 | 是 | 动画开始和结束时相对预览原图缩放比例。  默认值：[0.95, 1.1]  **说明：**  缩放比例需要根据实际开发场景设置，建议设置值为小于预览图宽度或布局的最大限制。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| transition12+ | [TransitionEffect](ts-transition-animation-component.md#transitioneffect10对象说明) | 否 | 是 | 设置菜单显示和退出的过渡效果。  **说明：**  在菜单退出动效过程中，横竖屏切换时，菜单会避让。二级菜单不继承自定义动效。弹出过程中可以点击二级菜单，但在退出动效执行过程中不允许点击二级菜单。  详细描述见[TransitionEffect](ts-transition-animation-component.md#transitioneffect10对象说明)对象说明。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| hoverScale12+ | [AnimationRange](ts-universal-attributes-menu.md#animationrange11)<number> | 否 | 是 | 设置预览自定义长按场景下，浮起原组件截图的缩放动画开始和结束时相对预览原图缩放比例，且有与预览图的切换的过渡动效。  **说明：**  倍率设置参数小于等于0时，不生效。  [bindContextMenu12+](ts-universal-attributes-menu.md#bindcontextmenu12)场景下，不生效。  设置transition接口时，不生效。  使用此接口且同时使用scale接口时，scale接口起始值不生效。  为保障最佳体验，最终预览图尺寸不建议小于原组件截图尺寸。当前预览动效宽高会受组件截图和自定义预览大小影响，请根据实际使用情况自行保障展示效果。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| hoverScaleInterruption20+ | boolean | 否 | 是 | 设置预览自定义长按场景且hoverScale为true时，在触发拖拽效果前抬起手是否允许取消预览菜单弹出。true表示允许取消预览菜单弹出，false表示不允许取消预览菜单弹出。  默认值：false  **说明：**  未设置hoverScale接口或设置了transition接口时，该参数不生效。长按时长不足以触发拖拽效果时抬起手，预览菜单hoverScale效果回退，预览菜单不弹出，并可触发原组件上绑定的click等手势事件。长按时长足以触发拖拽效果后抬起手，预览菜单正常弹出，并不再触发原组件上绑定的click等手势事件。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |

## AnimationRange11+

支持设备PhonePC/2in1TabletTVWearable

type AnimationRange<T>=[from: T, to: T]

动画开始和结束时相对预览原图缩放比例。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

| 类型 | 说明 |
| --- | --- |
| [from: T, to: T] | from表示动画开始时相对预览原图缩放比例，to表示动画结束时相对预览原图缩放比例。 |

## HapticFeedbackMode18+

支持设备PhonePC/2in1TabletTVWearable

菜单弹出时振动效果。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| DISABLED | 0 | 菜单弹出时不振动。 |
| ENABLED | 1 | 菜单弹出时振动。 |
| AUTO | 2 | 菜单振动效果跟随系统，当前为菜单有蒙层时振动。 |

## BorderRadiusType19+

支持设备PhonePC/2in1TabletTVWearable

type BorderRadiusType = [Length](ts-types.md#length) | [BorderRadiuses](ts-types.md#borderradiuses9) | [LocalizedBorderRadiuses](ts-types.md#localizedborderradiuses12)

圆角类型。

**元服务API：** 从API version 19开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 类型 | 说明 |
| --- | --- |
| [Length](ts-types.md#length) | 长度类型，用于描述尺寸单位。 |
| [BorderRadiuses](ts-types.md#borderradiuses9) | 圆角类型，用于描述组件边框圆角半径。 |
| [LocalizedBorderRadiuses](ts-types.md#localizedborderradiuses12) | 圆角类型，用于描述组件边框圆角半径。 |

## MenuMaskType20+类型说明

支持设备PhonePC/2in1TabletTVWearable

设置蒙层样式。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| color | [ResourceColor](ts-types.md#resourcecolor) | 否 | 是 | 设置蒙层颜色。  默认值：$r('sys.color.ohos_id_color_mask_thin') |
| backgroundBlurStyle | [BlurStyle](ts-universal-attributes-background.md#blurstyle9) | 否 | 是 | 设置蒙层模糊材质。  默认值：BlurStyle.BACKGROUND_THIN |

## ModalMode20+枚举说明

支持设备PhonePC/2in1TabletTVWearable

子窗菜单的模态模式。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| AUTO | 0 | 自动模式，菜单组件在当前设备的默认行为。当前版本在所有设备上的效果等同于ModalMode.NONE。 |
| NONE | 1 | 除菜单自身区域外，其他区域均可传递事件，下层控件可响应事件。 |
| TARGET_WINDOW | 2 | 菜单所在应用的窗口与菜单区域不可传递事件，其他区域可传递事件。 |

## PreviewScaleMode20+枚举说明

支持设备PhonePC/2in1TabletTVWearable

预览图的缩放方式。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| AUTO | 0 | 预览图根据[Placement](ts-appendix-enums.md#placement8)自动调整预览图宽高及缩放。 |
| CONSTANT | 1 | 预览图不缩放，大小保持不变。最终仍会受到安全区的限制而出现压缩、裁剪。 |
| MAINTAIN | 2 | 预览图缩放时保持宽高比。 |

## AvailableLayoutArea20+枚举说明

支持设备PhonePC/2in1TabletTVWearable

预览图宽高设置为百分比时的参考可布局区域大小。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| SAFE_AREA | 0 | 参考可布局区域大小为窗口大小减去上下左右安全边距。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（弹出普通菜单）

从API version 7开始，该示例为bindMenu通过配置MenuElement弹出普通菜单。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct MenuExample {
5. build() {
6. Column() {
7. Text('click for Menu')
8. .bindMenu([
9. {
10. value: 'Menu1',
11. action: () => {
12. console.info('handle Menu1 select');
13. }
14. },
15. {
16. value: 'Menu2',
17. action: () => {
18. console.info('handle Menu2 select');
19. }
20. },
21. ])
22. }
23. .width('100%')
24. .margin({ top: 5 })
25. }
26. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163836.48262077210358227463765761629922:50001231000000:2800:611D311E72B70E3EF19BD6397C6A17432213ABDE3B10424F352A84FDE39C4ADC.gif)

### 示例2（弹出自定义菜单）

该示例为bindMenu通过配置CustomBuilder弹出自定义菜单。同时，通过配置hapticFeedbackMode实现弹出时的振动效果。

收起

自动换行

深色代码主题

复制

```typescript
1. @Entry
2. @Component
3. struct MenuExample {
4. @State listData: number[] = [0, 0, 0];

6. @Builder MenuBuilder() {
7. Flex({ direction: FlexDirection.Column, justifyContent: FlexAlign.Center, alignItems: ItemAlign.Center }) {
8. ForEach(this.listData, (item:number, index) => {
9. Column() {
10. Row() {
11. // $r('app.media.icon')需要替换为开发者所需的图像资源文件。
12. Image($r("app.media.icon")).width(20).height(20).margin({ right: 5 })
13. Text(`Menu${index as number + 1}`).fontSize(20)
14. }
15. .width('100%')
16. .height(30)
17. .justifyContent(FlexAlign.Center)
18. .align(Alignment.Center)
19. .onClick(() => {
20. console.info(`Menu${index as number + 1} Clicked!`);
21. })

23. if (index != this.listData.length - 1) {
24. Divider().height(10).width('80%').color('#ccc')
25. }
26. }.padding(5).height(40)
27. })
28. }.width(100)
29. }

31. build() {
32. Column() {
33. Text('click for menu')
34. .fontSize(20)
35. .margin({ top: 20 })
36. .bindMenu(this.MenuBuilder, { hapticFeedbackMode: HapticFeedbackMode.ENABLED })
37. }
38. .height('100%')
39. .width('100%')
40. .backgroundColor('#f0f0f0')
41. }
42. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163836.72039689668892247392580651021309:50001231000000:2800:036186C44EF3FA266316A36799C619DA40F1C482B0E729FF51F9F1BC999F3BCB.gif)

### 示例3（长按弹出菜单）

该示例为bindContextMenu通过配置responseType.LongPress弹出菜单。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct ContextMenuExample {
5. @Builder MenuBuilder() {
6. Flex({ direction: FlexDirection.Column, justifyContent: FlexAlign.Center, alignItems: ItemAlign.Center }) {
7. Text('Test menu item 1')
8. .fontSize(20)
9. .width(100)
10. .height(50)
11. .textAlign(TextAlign.Center)
12. Divider().height(10)
13. Text('Test menu item 2')
14. .fontSize(20)
15. .width(100)
16. .height(50)
17. .textAlign(TextAlign.Center)
18. }.width(100)
19. }

21. build() {
22. Column() {
23. Text('LongPress for menu')
24. }
25. .width('100%')
26. .margin({ top: 5 })
27. .bindContextMenu(this.MenuBuilder, ResponseType.LongPress)
28. }
29. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163836.33442749276961809293560525119810:50001231000000:2800:B357453A7F0315096F22460611B4AC0EC19D452E45326C69F77C522A157FBEA8.gif)

### 示例4（右键弹出指向型菜单）

该示例为bindContextMenu通过配置responseType.RightClick、enableArrow弹出指向型菜单。同时，通过配置hapticFeedbackMode实现弹出时的振动效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct DirectiveMenuExample {
5. @Builder MenuBuilder() {
6. Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
7. Text('Options')
8. Divider().strokeWidth(2).margin(5).color('#F0F0F0')
9. Text('Hide')
10. Divider().strokeWidth(2).margin(5).color('#F0F0F0')
11. Text('Exit')
12. }
13. .width(200)
14. }

16. build() {
17. Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
18. Column() {
19. Text("DirectiveMenuExample")
20. .fontSize(20)
21. .width('100%')
22. .height("25%")
23. .backgroundColor('#F0F0F0')
24. .textAlign(TextAlign.Center)
25. .bindContextMenu(this.MenuBuilder, ResponseType.RightClick, {
26. enableArrow: true,
27. placement: Placement.Bottom,
28. hapticFeedbackMode: HapticFeedbackMode.ENABLED
29. })
30. }
31. }
32. .width('100%')
33. .height('100%')
34. }
35. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163836.48986770539558261388864810026378:50001231000000:2800:2DBBEF01B63B97402DBD63F60951173A1847AA44525C7590A41CBBF54C467C5A.png)

### 示例5（长按弹出菜单的截图预览样式）

该示例为bindContextMenu通过配置responseType.LongPress、preview的MenuPreviewMode类型弹出菜单预览样式。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct Index {
5. // $r('app.media.icon')需要替换为开发者所需的图像资源文件。
6. private iconStr: ResourceStr = $r("app.media.icon");

8. @Builder
9. MyMenu() {
10. Menu() {
11. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
12. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
13. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
14. }
15. }

17. build() {
18. Column({ space: 50 }) {
19. Column() {
20. Column() {
21. Text('preview-image')
22. .width(200)
23. .height(100)
24. .textAlign(TextAlign.Center)
25. .margin(100)
26. .fontSize(30)
27. .bindContextMenu(this.MyMenu, ResponseType.LongPress,
28. { preview: MenuPreviewMode.IMAGE,
29. previewAnimationOptions: {scale: [0.8, 1.0]},
30. })
31. .backgroundColor("#ff3df2f5")
32. }
33. }.width('100%')
34. }
35. }
36. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163836.31312341729573607363460028615013:50001231000000:2800:5FA5187D015605D402E939B80AF2D6BAC0FD3A9A2E81BEDB155CD7CD417021E1.png)

### 示例6（长按弹出菜单的自定义预览样式）

该示例为bindContextMenu通过配置responseType.LongPress、preview的CustomBuilder类型弹出菜单自定义预览样式。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct Index {
5. // $r('app.media.icon')需要替换为开发者所需的图像资源文件。
6. private iconStr: ResourceStr = $r("app.media.icon");

8. @Builder
9. MyMenu() {
10. Menu() {
11. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
12. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
13. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
14. }
15. }

17. @Builder
18. MyPreview() {
19. Column() {
20. Image($r('app.media.icon'))
21. .width(200)
22. .height(200)
23. }
24. }

26. build() {
27. Column({ space: 50 }) {
28. Column() {
29. Column() {
30. Text('preview-builder')
31. .width(200)
32. .height(100)
33. .textAlign(TextAlign.Center)
34. .margin(100)
35. .fontSize(30)
36. .bindContextMenu(this.MyMenu, ResponseType.LongPress,
37. {
38. preview: this.MyPreview
39. })
40. }
41. }.width('100%')
42. }
43. }
44. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163836.86465788963528804772773445351643:50001231000000:2800:AF2868FC7767C8A5F97A888110A363D8375E335E88E4323E67C4BF1BD34A247F.png)

### 示例7（设置状态变量弹出菜单）

该示例为bindContextMenu通过配置isShown弹出菜单预览样式。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct Index {
5. // $r('app.media.icon')需要替换为开发者所需的图像资源文件。
6. private iconStr: ResourceStr = $r("app.media.icon");
7. @State isShown: boolean = false;

9. @Builder
10. MyMenu() {
11. Menu() {
12. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
13. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
14. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
15. }
16. }

18. @Builder
19. MyPreview() {
20. Column() {
21. Image($r('app.media.icon'))
22. .width(200)
23. .height(200)
24. }
25. }

27. build() {
28. Column({ space: 50 }) {
29. Column() {
30. Column() {
31. Text('preview-builder')
32. .width(200)
33. .height(100)
34. .textAlign(TextAlign.Center)
35. .margin(100)
36. .fontSize(30)
37. .bindContextMenu(this.isShown, this.MyMenu,
38. {
39. preview: this.MyPreview,
40. aboutToDisappear: ()=>{
41. this.isShown = false;
42. }
43. })
44. Button('click')
45. .onClick(()=>{
46. this.isShown = true;
47. })
48. }
49. }.width('100%')
50. }
51. }
52. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163836.46244873204364259855824283477482:50001231000000:2800:A45287773E4B52FA4AA5D188522DDFEE10334FB940F20EED26853D3D54410791.png)

### 示例8（设置菜单和预览的动效）

该示例为bindContextMenu通过配置transition，实现自定义菜单以及菜单预览时的显示和退出动效。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct MenuExample {
5. @Builder
6. MenuBuilder() {
7. Flex({ direction: FlexDirection.Column, justifyContent: FlexAlign.Center, alignItems: ItemAlign.Center }) {
8. Text('Menu item 1')
9. .fontSize(12)
10. .width(200)
11. .height(30)
12. .textAlign(TextAlign.Center)
13. Divider().height(10)
14. Text('Menu item 2')
15. .fontSize(12)
16. .width(100)
17. .height(30)
18. .textAlign(TextAlign.Center)
19. }.width(100)
20. }

22. @Builder
23. MyPreview() {
24. Column() {
25. // $r('app.media.startIcon')需要替换为开发者所需的图像资源文件。
26. Image($r('app.media.startIcon'))
27. .width(50)
28. .height(50)
29. }
30. }

32. @State isShow: boolean = false;
33. private iconStr: ResourceStr = $r("app.media.startIcon");

35. @Builder
36. MyMenu() {
37. Menu() {
38. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
39. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
40. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
41. }
42. }

44. build() {
45. Column() {
46. Button('LongPress bindContextMenu')
47. .margin({ top: 15 })
48. .bindContextMenu(
49. this.MenuBuilder,
50. ResponseType.LongPress, {
51. transition: TransitionEffect.OPACITY.animation({ duration: 4000, curve: Curve.Ease }).combine(
52. TransitionEffect.rotate({ z: 1, angle: 180 })),
53. preview: this.MyPreview,
54. previewAnimationOptions: {
55. scale: [0.8, 1.0],
56. transition: TransitionEffect.OPACITY.animation({ duration: 4000, curve: Curve.Ease }).combine(
57. TransitionEffect.rotate({ z: 1, angle: 180 }))
58. }
59. })
60. }
61. .width('100%')
62. .margin({ top: 5 })
63. }
64. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163837.47342718775844468789235701293082:50001231000000:2800:37ECB9D296390697EFDC2F31D928BF35F1B63757DAA555314844608C1503FD60.gif)

### 示例9（设置symbol类型图标）

该示例为bindMenu通过配置MenuElement的symbolIcon弹出菜单。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { SymbolGlyphModifier } from '@kit.ArkUI';
3. @Entry
4. @Component
5. struct MenuExample {
6. @State symbolIconModifier1: SymbolGlyphModifier = new SymbolGlyphModifier($r('sys.symbol.ohos_photo')).fontSize('24vp');
7. @State symbolIconModifier2: SymbolGlyphModifier = new SymbolGlyphModifier($r('sys.symbol.ohos_photo')).fontSize('24vp');
8. build() {
9. Column() {
10. Text('click for Menu')
11. }
12. .width('100%')
13. .margin({ top: 5 })
14. .bindMenu([
15. {
16. value: 'Menu1',
17. symbolIcon:this.symbolIconModifier1,
18. action: () => {
19. console.info('handle Menu1 select');
20. }
21. },
22. {
23. value: 'Menu2',
24. symbolIcon:this.symbolIconModifier2,
25. action: () => {
26. console.info('handle Menu2 select');
27. }
28. },
29. ])
30. }
31. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163837.04561440510560275740750259553320:50001231000000:2800:2A4854F95CD5D1FB7C1D3E714DF81A1FC088723C1B2F98F3B8F29D3AEEA3C676.png)

### 示例10（设置一镜到底动效）

该示例为bindContextMenu通过配置preview中hoverScale，实现组件截图到自定义预览图的一镜到底过渡动效。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct Index {
5. // $r('app.media.xxx')需要替换为开发者所需的图像资源文件。
6. private iconStr: ResourceStr = $r("app.media.app_icon");

8. @Builder
9. MyMenu() {
10. Menu() {
11. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
12. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
13. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
14. }
15. }

17. @Builder
18. MyPreview() {
19. Column() {
20. Image($r('app.media.example'))
21. .width(200)
22. .height(200)
23. }
24. }

26. build() {
27. Column({ space: 50 }) {
28. Column() {
29. Column() {
30. Image($r('app.media.example'))
31. .width(100)
32. .height(100)
33. .margin(100)
34. .bindContextMenu(this.MyMenu, ResponseType.LongPress,
35. {
36. preview: this.MyPreview,
37. previewAnimationOptions: {
38. hoverScale: [1.0, 0.95]
39. }
40. })
41. }
42. }.width('100%')
43. }
44. }
45. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163837.12765014722382277263097503167553:50001231000000:2800:71B8855D924192B694D25B400DFA694B9F46082B8E13676586A758A0407A1C7F.gif)

### 示例11（自定义背景模糊效果参数）

该示例为bindMenu通过配置backgroundBlurStyleOptions，实现自定义菜单背景模糊效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct MenuExample {
5. build() {
6. Stack() {
7. // $r('app.media.bg')需要替换为开发者所需的图像资源文件。
8. Image($r('app.media.bg'))
9. Column() {
10. Text('click for Menu')
11. .bindMenu([
12. {
13. value: 'Menu1',
14. action: () => {
15. console.info('handle Menu1 select')
16. }
17. },
18. {
19. value: 'Menu2',
20. action: () => {
21. console.info('handle Menu2 select')
22. }
23. },
24. ],
25. {
26. backgroundBlurStyle: BlurStyle.BACKGROUND_THIN,
27. backgroundBlurStyleOptions: {
28. colorMode:ThemeColorMode.LIGHT,
29. blurOptions:{grayscale:[20,20]},
30. policy: BlurStyleActivePolicy.ALWAYS_ACTIVE,
31. adaptiveColor: AdaptiveColor.AVERAGE,
32. scale: 1
33. },
34. }
35. )
36. }
37. .width('100%')
38. .margin({ top: 5 })
39. }
40. }
41. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163837.80317033565644961741368281068581:50001231000000:2800:293E972EDBB93FCF4B3AFC6381F2078414A04ECE84449C6A4A01764156B2D81E.png)

### 示例12（自定义背景效果参数）

该示例为bindMenu通过配置backgroundEffect，实现自定义菜单背景效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct MenuExample {
5. build() {
6. Stack() {
7. // $r('app.media.bg')需要替换为开发者所需的图像资源文件。
8. Image($r('app.media.bg'))
9. Column() {
10. Text('click for Menu')
11. .bindMenu([
12. {
13. value: 'Menu1',
14. action: () => {
15. console.info('handle Menu1 select');
16. }
17. },
18. {
19. value: 'Menu2',
20. action: () => {
21. console.info('handle Menu2 select');
22. }
23. },
24. ],
25. {
26. backgroundBlurStyle: BlurStyle.BACKGROUND_THIN,
27. backgroundEffect: {
28. radius: 60,
29. saturation: 10,
30. brightness: 1,
31. color: '#661A1A1A',
32. adaptiveColor: AdaptiveColor.AVERAGE,
33. blurOptions:{grayscale:[20,20]}
34. }
35. }
36. )
37. }
38. .width('100%')
39. .margin({ top: 5 })
40. }
41. }
42. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163837.28710622367814477213813228236427:50001231000000:2800:79DB9FFF9F4F22E9BB3AAC877EE2997823A15534ADE8404F7D04372BEADB6046.png)

### 示例13（设置一镜到底动效支持抬手打断）

该示例为bindContextMenu通过配置preview中hoverScale实现一镜到底过渡动效的基础上, 再配置hoverScaleInterruption控制是否允许长按抬手取消菜单弹出。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct Index {
5. // $r('app.media.xxx')需要替换为开发者所需的图像资源文件。
6. private iconStr: ResourceStr = $r("app.media.app_icon");

8. @Builder
9. MyMenu() {
10. Menu() {
11. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
12. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
13. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
14. }
15. }

17. @Builder
18. MyPreview() {
19. Column() {
20. Image($r('app.media.example'))
21. .width(300)
22. .height(200)
23. }
24. }

26. build() {
27. Column({ space: 50 }) {
28. Column() {
29. Column() {
30. Image($r('app.media.example'))
31. .width(100)
32. .height(100)
33. .margin(100)
34. .bindContextMenu(this.MyMenu, ResponseType.LongPress,
35. {
36. preview: this.MyPreview,
37. previewAnimationOptions: {
38. hoverScale: [1.0, 0.8],
39. hoverScaleInterruption: true
40. }
41. })
42. .onClick(() => {
43. console.info('trigger onClick')
44. })
45. }
46. }.width('100%')
47. }
48. }
49. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163837.98931401689700981221586694048173:50001231000000:2800:4DB6794C48CCF4F800E43889B16010F49FF61B19BEE9397BB50DF911671D1148.gif)

### 示例14（设置预览图边框圆角半径）

该示例为bindContextMenu通过配置responseType.LongPress、preview的MenuPreviewMode类型弹出菜单预览样式、previewBorderRadius设置预览图边框圆角半径。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct Index {
5. // $r('app.media.startIcon')需要替换为开发者所需的图像资源文件。
6. private iconStr: ResourceStr = $r("app.media.startIcon");

8. @Builder
9. MyMenu() {
10. Menu() {
11. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
12. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
13. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
14. }
15. }

17. build() {
18. Column({ space: 50 }) {
19. Column() {
20. Column() {
21. Text('preview-image')
22. .width(200)
23. .height(100)
24. .textAlign(TextAlign.Center)
25. .margin(100)
26. .fontSize(30)
27. .bindContextMenu(this.MyMenu, ResponseType.LongPress,
28. {
29. preview: MenuPreviewMode.IMAGE,
30. previewBorderRadius: 50
31. })
32. .backgroundColor("#ff7fcdff")
33. }
34. }.width('100%')
35. }
36. }
37. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163837.60539503876004482415767535089188:50001231000000:2800:B35B96A618DAD0A00CCDC1BFA962D6D3D46FA0B0FEBF3FBEA99D3AD69B527C3F.jpg)

### 示例15（bindMenu配置生命周期回调）

该示例为bindMenu配置生命周期回调。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct Index {
5. // $r('app.media.startIcon')需要替换为开发者所需的图像资源文件。
6. private iconStr: ResourceStr = $r("app.media.startIcon")
7. @State isShown: boolean = false
8. @State textColor: Color = Color.Black
9. @State blueColor: Color = Color.Blue

11. @State onWillAppear: boolean = false
12. @State onDidAppear: boolean = false
13. @State onWillDisappear: boolean = false
14. @State onDidDisappear: boolean = false
15. @Builder
16. MyMenu() {
17. Menu() {
18. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
19. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
20. MenuItem({ startIcon: this.iconStr, content: "菜单选项" })
21. }
22. }

24. build() {
25. Column() {
26. Column({ space: 30 }) {
27. Text('onWillAppear').fontColor(this.onWillAppear ? this.blueColor : this.textColor)
28. Text('onDidAppear').fontColor(this.onDidAppear ? this.blueColor : this.textColor)
29. Text('onWillDisappear').fontColor(this.onWillDisappear ? this.blueColor : this.textColor)
30. Text('onDidDisappear').fontColor(this.onDidDisappear ? this.blueColor : this.textColor)
31. Button('click')
32. .onClick(() => {
33. this.isShown = true;
34. })
35. .width(100)
36. .height(50)
37. Text('callback')
38. .width(200)
39. .height(100)
40. .textAlign(TextAlign.Center)
41. .fontSize(20)
42. .fontColor(this.textColor)
43. .bindMenu(this.isShown, this.MyMenu,
44. {
45. onWillAppear:() => {
46. console.info("menu cycle life onWillAppear");
47. this.onWillAppear = true;
48. },
49. onDidAppear:() => {
50. console.info("menu cycle life onDidAppear");
51. this.onDidAppear = true;
52. },
53. onWillDisappear:() => {
54. this.isShown = false;
55. console.info("menu cycle life onWillDisappear");
56. this.onWillDisappear = true;
57. },
58. onDidDisappear:() => {
59. console.info("menu cycle life onDidDisappear");
60. this.onDidDisappear = true;
61. }
62. })
63. }
64. }.width('100%')
65. }
66. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163837.75747853987032881120425321297931:50001231000000:2800:34143C5CC6930A62ABA161FCACFAB311862FA2C7D0A20AE2B129E2648CBFBE82.gif)

### 示例16（设置菜单蒙层）

该示例为bindMenu通过配置mask属性设置菜单蒙层。

收起

自动换行

深色代码主题

复制

```typescript
1. import { SymbolGlyphModifier } from '@kit.ArkUI';

3. @Entry
4. @Component
5. struct Index {
6. @State startIconModifier: SymbolGlyphModifier = new SymbolGlyphModifier($r('sys.symbol.ohos_star'))
7. @State isShow: boolean = false;

9. @Builder
10. MyMenu() {
11. Menu() {
12. MenuItem({
13. symbolStartIcon: this.startIconModifier,
14. content: "新建文件夹",
15. })
16. MenuItem({
17. symbolStartIcon: this.startIconModifier,
18. content: "排序方式",
19. })
20. MenuItem({
21. symbolStartIcon: this.startIconModifier,
22. content: "查看方式",
23. })
24. }
25. }

27. build() {
28. Button('bindMenu')
29. .position({ top: 80, left: 80 })
30. .onClick(() => {
31. this.isShow = !this.isShow;
32. })
33. .bindMenu(this.isShow, this.MyMenu, {
34. mask: { color: 'rgba(23,169,141,0.5)', backgroundBlurStyle: BlurStyle.Thin }
35. })
36. }
37. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163837.93931431243289253350701705345251:50001231000000:2800:6ED181706AD638946EF76A37F1CA2FC668EF2BAACCF50F4C245B89D17A46C387.jpg)

### 示例17（bindMenu设置下拉菜单外描边样式）

该示例为bindMenu通过配置outlineWidth和outlineColor属性设置下拉菜单外描边样式。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct Index {
5. @Builder
6. MyMenu() {
7. Menu() {
8. MenuItem({ content: "菜单选项" })
9. MenuItem({ content: "菜单选项" })
10. MenuItem({ content: "菜单选项" })
11. }.width(200)
12. }

14. build() {
15. Column({ space: 50 }) {
16. Column() {
17. Column() {
18. Text('click for Menu')
19. .width(200)
20. .height(100)
21. .textAlign(TextAlign.Center)
22. .margin(100)
23. .fontSize(30)
24. .bindMenu(this.MyMenu,
25. {
26. outlineWidth: '5vp',
27. outlineColor: Color.Blue
28. })
29. }
30. }
31. .width('100%')
32. .height('100%')
33. .backgroundColor('#F0F2F5')
34. }
35. }
36. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163837.88753298929187955514406422119588:50001231000000:2800:99B41610E2A602B208FCF1CD89F841328039FE2073CA500167FF31329466CE53.png)

### 示例18 （bindMenu传入带参数的CustomBuilder）

该示例通过在bindMenu中传入带参数的CustomBuilder来配置菜单的具体属性。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct Index {
5. @State menuItermList: string[] = ['新建', '历史', '书签', '设置']

7. @Builder
8. MenuBuilder(itemList: string[]) {
9. Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center }) {
10. ForEach(itemList, (item: string, index) => {
11. Row() {
12. Text(item)
13. .width('100%')
14. .height(32)
15. .fontWeight(400)
16. .fontSize(14)
17. .fontColor(Color.Black)
18. .textAlign(TextAlign.Center)
19. }
20. .onClick(() => {
21. console.info('handle' + item + 'Clicked!')
22. })
23. if (index != itemList.length - 1) {
24. Divider().height(10).width('80%').color('#ccc')
25. }
26. })
27. }
28. .width(100)
29. }

31. build() {
32. Column() {
33. Text('click for Menu')
34. .bindMenu(this.MenuBuilder(this.menuItermList))
35. }
36. .height('100%')
37. .width('100%')
38. .backgroundColor('#f0f0f0')
39. }
40. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163837.14628610689614512474533558723018:50001231000000:2800:D2F65B34C980B9DA51123975237CF0351844C26C6E175AF2AC91B0B0B9A6D26A.gif)
