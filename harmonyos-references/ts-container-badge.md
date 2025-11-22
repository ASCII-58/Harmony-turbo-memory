---
title: Badge-信息展示-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-badge
generated: '2025-10-18 06:02:47'
---

信息标记组件，可以附加在单个组件上用于信息提醒的容器组件。

说明

该组件从API Version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## 子组件

支持设备PhonePC/2in1TabletTVWearable

支持单个子组件。

说明

子组件类型：系统组件和自定义组件，支持渲染控制类型（[if/else](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-ifelse)、[ForEach](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-foreach)和[LazyForEach](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-lazyforeach)）。

自定义组件宽高默认为0，需要给其设置宽高，否则标记组件将不显示。

## 接口

支持设备PhonePC/2in1TabletTVWearable

### Badge

支持设备PhonePC/2in1TabletTVWearable

Badge(value: BadgeParamWithNumber)

根据数字创建标记组件。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [BadgeParamWithNumber](ts-container-badge.md#badgeparamwithnumber对象说明) | 是 | 数字标记组件参数。 |

### Badge

支持设备PhonePC/2in1TabletTVWearable

Badge(value: BadgeParamWithString)

根据字符串创建标记组件。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

从API version 12开始，该组件显隐时支持scale动效。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [BadgeParamWithString](ts-container-badge.md#badgeparamwithstring对象说明) | 是 | 字符串标记组件参数。 |

## BadgeParam对象说明

支持设备PhonePC/2in1TabletTVWearable

包含用于创建Badge组件的基础参数。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| position | [BadgePosition](ts-container-badge.md#badgeposition枚举说明)|[Position10+](ts-types.md#position) | 否 | 是 | 设置提示点显示位置。  默认值：BadgePosition.RightTop  **说明：**  Position作为入参，不支持设置百分比；设置为非法值时，默认(0,0)处理。(0,0)为组件左上角位置。  BadgePosition作为入参时，会跟随[Direction](ts-appendix-enums.md#direction)属性控制镜像显示。 |
| style | [BadgeStyle](ts-container-badge.md#badgestyle对象说明) | 否 | 否 | Badge组件可设置样式，支持设置文本颜色、尺寸、圆点颜色和尺寸。 |

## BadgeParamWithNumber对象说明

支持设备PhonePC/2in1TabletTVWearable

BadgeParamWithNumber继承自[BadgeParam](ts-container-badge.md#badgeparam对象说明)，具有BadgeParam的全部属性。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| count | number | 否 | 否 | 设置提醒消息数。  **说明：**  当该值小于等于0且小于maxCount时不显示信息标记。  取值范围：[-2147483648,2147483647]。超出范围时会加上或减去4294967296，使得值仍在范围内，非整数时会舍去小数部分取整数部分，如5.5取5。 |
| maxCount | number | 否 | 是 | 最大消息数，超过最大消息时仅显示maxCount+。  默认值：99  取值范围：[-2147483648,2147483647]。超出范围时会加上或减去4294967296，使得值仍在范围内，非整数时会舍去小数部分取整数部分，如5.5取5。 |

## BadgeParamWithString对象说明

支持设备PhonePC/2in1TabletTVWearable

BadgeParamWithString继承自[BadgeParam](ts-container-badge.md#badgeparam对象说明)，具有BadgeParam的全部属性。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| value | [ResourceStr](ts-types.md#resourcestr) | 否 | 否 | 提示内容的文本字符串。  **说明：**  从API version 20开始，支持ResourceStr类型。 |

## BadgePosition枚举说明

支持设备PhonePC/2in1TabletTVWearable

提示点显示位置。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| RightTop | - | 圆点显示在右上角。 |
| Right | - | 圆点显示在右侧纵向居中。 |
| Left | - | 圆点显示在左侧纵向居中。 |

## BadgeStyle对象说明

支持设备PhonePC/2in1TabletTVWearable

Badge的样式。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| color | [ResourceColor](ts-types.md#resourcecolor) | 否 | 是 | 文本颜色。  默认值：Color.White  **卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。 |
| fontSize | number | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 文本大小。string类型仅支持number类型取值的字符串形式，可以附带单位，例如"10"、"10fp"。  默认值：10  单位：fp  取值范围：大于0；取值为0时不显示文本，取值小于0时取默认值。  **说明：**  不支持设置百分比，当设置为百分比时，按照默认值处理。从API version 20开始，支持ResourceStr类型。  **卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。 |
| badgeSize | number | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | Badge的大小。string类型支持number类型取值的字符串形式，可以附带单位，例如"16"、"16vp"。  默认值：16  单位：vp  取值范围：大于0；取值为0时不显示Badge，取值小于0时取默认值。  **说明：**  不支持设置百分比，当设置为百分比时，按照默认值处理。从API version 20开始，支持ResourceStr类型。  **卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。 |
| badgeColor | [ResourceColor](ts-types.md#resourcecolor) | 否 | 是 | Badge的颜色。  默认值：Color.Red  **卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。 |
| fontWeight10+ | number |[FontWeight](ts-appendix-enums.md#fontweight) | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 设置文本的字体粗细。number类型取值范围：[100, 900]，取值间隔为100。取值越大，字体越粗。设置number类型在取值范围外时，按默认值400处理。string类型仅支持number类型取值的字符串形式，例如"400"，以及"bold"、"bolder"、"lighter"、"regular"、"medium"，分别对应FontWeight中相应的枚举值。  默认值：FontWeight.Normal  **说明：**  不支持设置百分比，当设置为百分比时，按照默认值处理。从API version 20开始，支持ResourceStr类型。 |
| borderColor10+ | [ResourceColor](ts-types.md#resourcecolor) | 否 | 是 | 底板描边颜色。  默认值：Color.Red |
| borderWidth10+ | [Length](ts-types.md#length) | 否 | 是 | 底板描边粗细。  默认值：1  单位：vp  **说明：**  不支持设置百分比，当设置为百分比时，按照默认值处理。 |

说明

当borderWidth大于0且borderColor与badgeColor颜色不一致时，先绘制角标，再绘制描边。由于边缘像素经过抗锯齿处理，抗锯齿产生半透明像素，四角会出现 badgeColor 颜色的描边线。如需实现相关场景，建议使用[Text](ts-basic-components-text.md)组件设置[outline](ts-universal-attributes-outline.md)代替Badge组件。

## 属性

支持设备PhonePC/2in1TabletTVWearable

支持[通用属性](ts-component-general-attributes.md)。

## 事件

支持设备PhonePC/2in1TabletTVWearable

支持[通用事件](ts-component-general-events.md)。

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（设置标记组件内容）

该示例通过value和count属性，实现了传入空值、字符、数字时标记组件展现不同的效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct BadgeExample {
5. @Builder
6. tabBuilder(index: number) {
7. Column() {
8. if (index === 2) {
9. Badge({
10. value: '',
11. style: { badgeSize: 6, badgeColor: '#FA2A2D' }
12. }) {
13. Image('/common/public_icon_off.svg')
14. .width(24)
15. .height(24)
16. }
17. .width(24)
18. .height(24)
19. .margin({ bottom: 4 })
20. } else {
21. Image('/common/public_icon_off.svg')
22. .width(24)
23. .height(24)
24. .margin({ bottom: 4 })
25. }
26. Text('Tab')
27. .fontColor('#182431')
28. .fontSize(10)
29. .fontWeight(500)
30. .lineHeight(14)
31. }.width('100%').height('100%').justifyContent(FlexAlign.Center)
32. }

34. @Builder
35. itemBuilder(value: string) {
36. Row() {
37. Image('common/public_icon.svg').width(32).height(32).opacity(0.6)
38. Text(value)
39. .width(177)
40. .height(21)
41. .margin({ left: 15, right: 76 })
42. .textAlign(TextAlign.Start)
43. .fontColor('#182431')
44. .fontWeight(500)
45. .fontSize(16)
46. .opacity(0.9)
47. Image('common/public_icon_arrow_right.svg').width(12).height(24).opacity(0.6)
48. }.width('100%').padding({ left: 12, right: 12 }).height(56)
49. }

51. build() {
52. Column() {
53. // 红点类型的标记组件
54. Text('dotsBadge').fontSize(18).fontColor('#182431').fontWeight(500).margin(24)
55. Tabs() {
56. TabContent()
57. .tabBar(this.tabBuilder(0))
58. TabContent()
59. .tabBar(this.tabBuilder(1))
60. TabContent()
61. .tabBar(this.tabBuilder(2))
62. TabContent()
63. .tabBar(this.tabBuilder(3))
64. }
65. .width(360)
66. .height(56)
67. .backgroundColor('#F1F3F5')

69. // 根据字符创建的标记组件
70. Column() {
71. Text('stringBadge').fontSize(18).fontColor('#182431').fontWeight(500).margin(24)
72. List({ space: 12 }) {
73. ListItem() {
74. Text('list1').fontSize(14).fontColor('#182431').margin({ left: 12 })
75. }
76. .width('100%')
77. .height(56)
78. .backgroundColor('#FFFFFF')
79. .borderRadius(24)
80. .align(Alignment.Start)

82. ListItem() {
83. Badge({
84. value: 'New',
85. position: BadgePosition.Right,
86. style: { badgeSize: 16, badgeColor: '#FA2A2D' }
87. }) {
88. Text('list2').width(27).height(19).fontSize(14).fontColor('#182431')
89. }.width(49.5).height(19)
90. .margin({ left: 12 })
91. }
92. .width('100%')
93. .height(56)
94. .backgroundColor('#FFFFFF')
95. .borderRadius(24)
96. .align(Alignment.Start)
97. }.width(336)

99. // 根据数字创建的标记组件
100. Text('numberBadge').fontSize(18).fontColor('#182431').fontWeight(500).margin(24)
101. List() {
102. ListItem() {
103. this.itemBuilder('list1')
104. }

106. ListItem() {
107. Row() {
108. Image('common/public_icon.svg').width(32).height(32).opacity(0.6)
109. Badge({
110. count: 1,
111. position: BadgePosition.Right,
112. style: { badgeSize: 16, badgeColor: '#FA2A2D' }
113. }) {
114. Text('list2')
115. .width(177)
116. .height(21)
117. .textAlign(TextAlign.Start)
118. .fontColor('#182431')
119. .fontWeight(500)
120. .fontSize(16)
121. .opacity(0.9)
122. }.width(240).height(21).margin({ left: 15, right: 11 })

124. Image('common/public_icon_arrow_right.svg').width(12).height(24).opacity(0.6)
125. }.width('100%').padding({ left: 12, right: 12 }).height(56)
126. }

128. ListItem() {
129. this.itemBuilder('list3')
130. }

132. ListItem() {
133. this.itemBuilder('list4')
134. }
135. }
136. .width(336)
137. .height(232)
138. .backgroundColor('#FFFFFF')
139. .borderRadius(24)
140. .padding({ top: 4, bottom: 4 })
141. .divider({
142. strokeWidth: 0.5,
143. color: 'rgba(0,0,0,0.1)',
144. startMargin: 60,
145. endMargin: 12
146. })
147. }.width('100%').backgroundColor('#F1F3F5').padding({ bottom: 12 })
148. }.width('100%')
149. }
150. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163522.58820797303515152399526957329969:50001231000000:2800:78C8DD14BA2A5C6B6D361BAA45423038222A3C99BD54CB8BA42F304299A1DF61.png)

### 示例2（设置数字控制标记显隐）

该示例通过count属性，实现了设置数字0和1时标记组件的隐藏和显示效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // 该示例实现了Badge组件显隐时缩放
2. @Entry
3. @Component
4. struct Index {
5. @State badgeCount: number = 1;

7. build() {
8. Column({ space: 40 }) {
9. Badge({
10. count: this.badgeCount,
11. style: {},
12. position: BadgePosition.RightTop,
13. }) {
14. Image($r("app.media.startIcon"))
15. .width(50)
16. .height(50)
17. }
18. .width(55)

20. Button('count 0').onClick(() => {
21. this.badgeCount = 0;
22. })
23. Button('count 1').onClick(() => {
24. this.badgeCount = 1;
25. })
26. }
27. .margin({ top: 20 })
28. }
29. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163522.11398562390461783368075752397740:50001231000000:2800:2977134AE41ACB2934825BE5A95439917B05A1B01D28D999F7636F194A1978AF.gif)
