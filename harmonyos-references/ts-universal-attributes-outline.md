---
title: 外描边设置-视效与模糊-通用属性-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-outline
generated: '2025-10-18 04:48:56'
---

设置组件外描边（outline）样式。外描边绘制在组件的外侧，不影响布局，不会占用组件本身大小。

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163913.80224848216607899779408075173090:50001231000000:2800:FA50065E70E51A70F37F47A8F6B2E191CA50D1A3756283D2B304F243398FB852.png)

说明

从API version 11开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## outline

支持设备PhonePC/2in1TabletTVWearable

outline(value: OutlineOptions): T

统一外描边样式设置接口。

**卡片能力：** 从API version 11开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [OutlineOptions](ts-types.md#outlineoptions11对象说明) | 是 | 外描边样式。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## outline18+

支持设备PhonePC/2in1TabletTVWearable

outline(options: Optional<OutlineOptions>): T

统一外描边样式设置接口。与[outline](ts-universal-attributes-outline.md#outline)相比，options参数新增了对undefined类型的支持。

**卡片能力：** 从API version 18开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | Optional<[OutlineOptions](ts-types.md#outlineoptions11对象说明)> | 是 | 外描边样式。  当options的值为undefined时，恢复为无外边框效果。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## OutlineStyle11+枚举说明

支持设备PhonePC/2in1TabletTVWearable

外描边样式。

**卡片能力：** 从API version 11开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 值 | 说明 |
| --- | --- | --- |
| SOLID | 0 | 显示为一条实线。 |
| DASHED | 1 | 显示为一系列短的方形虚线。 |
| DOTTED | 2 | 显示为一系列圆点，圆点半径为outlineWidth的一半。 |

## outlineStyle

支持设备PhonePC/2in1TabletTVWearable

outlineStyle(value: OutlineStyle | EdgeOutlineStyles): T

设置元素的外描边样式。

**卡片能力：** 从API version 11开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [OutlineStyle](ts-universal-attributes-outline.md#outlinestyle11枚举说明) | [EdgeOutlineStyles](ts-types.md#edgeoutlinestyles11对象说明) | 是 | 设置元素的外描边样式。  默认值：OutlineStyle.SOLID |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## outlineStyle18+

支持设备PhonePC/2in1TabletTVWearable

outlineStyle(style: Optional<OutlineStyle | EdgeOutlineStyles>): T

设置元素的外描边样式。与[outlineStyle](ts-universal-attributes-outline.md#outlinestyle)相比，style参数新增了对undefined类型的支持。

**卡片能力：** 从API version 18开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| style | Optional<[OutlineStyle](ts-universal-attributes-outline.md#outlinestyle11枚举说明) | [EdgeOutlineStyles](ts-types.md#edgeoutlinestyles11对象说明)> | 是 | 设置元素的外描边样式。  默认值：OutlineStyle.SOLID  当style的值为undefined时，恢复为无外描边样式的效果。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## outlineWidth

支持设备PhonePC/2in1TabletTVWearable

outlineWidth(value: Dimension | EdgeOutlineWidths): T

设置元素的外描边宽度。

**卡片能力：** 从API version 11开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Dimension](ts-types.md#dimension10) | [EdgeOutlineWidths](ts-types.md#edgeoutlinewidths11对象说明) | 是 | 设置元素的外描边宽度，不支持百分比。  默认值：0。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## outlineWidth18+

支持设备PhonePC/2in1TabletTVWearable

outlineWidth(width: Optional<Dimension | EdgeOutlineWidths>): T

设置元素的外描边宽度。与[outlineWidth](ts-universal-attributes-outline.md#outlinewidth)相比，width参数新增了对undefined类型的支持。

**卡片能力：** 从API version 18开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| width | Optional<[Dimension](ts-types.md#dimension10) | [EdgeOutlineWidths](ts-types.md#edgeoutlinewidths11对象说明)> | 是 | 设置元素的外描边宽度，不支持百分比。  默认值：0。  当width的值为undefined时，恢复为无外描边宽度的效果。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## outlineColor

支持设备PhonePC/2in1TabletTVWearable

outlineColor(value: ResourceColor | EdgeColors | LocalizedEdgeColors): T

设置元素的外描边颜色。

**卡片能力：** 从API version 11开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ResourceColor](ts-types.md#resourcecolor) | [EdgeColors](ts-types.md#edgecolors9) | [LocalizedEdgeColors](ts-types.md#localizededgecolors12)12+ | 是 | 设置元素的外描边颜色。  默认值：Color.Black |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## outlineColor18+

支持设备PhonePC/2in1TabletTVWearable

outlineColor(color: Optional<ResourceColor | EdgeColors | LocalizedEdgeColors>): T

设置元素的外描边颜色。与[outlineColor](ts-universal-attributes-outline.md#outlinecolor)相比，color参数新增了对undefined类型的支持。

**卡片能力：** 从API version 18开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| color | Optional<[ResourceColor](ts-types.md#resourcecolor) | [EdgeColors](ts-types.md#edgecolors9) | [LocalizedEdgeColors](ts-types.md#localizededgecolors12)> | 是 | 设置元素的外描边颜色。  默认值：Color.Black  当color的值为undefined时，恢复为描边颜色为Color.Black的效果。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## outlineRadius

支持设备PhonePC/2in1TabletTVWearable

outlineRadius(value: Dimension | OutlineRadiuses): T

设置元素的外描边圆角半径。

**卡片能力：** 从API version 11开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Dimension](ts-types.md#dimension10) | [OutlineRadiuses](ts-types.md#outlineradiuses11对象说明) | 是 | 设置元素的外描边圆角半径，不支持百分比。  默认值：0。  最大生效值：组件width/2 + outlineWidth或组件height/2 + outlineWidth。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## outlineRadius18+

支持设备PhonePC/2in1TabletTVWearable

outlineRadius(radius: Optional<Dimension | OutlineRadiuses>): T

设置元素的外描边圆角半径。与[outlineRadius](ts-universal-attributes-outline.md#outlineradius)相比，radius参数新增了对undefined类型的支持。

**卡片能力：** 从API version 18开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| radius | Optional<[Dimension](ts-types.md#dimension10) | [OutlineRadiuses](ts-types.md#outlineradiuses11对象说明)> | 是 | 设置元素的外描边圆角半径，不支持百分比。  默认值：0。  最大生效值：组件width/2 + outlineWidth或组件height/2 + outlineWidth。  当radius的值为undefined时，恢复为外描边圆角半径为0的效果。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（使用外描边属性）

该示例主要演示如何通过outline来实现组件外描边。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct OutlineExample {
5. build() {
6. Column() {
7. Flex({ justifyContent: FlexAlign.SpaceAround, alignItems: ItemAlign.Center }) {
8. // 线段
9. Text('DASHED')
10. .backgroundColor(Color.Pink)
11. .outlineStyle(OutlineStyle.DASHED).outlineWidth(5).outlineColor(0xAFEEEE).outlineRadius(10)
12. .width(120).height(120).textAlign(TextAlign.Center).fontSize(16)
13. // 点线
14. Text('DOTTED')
15. .backgroundColor(Color.Pink)
16. .outline({ width: 5, color: 0x317AF7, radius: 10, style: OutlineStyle.DOTTED })
17. .width(120).height(120).textAlign(TextAlign.Center).fontSize(16)
18. }.width('100%').height(150)

20. Text('.outline')
21. .backgroundColor(Color.Pink)
22. .fontSize(50)
23. .width(300)
24. .height(300)
25. .outline({
26. width: { left: 3, right: 6, top: 10, bottom: 15 },
27. color: { left: '#e3bbbb', right: Color.Blue, top: Color.Red, bottom: Color.Green },
28. radius: { topLeft: 10, topRight: 20, bottomLeft: 40, bottomRight: 80 },
29. style: {
30. left: OutlineStyle.DOTTED,
31. right: OutlineStyle.DOTTED,
32. top: OutlineStyle.SOLID,
33. bottom: OutlineStyle.DASHED
34. }
35. }).textAlign(TextAlign.Center)
36. }
37. }
38. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163913.73137462361401395885008640915316:50001231000000:2800:20B824C4B728B4A062C88B699E4670F1E7DE12774991FCBF9F50CAA7513BF268.png)

### 示例2（使用LocalizedEdgeColors类型）

该示例将outline属性中的color属性值设置为LocalizedEdgeColors类型。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets

3. @Entry
4. @Component
5. struct OutlineExample {
6. build() {
7. Column() {
8. Flex({ justifyContent: FlexAlign.SpaceAround, alignItems: ItemAlign.Center }) {
9. // 线段
10. Text('DASHED')
11. .backgroundColor(Color.Pink)
12. .outlineStyle(OutlineStyle.DASHED).outlineWidth(5).outlineColor(0xAFEEEE).outlineRadius(10)
13. .width(120).height(120).textAlign(TextAlign.Center).fontSize(16)
14. // 点线
15. Text('DOTTED')
16. .backgroundColor(Color.Pink)
17. .outline({ width: 5, color: 0x317AF7, radius: 10, style: OutlineStyle.DOTTED })
18. .width(120).height(120).textAlign(TextAlign.Center).fontSize(16)
19. }.width('100%').height(150)

21. Text('.outline')
22. .backgroundColor(Color.Pink)
23. .fontSize(50)
24. .width(300)
25. .height(300)
26. .outline({
27. width: { left: 3, right: 6, top: 10, bottom: 15 },
28. color: { start: '#e3bbbb', end: Color.Blue, top: Color.Red, bottom: Color.Green },
29. radius: { topLeft: 10, topRight: 20, bottomLeft: 40, bottomRight: 80 },
30. style: {
31. left: OutlineStyle.DOTTED,
32. right: OutlineStyle.DOTTED,
33. top: OutlineStyle.SOLID,
34. bottom: OutlineStyle.DASHED
35. }
36. }).textAlign(TextAlign.Center)
37. }
38. }
39. }
```

从左至右显示语言示例图

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163913.43364246228058875090261734505838:50001231000000:2800:B08B12DC652A69597479360C31AB6E2110BC377E2C332094435C882E47353F93.png)

从右至左显示语言示例图

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163913.17509474725519090918831244687248:50001231000000:2800:B89CF0DE62645A9EB6DCAF9A3E47E2091C0FC6F969805D01004883ACAF5938B0.png)
