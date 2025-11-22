---
title: SubHeaderV2-系统预置UI组件库-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-arkui-advanced-subheaderv2
generated: '2025-10-18 07:07:47'
---

子标题，用于列表项顶部，将该组列表划分为一个区块，子标题名称用来概括该区块内容。也可以用于内容项顶部，子标题名称用来概括该区块内容。

该组件基于[状态管理V2](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-state-management-overview#状态管理v2)实现，相较于[状态管理V1](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-state-management-overview#状态管理v1)，状态管理V2增强了对数据对象的深度观察与管理能力，不再局限于组件层级。借助状态管理V2，开发者可以通过该组件更灵活地控制子标题的数据和状态，实现更高效的用户界面刷新。

说明

- 该组件从API version 18开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { SubHeaderV2 }
from '@kit.ArkUI';
```

## 子组件

支持设备PhonePC/2in1TabletTVWearable

无

## 属性

支持设备PhonePC/2in1TabletTVWearable

不支持[通用属性](ts-component-general-attributes.md)。

## SubHeaderV2

支持设备PhonePC/2in1TabletTVWearable

SubHeaderV2({

icon?: SubHeaderV2IconType,

title?: SubHeaderV2Title,

select?: SubHeaderV2Select,

operationType?: SubHeaderV2OperationType,

operationItems?: SubHeaderV2OperationItem[],

titleBuild?: SubHeaderV2TitleBuilder;

})

子标题，用于列表项顶部，将该组列表划分为一个区块，子标题名称用来概括该区块内容。也可以用于内容项顶部，子标题名称用来概括该区块内容。

**装饰器类型：** @ComponentV2

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 必填 | 装饰器类型 | 说明 |
| --- | --- | --- | --- | --- |
| icon | [SubHeaderV2IconType](ohos-arkui-advanced-subheaderv2.md#subheaderv2icontype) | 否 | @Param | 图标设置项。  默认值：undefined |
| title | [SubHeaderV2Title](ohos-arkui-advanced-subheaderv2.md#subheaderv2title) | 否 | @Param | 标题设置项。  默认值：undefined |
| select | [SubHeaderV2Select](ohos-arkui-advanced-subheaderv2.md#subheaderv2select) | 否 | @Param | select内容以及事件。  默认值：undefined |
| operationType | [SubHeaderV2OperationType](ohos-arkui-advanced-subheaderv2.md#subheaderv2operationtype) | 否 | @Param | 操作区元素样式。  默认值：OperationType.BUTTON |
| operationItems | [SubHeaderV2OperationItem](ohos-arkui-advanced-subheaderv2.md#subheaderv2operationitem)[] | 否 | @Param | 操作区的设置项。  默认值：undefined |
| titleBuilder | [SubHeaderV2TitleBuilder](ohos-arkui-advanced-subheaderv2.md#subheaderv2titlebuilder) | 否 | @BuilderParam | 自定义标题区内容。  默认值：() => void |

## SubHeaderV2IconType

支持设备PhonePC/2in1TabletTVWearable

type SubHeaderV2IconType = ResourceStr | SymbolGlyphModifier

图标内容的联合类型。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 类型 | 说明 |
| --- | --- |
| [ResourceStr](ts-types.md#resourcestr) | 资源类型，用于定义普通图标。 |
| [SymbolGlyphModifier](universal-attributes-attribute-symbolglyphmodifier.md#symbolglyphmodifier) | Symbol类型，用于定义Symbol图标。 |

## SubHeaderV2Title

支持设备PhonePC/2in1TabletTVWearable

标题设置项

**装饰器类型：** @ObservedV2

### 属性

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| primaryTitle | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 标题内容。  默认值：undefined  装饰器类型：@Trace |
| secondaryTitle | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 副标题内容。  默认值：undefined  装饰器类型：@Trace |
| primaryTitleModifier | [TextModifier](ts-universal-attributes-attribute-modifier.md#自定义modifier) | 否 | 是 | 设置标题文本属性，如设置标题颜色、字体大小、字重等。  默认值：undefined  装饰器类型：@Trace |
| secondaryTitleModifier | [TextModifier](ts-universal-attributes-attribute-modifier.md#自定义modifier) | 否 | 是 | 设置副标题文本属性，如设置副标题颜色、字体大小、字重等。  默认值：undefined  装饰器类型：@Trace |

### constructor

支持设备PhonePC/2in1TabletTVWearable

constructor(options: SubHeaderV2TitleOptions)

标题内容信息SubHeaderV2Title构造函数。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [SubHeaderV2TitleOptions](ohos-arkui-advanced-subheaderv2.md#subheaderv2titleoptions) | 是 | 标题内容信息。 |

## SubHeaderV2TitleOptions

支持设备PhonePC/2in1TabletTVWearable

用于构建SubHeaderV2Title对象。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| primaryTitle | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 标题内容。  默认值：undefined |
| secondaryTitle | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 副标题内容。  默认值：undefined |
| primaryTitleModifier | [TextModifier](ts-universal-attributes-attribute-modifier.md#自定义modifier) | 否 | 是 | 设置标题文本属性，如设置副标题颜色、字体大小、字重等。  默认值：undefined |
| secondaryTitleModifier | [TextModifier](ts-universal-attributes-attribute-modifier.md#自定义modifier) | 否 | 是 | 设置副标题文本属性，如设置标题颜色、字体大小、字重等。  默认值：undefined |

## SubHeaderV2Select

支持设备PhonePC/2in1TabletTVWearable

select内容以及事件。

**装饰器类型：** @ObservedV2

### 属性

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| options | [SelectOption](ts-basic-components-select.md#selectoption对象说明)[] | 否 | 否 | 下拉选项内容。  装饰器类型：@Trace |
| selectedIndex | number | 否 | 是 | 设置下拉菜单初始选项的索引。  第一项的索引为0。  当不设置selected属性时，  默认选择值为-1，菜单项不选中。  装饰器类型：@Trace |
| selectedContent | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 设置下拉按钮本身的文本内容。默认值：'' 。从API version 20开始，支持Resource类型。  装饰器类型：@Trace |
| onSelect | [SubHeaderV2SelectOnSelect](ohos-arkui-advanced-subheaderv2.md#subheaderv2selectonselect) | 否 | 是 | 下拉菜单选中某一项的回调。  默认值：undefined  装饰器类型：@Trace |
| defaultFocus | boolean | 否 | 是 | 下拉按钮是否为默认焦点。  true：下拉按钮是默认焦点。  false：下拉按钮不是默认焦点。  默认值：false  装饰器类型：@Trace |

### constructor

支持设备PhonePC/2in1TabletTVWearable

constructor(options: SubHeaderV2SelectOptions)

select内容以及事件构造函数。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [SubHeaderV2SelectOptions](ohos-arkui-advanced-subheaderv2.md#subheaderv2selectoptions) | 是 | 下拉选项信息。 |

## SubHeaderV2SelectOptions

支持设备PhonePC/2in1TabletTVWearable

用于构建SubHeaderV2Select对象。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| options | [SelectOption](ts-basic-components-select.md#selectoption对象说明)[] | 否 | 否 | 下拉选项内容。 |
| selectedIndex | number | 否 | 是 | 设置下拉菜单初始选项的索引。  第一项的索引为0。  当不设置selected属性时，  默认选择值为-1，菜单项不选中。 |
| selectedContent | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 设置下拉按钮本身的文本内容。默认值：''。从API version 20开始，支持Resource类型。 |
| onSelect | [SubHeaderV2SelectOnSelect](ohos-arkui-advanced-subheaderv2.md#subheaderv2selectonselect) | 否 | 是 | 下拉菜单选中某一项的回调。  默认值：undefined |
| defaultFocus | boolean | 否 | 是 | 下拉按钮是否为默认焦点。  true：下拉按钮是默认焦点。  false：下拉按钮不是默认焦点。  默认值：false |

## SubHeaderV2SelectOnSelect

支持设备PhonePC/2in1TabletTVWearable

type SubHeaderV2SelectOnSelect = (selectedIndex: number, selectedContent?: string) => void

下拉菜单选中某一项的回调类型。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| selectedIndex | number | 是 | 下拉菜单选中某一项的回调类型。表示选中项的索引。 |
| selectedContent | string | 否 | 下拉菜单选中某一项的回调类型。表示选中项的值。 |

## SubHeaderV2OperationType

支持设备PhonePC/2in1TabletTVWearable

操作区元素样式。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 值 | 说明 |
| --- | --- | --- |
| TEXT_ARROW | 0 | 文本按钮（带右箭头）。 |
| BUTTON | 1 | 文本按钮（不带右箭头）。 |
| ICON_GROUP | 2 | 图标按钮（最多支持配置三张图标）。 |
| LOADING | 3 | 加载动画。 |

## SubHeaderV2OperationItemType

支持设备PhonePC/2in1TabletTVWearable

type SubHeaderV2OperationItemType = ResourceStr | SymbolGlyphModifier

操作区元素内容的联合类型。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 类型 | 说明 |
| --- | --- |
| [ResourceStr](ts-types.md#resourcestr) | 字符串类型用于定义文本显示或普通图标；资源类型，用于定义普通图标。 |
| [SymbolGlyphModifier](universal-attributes-attribute-symbolglyphmodifier.md#symbolglyphmodifier) | Symbol类型，用于定义Symbol图标。 |

## SubHeaderV2OperationItem

支持设备PhonePC/2in1TabletTVWearable

操作区的设置项。

**装饰器类型：** @ObservedV2

### 属性

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| content | [SubHeaderV2OperationItemType](ohos-arkui-advanced-subheaderv2.md#subheaderv2operationitemtype) | 否 | 否 | 操作区元素内容。  装饰器类型：@Trace |
| action | [SubHeaderV2OperationItemAction](ohos-arkui-advanced-subheaderv2.md#subheaderv2operationitemaction) | 否 | 是 | 操作区事件。默认值：() => void。  装饰器类型：@Trace |
| accessibilityText | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 子标题右侧icon图标无障碍描述。  默认值：undefined  装饰器类型：@Trace |
| accessibilityLevel | string | 否 | 是 | 子标题右侧icon图标无障碍重要性。  支持的值为：  "auto"：当前子标题右侧icon图标由无障碍分组服务和ArkUl进行综合判断是否可被无障碍辅助服务所识别。  "yes"：当前子标题右侧icon图标可被无障碍辅助服务所识别。  "no"：当前子标题右侧icon图标不可被无障碍辅助服务所识别。  "no-hide-descendants"：当前子标题右侧icon图标及其所有子组件不可被无障碍辅助服务所识别。  默认值: “yes”。  装饰器类型：@Trace |
| accessibilityDescription | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 子标题右侧icon图标无障碍说明，用于为用户进一步说明当前组件。  默认值：“单指双击即可执行”。  装饰器类型：@Trace |
| defaultFocus | boolean | 否 | 是 | 子标题右侧按钮是否为默认焦点。  true：子标题右侧按钮是默认焦点。  false：子标题右侧按钮不是默认焦点。  默认值：false  装饰器类型：@Trace |

### constructor

支持设备PhonePC/2in1TabletTVWearable

constructor(options: SubHeaderV2OperationItemOptions)

下拉选项信息SubHeaderV2OperationItem的构造函数。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [SubHeaderV2OperationItemOptions](ohos-arkui-advanced-subheaderv2.md#subheaderv2operationitemoptions) | 是 | 下拉选项信息。 |

## SubHeaderV2OperationItemAction

支持设备PhonePC/2in1TabletTVWearable

type SubHeaderV2OperationItemAction = () => void

操作区的设置项的回调事件类型。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

## SubHeaderV2OperationItemOptions

支持设备PhonePC/2in1TabletTVWearable

用于构建SubHeaderV2OperationItem对象。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| content | [SubHeaderV2OperationItemType](ohos-arkui-advanced-subheaderv2.md#subheaderv2operationitemtype) | 否 | 否 | 文本内容。 |
| action | [SubHeaderV2OperationItemAction](ohos-arkui-advanced-subheaderv2.md#subheaderv2operationitemaction) | 否 | 是 | 选项操作事件。默认值：() => void。 |
| accessibilityText | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 子标题右侧icon图标无障碍描述。  默认值：undefined |
| accessibilityLevel | string | 否 | 是 | 子标题右侧icon图标无障碍重要性。  支持的值为：  "auto"：当前子标题右侧icon图标由无障碍分组服务和ArkUl进行综合判断是否可被无障碍辅助服务所识别。  "yes"：当前子标题右侧icon图标可被无障碍辅助服务所识别。  "no"：当前子标题右侧icon图标不可被无障碍辅助服务所识别。  "no-hide-descendants"：当前子标题右侧icon图标及其所有子组件不可被无障碍辅助服务所识别。  默认值: “yes”。 |
| accessibilityDescription | [ResourceStr](ts-types.md#resourcestr) | 否 | 是 | 子标题右侧icon图标无障碍说明，用于为用户进一步说明当前组件。  默认值：“单指双击即可执行”。 |
| defaultFocus | boolean | 否 | 是 | 子标题右侧按钮是否为默认焦点。  true：子标题右侧按钮是默认焦点。  false：子标题右侧按钮不是默认焦点。  默认值：false |

## SubHeaderV2TitleBuilder

支持设备PhonePC/2in1TabletTVWearable

type SubHeaderV2TitleBuilder= () => void

自定义标题区内容的回调事件类型。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**设备行为差异：** 该接口在Wearable设备上使用时，应用程序运行异常，异常信息中提示接口未定义，在其他设备中可正常调用。

## 事件

支持设备PhonePC/2in1TabletTVWearable

不支持[通用事件](ts-component-general-events.md)。

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（效率型子标题）

该示例主要演示子标题左侧为icon、secondaryTitle，右侧operationType为按钮类型。

收起

自动换行

深色代码主题

复制

```typescript
1. import {
2. SubHeaderV2OperationType,
3. SubHeaderV2,
4. SubHeaderV2Title,
5. SubHeaderV2OperationItem,
6. Prompt,
7. TextModifier
8. } from '@kit.ArkUI';

10. @Entry
11. @ComponentV2
12. struct SubHeaderExample {
13. @Local selectText: string = "TTTTT"
14. @Local selectIndex: number = 2
15. @Local flag: boolean = true;
16. @Local index: number = 1;
17. @Local primaryTitle: ResourceStr = '一级标题';
18. @Local secondaryTitle: ResourceStr = '二级标题';
19. @Local subHeaderIcon: Resource = $r('sys.media.ohos_ic_public_email');
20. @Local title: SubHeaderV2Title = new SubHeaderV2Title({ primaryTitle: '一级标题' });
21. @Local primaryModifier: TextModifier = new TextModifier().fontColor(Color.Red);
22. @Local secondaryModifier: TextModifier = new TextModifier().fontColor(Color.Red);
23. @Local subHeaderOperationType: SubHeaderV2OperationType = SubHeaderV2OperationType.BUTTON;
24. @Local operationItems: SubHeaderV2OperationItem[] = [];

26. aboutToAppear(): void {
27. this.title = new SubHeaderV2Title({
28. primaryTitle: this.primaryTitle,
29. secondaryTitle: this.secondaryTitle,
30. });
31. this.operationItems = [new SubHeaderV2OperationItem({
32. content: '操作',
33. action: () => {
34. Prompt.showToast({ message: 'demo2' })
35. }
36. })]
37. }

39. build() {
40. Column() {
41. Column() {
42. SubHeaderV2({
43. icon: this.subHeaderIcon,
44. title: this.title,
45. operationType: this.subHeaderOperationType,
46. operationItems: this.operationItems
47. });
48. }
49. }
50. }
51. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163746.09679865125307516019155892171884:50001231000000:2800:5E32330250A1899F69DACB6CE7068A060903AE13B11242FD7C1783081B9D1726.png)

### 示例2（双行文本内容型子标题）

该示例主要演示子标题左侧为primaryTitle、secondaryTitle，右侧operationType类型为TEXT_ARROW。

收起

自动换行

深色代码主题

复制

```typescript
1. import {
2. SubHeaderV2OperationType,
3. SubHeaderV2,
4. SubHeaderV2Title,
5. SubHeaderV2OperationItem,
6. Prompt,
7. TextModifier
8. } from '@kit.ArkUI';

10. @Entry
11. @ComponentV2
12. struct SubHeaderExample {
13. @Local title: SubHeaderV2Title = new SubHeaderV2Title({ primaryTitle: '一级标题', secondaryTitle: '二级标题' });
14. @Local primaryModifier: TextModifier = new TextModifier().fontColor(Color.Red);
15. @Local secondaryModifier: TextModifier = new TextModifier().fontColor(Color.Red);
16. @Local subHeaderOperationType: SubHeaderV2OperationType = SubHeaderV2OperationType.TEXT_ARROW;
17. @Local operationItems: SubHeaderV2OperationItem[] = [];

19. aboutToAppear(): void {
20. this.title = new SubHeaderV2Title({
21. primaryTitle: '一级标题',
22. secondaryTitle: '二级标题'
23. });
24. this.operationItems = [new SubHeaderV2OperationItem({
25. content: '更多',
26. action: () => {
27. Prompt.showToast({ message: 'demo2' })
28. }
29. })]
30. }

32. build() {
33. Column() {
34. Column() {
35. SubHeaderV2({
36. title: this.title,
37. operationType: this.subHeaderOperationType,
38. operationItems: this.operationItems
39. });
40. }
41. }
42. }
43. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163746.63030271836783076266452738188744:50001231000000:2800:F1F657B31633B24256FAEBC9B386551A2DBA29D54BE50D27492CBC298890E49D.png)

### 示例3（spinner型内容型子标题）

该示例主要演示子标题左侧为select，右侧operationType类型为ICON_GROUP。

收起

自动换行

深色代码主题

复制

```typescript
1. import {
2. SubHeaderV2,
3. SubHeaderV2OperationType,
4. SubHeaderV2OperationItem,
5. SubHeaderV2Title,
6. SubHeaderV2Select,
7. Prompt
8. } from '@kit.ArkUI';

10. @Entry
11. @ComponentV2
12. struct SubHeaderExample {
13. @Local selectedValue: string = 'aaa';
14. @Local selectedIndex: number = 0;
15. @Local title: SubHeaderV2Title = new SubHeaderV2Title({ primaryTitle: '一级标题', secondaryTitle: '二级标题' });
16. @Local operationItems: SubHeaderV2OperationItem[] = [];
17. @Local select: SubHeaderV2Select =
18. new SubHeaderV2Select({ options: [{ value: 'aaa' }, { value: 'bbb' }, { value: 'ccc' }] });

20. aboutToAppear(): void {

22. this.title = new SubHeaderV2Title({
23. primaryTitle: '一级标题',
24. secondaryTitle: '二级标题'
25. });

27. this.selectedValue = 'selectDemo';
28. this.select = new SubHeaderV2Select({
29. options: [{ value: 'aaa' }, { value: 'bbb' }, { value: 'ccc' }],
30. selectedContent: this.selectedValue,
31. selectedIndex: this.selectedIndex,
32. onSelect: (index: number, value?: string) => {
33. Prompt.showToast({ message: 'selectDemo' })
34. }
35. })

37. this.operationItems = [
38. new SubHeaderV2OperationItem({
39. content: $r('sys.media.ohos_ic_public_email'),
40. action: () => {
41. Prompt.showToast({ message: 'demo' })
42. }
43. }),
44. new SubHeaderV2OperationItem({
45. content: $r('sys.media.ohos_ic_public_email'),
46. action: () => {
47. Prompt.showToast({ message: 'demo' })
48. }
49. }),
50. new SubHeaderV2OperationItem({
51. content: $r('sys.media.ohos_ic_public_email'),
52. action: () => {
53. Prompt.showToast({ message: 'demo' })
54. }
55. })]
56. }

58. build() {
59. Column() {
60. Column() {
61. SubHeaderV2({
62. select: this.select,
63. operationType: SubHeaderV2OperationType.ICON_GROUP,
64. operationItems: this.operationItems
65. })
66. }
67. }
68. }
69. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163746.84914656901099823561287515734012:50001231000000:2800:0C78092B1F5A1F36118D17850D2BF709CE3AAED44D396314B58451CFF444BD89.png)

### 示例4（设置左侧symbol图标）

该示例主要演示子标题左侧icon设置symbol图标。

收起

自动换行

深色代码主题

复制

```typescript
1. import {
2. SubHeaderV2,
3. SubHeaderV2OperationType,
4. SubHeaderV2OperationItem,
5. SubHeaderV2Title,
6. Prompt,
7. SymbolGlyphModifier
8. } from '@kit.ArkUI';

10. @Entry
11. @ComponentV2
12. struct SubHeaderExample {
13. @Local icon: SymbolGlyphModifier = new SymbolGlyphModifier($r('sys.symbol.ohos_wifi'));

15. aboutToAppear(): void {
16. this.icon = new SymbolGlyphModifier($r('sys.symbol.ohos_wifi')).fontSize(24);
17. this.icon.effectStrategy(SymbolEffectStrategy.HIERARCHICAL)
18. }

20. build() {
21. Column() {
22. SubHeaderV2({
23. icon: this.icon,
24. title: new SubHeaderV2Title({ secondaryTitle: '标题' }),
25. operationType: SubHeaderV2OperationType.BUTTON,
26. operationItems: [new SubHeaderV2OperationItem({
27. content: '操作',
28. action: () => {
29. Prompt.showToast({ message: 'demo' })
30. }
31. })]
32. })
33. }
34. }
35. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163746.44739028009932531572666818989139:50001231000000:2800:CFF20575639851455E52D30AEFDF3A5881E27C6F150B9F9BA30E9E1C5C27385B.gif)

### 示例5（设置右侧symbol图标）

该示例主要演示子标题operationType设置为OperationType.ICON_GROUP，operationItem的value设置为symbol图标。

收起

自动换行

深色代码主题

复制

```typescript
1. import {
2. SubHeaderV2,
3. SubHeaderV2OperationType,
4. SubHeaderV2OperationItem,
5. SubHeaderV2Title,
6. SubHeaderV2Select,
7. Prompt,
8. SymbolGlyphModifier
9. } from '@kit.ArkUI';

11. @Entry
12. @ComponentV2
13. struct SubHeaderExample {
14. @Local icon: SymbolGlyphModifier = new SymbolGlyphModifier($r('sys.symbol.ohos_wifi'));
15. @Local selectedValue: string = 'aaa';
16. @Local selectedIndex: number = 2;
17. @Local title: SubHeaderV2Title = new SubHeaderV2Title({ primaryTitle: '一级标题', secondaryTitle: '二级标题' });
18. @Local operationItem: SubHeaderV2OperationItem[] = [];
19. @Local select: SubHeaderV2Select =
20. new SubHeaderV2Select({ options: [{ value: 'aaa' }, { value: 'bbb' }, { value: 'ccc' }] });

22. aboutToAppear(): void {
23. this.icon = new SymbolGlyphModifier($r('sys.symbol.ohos_wifi'));
24. this.icon.effectStrategy(SymbolEffectStrategy.HIERARCHICAL);

26. this.selectedValue = 'selectDemo';
27. this.selectedIndex = 2;
28. this.title = new SubHeaderV2Title({
29. primaryTitle: '一级标题',
30. secondaryTitle: '二级标题'
31. });
32. this.select = new SubHeaderV2Select({
33. options: [{ value: 'aaa' }, { value: 'bbb' }, { value: 'ccc' }],
34. selectedContent: this.selectedValue,
35. selectedIndex: this.selectedIndex,
36. onSelect: (index: number, value?: string) => {
37. Prompt.showToast({ message: 'demo' })
38. }
39. })

41. this.operationItem = [
42. new SubHeaderV2OperationItem({
43. content: new SymbolGlyphModifier($r('sys.symbol.ohos_lungs')).fontWeight(FontWeight.Lighter),
44. action: () => {
45. Prompt.showToast({ message: 'demo1' })
46. }
47. }),
48. new SubHeaderV2OperationItem({
49. content: new SymbolGlyphModifier($r('sys.symbol.ohos_lungs'))
50. .renderingStrategy(SymbolRenderingStrategy.MULTIPLE_COLOR)
51. .fontColor([Color.Blue, Color.Grey, Color.Green])
52. ,
53. action: () => {
54. Prompt.showToast({ message: 'demo2' })
55. }
56. }),
57. new SubHeaderV2OperationItem({
58. content: new SymbolGlyphModifier($r('sys.symbol.ohos_lungs'))
59. .renderingStrategy(SymbolRenderingStrategy.MULTIPLE_OPACITY)
60. .fontColor([Color.Blue, Color.Grey, Color.Green])
61. ,
62. action: () => {
63. Prompt.showToast({ message: 'demo3' })
64. }
65. })]
66. }

68. build() {
69. Column() {
70. SubHeaderV2({
71. select: this.select,
72. operationType: SubHeaderV2OperationType.ICON_GROUP,
73. operationItems: this.operationItem
74. })
75. }
76. }
77. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163746.25115522803927563544406653960339:50001231000000:2800:E5E91B75B9E23530EE45F2FA902998BADF63E5179EF37772A0581A10BEC0E93A.png)

### 示例6（自定义标题内容）

该示例主要演示SubHeaderV2设置titleBuilder自定义标题内容的效果。

收起

自动换行

深色代码主题

复制

```typescript
1. import {
2. SubHeaderV2,
3. SubHeaderV2OperationType,
4. SubHeaderV2OperationItem,
5. SubHeaderV2Title,
6. Prompt
7. } from '@kit.ArkUI';

9. @Entry
10. @ComponentV2
11. struct SubHeaderExample {
12. @Local title: SubHeaderV2Title = new SubHeaderV2Title({ primaryTitle: '一级标题' });
13. @Local operationItem: SubHeaderV2OperationItem[] = [];

15. aboutToAppear(): void {
16. this.title = new SubHeaderV2Title({
17. primaryTitle: '一级标题',
18. secondaryTitle: '二级标题'
19. });
20. this.operationItem = [new SubHeaderV2OperationItem({
21. content: '更多信息',
22. action: () => {
23. Prompt.showToast({ message: 'demo' })
24. }
25. })]
26. }

28. @Builder
29. TitleBuilder(): void {
30. Text('自定义标题')
31. .fontSize(24)
32. .fontColor(Color.Blue)
33. .fontWeight(FontWeight.Bold)
34. }

36. build() {
37. Column() {
38. SubHeaderV2({
39. titleBuilder: () => {
40. this.TitleBuilder();
41. },
42. title: this.title,

44. operationType: SubHeaderV2OperationType.TEXT_ARROW,
45. operationItems: this.operationItem
46. })
47. }
48. }
49. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163746.96374940039769095093737551983219:50001231000000:2800:C62531D9243E8F2598336FE35583C7C0D32603CF29D651544CFB5EA5BD27B592.png)

### 示例7（自定义标题样式）

该示例主要演示SubHeaderV2设置标题和副标题字体样式。

收起

自动换行

深色代码主题

复制

```typescript
1. import {
2. SubHeaderV2,
3. SubHeaderV2OperationType,
4. SubHeaderV2OperationItem,
5. SubHeaderV2Title,
6. Prompt,
7. TextModifier
8. } from '@kit.ArkUI';

10. @Entry
11. @ComponentV2
12. struct SubHeaderExample {
13. @Local primaryModifier: TextModifier = new TextModifier().fontColor(Color.Blue);
14. @Local secondaryModifier: TextModifier = new TextModifier().fontColor(Color.Blue);
15. @Local title: SubHeaderV2Title = new SubHeaderV2Title({ primaryTitle: '一级标题' });
16. @Local operationItems4: SubHeaderV2OperationItem[] = [];

18. aboutToAppear(): void {
19. this.title = new SubHeaderV2Title({
20. primaryTitle: '一级标题',
21. primaryTitleModifier: this.primaryModifier,
22. secondaryTitle: '二级标题',
23. secondaryTitleModifier: this.secondaryModifier
24. });
25. this.operationItems4 = [new SubHeaderV2OperationItem({
26. content: '更多信息',
27. action: () => {
28. Prompt.showToast({ message: 'demo' })
29. }
30. })]
31. }

33. build() {
34. Column() {
35. SubHeaderV2({
36. title: this.title,
37. operationType: SubHeaderV2OperationType.TEXT_ARROW,
38. operationItems: this.operationItems4
39. })
40. }
41. }
42. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163746.05593032091722387688316340807440:50001231000000:2800:6A2F10D3B6FA99CCC5C44C1D88112AB4BB0E209834582FBBBD5C710D330C6590.png)

### 示例8（右侧按钮自定义播报）

该示例通过设置SubHeaderV2的右侧按钮属性accessibilityText、accessibilityDescription、accessibilityLevel自定义屏幕朗读播报文本。

收起

自动换行

深色代码主题

复制

```typescript
1. import {
2. SubHeaderV2OperationType,
3. SubHeaderV2,
4. SubHeaderV2Title,
5. SubHeaderV2OperationItem,
6. SubHeaderV2IconType,
7. SubHeaderV2Select,
8. Prompt
9. } from '@kit.ArkUI';

11. @Entry
12. @ComponentV2
13. struct SubHeaderExample {
14. @Local index: number = 1;
15. @Local primaryTitle: ResourceStr = '一级标题';
16. @Local secondaryTitle: ResourceStr = '二级标题';
17. @Local subHeaderIcon: SubHeaderV2IconType | undefined = $r('sys.media.ohos_ic_public_email');
18. @Local title: SubHeaderV2Title = new SubHeaderV2Title({ primaryTitle: '一级标题' });
19. @Local title2: SubHeaderV2Title = new SubHeaderV2Title({ primaryTitle: '一级标题', secondaryTitle: '二级标题' });
20. @Local subHeaderOperationType: SubHeaderV2OperationType = SubHeaderV2OperationType.BUTTON;
21. @Local subHeaderOperationType2: SubHeaderV2OperationType = SubHeaderV2OperationType.TEXT_ARROW;
22. @Local subHeaderOperationType3: SubHeaderV2OperationType = SubHeaderV2OperationType.ICON_GROUP;
23. @Local operationItems: SubHeaderV2OperationItem[] = [];
24. @Local selectedValue: string | undefined = 'selectDemo';
25. @Local selectedIndex: number = 0;
26. @Local select: SubHeaderV2Select =
27. new SubHeaderV2Select({ options: [{ value: 'aaa' }, { value: 'bbb' }, { value: 'ccc' }] });

29. aboutToAppear(): void {
30. this.select = new SubHeaderV2Select({ options: [] });
31. this.title = new SubHeaderV2Title({
32. primaryTitle: this.primaryTitle,
33. secondaryTitle: this.secondaryTitle,
34. });
35. this.operationItems = [new SubHeaderV2OperationItem({
36. content: '操作',
37. action: () => {
38. Prompt.showToast({ message: 'demo2' })
39. }
40. })]
41. }

43. build() {
44. Column() {
45. Column() {
46. SubHeaderV2({
47. icon: this.subHeaderIcon,
48. title: this.title,
49. select: this.select,
50. operationType: this.subHeaderOperationType,
51. operationItems: this.operationItems
52. });
53. Divider().color('grey').width('100%').height('2vp')
54. SubHeaderV2({
55. title: this.title2,
56. select: this.select,
57. operationType: this.subHeaderOperationType2,
58. operationItems: this.operationItems
59. });
60. Divider().color('grey').width('100%').height('2vp')
61. SubHeaderV2({
62. select: new SubHeaderV2Select({
63. options: [{ value: 'aaa' }, { value: 'bbb' }, { value: 'ccc' }],
64. selectedIndex: this.selectedIndex,
65. selectedContent: this.selectedValue,
66. onSelect: (index: number, value?: string) => {
67. this.selectedIndex = index;
68. this.selectedValue = value;
69. Prompt.showToast({ message: this.selectedValue })
70. }
71. }),
72. operationType: this.subHeaderOperationType3,
73. operationItems: [new SubHeaderV2OperationItem({
74. content: $r('sys.media.ohos_ic_public_email'),
75. accessibilityText: '图标1',
76. accessibilityLevel: 'yes',
77. }), new SubHeaderV2OperationItem({
78. content: $r('sys.media.ohos_ic_public_email'),
79. accessibilityText: '图标2',
80. accessibilityLevel: 'no',
81. }), new SubHeaderV2OperationItem({
82. content: $r('sys.media.ohos_ic_public_email'),
83. accessibilityText: '图标3',
84. accessibilityDescription: '点击操作图标3',
85. })]
86. });
87. }
88. Divider().color('grey').width('100%').height('2vp')
89. }
90. }
91. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163746.70409798196072367864973534973598:50001231000000:2800:51E2022549BC842BDCBB6FD2755BA21E5DF6E8BC0031EDDBFCABC379E414141E.png)

### 示例9（右侧按钮自定义播报）

该示例通过设置SubHeaderV2的右侧按钮属性accessibilityText、accessibilityDescription、accessibilityLevel自定义屏幕朗读播报文本。

收起

自动换行

深色代码主题

复制

```typescript
1. import {
2. SubHeaderV2OperationType,
3. SubHeaderV2,
4. SubHeaderV2Title,
5. SubHeaderV2OperationItem,
6. Prompt,
7. TextModifier
8. } from '@kit.ArkUI';

10. @Entry
11. @ComponentV2
12. struct SubHeaderExample {
13. @Local selectText: string = "TTTTT"
14. @Local selectIndex: number = 2
15. @Local flag: boolean = true;
16. @Local index: number = 1;
17. @Local primaryTitle: ResourceStr = '一级标题';
18. @Local secondaryTitle: ResourceStr = '二级标题';
19. @Local subHeaderIcon: Resource = $r('sys.media.ohos_ic_public_email');
20. @Local title: SubHeaderV2Title = new SubHeaderV2Title({ primaryTitle: '一级标题' });
21. @Local primaryModifier: TextModifier = new TextModifier().fontColor(Color.Red);
22. @Local secondaryModifier: TextModifier = new TextModifier().fontColor(Color.Red);
23. @Local subHeaderOperationType: SubHeaderV2OperationType = SubHeaderV2OperationType.BUTTON;
24. @Local operationItems: SubHeaderV2OperationItem[] = [];

26. aboutToAppear(): void {
27. this.title = new SubHeaderV2Title({
28. secondaryTitle: this.secondaryTitle,
29. });
30. this.operationItems = [new SubHeaderV2OperationItem({
31. content: '操作',
32. defaultFocus: true,
33. action: () => {
34. Prompt.showToast({ message: 'demo2' })
35. }
36. })]
37. }

39. build() {
40. Column() {
41. Column() {
42. SubHeaderV2({
43. icon: this.subHeaderIcon,
44. title: this.title,
45. operationType: this.subHeaderOperationType,
46. operationItems: this.operationItems
47. });
48. }
49. }
50. }
51. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163746.00352834433604002267221970448864:50001231000000:2800:90A11A07981F25142400DCAA33BDF84AC919738150DF038485397A04E592AFDE.png)
