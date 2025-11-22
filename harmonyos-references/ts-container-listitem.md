---
title: ListItem-滚动与滑动-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-listitem
generated: '2025-10-18 05:26:36'
---

用来展示列表具体item，必须配合List来使用。

说明

- 该组件从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
- 该组件的父组件只能是[List](ts-container-list.md)或者[ListItemGroup](ts-container-listitemgroup.md)。
- 当ListItem配合LazyForEach使用时，ListItem子组件在ListItem创建时创建。配合if/else、ForEach使用时，或父组件为List/ListItemGroup时，ListItem子组件在ListItem布局时创建。

## 子组件

支持设备PhonePC/2in1TabletTVWearable

可以包含单个子组件。

## 接口

支持设备PhonePC/2in1TabletTVWearable

### ListItem10+

支持设备PhonePC/2in1TabletTVWearable

ListItem(value?: ListItemOptions)

创建ListItem组件。

**卡片能力：** 从API version 10开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ListItemOptions](ts-container-listitem.md#listitemoptions10对象说明) | 否 | 为ListItem提供可选参数，该对象内含有ListItemStyle枚举类型的style参数。  默认值：{ style: ListItemStyle.NONE } |

### ListItem(deprecated)

支持设备PhonePC/2in1TabletTVWearable

ListItem(value?: string)

创建ListItem组件。

从API version 10开始，该接口不再维护，推荐使用[ListItem10+](ts-container-listitem.md#listitem10)。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | string | 否 | 无 |

## 属性

支持设备PhonePC/2in1TabletTVWearable

除支持[通用属性](ts-component-general-attributes.md)外，还支持以下属性：

### sticky(deprecated)

支持设备PhonePC/2in1TabletTVWearable

sticky(value: Sticky)

设置ListItem吸顶效果。

从API version 9开始废弃不再使用，推荐使用[List组件sticky属性](ts-container-list.md#sticky9)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Sticky](ts-container-listitem.md#stickydeprecated枚举说明) | 是 | ListItem吸顶效果。  默认值：Sticky.None |

### editable(deprecated)

支持设备PhonePC/2in1TabletTVWearable

editable(value: boolean | EditMode)

设置当前ListItem元素是否可编辑，进入编辑模式后可删除或移动列表项。

从API version 9开始废弃不再使用，无替代接口。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | [EditMode](ts-container-listitem.md#editmodedeprecated枚举说明) | 是 | ListItem元素是否可编辑。  默认值：false |

### selectable8+

支持设备PhonePC/2in1TabletTVWearable

selectable(value: boolean)

设置当前ListItem元素是否可以被鼠标框选。外层List容器的鼠标框选开启时，ListItem的框选才生效。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | ListItem元素是否可以被鼠标框选。设置为true时可以被鼠标框选，设置为false时无法被鼠标框选。  默认值：true |

### selected10+

支持设备PhonePC/2in1TabletTVWearable

selected(value: boolean)

设置当前ListItem选中状态。该属性支持[$$](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-two-way-sync)双向绑定变量。该属性需要在设置[选中态样式](ts-universal-attributes-polymorphic-style.md)前使用才能生效选中态样式。

**卡片能力：** 从API version 10开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | 当前ListItem选中状态。设置为true时为选中状态，设置为false时为默认状态。  默认值：false |

### swipeAction9+

支持设备PhonePC/2in1TabletTVWearable

swipeAction(value: SwipeActionOptions)

用于设置ListItem的划出组件。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [SwipeActionOptions](ts-container-listitem.md#swipeactionoptions9对象说明) | 是 | ListItem的划出组件。 |

## Sticky(deprecated)枚举说明

支持设备PhonePC/2in1TabletTVWearable

ListItem吸顶效果枚举。

从API version 9开始废弃不再使用，推荐使用[List组件stickyStyle枚举](ts-container-list.md#stickystyle9枚举说明)。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| None | - | 无吸顶效果。 |
| Normal | - | 当前item吸顶。 |
| Opacity | - | 当前item吸顶显示透明度变化效果。 |

## EditMode(deprecated)枚举说明

支持设备PhonePC/2in1TabletTVWearable

ListItem元素编辑模式枚举。

从API version 9开始废弃不再使用，无替代接口。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| None | - | 编辑操作不限制。 |
| Deletable | - | 可删除。 |
| Movable | - | 可移动。 |

## SwipeEdgeEffect9+枚举说明

支持设备PhonePC/2in1TabletTVWearable

滑动效果枚举。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| Spring | - | ListItem划动距离超过划出组件大小后可以继续划动。  如果设置了删除区域，ListItem划动距离超过删除阈值后可以继续划动，  松手后按照弹簧阻尼曲线回弹。 |
| None | - | ListItem划动距离不能超过划出组件大小。  如果设置了删除区域，ListItem划动距离不能超过删除阈值，  并且在设置删除回调的情况下，达到删除阈值后松手触发删除回调。 |

## SwipeActionOptions9+对象说明

支持设备PhonePC/2in1TabletTVWearable

start和end对应的@builder函数中顶层必须是单个组件，不能是if/else、ForEach、LazyForEach语句。

滑动手势只在listItem区域上，如果子组件划出ListItem区域外，在ListItem以外部分不会响应划动手势。所以在多列模式下，建议不要将划出组件设置太宽。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| start | [CustomBuilder](ts-types.md#custombuilder8) | [SwipeActionItem](ts-container-listitem.md#swipeactionitem10对象说明) | 否 | 是 | ListItem向右划动时item左边的组件（List垂直布局时）或ListItem向下划动时item上方的组件（List水平布局时）。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| end | [CustomBuilder](ts-types.md#custombuilder8) | [SwipeActionItem](ts-container-listitem.md#swipeactionitem10对象说明) | 否 | 是 | ListItem向左划动时item右边的组件（List垂直布局时）或ListItem向上划动时item下方的组件（List水平布局时）。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| edgeEffect | [SwipeEdgeEffect](ts-container-listitem.md#swipeedgeeffect9枚举说明) | 否 | 是 | 滑动效果。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| onOffsetChange11+ | (offset: number) => void | 否 | 是 | 当列表项向左或向右滑动（当列表方向为“垂直”时），向上或向下滑动（当列表方向为“水平”时）位置发生变化触发，以vp为单位。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |

## SwipeActionItem10+对象说明

支持设备PhonePC/2in1TabletTVWearable

List垂直布局，ListItem向右滑动时，item左边的长距离滑动删除选项。向左滑动时，item右边的长距离滑动删除选项。

List水平布局，ListItem向上滑动时，item下边的长距离滑动删除选项。向下滑动时，item上边的长距离滑动删除选项。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| actionAreaDistance | [Length](ts-types.md#length) | 否 | 是 | 设置组件长距离滑动删除距离阈值。即划出组件被完全滑进视窗后，继续滑动触发删除的距离阈值。  默认值：56vp  **说明：**  不支持设置百分比。  删除距离阈值大于item宽度减去划出组件宽度，或删除距离阈值小于等于0就不会设置删除区域。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| onAction | () => void | 否 | 是 | 组件进入长距删除区后抬手时触发。  **说明：**  滑动后松手的位置超过或等于设置的距离阈值，并且设置的距离阈值有效时才会触发。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| onEnterActionArea | () => void | 否 | 是 | 在滑动条目进入删除区域时调用，只触发一次，当再次进入时仍触发。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| onExitActionArea | () => void | 否 | 是 | 当滑动条目退出删除区域时调用，只触发一次，当再次退出时仍触发。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| builder | [CustomBuilder](ts-types.md#custombuilder8) | 否 | 是 | 当列表项向左或向右滑动（当列表方向为“垂直”时），向上或向下滑动（当列表方向为“水平”时）时显示的操作项。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| builderComponent18+ | [ComponentContent](js-apis-arkui-componentcontent.md) | 否 | 是 | 当列表项向左或向右滑动（当列表方向为“垂直”时），向上或向下滑动（当列表方向为“水平”时）时显示的操作项。  **说明：**  该参数的优先级高于参数builder。即同时设置builder和builderComponent时，以builderComponent设置的值为准。  同一个builderComponent不推荐同时给不同的start/end使用，否则会导致显示问题。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |
| onStateChange11+ | (state:[SwipeActionState](ts-container-listitem.md#swipeactionstate11枚举说明)) => void | 否 | 是 | 当列表项滑动状态变化时候触发。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |

## ListItemOptions10+对象说明

支持设备PhonePC/2in1TabletTVWearable

ListItem组件参数。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| style | [ListItemStyle](ts-container-listitem.md#listitemstyle10枚举说明) | 否 | 是 | 设置List组件卡片样式。  默认值：ListItemStyle.NONE  设置为ListItemStyle.NONE时无样式。  设置为ListItemStyle.CARD时，建议配合[ListItemGroup](ts-container-listitemgroup.md)的ListItemGroupStyle.CARD同时使用，显示默认卡片样式。  卡片样式下，ListItem默认规格：高度48vp，宽度100%，左右内边距8vp。如果需要实现ListItem高度自适应，可以把height设置为undefined。  卡片样式下，为卡片内的列表选项提供了默认的focus、hover、press、selected和disable样式。  **说明：**  当设置为ListItemStyle.CARD时，List的listDirection属性值须为Axis.Vertical，如果设置为Axis.Horizontal，会导致显示混乱；List属性alignListItem默认为ListItemAlign.Center，居中对齐显示。 |

## ListItemStyle10+枚举说明

支持设备PhonePC/2in1TabletTVWearable

List组件卡片样式枚举。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| NONE | 0 | 无样式。 |
| CARD | 1 | 显示默认卡片样式。 |

## SwipeActionState11+枚举说明

支持设备PhonePC/2in1TabletTVWearable

列表项滑动状态枚举。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| COLLAPSED | 0 | 收起状态，当ListItem向左或向右滑动（当列表方向为“垂直”时），  向上或向下滑动（当列表方向为“水平”时）时操作项处于隐藏状态。 |
| EXPANDED | 1 | 展开状态，当ListItem向左或向右滑动（当列表方向为“垂直”时），  向上或向下滑动（当列表方向为“水平”时）时操作项处于显示状态。  **说明：**  需要ListItem设置向左或向右滑动（当列表方向为“垂直”时），  向上或向下滑动（当列表方向为“水平”时）时显示的操作项。 |
| ACTIONING | 2 | 长距离状态，当ListItem进入长距删除区后删除ListItem的状态。  **说明：**  滑动后松手的位置超过或等于设置的距离阈值，并且设置的距离阈值有效时才能进入该状态。 |

## 事件

支持设备PhonePC/2in1TabletTVWearable

### onSelect8+

支持设备PhonePC/2in1TabletTVWearable

onSelect(event: (isSelected: boolean) => void)

ListItem元素被鼠标框选的状态改变时触发回调。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isSelected | boolean | 是 | 进入鼠标框选范围即被选中返回true， 移出鼠标框选范围即未被选中返回false。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（创建ListItem）

该示例实现了创建ListItem的基本用法。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. export class ListDataSource implements IDataSource {
3. private list: number[] = [];

5. constructor(list: number[]) {
6. this.list = list;
7. }

9. totalCount(): number {
10. return this.list.length;
11. }

13. getData(index: number): number {
14. return this.list[index];
15. }

17. registerDataChangeListener(listener: DataChangeListener): void {
18. }

20. unregisterDataChangeListener(listener: DataChangeListener): void {
21. }
22. }

24. @Entry
25. @Component
26. struct ListItemExample {
27. private arr: ListDataSource = new ListDataSource([0, 1, 2, 3, 4, 5, 6, 7, 8, 9]);

29. build() {
30. Column() {
31. List({ space: 20, initialIndex: 0 }) {
32. LazyForEach(this.arr, (item: number) => {
33. ListItem() {
34. Text('' + item)
35. .width('100%')
36. .height(100)
37. .fontSize(16)
38. .textAlign(TextAlign.Center)
39. .borderRadius(10)
40. .backgroundColor(0xFFFFFF)
41. }
42. }, (item: string) => item)
43. }.width('90%')
44. .scrollBar(BarState.Off)
45. }.width('100%').height('100%').backgroundColor(0xDCDCDC).padding({ top: 5 })
46. }
47. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163450.03335239180079413010659302926416:50001231000000:2800:0086B4E8D5DF64C2905A8409C643B0CCAB415EC8AFB3B8678167E69312D3BCB1.gif)

### 示例2（设置划出组件）

该示例展示了ListItem设置了swipeAction的横滑效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct ListItemExample2 {
5. @State arr: number[] = [0, 1, 2, 3, 4];
6. @State enterEndDeleteAreaString: string = 'not enterEndDeleteArea';
7. @State exitEndDeleteAreaString: string = 'not exitEndDeleteArea';
8. private scroller: ListScroller = new ListScroller();

10. @Builder itemEnd() {
11. Row() {
12. Button('Delete').margin('4vp')
13. Button('Set').margin('4vp').onClick(() => {
14. this.scroller.closeAllSwipeActions();
15. })
16. }.padding('4vp').justifyContent(FlexAlign.SpaceEvenly)
17. }

19. build() {
20. Column() {
21. List({ space: 10, scroller: this.scroller }) {
22. ForEach(this.arr, (item: number) => {
23. ListItem() {
24. Text('item' + item)
25. .width('100%')
26. .height(100)
27. .fontSize(16)
28. .textAlign(TextAlign.Center)
29. .borderRadius(10)
30. .backgroundColor(0xFFFFFF)
31. }
32. .transition({ type: TransitionType.Delete, opacity: 0 })
33. .swipeAction({
34. end: {
35. builder: () => { this.itemEnd() },
36. onAction: () => {
37. this.getUIContext()?.animateTo({ duration: 1000 }, () => {
38. let index = this.arr.indexOf(item);
39. this.arr.splice(index, 1);
40. });
41. },
42. actionAreaDistance: 56,
43. onEnterActionArea: () => {
44. this.enterEndDeleteAreaString = 'enterEndDeleteArea';
45. this.exitEndDeleteAreaString = 'not exitEndDeleteArea';
46. },
47. onExitActionArea: () => {
48. this.enterEndDeleteAreaString = 'not enterEndDeleteArea';
49. this.exitEndDeleteAreaString = 'exitEndDeleteArea';
50. }
51. }
52. })
53. }, (item: number) => item.toString())
54. }
55. Text(this.enterEndDeleteAreaString).fontSize(20)
56. Text(this.exitEndDeleteAreaString).fontSize(20)
57. }
58. .padding(10)
59. .backgroundColor(0xDCDCDC)
60. .width('100%')
61. .height('100%')
62. }
63. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163450.40573334699601626478830422780996:50001231000000:2800:15F4A5C0EEBAC08B1CDB2BB8080465CF31A17BE39FA9881E8909ECBAC546A670.gif)

### 示例3（设置卡片样式）

该示例展示了ListItem的卡片样式效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct ListItemExample3 {
5. build() {
6. Column() {
7. List({ space: '4vp', initialIndex: 0 }) {
8. ListItemGroup({ style: ListItemGroupStyle.CARD }) {
9. ForEach([ListItemStyle.CARD, ListItemStyle.CARD, ListItemStyle.NONE], (itemStyle: number, index?: number) => {
10. ListItem({ style: itemStyle }) {
11. Text('' + index)
12. .width('100%')
13. .textAlign(TextAlign.Center)
14. }
15. })
16. }

18. ForEach([ListItemStyle.CARD, ListItemStyle.CARD, ListItemStyle.NONE], (itemStyle: number, index?: number) => {
19. ListItem({ style: itemStyle }) {
20. Text('' + index)
21. .width('100%')
22. .textAlign(TextAlign.Center)
23. }
24. })
25. }
26. .width('100%')
27. .multiSelectable(true)
28. .backgroundColor(0xDCDCDC)
29. }
30. .width('100%')
31. .padding({ top: 5 })
32. }
33. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163450.04811140938532138713520626328506:50001231000000:2800:418CB567C0A7A4EB01BD490072D4BC02E496D3F20BFD61491FFEC8EBF8A829A9.jpeg)

### 示例4（通过ComponentContent设置划出组件）

该示例通过ComponentContent设置ListItem中的划出组件操作时显示的操作项。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { ComponentContent } from '@kit.ArkUI';

4. class BuilderParams {
5. text: string | Resource;
6. scroller: ListScroller;
7. constructor(text: string | Resource, scroller: ListScroller) {
8. this.text = text;
9. this.scroller = scroller;
10. }
11. }

13. @Builder
14. function itemBuilder(params: BuilderParams) {
15. Row() {
16. Button(params.text).margin('4vp')
17. Button('Set').margin('4vp').onClick(() => {
18. params.scroller.closeAllSwipeActions()
19. })
20. }.padding('4vp').justifyContent(FlexAlign.SpaceEvenly)
21. }
22. @Component
23. struct MyListItem {
24. scroller: ListScroller = new ListScroller();
25. @State arr: number[] = [0, 1, 2, 3, 4];
26. @State project ?: number = 0;
27. startBuilder ?: ComponentContent<BuilderParams> = undefined;
28. endBuilder ?: ComponentContent<BuilderParams> = undefined;

30. builderParam = new BuilderParams('delete', this.scroller);

32. aboutToAppear(): void {
33. this.startBuilder = new ComponentContent(this.getUIContext(), wrapBuilder(itemBuilder), this.builderParam);
34. this.endBuilder = new ComponentContent(this.getUIContext(), wrapBuilder(itemBuilder), this.builderParam);
35. }
36. GetStartBuilder() {
37. this.startBuilder?.update(new BuilderParams('StartDelete', this.scroller));
38. return this.startBuilder;
39. }
40. GetEndBuilder() {
41. this.endBuilder?.update(new BuilderParams('EndDelete', this.scroller));
42. return this.endBuilder;
43. }
44. build() {
45. ListItem() {
46. Text('item' + this.project)
47. .width('100%')
48. .height(100)
49. .fontSize(16)
50. .textAlign(TextAlign.Center)
51. .borderRadius(10)
52. .backgroundColor(0xFFFFFF)
53. }
54. .transition({ type: TransitionType.Delete, opacity: 0 })
55. .swipeAction({
56. end: {
57. builderComponent: this.GetEndBuilder(),
58. onAction: () => {
59. this.getUIContext()?.animateTo({ duration: 1000 }, () => {
60. let index = this.arr.indexOf(this.project);
61. this.arr.splice(index, 1);
62. });
63. },
64. actionAreaDistance: 56
65. },
66. start: {
67. builderComponent: this.GetStartBuilder(),
68. onAction: () => {
69. this.getUIContext()?.animateTo({ duration: 1000 }, () => {
70. let index = this.arr.indexOf(this.project);
71. this.arr.splice(index, 1);
72. });
73. },
74. actionAreaDistance: 56
75. }
76. })
77. .padding(5)
78. }
79. }

81. @Entry
82. @Component
83. struct ListItemExample {
84. @State arr: number[] = [0, 1, 2, 3, 4];
85. private scroller: ListScroller = new ListScroller();

87. build() {
88. Column() {
89. List({ space: 10, scroller: this.scroller }) {
90. ListItemGroup() {
91. ForEach(this.arr, (project: number) => {
92. MyListItem({ scroller: this.scroller, project: project, arr:this.arr })
93. }, (item: string) => item)
94. }
95. }
96. }
97. .padding(10)
98. .backgroundColor(0xDCDCDC)
99. .width('100%')
100. .height('100%')
101. }
102. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163450.78833016911591523436100684114916:50001231000000:2800:1F8DBA17E02BFCD70B39945A22D8758A55A1407F4688C61F6BF4274CBDEE0CF0.gif)
