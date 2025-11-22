---
title: ListItemGroup-滚动与滑动-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-container-listitemgroup
generated: '2025-10-18 05:27:08'
---

该组件用来展示列表item分组，宽度默认充满[List](ts-container-list.md)组件，必须配合List组件来使用。

说明

- 该组件从API version 9开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
- 该组件的父组件只能是[List](ts-container-list.md)。
- ListItemGroup组件不支持设置[通用属性aspectRatio](ts-universal-attributes-layout-constraints.md#aspectratio)。
- 当ListItemGroup的父组件List的listDirection属性为Axis.Vertical时，设置[通用属性height](ts-universal-attributes-size.md#height)属性不生效。ListItemGroup的高度为header高度、footer高度和所有ListItem布局后总高度之和。
- 当父组件List的listDirection属性为Axis.Horizontal时，设置[通用属性width](ts-universal-attributes-size.md#width)属性不生效。ListItemGroup的宽度为header宽度、footer宽度和所有ListItem布局后总宽度之和。
- 当前ListItemGroup内部的ListItem组件不支持编辑、拖拽功能，即ListItem组件的editable属性不生效。
- ListItemGroup使用direction属性设置布局方向不生效，ListItemGroup组件布局方向跟随父容器List组件的布局方向。

## 子组件

支持设备PhonePC/2in1TabletTVWearable

包含[ListItem](ts-container-listitem.md)子组件。支持通过渲染控制类型（[if/else](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-ifelse)、[ForEach](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-foreach)、[LazyForEach](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-rendering-control-lazyforeach)和[Repeat](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-rendering-control-repeat)）动态生成子组件，更推荐使用LazyForEach或Repeat以优化性能。

## 接口

支持设备PhonePC/2in1TabletTVWearable

ListItemGroup(options?: ListItemGroupOptions)

创建ListItemGroup组件。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [ListItemGroupOptions](ts-container-listitemgroup.md#listitemgroupoptions对象说明) | 否 | 列表item分组组件参数。 |

## ListItemGroupOptions对象说明

支持设备PhonePC/2in1TabletTVWearable

ListItemGroup组件参数。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| header | [CustomBuilder](ts-types.md#custombuilder8) | 否 | 是 | 设置ListItemGroup头部组件。  **说明：**  可以放单个子组件或不放子组件。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| headerComponent13+ | [ComponentContent](js-apis-arkui-componentcontent.md) | 否 | 是 | 使用ComponentContent类型参数设置ListItemGroup头部组件。  **说明：**  可以放单个子组件或不放子组件。 该参数的优先级高于参数header。即同时设置header和headerComponent时，以headerComponent设置的值为准。  同一个headerComponent不推荐同时给不同的ListItemGroup使用，否则会导致显示问题。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |
| footer | [CustomBuilder](ts-types.md#custombuilder8) | 否 | 是 | 设置ListItemGroup尾部组件。  **说明：**  可以放单个子组件或不放子组件。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| footerComponent13+ | [ComponentContent](js-apis-arkui-componentcontent.md) | 否 | 是 | 使用ComponentContent类型参数设置ListItemGroup尾部组件。  **说明：**  可以放单个子组件或不放子组件。该参数的优先级高于参数footer。 即同时设置footer和footerComponent时，以footerComponent设置的值为准。  同一个footerComponent不推荐同时给不同的ListItemGroup使用，否则会导致显示问题。  **元服务API：** 从API version 13开始，该接口支持在元服务中使用。 |
| space | number | string | 否 | 是 | 列表项间距。只作用于ListItem与ListItem之间，不作用于header与ListItem、footer与ListItem之间。  默认值：0  单位：vp  **说明：**  设置为负数或者大于等于List内容区长度时，按默认值显示。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |
| style10+ | [ListItemGroupStyle](ts-container-listitemgroup.md#listitemgroupstyle10枚举说明) | 否 | 是 | 设置List组件卡片样式。  默认值：ListItemGroupStyle.NONE  设置为ListItemGroupStyle.NONE时无样式。  设置为ListItemGroupStyle.CARD时，建议配合[ListItem](ts-container-listitem.md)的ListItemStyle.CARD同时使用，显示默认卡片样式。  卡片样式下，ListItemGroup默认规格：左右外边距12vp，上下左右内边距4vp。  卡片样式下，为卡片内的列表选项提供了默认的focus、hover、press、selected和disable样式。  **说明：**  当设置为ListItemStyle.CARD时，List的listDirection属性值须为Axis.Vertical，如果设置为Axis.Horizontal，会导致显示混乱；List属性alignListItem默认为ListItemAlign.Center，居中对齐显示。  **元服务API：** 从API version 11开始，该接口支持在元服务中使用。 |

## 属性

支持设备PhonePC/2in1TabletTVWearable

### divider

支持设备PhonePC/2in1TabletTVWearable

divider(value: [ListDividerOptions](ts-container-list.md#listdivideroptions18对象说明) | null)

设置ListItem分割线样式，默认无分割线。

strokeWidth，startMargin和endMargin不支持设置百分比。

ListItem设置[多态样式](ts-universal-attributes-polymorphic-style.md)时，被按压的子组件上下的分割线不绘制。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ListDividerOptions](ts-container-list.md#listdivideroptions18对象说明) | null | 是 | ListItem分割线样式。  默认值：null |

### childrenMainSize12+

支持设备PhonePC/2in1TabletTVWearable

childrenMainSize(value: ChildrenMainSize)

设置ListItemGroup组件的子组件在主轴方向的大小信息。

**说明：**

- 必须同时给所在的List组件设置childrenMainSize属性才可以正常生效。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ChildrenMainSize](ts-container-scrollable-common.md#childrenmainsize12对象说明) | 是 | 该对象用来维护子组件在主轴方向的大小信息。 |

## ListItemGroupStyle10+枚举说明

支持设备PhonePC/2in1TabletTVWearable

List组件卡片样式枚举。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| NONE | 0 | 无样式。 |
| CARD | 1 | 显示默认卡片样式。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（设置吸顶/吸底）

该示例通过stick实现了Header吸顶和Footer吸底的效果。

ListDataSource实现了LazyForEach数据源接口[IDataSource](ts-rendering-control-lazyforeach.md#idatasource)，用于通过LazyForEach给List和ListItemGroup提供子组件。

收起

自动换行

深色代码主题

复制

```typescript
1. // ListDataSource.ets
2. export class TimeTableDataSource implements IDataSource {
3. private list: TimeTable[] = [];
4. private listeners: DataChangeListener[] = [];

6. constructor(list: TimeTable[]) {
7. this.list = list;
8. }

10. totalCount(): number {
11. return this.list.length;
12. }

14. getData(index: number): TimeTable {
15. return this.list[index];
16. }

18. registerDataChangeListener(listener: DataChangeListener): void {
19. if (this.listeners.indexOf(listener) < 0) {
20. this.listeners.push(listener);
21. }
22. }

24. unregisterDataChangeListener(listener: DataChangeListener): void {
25. const pos = this.listeners.indexOf(listener);
26. if (pos >= 0) {
27. this.listeners.splice(pos, 1);
28. }
29. }

31. // 通知控制器数据变化
32. notifyDataChange(index: number): void {
33. this.listeners.forEach(listener => {
34. listener.onDataChange(index);
35. });
36. }

38. // 修改第一个元素
39. public change1stItem(temp: TimeTable): void {
40. this.list[0] = temp;
41. this.notifyDataChange(0);
42. }
43. }

45. export class ProjectsDataSource implements IDataSource {
46. private list: string[] = [];

48. constructor(list: string[]) {
49. this.list = list;
50. }

52. totalCount(): number {
53. return this.list.length;
54. }

56. getData(index: number): string {
57. return this.list[index];
58. }

60. registerDataChangeListener(listener: DataChangeListener): void {
61. }

63. unregisterDataChangeListener(listener: DataChangeListener): void {
64. }
65. }

67. export interface TimeTable {
68. title: string;
69. projects: string[];
70. }
```

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { TimeTable, ProjectsDataSource, TimeTableDataSource } from './ListDataSource';
3. @Entry
4. @Component
5. struct ListItemGroupExample {
6. itemGroupArray: TimeTableDataSource = new TimeTableDataSource([]);

8. aboutToAppear(): void {
9. let timeTable: TimeTable[] = [
10. {
11. title: '星期一',
12. projects: ['语文', '数学', '英语']
13. },
14. {
15. title: '星期二',
16. projects: ['物理', '化学', '生物']
17. },
18. {
19. title: '星期三',
20. projects: ['历史', '地理', '政治']
21. },
22. {
23. title: '星期四',
24. projects: ['美术', '音乐', '体育']
25. }
26. ];
27. this.itemGroupArray = new TimeTableDataSource(timeTable);
28. }

30. @Builder
31. itemHead(text: string) {
32. Text(text)
33. .fontSize(20)
34. .backgroundColor(0xAABBCC)
35. .width('100%')
36. .padding(10)
37. }

39. @Builder
40. itemFoot(num: number) {
41. Text('共' + num + '节课')
42. .fontSize(16)
43. .backgroundColor(0xAABBCC)
44. .width('100%')
45. .padding(5)
46. }

48. build() {
49. Column() {
50. List({ space: 20 }) {
51. LazyForEach(this.itemGroupArray, (item: TimeTable) => {
52. ListItemGroup({ header: this.itemHead(item.title), footer: this.itemFoot(item.projects.length) }) {
53. LazyForEach(new ProjectsDataSource(item.projects), (project: string) => {
54. ListItem() {
55. Text(project)
56. .width('100%')
57. .height(100)
58. .fontSize(20)
59. .textAlign(TextAlign.Center)
60. .backgroundColor(0xFFFFFF)
61. }
62. }, (item: string) => item)
63. }
64. .divider({ strokeWidth: 1, color: Color.Blue }) // 每行之间的分界线
65. })
66. }
67. .width('90%')
68. .sticky(StickyStyle.Header | StickyStyle.Footer)
69. .scrollBar(BarState.Off)
70. }.width('100%').height('100%').backgroundColor(0xDCDCDC).padding({ top: 5 })
71. }
72. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163516.65851541813599867598438725442693:50001231000000:2800:5230F90C31AADA21E07A94C802F9F282EDD0BC3B38C8B6CD745A7C113B1239DD.gif)

### 示例2（设置卡片样式）

该示例展示了ListItemGroup的卡片样式效果。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct ListItemGroupExample2 {
5. private arr: ArrObject[] = [
6. {
7. style: ListItemGroupStyle.CARD,
8. itemStyles: [ListItemStyle.CARD, ListItemStyle.CARD, ListItemStyle.CARD]
9. },
10. {
11. style: ListItemGroupStyle.CARD,
12. itemStyles: [ListItemStyle.CARD, ListItemStyle.CARD, ListItemStyle.NONE]
13. },
14. {
15. style: ListItemGroupStyle.CARD,
16. itemStyles: [ListItemStyle.CARD, ListItemStyle.NONE, ListItemStyle.CARD]
17. },
18. {
19. style: ListItemGroupStyle.NONE,
20. itemStyles: [ListItemStyle.CARD, ListItemStyle.CARD, ListItemStyle.NONE]
21. }
22. ];

24. build() {
25. Column() {
26. List({ space: '4vp', initialIndex: 0 }) {
27. ForEach(this.arr, (item: ArrObject, index?: number) => {
28. ListItemGroup({ style: item.style }) {
29. ForEach(item.itemStyles, (itemStyle: number, itemIndex?: number) => {
30. ListItem({ style: itemStyle }) {
31. if (index != undefined && itemIndex != undefined) {
32. Text('第' + (index + 1) + '个Group中第' + (itemIndex + 1) + '个item')
33. .width('100%')
34. .textAlign(TextAlign.Center)
35. }
36. }
37. }, (item: string) => item)
38. }
39. })
40. }
41. .width('100%')
42. .multiSelectable(true)
43. .backgroundColor(0xDCDCDC)
44. }
45. .width('100%')
46. .padding({ top: 5 })
47. }
48. }

50. interface ArrObject {
51. style: number;
52. itemStyles: number[];
53. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163516.57389314529684798189854114573927:50001231000000:2800:66EF510570E41EBB9F88E6C49914FCC5D9D077AE5C47A9DA2934AFE3F280A627.jpeg)

### 示例3（设置Header/Footer）

该示例通过ComponentContent设置Header/Footer。

ListDataSource说明及完整代码参考[示例1设置吸顶/吸底](ts-container-list.md#示例1添加滚动事件)。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { ComponentContent } from '@kit.ArkUI';
3. import { TimeTable, ProjectsDataSource, TimeTableDataSource } from './ListDataSource';

5. class HeadBuilderParams {
6. text: string | Resource;
7. constructor(text: string | Resource) {
8. this.text = text;
9. }
10. }

12. class FootBuilderParams {
13. num: number | Resource;
14. constructor(num: number | Resource) {
15. this.num = num;
16. }
17. }

19. @Builder
20. function itemHead(params: HeadBuilderParams) {
21. Text(params.text)
22. .fontSize(20)
23. .height('48vp')
24. .width('100%')
25. .padding(10)
26. .backgroundColor($r('sys.color.background_tertiary'))
27. }

29. @Builder
30. function itemFoot(params: FootBuilderParams) {
31. Text('共' + params.num.toString() + '节课')
32. .fontSize(20)
33. .height('48vp')
34. .width('100%')
35. .padding(10)
36. .backgroundColor($r('sys.color.background_tertiary'))
37. }

39. @Component
40. struct MyItemGroup {
41. item: TimeTable = { title: '', projects: [] };
42. header?: ComponentContent<HeadBuilderParams> = undefined;
43. footer?: ComponentContent<FootBuilderParams> = undefined;
44. headerParam = new HeadBuilderParams(this.item.title);
45. footerParam = new FootBuilderParams(this.item.projects.length);
46. itemArr: ProjectsDataSource = new ProjectsDataSource([]);

48. aboutToAppear(): void {
49. this.header = new ComponentContent(this.getUIContext(), wrapBuilder(itemHead), this.headerParam);
50. this.footer = new ComponentContent(this.getUIContext(), wrapBuilder(itemFoot), this.footerParam);
51. this.itemArr = new ProjectsDataSource(this.item.projects);
52. }
53. GetHeader() {
54. this.header?.update(new HeadBuilderParams(this.item.title));
55. return this.header;
56. }

58. GetFooter() {
59. this.footer?.update(new FootBuilderParams(this.item.projects.length));
60. return this.footer;
61. }

63. build() {
64. ListItemGroup({
65. headerComponent: this.GetHeader(),
66. footerComponent: this.GetFooter()
67. }) {
68. LazyForEach(this.itemArr, (project: string) => {
69. ListItem() {
70. Text(project)
71. .width('100%')
72. .height(100)
73. .fontSize(20)
74. .textAlign(TextAlign.Center)
75. }
76. }, (item: string) => item)
77. }
78. .divider({ strokeWidth: 1, color: Color.Blue }) // 每行之间的分界线
79. }
80. }

82. @Entry
83. @Component
84. struct ListItemGroupExample {
85. itemGroupArray: TimeTableDataSource = new TimeTableDataSource([]);
86. aboutToAppear(): void {
87. let timeTable: TimeTable[] = [
88. {
89. title: '星期一',
90. projects: ['语文', '数学', '英语']
91. },
92. {
93. title: '星期二',
94. projects: ['物理', '化学', '生物']
95. },
96. {
97. title: '星期三',
98. projects: ['历史', '地理', '政治', '体育']
99. },
100. {
101. title: '星期四',
102. projects: ['美术', '音乐']
103. }
104. ];
105. this.itemGroupArray = new TimeTableDataSource(timeTable);
106. }

108. build() {
109. Column() {
110. Button('update').width(100).height(50).onClick(() => {
111. this.itemGroupArray.change1stItem({
112. title: '更新后的星期一',
113. projects: ['语文', '物理', '历史', '美术']
114. });
115. })
116. List({ space: 20 }) {
117. LazyForEach(this.itemGroupArray, (item: TimeTable) => {
118. MyItemGroup({ item: item })
119. }, (item: TimeTable) => item.title) // LazyForEach依赖键值判断是否刷新子组件
120. }
121. .layoutWeight(1)
122. .sticky(StickyStyle.Header | StickyStyle.Footer)
123. .scrollBar(BarState.Off)
124. }
125. .backgroundColor($r('sys.color.background_primary'))
126. }
127. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163516.31714754916958128957041840847904:50001231000000:2800:0732767506DB4FA32D12C1E8D72710FD1274BC0167248AA70EC6F398F30203F1.gif)
