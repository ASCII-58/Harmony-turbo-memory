---
title: DrawingRenderingContext-画布绘制-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-drawingrenderingcontext
generated: '2025-10-18 06:13:42'
---

使用DrawingRenderingContext在Canvas组件上进行绘制，绘制对象可以是矩形、文本、图片等。

说明

从API version 12开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## constructor

支持设备PhonePC/2in1TabletTVWearable

constructor(unit?: LengthMetricsUnit)

构造使用drawing接口进行绘制的Canvas画布对象，支持配置DrawingRenderingContext对象的单位模式。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| unit | [LengthMetricsUnit](js-apis-arkui-graphics.md#lengthmetricsunit12) | 否 | 用来配置DrawingRenderingContext对象的单位模式，配置后无法更改，配置方法同[CanvasRenderingContext2D](ts-canvasrenderingcontext2d.md)。  异常值undefined、NaN和Infinity按默认值处理。  默认值：DEFAULT |

## size

支持设备PhonePC/2in1TabletTVWearable

get size(): Size

获取DrawingRenderingContext的大小。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Size](ts-drawingrenderingcontext.md#size) | DrawingRenderingContext的尺寸信息。 |

## canvas

支持设备PhonePC/2in1TabletTVWearable

get canvas(): DrawingCanvas

获取绘制内容的画布对象。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [DrawingCanvas](ts-drawingrenderingcontext.md#drawingcanvas12对象说明) | 绘制内容的画布对象。 |

## invalidate

支持设备PhonePC/2in1TabletTVWearable

invalidate(): void

使组件无效，触发组件的重新渲染。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## DrawingCanvas12+对象说明

支持设备PhonePC/2in1TabletTVWearable

type DrawingCanvas = Canvas

可用于向XComponent上绘制内容的画布对象。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 类型 | 说明 |
| --- | --- |
| [Canvas](arkts-apis-graphics-drawing-canvas.md) | 返回一个Canvas对象。 |

## Size

支持设备PhonePC/2in1TabletTVWearable

DrawingRenderingContext的尺寸信息。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| width | number | 否 | 否 | 获取DrawingRenderingContext的宽度，其值为关联的Canvas组件的宽度。 |
| height | number | 否 | 否 | 获取DrawingRenderingContext的高度，其值为关联的Canvas组件的高度。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

该示例实现了如何使用DrawingRenderingContext中的方法进行绘制。

收起

自动换行

深色代码主题

复制

```typescript
1. import { common2D, drawing } from '@kit.ArkGraphics2D';

3. // xxx.ets
4. @Entry
5. @Component
6. struct CanvasExample {
7. private context: DrawingRenderingContext = new DrawingRenderingContext();

9. build() {
10. Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
11. Canvas(this.context)
12. .width('100%')
13. .height('50%')
14. .backgroundColor('#D5D5D5')
15. .onReady(() => {
16. let brush = new drawing.Brush();
17. // 使用RGBA(39, 135, 217, 255)填充圆心为(200, 200)，半径为100的圆
18. brush.setColor({
19. alpha: 255,
20. red: 39,
21. green: 135,
22. blue: 217
23. });
24. this.context.canvas.attachBrush(brush);
25. this.context.canvas.drawCircle(200, 200, 100);
26. this.context.canvas.detachBrush();
27. this.context.invalidate();
28. })
29. Button("Clear")
30. .width('120')
31. .height('50')
32. .onClick(() => {
33. let color: common2D.Color = {
34. alpha: 0,
35. red: 0,
36. green: 0,
37. blue: 0
38. };
39. // 使用RGBA(0, 0, 0, 0)填充画布
40. this.context.canvas.clear(color);
41. this.context.invalidate();
42. })
43. }
44. .width('100%')
45. .height('100%')
46. }
47. }
```

图1 绘制圆心为(200, 200)，半径为100的圆，填充色为RGBA(39, 135, 217, 255)

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163559.85663038318795282257006430384907:50001231000000:2800:FBB9FDE4AE68846B95B14DC6A20887803A2A7C1E8A67D1BA06503889EAB90815.png)

图2 点击Clear按钮清空画布

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163559.66578177214669960817174225132374:50001231000000:2800:7D0AD131B8799FFB652BB83A9110CFE483968C6182E64860008E6CA533B14F12.png)
