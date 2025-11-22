---
title: '@ohos.arkui.shape (形状)-UI界面-ArkTS API-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-shape
generated: '2025-10-18 03:40:01'
---

在 clipShape 和 maskShape 接口中可以传入对应的形状。

说明

- 本模块首批接口从API version 12开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 示例效果请以真机运行为准，当前DevEco Studio预览器不支持。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { CircleShape, EllipseShape, PathShape, RectShape }
from "@kit.ArkUI";
```

## CircleShape

支持设备PhonePC/2in1TabletTVWearable

用于 clipShape 和 maskShape 接口的圆形形状。

继承自[BaseShape](js-apis-arkui-shape.md#baseshape)。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

### constructor

支持设备PhonePC/2in1TabletTVWearable

constructor(options?: ShapeSize)

创建CircleShape对象。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [ShapeSize](js-apis-arkui-shape.md#shapesize) | 否 | 形状的大小。 |

## EllipseShape

支持设备PhonePC/2in1TabletTVWearable

用于 clipShape 和 maskShape 接口的椭圆形状。

继承自[BaseShape](js-apis-arkui-shape.md#baseshape)。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

### constructor

支持设备PhonePC/2in1TabletTVWearable

constructor(options?: ShapeSize)

创建EllipseShape对象。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [ShapeSize](js-apis-arkui-shape.md#shapesize) | 否 | 形状的大小。 |

## PathShape

支持设备PhonePC/2in1TabletTVWearable

用于 clipShape 和 maskShape 接口的路径。

继承自[CommonShapeMethod](js-apis-arkui-shape.md#commonshapemethod)。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

### constructor

支持设备PhonePC/2in1TabletTVWearable

constructor(options?: PathShapeOptions)

创建PathShape对象。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [PathShapeOptions](js-apis-arkui-shape.md#pathshapeoptions) | 否 | 路径参数。 |

### commands

支持设备PhonePC/2in1TabletTVWearable

commands(commands: string): PathShape

设置路径的绘制指令。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| commands | string | 是 | 路径的绘制指令。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| PathShape | 返回PathShape对象。 |

## RectShape

支持设备PhonePC/2in1TabletTVWearable

用于 clipShape 和 maskShape 接口的矩形形状。

继承自[BaseShape](js-apis-arkui-shape.md#baseshape)。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

### constructor

支持设备PhonePC/2in1TabletTVWearable

constructor(options?: RectShapeOptions | RoundRectShapeOptions)

创建RectShape对象。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [RectShapeOptions](js-apis-arkui-shape.md#rectshapeoptions) | [RoundRectShapeOptions](js-apis-arkui-shape.md#roundrectshapeoptions) | 否 | 矩形形状参数。 |

### radiusWidth

支持设备PhonePC/2in1TabletTVWearable

radiusWidth(rWidth: number | string): RectShape

设置矩形形状圆角半径的宽度。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| rWidth | number | string | 是 | 矩形形状圆角半径的宽度。  类型为number时取值范围是[0, +∞)，string时是[Length](ts-types.md#length)。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| RectShape | 返回RectShape对象。 |

### radiusHeight

支持设备PhonePC/2in1TabletTVWearable

radiusHeight(rHeight: number | string): RectShape

设置矩形形状圆角半径的高度。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| rHeight | number | string | 是 | 矩形形状圆角半径的高度。  类型为number时取值范围是[0, +∞)，string时是[Length](ts-types.md#length)。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| RectShape | 返回RectShape对象。 |

### radius

支持设备PhonePC/2in1TabletTVWearable

radius(radius: number | string | Array<number | string>): RectShape

设置矩形形状的圆角半径。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| radius | number | string | Array<number | string> | 是 | 矩形形状的圆角半径。仅接受数组的前四个元素，分别为矩形左上，右上，左下，右下的圆角半径。  类型为number时取值范围是[0, +∞)，string时是[Length](ts-types.md#length)。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| RectShape | 返回RectShape对象。 |

## ShapeSize

支持设备PhonePC/2in1TabletTVWearable

形状的尺寸参数。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| width | number | string | 否 | 是 | 形状的宽度。  类型为number时取值范围是[0, +∞)，string时是[Length](ts-types.md#length)。 |
| height | number | string | 否 | 是 | 形状的高度。  类型为number时取值范围是[0, +∞)，string时是[Length](ts-types.md#length)。 |

## PathShapeOptions

支持设备PhonePC/2in1TabletTVWearable

PathShape 的构造函数参数。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| commands | string | 否 | 是 | 绘制路径的指令。更多说明请参考commands支持的[绘制命令](ts-drawing-components-path.md#commands)。 |

## RectShapeOptions

支持设备PhonePC/2in1TabletTVWearable

RectShape 的构造函数参数。

继承自[ShapeSize](js-apis-arkui-shape.md#shapesize)。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| radius | number | string | Array<number | string> | 否 | 是 | 矩形形状的圆角半径。  类型为number时取值范围是[0, +∞)，string时是[Length](ts-types.md#length)。 |

## RoundRectShapeOptions

支持设备PhonePC/2in1TabletTVWearable

RectShape 带有半径的构造函数参数。

继承自[ShapeSize](js-apis-arkui-shape.md#shapesize)。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| radiusWidth | number | string | 否 | 是 | 矩形形状圆角半径的宽度。  类型为number时取值范围是[0, +∞)，string时是[Length](ts-types.md#length)。 |
| radiusHeight | number | string | 否 | 是 | 矩形形状圆角半径的高度。  类型为number时取值范围是[0, +∞)，string时是[Length](ts-types.md#length)。 |

## BaseShape

支持设备PhonePC/2in1TabletTVWearable

继承自[CommonShapeMethod](js-apis-arkui-shape.md#commonshapemethod)。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

### width

支持设备PhonePC/2in1TabletTVWearable

width(width: Length): T

设置形状的宽度。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| width | [Length](ts-types.md#length) | 是 | 形状的宽度。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前对象。 |

### height

支持设备PhonePC/2in1TabletTVWearable

height(height: Length): T

设置形状的高度。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| height | [Length](ts-types.md#length) | 是 | 形状的高度。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前对象。 |

### size

支持设备PhonePC/2in1TabletTVWearable

size(size: SizeOptions): T

设置形状的大小。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| size | [SizeOptions](ts-types.md#sizeoptions) | 是 | 形状的大小。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前对象。 |

## CommonShapeMethod

支持设备PhonePC/2in1TabletTVWearable

常见的形状方法。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

### offset

支持设备PhonePC/2in1TabletTVWearable

offset(offset: Position): T

设置相对于组件布局位置的坐标偏移。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| offset | [Position](ts-types.md#position) | 是 | 相对于组件布局位置的坐标偏移。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前对象。 |

### fill

支持设备PhonePC/2in1TabletTVWearable

fill(color: ResourceColor): T

设置形状的填充区域的透明度，黑色表示完全透明，白色表示完全不透明。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| color | [ResourceColor](ts-types.md#resourcecolor) | 是 | 形状的填充区域的透明度，黑色表示完全透明，白色表示完全不透明。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前对象。 |

### position

支持设备PhonePC/2in1TabletTVWearable

position(position: Position): T

设置形状的位置。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| position | [Position](ts-types.md#position) | 是 | 设置形状的位置。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T | 返回当前对象。 |

## **示例**

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { CircleShape, EllipseShape, PathShape, RectShape } from "@kit.ArkUI";

3. @Entry
4. @Component
5. struct ShapeExample {
6. build() {
7. Column({ space: 15 }) {
8. Text('CircleShape, position').fontSize(20).width('75%').fontColor('#DCDCDC')
9. Image($r('app.media.startIcon'))
10. .clipShape(new CircleShape({ width: '280px', height: '280px' }).position({ x: '20px', y: '20px' }))
11. .width('500px').height('280px')

13. Text('EllipseShape, offset').fontSize(20).width('75%').fontColor('#DCDCDC')
14. Image($r('app.media.startIcon'))
15. .clipShape(new EllipseShape({ width: '350px', height: '280px' }).offset({ x: '10px', y: '10px' }))
16. .width('500px').height('280px')

18. Text('PathShape, fill').fontSize(20).width('75%').fontColor('#DCDCDC')
19. Image($r('app.media.startIcon'))
20. .maskShape(new PathShape().commands('M100 0 L200 240 L0 240 Z').fill(Color.Red))
21. .width('500px').height('280px')

23. Text('RectShape, width, height, fill').fontSize(20).width('75%').fontColor('#DCDCDC')
24. Image($r('app.media.startIcon'))
25. .maskShape(new RectShape().width('350px').height('280px').fill(Color.Red))
26. .width('500px').height('280px')
27. }
28. .width('100%')
29. .margin({ top: 15 })
30. }
31. }
```
