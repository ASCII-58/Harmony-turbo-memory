---
title: 组件可见区域变化事件-组件变化事件-通用事件-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-component-visible-area-change-event
generated: '2025-10-18 04:33:39'
---

组件可见区域变化事件是组件在屏幕中的显示区域面积变化时触发的事件，提供了判断组件是否完全或部分显示在屏幕中的能力，适用于广告曝光埋点之类的场景。

说明

从API version 9开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## onVisibleAreaChange

支持设备PhonePC/2in1TabletTVWearable

onVisibleAreaChange(ratios: Array<number>, event: VisibleAreaChangeCallback): T

组件可见区域变化时触发该回调。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| ratios | Array<number> | 是 | 阈值数组。其中，每个阈值代表组件可见面积（即组件在屏幕显示区的面积，只计算父组件内的面积，超出父组件部分不会计算）与组件自身面积的比值。当组件可见面积与自身面积的比值接近阈值时，均会触发该回调。每个阈值的取值范围为[0.0, 1.0]，如果开发者设置的阈值超出该范围，则会实际取值0.0或1.0。  **说明：**  当数值接近边界0和1时，将会按照误差不超过0.001的规则进行舍入。例如，0.9997会被近似为1。 |
| event | [VisibleAreaChangeCallback](ts-universal-component-visible-area-change-event.md#visibleareachangecallback12) | 是 | 组件可见区域变化事件的回调。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

说明

- 从API version 20开始，该接口支持在[attributeModifier](ts-universal-attributes-attribute-modifier.md#attributemodifier)中调用。
- 仅提供自身节点相对于所有祖先节点（直到window边界）的相对裁切面积与自身面积的比值及其变化趋势。
- 不支持兄弟组件对自身节点的遮挡计算，不支持所有祖先的兄弟节点对自身节点的遮挡计算，不支持窗口遮挡计算，不支持组件旋转计算，如[Stack](ts-container-stack.md)、[Z序控制](ts-universal-attributes-z-order.md)、[rotate](ts-universal-attributes-transformation.md#rotate)等。
- 不支持非挂树节点的可见面积变化计算。例如，预加载的节点、通过[overlay](ts-universal-attributes-overlay.md#overlay)能力挂载的自定义节点。

## onVisibleAreaApproximateChange17+

支持设备PhonePC/2in1TabletTVWearable

onVisibleAreaApproximateChange(options: VisibleAreaEventOptions, event: VisibleAreaChangeCallback | undefined): void

设置onVisibleAreaApproximateChange事件的回调参数，限制它的执行间隔。

**元服务API：** 从API version 17开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [VisibleAreaEventOptions](ts-universal-component-visible-area-change-event.md#visibleareaeventoptions12) | 是 | 可见区域变化相关的参数。 |
| event | [VisibleAreaChangeCallback](ts-universal-component-visible-area-change-event.md#visibleareachangecallback12) | undefined | 是 | onVisibleAreaChange事件的回调函数。当组件可见面积与自身面积的比值接近options中设置的阈值时触发该回调。 |

说明

- 此接口与[onVisibleAreaChange](ts-universal-component-visible-area-change-event.md#onvisibleareachange)接口存在如下差异：onVisibleAreaChange在每一帧都会进行可见区域比例的计算，如果注册节点太多，系统功耗存在劣化。而此接口降低了可见区域比例计算的频度，计算间隔由[VisibleAreaEventOptions](ts-universal-component-visible-area-change-event.md#visibleareaeventoptions12)的expectedUpdateInterval参数决定。
- 当前接口的可见区域回调阈值默认包含0。例如，开发者设置回调阈值为[0.5]，实际生效的阈值为[0.0, 0.5]。
- 从API version 18开始，支持在自定义组件中调用该接口。

## VisibleAreaEventOptions12+

支持设备PhonePC/2in1TabletTVWearable

关于区域变化相关的参数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| ratios | Array<number> | 否 | 否 | 阈值数组。其中，每个阈值代表组件可见面积（即组件在屏幕显示区的面积，只计算父组件内的面积，超出父组件部分不会计算）与组件自身面积的比值。每个阈值的取值范围为[0.0, 1.0]，如果开发者设置的阈值超出该范围，则会实际取值0.0或1.0。 |
| expectedUpdateInterval | number | 否 | 是 | 定义了开发者期望的计算间隔，单位为ms。默认值：1000 |

## VisibleAreaChangeCallback12+

支持设备PhonePC/2in1TabletTVWearable

type VisibleAreaChangeCallback = (isExpanding: boolean, currentRatio: number) => void

组件可见区域变化事件的回调类型。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isExpanding | boolean | 是 | 视组件的可见面积与自身面积的比值与上一次回调相比的情况而定，比值变大为true，比值变小为false。 |
| currentRatio | number | 是 | 触发回调时，组件可见面积与自身面积的比值。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1 (使用onVisibleAreaChange来监听区域变化)

该示例对组件设置onVisibleAreaChange事件，当组件完全显示或者完全消失时触发回调。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct ScrollExample {
5. scroller: Scroller = new Scroller()
6. private arr: number[] = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
7. @State testTextStr: string = 'test'
8. @State testRowStr: string = 'test'

10. build() {
11. Column() {
12. Column() {
13. Text(this.testTextStr)
14. .fontSize(20)

16. Text(this.testRowStr)
17. .fontSize(20)
18. }
19. .height(100)
20. .backgroundColor(Color.Gray)
21. .opacity(0.3)

23. Scroll(this.scroller) {
24. Column() {
25. Text("Test Text Visible Change")
26. .fontSize(20)
27. .height(200)
28. .margin({ top: 50, bottom: 20 })
29. .backgroundColor(Color.Green)
30. // 通过设置ratios为[0.0, 1.0]，实现当组件完全显示或完全消失在屏幕中时触发回调。
31. .onVisibleAreaChange([0.0, 1.0], (isExpanding: boolean, currentRatio: number) => {
32. console.info('Test Text isExpanding: ' + isExpanding + ', currentRatio:' + currentRatio)
33. if (isExpanding && currentRatio >= 1.0) {
34. console.info('Test Text is fully visible. currentRatio:' + currentRatio)
35. this.testTextStr = 'Test Text is fully visible'
36. }

38. if (!isExpanding && currentRatio <= 0.0) {
39. console.info('Test Text is completely invisible.')
40. this.testTextStr = 'Test Text is completely invisible'
41. }
42. })

44. Row() {
45. Text('Test Row Visible  Change')
46. .fontSize(20)
47. .margin({ bottom: 20 })

49. }
50. .height(200)
51. .backgroundColor(Color.Yellow)
52. .onVisibleAreaChange([0.0, 1.0], (isExpanding: boolean, currentRatio: number) => {
53. console.info('Test Row isExpanding:' + isExpanding + ', currentRatio:' + currentRatio)
54. if (isExpanding && currentRatio >= 1.0) {
55. console.info('Test Row is fully visible.')
56. this.testRowStr = 'Test Row is fully visible'
57. }

59. if (!isExpanding && currentRatio <= 0.0) {
60. console.info('Test Row is completely invisible.')
61. this.testRowStr = 'Test Row is completely invisible'
62. }
63. })

65. ForEach(this.arr, (item:number) => {
66. Text(item.toString())
67. .width('90%')
68. .height(150)
69. .backgroundColor(0xFFFFFF)
70. .borderRadius(15)
71. .fontSize(16)
72. .textAlign(TextAlign.Center)
73. .margin({ top: 10 })
74. }, (item:number) => (item.toString()))

76. }.width('100%')
77. }
78. .backgroundColor(0x317aff)
79. .scrollable(ScrollDirection.Vertical)
80. .scrollBar(BarState.On)
81. .scrollBarColor(Color.Gray)
82. .scrollBarWidth(10)
83. .onWillScroll((xOffset: number, yOffset: number, scrollState: ScrollState) => {
84. console.info(xOffset + ' ' + yOffset)
85. })
86. .onScrollEdge((side: Edge) => {
87. console.info('To the edge')
88. })
89. .onScrollStop(() => {
90. console.info('Scroll Stop')
91. })

93. }.width('100%').height('100%').backgroundColor(0xDCDCDC)
94. }
95. }
```

### 示例2 (使用onVisibleAreaApproximateChange来监听区域变化)

该示例对组件设置onVisibleAreaApproximateChange事件，当组件完全显示或者完全消失时触发回调。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct ScrollExample {
5. scroller: Scroller = new Scroller()
6. private arr: number[] = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
7. @State testTextStr: string = 'test'
8. @State testRowStr: string = 'test'

10. build() {
11. Column() {
12. Column() {
13. Text(this.testTextStr)
14. .fontSize(20)

16. Text(this.testRowStr)
17. .fontSize(20)
18. }
19. .height(100)
20. .backgroundColor(Color.Gray)
21. .opacity(0.3)

23. Scroll(this.scroller) {
24. Column() {
25. Text("Test Text Visible Change")
26. .fontSize(20)
27. .height(200)
28. .margin({ top: 50, bottom: 20 })
29. .backgroundColor(Color.Green)
30. // 通过设置ratios为[0.0, 1.0]，实现当组件完全显示或完全消失在屏幕中时触发回调。
31. .onVisibleAreaApproximateChange({ratios: [0.0, 1.0], expectedUpdateInterval: 1000}, (isExpanding: boolean, currentRatio: number) => {
32. console.info('Test Text isExpanding: ' + isExpanding + ', currentRatio:' + currentRatio)
33. if (isExpanding && currentRatio >= 1.0) {
34. console.info('Test Text is fully visible. currentRatio:' + currentRatio)
35. this.testTextStr = 'Test Text is fully visible'
36. }

38. if (!isExpanding && currentRatio <= 0.0) {
39. console.info('Test Text is completely invisible.')
40. this.testTextStr = 'Test Text is completely invisible'
41. }
42. })

44. Row() {
45. Text('Test Row Visible  Change')
46. .fontSize(20)
47. .margin({ bottom: 20 })

49. }
50. .height(200)
51. .backgroundColor(Color.Yellow)
52. .onVisibleAreaChange([0.0, 1.0], (isExpanding: boolean, currentRatio: number) => {
53. console.info('Test Row isExpanding:' + isExpanding + ', currentRatio:' + currentRatio)
54. if (isExpanding && currentRatio >= 1.0) {
55. console.info('Test Row is fully visible.')
56. this.testRowStr = 'Test Row is fully visible'
57. }

59. if (!isExpanding && currentRatio <= 0.0) {
60. console.info('Test Row is completely invisible.')
61. this.testRowStr = 'Test Row is completely invisible'
62. }
63. })

65. ForEach(this.arr, (item:number) => {
66. Text(item.toString())
67. .width('90%')
68. .height(150)
69. .backgroundColor(0xFFFFFF)
70. .borderRadius(15)
71. .fontSize(16)
72. .textAlign(TextAlign.Center)
73. .margin({ top: 10 })
74. }, (item:number) => (item.toString()))

76. }.width('100%')
77. }
78. .backgroundColor(0x317aff)
79. .scrollable(ScrollDirection.Vertical)
80. .scrollBar(BarState.On)
81. .scrollBarColor(Color.Gray)
82. .scrollBarWidth(10)
83. .onWillScroll((xOffset: number, yOffset: number, scrollState: ScrollState) => {
84. console.info(xOffset + ' ' + yOffset)
85. })
86. .onScrollEdge((side: Edge) => {
87. console.info('To the edge')
88. })
89. .onScrollStop(() => {
90. console.info('Scroll Stop')
91. })

93. }.width('100%').height('100%').backgroundColor(0xDCDCDC)
94. }
95. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163852.25514396455009324295340108780005:50001231000000:2800:ABD9A60A2944B46AA434E10C5474B32A9DFCC026CC697A3BFAD6E3377DA44F97.gif)
