---
title: Canvas-画布绘制-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-components-canvas-canvas
generated: '2025-10-18 06:11:30'
---

提供画布组件，用于自定义绘制图形。

说明

该组件从API version 8开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## 子组件

支持设备PhonePC/2in1TabletTVWearable

不支持。

## 接口

支持设备PhonePC/2in1TabletTVWearable

### Canvas

支持设备PhonePC/2in1TabletTVWearable

Canvas(context?: CanvasRenderingContext2D | DrawingRenderingContext)

创建Canvas组件时，最大面积不超过10000px\*10000px，超过最大面积则无法正常创建。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [CanvasRenderingContext2D](ts-canvasrenderingcontext2d.md) | [DrawingRenderingContext12+](ts-drawingrenderingcontext.md) | 否 | CanvasRenderingContext2D: 不支持多个Canvas共用一个CanvasRenderingContext2D对象，具体描述见[CanvasRenderingContext2D](ts-canvasrenderingcontext2d.md)对象。DrawingRenderingContext: 不支持多个Canvas共用一个DrawingRenderingContext对象，具体描述见[DrawingRenderingContext](ts-drawingrenderingcontext.md)对象。  异常值null按无效值处理。 |

### Canvas12+

支持设备PhonePC/2in1TabletTVWearable

Canvas(context: CanvasRenderingContext2D | DrawingRenderingContext, imageAIOptions: ImageAIOptions)

创建Canvas组件，支持设置CanvasRenderingContext2D对象或DrawingRenderingContext对象，支持设置AI分析选项。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [CanvasRenderingContext2D](ts-canvasrenderingcontext2d.md) | [DrawingRenderingContext12+](ts-drawingrenderingcontext.md) | 是 | CanvasRenderingContext2D: 不支持多个Canvas共用一个CanvasRenderingContext2D对象，具体描述见[CanvasRenderingContext2D](ts-canvasrenderingcontext2d.md)对象。DrawingRenderingContext: 不支持多个Canvas共用一个DrawingRenderingContext对象，具体描述见[DrawingRenderingContext](ts-drawingrenderingcontext.md)对象。  异常值null按无效值处理。 |
| imageAIOptions | [ImageAIOptions](ts-image-common.md#imageaioptions12) | 是 | 给组件设置一个AI分析选项，通过此项可配置分析类型或绑定一个分析控制器。  异常值null和undefined按[ImageAIOptions](ts-image-common.md#imageaioptions12)的默认值处理。 |

## 属性

支持设备PhonePC/2in1TabletTVWearable

除支持[通用属性](ts-component-general-attributes.md)外，还支持以下属性：

### enableAnalyzer12+

支持设备PhonePC/2in1TabletTVWearable

设置组件支持AI分析，当前支持主体识别、文字识别和对象查找等功能，支持[attributeModifier](ts-universal-attributes-attribute-modifier.md#attributemodifier)动态设置属性方法。

需要搭配[CanvasRenderingContext2D](ts-canvasrenderingcontext2d.md)中的[StartImageAnalyzer](ts-canvasrenderingcontext2d.md#startimageanalyzer12)和[StopImageAnalyzer](ts-canvasrenderingcontext2d.md#stopimageanalyzer12)一起使用。

不能和[overlay](ts-universal-attributes-overlay.md#overlay)属性同时使用，两者同时设置时overlay中CustomBuilder属性将失效。该特性依赖设备能力。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enable | boolean | 是 | 组件支持AI分析，设置为true时，组件可进行AI分析。  异常值null和undefined按默认值处理。  默认值：false |

## 事件

支持设备PhonePC/2in1TabletTVWearable

除支持[通用事件](ts-component-general-events.md)外，还支持如下事件：

### onReady

支持设备PhonePC/2in1TabletTVWearable

onReady(event: VoidCallback)

Canvas组件初始化完成或者发生大小变化时的事件回调，支持[attributeModifier](ts-universal-attributes-attribute-modifier.md#attributemodifier)动态设置属性方法。

当该事件被触发时画布被清空，该事件之后Canvas组件宽高确定且可获取，可使用Canvas相关API进行绘制。当Canvas组件仅发生位置变化时，只触发[onAreaChange](ts-universal-component-area-change-event.md#onareachange)事件，不触发onReady事件。[onAreaChange](ts-universal-component-area-change-event.md#onareachange)事件在onReady事件后触发。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [VoidCallback](ts-types.md#voidcallback12) | 是 | Canvas组件初始化完成或者发生大小变化时的事件回调事件。 |

## 示例

支持设备PhonePC/2in1TabletTVWearable

### 示例1（使用CanvasRenderingContext2D中的方法）

该示例实现了如何在Canvas组件使用CanvasRenderingContext2D中的方法进行绘制。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct CanvasExample {
5. private settings: RenderingContextSettings = new RenderingContextSettings(true);
6. private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);

8. build() {
9. Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
10. Canvas(this.context)
11. .width('100%')
12. .height('100%')
13. .backgroundColor('#ffff00')
14. .onReady(() => {
15. this.context.fillRect(0, 30, 100, 100)
16. })
17. }
18. .width('100%')
19. .height('100%')
20. }
21. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163435.72327557913512151824056169377538:50001231000000:2800:522F5A9D52B1962484E50EEE5696064AFB29F5A3E915656FC975202ED43474B0.png)

### 示例2（使用DrawingRenderingContext中的方法）

该示例实现了如何在Canvas组件使用DrawingRenderingContext中的方法进行绘制。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct CanvasExample {
5. private context: DrawingRenderingContext = new DrawingRenderingContext();

7. build() {
8. Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
9. Canvas(this.context)
10. .width('100%')
11. .height('100%')
12. .backgroundColor('rgb(213,213,213)')
13. .onReady(() => {
14. this.context.canvas.drawCircle(200, 200, 100)
15. this.context.invalidate()
16. })
17. }
18. .width('100%')
19. .height('100%')
20. }
21. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163435.16727248773664007142190221467353:50001231000000:2800:DD8A7BC42C5E92478C420E7F29F39DEA1187EE1110D7B04AA47743463770CA2B.png)

### 示例3（使用attributeModifier动态设置Canvas组件的属性及方法）

该示例展示了如何使用attributeModifier动态设置Canvas组件的enableAnalyzer属性和onReady方法。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { BusinessError } from '@kit.BasicServicesKit';

4. class MyCanvasModifier implements AttributeModifier<CanvasAttribute> {
5. context: CanvasRenderingContext2D = new CanvasRenderingContext2D()

7. applyNormalAttribute(instance: CanvasAttribute): void {
8. // 从（0，0）绘制一张宽高为200vp的图片
9. instance.onReady(() => {
10. let image = new ImageBitmap("image.png")
11. this.context.drawImage(image, 0, 0, 200, 200)
12. })
13. // 设置开启组件AI分析功能，点击start后，长按触发AI识别功能
14. instance.enableAnalyzer(true)
15. }
16. }

18. @Entry
19. @Component
20. struct attributeDemo {
21. @State modifier: MyCanvasModifier = new MyCanvasModifier()
22. private settings: RenderingContextSettings = new RenderingContextSettings(true)
23. private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings)
24. private config: ImageAnalyzerConfig = {
25. types: [ImageAnalyzerType.SUBJECT, ImageAnalyzerType.TEXT]
26. }
27. private aiController: ImageAnalyzerController = new ImageAnalyzerController()
28. private options: ImageAIOptions = {
29. types: [ImageAnalyzerType.SUBJECT, ImageAnalyzerType.TEXT],
30. aiController: this.aiController
31. }

33. build() {
34. Row() {
35. Column() {
36. Button('start')
37. .width(100)
38. .height(50)
39. .margin(5)
40. .onClick(() => {
41. this.context.startImageAnalyzer(this.config)
42. .then(() => {
43. console.info("analysis complete")
44. })
45. .catch((error: BusinessError) => {
46. console.info("error code: " + error.code)
47. })
48. })
49. Button('stop')
50. .width(100)
51. .height(50)
52. .margin(5)
53. .onClick(() => {
54. this.context.stopImageAnalyzer()
55. })
56. Button('getTypes')
57. .width(100)
58. .height(50)
59. .margin(5)
60. .onClick(() => {
61. this.aiController.getImageAnalyzerSupportTypes()
62. })
63. Canvas(this.context, this.options)
64. .borderWidth(1)
65. .height(200)
66. .width(200)
67. .attributeModifier(this.modifier)
68. .onAppear(() => {
69. this.modifier.context = this.context
70. })
71. }
72. }
73. }
74. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163435.89123881359382078891319863037346:50001231000000:2800:786634F1132BCDBADE17F2DB4907F2122D7842B569184B80A141AB23C9574CCB.png)
