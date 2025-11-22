---
title: ArcScrollBar-滚动与滑动-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-arcscrollbar
generated: '2025-10-18 05:34:16'
---

弧形滚动条组件ArcScrollBar，用于配合可滚动组件使用，如[ArcList](ts-container-arclist.md)、[List](ts-container-list.md)、[Grid](ts-container-grid.md)、[Scroll](ts-container-scroll.md)、[WaterFlow](ts-container-waterflow.md)。

说明

- 该组件从API version 18开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
- ArcScrollBar不设置宽高时，采用父组件[布局约束](js-apis-arkui-framenode.md#layoutconstraint12)中的maxSize作为宽高。如果ArcScrollBar的父组件存在可滚动组件，如[ArcList](ts-container-arclist.md)、[List](ts-container-list.md)、[Grid](ts-container-grid.md)、[Scroll](ts-container-scroll.md)、[WaterFlow](ts-container-waterflow.md)，建议设置ArcScrollBar宽高，否则ArcScrollBar的宽高可能为无穷大。

## 子组件

支持设备Wearable

不包含子组件。

## 接口

支持设备Wearable

ArcScrollBar(options: ArcScrollBarOptions)

ArcScrollBar的构造函数。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [ArcScrollBarOptions](ts-basic-components-arcscrollbar.md#arcscrollbaroptions) | 是 | 滚动条组件参数。 |

## ArcScrollBarOptions

支持设备Wearable

ArcScrollBar的构造函数参数。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| scroller | [Scroller](ts-container-scroll.md#scroller) | 否 | 否 | 可滚动组件的控制器，用于与可滚动组件进行绑定。 |
| state | [BarState](ts-appendix-enums.md#barstate) | 否 | 是 | 滚动条状态。  默认值：BarState.Auto |

说明

ArcScrollBar与可滚动组件需通过scroller进行绑定后方能实现联动，且ArcScrollBar与可滚动组件仅限于一对一的绑定方式。

## 示例

支持设备Wearable

该示例通过ArcScrollBar与Scroll组件联动，设置了弧形外置滚动条。

收起

自动换行

深色代码主题

复制

```typescript
1. import { ArcScrollBar } from '@kit.ArkUI';

3. @Entry
4. @Component
5. struct ArcScrollBarExample {
6. private scroller: Scroller = new Scroller();
7. private arr: number[] = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9];

9. build() {
10. Stack({ alignContent: Alignment.Center }) {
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
24. }, (item: number) => item.toString())
25. }.margin({ right: 15 })
26. }
27. .width('90%')
28. .scrollBar(BarState.Off)

30. ArcScrollBar({ scroller: this.scroller, state: BarState.Auto })
31. }
32. .width('100%')
33. .height('100%')
34. }
35. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163728.30147635176367435180745159906590:50001231000000:2800:A3FA57F032674312E2FC18C73BD0FCAC154E5E2C77161ED0A29057400A3AAE8D.png)
