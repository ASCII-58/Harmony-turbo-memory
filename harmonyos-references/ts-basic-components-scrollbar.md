---
title: ScrollBar-滚动与滑动-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-scrollbar
generated: '2025-10-18 05:33:10'
---

滚动条组件ScrollBar，用于配合可滚动组件使用，如[ArcList](ts-container-arclist.md)、[List](ts-container-list.md)、[Grid](ts-container-grid.md)、[Scroll](ts-container-scroll.md)、[WaterFlow](ts-container-waterflow.md)。

说明

- 该组件从API version 8开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
- ScrollBar主轴方向不设置大小时，采用父组件[布局约束](js-apis-arkui-framenode.md#layoutconstraint12)中的maxSize作为主轴方向大小。如果ScrollBar的父组件存在可滚动组件，如[ArcList](ts-container-arclist.md)、[List](ts-container-list.md)、[Grid](ts-container-grid.md)、[Scroll](ts-container-scroll.md)、[WaterFlow](ts-container-waterflow.md)，建议设置ScrollBar主轴方向大小，否则ScrollBar主轴方向大小可能为无穷大。

## 子组件

支持设备PhonePC/2in1TabletTVWearable

可以包含单个子组件。

## 接口

支持设备PhonePC/2in1TabletTVWearable

ScrollBar(value: ScrollBarOptions)

创建滚动条组件。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ScrollBarOptions](ts-basic-components-scrollbar.md#scrollbaroptions对象说明) | 是 | 滚动条组件参数。 |

## 属性

支持设备PhonePC/2in1TabletTVWearable

除支持[通用属性](ts-component-general-attributes.md)外，还支持以下属性：

### enableNestedScroll14+

支持设备PhonePC/2in1TabletTVWearable

enableNestedScroll(enabled: Optional<boolean>)

设置滚动条是否嵌套滚动。

**元服务API：** 从API version 14开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enabled | Optional<boolean> | 是 | 是否执行嵌套滚动。设置为true执行嵌套滚动，设置为false不嵌套滚动。  默认值：false |

说明

滚动条使能嵌套滚动时，滚动条的滚动偏移量会先发给绑定的内层滚动组件，内层滚动组件再根据设置的嵌套滚动优先级依次传递给外层父滚动组件。

WaterFlow组件的布局模式为移动窗口式（SLIDING_WINDOW）时，不支持嵌套滚动。

设置嵌套滚动模式为PARALLEL时，父子组件同时滚动，需要开发者在onScrollFrameBegin中按照所需逻辑，自行设置父子组件滚动顺序。

### scrollBarColor20+

支持设备PhonePC/2in1TabletTVWearable

scrollBarColor(color: Optional<ColorMetrics>)

设置滚动条滑块的颜色，仅滚动条不放置子组件时生效。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| color | [Optional](ts-universal-attributes-custom-property.md#optionalt12)<[ColorMetrics](js-apis-arkui-graphics.md#colormetrics12)> | 是 | 滚动条的颜色。  默认值：ColorMetrics.numeric(0x66182431) |

## ScrollBarOptions对象说明

支持设备PhonePC/2in1TabletTVWearable

滚动条组件参数。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| scroller | [Scroller](ts-container-scroll.md#scroller) | 否 | 否 | 可滚动组件的控制器。用于与可滚动组件进行绑定。 |
| direction | [ScrollBarDirection](ts-basic-components-scrollbar.md#scrollbardirection枚举说明) | 否 | 是 | 滚动条的方向，控制可滚动组件对应方向的滚动。  默认值：ScrollBarDirection.Vertical |
| state | [BarState](ts-appendix-enums.md#barstate) | 否 | 是 | 滚动条状态。  默认值：BarState.Auto |

说明

ScrollBar组件负责定义可滚动区域的行为样式，ScrollBar的子节点负责定义滚动条的行为样式。

滚动条组件与可滚动组件通过Scroller进行绑定，且只有当两者方向相同时，才能联动，ScrollBar与可滚动组件仅支持一对一绑定。

从API version 12开始，ScrollBar组件没有子节点时，支持显示默认样式的滚动条。

## ScrollBarDirection枚举说明

支持设备PhonePC/2in1TabletTVWearable

滚动条方向枚举。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 说明 |
| --- | --- |
| Vertical | 纵向滚动条。 |
| Horizontal | 横向滚动条。 |

## 示例1（设置子节点）

支持设备PhonePC/2in1TabletTVWearable

该示例为ScrollBar组件有子节点时的滚动条样式。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct ScrollBarExample {
5. private scroller: Scroller = new Scroller();
6. private arr: number[] = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15];

8. build() {
9. Column() {
10. Stack({ alignContent: Alignment.End }) {
11. Scroll(this.scroller) {
12. Flex({ direction: FlexDirection.Column }) {
13. ForEach(this.arr, (item: number) => {
14. Row() {
15. Text(item.toString())
16. .width('80%')
17. .height(60)
18. .backgroundColor('#3366CC')
19. .borderRadius(15)
20. .fontSize(16)
21. .textAlign(TextAlign.Center)
22. .margin({ top: 5 })
23. }
24. }, (item:number) => item.toString())
25. }.margin({ right: 15 })
26. }
27. .width('90%')
28. .scrollBar(BarState.Off)
29. .scrollable(ScrollDirection.Vertical)
30. ScrollBar({ scroller: this.scroller, direction: ScrollBarDirection.Vertical,state: BarState.Auto }) {
31. Text()
32. .width(20)
33. .height(100)
34. .borderRadius(10)
35. .backgroundColor('#C0C0C0')
36. }.width(20).backgroundColor('#ededed')
37. }
38. }
39. }
40. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163719.61735551710326364590754008677137:50001231000000:2800:9E989CDCAFD07E03FC9FAD6BB36DD0274958F29146E5A851746B3EB9D56B4592.gif)

## 示例2（不设置子节点）

支持设备PhonePC/2in1TabletTVWearable

该示例为ScrollBar组件没有子节点时的滚动条样式。

收起

自动换行

深色代码主题

复制

```typescript
1. import { ColorMetrics } from '@kit.ArkUI'
2. @Entry
3. @Component
4. struct ScrollBarExample {
5. private scroller: Scroller = new Scroller();
6. private arr: number[] = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15];
7. @State scrollBarColor:ColorMetrics = ColorMetrics.rgba(24, 35, 48, 0.4);

9. build() {
10. Column() {
11. Stack({ alignContent: Alignment.End }) {
12. Scroll(this.scroller) {
13. Flex({ direction: FlexDirection.Column }) {
14. ForEach(this.arr, (item: number) => {
15. Row() {
16. Text(item.toString())
17. .width('80%')
18. .height(60)
19. .backgroundColor('#3366CC')
20. .borderRadius(15)
21. .fontSize(16)
22. .textAlign(TextAlign.Center)
23. .margin({ top: 5 })
24. }
25. }, (item:number) => item.toString())
26. }.margin({ right: 15 })
27. }
28. .width('90%')
29. .scrollBar(BarState.Off)
30. .scrollable(ScrollDirection.Vertical)
31. ScrollBar({ scroller: this.scroller, direction: ScrollBarDirection.Vertical,state: BarState.Auto })
32. .scrollBarColor(this.scrollBarColor)
33. }
34. }
35. }
36. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163719.31608175433409087613439055498169:50001231000000:2800:4BCFDBD1C6A810E2FA27FB5F587CBCB951D8E2E69D95E46A2778CFB22AB17C19.gif)

## 示例3（支持嵌套滚动）

支持设备PhonePC/2in1TabletTVWearable

该示例通过enableNestedScroll属性使ScrollBar组件支持嵌套滚动。

收起

自动换行

深色代码主题

复制

```typescript
1. import { ColorMetrics } from '@kit.ArkUI'
2. @Entry
3. @Component
4. struct StickyNestedScroll {
5. listScroller: Scroller = new Scroller();
6. @State array: number[] = [];
7. @State scrollBarColor:ColorMetrics = ColorMetrics.rgba(24, 35, 48, 0.4);

9. @Styles
10. listCard() {
11. .backgroundColor(Color.White)
12. .height(72)
13. .width('100%')
14. .borderRadius(12)
15. }

17. build() {
18. Stack() {
19. Scroll() {
20. Column() {
21. Text('Scroll Area')
22. .width('100%')
23. .height('40%')
24. .backgroundColor('#0080DC')
25. .textAlign(TextAlign.Center)
26. List({ space: 10, scroller: this.listScroller }) {
27. ForEach(this.array, (item: number) => {
28. ListItem() {
29. Text('item' + item)
30. .fontSize(16)
31. }
32. .listCard()
33. }, (item: number) => item.toString())
34. }
35. .scrollBar(BarState.Off)
36. .nestedScroll({
37. scrollForward: NestedScrollMode.PARENT_FIRST,
38. scrollBackward: NestedScrollMode.SELF_FIRST
39. })
40. .height('100%')
41. }
42. .width('100%')
43. }
44. .edgeEffect(EdgeEffect.Spring)
45. .backgroundColor('#DCDCDC')
46. .scrollBar(BarState.Off)
47. .width('100%')
48. .height('100%')
49. ScrollBar({ scroller: this.listScroller})
50. .position({right:0})
51. .enableNestedScroll(true)
52. .scrollBarColor(this.scrollBarColor)
53. }
54. }

56. aboutToAppear() {
57. for (let i = 0; i < 15; i++) {
58. this.array.push(i);
59. }
60. }
61. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163719.49142361085002748731159437600635:50001231000000:2800:02EE1F555B87B92094327C4653515ECB52EE4C2263ECEE081DD7DF2BE0F74799.gif)
