---
title: '@ohos.effectKit (图像效果)-ArkTS API-ArkGraphics 2D（方舟2D图形服务）-图形 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-effectkit
generated: '2025-10-18 14:04:47'
---

图像效果模块提供了处理图像的基础能力，包括亮度调节、模糊化、灰度调节和智能取色等。effectKit用于离线处理图像（如pixelmap、png、jpeg）以获得视觉效果，而uiEffect则实时接入渲染服务，针对屏幕帧缓存进行处理以获得动态视觉效果。

该模块提供以下图像效果相关的常用功能：

- [Filter](js-apis-effectkit.md#filter)：效果类，用于添加指定效果到图像源。
- [Color](js-apis-effectkit.md#color)：颜色类，用于保存取色的结果。
- [ColorPicker](js-apis-effectkit.md#colorpicker)：智能取色器。

说明

本模块首批接口从API version 9开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { effectKit }
from "@kit.ArkGraphics2D";
```

## effectKit.createEffect

支持设备PhonePC/2in1TabletTVWearable

createEffect(source: image.PixelMap): Filter

通过传入的PixelMap创建Filter实例。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Image.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| source | [image.PixelMap](arkts-apis-image-pixelmap.md) | 是 | image模块创建的PixelMap实例。可通过图片解码或直接创建获得，具体可见[Image Kit简介](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/image-overview)。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](js-apis-effectkit.md#filter) | 返回不带任何效果的Filter链表头节点，失败时返回null。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from "@kit.ImageKit";
2. import { effectKit } from "@kit.ArkGraphics2D";

4. const color = new ArrayBuffer(96);
5. let opts : image.InitializationOptions = {
6. editable: true,
7. pixelFormat: 3,
8. size: {
9. height: 4,
10. width: 6
11. }
12. }
13. image.createPixelMap(color, opts).then((pixelMap) => {
14. let headFilter = effectKit.createEffect(pixelMap);
15. })
```

## effectKit.createColorPicker

支持设备PhonePC/2in1TabletTVWearable

createColorPicker(source: image.PixelMap): Promise<ColorPicker>

通过传入的PixelMap创建ColorPicker实例，使用Promise异步回调。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Image.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| source | [image.PixelMap](arkts-apis-image-pixelmap.md) | 是 | image模块创建的PixelMap实例。可通过图片解码或直接创建获得，具体可见[Image Kit简介](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/image-overview)。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[ColorPicker](js-apis-effectkit.md#colorpicker)> | Promise对象。返回创建的ColorPicker实例。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Input parameter error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from "@kit.ImageKit";
2. import { effectKit } from "@kit.ArkGraphics2D";
3. import { BusinessError } from "@kit.BasicServicesKit";

5. const color = new ArrayBuffer(96);
6. let opts : image.InitializationOptions = {
7. editable: true,
8. pixelFormat: 3,
9. size: {
10. height: 4,
11. width: 6
12. }
13. }

15. image.createPixelMap(color, opts).then((pixelMap) => {
16. effectKit.createColorPicker(pixelMap).then(colorPicker => {
17. console.info("color picker=" + colorPicker);
18. }).catch( (reason : BusinessError) => {
19. console.error("error=" + reason.message);
20. })
21. })
```

## effectKit.createColorPicker10+

支持设备PhonePC/2in1TabletTVWearable

createColorPicker(source: image.PixelMap, region: Array<number>): Promise<ColorPicker>

通过传入的PixelMap创建选定取色区域的ColorPicker实例，使用Promise异步回调。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Image.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| source | [image.PixelMap](arkts-apis-image-pixelmap.md) | 是 | image模块创建的PixelMap实例。可通过图片解码或直接创建获得，具体可见[Image Kit简介](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/image-overview)。 |
| region | Array<number> | 是 | 指定图片的取色区域。  数组元素个数为4，取值范围为[0, 1]，分别表示图片区域的左、上、右、下位置，图片最左侧和最上侧对应位置0，最右侧和最下侧对应位置1。数组第三个元素需大于第一个元素，第四个元素需大于第二个元素。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[ColorPicker](js-apis-effectkit.md#colorpicker)> | Promise对象。返回创建的ColorPicker实例。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Input parameter error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from "@kit.ImageKit";
2. import { effectKit } from "@kit.ArkGraphics2D";
3. import { BusinessError } from "@kit.BasicServicesKit";

5. const color = new ArrayBuffer(96);
6. let opts : image.InitializationOptions = {
7. editable: true,
8. pixelFormat: 3,
9. size: {
10. height: 4,
11. width: 6
12. }
13. }

15. image.createPixelMap(color, opts).then((pixelMap) => {
16. effectKit.createColorPicker(pixelMap, [0, 0, 1, 1]).then(colorPicker => {
17. console.info("color picker=" + colorPicker);
18. }).catch( (reason : BusinessError) => {
19. console.error("error=" + reason.message);
20. })
21. })
```

## effectKit.createColorPicker

支持设备PhonePC/2in1TabletTVWearable

createColorPicker(source: image.PixelMap, callback: AsyncCallback<ColorPicker>): void

通过传入的PixelMap创建ColorPicker实例，使用callback异步回调。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Image.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| source | [image.PixelMap](arkts-apis-image-pixelmap.md) | 是 | image模块创建的PixelMap实例。可通过图片解码或直接创建获得，具体可见[Image Kit简介](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/image-overview)。 |
| callback | AsyncCallback<[ColorPicker](js-apis-effectkit.md#colorpicker)> | 是 | 回调函数。返回创建的ColorPicker实例。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Input parameter error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from "@kit.ImageKit";
2. import { effectKit } from "@kit.ArkGraphics2D";

4. const color = new ArrayBuffer(96);
5. let opts : image.InitializationOptions = {
6. editable: true,
7. pixelFormat: 3,
8. size: {
9. height: 4,
10. width: 6
11. }
12. }
13. image.createPixelMap(color, opts).then((pixelMap) => {
14. effectKit.createColorPicker(pixelMap, (error, colorPicker) => {
15. if (error) {
16. console.error('Failed to create color picker.');
17. } else {
18. console.info('Succeeded in creating color picker.');
19. }
20. })
21. })
```

## effectKit.createColorPicker10+

支持设备PhonePC/2in1TabletTVWearable

createColorPicker(source: image.PixelMap, region:Array<number>, callback: AsyncCallback<ColorPicker>): void

通过传入的PixelMap创建选定取色区域的ColorPicker实例，使用callback异步回调。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Image.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| source | [image.PixelMap](arkts-apis-image-pixelmap.md) | 是 | image模块创建的PixelMap实例。可通过图片解码或直接创建获得，具体可见[Image Kit简介](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/image-overview)。 |
| region | Array<number> | 是 | 指定图片的取色区域。  数组元素个数为4，取值范围为[0, 1]，数组元素分别表示图片区域的左、上、右、下位置，图片最左侧和最上侧对应位置0，最右侧和最下侧对应位置1。数组第三个元素需大于第一个元素，第四个元素需大于第二个元素。 |
| callback | AsyncCallback<[ColorPicker](js-apis-effectkit.md#colorpicker)> | 是 | 回调函数。返回创建的ColorPicker实例。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Input parameter error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from "@kit.ImageKit";
2. import { effectKit } from "@kit.ArkGraphics2D";

4. const color = new ArrayBuffer(96);
5. let opts : image.InitializationOptions = {
6. editable: true,
7. pixelFormat: 3,
8. size: {
9. height: 4,
10. width: 6
11. }
12. }
13. image.createPixelMap(color, opts).then((pixelMap) => {
14. effectKit.createColorPicker(pixelMap, [0, 0, 1, 1], (error, colorPicker) => {
15. if (error) {
16. console.error('Failed to create color picker.');
17. } else {
18. console.info('Succeeded in creating color picker.');
19. }
20. })
21. })
```

## Color

支持设备PhonePC/2in1TabletTVWearable

颜色类，用于保存取色的结果。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Image.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| red | number | 否 | 否 | 红色分量值，取值范围[0x0, 0xFF]。 |
| green | number | 否 | 否 | 绿色分量值，取值范围[0x0, 0xFF]。 |
| blue | number | 否 | 否 | 蓝色分量值，取值范围[0x0, 0xFF]。 |
| alpha | number | 否 | 否 | 透明通道分量值，取值范围[0x0, 0xFF]。 |

## TileMode14+

支持设备PhonePC/2in1TabletTVWearable

着色器效果平铺模式的枚举。

**系统能力：** SystemCapability.Multimedia.Image.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| CLAMP | 0 | 如果着色器效果超出其原始边界，剩余区域使用着色器的边缘颜色填充。 |
| REPEAT | 1 | 在水平和垂直方向上重复着色器效果。 |
| MIRROR | 2 | 在水平和垂直方向上重复着色器效果，交替镜像图像，以便相邻图像始终接合。 |
| DECAL | 3 | 仅在其原始边界内渲染着色器效果。 |

## ColorPicker

支持设备PhonePC/2in1TabletTVWearable

取色类，用于从一张图像数据中获取它的主要颜色。在调用ColorPicker的方法前，需要先通过[createColorPicker](js-apis-effectkit.md#effectkitcreatecolorpicker)创建一个ColorPicker实例。

### getMainColor

支持设备PhonePC/2in1TabletTVWearable

getMainColor(): Promise<Color>

读取图像主色的颜色值，结果写入[Color](js-apis-effectkit.md#color)里，使用Promise异步回调。该接口通过图像缩放算法，根据周围像素的加权计算，将原图缩小到1个像素以得到主色。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Image.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[Color](js-apis-effectkit.md#color)> | Promise对象。返回图像主色对应的颜色值，失败时返回错误信息。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from "@kit.ImageKit";
2. import { effectKit } from "@kit.ArkGraphics2D";

4. const color = new ArrayBuffer(96);
5. let opts: image.InitializationOptions = {
6. editable: true,
7. pixelFormat: 3,
8. size: {
9. height: 4,
10. width: 6
11. }
12. }
13. image.createPixelMap(color, opts).then((pixelMap) => {
14. effectKit.createColorPicker(pixelMap, (error, colorPicker) => {
15. if (error) {
16. console.error('Failed to create color picker.');
17. } else {
18. console.info('Succeeded in creating color picker.');
19. colorPicker.getMainColor().then(color => {
20. console.info('Succeeded in getting main color.');
21. console.info(`color[ARGB]=${color.alpha},${color.red},${color.green},${color.blue}`);
22. })
23. }
24. })
25. })
```

### getMainColorSync

支持设备PhonePC/2in1TabletTVWearable

getMainColorSync(): Color

读取图像主色的颜色值，结果写入[Color](js-apis-effectkit.md#color)里，使用同步方式返回。该接口通过图像缩放算法，根据周围像素的加权计算，将原图缩小到1个像素以得到主色。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Image.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Color](js-apis-effectkit.md#color) | Color实例，即图像主色对应的颜色值，失败时返回null。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from "@kit.ImageKit";
2. import { effectKit } from "@kit.ArkGraphics2D";

4. const color = new ArrayBuffer(96);
5. let opts : image.InitializationOptions = {
6. editable: true,
7. pixelFormat: 3,
8. size: {
9. height: 4,
10. width: 6
11. }
12. }
13. image.createPixelMap(color, opts).then((pixelMap) => {
14. effectKit.createColorPicker(pixelMap, (error, colorPicker) => {
15. if (error) {
16. console.error('Failed to create color picker.');
17. } else {
18. console.info('Succeeded in creating color picker.');
19. let color = colorPicker.getMainColorSync();
20. console.info('get main color =' + color);
21. }
22. })
23. })
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163112.10121439926681543933898274847985:50001231000000:2800:B70187F913908A989020DEA200FD47E59126C92203A2EBD8349A353685935E09.png)

### getLargestProportionColor10+

支持设备PhonePC/2in1TabletTVWearable

getLargestProportionColor(): Color

读取图像中占比最多的颜色值，结果写入[Color](js-apis-effectkit.md#color)里，使用同步方式返回。该接口使用中位切分算法划分颜色空间，获取占比最多的颜色空间的平均颜色。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Image.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Color](js-apis-effectkit.md#color) | Color实例，即图像占比最多的颜色值，失败时返回null。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from "@kit.ImageKit";
2. import { effectKit } from "@kit.ArkGraphics2D";

4. const color = new ArrayBuffer(96);
5. let opts : image.InitializationOptions = {
6. editable: true,
7. pixelFormat: 3,
8. size: {
9. height: 4,
10. width: 6
11. }
12. }
13. image.createPixelMap(color, opts).then((pixelMap) => {
14. effectKit.createColorPicker(pixelMap, (error, colorPicker) => {
15. if (error) {
16. console.error('Failed to create color picker.');
17. } else {
18. console.info('Succeeded in creating color picker.');
19. let color = colorPicker.getLargestProportionColor();
20. console.info('get largest proportion color =' + color);
21. }
22. })
23. })
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163112.89722937060383664213044825274005:50001231000000:2800:526B3E8255F42440EFD72AE3511E9D91CCC5A5BC45297BA7D2D055BE79450467.png)

### getTopProportionColors12+

支持设备PhonePC/2in1TabletTVWearable

getTopProportionColors(colorCount: number): Array<Color | null>

读取图像占比靠前的颜色值，个数由colorCount指定，结果写入[Color](js-apis-effectkit.md#color)的数组里，使用同步方式返回。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Image.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| colorCount | number | 是 | 需要取主色的个数，取值范围为[1, 10]，向下取整。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Array<[Color](js-apis-effectkit.md#color) | null> | Color数组，即图像占比前colorCount的颜色值数组，按占比排序。  - 当实际读取的特征色个数小于colorCount时，数组大小为实际特征色个数。  - 取色失败或取色个数小于1返回[null]。  - 取色个数大于10视为取前10个。 |

**示例：**

收起

自动换行

深色代码主题

复制

```javascript
1. import { image } from "@kit.ImageKit";
2. import { effectKit } from "@kit.ArkGraphics2D";

4. const color = new ArrayBuffer(96);
5. let opts : image.InitializationOptions = {
6. editable: true,
7. pixelFormat: 3,
8. size: {
9. height: 4,
10. width: 6
11. }
12. }
13. image.createPixelMap(color, opts).then((pixelMap) => {
14. effectKit.createColorPicker(pixelMap, (error, colorPicker) => {
15. if (error) {
16. console.error('Failed to create color picker.');
17. } else {
18. console.info('Succeeded in creating color picker.');
19. let colors = colorPicker.getTopProportionColors(2);
20. for(let index = 0; index < colors.length; index++) {
21. if (colors[index]) {
22. console.info('get top proportion colors: index ' + index + ', color ' + colors[index]);
23. }
24. }
25. }
26. })
27. })
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163112.19428968425504468387481683861350:50001231000000:2800:1120932D473ADF6130FC921F2C6A8896942445C5953C1F8F797B35CA00D175F1.png)

### getHighestSaturationColor10+

支持设备PhonePC/2in1TabletTVWearable

getHighestSaturationColor(): Color

读取图像饱和度最高的颜色值，结果写入[Color](js-apis-effectkit.md#color)里，使用同步方式返回。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Image.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Color](js-apis-effectkit.md#color) | Color实例，即图像饱和度最高的颜色值，失败时返回null。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from "@kit.ImageKit";
2. import { effectKit } from "@kit.ArkGraphics2D";

4. const color = new ArrayBuffer(96);
5. let opts: image.InitializationOptions = {
6. editable: true,
7. pixelFormat: 3,
8. size: {
9. height: 4,
10. width: 6
11. }
12. }
13. image.createPixelMap(color, opts).then((pixelMap) => {
14. effectKit.createColorPicker(pixelMap, (error, colorPicker) => {
15. if (error) {
16. console.error('Failed to create color picker.');
17. } else {
18. console.info('Succeeded in creating color picker.');
19. let color = colorPicker.getHighestSaturationColor();
20. console.info('get highest saturation color =' + color);
21. }
22. })
23. })
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163112.19063211266035825941662974505980:50001231000000:2800:07735238801B4B2FABE340924AEC7852AF3386722666884A28D8D4038135335B.png)

### getAverageColor10+

支持设备PhonePC/2in1TabletTVWearable

getAverageColor(): Color

读取图像平均的颜色值，结果写入[Color](js-apis-effectkit.md#color)里，使用同步方式返回。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Image.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Color](js-apis-effectkit.md#color) | Color实例，即图像平均的颜色值，失败时返回null。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from "@kit.ImageKit";
2. import { effectKit } from "@kit.ArkGraphics2D";

4. const color = new ArrayBuffer(96);
5. let opts: image.InitializationOptions = {
6. editable: true,
7. pixelFormat: 3,
8. size: {
9. height: 4,
10. width: 6
11. }
12. }
13. image.createPixelMap(color, opts).then((pixelMap) => {
14. effectKit.createColorPicker(pixelMap, (error, colorPicker) => {
15. if (error) {
16. console.error('Failed to create color picker.');
17. } else {
18. console.info('Succeeded in creating color picker.');
19. let color = colorPicker.getAverageColor();
20. console.info('get average color =' + color);
21. }
22. })
23. })
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163112.21608145489988310439112824169386:50001231000000:2800:C32076575198BD5C402ACCFA411A090240706F07BCC71CEE509E25FB2F1F86A4.png)

### isBlackOrWhiteOrGrayColor10+

支持设备PhonePC/2in1TabletTVWearable

isBlackOrWhiteOrGrayColor(color: number): boolean

判断图像是否为黑白灰颜色，返回true或false。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Image.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| color | number | 是 | 需要判断是否黑白灰色的颜色值，取值范围[0x0, 0xFFFFFFFF]。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 如果图像为黑白灰颜色，则返回true；否则返回false。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from "@kit.ImageKit";
2. import { effectKit } from "@kit.ArkGraphics2D";

4. const color = new ArrayBuffer(96);
5. let opts: image.InitializationOptions = {
6. editable: true,
7. pixelFormat: 3,
8. size: {
9. height: 4,
10. width: 6
11. }
12. }
13. image.createPixelMap(color, opts).then((pixelMap) => {
14. effectKit.createColorPicker(pixelMap, (error, colorPicker) => {
15. if (error) {
16. console.error('Failed to create color picker.');
17. } else {
18. console.info('Succeeded in creating color picker.');
19. let bJudge = colorPicker.isBlackOrWhiteOrGrayColor(0xFFFFFFFF);
20. console.info('is black or white or gray color[bool](white) =' + bJudge);
21. }
22. })
23. })
```

## Filter

支持设备PhonePC/2in1TabletTVWearable

图像效果类，用于将指定的效果添加到输入图像中。在调用Filter的方法前，需要先通过[createEffect](js-apis-effectkit.md#effectkitcreateeffect)创建一个Filter实例。

### blur

支持设备PhonePC/2in1TabletTVWearable

blur(radius: number): Filter

将模糊效果添加到效果链表中，返回链表的头节点。

说明

该接口为静态模糊接口，为静态图像提供模糊化效果，如果要对组件进行实时渲染的模糊，可以使用[动态模糊](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-blur-effect)。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Image.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| radius | number | 是 | 模糊半径，单位是像素。模糊效果与所设置的值成正比，值越大效果越明显。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](js-apis-effectkit.md#filter) | 返回已添加的图像效果。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from "@kit.ImageKit";
2. import { effectKit } from "@kit.ArkGraphics2D";

4. const color = new ArrayBuffer(96);
5. let opts : image.InitializationOptions = {
6. editable: true,
7. pixelFormat: 3,
8. size: {
9. height: 4,
10. width: 6
11. }
12. };
13. image.createPixelMap(color, opts).then((pixelMap) => {
14. let radius = 5;
15. let headFilter = effectKit.createEffect(pixelMap);
16. if (headFilter != null) {
17. headFilter.blur(radius);
18. }
19. })
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163112.57719396318238902469645735794217:50001231000000:2800:2BEEE50A31F194AC6641787F052A1F57447F917D48288B0D2A4B22FD5CFA0E80.png)

### blur14+

支持设备PhonePC/2in1TabletTVWearable

blur(radius: number, tileMode: TileMode): Filter

将模糊效果添加到效果链表中，返回链表的头节点。

说明

该接口为静态模糊接口，为静态图像提供模糊化效果，如果要对组件进行实时渲染的模糊，可以使用[动态模糊](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-blur-effect)。

**系统能力：** SystemCapability.Multimedia.Image.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| radius | number | 是 | 模糊半径，单位是像素。模糊效果与所设置的值成正比，值越大效果越明显。 |
| tileMode | [TileMode](js-apis-effectkit.md#tilemode14) | 是 | 着色器效果平铺模式。影响图像边缘的模糊效果。目前仅支持CPU渲染，所以目前着色器平铺模式仅支持DECAL。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](js-apis-effectkit.md#filter) | 返回已添加的图像效果。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from "@kit.ImageKit";
2. import { effectKit } from "@kit.ArkGraphics2D";

4. const color = new ArrayBuffer(96);
5. let opts : image.InitializationOptions = {
6. editable: true,
7. pixelFormat: 3,
8. size: {
9. height: 4,
10. width: 6
11. }
12. };
13. image.createPixelMap(color, opts).then((pixelMap) => {
14. let radius = 30;
15. let headFilter = effectKit.createEffect(pixelMap);
16. if (headFilter != null) {
17. headFilter.blur(radius, effectKit.TileMode.DECAL);
18. }
19. })
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163112.47134076283012923513722222639793:50001231000000:2800:4FC0DE5408887205AC76744089654B7EAED27969A5E218D332A46B6729763A10.png)

### invert12+

支持设备PhonePC/2in1TabletTVWearable

invert(): Filter

将反转效果添加到效果链表中，返回链表的头节点。

**系统能力：** SystemCapability.Multimedia.Image.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](js-apis-effectkit.md#filter) | 返回已添加的图像效果。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from "@kit.ImageKit";
2. import { effectKit } from "@kit.ArkGraphics2D";

4. const color = new ArrayBuffer(96);
5. let opts : image.InitializationOptions = {
6. editable: true,
7. pixelFormat: 3,
8. size: {
9. height: 4,
10. width: 6
11. }
12. };
13. image.createPixelMap(color, opts).then((pixelMap) => {
14. let headFilter = effectKit.createEffect(pixelMap);
15. if (headFilter != null) {
16. headFilter.invert();
17. }
18. })
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163112.63976056906026804810557395783012:50001231000000:2800:8E9A825ADC762E6F916A73674A31DC068F08BA23CBBE5F8661FD75F2E5591B42.png)

### setColorMatrix12+

支持设备PhonePC/2in1TabletTVWearable

setColorMatrix(colorMatrix: Array<number>): Filter

将自定义效果添加到效果链表中，返回链表的头节点。

**系统能力：** SystemCapability.Multimedia.Image.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| colorMatrix | Array<number> | 是 | 自定义颜色矩阵。  用于创建效果滤镜的 5x4 大小的矩阵，矩阵元素取值范围为[0, 1]，0和1代表的是矩阵中对应位置的颜色通道的权重，0代表该颜色通道不参与计算，1代表该颜色通道参与计算并保持原始权重。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](js-apis-effectkit.md#filter) | 返回已添加的图像效果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Input parameter error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from "@kit.ImageKit";
2. import { effectKit } from "@kit.ArkGraphics2D";

4. const color = new ArrayBuffer(96);
5. let opts : image.InitializationOptions = {
6. editable: true,
7. pixelFormat: 3,
8. size: {
9. height: 4,
10. width: 6
11. }
12. };
13. image.createPixelMap(color, opts).then((pixelMap) => {
14. let colorMatrix:Array<number> = [
15. 0.2126,0.7152,0.0722,0,0,
16. 0.2126,0.7152,0.0722,0,0,
17. 0.2126,0.7152,0.0722,0,0,
18. 0,0,0,1,0
19. ];
20. let headFilter = effectKit.createEffect(pixelMap);
21. if (headFilter != null) {
22. headFilter.setColorMatrix(colorMatrix);
23. }
24. })
```

### brightness

支持设备PhonePC/2in1TabletTVWearable

brightness(bright: number): Filter

将高亮效果添加到效果链表中，返回链表的头节点。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Image.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| bright | number | 是 | 高亮程度，取值范围在0-1之间，取值为0时图像保持不变。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](js-apis-effectkit.md#filter) | 返回已添加的图像效果。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from "@kit.ImageKit";
2. import { effectKit } from "@kit.ArkGraphics2D";

4. const color = new ArrayBuffer(96);
5. let opts : image.InitializationOptions = {
6. editable: true,
7. pixelFormat: 3,
8. size: {
9. height: 4,
10. width: 6
11. }
12. };
13. image.createPixelMap(color, opts).then((pixelMap) => {
14. let bright = 0.5;
15. let headFilter = effectKit.createEffect(pixelMap);
16. if (headFilter != null) {
17. headFilter.brightness(bright);
18. }
19. })
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163112.94742528714997488131275188180716:50001231000000:2800:1153118F8AA907E089C88AAC6380B468FF57ECFF8066E8F12B37D123A363B148.png)

### grayscale

支持设备PhonePC/2in1TabletTVWearable

grayscale(): Filter

将灰度效果添加到效果链表中，返回链表的头节点。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Image.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Filter](js-apis-effectkit.md#filter) | 返回已添加的图像效果。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from "@kit.ImageKit";
2. import { effectKit } from "@kit.ArkGraphics2D";

4. const color = new ArrayBuffer(96);
5. let opts : image.InitializationOptions = {
6. editable: true,
7. pixelFormat: 3,
8. size: {
9. height: 4,
10. width: 6
11. }
12. };
13. image.createPixelMap(color, opts).then((pixelMap) => {
14. let headFilter = effectKit.createEffect(pixelMap);
15. if (headFilter != null) {
16. headFilter.grayscale();
17. }
18. })
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163112.04697660520382905620862026392945:50001231000000:2800:A8E3B5266415E287209755AA102CC04A8419B11E5E4AF9098232FAA95FD771BB.png)

### getEffectPixelMap11+

支持设备PhonePC/2in1TabletTVWearable

getEffectPixelMap(): Promise<image.PixelMap>

获取已添加链表效果的源图像的image.PixelMap，使用CPU渲染，使用Promise异步回调。

**卡片能力：** 从API version 12开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Image.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<image.PixelMap> | Promise对象。返回已添加链表效果的源图像的image.PixelMap。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from "@kit.ImageKit";
2. import { effectKit } from "@kit.ArkGraphics2D";

4. const color = new ArrayBuffer(96);
5. let opts : image.InitializationOptions = {
6. editable: true,
7. pixelFormat: 3,
8. size: {
9. height: 4,
10. width: 6
11. }
12. };
13. image.createPixelMap(color, opts).then((pixelMap) => {
14. effectKit.createEffect(pixelMap).grayscale().getEffectPixelMap().then(data => {
15. console.info('getPixelBytesNumber = ', data.getPixelBytesNumber());
16. })
17. })
```

### getEffectPixelMap20+

支持设备PhonePC/2in1TabletTVWearable

getEffectPixelMap(useCpuRender : boolean): Promise<image.PixelMap>

获取已添加链表效果的源图像的image.PixelMap，支持指定渲染模式（CPU渲染或者GPU渲染），使用Promise异步回调。

**卡片能力：** 从API version 20开始，该接口支持在ArkTS卡片中使用。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Multimedia.Image.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| useCpuRender | boolean | 是 | 指定渲染模式。true表示使用CPU渲染，false表示使用GPU渲染。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[image.PixelMap](arkts-apis-image-pixelmap.md)> | Promise对象。返回已添加链表效果的源图像的image.PixelMap。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from "@kit.ImageKit";
2. import { effectKit } from "@kit.ArkGraphics2D";

4. const color = new ArrayBuffer(96);
5. let opts : image.InitializationOptions = {
6. editable: true,
7. pixelFormat: 3,
8. size: {
9. height: 4,
10. width: 6
11. }
12. };
13. image.createPixelMap(color, opts).then((pixelMap) => {
14. effectKit.createEffect(pixelMap).grayscale().getEffectPixelMap(false).then(data => {
15. console.info('getPixelBytesNumber = ', data.getPixelBytesNumber());
16. })
17. })
```

### getPixelMap(deprecated)

支持设备PhonePC/2in1TabletTVWearable

getPixelMap(): image.PixelMap

获取已添加链表效果的源图像的image.PixelMap。

说明

此接口从API version 9开始支持，从API version 11开始废弃，推荐使用[getEffectPixelMap](js-apis-effectkit.md#geteffectpixelmap11)。

**系统能力：** SystemCapability.Multimedia.Image.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [image.PixelMap](arkts-apis-image-pixelmap.md) | 已添加效果的源图像的image.PixelMap。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from "@kit.ImageKit";
2. import { effectKit } from "@kit.ArkGraphics2D";

4. const color = new ArrayBuffer(96);
5. let opts : image.InitializationOptions = {
6. editable: true,
7. pixelFormat: 3,
8. size: {
9. height: 4,
10. width: 6
11. }
12. };
13. image.createPixelMap(color, opts).then((pixelMap) => {
14. let pixel = effectKit.createEffect(pixelMap).grayscale().getPixelMap();
15. console.info('getPixelBytesNumber = ', pixel.getPixelBytesNumber());
16. })
```
