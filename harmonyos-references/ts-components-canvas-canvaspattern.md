---
title: CanvasPattern-画布绘制-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-components-canvas-canvaspattern
generated: '2025-10-18 06:12:36'
---

一个Object对象，使用[createPattern](ts-canvasrenderingcontext2d.md#createpattern)方法创建，通过指定图像和重复方式创建图片填充的模板。

说明

从 API version 8 开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

## 方法

支持设备PhonePC/2in1TabletTVWearable

### setTransform

支持设备PhonePC/2in1TabletTVWearable

setTransform(transform?: Matrix2D): void

使用Matrix2D对象作为参数，对当前CanvasPattern进行矩阵变换。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| transform | [Matrix2D](ts-components-canvas-matrix2d.md) | 否 | 转换矩阵。  异常值undefined和null按无效值处理。  默认值：null |

## 示例

支持设备PhonePC/2in1TabletTVWearable

通过setTransform对当前CanvasPattern进行矩阵变换。

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct CanvasPatternPage {
5. private settings: RenderingContextSettings = new RenderingContextSettings(true);
6. private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
7. private matrix: Matrix2D = new Matrix2D();
8. private img: ImageBitmap = new ImageBitmap("common/pattern.jpg");
9. private pattern: CanvasPattern | null = null;

11. build() {
12. Column() {
13. Button("Click to set transform")
14. .onClick(() => {
15. this.matrix.scaleY = 1
16. this.matrix.scaleX = 1
17. this.matrix.translateX = 50
18. this.matrix.translateY = 200
19. if (this.pattern) {
20. this.pattern.setTransform(this.matrix)
21. }
22. this.context.fillRect(0, 0, 480, 720)
23. })
24. .width("45%")
25. .margin("5px")
26. Canvas(this.context)
27. .width('100%')
28. .height('80%')
29. .backgroundColor('#FFFFFF')
30. .onReady(() => {
31. this.pattern = this.context.createPattern(this.img, 'no-repeat')
32. this.matrix.scaleY = 0.5
33. this.matrix.scaleX = 0.5
34. this.matrix.translateX = 50
35. this.matrix.translateY = 50
36. if (this.pattern) {
37. this.context.fillStyle = this.pattern
38. this.pattern.setTransform(this.matrix)
39. }
40. this.context.fillRect(0, 0, 480, 720)
41. })
42. }
43. .width('100%')
44. .height('100%')
45. }
46. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163522.51571510279680294624320867221873:50001231000000:2800:B4CA8E40BB1CA441689F5B87B3108264E4BE08E7DCA69F613A0E85508424B93C.gif)
