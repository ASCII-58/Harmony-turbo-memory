---
title: OffscreenCanvas-画布绘制-ArkTS组件-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-components-offscreencanvas
generated: '2025-10-18 06:15:53'
---

OffscreenCanvas组件用于绘制自定义图形。

使用[Canvas](ts-components-canvas-canvas.md)组件或[CanvasRenderingContext2D](ts-canvasrenderingcontext2d.md)时，渲染、动画和用户交互通常发生在应用程序的主线程上，与画布动画和渲染相关的计算可能会影响应用程序性能。OffscreenCanvas提供了一个可以在屏幕外渲染的画布，这样可以在单独的线程中运行一些任务，从而避免影响应用程序主线程性能。

说明

该组件从API version 8开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

OffscreenCanvas无法在ServiceExtensionAbility中使用，ServiceExtensionAbility中建议使用[Drawing模块](arkts-apis-graphics-drawing.md)进行离屏绘制。

## 子组件

支持设备PhonePC/2in1TabletTVWearable

不支持。

## 构造函数

支持设备PhonePC/2in1TabletTVWearable

### constructor

支持设备PhonePC/2in1TabletTVWearable

constructor(width: number, height: number)

构造用于创建离屏画布对象的OffscreenCanvas。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| width | number | 是 | OffscreenCanvas组件的宽度。  异常值NaN和Infinity按无效值处理。  默认单位为vp。 |
| height | number | 是 | OffscreenCanvas组件的高度。  异常值NaN和Infinity按无效值处理。  默认单位为vp。 |

### constructor12+

支持设备PhonePC/2in1TabletTVWearable

constructor(width: number, height: number, unit: LengthMetricsUnit)

构造用于创建离屏画布对象的OffscreenCanvas，支持配置OffscreenCanvas的单位模式。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| width | number | 是 | OffscreenCanvas组件的宽度。  异常值NaN和Infinity按无效值处理。  默认单位为vp。 |
| height | number | 是 | OffscreenCanvas组件的高度。  异常值NaN和Infinity按无效值处理。  默认单位为vp。 |
| unit | [LengthMetricsUnit](js-apis-arkui-graphics.md#lengthmetricsunit12) | 是 | 用来配置OffscreenCanvas对象的单位模式，配置后无法动态更改，配置方法同[CanvasRenderingContext2D](ts-canvasrenderingcontext2d.md)。  异常值NaN和Infinity按默认值处理。  默认值：DEFAULT |

## 属性

支持设备PhonePC/2in1TabletTVWearable

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

OffscreenCanvas支持以下属性：

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| width | number | 否 | 否 | OffscreenCanvas组件的宽度。  默认单位为vp。 |
| height | number | 否 | 否 | OffscreenCanvas组件的高度。  默认单位为vp。 |

### width

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct OffscreenCanvasPage {
5. private settings: RenderingContextSettings = new RenderingContextSettings(true);
6. private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
7. private offCanvas: OffscreenCanvas = new OffscreenCanvas(200, 300);

9. build() {
10. Flex({ direction: FlexDirection.Row, alignItems: ItemAlign.Start, justifyContent: FlexAlign.Start }) {
11. Column() {
12. Canvas(this.context)
13. .width('100%')
14. .height('100%')
15. .borderWidth(5)
16. .borderColor('#057D02')
17. .backgroundColor('#FFFFFF')
18. .onReady(() => {
19. let offContext = this.offCanvas.getContext("2d", this.settings)
20. offContext.fillStyle = '#CDCDCD'
21. offContext.fillRect(0, 0, this.offCanvas.width, 150)
22. let image = this.offCanvas.transferToImageBitmap()
23. this.context.setTransform(1, 0, 0, 1, 50, 200)
24. this.context.transferFromImageBitmap(image)
25. })
26. }
27. }.width('100%').height('100%')
28. }
29. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163645.30299325874970037180367336980806:50001231000000:2800:323BDAE3DF05F8A6D9296230BE0F430D7947CBDD625FE4AD9F8359EFAF0A1EC7.png)

### height

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct OffscreenCanvasPage {
5. private settings: RenderingContextSettings = new RenderingContextSettings(true);
6. private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
7. private offCanvas: OffscreenCanvas = new OffscreenCanvas(200, 300);

9. build() {
10. Flex({ direction: FlexDirection.Row, alignItems: ItemAlign.Start, justifyContent: FlexAlign.Start }) {
11. Column() {
12. Canvas(this.context)
13. .width('100%')
14. .height('100%')
15. .borderWidth(5)
16. .borderColor('#057D02')
17. .backgroundColor('#FFFFFF')
18. .onReady(() => {
19. let offContext = this.offCanvas.getContext("2d", this.settings)
20. offContext.fillStyle = '#CDCDCD'
21. offContext.fillRect(0, 0, 100, this.offCanvas.height)
22. let image = this.offCanvas.transferToImageBitmap()
23. this.context.setTransform(1, 0, 0, 1, 50, 200)
24. this.context.transferFromImageBitmap(image)
25. })
26. }
27. }.width('100%').height('100%')
28. }
29. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163645.36617845243359110017415125203596:50001231000000:2800:6BB02EB2A65E11F036EBBCE8CEC3FB20FCE6680E117A1113A0568143C8FCAB73.png)

## 方法

支持设备PhonePC/2in1TabletTVWearable

### transferToImageBitmap

支持设备PhonePC/2in1TabletTVWearable

transferToImageBitmap(): ImageBitmap

从OffscreenCanvas组件中最近渲染的图像创建一个ImageBitmap对象。

**卡片能力：** 从API version 9开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [ImageBitmap](ts-components-canvas-imagebitmap.md) | 创建的ImageBitmap对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. @Entry
3. @Component
4. struct OffscreenCanvasPage {
5. private settings: RenderingContextSettings = new RenderingContextSettings(true);
6. private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
7. private offCanvas: OffscreenCanvas = new OffscreenCanvas(400, 600);

9. build() {
10. Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
11. Canvas(this.context)
12. .width('100%')
13. .height('100%')
14. .borderWidth(5)
15. .borderColor('rgb(39,135,217)')
16. .backgroundColor('#FFFFFF')
17. .onReady(() => {
18. let offContext = this.offCanvas.getContext("2d", this.settings)
19. offContext.fillStyle = '#CDCDCD'
20. offContext.fillRect(0, 0, 400, 600)
21. offContext.fillStyle = '#000000'
22. offContext.font = '40px serif bold'
23. offContext.fillText("Offscreen : Hello World!", 20, 60)
24. let image = this.offCanvas.transferToImageBitmap()
25. this.context.transferFromImageBitmap(image)
26. })
27. }
28. .width('100%')
29. .height('100%')
30. }
31. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163645.53142689862152945428528024191272:50001231000000:2800:534F417091CD75C19A7700200488DF917E33B568053FACC28E9D520F834202F0.png)

### getContext10+

支持设备PhonePC/2in1TabletTVWearable

getContext(contextType: "2d", options?: RenderingContextSettings): OffscreenCanvasRenderingContext2D

返回OffscreenCanvas组件的绘图上下文。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| contextType | string | 是 | OffscreenCanvas组件绘图上下文的类型，当前仅支持"2d"类型。  "2d"：创建一个表示二维渲染上下文的OffscreenCanvasRenderingContext2D对象。  异常值undefined和null按无效值处理，当前接口返回undefined。 |
| options | [RenderingContextSettings](ts-canvasrenderingcontext2d.md#renderingcontextsettings) | 否 | 用来配置OffscreenCanvasRenderingContext2D对象的参数，见[RenderingContextSettings](ts-canvasrenderingcontext2d.md#renderingcontextsettings)。  异常值undefined和null按[RenderingContextSettings](ts-canvasrenderingcontext2d.md#renderingcontextsettings)的默认值处理。  默认值：null |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [OffscreenCanvasRenderingContext2D](ts-offscreencanvasrenderingcontext2d.md) | OffscreenCanvas组件的绘图上下文。如果getContext方法的入参contextType为"2d"以外类型（包括null或者undefined），返回undefined，使用前应判断返回值是否为undefined。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. @Entry
2. @Component
3. struct OffscreenCanvasExamplePage {
4. private settings: RenderingContextSettings = new RenderingContextSettings(true);
5. private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
6. private offscreenCanvas: OffscreenCanvas = new OffscreenCanvas(600, 800);

8. build() {
9. Flex({ direction: FlexDirection.Row, alignItems: ItemAlign.Start, justifyContent: FlexAlign.Start }) {
10. Column() {
11. Canvas(this.context)
12. .width('100%')
13. .height('100%')
14. .backgroundColor('#FFFFFF')
15. .onReady(() => {
16. let offContext = this.offscreenCanvas.getContext("2d", this.settings)
17. offContext.font = '70px sans-serif'
18. offContext.fillText("Offscreen : Hello World!", 20, 60)
19. offContext.fillStyle = "#0000ff"
20. offContext.fillRect(230, 350, 50, 50)
21. offContext.fillStyle = "#EE0077"
22. offContext.translate(70, 70)
23. offContext.fillRect(230, 350, 50, 50)
24. offContext.fillStyle = "#77EE0077"
25. offContext.translate(-70, -70)
26. offContext.fillStyle = "#00ffff"
27. offContext.rotate(45 * Math.PI / 180);
28. offContext.fillRect(180, 120, 50, 50);
29. offContext.rotate(-45 * Math.PI / 180);
30. offContext.beginPath()
31. offContext.moveTo(10, 150)
32. offContext.bezierCurveTo(20, 100, 200, 100, 200, 20)
33. offContext.stroke()
34. offContext.fillStyle = '#FF00FF'
35. offContext.fillRect(100, 100, 60, 60)
36. let imageData = this.offscreenCanvas.transferToImageBitmap()
37. this.context.transferFromImageBitmap(imageData)
38. })
39. }.width('100%').height('100%')
40. }
41. .width('100%')
42. .height('100%')
43. }
44. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163645.83783753550435694829644122558632:50001231000000:2800:89239060876CFD5375EF2462ED18E159F19B1EE1A71DB8B9DA3591BF9957FE50.png)

## OffscreenCanvas支持并发线程绘制

支持设备PhonePC/2in1TabletTVWearable

从API version 11开始，当应用创建[Worker线程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/worker-introduction)，支持使用postMessage将OffscreenCanvas实例传到Worker中进行绘制，并使用onmessage接收Worker线程发送的绘制结果进行显示。

说明

OffscreenCanvas对象使用getContext获取绘图上下文后，不允许通过postMessage传该对象给其他线程，否则抛出异常。

已经通过postMessage传OffscreenCanvas对象到某一线程，声明该对象的线程不允许该对象使用getContext和transferToImageBitmap方法，否则抛出异常。

已经通过postMessage传OffscreenCanvas对象到某一线程，不允许再将该对象通过postMessage传给其他线程，否则抛出异常。

DevEco Studio的预览器不支持显示在worker线程中绘制的内容。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { worker } from '@kit.ArkTS';
2. import { image } from '@kit.ImageKit';
3. import { resourceManager } from '@kit.LocalizationKit';
4. import { common } from '@kit.AbilityKit';

6. @Entry
7. @Component
8. struct OffscreenCanvasExamplePage {
9. private settings: RenderingContextSettings = new RenderingContextSettings(true);
10. private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
11. private myWorker = new worker.ThreadWorker('entry/ets/workers/Worker.ts');
12. private imgPixelMap: image.PixelMap | undefined = undefined

14. aboutToAppear(): void {
15. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
16. const resourceMgr: resourceManager.ResourceManager = context.resourceManager;
17. this.imgPixelMap = resourceMgr.getDrawableDescriptor($r("app.media.startIcon").id).getPixelMap()
18. }

20. build() {
21. Flex({ direction: FlexDirection.Row, alignItems: ItemAlign.Start, justifyContent: FlexAlign.Start }) {
22. Column() {
23. Canvas(this.context)
24. .width('100%')
25. .height('100%')
26. .borderWidth(5)
27. .borderColor('#057D02')
28. .backgroundColor('#FFFFFF')
29. .onReady(() => {
30. let offCanvas = new OffscreenCanvas(600, 800)
31. this.myWorker.postMessage({ myOffCanvas: offCanvas, imgPixelMap: this.imgPixelMap });
32. this.myWorker.onmessage = (e): void => {
33. if (e.data.myImage) {
34. let image: ImageBitmap = e.data.myImage
35. this.context.transferFromImageBitmap(image)
36. }
37. }
38. })
39. }
40. .width('100%')
41. .height('100%')
42. }
43. .width('100%')
44. .height('100%')
45. }
46. }
```

Worker线程在onmessage中接收到主线程postMessage发送的OffscreenCanvas，并进行绘制。

收起

自动换行

深色代码主题

复制

```typescript
1. import { ErrorEvent, MessageEvents, ThreadWorkerGlobalScope, worker } from '@kit.ArkTS';
2. import { image } from '@kit.ImageKit';

4. const workerPort: ThreadWorkerGlobalScope = worker.workerPort;

6. workerPort.onmessage = (e: MessageEvents) => {
7. if (e.data.myOffCanvas) {
8. let offCanvas: OffscreenCanvas = e.data.myOffCanvas
9. let offContext = offCanvas.getContext("2d")
10. offContext.fillStyle = '#CDCDCD'
11. offContext.fillRect(0, 0, 200, 150)

13. let imgPixelMap: image.PixelMap = e.data.imgPixelMap
14. let imgBitmap: ImageBitmap = new ImageBitmap(imgPixelMap)
15. offContext.drawImage(imgBitmap, 0, 200)

17. let path2d = new Path2D("M250 150 L150 350 L350 350 Z")
18. offContext.stroke(path2d)

20. let matrix: Matrix2D = new Matrix2D()
21. matrix.scaleX = 1
22. matrix.scaleY = 1
23. matrix.rotateX = -0.5
24. matrix.rotateY = 0.5
25. matrix.translateX = 10
26. matrix.translateY = 10
27. offContext.setTransform(matrix)
28. offContext.fillStyle = "#707070"
29. offContext.fillRect(20, 20, 100, 100)

31. let image = offCanvas.transferToImageBitmap()
32. workerPort.postMessage({ myImage: image });
33. }
34. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163646.69467550590402653480533241720609:50001231000000:2800:81788A533EF70B33FBA06698716FDFC5B16ED7CEA79709BC92745E74CD96EDBD.png)
