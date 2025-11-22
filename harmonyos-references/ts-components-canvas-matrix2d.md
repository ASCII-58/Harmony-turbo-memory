---
title: Matrix2D-画布绘制-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-components-canvas-matrix2d
generated: '2025-10-18 06:15:20'
---

矩阵对象，可以对矩阵进行缩放、旋转和平移等变换。

说明

从 API version 8 开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## 构造函数

支持设备PhonePC/2in1TabletTVWearable

### constructor10+

支持设备PhonePC/2in1TabletTVWearable

constructor()

构造二维变换矩阵对象，默认值是属性全为0的矩阵。

**卡片能力：** 从API version 10开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

### constructor12+

支持设备PhonePC/2in1TabletTVWearable

constructor(unit: LengthMetricsUnit)

构造二维变换矩阵对象，默认值是属性全为0的矩阵，支持配置Matrix2D对象的单位模式。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| unit | [LengthMetricsUnit](js-apis-arkui-graphics.md#lengthmetricsunit12) | 是 | 用来配置Matrix2D对象的单位模式，配置后无法动态更改，配置方法同[CanvasRenderingContext2D](ts-canvasrenderingcontext2d.md)。  异常值NaN和Infinity按默认值处理。  默认值：DEFAULT |

## 属性

支持设备PhonePC/2in1TabletTVWearable

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| scaleX | number | 否 | 是 | 水平缩放系数，取值范围无限制。  异常值undefined按无效值处理，NaN和Infinity会导致Matrix2D异常。 |
| scaleY | number | 否 | 是 | 垂直缩放系数，取值范围无限制。  异常值undefined按无效值处理，NaN和Infinity会导致Matrix2D异常。 |
| rotateX | number | 否 | 是 | 水平倾斜系数，取值范围无限制。  异常值undefined按无效值处理，NaN和Infinity会导致Matrix2D异常。 |
| rotateY | number | 否 | 是 | 垂直倾斜系数，取值范围无限制。  异常值undefined按无效值处理，NaN和Infinity会导致Matrix2D异常。 |
| translateX | number | 否 | 是 | 水平平移距离，取值范围无限制。  异常值undefined按无效值处理，NaN和Infinity会导致Matrix2D异常。  默认单位：vp |
| translateY | number | 否 | 是 | 垂直平移距离，取值范围无限制。  异常值undefined按无效值处理，NaN和Infinity会导致Matrix2D异常。  默认单位：vp |

说明

可使用[px2vp](ts-pixel-units.md#像素单位转换)接口进行单位转换。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct Parameter {
5. private settings: RenderingContextSettings = new RenderingContextSettings(true);
6. private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
7. private matrix: Matrix2D = new Matrix2D();

9. build() {
10. Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
11. Canvas(this.context)
12. .width('240vp')
13. .height('180vp')
14. .backgroundColor('#ffff00')
15. .onReady(() => {
16. this.context.fillRect(100, 20, 50, 50)
17. this.matrix.scaleX = 1
18. this.matrix.scaleY = 1
19. this.matrix.rotateX = -0.5
20. this.matrix.rotateY = 0.5
21. this.matrix.translateX = 10
22. this.matrix.translateY = 10
23. this.context.setTransform(this.matrix)
24. this.context.fillRect(100, 20, 50, 50)
25. })
26. }
27. .width('100%')
28. .height('100%')
29. }
30. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163639.53172637553016329833637974132967:50001231000000:2800:2D5E8FB9056D0272BBFE2794C2D3F40D6E51841FBA83036F24C2C8B626772220.png)

## 方法

支持设备PhonePC/2in1TabletTVWearable

### identity

支持设备PhonePC/2in1TabletTVWearable

identity(): Matrix2D

创建单位矩阵。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Matrix2D | 单位矩阵。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct Identity {
5. private settings: RenderingContextSettings = new RenderingContextSettings(true);
6. private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
7. private matrix: Matrix2D = new Matrix2D();

9. build() {
10. Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
11. Canvas(this.context)
12. .width('240vp')
13. .height('180vp')
14. .backgroundColor('#ffff00')
15. .onReady(() => {
16. this.context.fillRect(100, 20, 50, 50)
17. this.matrix = this.matrix.identity()
18. this.context.setTransform(this.matrix)
19. this.context.fillRect(100, 100, 50, 50)
20. })
21. }
22. .width('100%')
23. .height('100%')
24. }
25. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163639.77702810024327316891213576817532:50001231000000:2800:3D32A69DE7BF181687C549E4D8501B324FECECD4A1F88AE25A42E8785AD3277F.png)

### invert

支持设备PhonePC/2in1TabletTVWearable

invert(): Matrix2D

获取当前矩阵的逆矩阵。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Matrix2D | 逆矩阵结果。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct Invert {
5. private settings: RenderingContextSettings = new RenderingContextSettings(true);
6. private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
7. private matrix: Matrix2D = new Matrix2D();

9. build() {
10. Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
11. Canvas(this.context)
12. .width('240vp')
13. .height('180vp')
14. .backgroundColor('#ffff00')
15. .onReady(() => {
16. this.context.fillRect(100, 110, 50, 50)
17. this.matrix.scaleX = 1
18. this.matrix.scaleY = 1
19. this.matrix.rotateX = -0.5
20. this.matrix.rotateY = 0.5
21. this.matrix.translateX = 10
22. this.matrix.translateY = 10
23. this.matrix.invert()
24. this.context.setTransform(this.matrix)
25. this.context.fillRect(100, 110, 50, 50)
26. })
27. }
28. .width('100%')
29. .height('100%')
30. }
31. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163639.46568426721237229329765601182485:50001231000000:2800:889BE1D75B327FD1776D4EC029B1E7AF9811C2762F3DA48C4EAA28B6D9058D3C.png)

### multiply(deprecated)

multiply(other?: Matrix2D): Matrix2D

当前矩阵与目标矩阵相乘。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。该接口为空接口。

该接口从API version 10开始废弃，且无实际绘制效果，故不提供示例。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| other | Matrix2D | 否 | 目标矩阵。  异常值undefined和null按无效值处理。  默认值：null |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Matrix2D | 相乘结果矩阵。 |

### rotate(deprecated)

rotate(rx?: number, ry?: number): Matrix2D

对当前矩阵进行旋转运算。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。该接口为空接口。

该接口从API version 10开始废弃，推荐使用[rotate](ts-components-canvas-matrix2d.md#rotate10)。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| rx | number | 否 | 旋转点的水平方向坐标，取值范围无限制。  异常值undefined和null按无效值处理，NaN和Infinity会导致Matrix2D异常。  默认单位：vp |
| ry | number | 否 | 旋转点的垂直方向坐标，取值范围无限制。  异常值undefined和null按无效值处理，NaN和Infinity会导致Matrix2D异常。  默认单位：vp |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Matrix2D | 旋转后结果矩阵对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct Rotate {
5. private settings: RenderingContextSettings = new RenderingContextSettings(true);
6. private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
7. private matrix: Matrix2D = new Matrix2D();

9. build() {
10. Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
11. Canvas(this.context)
12. .width('240vp')
13. .height('180vp')
14. .backgroundColor('#ffff00')
15. .onReady(() => {
16. this.context.fillRect(50, 110, 50, 50)
17. this.matrix.scaleX = 1
18. this.matrix.scaleY = 1
19. this.matrix.rotateX = -0.5
20. this.matrix.rotateY = 0.5
21. this.matrix.translateX = 10
22. this.matrix.translateY = 10
23. this.matrix.rotate(5, 5)
24. this.context.setTransform(this.matrix)
25. this.context.fillRect(50, 110, 50, 50)
26. })
27. }
28. .width('100%')
29. .height('100%')
30. }
31. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163639.77731378316434532231756980772261:50001231000000:2800:CECB65BF5616183333056D6929C0C7504D22CF932BDE01B6EFB2CCC7DBDA313C.png)

### rotate10+

支持设备PhonePC/2in1TabletTVWearable

rotate(degree: number, rx?: number, ry?: number): Matrix2D

以旋转点为中心，对当前矩阵进行右乘旋转运算。

**卡片能力：** 从API version 10开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| degree | number | 是 | 旋转角度，取值范围无限制。顺时针方向为正角度，可以通过 degree \* Math.PI / 180 将角度转换为弧度值。  异常值undefined和null按无效值处理，NaN和Infinity会导致Matrix2D异常。  默认单位：弧度 |
| rx | number | 否 | 旋转点的水平方向坐标，取值范围无限制。  默认单位：vp  异常值undefined和null按无效值处理，NaN和Infinity会导致Matrix2D异常。  默认值：0 |
| ry | number | 否 | 旋转点的垂直方向坐标，取值范围无限制。  默认单位：vp  异常值undefined和null按无效值处理，NaN和Infinity会导致Matrix2D异常。  默认值：0 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Matrix2D | 旋转后结果矩阵对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct Rotate {
5. private settings: RenderingContextSettings = new RenderingContextSettings(true);
6. private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
7. private matrix: Matrix2D = new Matrix2D();

9. build() {
10. Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
11. Canvas(this.context)
12. .width('240vp')
13. .height('180vp')
14. .backgroundColor('#ffff00')
15. .onReady(() => {
16. this.context.fillRect(60, 80, 50, 50)
17. this.matrix.scaleX = 1
18. this.matrix.scaleY = 1
19. this.matrix.rotateX = -0.5
20. this.matrix.rotateY = 0.5
21. this.matrix.translateX = 10
22. this.matrix.translateY = 10
23. this.matrix.rotate(-60 * Math.PI / 180, 5, 5)
24. this.context.setTransform(this.matrix)
25. this.context.fillRect(60, 80, 50, 50)
26. })
27. }
28. .width('100%')
29. .height('100%')
30. }
31. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163639.37042299390966266872216221298348:50001231000000:2800:ED724F02DFE38D5C945DD147A76C0623943798D7FA263143C1A9E3E3FDC53331.png)

### translate

支持设备PhonePC/2in1TabletTVWearable

translate(tx?: number, ty?: number): Matrix2D

对当前矩阵进行左乘平移运算。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| tx | number | 否 | 水平方向平移距离，取值范围无限制。  异常值undefined和null按无效值处理，NaN和Infinity会导致Matrix2D异常。  默认单位：vp  默认值：0 |
| ty | number | 否 | 垂直方向平移距离，取值范围无限制。  异常值undefined和null按无效值处理，NaN和Infinity会导致Matrix2D异常。  默认单位：vp  默认值：0 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Matrix2D | 平移后结果矩阵对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct Translate {
5. private settings: RenderingContextSettings = new RenderingContextSettings(true);
6. private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
7. private matrix: Matrix2D = new Matrix2D();

9. build() {
10. Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
11. Canvas(this.context)
12. .width('240vp')
13. .height('180vp')
14. .backgroundColor('#ffff00')
15. .onReady(() => {
16. this.context.fillRect(40, 20, 50, 50)
17. this.matrix.scaleX = 1
18. this.matrix.scaleY = 1
19. this.matrix.rotateX = 0
20. this.matrix.rotateY = 0
21. this.matrix.translateX = 0
22. this.matrix.translateY = 0
23. this.matrix.translate(100, 100)
24. this.context.setTransform(this.matrix)
25. this.context.fillRect(40, 20, 50, 50)
26. })
27. }
28. .width('100%')
29. .height('100%')
30. }
31. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163639.99039673282941497982826738516324:50001231000000:2800:6B838E999F13CFF83E3A20D2FC300E0A27FBC7D4A498AE7EE1146AB90458DDDF.png)

### scale

支持设备PhonePC/2in1TabletTVWearable

scale(sx?: number, sy?: number): Matrix2D

对当前矩阵进行右乘缩放运算。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| sx | number | 否 | 水平缩放比例系数，取值范围无限制。  异常值undefined和null按无效值处理，NaN和Infinity会导致Matrix2D异常。  默认值：1.0 |
| sy | number | 否 | 垂直缩放比例系数，取值范围无限制。  异常值undefined和null按无效值处理，NaN和Infinity会导致Matrix2D异常。  默认值：1.0 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Matrix2D | 缩放结果矩阵对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct Scale {
5. private settings: RenderingContextSettings = new RenderingContextSettings(true);
6. private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
7. private matrix: Matrix2D = new Matrix2D();

9. build() {
10. Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
11. Canvas(this.context)
12. .width('240vp')
13. .height('180vp')
14. .backgroundColor('#ffff00')
15. .onReady(() => {
16. this.context.fillRect(120, 70, 50, 50)
17. this.matrix.scaleX = 1
18. this.matrix.scaleY = 1
19. this.matrix.rotateX = -0.5
20. this.matrix.rotateY = 0.5
21. this.matrix.translateX = 10
22. this.matrix.translateY = 10
23. this.matrix.scale(0.5, 0.5)
24. this.context.setTransform(this.matrix)
25. this.context.fillRect(120, 70, 50, 50)
26. })
27. }
28. .width('100%')
29. .height('100%')
30. }
31. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163639.05190999957089317448205986296105:50001231000000:2800:861907BF46FEBA063783779B470CDF54F0DCC9BC349F2D250ACDB8C2A3E6A471.png)
