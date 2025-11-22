---
title: SegmentButton-系统预置UI组件库-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-segmentbutton
generated: '2025-10-18 07:04:31'
---

分段按钮组件包含页签类分段按钮、胶囊类单选分段按钮和胶囊类多选分段按钮。

说明

该组件从 API Version 11 开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```javascript
1. import { SegmentButton, SegmentButtonOptions, SegmentButtonItemOptionsArray }
from '@kit.ArkUI';
```

## 子组件

支持设备PhonePC/2in1TabletTVWearable

无

## 属性

支持设备PhonePC/2in1TabletTVWearable

不支持[通用属性](ts-component-general-attributes.md)。

## 事件

支持设备PhonePC/2in1TabletTVWearable

不支持[通用事件](ts-component-general-events.md)。

## SegmentButton

支持设备PhonePC/2in1TabletTVWearable

SegmentButton({ options: SegmentButtonOptions, selectedIndexes: number[], onItemClicked: Callback<number>, maxFontScale: number | Resource })

**装饰器类型：**@Component

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 必填 | 装饰器类型 | 说明 |
| --- | --- | --- | --- | --- |
| options | [SegmentButtonOptions](ohos-arkui-advanced-segmentbutton.md#segmentbuttonoptions) | 是 | @ObjectLink | 分段按钮选项。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| selectedIndexes | number[] | 是 | @Link | 分段按钮的选中项编号，第一项的编号为0，之后顺序增加。  **说明：**  selectedIndexes使用[@Link装饰器：父子双向同步](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-link)，仅支持有效的按钮编号（第一个按钮编号为0，之后按顺序累加），如没有选中项可传入空数组[]。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| onItemClicked13+ | Callback<number> | 否 | - | 当分段按钮选项被点击时，触发的回调函数接收被点击的选项下标作为参数。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |
| maxFontScale14+ | number | [Resource](ts-types.md#resource) | 是 | @Prop | 分段按钮选项文字的最大字体放大倍数。  取值范围：[1, 2]  当设置的值小于1时，按值为1处理，设置的值大于2时，按值为2处理。  **元服务API：** 从API version 14开始，该接口支持在元服务中使用。 |

说明

分段按钮不支持[通用属性](ts-component-general-attributes.md)。分段按钮使用当前区域可使用的最大宽度作为组件宽度，并且根据按钮个数平均分配每个按钮宽度；分段按钮高度根据按钮内容（文本及图片）自动适应，其最小高度为28vp。

## SegmentButtonOptions

支持设备PhonePC/2in1TabletTVWearable

说明

不支持设置字体类型。

分段按钮选项类用于提供初始数据和自定义属性。

**装饰器类型：** @Observed

### 属性

支持设备PhonePC/2in1TabletTVWearable

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| type | “tab” |“capsule” | 否 | 否 | 分段按钮组件的类型。  **说明：**  'tab'：页签类分段按钮，适用于页面或内容区域的切换场景。  'capsule'：胶囊类分段按钮，适用于单选或多选的选择场景。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| multiply | boolean | 否 | 否 | 分段按钮组件是否可以多选。  true: 可多选；false: 不可多选。页签类分段按钮只支持单选，设置multiply为true不生效。  值为undefined时，分段按钮不支持多选。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| buttons | [SegmentButtonItemOptionsArray](ohos-arkui-advanced-segmentbutton.md#segmentbuttonitemoptionsarray) | 否 | 否 | 分段按钮组件的按钮信息，包括图标和文本信息。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| fontColor | [ResourceColor](ts-types.md#resourcecolor) | 否 | 否 | 分段按钮组件的按钮未选中态的文本颜色。  值为undefined时，颜色为$r('sys.color.ohos_id_color_text_secondary')。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| selectedFontColor | [ResourceColor](ts-types.md#resourcecolor) | 否 | 否 | 分段按钮组件的按钮选中态的文本颜色。  值为undefined时，type为"tab"时，颜色为$r('sys.color.ohos_id_color_text_primary')。  type为"capsule"时，颜色为$r('sys.color.ohos_id_color_foreground_contrary')。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| fontSize | [DimensionNoPercentage](ohos-arkui-advanced-segmentbutton.md#dimensionnopercentage) | 否 | 否 | 分段按钮组件的按钮未选中态的字体大小，不支持百分比设置。  值为undefined时，字体大小为$r('sys.float.ohos_id_text_size_body2')。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| selectedFontSize | [DimensionNoPercentage](ohos-arkui-advanced-segmentbutton.md#dimensionnopercentage) | 否 | 否 | 分段按钮组件的按钮选中态的字体大小，不支持百分比设置。  值为undefined时，字体大小为$r('sys.float.ohos_id_text_size_body2')。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| fontWeight | [FontWeight](ts-appendix-enums.md#fontweight) | 否 | 否 | 分段按钮组件的按钮未选中态的字体粗细。  值为undefined时，字体粗细为FontWeight.Regular。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| selectedFontWeight | [FontWeight](ts-appendix-enums.md#fontweight) | 否 | 否 | 分段按钮组件的按钮选中态的字体粗细。  值为undefined时，字体粗细为FontWeight.Medium。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| backgroundColor | [ResourceColor](ts-types.md#resourcecolor) | 否 | 否 | 分段按钮组件的底板颜色。  值为undefined时，背板颜色为$r('sys.color.ohos_id_color_button_normal')。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| selectedBackgroundColor | [ResourceColor](ts-types.md#resourcecolor) | 否 | 否 | 分段按钮组件的按钮选中态底板颜色。  值为undefined时，type为"tab"时，底板颜色为$r('sys.color.ohos_id_color_foreground_contrary')。  type为"capsule"时，底板颜色为$r('sys.color.ohos_id_color_emphasize')。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| imageSize | [SizeOptions](ts-types.md#sizeoptions) | 否 | 否 | 分段按钮组件的图片尺寸。  值为undefined时，图片尺寸为{ width: 24, height: 24 }。  **说明：**  imageSize属性对仅图标按钮和图标+文本按钮生效，对仅文字按钮无效果。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| buttonPadding | [Padding](ts-types.md#padding) | [Dimension](ts-types.md#dimension10) | 否 | 否 | 分段按钮组件的按钮内边距。  值为undefined时，仅图标按钮和仅文字按钮内边距：{ top: 4, right: 8, bottom: 4, left: 8 }  图标+文本按钮内边距：`{ top: 6, right: 8, bottom: 6, left: 8 }  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| textPadding | [Padding](ts-types.md#padding) | [Dimension](ts-types.md#dimension10) | 否 | 否 | 分段按钮组件的文本内边距。  值为undefined时，文本内边距为0。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| localizedButtonPadding12+ | [LocalizedPadding](ts-types.md#localizedpadding12) | 否 | 是 | 分段按钮组件的按钮内边距。  默认值：  仅图标按钮和仅文字按钮默认值：{ top: LengthMetrics.vp(4), end: LengthMetrics.vp(8), bottom: LengthMetrics.vp(4), start: LengthMetrics.vp(8) }  图标+文本按钮默认值：{ top: LengthMetrics.vp(6), end: LengthMetrics.vp(8), bottom: LengthMetrics.vp(6), start: LengthMetrics.vp(8) }  值为undefined时，按默认值处理。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| localizedTextPadding12+ | [LocalizedPadding](ts-types.md#localizedpadding12) | 否 | 是 | 文本内边距。  默认值：0  值为undefined时，按默认值处理。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| direction12+ | [Direction](ts-appendix-enums.md#direction) | 否 | 是 | 分段按钮组件的布局方向。  默认值：Direction.Auto  值为undefined时，按默认值处理。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| backgroundBlurStyle | [BlurStyle](ts-universal-attributes-background.md#blurstyle9) | 否 | 否 | 分段按钮组件的背景模糊材质。  值为undefined时，背景模糊材质为BlurStyle.NONE。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| borderRadiusMode20+ | [BorderRadiusMode](ohos-arkui-advanced-segmentbutton.md#borderradiusmode20) | 否 | 是 | 边框圆角模式，用于控制圆角计算方式。  默认值：BorderRadiusMode.DEFAULT  值为undefined时，按默认值处理。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| backgroundBorderRadius20+ | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | 是 | 分段按钮整体容器的边框圆角半径。  **说明：**  此属性仅在borderRadiusMode为BorderRadiusMode.CUSTOM时生效。  对于胶囊类多选按钮(type为'capsule'且multiply为true)，此属性不生效，需要用itemBorderRadius配置圆角。  圆角大小受组件尺寸限制，最大值为组件宽或高的一半，不支持百分比设置。  默认值：$r('sys.float.segmentbutton_container_shape')  值为undefined时，按默认值处理。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| itemBorderRadius20+ | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | 是 | 分段按钮中按钮项的边框圆角半径。  **说明：**  此属性仅在borderRadiusMode为BorderRadiusMode.CUSTOM时生效。  对于胶囊类多选按钮(type为'capsule'且multiply为true)，只能控制两端的选项圆角。  圆角大小受组件尺寸限制，最大值为组件宽或高的一半，不支持百分比设置。  默认值：$r('sys.float.segmentbutton_selected_background_shape')  值为undefined时，按默认值处理。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |

### constructor

支持设备PhonePC/2in1TabletTVWearable

constructor(options: TabSegmentButtonOptions | CapsuleSegmentButtonOptions)

构造函数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [TabSegmentButtonOptions](ohos-arkui-advanced-segmentbutton.md#tabsegmentbuttonoptions) | [CapsuleSegmentButtonOptions](ohos-arkui-advanced-segmentbutton.md#capsulesegmentbuttonoptions) | 是 | 页签类或者胶囊类分段按钮信息。 |

### tab

支持设备PhonePC/2in1TabletTVWearable

static tab(options: TabSegmentButtonConstructionOptions): SegmentButtonOptions

创建SegmentButtonOptions类，用于定义页签。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [TabSegmentButtonConstructionOptions](ohos-arkui-advanced-segmentbutton.md#tabsegmentbuttonconstructionoptions) | 是 | 页签类分段按钮信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [SegmentButtonOptions](ohos-arkui-advanced-segmentbutton.md#segmentbuttonoptions) | 分段按钮选项。 |

### capsule

支持设备PhonePC/2in1TabletTVWearable

static capsule(options: CapsuleSegmentButtonConstructionOptions): SegmentButtonOptions

创建胶囊类的SegmentButtonOptions。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [CapsuleSegmentButtonConstructionOptions](ohos-arkui-advanced-segmentbutton.md#capsulesegmentbuttonconstructionoptions) | 是 | 胶囊类分段按钮信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [SegmentButtonOptions](ohos-arkui-advanced-segmentbutton.md#segmentbuttonoptions) | 分段按钮选项。 |

## DimensionNoPercentage

支持设备PhonePC/2in1TabletTVWearable

type DimensionNoPercentage = PX | VP | FP | LPX | Resource

不支持百分比类型的长度联合类型。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 类型 | 说明 |
| --- | --- |
| [PX](ts-types.md#px10) | 长度类型，用于描述以px为单位的长度。 |
| [VP](ts-types.md#vp10) | 长度类型，用于描述以vp为单位的长度。 |
| [FP](ts-types.md#fp10) | 长度类型，用于描述以fp为单位的长度。 |
| [LPX](ts-types.md#lpx10) | 长度类型，用于描述以lpx为单位的长度。 |
| [Resource](ts-types.md#resource) | 资源引用类型，用于设置组件属性的值。 |

## CommonSegmentButtonOptions

支持设备PhonePC/2in1TabletTVWearable

定义分段按钮组件的可自定义的属性。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| fontColor | [ResourceColor](ts-types.md#resourcecolor) | 否 | 是 | 按钮未选中态的文本颜色。  默认值：$r('sys.color.ohos_id_color_text_secondary')  值为undefined时，按默认值处理。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| selectedFontColor | [ResourceColor](ts-types.md#resourcecolor) | 否 | 是 | 按钮选中态的文本颜色。  默认值：  type为"tab"时，默认值为$r('sys.color.ohos_id_color_text_primary')。  type为"capsule"时，默认值为$r('sys.color.ohos_id_color_foreground_contrary')。  值为undefined时，按默认值处理。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| fontSize | [DimensionNoPercentage](ohos-arkui-advanced-segmentbutton.md#dimensionnopercentage) | 否 | 是 | 按钮未选中态的字体大小（不支持百分比设置）。  默认值：$r('sys.float.ohos_id_text_size_body2')  值为undefined时，按默认值处理。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| selectedFontSize | [DimensionNoPercentage](ohos-arkui-advanced-segmentbutton.md#dimensionnopercentage) | 否 | 是 | 按钮选中态的字体大小（不支持百分比设置）。  默认值：$r('sys.float.ohos_id_text_size_body2')  值为undefined时，按默认值处理。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| fontWeight | [FontWeight](ts-appendix-enums.md#fontweight) | 否 | 是 | 按钮未选中态的字体粗细。  默认值：FontWeight.Regular  值为undefined时，按默认值处理。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| selectedFontWeight | [FontWeight](ts-appendix-enums.md#fontweight) | 否 | 是 | 按钮选中态的字体粗细。  默认值：FontWeight.Medium  值为undefined时，按默认值处理。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| backgroundColor | [ResourceColor](ts-types.md#resourcecolor) | 否 | 是 | 底板颜色。  默认值：$r('sys.color.ohos_id_color_button_normal')  值为undefined时，按默认值处理。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| selectedBackgroundColor | [ResourceColor](ts-types.md#resourcecolor) | 否 | 是 | 按钮选中态的底板颜色。  默认值：  type为"tab"时，默认值为$r('sys.color.ohos_id_color_foreground_contrary')。  type为"capsule"时，默认值为$r('sys.color.ohos_id_color_emphasize')。  值为undefined时，按默认值处理。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| imageSize | [SizeOptions](ts-types.md#sizeoptions) | 否 | 是 | 图片尺寸。  默认值：{ width: 24, height: 24 }  值为undefined时，按默认值处理。  **说明：**  imageSize属性仅对图标按钮和图标+文本按钮生效，对纯文本按钮无效果。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| buttonPadding | [Padding](ts-types.md#padding) | [Dimension](ts-types.md#dimension10) | 否 | 是 | 按钮内边距。  默认值：  仅图标按钮和仅文字按钮默认值：{ top: 4, right: 8, bottom: 4, left: 8 }  图标+文本按钮默认值：{ top: 6, right: 8, bottom: 6, left: 8 }  值为undefined时，按默认值处理。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| textPadding | [Padding](ts-types.md#padding) | [Dimension](ts-types.md#dimension10) | 否 | 是 | 文本内边距。  默认值：0  值为undefined时，按默认值处理。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| localizedButtonPadding12+ | [LocalizedPadding](ts-types.md#localizedpadding12) | 否 | 是 | 按钮内边距。  默认值：  仅图标按钮和仅文字按钮默认值：{ top: LengthMetrics.vp(4), end: LengthMetrics.vp(8), bottom: LengthMetrics.vp(4), start: LengthMetrics.vp(8) }  图标+文本按钮默认值：{ top: LengthMetrics.vp(6), end: LengthMetrics.vp(8), bottom: LengthMetrics.vp(6), start: LengthMetrics.vp(8) }  值为undefined时，按默认值处理。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| localizedTextPadding12+ | [LocalizedPadding](ts-types.md#localizedpadding12) | 否 | 是 | 文本内边距。  默认值：0  值为undefined时，按默认值处理。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| direction12+ | [Direction](ts-appendix-enums.md#direction) | 否 | 是 | 布局方向。  默认值：Direction.Auto  值为undefined时，按默认值处理。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| backgroundBlurStyle | [BlurStyle](ts-universal-attributes-background.md#blurstyle9) | 否 | 是 | 背景模糊材质。  默认值：BlurStyle.NONE  值为undefined时，按默认值处理。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| borderRadiusMode20+ | [BorderRadiusMode](ohos-arkui-advanced-segmentbutton.md#borderradiusmode20) | 否 | 是 | 边框圆角模式，用于控制圆角计算方式。  默认值：BorderRadiusMode.DEFAULT  值为undefined时，按默认值处理。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| backgroundBorderRadius20+ | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | 是 | 分段按钮整体容器的边框圆角半径。  **说明：**  此属性仅在borderRadiusMode为BorderRadiusMode.CUSTOM时生效。  对于胶囊类多选按钮(type为'capsule'且multiply为true)，此属性不生效，需要用itemBorderRadius配置圆角。  圆角大小受组件尺寸限制，最大值为组件宽或高的一半，不支持百分比设置。  默认值：$r('sys.float.segmentbutton_container_shape')  值为undefined时，按默认值处理。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |
| itemBorderRadius20+ | [LengthMetrics](js-apis-arkui-graphics.md#lengthmetrics12) | 否 | 是 | 分段按钮中按钮项的边框圆角半径。  **说明：**  此属性仅在borderRadiusMode为BorderRadiusMode.CUSTOM时生效。  对于胶囊类多选按钮(type为'capsule'且multiply为true)，只能控制两端的选项圆角。  圆角大小受组件尺寸限制，最大值为组件宽或高的一半，不支持百分比设置。  默认值：$r('sys.float.segmentbutton_selected_background_shape')  值为undefined时，按默认值处理。  **元服务API：** 从API version 20开始，该接口支持在元服务中使用。 |

## BorderRadiusMode20+

支持设备PhonePC/2in1TabletTVWearable

边框圆角模式枚举，用于控制分段按钮的圆角计算方式。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 值 | 说明 |
| --- | --- | --- |
| DEFAULT | 0 | 默认模式，框架自动计算边框圆角。 |
| CUSTOM | 1 | 自定义模式，开发者设置边框圆角。 |

## TabSegmentButtonConstructionOptions

支持设备PhonePC/2in1TabletTVWearable

构建页签类的SegmentButtonOptions对象。

继承[CommonSegmentButtonOptions](ohos-arkui-advanced-segmentbutton.md#commonsegmentbuttonoptions)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| buttons | [ItemRestriction](ohos-arkui-advanced-segmentbutton.md#itemrestriction)<[SegmentButtonTextItem](ohos-arkui-advanced-segmentbutton.md#segmentbuttontextitem)> | 否 | 否 | 按钮信息。 |

## CapsuleSegmentButtonConstructionOptions

支持设备PhonePC/2in1TabletTVWearable

用于构建胶囊类的SegmentButtonOptions对象。

继承[CommonSegmentButtonOptions](ohos-arkui-advanced-segmentbutton.md#commonsegmentbuttonoptions)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| buttons | [SegmentButtonItemTuple](ohos-arkui-advanced-segmentbutton.md#segmentbuttonitemtuple) | 否 | 否 | 按钮信息。 |
| multiply | boolean | 否 | 是 | 是否可以多选。  默认值：false  值为undefined时，按默认值处理。  true表示可以多选，false表示不可以多选。 |

## ItemRestriction

支持设备PhonePC/2in1TabletTVWearable

type ItemRestriction<T> = [T, T, T?, T?, T?]

保存按钮信息的元组类型。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 类型 | 说明 |
| --- | --- |
| [T, T, T?, T?, T?] | 表示包含2~5个相同类型元素的元组。 |

说明

分段按钮组件仅支持2到5个按钮。

## SegmentButtonItemTuple

支持设备PhonePC/2in1TabletTVWearable

type SegmentButtonItemTuple = ItemRestriction<SegmentButtonTextItem> | ItemRestriction<SegmentButtonIconItem> | ItemRestriction<SegmentButtonIconTextItem>

用于保存按钮信息的元组的联合类型。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 类型 | 说明 |
| --- | --- |
| [ItemRestriction](ohos-arkui-advanced-segmentbutton.md#itemrestriction)<[SegmentButtonTextItem](ohos-arkui-advanced-segmentbutton.md#segmentbuttontextitem)> | 仅文本按钮信息的元组。 |
| [ItemRestriction](ohos-arkui-advanced-segmentbutton.md#itemrestriction)<[SegmentButtonIconItem](ohos-arkui-advanced-segmentbutton.md#segmentbuttoniconitem)> | 仅图标按钮信息的元组。 |
| [ItemRestriction](ohos-arkui-advanced-segmentbutton.md#itemrestriction)<[SegmentButtonIconTextItem](ohos-arkui-advanced-segmentbutton.md#segmentbuttonicontextitem)> | 图标+文本按钮信息的元组。 |

## SegmentButtonItemArray

支持设备PhonePC/2in1TabletTVWearable

type SegmentButtonItemArray = Array<SegmentButtonTextItem> | Array<SegmentButtonIconItem> | Array<SegmentButtonIconTextItem>

用于保存按钮信息的数组的联合类型。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 类型 | 说明 |
| --- | --- |
| Array<[SegmentButtonTextItem](ohos-arkui-advanced-segmentbutton.md#segmentbuttontextitem)> | 仅文本按钮信息的数组。 |
| Array<[SegmentButtonIconItem](ohos-arkui-advanced-segmentbutton.md#segmentbuttoniconitem)> | 仅图标按钮信息的数组。 |
| Array<[SegmentButtonIconTextItem](ohos-arkui-advanced-segmentbutton.md#segmentbuttonicontextitem)> | 图标+文本按钮信息的数组。 |

## SegmentButtonItemOptionsArray

支持设备PhonePC/2in1TabletTVWearable

用于保存按钮信息的数组。

**装饰器类型：** @Observed

说明

分段按钮组件支持2到5个按钮，SegmentButtonItemOptionsArray保存2到5个按钮信息。

### constructor

支持设备PhonePC/2in1TabletTVWearable

constructor(elements: SegmentButtonItemTuple)

构造函数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| elements | [SegmentButtonItemTuple](ohos-arkui-advanced-segmentbutton.md#segmentbuttonitemtuple) | 是 | 按钮信息。 |

### push

支持设备PhonePC/2in1TabletTVWearable

push(...items: SegmentButtonItemArray): number

在数组末尾添加新的元素，返回添加元素后数组的长度。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| items | [SegmentButtonItemArray](ohos-arkui-advanced-segmentbutton.md#segmentbuttonitemarray) | 否 | 被添加的按钮信息数组。  默认值：0个被添加的按钮信息数组。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 添加元素后数组的长度。 |

说明

分段按钮组件支持2到5个按钮，SegmentButtonItemOptionsArray保存2到5个按钮信息。若超过按钮数量个数的限制，此方法将无效。

### pop

支持设备PhonePC/2in1TabletTVWearable

pop(): SegmentButtonItemOptions | undefined

移除数组末尾最后一个元素，返回被移除的元素。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [SegmentButtonItemOptions](ohos-arkui-advanced-segmentbutton.md#segmentbuttonitemoptions) | undefined | 被移除的元素。 |

说明

分段按钮组件仅支持2到5个按钮，SegmentButtonItemOptionsArray只保存2到5个按钮信息，若超过按钮信息个数限制，此方法将无效。

### shift

支持设备PhonePC/2in1TabletTVWearable

shift(): SegmentButtonItemOptions | undefined

移除数组开头第一个元素，返回被移除的元素。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [SegmentButtonItemOptions](ohos-arkui-advanced-segmentbutton.md#segmentbuttonitemoptions) | undefined | 被移除的元素。 |

说明

分段按钮组件支持2到5个按钮，SegmentButtonItemOptionsArray保存2到5个按钮信息，若超过按钮信息个数限制时，此方法将无效。

### unshift

支持设备PhonePC/2in1TabletTVWearable

unshift(...items: SegmentButtonItemArray): number

在数组开头添加新的元素，返回添加元素后数组的长度。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| items | [SegmentButtonItemArray](ohos-arkui-advanced-segmentbutton.md#segmentbuttonitemarray) | 否 | 添加的按钮信息数组。  默认值：0个被添加的按钮信息数组。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 添加元素后数组的长度。 |

说明

分段按钮组件支持2到5个按钮，SegmentButtonItemOptionsArray保存2到5个按钮信息，若超过按钮信息个数限制，此方法将无效。

### splice

支持设备PhonePC/2in1TabletTVWearable

splice(start: number, deleteCount: number, ...items: SegmentButtonItemOptions[]): SegmentButtonItemOptions[]

在数组中，删除从start位置开始的deleteCount数量的元素，并插入items中的元素，返回一个包含了被删除的元素的数组。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| start | number | 是 | 删除元素的起始位置。 |
| deleteCount | number | 是 | 删除元素的数量。 |
| items | [SegmentButtonItemOptions](ohos-arkui-advanced-segmentbutton.md#segmentbuttonitemoptions)[] | 否 | 从start开始要加入到数组中的元素。  默认值：不指定任何元素，将从数组中删除元素。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [SegmentButtonItemOptions](ohos-arkui-advanced-segmentbutton.md#segmentbuttonitemoptions)[] | 返回包含了被删除的元素的数组。 |

说明

分段按钮组件支持2到5个按钮，SegmentButtonItemOptionsArray保存2到5个按钮信息，若超过按钮信息个数限制，此方法将无效。

### create

支持设备PhonePC/2in1TabletTVWearable

static create(elements: SegmentButtonItemTuple): SegmentButtonItemOptionsArray

创建一个SegmentButtonItemOptionsArray对象。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| elements | [SegmentButtonItemTuple](ohos-arkui-advanced-segmentbutton.md#segmentbuttonitemtuple) | 是 | 按钮信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [SegmentButtonItemOptionsArray](ohos-arkui-advanced-segmentbutton.md#segmentbuttonitemoptionsarray) | 返回创建的SegmentButtonItemOptionsArray对象。 |

## TabSegmentButtonOptions

支持设备PhonePC/2in1TabletTVWearable

页签类分段按钮选项。继承自[TabSegmentButtonConstructionOptions](ohos-arkui-advanced-segmentbutton.md#tabsegmentbuttonconstructionoptions)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| type | "tab" | 否 | 否 | 类型为页签类分段按钮。 |

## CapsuleSegmentButtonOptions

支持设备PhonePC/2in1TabletTVWearable

胶囊类分段按钮选项。继承自[CapsuleSegmentButtonConstructionOptions](ohos-arkui-advanced-segmentbutton.md#capsulesegmentbuttonconstructionoptions)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| type | "capsule" | 否 | 否 | 类型为胶囊类分段按钮。 |

## SegmentButtonTextItem

支持设备PhonePC/2in1TabletTVWearable

文本按钮信息。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| text | [ResourceStr](ts-types.md#resourcestr) | 否 | 否 | 按钮文本。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| accessibilityLevel13+ | string | 否 | 是 | 无障碍重要性，控制当前组件是否可被无障碍辅助服务识别。  支持的值为:  "auto"：当前组件可被无障碍辅助服务所识别。  "yes"：当前组件可被无障碍辅助服务所识别。  "no"：当前组件不可被无障碍辅助服务所识别。  "no-hide-descendants"：当前组件及其所有子组件不可被无障碍辅助服务所识别。  默认值："auto"  值为undefined时，按默认值处理。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |
| accessibilityDescription13+ | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 无障碍说明，为用户解释组件操作，设置详细解释文本，帮助用户理解操作后果。若组件有文本和无障碍说明，选中时先播报文本，再播报无障碍说明。  默认值：空字符串。  值为undefined时，按默认值处理。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |

## SegmentButtonIconItem

支持设备PhonePC/2in1TabletTVWearable

图标按钮信息。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| icon | [ResourceStr](ts-types.md#resourcestr) | 否 | 否 | 未选中态的按钮图标。  值为undefined时，不显示图标。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| iconAccessibilityText13+ | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 未选中态按钮图标的无障碍文本。  默认值：空字符串。  值为undefined时，按默认值处理。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |
| selectedIcon | [ResourceStr](ts-types.md#resourcestr) | 否 | 否 | 选中态的按钮图标。  值为undefined时，不显示图标。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| selectedIconAccessibilityText13+ | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 选中态按钮图标的无障碍文本。  默认值：空字符串。  值为undefined时，按默认值处理。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |
| accessibilityLevel13+ | string | 否 | 是 | 无障碍重要性，用于控制当前组件是否可被无障碍辅助服务所识别。  支持的值为:  "auto"：当前组件可被无障碍辅助服务所识别。  "yes"：当前组件可被无障碍辅助服务所识别。  "no"：当前组件不可被无障碍辅助服务所识别。  "no-hide-descendants"：当前组件及其所有子组件不可被无障碍辅助服务所识别。  默认值："auto"  值为undefined时，按默认值处理。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |
| accessibilityDescription13+ | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 无障碍说明，用于为用户进一步说明当前组件，开发人员可为组件的该属性设置相对较详细的解释文本，帮助用户理解将要执行的操作。如帮助用户理解将要执行的操作可能导致什么后果，尤其是当这些后果无法从组件本身属性与无障碍文本中了解到时。若组件既拥有文本属性又拥有无障碍说明属性，则组件被选中时，先播报组件的文本属性，再播报无障碍说明属性的内容。  默认值：空字符串。  值为undefined时，按默认值处理。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |

说明

未选中态的图标icon和选中态的图标selectedIcon都需设置，单独设置无效。

## SegmentButtonIconTextItem

支持设备PhonePC/2in1TabletTVWearable

图标与文本按钮信息。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| icon | [ResourceStr](ts-types.md#resourcestr) | 否 | 否 | 未选中态的按钮图标。  值为undefined时，不显示图标。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| iconAccessibilityText13+ | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 未选中态按钮图标的无障碍文本。  默认值：空字符串。  值为undefined时，按默认值处理。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |
| selectedIcon | [ResourceStr](ts-types.md#resourcestr) | 否 | 否 | 选中态的按钮图标。  值为undefined时，不显示图标。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| selectedIconAccessibilityText13+ | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 选中态按钮图标的无障碍文本。  默认值：空字符串。  值为undefined时，按默认值处理。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |
| text | [ResourceStr](ts-types.md#resourcestr) | 否 | 否 | 按钮文本。  值为undefined时，不显示文本内容。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| accessibilityLevel13+ | string | 否 | 是 | 无障碍重要性，用于控制当前组件是否可被无障碍辅助服务所识别。  支持的值为:  "auto"：当前组件可被无障碍辅助服务所识别。  "yes"：当前组件可被无障碍辅助服务所识别。  "no"：当前组件不可被无障碍辅助服务所识别。  "no-hide-descendants"：当前组件及其所有子组件不可被无障碍辅助服务所识别。  默认值："auto"  值为undefined时，按默认值处理。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |
| accessibilityDescription13+ | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 无障碍说明，用于为用户进一步说明当前组件，开发人员可为组件的该属性设置相对较详细的解释文本，帮助用户理解将要执行的操作。如帮助用户理解将要执行的操作可能导致什么后果，尤其是当这些后果无法从组件本身属性与无障碍文本中了解到时。若组件既拥有文本属性又拥有无障碍说明属性，则组件被选中时，先播报组件的文本属性，再播报无障碍说明属性的内容。  默认值：空字符串。  值为undefined时，按默认值处理。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |

说明

未选中态的图标icon和选中态的图标selectedIcon都需设置，单独设置无效。

## SegmentButtonItemOptions

支持设备PhonePC/2in1TabletTVWearable

分段按钮中的按钮选项。

**装饰器类型：** @Observed

### 属性

支持设备PhonePC/2in1TabletTVWearable

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| icon | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 未选中态的按钮图标。  默认值：不显示未选中态的按钮图标。  值为undefined时，按默认值处理。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| iconAccessibilityText13+ | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 未选中态按钮图标的无障碍文本。  默认值：空字符串。  值为undefined时，按默认值处理。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |
| selectedIcon | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 选中态的按钮图标。  默认值：不显示选中态按钮图标。  值为undefined时，按默认值处理。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| selectedIconAccessibilityText13+ | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 选中态按钮图标的无障碍文本。  默认值：空字符串。  值为undefined时，按默认值处理。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |
| text | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 按钮文本。  默认值：空字符串。  值为undefined时，按默认值处理。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| accessibilityLevel13+ | string | 否 | 是 | 无障碍重要性，用于控制当前组件是否可被无障碍辅助服务所识别。  支持的值为:  "auto"：当前组件可被无障碍辅助服务所识别。  "yes"：当前组件可被无障碍辅助服务所识别。  "no"：当前组件不可被无障碍辅助服务所识别。  "no-hide-descendants"：当前组件及其所有子组件不可被无障碍辅助服务所识别。  默认值："auto"  值为undefined时，按默认值处理。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |
| accessibilityDescription13+ | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 无障碍说明，用于为用户进一步说明当前组件，开发人员可为组件的该属性设置相对较详细的解释文本，帮助用户理解将要执行的操作。如帮助用户理解将要执行的操作可能导致什么后果，尤其是当这些后果无法从组件本身属性与无障碍文本中了解到时。若组件既拥有文本属性又拥有无障碍说明属性，则组件被选中时，先播报组件的文本属性，再播报无障碍说明属性的内容。  默认值：空字符串。  值为undefined时，按默认值处理。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |

### constructor

支持设备PhonePC/2in1TabletTVWearable

constructor(options: SegmentButtonItemOptionsConstructorOptions)

构造函数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [SegmentButtonItemOptionsConstructorOptions](ohos-arkui-advanced-segmentbutton.md#segmentbuttonitemoptionsconstructoroptions) | 是 | 单个分段按钮的配置选项，包含图标、文本、无障碍属性等配置信息。 |

## SegmentButtonItemOptionsConstructorOptions

支持设备PhonePC/2in1TabletTVWearable

构造参数用于SegmentButtonItemOptions。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| icon | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 未选中态的按钮图标。  默认值：不显示未选中态的按钮图标。  值为undefined时，按默认值处理。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| iconAccessibilityText13+ | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 未选中态按钮图标的无障碍文本。  默认值：空字符串。  值为undefined时，按默认值处理。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |
| selectedIcon | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 选中态的按钮图标。  默认值：不显示选中态的按钮图标。  值为undefined时，按默认值处理。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| selectedIconAccessibilityText13+ | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 选中态按钮图标的无障碍文本。  默认值：空字符串。  值为undefined时，按默认值处理。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |
| text | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 按钮文本。  默认值：空字符串。  值为undefined时，按默认值处理。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| accessibilityLevel13+ | string | 否 | 是 | 无障碍重要性，用于控制当前组件是否可被无障碍辅助服务所识别。  支持的值为:  "auto"：当前组件可被无障碍辅助服务所识别。  "yes"：当前组件可被无障碍辅助服务所识别。  "no"：当前组件不可被无障碍辅助服务所识别。  "no-hide-descendants"：当前组件及其所有子组件不可被无障碍辅助服务所识别。  默认值："auto"  值为undefined时，按默认值处理。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |
| accessibilityDescription13+ | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 无障碍说明，用于为用户进一步说明当前组件，开发人员可为组件的该属性设置相对较详细的解释文本，帮助用户理解将要执行的操作。如帮助用户理解将要执行的操作可能导致什么后果，尤其是当这些后果无法从组件本身属性与无障碍文本中了解到时。若组件既拥有文本属性又拥有无障碍说明属性，则组件被选中时，先播报组件的文本属性，再播报无障碍说明属性的内容。  默认值：空字符串。  值为undefined时，按默认值处理。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（设置分段按钮的类型）

通过配置SegmentButtonOptions的tab和capsule，创建两种不同类型的分段按钮。

收起

自动换行

深色代码主题

复制

```typescript
1. import {
2. ItemRestriction,
3. SegmentButton,
4. SegmentButtonItemTuple,
5. SegmentButtonOptions,
6. SegmentButtonTextItem
7. } from '@kit.ArkUI';

9. @Entry
10. @Component
11. struct Index {
12. @State tabOptions: SegmentButtonOptions = SegmentButtonOptions.tab({
13. buttons: [{ text: '页签按钮1' }, { text: '页签按钮2' }, {
14. text: '页签按钮3'
15. }] as ItemRestriction<SegmentButtonTextItem>,
16. backgroundBlurStyle: BlurStyle.BACKGROUND_THICK
17. });
18. @State singleSelectCapsuleOptions: SegmentButtonOptions = SegmentButtonOptions.capsule({
19. buttons: [{ text: '单选按钮1' }, { text: '单选按钮2' }, { text: '单选按钮3' }] as SegmentButtonItemTuple,
20. multiply: false,
21. backgroundBlurStyle: BlurStyle.BACKGROUND_THICK
22. });
23. @State multiplySelectCapsuleOptions: SegmentButtonOptions = SegmentButtonOptions.capsule({
24. buttons: [{ text: '多选按钮1' }, { text: '多选按钮2' }, { text: '多选按钮3' }] as SegmentButtonItemTuple,
25. multiply: true
26. });
27. @State iconCapsuleOptions: SegmentButtonOptions = SegmentButtonOptions.capsule({
28. buttons: [
29. { icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') },
30. { icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') },
31. { icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') },
32. { icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') }
33. ] as SegmentButtonItemTuple,
34. multiply: false,
35. backgroundBlurStyle: BlurStyle.BACKGROUND_THICK
36. });
37. @State iconTextCapsuleOptions: SegmentButtonOptions = SegmentButtonOptions.capsule({
38. buttons: [
39. { text: '图标1', icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') },
40. { text: '图标2', icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') },
41. { text: '图标3', icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') },
42. { text: '图标4', icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') },
43. { text: '图标5', icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') }
44. ] as SegmentButtonItemTuple,
45. multiply: true
46. });
47. @State tabSelectedIndexes: number[] = [1];
48. @State singleSelectCapsuleSelectedIndexes: number[] = [0];
49. @State multiplySelectCapsuleSelectedIndexes: number[] = [0, 1];
50. @State singleSelectIconCapsuleSelectedIndexes: number[] = [3];
51. @State multiplySelectIconTextCapsuleSelectedIndexes: number[] = [1, 2];

53. build() {
54. Row() {
55. Column() {
56. Column({ space: 25 }) {
57. SegmentButton({
58. options: this.tabOptions,
59. selectedIndexes: $tabSelectedIndexes
60. })
61. SegmentButton({
62. options: this.singleSelectCapsuleOptions,
63. selectedIndexes: $singleSelectCapsuleSelectedIndexes
64. })
65. SegmentButton({
66. options: this.multiplySelectCapsuleOptions,
67. selectedIndexes: $multiplySelectCapsuleSelectedIndexes
68. })
69. SegmentButton({
70. options: this.iconCapsuleOptions,
71. selectedIndexes: $singleSelectIconCapsuleSelectedIndexes
72. })
73. SegmentButton({
74. options: this.iconTextCapsuleOptions,
75. selectedIndexes: $multiplySelectIconTextCapsuleSelectedIndexes
76. })
77. }.width('90%')
78. }.width('100%')
79. }.height('100%')
80. }
81. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163733.52173832664388687661906687485671:50001231000000:2800:70CC14C377C96BF368614ECA3FA4709DB15B2198D67174D6E7ED2FD6C74FDE37.png)

### 示例2（设置分段按钮样式）

通过配置CommonSegmentButtonOptions，实现自定义分段按钮的文本以及背板样式。

收起

自动换行

深色代码主题

复制

```typescript
1. import {
2. ItemRestriction,
3. SegmentButton,
4. SegmentButtonItemTuple,
5. SegmentButtonOptions,
6. SegmentButtonTextItem
7. } from '@kit.ArkUI';

9. @Entry
10. @Component
11. struct Index {
12. @State tabOptions: SegmentButtonOptions = SegmentButtonOptions.tab({
13. buttons: [{ text: '页签按钮1' }, { text: '页签按钮2' }, {
14. text: '页签按钮3'
15. }] as ItemRestriction<SegmentButtonTextItem>,
16. backgroundColor: 'rgb(213,213,213)',
17. selectedBackgroundColor: 'rgb(112,112,112)',
18. textPadding: {
19. top: 10,
20. right: 10,
21. bottom: 10,
22. left: 10
23. },
24. });
25. @State singleSelectCapsuleOptions: SegmentButtonOptions = SegmentButtonOptions.capsule({
26. buttons: [{ text: '单选按钮1' }, { text: '单选按钮2' }, { text: '单选按钮3' }] as SegmentButtonItemTuple,
27. multiply: false,
28. fontColor: 'rgb(0,74,175)',
29. selectedFontColor: 'rgb(247,247,247)',
30. backgroundBlurStyle: BlurStyle.BACKGROUND_THICK
31. });
32. @State multiplySelectCapsuleOptions: SegmentButtonOptions = SegmentButtonOptions.capsule({
33. buttons: [{ text: '多选按钮1' }, { text: '多选按钮2' }, { text: '多选按钮3' }] as SegmentButtonItemTuple,
34. multiply: true,
35. fontSize: 18,
36. selectedFontSize: 18,
37. fontWeight: FontWeight.Bolder,
38. selectedFontWeight: FontWeight.Lighter,
39. });
40. @State iconCapsuleOptions: SegmentButtonOptions = SegmentButtonOptions.capsule({
41. buttons: [
42. { icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') },
43. { icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') },
44. { icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') },
45. { icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') }
46. ] as SegmentButtonItemTuple,
47. multiply: false,
48. imageSize: { width: 40, height: 40 },
49. buttonPadding: {
50. top: 6,
51. right: 10,
52. bottom: 6,
53. left: 10
54. },
55. backgroundBlurStyle: BlurStyle.BACKGROUND_THICK
56. });
57. @State iconTextCapsuleOptions: SegmentButtonOptions = SegmentButtonOptions.capsule({
58. buttons: [
59. { text: '图标1', icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') },
60. { text: '图标2', icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') },
61. { text: '图标3', icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') },
62. { text: '图标4', icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') },
63. { text: '图标5', icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') }
64. ] as SegmentButtonItemTuple,
65. multiply: true,
66. imageSize: { width: 10, height: 10 },
67. });
68. @State tabSelectedIndexes: number[] = [0];
69. @State singleSelectCapsuleSelectedIndexes: number[] = [0];
70. @State multiplySelectCapsuleSelectedIndexes: number[] = [0, 1];
71. @State singleSelectIconCapsuleSelectedIndexes: number[] = [3];
72. @State multiplySelectIconTextCapsuleSelectedIndexes: number[] = [1, 2];

74. build() {
75. Row() {
76. Column() {
77. Column({ space: 20 }) {
78. SegmentButton({ options: this.tabOptions, selectedIndexes: $tabSelectedIndexes })
79. SegmentButton({
80. options: this.singleSelectCapsuleOptions,
81. selectedIndexes: $singleSelectCapsuleSelectedIndexes
82. })
83. SegmentButton({
84. options: this.multiplySelectCapsuleOptions,
85. selectedIndexes: $multiplySelectCapsuleSelectedIndexes
86. })
87. SegmentButton({
88. options: this.iconCapsuleOptions,
89. selectedIndexes: $singleSelectIconCapsuleSelectedIndexes
90. })
91. SegmentButton({
92. options: this.iconTextCapsuleOptions,
93. selectedIndexes: $multiplySelectIconTextCapsuleSelectedIndexes
94. })
95. }.width('90%')
96. }.width('100%')
97. }.height('100%')
98. }
99. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163733.41304464881302006237716584987442:50001231000000:2800:FC7A907BE9803A1EDA8A0EF879FEA4367282444027842911AA1EB43F4E364AE3.png)

### 示例3（分段按钮数组处理）

该示例通过pop、shift、unshift等函数实现分段按钮数组的添加、移除等操作。

收起

自动换行

深色代码主题

复制

```typescript
1. import {
2. SegmentButton,
3. SegmentButtonOptions,
4. SegmentButtonItemOptionsArray,
5. SegmentButtonItemTuple,
6. SegmentButtonItemOptions
7. } from '@kit.ArkUI';

9. @Entry
10. @Component
11. struct Index {
12. @State singleSelectCapsuleOptions: SegmentButtonOptions = SegmentButtonOptions.capsule({
13. buttons: [{ text: '1' }, { text: '2' }, { text: '3' },
14. { text: '4' }, { text: '5' }] as SegmentButtonItemTuple,
15. multiply: false,
16. backgroundBlurStyle: BlurStyle.BACKGROUND_THICK
17. });
18. @State capsuleSelectedIndexes: number[] = [0];

20. build() {
21. Row() {
22. Column() {
23. Column({ space: 10 }) {
24. SegmentButton({
25. options: this.singleSelectCapsuleOptions,
26. selectedIndexes: $capsuleSelectedIndexes
27. })
28. Button('删除第一个按钮')
29. .onClick(() => {
30. this.singleSelectCapsuleOptions.buttons.shift()
31. })
32. Button('删除最后一个按钮')
33. .onClick(() => {
34. this.singleSelectCapsuleOptions.buttons.pop()
35. })
36. Button('末尾增加一个按钮push')
37. .onClick(() => {
38. this.singleSelectCapsuleOptions.buttons.push({ text: 'push' })
39. })
40. Button('开头增加一个按钮unshift')
41. .onClick(() => {
42. this.singleSelectCapsuleOptions.buttons.unshift(({ text: 'unshift' }))
43. })
44. Button('将按钮2、3替换为splice1、splice2')
45. .onClick(() => {
46. this.singleSelectCapsuleOptions.buttons.splice(1, 2, new SegmentButtonItemOptions({
47. text: 'splice1'
48. }), new SegmentButtonItemOptions({ text: 'splice2' }))
49. })
50. Button('更改所有按钮文字')
51. .onClick(() => {
52. this.singleSelectCapsuleOptions.buttons =
53. SegmentButtonItemOptionsArray.create([{ text: 'a' }, { text: 'b' },
54. { text: 'c' }, { text: 'd' }, { text: 'e' }])
55. })
56. }.width('90%')
57. }.width('100%')
58. }.height('100%')
59. }
60. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163733.31496915437321653895354397714599:50001231000000:2800:9A65E19139864C8CE320D8B4E6E2B182EB70066F16E8A43E77F7F08A99536F16.gif)

### 示例4（设置镜像效果）

该示例通过配置direction属性设置分段按钮的布局方向，实现镜像效果。

收起

自动换行

深色代码主题

复制

```typescript
1. import { LengthMetrics, SegmentButton, SegmentButtonOptions } from '@kit.ArkUI';

3. @Entry
4. @Component
5. struct Index {
6. @State tabOptions: SegmentButtonOptions = SegmentButtonOptions.tab({
7. buttons: [{ text: '页签按钮1' }, { text: '页签按钮2' }, {
8. text: '页签按钮3'
9. }],
10. direction: Direction.Rtl,
11. backgroundColor: Color.Green,
12. selectedBackgroundColor: Color.Orange,
13. localizedTextPadding: {
14. end: LengthMetrics.vp(10),
15. start: LengthMetrics.vp(10)
16. },
17. });
18. @State singleSelectCapsuleOptions: SegmentButtonOptions = SegmentButtonOptions.capsule({
19. buttons: [{ text: '单选按钮1' }, { text: '单选按钮2' }, { text: '单选按钮3' }],
20. multiply: false,
21. direction: Direction.Rtl,
22. fontColor: Color.Black,
23. selectedFontColor: Color.Yellow,
24. backgroundBlurStyle: BlurStyle.BACKGROUND_THICK
25. });
26. @State multiplySelectCapsuleOptions: SegmentButtonOptions = SegmentButtonOptions.capsule({
27. buttons: [{ text: '多选按钮1' }, { text: '多选按钮2' }, { text: '多选按钮3' }],
28. multiply: true,
29. direction: Direction.Rtl,
30. fontSize: 18,
31. selectedFontSize: 18,
32. fontWeight: FontWeight.Bolder,
33. selectedFontWeight: FontWeight.Lighter,
34. });
35. @State iconCapsuleOptions: SegmentButtonOptions = SegmentButtonOptions.capsule({
36. buttons: [
37. { icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') },
38. { icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') },
39. { icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') },
40. { icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') },
41. { icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') }
42. ],
43. multiply: false,
44. direction: Direction.Rtl,
45. imageSize: { width: 40, height: 40 },
46. localizedButtonPadding: {
47. end: LengthMetrics.vp(10),
48. start: LengthMetrics.vp(10)
49. },
50. backgroundBlurStyle: BlurStyle.BACKGROUND_THICK
51. });
52. @State iconTextCapsuleOptions: SegmentButtonOptions = SegmentButtonOptions.capsule({
53. buttons: [
54. { text: '图标1', icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') },
55. { text: '图标2', icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') },
56. { text: '图标3', icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') },
57. { text: '图标4', icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') },
58. { text: '图标5', icon: $r('sys.media.ohos_ic_public_email'), selectedIcon: $r('sys.media.ohos_ic_public_clock') }
59. ],
60. multiply: true,
61. direction: Direction.Rtl,
62. imageSize: { width: 10, height: 10 },
63. });
64. @State tabSelectedIndexes: number[] = [0];
65. @State singleSelectCapsuleSelectedIndexes: number[] = [0];
66. @State multiplySelectCapsuleSelectedIndexes: number[] = [0, 1];
67. @State singleSelectIconCapsuleSelectedIndexes: number[] = [3];
68. @State multiplySelectIconTextCapsuleSelectedIndexes: number[] = [1, 2];

70. build() {
71. Row() {
72. Column() {
73. Column({ space: 20 }) {
74. SegmentButton({ options: this.tabOptions, selectedIndexes: $tabSelectedIndexes })
75. SegmentButton({
76. options: this.singleSelectCapsuleOptions,
77. selectedIndexes: $singleSelectCapsuleSelectedIndexes
78. })
79. SegmentButton({
80. options: this.multiplySelectCapsuleOptions,
81. selectedIndexes: $multiplySelectCapsuleSelectedIndexes
82. })
83. SegmentButton({
84. options: this.iconCapsuleOptions,
85. selectedIndexes: $singleSelectIconCapsuleSelectedIndexes
86. })
87. SegmentButton({
88. options: this.iconTextCapsuleOptions,
89. selectedIndexes: $multiplySelectIconTextCapsuleSelectedIndexes
90. })
91. }.width('90%')
92. }.width('100%')
93. }.height('100%')
94. }
95. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163733.72153345435799771696641945161507:50001231000000:2800:DE0BF8968CF4074335445B88C1BA3217F63BFAF1FD1DB8F3FF578C7F8227748F.png)

### 示例5（设置无障碍朗读）

通过配置accessibilityLevel和selectedIconAccessibilityText等属性，实现了分段按钮的无障碍朗读功能。

收起

自动换行

深色代码主题

复制

```typescript
1. import {
2. ItemRestriction,
3. SegmentButton,
4. SegmentButtonItemTuple,
5. SegmentButtonOptions,
6. SegmentButtonTextItem,
7. SegmentButtonItemOptions
8. } from '@kit.ArkUI';

10. @Entry
11. @Component
12. struct Index {
13. @State tabOptions: SegmentButtonOptions = SegmentButtonOptions.tab({
14. buttons: [{ text: '页签按钮1', accessibilityLevel: 'yes', accessibilityDescription: '页签按钮1 新手提醒' },
15. { text: '页签按钮2', accessibilityLevel: 'yes', accessibilityDescription: '页签按钮2 新手提醒' },
16. {
17. text: '页签按钮3', accessibilityLevel: 'yes', accessibilityDescription: '页签按钮3 新手提醒'
18. }] as ItemRestriction<SegmentButtonTextItem>,
19. backgroundBlurStyle: BlurStyle.BACKGROUND_THICK
20. });
21. @State iconCapsuleOptions: SegmentButtonOptions = SegmentButtonOptions.capsule({
22. buttons: [
23. {
24. icon: $r('sys.media.ohos_ic_public_email'),
25. iconAccessibilityText: '未选中图标无障碍文本',
26. selectedIcon: $r('sys.media.ohos_ic_public_clock'),
27. selectedIconAccessibilityText: '选中图标无障碍文本',
28. accessibilityLevel: 'yes',
29. accessibilityDescription: 'SegmentButtonIconItem 新手提醒'
30. },
31. {
32. icon: $r('sys.media.ohos_ic_public_email'),
33. iconAccessibilityText: '未选中图标无障碍文本',
34. selectedIcon: $r('sys.media.ohos_ic_public_clock'),
35. selectedIconAccessibilityText: '选中图标无障碍文本',
36. accessibilityLevel: 'yes',
37. accessibilityDescription: 'SegmentButtonIconItem 新手提醒'
38. },
39. {
40. icon: $r('sys.media.ohos_ic_public_email'),
41. iconAccessibilityText: '未选中图标无障碍文本',
42. selectedIcon: $r('sys.media.ohos_ic_public_clock'),
43. selectedIconAccessibilityText: '选中图标无障碍文本',
44. accessibilityLevel: 'yes',
45. accessibilityDescription: 'SegmentButtonIconItem 新手提醒'
46. },
47. {
48. icon: $r('sys.media.ohos_ic_public_email'),
49. iconAccessibilityText: '未选中图标无障碍文本',
50. selectedIcon: $r('sys.media.ohos_ic_public_clock'),
51. selectedIconAccessibilityText: '选中图标无障碍文本',
52. accessibilityLevel: 'yes',
53. accessibilityDescription: 'SegmentButtonIconItem 新手提醒'
54. }
55. ] as SegmentButtonItemTuple,
56. multiply: false,
57. backgroundBlurStyle: BlurStyle.BACKGROUND_THICK
58. });
59. @State iconTextCapsuleOptions: SegmentButtonOptions = SegmentButtonOptions.capsule({
60. buttons: [
61. {
62. text: '图标1',
63. icon: $r('sys.media.ohos_ic_public_email'),
64. iconAccessibilityText: '未选中图标无障碍文本',
65. selectedIcon: $r('sys.media.ohos_ic_public_clock'),
66. selectedIconAccessibilityText: '选中图标无障碍文本',
67. accessibilityLevel: 'yes',
68. accessibilityDescription: 'SegmentButtonIconTextItem 新手提醒'
69. },
70. {
71. text: '图标1',
72. icon: $r('sys.media.ohos_ic_public_email'),
73. iconAccessibilityText: '未选中图标无障碍文本',
74. selectedIcon: $r('sys.media.ohos_ic_public_clock'),
75. selectedIconAccessibilityText: '选中图标无障碍文本',
76. accessibilityLevel: 'yes',
77. accessibilityDescription: 'SegmentButtonIconTextItem 新手提醒'
78. },
79. {
80. text: '图标1',
81. icon: $r('sys.media.ohos_ic_public_email'),
82. iconAccessibilityText: '未选中图标无障碍文本',
83. selectedIcon: $r('sys.media.ohos_ic_public_clock'),
84. selectedIconAccessibilityText: '选中图标无障碍文本',
85. accessibilityLevel: 'yes',
86. accessibilityDescription: 'SegmentButtonIconTextItem 新手提醒'
87. },
88. {
89. text: '图标1',
90. icon: $r('sys.media.ohos_ic_public_email'),
91. iconAccessibilityText: '未选中图标无障碍文本',
92. selectedIcon: $r('sys.media.ohos_ic_public_clock'),
93. selectedIconAccessibilityText: '选中图标无障碍文本',
94. accessibilityLevel: 'yes',
95. accessibilityDescription: 'SegmentButtonIconTextItem 新手提醒'
96. }
97. ] as SegmentButtonItemTuple,
98. multiply: true
99. });
100. @State tabSelectedIndexes: number[] = [1];
101. @State singleSelectIconCapsuleSelectedIndexes: number[] = [3];
102. @State multiplySelectIconTextCapsuleSelectedIndexes: number[] = [1, 2];

104. build() {
105. Row() {
106. Column() {
107. Column({ space: 25 }) {
108. SegmentButton({
109. options: this.tabOptions,
110. selectedIndexes: $tabSelectedIndexes
111. })
112. SegmentButton({
113. options: this.iconCapsuleOptions,
114. selectedIndexes: $singleSelectIconCapsuleSelectedIndexes
115. })
116. SegmentButton({
117. options: this.iconTextCapsuleOptions,
118. selectedIndexes: $multiplySelectIconTextCapsuleSelectedIndexes
119. })
120. Button('将按钮2、3替换为splice1、splice2')
121. .onClick(() => {
122. this.iconTextCapsuleOptions.buttons.splice(1, 2, new SegmentButtonItemOptions({
123. text: 'splice1', accessibilityLevel: 'yes', accessibilityDescription: 'SegmentButtonItemOptions 新手提醒'
124. }), new SegmentButtonItemOptions({
125. text: 'splice2',
126. icon: $r('sys.media.ohos_ic_public_email'),
127. iconAccessibilityText: '未选中图标无障碍文本',
128. selectedIcon: $r('sys.media.ohos_ic_public_clock'),
129. selectedIconAccessibilityText: '选中图标无障碍文本',
130. accessibilityLevel: 'yes',
131. accessibilityDescription: 'SegmentButtonIconTextItem 新手提醒'
132. }))
133. })
134. }.width('90%')
135. }.width('100%')
136. }.height('100%')
137. }
138. }
```

### 示例6（设置自定义圆角）

该示例演示了如何为分段按钮组件设置自定义的边框圆角半径。

收起

自动换行

深色代码主题

复制

```typescript
1. import {
2. BorderRadiusMode,
3. ItemRestriction,
4. LengthMetrics,
5. SegmentButton,
6. SegmentButtonOptions,
7. SegmentButtonTextItem
8. } from '@kit.ArkUI';

10. @Entry
11. @Component
12. struct Index {
13. @State tabOptions: SegmentButtonOptions = SegmentButtonOptions.tab({
14. buttons: [{ text: '页签按钮1' }, { text: '页签按钮2' }, {
15. text: '页签按钮3'
16. }] as ItemRestriction<SegmentButtonTextItem>,
17. backgroundBlurStyle: BlurStyle.BACKGROUND_THICK,
18. borderRadiusMode: BorderRadiusMode.CUSTOM,
19. backgroundBorderRadius: LengthMetrics.vp(8),
20. itemBorderRadius: LengthMetrics.vp(6)
21. });
22. @State tabSelectedIndexes: number[] = [1];

24. build() {
25. Row() {
26. Column() {
27. Column({ space: 25 }) {
28. SegmentButton({
29. options: this.tabOptions,
30. selectedIndexes: $tabSelectedIndexes,
31. })
32. }.width('90%')
33. }.width('100%')
34. }.height('100%')
35. }
36. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163733.53657726603056433466159247490887:50001231000000:2800:C4709208C28EBF4D2BFA0C2E4CE572609B682ACDE9AF30513C4747C8CA2F8A15.png)
