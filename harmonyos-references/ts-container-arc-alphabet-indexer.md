---
title: ArcAlphabetIndexer-信息展示-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-arc-alphabet-indexer
generated: '2025-10-18 06:02:14'
---

弧形索引条是一种弧形的、可按字母顺序排序进行快速定位的组件，可以与容器组件联动，按逻辑结构快速定位至容器显示区域。

说明

该组件从API version 18开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## 导入模块

支持设备Wearable

收起

自动换行

深色代码主题

复制

```javascript
1. import { ArcAlphabetIndexer, ArcAlphabetIndexerAttribute }
from '@kit.ArkUI';
```

## 子组件

支持设备Wearable

无

## 接口

支持设备Wearable

ArcAlphabetIndexer(info: ArcAlphabetIndexerInitInfo)

创建弧形索引条实例，传入弧形索引条配置项参数。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：** 参数内容为设置弧形索引条索引项字符串数组、初始选中项索引位置。

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| info | [ArcAlphabetIndexerInitInfo](ts-container-arc-alphabet-indexer.md#arcalphabetindexerinitinfo对象说明) | 是 | 定义弧形字母索引条的初始化参数。 |

## 属性

支持设备Wearable

除支持[通用属性](ts-component-general-attributes.md)外，还支持以下属性：

### color

支持设备Wearable

color(color: Optional<ColorMetrics>)

设置普通状态下索引项文字颜色。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| color | [Optional<ColorMetrics>](js-apis-arkui-graphics.md#colormetrics12) | 是 | 文字颜色。  默认值：0xFFFFFF |

### selectedColor

支持设备Wearable

selectedColor(color: Optional<ColorMetrics>)

设置选中项文字颜色。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| color | [Optional<ColorMetrics>](js-apis-arkui-graphics.md#colormetrics12) | 是 | 选中项文字颜色。  默认值：0xFFFFFF |

### popupColor

支持设备Wearable

popupColor(color: Optional<ColorMetrics>)

设置提示弹窗文字颜色。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| color | [Optional<ColorMetrics>](js-apis-arkui-graphics.md#colormetrics12) | 是 | 提示弹窗文字颜色。  默认值：0xFFFFFF |

### selectedBackgroundColor

支持设备Wearable

selectedBackgroundColor(color: Optional<ColorMetrics>)

设置选中项背景颜色。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| color | [Optional<ColorMetrics>](js-apis-arkui-graphics.md#colormetrics12) | 是 | 选中项背景颜色。  默认值：0x1F71FF |

### popupBackground

支持设备Wearable

popupBackground(color: Optional<ColorMetrics>)

设置提示弹窗背景色。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| color | [Optional<ColorMetrics>](js-apis-arkui-graphics.md#colormetrics12) | 是 | 提示弹窗背景色。  默认值：0xD8404040 |

说明

当通过popupBackground设置弹窗气泡的背景颜色后，不建议再通过[popupBackgroundBlurStyle](ts-container-arc-alphabet-indexer.md#popupbackgroundblurstyle)设置背景模糊效果。

### usePopup

支持设备Wearable

usePopup(enabled: Optional<boolean>)

设置是否使用提示弹窗。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enabled | Optional<boolean> | 是 | 是否使用提示弹窗，true表示使用提示弹窗，false表示不使用提示弹窗。  默认值：false，不使用提示弹窗。 |

### selectedFont

支持设备Wearable

selectedFont(font: Optional<Font>)

设置选中项文字尺寸、粗细、字体族、倾斜等样式。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| font | [Optional<Font>](ts-types.md#font) | 是 | 选中项文字样式。  默认值：{  size:'13.0fp',  style:FontStyle.Normal,  weight:500,  family:'HarmonyOS Sans'  } |

### popupFont

支持设备Wearable

popupFont(font: Optional<Font>)

设置提示弹窗字体样式。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| font | [Optional<Font>](ts-types.md#font) | 是 | 提示弹窗字体样式。  默认值：  {  size:'19.0fp',  style:FontStyle.Normal,  weight:500,  family:'HarmonyOS Sans'  } |

### font

支持设备Wearable

font(font: Optional<Font>)

设置字母索引条默认字体样式。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| font | [Optional<Font>](ts-types.md#font) | 是 | 字母索引条默认字体样式。  默认值：  {  size:'13.0fp',  style:FontStyle.Normal,  weight:500,  family:'HarmonyOS Sans'  } |

### itemSize

支持设备Wearable

itemSize(size: Optional<LengthMetrics>)

设置字母索引条字母区域大小。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| size | [Optional<LengthMetrics>](js-apis-arkui-graphics.md#lengthmetrics12) | 是 | 字母索引条字母区域大小，字母区域为圆形，即圆形直径。不支持设置为百分比。  默认值：24.0  单位：vp |

### selected

支持设备Wearable

selected(index: Optional<number>)

设置选中项索引值。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | Optional<number> | 是 | 选中项索引值  默认值：0  该参数支持[!!](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-binding)双向绑定变量。 |

### autoCollapse

支持设备Wearable

autoCollapse(enable: Optional<boolean>)

设置是否使用自适应折叠模式。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enable | Optional<boolean> | 是 | 是否使用自适应折叠模式。  默认值：true  true：使用自适应折叠模式。  false：不使用自适应折叠模式。 |

### popupBackgroundBlurStyle

支持设备Wearable

popupBackgroundBlurStyle(style: Optional<BlurStyle>)

设置提示弹窗的背景模糊材质。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| style | [Optional<BlurStyle>](ts-universal-attributes-background.md#blurstyle9) | 是 | 设置提示弹窗的背景模糊材质。  默认值：NONE。 |

说明

当通过popupBackgroundBlurStyle设置弹窗气泡的背景模糊材质时，不建议再通过[popupBackground](ts-container-arc-alphabet-indexer.md#popupbackground)设置背景色。

## 事件

支持设备Wearable

除支持[通用事件](ts-component-general-events.md)外，还支持以下事件：

### onSelect

支持设备Wearable

onSelect(handler: Optional<OnSelectCallback>)

索引条选中回调，返回值为当前选中索引。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| handler | Optional<[OnSelectCallback](ts-container-arc-alphabet-indexer.md#onselectcallback)> | 是 | 回调函数类型。 |

## ArcAlphabetIndexerInitInfo对象说明

支持设备Wearable

定义弧形字母索引条的初始化参数。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| arrayValue | string[] | 否 | 否 | 字母索引字符串数组，不可设置为空。 |
| selected | number | 否 | 否 | 初始选中项索引值，若超出索引值范围，则取默认值0。  该参数支持[!!](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-binding)双向绑定变量。 |

## OnSelectCallback

支持设备Wearable

type OnSelectCallback = (index: number) => void

定义[onSelect](ts-container-arc-alphabet-indexer.md#onselect)中使用的回调类型。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | number | 是 | 选中项序号。 |

## 示例

支持设备Wearable

该示例实现了弧形索引条和弧形列表联动控制和定位。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import {
3. LengthMetrics,
4. ColorMetrics,
5. ArcList,
6. ArcListItem,
7. ArcListAttribute,
8. ArcListItemAttribute,
9. ArcAlphabetIndexer,
10. ArcAlphabetIndexerAttribute
11. } from '@kit.ArkUI';

13. @Builder
14. function buildText() {
15. Stack() {
16. Text("head")
17. .fontSize(30)
18. .padding(10)
19. .backgroundColor(0xF9CF93)
20. .border({ width: '1px', color: Color.Black })

22. Divider().width('100%').height('1px')
23. }
24. .alignContent(Alignment.Bottom)
25. }

27. @Entry
28. @Component
29. struct ArcListAndIndexer {
30. private fullValue: string[] = [
31. '#', 'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N',
32. 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z'
33. ];
34. private arrName : string[] = [
35. '1','2','3','4','5','6','7','8','9','10','11','12','13','14','15','16','17','18','19','20',
36. '21','22','23','24','25','26','27','28','29','30','31','32','33','34','35','36','37','38',
37. '39','40', '41','42',
38. ];

40. private scrollerForList: Scroller = new Scroller();
41. @State indexerIndex: number = 0;

43. private watchSize: string = '466px'; // 手表默认宽高：233*233
44. private itemSize: number = 24;  // 索引项默认大小：24

46. build() {
47. Column() {
48. Row() {
49. Stack() {
50. ArcList({ scroller : this.scrollerForList, initialIndex: 0 }) {
51. ForEach(this.arrName, (itemName: string, index: number) => {
52. ArcListItem() {
53. Text(itemName)
54. .width('90%')
55. .height('92px')
56. .fontSize(16)
57. .textAlign(TextAlign.Center)
58. .backgroundColor(index % 2 == 0 ? 0xAFEEEE : 0x00FFFF)
59. .borderRadius(23)
60. }
61. })
62. }
63. .scrollBar(BarState.Off)
64. .onScrollIndex((firstIndex: number, lastIndex: number, centerIndex: number) => {
65. this.indexerIndex = centerIndex;
66. })
67. .borderWidth(1)
68. .width(this.watchSize)
69. .height(this.watchSize)
70. .borderRadius(this.watchSize)
71. .space(LengthMetrics.px(4))

73. ArcAlphabetIndexer({ arrayValue: this.fullValue, selected: 0 })
74. .autoCollapse(true)
75. .width(this.watchSize)
76. .height(this.watchSize)
77. .usePopup(false)
78. .selected(this.indexerIndex)
79. .onSelect((index: number) => {
80. this.indexerIndex = index;
81. this.scrollerForList.scrollToIndex(this.indexerIndex);
82. })
83. .borderWidth(1)
84. .hitTestBehavior(HitTestMode.Transparent)
85. .selectedColor(ColorMetrics.resourceColor(0xFFFFFF))
86. .selectedBackgroundColor(ColorMetrics.resourceColor(0x1F71FF))
87. .color(ColorMetrics.resourceColor(0xFFFFFF))
88. .popupColor(ColorMetrics.resourceColor(0xFFFFFF))
89. .popupBackground(ColorMetrics.resourceColor(0xD8404040))
90. .itemSize(LengthMetrics.px(this.itemSize))
91. .selectedFont({
92. size:'11.0fp',
93. style:FontStyle.Normal,
94. weight:500,
95. family:'HarmonyOS Sans'
96. })
97. .font({
98. size:'11.0fp',
99. style:FontStyle.Normal,
100. weight:500,
101. family:'HarmonyOS Sans'
102. })

104. }.width('100%').height('100%')
105. }.width('100%').height('100%')
106. }
107. }
108. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163456.11510985340983097545512516871303:50001231000000:2800:C572C1C8AE94ECD41F6413D0DCE4233944BAE83B726D7F02C80A7410D859E927.gif)
