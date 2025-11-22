---
title: '@ohos.arkui.componentSnapshot (组件截图)-UI界面-ArkTS API-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-arkui-componentsnapshot
generated: '2025-10-18 03:35:38'
---

本模块提供获取组件截图的能力，包括已加载的组件的截图和没有加载的组件的截图。组件截图只能够截取组件大小的区域，如果组件的绘制超出了它的区域，或子组件的绘制超出了父组件的区域，这些在组件区域外绘制的内容不会在截图中呈现。兄弟节点堆叠在组件区域内，截图不会显示兄弟组件。

缩放、平移、旋转等图形变换属性只对被截图组件的子组件生效；对目标组件本身应用图形变换属性不生效，显示的是还是图形变换前的效果。

组件截图典型使用场景（如长截图）及最佳实践请参考[使用组件截图](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-uicontext-component-snapshot)。

说明

- 本模块首批接口从API version 10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 对于使用[XComponent](ts-basic-components-xcomponent.md)的场景，例如：Video或者相机流媒体展示类组件，不建议使用组件截图相关接口，建议从[surface](arkts-apis-image-f.md#imagecreatepixelmapfromsurface11)直接获取图片。
- 如果组件自身内容不能填满组件大小区域，那么剩余位置截图返回的内容为透明像素。如果组件使用了[图像效果](ts-universal-attributes-image-effect.md)类属性或其他的效果类属性，则可能产生非用户预期的截图结果。请排查是否需要填充组件透明内容区域，或使用[窗口截图](arkts-apis-window-window.md#snapshot9)替代。
- 示例效果请以真机运行为准，当前 DevEco Studio预览器不支持。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { componentSnapshot }
from '@kit.ArkUI';
```

## componentSnapshot.get(deprecated)

支持设备PhonePC/2in1TabletTVWearable

get(id: string, callback: AsyncCallback<image.PixelMap>, options?: SnapshotOptions): void

获取已加载的组件的截图，传入组件的[组件标识](ts-universal-attributes-component-id.md)，找到对应组件进行截图。通过回调返回结果。

说明

从API version 18开始废弃，建议使用[UIContext](arkts-apis-uicontext-uicontext.md)中的[getComponentSnapshot](arkts-apis-uicontext-uicontext.md#getcomponentsnapshot12)获取[ComponentSnapshot](arkts-apis-uicontext-componentsnapshot.md)实例，再通过此实例调用替代方法[get](arkts-apis-uicontext-componentsnapshot.md#get12)。

从API version 12开始，可以通过使用[UIContext](arkts-apis-uicontext-uicontext.md)中的[getComponentSnapshot](arkts-apis-uicontext-uicontext.md#getcomponentsnapshot12)方法获取当前UI上下文关联的[ComponentSnapshot](arkts-apis-uicontext-componentsnapshot.md)对象。

截图会获取最近一帧的绘制内容。如果在组件触发更新的同时调用截图，更新的渲染内容不会被截取到，截图会返回上一帧的绘制内容。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | 目标组件的[组件标识](ts-universal-attributes-component-id.md)。 |
| callback | [AsyncCallback](js-apis-base.md#asynccallback)<image.[PixelMap](arkts-apis-image-pixelmap.md)> | 是 | 截图返回结果的回调。 |
| options12+ | [SnapshotOptions](js-apis-arkui-componentsnapshot.md#snapshotoptions12) | 否 | 截图相关的自定义参数。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2.Incorrect parameters types; 3. Parameter verification failed. |
| 100001 | Invalid ID. |

说明

直接使用componentSnapshot可能导致[UI上下文不明确](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-global-interface#ui上下文不明确)的问题，建议使用getUIContext()获取[UIContext](arkts-apis-uicontext-uicontext.md)实例，并使用[getComponentSnapshot](arkts-apis-uicontext-uicontext.md#getcomponentsnapshot12)获取绑定实例的componentSnapshot。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { componentSnapshot } from '@kit.ArkUI';
2. import { image } from '@kit.ImageKit';

4. @Entry
5. @Component
6. struct SnapshotExample {
7. @State pixmap: image.PixelMap | undefined = undefined

9. build() {
10. Column() {
11. Row() {
12. Image(this.pixmap).width(200).height(200).border({ color: Color.Black, width: 2 }).margin(5)
13. Image($r('app.media.img')).autoResize(true).width(200).height(200).margin(5).id("root")
14. }
15. Button("click to generate UI snapshot")
16. .onClick(() => {
17. // 建议使用this.getUIContext().getComponentSnapshot().get()
18. componentSnapshot.get("root", (error: Error, pixmap: image.PixelMap) => {
19. if (error) {
20. console.error("error: " + JSON.stringify(error))
21. return;
22. }
23. this.pixmap = pixmap
24. }, {scale : 2, waitUntilRenderFinished : true})
25. }).margin(10)
26. }
27. .width('100%')
28. .height('100%')
29. .alignItems(HorizontalAlign.Center)
30. }
31. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163448.67160901344251663424619366446906:50001231000000:2800:3B3687E393D29CD508A1A915F7FC45620734B220663B09ED1375B9B392B4ABF2.gif)

## componentSnapshot.get(deprecated)

支持设备PhonePC/2in1TabletTVWearable

get(id: string, options?: SnapshotOptions): Promise<image.PixelMap>

获取已加载的组件的截图，传入组件的[组件标识](ts-universal-attributes-component-id.md)，找到对应组件进行截图。通过Promise返回结果。

说明

- 从API version 18开始废弃，建议使用[UIContext](arkts-apis-uicontext-uicontext.md)中的[getComponentSnapshot](arkts-apis-uicontext-uicontext.md#getcomponentsnapshot12)获取[ComponentSnapshot](arkts-apis-uicontext-componentsnapshot.md)实例，再通过此实例调用替代方法[get](arkts-apis-uicontext-componentsnapshot.md#get12-1)。
- 从API version 12开始，可以通过使用[UIContext](arkts-apis-uicontext-uicontext.md)中的[getComponentSnapshot](arkts-apis-uicontext-uicontext.md#getcomponentsnapshot12)方法获取当前UI上下文关联的[ComponentSnapshot](arkts-apis-uicontext-componentsnapshot.md)对象。
- 截图会获取最近一帧的绘制内容。如果在组件触发更新的同时调用截图，更新的渲染内容不会被截取到，截图会返回上一帧的绘制内容。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | 目标组件的[组件标识](ts-universal-attributes-component-id.md)。 |
| options12+ | [SnapshotOptions](js-apis-arkui-componentsnapshot.md#snapshotoptions12) | 否 | 截图相关的自定义参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<image.[PixelMap](arkts-apis-image-pixelmap.md)> | 截图返回的结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2.Incorrect parameters types; 3. Parameter verification failed. |
| 100001 | Invalid ID. |

说明

直接使用componentSnapshot可能导致[UI上下文不明确](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-global-interface#ui上下文不明确)的问题，建议使用getUIContext()获取[UIContext](arkts-apis-uicontext-uicontext.md)实例，并使用[getComponentSnapshot](arkts-apis-uicontext-uicontext.md#getcomponentsnapshot12)获取绑定实例的componentSnapshot。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { componentSnapshot } from '@kit.ArkUI';
2. import { image } from '@kit.ImageKit';

4. @Entry
5. @Component
6. struct SnapshotExample {
7. @State pixmap: image.PixelMap | undefined = undefined

9. build() {
10. Column() {
11. Row() {
12. Image(this.pixmap).width(200).height(200).border({ color: Color.Black, width: 2 }).margin(5)
13. Image($r('app.media.img')).autoResize(true).width(200).height(200).margin(5).id("root")
14. }
15. Button("click to generate UI snapshot")
16. .onClick(() => {
17. // 建议使用this.getUIContext().getComponentSnapshot().get()
18. componentSnapshot.get("root", {scale : 2, waitUntilRenderFinished : true})
19. .then((pixmap: image.PixelMap) => {
20. this.pixmap = pixmap
21. }).catch((err:Error) => {
22. console.error("error: " + err)
23. })
24. }).margin(10)
25. }
26. .width('100%')
27. .height('100%')
28. .alignItems(HorizontalAlign.Center)
29. }
30. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163448.62326227559104100913414533247870:50001231000000:2800:7F1058DA84018D06E05107432A0DB605EDEB1E97531A7E51A0DB120DF9A11547.gif)

## componentSnapshot.createFromBuilder(deprecated)

支持设备PhonePC/2in1TabletTVWearable

createFromBuilder(builder: CustomBuilder, callback: AsyncCallback<image.PixelMap>, delay?: number, checkImageStatus?: boolean, options?: SnapshotOptions): void

在应用后台渲染CustomBuilder自定义组件，并输出其截图。通过回调返回结果并支持在回调中获取离屏组件绘制区域坐标和大小。

说明

- 从API version 18开始废弃，建议使用[UIContext](arkts-apis-uicontext-uicontext.md)中的[getComponentSnapshot](arkts-apis-uicontext-uicontext.md#getcomponentsnapshot12)获取[ComponentSnapshot](arkts-apis-uicontext-componentsnapshot.md)实例，再通过此实例调用替代方法[createFromBuilder](arkts-apis-uicontext-componentsnapshot.md#createfrombuilder12)。
- 从API version 12开始，可以通过使用[UIContext](arkts-apis-uicontext-uicontext.md)中的[getComponentSnapshot](arkts-apis-uicontext-uicontext.md#getcomponentsnapshot12)方法获取当前UI上下文关联的[ComponentSnapshot](arkts-apis-uicontext-componentsnapshot.md)对象。
- 由于需要等待组件构建、渲染成功，离屏截图的回调有500ms以内的延迟。
- builder中的组件不支持设置动画相关的属性，如[transition](ts-transition-animation-component.md)。
- 部分执行耗时任务的组件可能无法及时在截图前加载完成，因此会截取不到加载成功后的图像。例如：加载网络图片的[Image](ts-basic-components-image.md)组件、[Web](arkts-basic-components-web.md)组件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| builder | [CustomBuilder](ts-types.md#custombuilder8) | 是 | 自定义组件构建函数。  **说明：** 不支持全局builder。  builder的根组件宽高为0时，截图操作会失败并抛出100001错误码。 |
| callback | [AsyncCallback](js-apis-base.md#asynccallback)<image.[PixelMap](arkts-apis-image-pixelmap.md)> | 是 | 截图返回结果的回调。支持在回调中获取离屏组件绘制区域坐标和大小。 |
| delay12+ | number | 否 | 指定触发截图指令的延迟时间。当布局中使用了图片组件时，需要指定延迟时间，以便系统解码图片资源。资源越大，解码需要的时间越长，建议尽量使用不需要解码的PixelMap资源。  当使用PixelMap资源或对Image组件设置syncLoad为true时，可以配置delay为0，强制不等待触发截图。该延迟时间并非指接口从调用到返回的时间，由于系统需要对传入的builder进行临时离屏构建，因此返回的时间通常要比该延迟时间长。  **说明：** 截图接口传入的builder中，不应使用状态变量控制子组件的构建，如果必须要使用，在调用截图接口时，也不应再有变化，以避免出现截图不符合预期的情况。  默认值：300  单位：毫秒  取值范围：[0, +∞)，小于0时按默认值处理。 |
| checkImageStatus12+ | boolean | 否 | 指定是否允许在截图之前，校验图片解码状态。如果为true，则会在截图之前检查所有Image组件是否已经解码完成。为false，则不会校验图片解码状态。如果没有完成检查，则会放弃截图并返回异常。  默认值：false |
| options12+ | [SnapshotOptions](js-apis-arkui-componentsnapshot.md#snapshotoptions12) | 否 | 截图相关的自定义参数。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2.Incorrect parameters types; 3. Parameter verification failed. |
| 100001 | The builder is not a valid build function. |
| 160001 | An image component in builder is not ready for taking a snapshot. The check for the ready state is required when the checkImageStatus option is enabled. |

说明

直接使用componentSnapshot可能导致[UI上下文不明确](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-global-interface#ui上下文不明确)的问题，建议使用getUIContext()获取[UIContext](arkts-apis-uicontext-uicontext.md)实例，并使用[getComponentSnapshot](arkts-apis-uicontext-uicontext.md#getcomponentsnapshot12)获取绑定实例的componentSnapshot。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { componentSnapshot } from '@kit.ArkUI';
2. import { image } from '@kit.ImageKit';

4. @Entry
5. @Component
6. struct OffscreenSnapshotExample {
7. @State pixmap: image.PixelMap | undefined = undefined

9. @Builder
10. RandomBuilder() {
11. Flex({ direction: FlexDirection.Column, justifyContent: FlexAlign.Center, alignItems: ItemAlign.Center }) {
12. Text('Test menu item 1')
13. .fontSize(20)
14. .width(100)
15. .height(50)
16. .textAlign(TextAlign.Center)
17. Divider().height(10)
18. Text('Test menu item 2')
19. .fontSize(20)
20. .width(100)
21. .height(50)
22. .textAlign(TextAlign.Center)
23. }
24. .width(100)
25. .id("builder")
26. }

28. build() {
29. Column() {
30. Button("click to generate offscreen UI snapshot")
31. .onClick(() => {
32. // 建议使用this.getUIContext().getComponentSnapshot().createFromBuilder()
33. componentSnapshot.createFromBuilder(()=>{this.RandomBuilder()},
34. (error: Error, pixmap: image.PixelMap) => {
35. if(error){
36. console.error("error: " + JSON.stringify(error))
37. return;
38. }
39. this.pixmap = pixmap
40. // 保存pixmap到文件中
41. // ....
42. // 获取组件大小和位置
43. let info = this.getUIContext().getComponentUtils().getRectangleById("builder")
44. console.info(info.size.width + ' ' + info.size.height + ' ' + info.localOffset.x + ' ' + info.localOffset.y + ' ' + info.windowOffset.x + ' ' + info.windowOffset.y)
45. }, 320, true, {scale : 2, waitUntilRenderFinished : true})
46. })
47. Image(this.pixmap)
48. .margin(10)
49. .height(200)
50. .width(200)
51. .border({ color: Color.Black, width: 2 })
52. }.width('100%').margin({ left: 10, top: 5, bottom: 5 }).height(300)
53. }
54. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163448.10685717525584327485995818483447:50001231000000:2800:AA99E6FCF701B51B085E1C7F99BF90995E2578C19EEBF75D82A207736E593B57.gif)

## componentSnapshot.createFromBuilder(deprecated)

支持设备PhonePC/2in1TabletTVWearable

createFromBuilder(builder: CustomBuilder, delay?: number, checkImageStatus?: boolean, options?: SnapshotOptions): Promise<image.PixelMap>

在应用后台渲染CustomBuilder自定义组件，并输出其截图。通过Promise返回结果并支持获取离屏组件绘制区域坐标和大小。

说明

从API version 18开始废弃，建议使用[UIContext](arkts-apis-uicontext-uicontext.md)中的[getComponentSnapshot](arkts-apis-uicontext-uicontext.md#getcomponentsnapshot12)获取[ComponentSnapshot](arkts-apis-uicontext-componentsnapshot.md)实例，再通过此实例调用替代方法[createFromBuilder](arkts-apis-uicontext-componentsnapshot.md#createfrombuilder12-1)。

从API version 12开始，可以通过使用[UIContext](arkts-apis-uicontext-uicontext.md)中的[getComponentSnapshot](arkts-apis-uicontext-uicontext.md#getcomponentsnapshot12)方法获取当前UI上下文关联的[ComponentSnapshot](arkts-apis-uicontext-componentsnapshot.md)对象。

由于需要等待组件构建、渲染成功，离屏截图的回调有500ms以内的延迟。

builder中的组件不支持设置动画相关的属性，如[transition](ts-transition-animation-component.md)。

部分执行耗时任务的组件可能无法及时在截图前加载完成，因此会截取不到加载成功后的图像。例如：加载网络图片的[Image](ts-basic-components-image.md)组件、[Web](arkts-basic-components-web.md)组件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| builder | [CustomBuilder](ts-types.md#custombuilder8) | 是 | 自定义组件构建函数。  **说明：** 不支持全局builder。  builder的根组件宽高为0时，截图操作会失败并抛出100001错误码。 |
| delay12+ | number | 否 | 指定触发截图指令的延迟时间。当布局中使用了图片组件时，需要指定延迟时间，以便系统解码图片资源。资源越大，解码需要的时间越长，建议尽量使用不需要解码的PixelMap资源。  当使用PixelMap资源或对Image组件设置syncLoad为true时，可以配置delay为0，强制不等待触发截图。该延迟时间并非指接口从调用到返回的时间，由于系统需要对传入的builder进行临时离屏构建，因此返回的时间通常要比该延迟时间长。  **说明：** 截图接口传入的builder中，不应使用状态变量控制子组件的构建，如果必须要使用，在调用截图接口时，也不应再有变化，以避免出现截图不符合预期的情况。  默认值：300  单位：毫秒 |
| checkImageStatus12+ | boolean | 否 | 指定是否允许在截图之前，校验图片解码状态。如果为true，则会在截图之前检查所有Image组件是否已经解码完成。为false，则不会校验图片解码状态。如果没有完成检查，则会放弃截图并返回异常。  默认值：false |
| options12+ | [SnapshotOptions](js-apis-arkui-componentsnapshot.md#snapshotoptions12) | 否 | 截图相关的自定义参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<image.[PixelMap](arkts-apis-image-pixelmap.md)> | 截图返回的结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2.Incorrect parameters types; 3. Parameter verification failed. |
| 100001 | The builder is not a valid build function. |
| 160001 | An image component in builder is not ready for taking a snapshot. The check for the ready state is required when the checkImageStatus option is enabled. |

说明

直接使用componentSnapshot可能导致[UI上下文不明确](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-global-interface#ui上下文不明确)的问题，建议使用getUIContext()获取[UIContext](arkts-apis-uicontext-uicontext.md)实例，并使用[getComponentSnapshot](arkts-apis-uicontext-uicontext.md#getcomponentsnapshot12)获取绑定实例的componentSnapshot。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { componentSnapshot } from '@kit.ArkUI'
2. import { image } from '@kit.ImageKit'

4. @Entry
5. @Component
6. struct OffscreenSnapshotExample {
7. @State pixmap: image.PixelMap | undefined = undefined

9. @Builder
10. RandomBuilder() {
11. Flex({ direction: FlexDirection.Column, justifyContent: FlexAlign.Center, alignItems: ItemAlign.Center }) {
12. Text('Test menu item 1')
13. .fontSize(20)
14. .width(100)
15. .height(50)
16. .textAlign(TextAlign.Center)
17. Divider().height(10)
18. Text('Test menu item 2')
19. .fontSize(20)
20. .width(100)
21. .height(50)
22. .textAlign(TextAlign.Center)
23. }
24. .width(100)
25. .id("builder")
26. }

28. build() {
29. Column() {
30. Button("click to generate offscreen UI snapshot")
31. .onClick(() => {
32. // 建议使用this.getUIContext().getComponentSnapshot().createFromBuilder()
33. componentSnapshot.createFromBuilder(()=>{this.RandomBuilder()}, 320, true, {scale : 2, waitUntilRenderFinished : true})
34. .then((pixmap: image.PixelMap) => {
35. this.pixmap = pixmap
36. // 保存pixmap到文件中
37. // ....
38. // 获取组件大小和位置
39. let info = this.getUIContext().getComponentUtils().getRectangleById("builder")
40. console.info(info.size.width + ' ' + info.size.height + ' ' + info.localOffset.x + ' ' + info.localOffset.y + ' ' + info.windowOffset.x + ' ' + info.windowOffset.y)
41. }).catch((err:Error) => {
42. console.error("error: " + err)
43. })
44. })
45. Image(this.pixmap)
46. .margin(10)
47. .height(200)
48. .width(200)
49. .border({ color: Color.Black, width: 2 })
50. }.width('100%').margin({ left: 10, top: 5, bottom: 5 }).height(300)
51. }
52. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163448.90910963789865451067483272390188:50001231000000:2800:40FC514F7D8B573B36B8C952AFE162A82E60A4C96A83FE35A1CB1EAE7FED46A3.gif)

## componentSnapshot.getSync12+

支持设备PhonePC/2in1TabletTVWearable

getSync(id: string, options?: SnapshotOptions): image.PixelMap

获取已加载的组件的截图，传入组件的[组件标识](ts-universal-attributes-component-id.md)，找到对应组件进行截图。同步等待截图完成返回[PixelMap](arkts-apis-image-pixelmap.md)。

说明

截图会获取最近一帧的绘制内容。如果在组件触发更新的同时调用截图，更新的渲染内容不会被截取到，截图会返回上一帧的绘制内容。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | 目标组件的[组件标识](ts-universal-attributes-component-id.md)。 |
| options | [SnapshotOptions](js-apis-arkui-componentsnapshot.md#snapshotoptions12) | 否 | 截图相关的自定义参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| image.[PixelMap](arkts-apis-image-pixelmap.md) | 截图返回的结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2.Incorrect parameters types; 3. Parameter verification failed. |
| 100001 | Invalid ID. |
| 160002 | Timeout. |

说明

直接使用componentSnapshot可能导致[UI上下文不明确](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-global-interface#ui上下文不明确)的问题，建议使用getUIContext()获取[UIContext](arkts-apis-uicontext-uicontext.md)实例，并使用[getComponentSnapshot](arkts-apis-uicontext-uicontext.md#getcomponentsnapshot12)获取绑定实例的componentSnapshot。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { componentSnapshot } from '@kit.ArkUI';
2. import { image } from '@kit.ImageKit';

4. @Entry
5. @Component
6. struct SnapshotExample {
7. @State pixmap: image.PixelMap | undefined = undefined

9. build() {
10. Column() {
11. Row() {
12. Image(this.pixmap).width(200).height(200).border({ color: Color.Black, width: 2 }).margin(5)
13. Image($r('app.media.img')).autoResize(true).width(200).height(200).margin(5).id("root")
14. }
15. Button("click to generate UI snapshot")
16. .onClick(() => {
17. try {
18. // 建议使用this.getUIContext().getComponentSnapshot().getSync()
19. let pixelmap = componentSnapshot.getSync("root", {scale : 2, waitUntilRenderFinished : true})
20. this.pixmap = pixelmap
21. } catch (error) {
22. console.error("getSync errorCode: " + error.code + " message: " + error.message)
23. }
24. }).margin(10)
25. }
26. .width('100%')
27. .height('100%')
28. .alignItems(HorizontalAlign.Center)
29. }
30. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163449.25336576764467420047552869023005:50001231000000:2800:D6F2F1B9CBBDC9766E928CF5FF4910B1815218DC97144B50DB43CD4AD97547A1.gif)

## SnapshotOptions12+

支持设备PhonePC/2in1TabletTVWearable

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| scale | number | 否 | 是 | 指定截图时图形侧绘制pixelmap的缩放比例，比例过大时截图时间会变长，或者截图可能会失败。  取值范围：[0, +∞)，当小于等于0时按默认情况处理。  默认值：1  **说明：**  请不要截取过大尺寸的图片，截图不建议超过屏幕尺寸的大小。当要截取的图片目标长宽超过底层限制时，截图会返回失败，不同设备的底层限制不同。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| waitUntilRenderFinished | boolean | 否 | 是 | 设置是否强制系统在截图前等待所有绘制指令执行完毕。true表示强制系统在截图前等待所有绘制指令执行完毕，false表示不强制系统在截图前等待所有绘制指令执行完毕。该选项可尽可能确保截图内容是最新的状态，应尽量开启。需要注意的是，开启后接口可能需要更长的时间返回，具体的时间依赖页面当时时刻需要重绘区域的大小。  默认值：false  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| region15+ | [SnapshotRegionType](js-apis-arkui-componentsnapshot.md#snapshotregiontype15) | 否 | 是 | 指定截图的矩形区域范围，默认为整个组件。  **元服务API：** 从API version 15开始，该接口支持在元服务中使用。 |

## SnapshotRegionType15+

支持设备PhonePC/2in1TabletTVWearable

type SnapshotRegionType = SnapshotRegion | LocalizedSnapshotRegion

表示组件截图区域，取值类型为下表中的任一类型。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 类型 | 说明 |
| --- | --- |
| [SnapshotRegion](js-apis-arkui-componentsnapshot.md#snapshotregion15) | 表示组件截图的矩形区域。 |
| [LocalizedSnapshotRegion](js-apis-arkui-componentsnapshot.md#localizedsnapshotregion15) | 表示组件截图的矩形区域，根据布局方向确定是否对矩形区域水平翻转，若布局方向为RTL，则把指定的截图区域做左右翻转处理以适应RTL布局方向。 |

## SnapshotRegion15+

支持设备PhonePC/2in1TabletTVWearable

定义组件截图的矩形区域。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| left | number | 否 | 否 | 截图区域矩形左上角的x轴坐标。  单位：px  取值范围：[0, 组件宽度] |
| top | number | 否 | 否 | 截图区域矩形左上角的y轴坐标。  单位：px  取值范围：[0, 组件高度] |
| right | number | 否 | 否 | 截图区域矩形右下角的x轴坐标。  单位：px  取值范围：[0, 组件宽度] |
| bottom | number | 否 | 否 | 截图区域矩形右下角的y轴坐标。  单位：px  取值范围：[0, 组件高度] |

## LocalizedSnapshotRegion15+

支持设备PhonePC/2in1TabletTVWearable

定义组件截图的矩形区域，start和end的值在布局方向为LTR时指定为left和right，在布局方向为RTL时指定为right和left。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| start | number | 否 | 否 | 布局方向为LTR时表示截图区域矩形左上角的x轴坐标，布局方向为RTL时表示截图区域矩形右上角的x轴坐标。  单位：px  取值范围：[0, 组件宽度] |
| top | number | 否 | 否 | 布局方向为LTR时表示截图区域矩形左上角的y轴坐标，布局方向为RTL时表示截图区域矩形右上角的y轴坐标。  单位：px  取值范围：[0, 组件高度] |
| end | number | 否 | 否 | 布局方向为LTR时表示截图区域矩形右下角的x轴坐标，布局方向为RTL时表示截图区域矩形左下角的x轴坐标。  单位：px  取值范围：[0, 组件宽度] |
| bottom | number | 否 | 否 | 布局方向为LTR时表示截图区域矩形右下角的y轴坐标，布局方向为RTL时表示截图区域矩形左下角的y轴坐标。  单位：px  取值范围：[0, 组件高度] |

说明

直接使用componentSnapshot可能导致[UI上下文不明确](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-global-interface#ui上下文不明确)的问题，建议使用getUIContext()获取[UIContext](arkts-apis-uicontext-uicontext.md)实例，并使用[getComponentSnapshot](arkts-apis-uicontext-uicontext.md#getcomponentsnapshot12)获取绑定实例的componentSnapshot。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from '@kit.ImageKit';
2. @Entry
3. @Component
4. struct SnapshotExample {
5. @State pixmap: image.PixelMap | undefined = undefined
6. build() {
7. Column() {
8. Row() {
9. Column(){
10. TextClock()
11. Button("Button ABCDE").type(ButtonType.Normal)
12. Row() {
13. Checkbox()
14. Text("√")
15. Text(" | ")
16. Checkbox()
17. Text("×")
18. }.align(Alignment.Start)
19. TextInput()
20. }
21. .align(Alignment.Start)
22. .id("component1")
23. .width("600px")
24. .height("600px")
25. .borderRadius(6)
26. .borderWidth(2)
27. .borderColor(Color.Green)

29. }
30. Button("get capture")
31. .onClick(() => {
32. try {
33. let pixelmap = this.getUIContext().getComponentSnapshot().getSync("component1",
34. {scale : 2, waitUntilRenderFinished : true,region: {start:20,top:20, end:200,bottom:240}})
35. this.pixmap = pixelmap
36. } catch (error) {
37. console.error("getSync errorCode: " + error.code + " message: " + error.message)
38. }
39. }).margin(10)
40. Image(this.pixmap).border({ color: Color.Black, width: 2 }).width("600px")
41. }.width("100%").align(Alignment.Center)
42. }
43. }
```
