---
title: ArcListItem-滚动与滑动-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-arclistitem
generated: '2025-10-18 05:28:14'
---

用来展示列表具体子组件，必须配合[ArcList](ts-container-arclist.md)来使用。

说明

- 该组件从API version 18开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
- 该组件的父组件只能是[ArcList](ts-container-arclist.md)。
- 当ArcListItem配合[LazyForEach](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-lazyforeach)使用时，ArcListItem子组件在ArcListItem创建时创建。配合[if/else](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-ifelse)、[ForEach](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-foreach)使用时，或父组件为[ArcList](ts-container-arclist.md)时，ArcListItem子组件在ArcListItem布局时创建。

## 导入模块

支持设备Wearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { ArcListItem, ArcListItemAttribute }
from '@kit.ArkUI';
```

## 子组件

支持设备Wearable

可以包含单个子组件。

## 接口

支持设备Wearable

### ArcListItem

支持设备Wearable

ArcListItem()

创建弧形列表子组件。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

## 属性

支持设备Wearable

除支持[通用属性](ts-component-general-attributes.md)外，还支持以下属性：

### autoScale

支持设备Wearable

autoScale(enable: Optional<boolean>)

用于设置ArcListItem是否支持自动缩放显示。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enable | Optional<boolean> | 是 | ArcListItem是否支持自动缩放显示，true表示支持自动缩放显示，false表示不支持自动缩放显示。  默认值：true，支持自动缩放显示。 |

### swipeAction

支持设备Wearable

swipeAction(options: Optional<SwipeActionOptions>)

用于设置ArcListItem的划出组件。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Circle

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [Optional<SwipeActionOptions>](ts-container-listitem.md#swipeactionoptions9对象说明) | 是 | ArcListItem的划出组件。 |

## 示例

支持设备Wearable

该示例展示了子项关闭自动缩放和开启自动缩放后的对比效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { LengthMetrics, CircleShape } from '@kit.ArkUI';
3. import { ArcList, ArcListItem, ArcListAttribute, ArcListItemAttribute } from '@kit.ArkUI';

5. @Entry
6. @Component
7. struct ArcListItemExample {
8. private arr: number[] = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9];
9. private watchSize: string = '466px'; // 手表默认宽高：466*466
10. private itemSize: string = '414px'; // item宽度

12. @Builder
13. buildList() {
14. Stack() {
15. Column() {
16. }
17. .width(this.watchSize)
18. .height(this.watchSize)
19. .clipShape(new CircleShape({ width: '100%', height: '100%' }))
20. .backgroundColor(0x707070)

22. ArcList({ initialIndex: 3}) {
23. ForEach(this.arr, (item: number) => {
24. ArcListItem() {
25. Button('' + item, { type: ButtonType.Capsule })
26. .width(this.itemSize)
27. .height('70px')
28. .fontSize('40px')
29. .backgroundColor(0x17A98D)
30. }
31. .autoScale(item % 3 == 0 || item % 5 == 0)
32. }, (item: number) => item.toString())
33. }
34. .space(LengthMetrics.px(10))
35. .borderRadius(this.watchSize)
36. }
37. .width(this.watchSize)
38. .height(this.watchSize)
39. }

41. build() {
42. Column() {
43. this.buildList();
44. }
45. .width('100%')
46. .height('100%')
47. .alignItems(HorizontalAlign.Center)
48. .justifyContent(FlexAlign.Center)
49. }
50. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163556.08725631659139321499796011314977:50001231000000:2800:C905C41E14E5657A88A5A9CEDF6534948DC1A46F796A1D69E0E959A2F88BBB9D.png)
