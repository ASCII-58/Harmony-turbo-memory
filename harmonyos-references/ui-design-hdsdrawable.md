---
title: hdsDrawable-ArkTS API-UI Design Kit（UI设计套件）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ui-design-hdsdrawable
generated: '2025-10-18 10:57:53'
---

本模块提供图标处理能力，包括对前后景合成、剪切、缩放、描边处理，支持分层图标和单层图标处理。

**起始版本：**5.0.0(12)

## 导入模块

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```javascript
1. import { hdsDrawable }
from '@kit.UIDesignKit';
```

## hdsDrawable.getHdsLayeredIcon

支持设备PhonePC/2in1TabletTV

getHdsLayeredIcon(bundleName: string, layeredDrawableDescriptor: LayeredDrawableDescriptor, size: number, hasBorder?: boolean): image.PixelMap

获取处理后的分层图标接口，可通过该接口获取PixelMap格式的图标，适用于需插入单个图标的场景。分层图标对象以LayeredDrawableDescriptor格式定义，可以通过传入Symbol资源的id或name生成，其中hasBorder参数决定是否为输出的图标添加描边（在线主题场景时不支持设置描边），size参数指定输出图标的尺寸。

LayeredDrawableDescriptor对象：判断的方法是打开对应的Symbol json文件后观察其layered-image属性是否包含类似下面的结构：

收起

自动换行

深色代码主题

复制

```cangjie
1. "layered-image":
2. {
3. "background": "$background_path",
4. "foreground": "$foreground_path"
5. }
```

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.UIDesign.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| bundleName | string | 是 | 与应用绑定，为应用Bundle名称。 |
| layeredDrawableDescriptor | [LayeredDrawableDescriptor](js-apis-arkui-drawabledescriptor.md#layereddrawabledescriptor) | 是 | 需要处理的分层图标数据对象。 |
| size | number | 是 | 接口处理完成后输出的图标对象为正方形，该值表示输出对象的正方形边长，包含描边区域，取值范围：大于0，单位：vp。 |
| hasBorder | boolean | 否 | 是否描边，true：描边，false：不描边，默认false，在线主题场景不支持设置描边。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [image.PixelMap](arkts-apis-image-pixelmap.md) | 接口处理完成后返回的图标数据对象，格式为PixelMap。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](ui-design-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. The value of bundleName is incorrect.  Parameter error. The value of layeredDrawableDescriptor is incorrect.  Parameter error. The value of size is incorrect.  Parameter error. The value of hasBorder is incorrect. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { LayeredDrawableDescriptor } from '@kit.ArkUI';
2. import { hdsDrawable } from '@kit.UIDesignKit';
3. import { image } from '@kit.ImageKit';
4. import { BusinessError } from '@kit.BasicServicesKit';
5. import { resourceManager } from '@kit.LocalizationKit';
6. import { common } from '@kit.AbilityKit';

8. let bundleName: string = 'com.example.uidesignkit';
9. try {
10. // 请在组件内获取context，确保this.getUIContext().getHostContext()返回结果为UIAbilityContext
11. let resManager: resourceManager.ResourceManager = (this.getUIContext().getHostContext() as common.UIAbilityContext)?.resourceManager;
12. let layeredDrawableDescriptor: LayeredDrawableDescriptor =
13. (resManager.getDrawableDescriptor($r('app.media.drawable').id)) as LayeredDrawableDescriptor; // 传入已创建的图片资源
14. let processedIcon: image.PixelMap =
15. hdsDrawable.getHdsLayeredIcon(bundleName, layeredDrawableDescriptor, 48, true);
16. } catch (err) {
17. let message = (err as BusinessError).message;
18. let code = (err as BusinessError).code;
19. console.error(`getHdsLayeredIcon failed, code: ${code}, message: ${message}`);
20. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163335.93214096541913014964089305270422:50001231000000:2800:34472F42586C5EAD21ECAE79102F5C737C93C2D23D711BD92DAAB67BDAE989BA.png "点击放大")

## hdsDrawable.getHdsLayeredIconAsync

支持设备PhonePC/2in1TabletTV

getHdsLayeredIconAsync(bundleName: string, layeredDrawableDescriptor: LayeredDrawableDescriptor, size: number, hasBorder?: boolean): Promise<image.PixelMap>

获取处理后的分层图标接口，使用Promise异步回调。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.UIDesign.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| bundleName | string | 是 | 与应用绑定，为应用Bundle名称。 |
| layeredDrawableDescriptor | [LayeredDrawableDescriptor](js-apis-arkui-drawabledescriptor.md#layereddrawabledescriptor) | 是 | 需要处理的分层图标数据对象。 |
| size | number | 是 | 接口处理完成后输出的图标对象为正方形，该值表示输出对象的正方形边长，包含描边区域，取值范围：大于0，单位：vp。 |
| hasBorder | boolean | 否 | 处理后的图标是否要描边，true：描边，false：不描边，默认false，在线主题场景不支持设置描边。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[image.PixelMap](arkts-apis-image-pixelmap.md)> | Promise对象，接口处理完成后返回的图标数据对象，格式为PixelMap。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](ui-design-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. The value of bundleName is incorrect.  Parameter error. The value of layeredDrawableDescriptor is incorrect.  Parameter error. The value of size is incorrect.  Parameter error. The value of hasBorder is incorrect. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { LayeredDrawableDescriptor } from '@kit.ArkUI';
2. import { hdsDrawable } from '@kit.UIDesignKit';
3. import { image } from '@kit.ImageKit';
4. import { BusinessError } from '@kit.BasicServicesKit';
5. import { resourceManager } from '@kit.LocalizationKit';
6. import { common } from '@kit.AbilityKit';

8. let bundleName: string = 'com.example.uidesignkit';
9. try {
10. // 请在组件内获取context，确保this.getUIContext().getHostContext()返回结果为UIAbilityContext
11. let resManager: resourceManager.ResourceManager = (this.getUIContext().getHostContext() as common.UIAbilityContext)?.resourceManager;
12. let layeredDrawableDescriptor: LayeredDrawableDescriptor =
13. (resManager.getDrawableDescriptor($r('app.media.drawable').id)) as LayeredDrawableDescriptor; // 传入已创建的图片资源

15. hdsDrawable.getHdsLayeredIconAsync(bundleName, layeredDrawableDescriptor, 48, true)
16. .then((data: image.PixelMap) => {
17. let processedIcon: image.PixelMap = data;
18. })
19. .catch((err: BusinessError) => {
20. console.error(`getHdsLayeredIconAsync return error, code: ${err.code}, msg: ${err.message}`);
21. });
22. } catch (err) {
23. let message = (err as BusinessError).message;
24. let code = (err as BusinessError).code;
25. console.error(`getHdsLayeredIconAsync failed, code: ${code}, message: ${message}`);
26. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163335.02512328294869386411327344975595:50001231000000:2800:29B0862BB2E0BCA0412157B67D060E71B3CD6ACB0D1BE2DBD6C39509F14AA662.png "点击放大")

## hdsDrawable.getHdsIcon

支持设备PhonePC/2in1TabletTV

getHdsIcon(bundleName: string, pixelMap: image.PixelMap, size: number, mask: image.PixelMap, hasBorder?: boolean): image.PixelMap

获取处理后的单层图标接口，可通过该接口获取PixelMap格式的图标，适用于需插入单个图标的场景。其中hasBorder参数决定是否为输出的图标添加描边（在线主题场景时不支持设置描边），size参数指定输出图标的尺寸。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.UIDesign.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| bundleName | string | 是 | 与应用绑定，为应用Bundle名称。 |
| pixelMap | [image.PixelMap](arkts-apis-image-pixelmap.md) | 是 | 单层图标数据对象。 |
| size | number | 是 | 接口处理完成后输出的图标对象为正方形，该值表示输出对象的正方形边长，包含描边区域，取值范围：大于0，单位：vp。 |
| mask | [image.PixelMap](arkts-apis-image-pixelmap.md) | 是 | 图标蒙版信息，用于图标剪切处理。 |
| hasBorder | boolean | 否 | 是否描边，true：描边，false：不描边，默认false，在线主题场景不支持设置描边。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [image.PixelMap](arkts-apis-image-pixelmap.md) | 接口处理完成后返回的图标数据对象，格式为PixelMap。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](ui-design-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. The value of bundleName is incorrect.  Parameter error. The value of pixelMap is incorrect.  Parameter error. The value of size is incorrect.  Parameter error. The value of mask is incorrect.  Parameter error. The value of hasBorder is incorrect. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { LayeredDrawableDescriptor, DrawableDescriptor } from '@kit.ArkUI';
2. import { hdsDrawable } from '@kit.UIDesignKit';
3. import { image } from '@kit.ImageKit';
4. import { BusinessError } from '@kit.BasicServicesKit';
5. import { resourceManager } from '@kit.LocalizationKit';
6. import { common } from '@kit.AbilityKit';

8. let bundleName: string = 'com.example.uidesignkit';
9. try {
10. // 请在组件内获取context，确保this.getUIContext().getHostContext()返回结果为UIAbilityContext
11. let resManager: resourceManager.ResourceManager = (this.getUIContext().getHostContext() as common.UIAbilityContext)?.resourceManager;
12. let layeredDrawableDescriptor: LayeredDrawableDescriptor =
13. (resManager.getDrawableDescriptor($r('app.media.drawable').id)) as LayeredDrawableDescriptor; // 传入已创建的图片资源
14. let drawableDescriptor: DrawableDescriptor =
15. (resManager?.getDrawableDescriptor($r('app.media.normal_icon_512').id)) as DrawableDescriptor; // 传入已创建的图片资源
16. let processedIcon: image.PixelMap = hdsDrawable.getHdsIcon(bundleName, drawableDescriptor?.getPixelMap(), 48,
17. layeredDrawableDescriptor?.getMask().getPixelMap(), true);
18. } catch (err) {
19. let message = (err as BusinessError).message;
20. let code = (err as BusinessError).code;
21. console.error(`getHdsIcon failed, code: ${code}, message: ${message}`);
22. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163335.90844087984803274647049078903500:50001231000000:2800:4CCE7EA62613492624CD6A6B24126CF6D574C925C28C0F11D3A775B436507743.png "点击放大")

## hdsDrawable.getHdsIconAsync

支持设备PhonePC/2in1TabletTV

getHdsIconAsync(bundleName: string, pixelMap: image.PixelMap, size: number, mask: image.PixelMap, hasBorder?: boolean): Promise<image.PixelMap>

获取处理后的单层图标接口，使用Promise异步回调。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.UIDesign.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| bundleName | string | 是 | 与应用绑定，为应用Bundle名称。 |
| pixelMap | [image.PixelMap](arkts-apis-image-pixelmap.md) | 是 | 单层图标数据对象。 |
| size | number | 是 | 接口处理完成后输出的图标对象为正方形，该值表示输出对象的正方形边长，包含描边区域，取值范围：大于0，单位：vp。 |
| mask | [image.PixelMap](arkts-apis-image-pixelmap.md) | 是 | 图标蒙版信息，用于图标剪切处理。 |
| hasBorder | boolean | 否 | 处理后的图标是否要描边，true：描边，false：不描边，默认false，在线主题场景不支持设置描边。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[image.PixelMap](arkts-apis-image-pixelmap.md)> | Promise对象，接口处理完成后返回的图标数据对象，格式为PixelMap。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](ui-design-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. The value of bundleName is incorrect.  Parameter error. The value of pixelMap is incorrect.  Parameter error. The value of size is incorrect.  Parameter error. The value of mask is incorrect.  Parameter error. The value of hasBorder is incorrect. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { LayeredDrawableDescriptor, DrawableDescriptor } from '@kit.ArkUI';
2. import { hdsDrawable } from '@kit.UIDesignKit';
3. import { image } from '@kit.ImageKit';
4. import { BusinessError } from '@kit.BasicServicesKit';
5. import { resourceManager } from '@kit.LocalizationKit';
6. import { common } from '@kit.AbilityKit';

8. let bundleName: string = 'com.example.uidesignkit';
9. try {
10. // 请在组件内获取context，确保this.getUIContext().getHostContext()返回结果为UIAbilityContext
11. let resManager: resourceManager.ResourceManager = (this.getUIContext().getHostContext() as common.UIAbilityContext)?.resourceManager;
12. let layeredDrawableDescriptor: LayeredDrawableDescriptor =
13. (resManager.getDrawableDescriptor($r('app.media.drawable').id)) as LayeredDrawableDescriptor; // 传入已创建的图片资源
14. let drawableDescriptor: DrawableDescriptor =
15. (resManager?.getDrawableDescriptor($r('app.media.normal_icon_512').id)) as DrawableDescriptor; // 传入已创建的图片资源

17. hdsDrawable.getHdsIconAsync(bundleName, drawableDescriptor?.getPixelMap(), 48,
18. layeredDrawableDescriptor?.getMask().getPixelMap(), true)
19. .then((data: image.PixelMap) => {
20. let processedIcon: image.PixelMap = data;
21. })
22. .catch((err: BusinessError) => {
23. console.error(`getHdsIconAsync return error, code: ${err.code}, msg: ${err.message}`);
24. });
25. } catch (err) {
26. let message = (err as BusinessError).message;
27. let code = (err as BusinessError).code;
28. console.error(`getHdsIconAsync failed, code: ${code}, message: ${message}`);
29. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163335.13634726929753622204033011958086:50001231000000:2800:8D4ECFF70F7AE94AAECB2C03764972637D59F8E2655DE2E76EE873F3EF341942.png "点击放大")

## hdsDrawable.getHdsLayeredIcons

支持设备PhonePC/2in1TabletTV

getHdsLayeredIcons(icons: Array<LayeredIcon>, options: Options): Promise<Array<ProcessedIcon>>

批量获取处理后的分层图标接口，使用Promise异步回调。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.UIDesign.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| icons | Array<[LayeredIcon](ui-design-hdsdrawable.md#section1136318361562)> | 是 | 待处理的分层图标数据集合。 |
| options | [Options](ui-design-hdsdrawable.md#section92509381814) | 是 | 处理分层图标的配置项信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Array<[ProcessedIcon](ui-design-hdsdrawable.md#section4191115014127)>> | Promise对象，返回处理后的图像数据集合。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](ui-design-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. The value of icons is incorrect.  Parameter error. The value of size is incorrect.  Parameter error. The value of hasBorder is incorrect.  Parameter error. The value of parallelNumber is incorrect. |
| 1012600001 | Task is busy. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { LayeredDrawableDescriptor } from '@kit.ArkUI';
2. import { hdsDrawable } from '@kit.UIDesignKit';
3. import { BusinessError } from '@kit.BasicServicesKit';
4. import { resourceManager } from '@kit.LocalizationKit';
5. import { common } from '@kit.AbilityKit';

7. let bundleName: string = 'com.example.uidesignkit';
8. let options: hdsDrawable.Options = {
9. size: 48,
10. hasBorder: true,
11. parallelNumber: 4
12. };

14. try {
15. // 请在组件内获取context，确保this.getUIContext().getHostContext()返回结果为UIAbilityContext
16. let resManager: resourceManager.ResourceManager = (this.getUIContext().getHostContext() as common.UIAbilityContext)?.resourceManager;
17. let layeredDrawableDescriptor: LayeredDrawableDescriptor =
18. (resManager.getDrawableDescriptor($r('app.media.drawable').id)) as LayeredDrawableDescriptor; // 传入已创建的图片资源
19. let layeredIcons: Array<hdsDrawable.LayeredIcon> = [];
20. for (let i = 0; i < 10; i++) {
21. layeredIcons.push({
22. bundleName: `${bundleName}-${i}`,
23. layeredDrawableDescriptor: layeredDrawableDescriptor
24. });
25. }

27. hdsDrawable.getHdsLayeredIcons(layeredIcons, options)
28. .then((data: Array<hdsDrawable.ProcessedIcon>) => {
29. console.info(`getHdsLayeredIcons data size: ${data.length}`);
30. let processedIconList: Array<hdsDrawable.ProcessedIcon> = data;
31. })
32. .catch((err: BusinessError) => {
33. console.error(`getHdsLayeredIcons error, code: ${err.code}, msg: ${err.message}`);
34. });
35. } catch (err) {
36. let message = (err as BusinessError).message;
37. let code = (err as BusinessError).code;
38. console.error(`getHdsLayeredIcons failed, code: ${code}, message: ${message}`);
39. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163335.95259561295455139419816710537205:50001231000000:2800:ED04401F436BC76F8D2C72D3ADFABDB0CB2B9E8CE71403E4EBE089796B056413.png "点击放大")

## hdsDrawable.getHdsIcons

支持设备PhonePC/2in1TabletTV

getHdsIcons(icons: Array<Icon>, mask: image.PixelMap, options: Options): Promise<Array<ProcessedIcon>>

批量获取处理后的单层图标接口，使用Promise异步回调。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.UIDesign.Core

**起始版本：**5.0.0(12)

**参数：**

| **参数名** | **类型** | 必填 | **说明** |
| --- | --- | --- | --- |
| icons | Array<[Icon](ui-design-hdsdrawable.md#section130910562134)> | 是 | 待处理的单层图标数据集合。 |
| mask | [image.PixelMap](arkts-apis-image-pixelmap.md) | 是 | 图标蒙版信息，用于图标剪切处理。 |
| options | [Options](ui-design-hdsdrawable.md#section92509381814) | 是 | 处理单层图标的配置项信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Array<[ProcessedIcon](ui-design-hdsdrawable.md#section4191115014127)>> | Promise对象，返回处理后的图像数据集合。 |

**错误码：**

以下错误码的详细介绍请参见[ArkTS API错误码](ui-design-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. The value of icons is incorrect.  Parameter error. The value of mask is incorrect.  Parameter error. The value of size is incorrect.  Parameter error. The value of hasBorder is incorrect.  Parameter error. The value of parallelNumber is incorrect. |
| 1012600001 | Task is busy. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { LayeredDrawableDescriptor, DrawableDescriptor } from '@kit.ArkUI';
2. import { hdsDrawable } from '@kit.UIDesignKit';
3. import { BusinessError } from '@kit.BasicServicesKit';
4. import { resourceManager } from '@kit.LocalizationKit';
5. import { common } from '@kit.AbilityKit';

7. let bundleName: string = 'com.example.uidesignkit';
8. let options: hdsDrawable.Options = {
9. size: 48,
10. hasBorder: true,
11. parallelNumber: 4
12. };

14. try {
15. // 请在组件内获取context，确保this.getUIContext().getHostContext()返回结果为UIAbilityContext
16. let resManager: resourceManager.ResourceManager = (this.getUIContext().getHostContext() as common.UIAbilityContext)?.resourceManager;
17. let layeredDrawableDescriptor: LayeredDrawableDescriptor =
18. (resManager.getDrawableDescriptor($r('app.media.drawable')
19. .id)) as LayeredDrawableDescriptor; // 传入已创建的图片资源
20. let drawableDescriptor: DrawableDescriptor =
21. (resManager?.getDrawableDescriptor($r('app.media.normal_icon_512').id)) as DrawableDescriptor; // 传入已创建的图片资源
22. let icons: Array<hdsDrawable.Icon> = [];
23. for (let i = 0; i < 10; i++) {
24. icons.push({
25. bundleName: `${bundleName}-${i}`,
26. pixelMap: drawableDescriptor.getPixelMap()
27. });
28. }

30. hdsDrawable.getHdsIcons(icons, layeredDrawableDescriptor.getMask().getPixelMap(), options)
31. .then((data: Array<hdsDrawable.ProcessedIcon>) => {
32. console.info(`getHdsIcons data size: ${data.length}`);
33. let processedIconList: Array<hdsDrawable.ProcessedIcon> = data;
34. })
35. .catch((err: BusinessError) => {
36. console.error(`getHdsIcons error, code: ${err.code}, msg: ${err.message}`);
37. });
38. } catch (err) {
39. let message = (err as BusinessError).message;
40. let code = (err as BusinessError).code;
41. console.error(`getHdsIcons failed, code: ${code}, message: ${message}`);
42. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163335.01152137855396696453311840491710:50001231000000:2800:82E06EE1695B18C96B81F48193B58BCB20D48EA17FD39AF995EED25169142D5D.png "点击放大")

## LayeredIcon

支持设备PhonePC/2in1TabletTV

分层图标数据对象。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.UIDesign.Core

**起始版本：**5.0.0(12)

**参数：**

| 名称 | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| bundleName | string | 否 | 否 | 应用Bundle名称。 |
| layeredDrawableDescriptor | [LayeredDrawableDescriptor](js-apis-arkui-drawabledescriptor.md#layereddrawabledescriptor) | 否 | 否 | 需要处理的分层图标数据对象。 |

## Options

支持设备PhonePC/2in1TabletTV

图标数据处理接口对应的配置项信息。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.UIDesign.Core

**起始版本：**5.0.0(12)

**参数：**

| 名称 | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| size | number | 否 | 否 | 接口处理完成后输出的图标对象为正方形，该值表示输出对象的正方形边长，包含描边区域，取值范围：大于0，单位：vp。 |
| hasBorder | boolean | 否 | 是 | 是否描边，true：描边，false：不描边，默认false，在线主题场景不支持设置描边。 |
| parallelNumber | number | 否 | 是 | 批量处理图标数据的并发数量，默认（推荐）：4，最大10。 |

## ProcessedIcon

支持设备PhonePC/2in1TabletTV

处理后的图标对象。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.UIDesign.Core

**起始版本：**5.0.0(12)

**参数：**

| 名称 | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| bundleName | string | 是 | 否 | 应用Bundle名称。 |
| pixelMap | [image.PixelMap](arkts-apis-image-pixelmap.md) | 是 | 否 | 接口处理完成后返回的图标数据对象，格式为PixelMap。 |

## Icon

支持设备PhonePC/2in1TabletTV

单层图标数据对象。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.UIDesign.Core

**起始版本：**5.0.0(12)

**参数：**

| 名称 | **类型** | 只读 | 可选 | **说明** |
| --- | --- | --- | --- | --- |
| bundleName | string | 否 | 否 | 应用Bundle名称。 |
| pixelMap | [image.PixelMap](arkts-apis-image-pixelmap.md) | 否 | 否 | 单层图标数据对象。 |
