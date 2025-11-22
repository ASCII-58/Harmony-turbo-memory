---
title: Stepper-导航与切换-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-stepper
generated: '2025-10-18 05:38:07'
---

步骤导航器组件，适用于引导用户按照步骤完成任务的导航场景。

说明

该组件从API version 8开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## 子组件

支持设备PhonePC/2in1TabletTVWearable

仅能包含子组件[StepperItem](ts-basic-components-stepperitem.md)。

## 接口

支持设备PhonePC/2in1TabletTVWearable

Stepper(value?: { index?: number })

创建步骤导航器组件。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | { index?: number } | 否 | 设置步骤导航器当前显示StepperItem的索引值。  默认值：0  从API version 10开始，该参数支持[$$](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-two-way-sync)双向绑定变量。 |

## 属性

支持设备PhonePC/2in1TabletTVWearable

无

## 事件

支持设备PhonePC/2in1TabletTVWearable

### onFinish

支持设备PhonePC/2in1TabletTVWearable

onFinish(callback: () => void)

步骤导航器最后一个StepperItem的nextLabel被点击时，并且ItemState属性为Normal时，触发该回调。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | () => void | 是 | 步骤导航器最后一个StepperItem的nextLabel被点击时，并且ItemState属性为Normal时，触发该回调。 |

### onSkip

支持设备PhonePC/2in1TabletTVWearable

onSkip(callback: () => void)

当前显示的StepperItem状态为ItemState.Skip时，nextLabel被点击时触发该回调。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | () => void | 是 | 当前显示的StepperItem状态为ItemState.Skip时，nextLabel被点击时触发该回调。 |

### onChange

支持设备PhonePC/2in1TabletTVWearable

onChange(callback: (prevIndex: number, index: number) => void)

点击当前StepperItem的prevLabel进行步骤切换时触发该回调；或点击当前StepperItem的nextLabel，当前页面不为步骤导航器最后一个StepperItem且ItemState属性为Normal时，触发该回调。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| prevIndex | number | 是 | 切换前的步骤页索引值。  取值范围：[0, +∞) |
| index | number | 是 | 切换后的步骤页（前一页或者下一页）索引值。  取值范围：[0, +∞) |

### onNext

支持设备PhonePC/2in1TabletTVWearable

onNext(callback: (index: number, pendingIndex: number) => void)

点击StepperItem的nextLabel切换下一步骤时，当前页面不为步骤导航器最后一个StepperItem且ItemState属性为Normal时，触发该回调。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | number | 是 | 当前步骤页索引值。 |
| pendingIndex | number | 是 | 下一步骤页索引值。 |

### onPrevious

支持设备PhonePC/2in1TabletTVWearable

onPrevious(callback: (index: number, pendingIndex: number) => void)

点击StepperItem的prevLabel切换上一步骤时触发该回调。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | number | 是 | 当前步骤页索引值。 |
| pendingIndex | number | 是 | 上一步骤页索引值。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

该示例主要演示如何使用步骤导航器组件。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Styles function itemStyle () {
3. .width(336)
4. .height(621)
5. .margin({ top: 48, left: 12 })
6. .borderRadius(24)
7. .backgroundColor('#FFFFFF')
8. }

10. @Extend(Text) function itemTextStyle () {
11. .fontColor('#182431')
12. .fontSize(36)
13. .fontWeight(500)
14. .opacity(0.4)
15. .margin({ top: 82, bottom: 40 })
16. }

18. @Entry
19. @Component
20. struct StepperExample {
21. @State currentIndex: number = 0;
22. @State firstState: ItemState = ItemState.Normal;
23. @State secondState: ItemState = ItemState.Normal;
24. @State thirdState: ItemState = ItemState.Normal;

26. build() {
27. Stepper({
28. index: this.currentIndex
29. }) {
30. // 第一个步骤页
31. StepperItem() {
32. Column() {
33. Text('Page One')
34. .itemTextStyle()
35. Button('change status:' + this.firstState)
36. .backgroundColor('#007dFF')
37. .onClick(() => {
38. this.firstState = this.firstState === ItemState.Skip ? ItemState.Normal : ItemState.Skip;
39. })
40. }.itemStyle()
41. }
42. .nextLabel('Next')
43. .status(this.firstState)
44. // 第二个步骤页
45. StepperItem() {
46. Column() {
47. Text('Page Two')
48. .itemTextStyle()
49. Button('change status:' + this.secondState)
50. .backgroundColor('#007dFF')
51. .onClick(() => {
52. this.secondState = this.secondState === ItemState.Disabled ? ItemState.Normal : ItemState.Disabled;
53. })
54. }.itemStyle()
55. }
56. .nextLabel('Next')
57. .prevLabel('Previous')
58. .status(this.secondState)
59. // 第三个步骤页
60. StepperItem() {
61. Column() {
62. Text('Page Three')
63. .itemTextStyle()
64. Button('change status:' + this.thirdState)
65. .backgroundColor('#007dFF')
66. .onClick(() => {
67. this.thirdState = this.thirdState === ItemState.Waiting ? ItemState.Normal : ItemState.Waiting;
68. })
69. }.itemStyle()
70. }
71. .status(this.thirdState)
72. // 第四个步骤页
73. StepperItem() {
74. Column() {
75. Text('Page Four')
76. .itemTextStyle()
77. }.itemStyle()
78. }
79. }
80. .backgroundColor('#F1F3F5')
81. .onFinish(() => {
82. // 此处可处理点击最后一页的Finish时的逻辑，例如路由跳转等
83. console.info('onFinish');
84. })
85. .onSkip(() => {
86. // 此处可处理点击跳过时的逻辑，例如动态修改Stepper的index值使其跳转到某一步骤页等
87. console.info('onSkip');
88. })
89. .onChange((prevIndex?: number, index?: number) => {
90. if(index){
91. this.currentIndex = index;
92. }
93. })
94. }
95. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163556.35336938981298617838478514077157:50001231000000:2800:450FC342341A0A22DD42F74A42F3CF2FEF5B0CBA900ACDE73A57FFE63006E825.gif)
