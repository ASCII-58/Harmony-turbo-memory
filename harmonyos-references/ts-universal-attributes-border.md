---
title: 边框设置-布局与边框-通用属性-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-universal-attributes-border
generated: '2025-10-18 04:43:29'
---

设置组件边框样式。

说明

从API version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## border

支持设备PhonePC/2in1TabletTVWearable

border(value: BorderOptions): T

设置边框样式。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [BorderOptions](ts-types.md#borderoptions) | 是 | 统一边框样式设置接口。  **说明：**  边框宽度默认值为0，即不显示边框。  从API version 9开始，父节点的border显示在子节点内容之上。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

说明

color、radius缺省时，为了保证[borderColor](ts-universal-attributes-border.md#bordercolor)、[borderRadius](ts-universal-attributes-border.md#borderradius)生效，需要将[borderColor](ts-universal-attributes-border.md#bordercolor)、[borderRadius](ts-universal-attributes-border.md#borderradius)设置在[border](ts-universal-attributes-border.md#border)后。

## borderStyle

支持设备PhonePC/2in1TabletTVWearable

borderStyle(value: BorderStyle | EdgeStyles): T

设置元素的边框线条样式。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [BorderStyle](ts-appendix-enums.md#borderstyle) | [EdgeStyles](ts-types.md#edgestyles9)9+ | 是 | 设置元素的边框样式。  默认值：BorderStyle.Solid |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## borderWidth

支持设备PhonePC/2in1TabletTVWearable

borderWidth(value: Length | EdgeWidths | LocalizedEdgeWidths): T

设置边框的宽度。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Length](ts-types.md#length) | [EdgeWidths](ts-types.md#edgewidths9)9+ | [LocalizedEdgeWidths](ts-types.md#localizededgewidths12)12+ | 是 | 设置元素的边框宽度，不支持百分比。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## borderColor

支持设备PhonePC/2in1TabletTVWearable

borderColor(value: ResourceColor | EdgeColors | LocalizedEdgeColors): T

设置边框的颜色。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ResourceColor](ts-types.md#resourcecolor) | [EdgeColors](ts-types.md#edgecolors9)9+ | [LocalizedEdgeColors](ts-types.md#localizededgecolors12)12+ | 是 | 设置元素的边框颜色。  默认值：Color.Black |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## borderRadius

支持设备PhonePC/2in1TabletTVWearable

borderRadius(value: Length | BorderRadiuses | LocalizedBorderRadiuses): T

设置边框的圆角半径。圆角大小受组件尺寸限制，最大值为组件宽或高的一半。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [Length](ts-types.md#length) | [BorderRadiuses](ts-types.md#borderradiuses9)9+ | [LocalizedBorderRadiuses](ts-types.md#localizedborderradiuses12)12+ | 是 | 设置元素的边框圆角半径，支持百分比，百分比依据组件宽度，最大值为组件宽或高的一半。设置圆角后，可搭配[.clip属性](ts-universal-attributes-sharp-clipping.md#clip12)进行裁剪，避免子组件超出组件自身。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前组件。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（基本样式用法）

设置边框的宽度、颜色、圆角半径以及点、线样式。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct BorderExample {
5. build() {
6. Column() {
7. Flex({ justifyContent: FlexAlign.SpaceAround, alignItems: ItemAlign.Center }) {
8. // 线段
9. Text('dashed')
10. .borderStyle(BorderStyle.Dashed).borderWidth(5).borderColor(0xAFEEEE).borderRadius(10)
11. .width(120).height(120).textAlign(TextAlign.Center).fontSize(16)
12. // 点线
13. Text('dotted')
14. .border({ width: 5, color: 0x317AF7, radius: 10, style: BorderStyle.Dotted })
15. .width(120).height(120).textAlign(TextAlign.Center).fontSize(16)
16. }.width('100%').height(150)

18. Text('.border')
19. .fontSize(50)
20. .width(300)
21. .height(300)
22. .border({
23. width: { left: 3, right: 6, top: 10, bottom: 15 },
24. color: { left: '#e3bbbb', right: Color.Blue, top: Color.Red, bottom: Color.Green },
25. radius: { topLeft: 10, topRight: 20, bottomLeft: 40, bottomRight: 80 },
26. style: {
27. left: BorderStyle.Dotted,
28. right: BorderStyle.Dotted,
29. top: BorderStyle.Solid,
30. bottom: BorderStyle.Dashed
31. }
32. }).textAlign(TextAlign.Center)
33. }
34. }
35. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163913.16487000197521550063155734292642:50001231000000:2800:AE4AFEE62F2EE82D5492578579D25A035CAED58CF07F3E533FD3F91D265BD39B.gif)

### 示例2（边框宽度类型和边框颜色）

border属性的width、radius、color属性值使用LocalizedEdgeWidths类型和LocalizedEdgeColors类型。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { LengthMetrics } from '@kit.ArkUI';
3. @Entry
4. @Component
5. struct BorderExample {
6. build() {
7. Column() {
8. Flex({ justifyContent: FlexAlign.SpaceAround, alignItems: ItemAlign.Center }) {
9. // 线段
10. Text('dashed')
11. .borderStyle(BorderStyle.Dashed)
12. .borderWidth(5)
13. .borderColor(0xAFEEEE)
14. .borderRadius(10)
15. .width(120)
16. .height(120)
17. .textAlign(TextAlign.Center)
18. .fontSize(16)
19. // 点线
20. Text('dotted')
21. .border({ width: 5, color: 0x317AF7, radius: 10, style: BorderStyle.Dotted })
22. .width(120)
23. .height(120)
24. .textAlign(TextAlign.Center)
25. .fontSize(16)
26. }.width('100%').height(150)

28. Text('.border')
29. .fontSize(50)
30. .width(300)
31. .height(300)
32. .border({
33. width: {
34. start: LengthMetrics.vp(3),
35. end: LengthMetrics.vp(6),
36. top: LengthMetrics.vp(10),
37. bottom: LengthMetrics.vp(15)
38. },
39. color: { start: '#e3bbbb', end: Color.Blue, top: Color.Red, bottom: Color.Green },
40. radius: {
41. topStart: LengthMetrics.vp(10),
42. topEnd: LengthMetrics.vp(20),
43. bottomStart: LengthMetrics.vp(40),
44. bottomEnd: LengthMetrics.vp(80)
45. },
46. style: {
47. left: BorderStyle.Dotted,
48. right: BorderStyle.Dotted,
49. top: BorderStyle.Solid,
50. bottom: BorderStyle.Dashed
51. }
52. })
53. .textAlign(TextAlign.Center)
54. }
55. }
56. }
```

从左至右显示语言示例图

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163913.25862104356578205637859260820602:50001231000000:2800:196154A87F94E26D28A2195EB82B5601C9EDD4346FECB5BFBFBF3EE4DBE26370.png)

从右至左显示语言示例图

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163913.69795983810386897948215405395412:50001231000000:2800:24AA3059A62C3AAB2499D2CC8EA2702844EF9734124BE5EEC3CD0D1CA7346FA0.png)
