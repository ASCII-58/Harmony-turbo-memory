---
title: '@ohos.arkui.drawableDescriptor (DrawableDescriptor)-UI界面-ArkTS API-ArkUI（方舟UI框架）-应用框架
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-drawabledescriptor
generated: '2025-10-18 03:37:16'
---

本模块提供获取pixelMap的能力，包括前景、背景、蒙版和分层图标。

说明

- 本模块首批接口从API version 10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 示例效果请以真机运行为准，当前DevEco Studio预览器不支持。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { DrawableDescriptor, LayeredDrawableDescriptor }
from '@kit.ArkUI';
```

## DrawableDescriptor

支持设备PhonePC/2in1TabletTVWearable

支持传入png、jpg、bmp、svg、gif、webp、astc、sut格式的资源类型。

### getPixelMap

支持设备PhonePC/2in1TabletTVWearable

getPixelMap(): image.PixelMap

获取pixelMap。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [image.PixelMap](arkts-apis-image-pixelmap.md) | PixelMap |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { DrawableDescriptor, LayeredDrawableDescriptor } from '@kit.ArkUI'
2. import { image } from '@kit.ImageKit'
3. let resManager = this.getUIContext().getHostContext()?.resourceManager;
4. // $r('app.media.app_icon')需要替换为开发者所需的图像资源文件。
5. let pixmap: DrawableDescriptor = (resManager?.getDrawableDescriptor($r('app.media.icon')
6. .id)) as DrawableDescriptor; // 当传入资源id或name为普通图片时，生成DrawableDescriptor对象。
7. let pixmapNew: image.PixelMap | undefined = pixmap?.getPixelMap();
```

## PixelMapDrawableDescriptor12+

支持设备PhonePC/2in1TabletTVWearable

支持通过传入pixelMap创建PixelMapDrawableDescriptor对象。继承自[DrawableDescriptor](js-apis-arkui-drawabledescriptor.md#drawabledescriptor)。

### constructor12+

支持设备PhonePC/2in1TabletTVWearable

constructor(src?: image.PixelMap)

PixelMapDrawableDescriptor的构造函数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| src | [image.PixelMap](arkts-apis-image-pixelmap.md) | 否 | PixelMap类型参数，存储 PixelMap 图片数据。 |

## LayeredDrawableDescriptor

支持设备PhonePC/2in1TabletTVWearable

当传入资源id或name为包含前景和背景资源的json文件时，生成LayeredDrawableDescriptor对象。继承自[DrawableDescriptor](js-apis-arkui-drawabledescriptor.md#drawabledescriptor)。

drawable.json位于项目工程entry/src/main/resources/base/media目录下。定义请参考：

收起

自动换行

深色代码主题

复制

```json
1. {
2. "layered-image":
3. {
4. "background" : "$media:background",
5. "foreground" : "$media:foreground"
6. }
7. }
```

**示例：**

1. 使用json文件创建LayeredDrawableDescriptor。

   收起

   自动换行

   深色代码主题

   复制

   ```typescript
   1. // xxx.ets
   2. import { DrawableDescriptor, LayeredDrawableDescriptor } from '@kit.ArkUI';

   4. @Entry
   5. @Component
   6. struct Index {
   7. private resManager = this.getUIContext().getHostContext()?.resourceManager;
   8. // $r('app.media.drawable')需要替换为开发者所需的图像资源文件。
   9. private layeredDrawableDescriptor: DrawableDescriptor | undefined =
   10. this.resManager?.getDrawableDescriptor($r('app.media.drawable').id);

   12. build() {
   13. Row() {
   14. Column() {
   15. Image((this.layeredDrawableDescriptor instanceof LayeredDrawableDescriptor) ?
   16. this.layeredDrawableDescriptor : undefined)
   17. Image((this.layeredDrawableDescriptor instanceof LayeredDrawableDescriptor) ?
   18. this.layeredDrawableDescriptor?.getForeground()?.getPixelMap() : undefined)
   19. }.height('50%')
   20. }.width('50%')
   21. }
   22. }
   ```
2. 使用PixelMapDrawableDescriptor创建LayeredDrawableDescriptor。

   收起

   自动换行

   深色代码主题

   复制

   ```typescript
   1. import { DrawableDescriptor, LayeredDrawableDescriptor, PixelMapDrawableDescriptor } from '@kit.ArkUI';
   2. import { image } from '@kit.ImageKit';

   4. @Entry
   5. @Component
   6. struct Index {
   7. @State fore1: image.PixelMap | undefined = undefined;
   8. @State back1: image.PixelMap | undefined = undefined;

   10. @State foregroundDraw:DrawableDescriptor|undefined=undefined;
   11. @State backgroundDraw:DrawableDescriptor|undefined=undefined;
   12. @State maskDraw:DrawableDescriptor|undefined=undefined;
   13. @State maskPixel: image.PixelMap | undefined = undefined;
   14. @State draw : LayeredDrawableDescriptor | undefined = undefined;
   15. async aboutToAppear() {
   16. // $r('app.media.foreground')需要替换为开发者所需的图像资源文件。
   17. this.fore1 = await this.getPixmapFromMedia($r('app.media.foreground'));
   18. // $r('app.media.background')需要替换为开发者所需的图像资源文件。
   19. this.back1 = await this.getPixmapFromMedia($r('app.media.background'));
   20. // $r('app.media.ohos_icon_mask')需要替换为开发者所需的图像资源文件。
   21. this.maskPixel = await this.getPixmapFromMedia($r('app.media.ohos_icon_mask'));
   22. // 使用PixelMapDrawableDescriptor创建LayeredDrawableDescriptor
   23. this.foregroundDraw = new PixelMapDrawableDescriptor(this.fore1);
   24. this.backgroundDraw = new PixelMapDrawableDescriptor(this.back1);
   25. this.maskDraw = new PixelMapDrawableDescriptor(this.maskPixel);

   27. this.draw = new LayeredDrawableDescriptor(this.foregroundDraw,this.backgroundDraw,this.maskDraw);
   28. }
   29. build() {
   30. Row() {
   31. Column() {
   32. Image(this.draw)
   33. .width(300)
   34. .height(300)
   35. }.height('100%').justifyContent(FlexAlign.Center)
   36. }.width('100%').height("100%").backgroundColor(Color.Pink)
   37. }
   38. // 根据资源，通过图片框架获取pixelMap
   39. private async getPixmapFromMedia(resource: Resource) {
   40. let unit8Array = await this.getUIContext().getHostContext()?.resourceManager?.getMediaContent(resource.id);
   41. let imageSource = image.createImageSource(unit8Array?.buffer.slice(0, unit8Array.buffer.byteLength));
   42. let createPixelMap: image.PixelMap = await imageSource.createPixelMap({
   43. desiredPixelFormat: image.PixelMapFormat.BGRA_8888
   44. });
   45. await imageSource.release();
   46. return createPixelMap;
   47. }
   48. }
   ```

### constructor12+

支持设备PhonePC/2in1TabletTVWearable

constructor(foreground?: DrawableDescriptor, background?: DrawableDescriptor, mask?: DrawableDescriptor)

LayeredDrawableDescriptor的构造函数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| foreground | [DrawableDescriptor](js-apis-arkui-drawabledescriptor.md#drawabledescriptor) | 否 | 分层图标的前景图片选项。 |
| background | [DrawableDescriptor](js-apis-arkui-drawabledescriptor.md#drawabledescriptor) | 否 | 分层图标的背景图片选项。 |
| mask | [DrawableDescriptor](js-apis-arkui-drawabledescriptor.md#drawabledescriptor) | 否 | 分层图标的遮罩选项。 |

### getForeground

支持设备PhonePC/2in1TabletTVWearable

getForeground(): DrawableDescriptor

获取前景的DrawableDescriptor对象。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [DrawableDescriptor](js-apis-arkui-drawabledescriptor.md#drawabledescriptor) | DrawableDescriptor对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { DrawableDescriptor, LayeredDrawableDescriptor } from '@kit.ArkUI';

3. @Entry
4. @Component
5. struct Index {
6. @State drawableDescriptor: DrawableDescriptor | undefined = undefined;

8. private getForeground(): DrawableDescriptor | undefined {
9. let resManager = this.getUIContext().getHostContext()?.resourceManager;
10. // $r('app.media.drawable')需要替换为开发者所需的图像资源文件。
11. let drawable: DrawableDescriptor | undefined = resManager?.getDrawableDescriptor($r('app.media.drawable').id);
12. if (!drawable) {
13. return undefined;
14. }
15. if (drawable instanceof LayeredDrawableDescriptor) {
16. let layeredDrawableDescriptor = (drawable as LayeredDrawableDescriptor).getForeground();
17. return layeredDrawableDescriptor;
18. }
19. return undefined;
20. }

22. aboutToAppear(): void {
23. this.drawableDescriptor = this.getForeground();
24. }

26. build() {
27. RelativeContainer() {
28. if (this.drawableDescriptor) {
29. Image(this.drawableDescriptor)
30. .width(100)
31. .height(100)
32. .borderWidth(1)
33. .backgroundColor(Color.Green);
34. }
35. }
36. .height('100%')
37. .width('100%')
38. }
39. }
```

### getBackground

支持设备PhonePC/2in1TabletTVWearable

getBackground(): DrawableDescriptor

获取背景的DrawableDescriptor对象。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [DrawableDescriptor](js-apis-arkui-drawabledescriptor.md#drawabledescriptor) | DrawableDescriptor对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { DrawableDescriptor, LayeredDrawableDescriptor } from '@kit.ArkUI';

3. @Entry
4. @Component
5. struct Index {
6. @State drawableDescriptor: DrawableDescriptor | undefined = undefined;

8. private getBackground(): DrawableDescriptor | undefined {
9. let resManager = this.getUIContext().getHostContext()?.resourceManager;
10. // $r('app.media.drawable')需要替换为开发者所需的图像资源文件。
11. let drawable: DrawableDescriptor | undefined = resManager?.getDrawableDescriptor($r('app.media.drawable').id);
12. if (!drawable) {
13. return undefined;
14. }
15. let layeredDrawableDescriptor = (drawable as LayeredDrawableDescriptor).getBackground();
16. return layeredDrawableDescriptor;
17. }

19. aboutToAppear(): void {
20. this.drawableDescriptor = this.getBackground();
21. }

23. build() {
24. RelativeContainer() {
25. if (this.drawableDescriptor) {
26. Image(this.drawableDescriptor)
27. .width(100)
28. .height(100)
29. }
30. }
31. .height('100%')
32. .width('100%')
33. }
34. }
```

### getMask

支持设备PhonePC/2in1TabletTVWearable

getMask(): DrawableDescriptor

获取蒙版的DrawableDescriptor对象。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [DrawableDescriptor](js-apis-arkui-drawabledescriptor.md#drawabledescriptor) | DrawableDescriptor对象。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { DrawableDescriptor, LayeredDrawableDescriptor } from '@kit.ArkUI';

3. @Entry
4. @Component
5. struct Index {
6. @State drawableDescriptor: DrawableDescriptor | undefined = undefined;

8. private getMask(): DrawableDescriptor | undefined {
9. let resManager = this.getUIContext().getHostContext()?.resourceManager;
10. // $r('app.media.drawable')需要替换为开发者所需的图像资源文件。
11. let drawable: DrawableDescriptor | undefined = resManager?.getDrawableDescriptor($r('app.media.drawable').id);
12. if (!drawable) {
13. return undefined;
14. }
15. let layeredDrawableDescriptor = (drawable as LayeredDrawableDescriptor).getMask();
16. return layeredDrawableDescriptor;
17. }

19. aboutToAppear(): void {
20. this.drawableDescriptor = this.getMask();
21. }

23. build() {
24. RelativeContainer() {
25. if (this.drawableDescriptor) {
26. Image(this.drawableDescriptor)
27. .width(100)
28. .height(100)
29. }
30. }
31. .height('100%')
32. .width('100%')
33. }
34. }
```

### getMaskClipPath

支持设备PhonePC/2in1TabletTVWearable

static getMaskClipPath(): string

LayeredDrawableDescriptor的静态方法，获取系统内置的裁切路径参数。

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 返回裁切路径的命令字符串。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { DrawableDescriptor, LayeredDrawableDescriptor } from '@kit.ArkUI';

4. @Entry
5. @Component
6. struct Index {
7. build() {
8. Row() {
9. Column() {
10. // $r('app.media.icon')需要替换为开发者所需的图像资源文件。
11. Image($r('app.media.icon'))
12. .width('200px').height('200px')
13. .clipShape(new Path({commands:LayeredDrawableDescriptor.getMaskClipPath()}))
14. Text(`获取系统内置的裁剪路径参数：`)
15. .fontWeight(800)
16. Text(JSON.stringify(LayeredDrawableDescriptor.getMaskClipPath()))
17. .padding({ left: 20, right: 20 })
18. }.height('100%').justifyContent(FlexAlign.Center)
19. }.width('100%')
20. }
21. }
```

## AnimatedDrawableDescriptor12+

支持设备PhonePC/2in1TabletTVWearable

使用Image组件播放PixelMap数组时传入AnimatedDrawableDescriptor对象，该对象继承自[DrawableDescriptor](js-apis-arkui-drawabledescriptor.md#drawabledescriptor)。

### constructor12+

支持设备PhonePC/2in1TabletTVWearable

constructor(pixelMaps: Array<image.PixelMap>, options?: AnimationOptions)

AnimatedDrawableDescriptor的构造函数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| pixelMaps | Array<[image.PixelMap](arkts-apis-image-pixelmap.md)> | 是 | PixelMap 数组类型参数，存储 PixelMap 图片数据。 |
| options | [AnimationOptions](js-apis-arkui-drawabledescriptor.md#animationoptions12) | 否 | 动画控制选项。 |

## AnimationOptions12+

支持设备PhonePC/2in1TabletTVWearable

用于控制通过Image组件显示的PixelMap数组动画的播放行为。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| duration | number | 否 | 是 | 设置图片数组播放总时间。默认每张图片播放1秒。  取值范围：[0, +∞) |
| iterations | number | 否 | 是 | 设置图片数组播放次数。默认为1，值为-1时表示无限播放，值为0时表示不播放，值大于0时表示播放次数。 |

**示例：**

该示例通过[AnimatedDrawableDescriptor](js-apis-arkui-drawabledescriptor.md#animateddrawabledescriptor12)对象和[AnimationOptions](js-apis-arkui-drawabledescriptor.md#animationoptions12)接口实现了多张图片的动画播放效果。

收起

自动换行

深色代码主题

复制

```typescript
1. import { AnimationOptions, AnimatedDrawableDescriptor } from '@kit.ArkUI';
2. import { image } from '@kit.ImageKit';

4. @Entry
5. @Component
6. struct Example {
7. pixelMaps: Array<image.PixelMap> = [];
8. options: AnimationOptions = { duration: 1000, iterations: -1 };
9. @State animated: AnimatedDrawableDescriptor = new AnimatedDrawableDescriptor(this.pixelMaps, this.options);

11. async aboutToAppear() {
12. // $r('app.media.icon')需要替换为开发者所需的图像资源文件。
13. this.pixelMaps.push(await this.getPixmapFromMedia($r('app.media.icon')));
14. // $r('app.media.cloud1')需要替换为开发者所需的图像资源文件。
15. this.pixelMaps.push(await this.getPixmapFromMedia($r('app.media.cloud1')));
16. this.animated = new AnimatedDrawableDescriptor(this.pixelMaps, this.options);
17. }

19. build() {
20. Column() {
21. Row() {
22. Image(this.animated)
23. }
24. }
25. }

27. private async getPixmapFromMedia(resource: Resource) {
28. let unit8Array = await this.getUIContext().getHostContext()?.resourceManager?.getMediaContent(resource.id);
29. let imageSource = image.createImageSource(unit8Array?.buffer.slice(0, unit8Array.buffer.byteLength));
30. let createPixelMap: image.PixelMap = await imageSource.createPixelMap({
31. desiredPixelFormat: image.PixelMapFormat.RGBA_8888
32. });
33. await imageSource.release();
34. return createPixelMap;
35. }
36. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163554.79758928096041996100542702960838:50001231000000:2800:2ACD7BF619C92C44C9A444C6F3246F255F6CBC4A7EBBA7A1F99B0E87CE917A91.gif)
