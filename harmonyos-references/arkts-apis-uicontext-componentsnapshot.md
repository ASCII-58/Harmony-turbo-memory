---
title: Class (ComponentSnapshot)-@ohos.arkui.UIContext (UIContext)-UI界面-ArkTS API-ArkUI（方舟UI框架）-应用框架
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-uicontext-componentsnapshot
generated: '2025-10-18 03:42:12'
---

提供获取组件截图的能力，包括已加载的组件的截图和没有加载的组件的截图。

说明

- 本模块首批接口从API version 10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 本Class首批接口从API version 12开始支持。
- 以下API需先使用UIContext中的[getComponentSnapshot()](arkts-apis-uicontext-uicontext.md#getcomponentsnapshot12)方法获取ComponentSnapshot对象，再通过此实例调用对应方法。
- 缩放、平移、旋转等图形变换属性只对被截图组件的子组件生效；对目标组件本身应用图形变换属性不生效，显示的是还是图形变换前的效果。

## get12+

支持设备PhonePC/2in1TabletTVWearable

get(id: string, callback: AsyncCallback<image.PixelMap>, options?: componentSnapshot.SnapshotOptions): void

获取已加载的组件的截图，传入组件的[组件标识](ts-universal-attributes-component-id.md)，找到对应组件进行截图。使用callback异步回调。

说明

截图会获取最近一帧的绘制内容。如果在组件触发更新的同时调用截图，更新的渲染内容不会被截取到，截图会返回上一帧的绘制内容。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | 目标组件的[组件标识](ts-universal-attributes-component-id.md)。  **说明：** 不支持未挂树组件，当传入的组件标识是离屏或缓存未挂树的节点时，系统不会对其进行截图。 |
| callback | [AsyncCallback](js-apis-base.md#asynccallback)<image.[PixelMap](arkts-apis-image-pixelmap.md)> | 是 | 回调函数。当截图返回结果成功，err为undefined，data为获取到的image.[PixelMap](arkts-apis-image-pixelmap.md)；否则为错误对象。 |
| options | [componentSnapshot.SnapshotOptions](js-apis-arkui-componentsnapshot.md#snapshotoptions12) | 否 | 截图相关的自定义参数。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[截图错误码](errorcode-snapshot.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2.Incorrect parameters types; 3. Parameter verification failed. |
| 100001 | Invalid ID. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from '@kit.ImageKit';
2. import { UIContext } from '@kit.ArkUI';

4. @Entry
5. @Component
6. struct SnapshotExample {
7. @State pixmap: image.PixelMap | undefined = undefined;
8. uiContext: UIContext = this.getUIContext();

10. build() {
11. Column() {
12. Row() {
13. Image(this.pixmap).width(150).height(150).border({ color: Color.Black, width: 2 }).margin(5)
14. Image($r('app.media.img'))
15. .autoResize(true)
16. .width(150)
17. .height(150)
18. .margin(5)
19. .id("root")
20. }

22. Button("click to generate UI snapshot")
23. .onClick(() => {
24. this.uiContext.getComponentSnapshot().get("root", (error: Error, pixmap: image.PixelMap) => {
25. if (error) {
26. console.error('error: ${JSON.stringify(error)}');
27. return;
28. }
29. this.pixmap = pixmap;
30. }, { scale: 2, waitUntilRenderFinished: true });
31. }).margin(10)
32. }
33. .width('100%')
34. .height('100%')
35. .alignItems(HorizontalAlign.Center)
36. }
37. }
```

## get12+

支持设备PhonePC/2in1TabletTVWearable

get(id: string, options?: componentSnapshot.SnapshotOptions): Promise<image.PixelMap>

获取已加载的组件的截图，传入组件的[组件标识](ts-universal-attributes-component-id.md)，找到对应组件进行截图。使用Promise异步回调。

说明

截图会获取最近一帧的绘制内容。如果在组件触发更新的同时调用截图，更新的渲染内容不会被截取到，截图会返回上一帧的绘制内容。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | 目标组件的[组件标识](ts-universal-attributes-component-id.md)。  **说明：** 不支持未挂树组件，当传入的组件标识是离屏或缓存未挂树的节点时，系统不会对其进行截图。 |
| options | [componentSnapshot.SnapshotOptions](js-apis-arkui-componentsnapshot.md#snapshotoptions12) | 否 | 截图相关的自定义参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<image.[PixelMap](arkts-apis-image-pixelmap.md)> | Promise对象，返回组件截图对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[截图错误码](errorcode-snapshot.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2.Incorrect parameters types; 3. Parameter verification failed. |
| 100001 | Invalid ID. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from '@kit.ImageKit';
2. import { UIContext } from '@kit.ArkUI';

4. @Entry
5. @Component
6. struct SnapshotExample {
7. @State pixmap: image.PixelMap | undefined = undefined;
8. uiContext: UIContext = this.getUIContext();

10. build() {
11. Column() {
12. Row() {
13. Image(this.pixmap).width(150).height(150).border({ color: Color.Black, width: 2 }).margin(5)
14. Image($r('app.media.icon'))
15. .autoResize(true)
16. .width(150)
17. .height(150)
18. .margin(5)
19. .id("root")
20. }

22. Button("click to generate UI snapshot")
23. .onClick(() => {
24. this.uiContext.getComponentSnapshot()
25. .get("root", { scale: 2, waitUntilRenderFinished: true })
26. .then((pixmap: image.PixelMap) => {
27. this.pixmap = pixmap;
28. })
29. .catch((err: Error) => {
30. console.error("error: " + err);
31. })
32. }).margin(10)
33. }
34. .width('100%')
35. .height('100%')
36. .alignItems(HorizontalAlign.Center)
37. }
38. }
```

## createFromBuilder12+

支持设备PhonePC/2in1TabletTVWearable

createFromBuilder(builder: CustomBuilder, callback: AsyncCallback<image.PixelMap>, delay?: number, checkImageStatus?: boolean, options?: componentSnapshot.SnapshotOptions): void

传入[CustomBuilder](ts-types.md#custombuilder8)自定义组件，系统对其进行离屏构建后进行截图。使用callback异步回调。

说明

- 由于需要等待组件构建、渲染成功，离屏截图的回调有500ms以内的延迟，不适宜使用在对性能敏感的场景。
- 部分执行耗时任务的组件可能无法及时在截图前加载完成，因此会截取不到加载成功后的图像。例如：加载网络图片的[Image](ts-basic-components-image.md)组件、[Web](arkts-basic-components-web.md)组件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| builder | [CustomBuilder](ts-types.md#custombuilder8) | 是 | 自定义组件构建函数。  **说明：** 不支持全局builder。  builder的根组件宽高为0时，截图操作会失败并抛出100001错误码。 |
| callback | [AsyncCallback](js-apis-base.md#asynccallback)<image.[PixelMap](arkts-apis-image-pixelmap.md)> | 是 | 回调函数。当截图返回结果成功，err为undefined，data为获取到的image.[PixelMap](arkts-apis-image-pixelmap.md)；否则为错误对象。支持在回调中获取离屏组件绘制区域坐标和大小。 |
| delay | number | 否 | 指定触发截图指令的延迟时间。当布局中使用了图片组件时，需要指定延迟时间，以便系统解码图片资源。资源越大，解码需要的时间越长，建议尽量使用不需要解码的PixelMap资源。  当使用PixelMap资源或对Image组件设置syncload为true时，可以配置delay为0，强制不等待触发截图。该延迟时间并非指接口从调用到返回的时间，由于系统需要对传入的builder进行临时离屏构建，因此返回的时间通常要比该延迟时间长。  **说明：** 截图接口传入的builder中，不应使用状态变量控制子组件的构建，如果必须要使用，在调用截图接口时，也不应再有变化，以避免出现截图不符合预期的情况。  默认值：300  单位：毫秒  取值范围：[0, +∞)，小于0时按默认值处理。 |
| checkImageStatus | boolean | 否 | 指定是否允许在截图之前，校验图片解码状态。如果为true，则会在截图之前检查所有Image组件是否已经解码完成，如果没有完成检查，则会放弃截图并返回异常。  默认值：false |
| options | [componentSnapshot.SnapshotOptions](js-apis-arkui-componentsnapshot.md#snapshotoptions12) | 否 | 截图相关的自定义参数。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[截图错误码](errorcode-snapshot.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2.Incorrect parameters types; 3. Parameter verification failed. |
| 100001 | The builder is not a valid build function. |
| 160001 | An image component in builder is not ready for taking a snapshot. The check for the ready state is required when the checkImageStatus option is enabled. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from '@kit.ImageKit';
2. import { UIContext } from '@kit.ArkUI';

4. @Entry
5. @Component
6. struct ComponentSnapshotExample {
7. @State pixmap: image.PixelMap | undefined = undefined;
8. uiContext: UIContext = this.getUIContext();

10. @Builder
11. RandomBuilder() {
12. Flex({ direction: FlexDirection.Column, justifyContent: FlexAlign.Center, alignItems: ItemAlign.Center }) {
13. Text('Test menu item 1')
14. .fontSize(20)
15. .width(100)
16. .height(50)
17. .textAlign(TextAlign.Center)
18. Divider().height(10)
19. Text('Test menu item 2')
20. .fontSize(20)
21. .width(100)
22. .height(50)
23. .textAlign(TextAlign.Center)
24. }
25. .width(100)
26. .id("builder")
27. }

29. build() {
30. Column() {
31. Button("click to generate UI snapshot")
32. .onClick(() => {
33. this.uiContext.getComponentSnapshot().createFromBuilder(() => {
34. this.RandomBuilder()
35. },
36. (error: Error, pixmap: image.PixelMap) => {
37. if (error) {
38. console.error('error: ${JSON.stringify(error)}');
39. return;
40. }
41. this.pixmap = pixmap;
42. }, 320, true, { scale: 2, waitUntilRenderFinished: true });
43. })
44. Image(this.pixmap)
45. .margin(10)
46. .height(200)
47. .width(200)
48. .border({ color: Color.Black, width: 2 })
49. }.width('100%').margin({ left: 10, top: 5, bottom: 5 }).height(300)
50. }
51. }
```

## createFromBuilder12+

支持设备PhonePC/2in1TabletTVWearable

createFromBuilder(builder: CustomBuilder, delay?: number, checkImageStatus?: boolean, options?: componentSnapshot.SnapshotOptions): Promise<image.PixelMap>

传入[CustomBuilder](ts-types.md#custombuilder8)自定义组件，系统对其进行离屏构建后进行截图。使用Promise异步回调。

说明

- 由于需要等待组件构建、渲染成功，离屏截图的回调有500ms以内的延迟，不适宜使用在对性能敏感的场景。
- 部分执行耗时任务的组件可能无法及时在截图前加载完成，因此会截取不到加载成功后的图像。例如：加载网络图片的[Image](ts-basic-components-image.md)组件、[Web](arkts-basic-components-web.md)组件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| builder | [CustomBuilder](ts-types.md#custombuilder8) | 是 | 自定义组件构建函数。  **说明：** 不支持全局builder。  builder的根组件宽高为0时，截图操作会失败并抛出100001错误码。 |
| delay | number | 否 | 指定触发截图指令的延迟时间。当布局中使用了图片组件时，需要指定延迟时间，以便系统解码图片资源。资源越大，解码需要的时间越长，建议尽量使用不需要解码的PixelMap资源。  当使用PixelMap资源或对Image组件设置syncload为true时，可以配置delay为0，强制不等待触发截图。该延迟时间并非指接口从调用到返回的时间，由于系统需要对传入的builder进行临时离屏构建，因此返回的时间通常要比该延迟时间长。  **说明：** 截图接口传入的builder中，不应使用状态变量控制子组件的构建，如果必须要使用，在调用截图接口时，也不应再有变化，以避免出现截图不符合预期的情况。  默认值：300  单位：毫秒  取值范围：[0, +∞)，小于0时按默认值处理。 |
| checkImageStatus | boolean | 否 | 指定是否允许在截图之前，校验图片解码状态。如果为true，则会在截图之前检查所有Image组件是否已经解码完成，如果没有完成检查，则会放弃截图并返回异常。  默认值：false |
| options | [componentSnapshot.SnapshotOptions](js-apis-arkui-componentsnapshot.md#snapshotoptions12) | 否 | 截图相关的自定义参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<image.[PixelMap](arkts-apis-image-pixelmap.md)> | Promise对象，返回组件截图对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[截图错误码](errorcode-snapshot.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2.Incorrect parameters types; 3. Parameter verification failed. |
| 100001 | The builder is not a valid build function. |
| 160001 | An image component in builder is not ready for taking a snapshot. The check for the ready state is required when the checkImageStatus option is enabled. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from '@kit.ImageKit';
2. import { UIContext } from '@kit.ArkUI';

4. @Entry
5. @Component
6. struct ComponentSnapshotExample {
7. @State pixmap: image.PixelMap | undefined = undefined;
8. uiContext: UIContext = this.getUIContext();

10. @Builder
11. RandomBuilder() {
12. Flex({ direction: FlexDirection.Column, justifyContent: FlexAlign.Center, alignItems: ItemAlign.Center }) {
13. Text('Test menu item 1')
14. .fontSize(20)
15. .width(100)
16. .height(50)
17. .textAlign(TextAlign.Center)
18. Divider().height(10)
19. Text('Test menu item 2')
20. .fontSize(20)
21. .width(100)
22. .height(50)
23. .textAlign(TextAlign.Center)
24. }
25. .width(100)
26. .id("builder")
27. }

29. build() {
30. Column() {
31. Button("click to generate UI snapshot")
32. .onClick(() => {
33. this.uiContext.getComponentSnapshot()
34. .createFromBuilder(() => {
35. this.RandomBuilder()
36. }, 320, true, { scale: 2, waitUntilRenderFinished: true })
37. .then((pixmap: image.PixelMap) => {
38. this.pixmap = pixmap;
39. })
40. .catch((err: Error) => {
41. console.error("error: " + err);
42. })
43. })
44. Image(this.pixmap)
45. .margin(10)
46. .height(200)
47. .width(200)
48. .border({ color: Color.Black, width: 2 })
49. }.width('100%').margin({ left: 10, top: 5, bottom: 5 }).height(300)
50. }
51. }
```

## getSync12+

支持设备PhonePC/2in1TabletTVWearable

getSync(id: string, options?: componentSnapshot.SnapshotOptions): image.PixelMap

获取已加载的组件的截图。传入组件的[组件标识](ts-universal-attributes-component-id.md)，找到对应组件进行截图，同步等待截图完成返回[PixelMap](arkts-apis-image-pixelmap.md)。本方法会阻塞主线程，请谨慎使用。接口的最大等待时间为3s，如果3s后未返回将会抛出异常。

说明

截图会获取最近一帧的绘制内容。如果在组件触发更新的同时调用截图，更新的渲染内容不会被截取到，截图会返回上一帧的绘制内容。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| id | string | 是 | 目标组件的[组件标识](ts-universal-attributes-component-id.md)。  **说明：** 不支持未挂树组件，当传入的组件标识是离屏或缓存未挂树的节点时，系统不会对其进行截图。 |
| options | [componentSnapshot.SnapshotOptions](js-apis-arkui-componentsnapshot.md#snapshotoptions12) | 否 | 截图相关的自定义参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| image.[PixelMap](arkts-apis-image-pixelmap.md) | 截图返回的结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[截图错误码](errorcode-snapshot.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2.Incorrect parameters types; 3. Parameter verification failed. |
| 100001 | Invalid ID. |
| 160002 | Timeout. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from '@kit.ImageKit';
2. import { UIContext } from '@kit.ArkUI';

4. @Entry
5. @Component
6. struct SnapshotExample {
7. @State pixmap: image.PixelMap | undefined = undefined;

9. build() {
10. Column() {
11. Row() {
12. Image(this.pixmap).width(200).height(200).border({ color: Color.Black, width: 2 }).margin(5)
13. Image($r('app.media.img'))
14. .autoResize(true)
15. .width(200)
16. .height(200)
17. .margin(5)
18. .id("root")
19. }

21. Button("click to generate UI snapshot")
22. .onClick(() => {
23. try {
24. let pixelmap =
25. this.getUIContext().getComponentSnapshot().getSync("root", { scale: 2, waitUntilRenderFinished: true });
26. this.pixmap = pixelmap;
27. } catch (error) {
28. console.error("getSync errorCode: " + error.code + " message: " + error.message);
29. }
30. }).margin(10)
31. }
32. .width('100%')
33. .height('100%')
34. .alignItems(HorizontalAlign.Center)
35. }
36. }
```

## getWithUniqueId15+

支持设备PhonePC/2in1TabletTVWearable

getWithUniqueId(uniqueId: number, options?: componentSnapshot.SnapshotOptions): Promise<image.PixelMap>

获取已加载的组件的截图，传入组件的[uniqueId](js-apis-arkui-framenode.md#getuniqueid12)，找到对应组件进行截图。使用Promise异步回调。

说明

截图会获取最近一帧的绘制内容。如果在组件触发更新的同时调用截图，更新的渲染内容不会被截取到，截图会返回上一帧的绘制内容。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| uniqueId | number | 是 | 目标组件的[uniqueId](js-apis-arkui-framenode.md#getuniqueid12)  **说明：** 不支持未挂树组件，当传入的组件标识是离屏或缓存未挂树的节点时，系统不会对其进行截图。 |
| options | [componentSnapshot.SnapshotOptions](js-apis-arkui-componentsnapshot.md#snapshotoptions12) | 否 | 截图相关的自定义参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<image.[PixelMap](arkts-apis-image-pixelmap.md)> | Promise对象，返回组件截图对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[截图错误码](errorcode-snapshot.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2.Incorrect parameters types; 3. Parameter verification failed. |
| 100001 | Invalid ID. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { NodeController, FrameNode, typeNode } from '@kit.ArkUI';
2. import { image } from '@kit.ImageKit';
3. import { UIContext } from '@kit.ArkUI';

5. class MyNodeController extends NodeController {
6. public node: FrameNode | null = null;
7. public imageNode: FrameNode | null = null;

9. makeNode(uiContext: UIContext): FrameNode | null {
10. this.node = new FrameNode(uiContext);
11. this.node.commonAttribute.width('100%').height('100%');

13. let image = typeNode.createNode(uiContext, 'Image');
14. image.initialize($r('app.media.img')).width('100%').height('100%').autoResize(true);
15. this.imageNode = image;

17. this.node.appendChild(image);
18. return this.node;
19. }
20. }

22. @Entry
23. @Component
24. struct SnapshotExample {
25. private myNodeController: MyNodeController = new MyNodeController();
26. @State pixmap: image.PixelMap | undefined = undefined;

28. build() {
29. Column() {
30. Row() {
31. Image(this.pixmap).width(200).height(200).border({ color: Color.Black, width: 2 }).margin(5)
32. NodeContainer(this.myNodeController).width(200).height(200).margin(5)
33. }

35. Button("UniqueId get snapshot")
36. .onClick(() => {
37. try {
38. this.getUIContext()
39. .getComponentSnapshot()
40. .getWithUniqueId(this.myNodeController.imageNode?.getUniqueId(),
41. { scale: 2, waitUntilRenderFinished: true })
42. .then((pixmap: image.PixelMap) => {
43. this.pixmap = pixmap;
44. })
45. .catch((err: Error) => {
46. console.error("error: " + err);
47. })
48. } catch (error) {
49. console.error('UniqueId get snapshot Error: ${JSON.stringify(error)}');
50. }
51. }).margin(10)
52. }
53. .width('100%')
54. .height('100%')
55. .alignItems(HorizontalAlign.Center)
56. }
57. }
```

## getSyncWithUniqueId15+

支持设备PhonePC/2in1TabletTVWearable

getSyncWithUniqueId(uniqueId: number, options?: componentSnapshot.SnapshotOptions): image.PixelMap

获取已加载的组件的截图，传入组件的[uniqueId](js-apis-arkui-framenode.md#getuniqueid12)，找到对应组件进行截图。同步等待截图完成返回[PixelMap](arkts-apis-image-pixelmap.md)。

说明

截图会获取最近一帧的绘制内容。如果在组件触发更新的同时调用截图，更新的渲染内容不会被截取到，截图会返回上一帧的绘制内容。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| uniqueId | number | 是 | 目标组件的[uniqueId](js-apis-arkui-framenode.md#getuniqueid12)。  **说明：** 不支持未挂树组件，当传入的组件标识是离屏或缓存未挂树的节点时，系统不会对其进行截图。 |
| options | [componentSnapshot.SnapshotOptions](js-apis-arkui-componentsnapshot.md#snapshotoptions12) | 否 | 截图相关的自定义参数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| image.[PixelMap](arkts-apis-image-pixelmap.md) | 截图返回的结果。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[截图错误码](errorcode-snapshot.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2.Incorrect parameters types; 3. Parameter verification failed. |
| 100001 | Invalid ID. |
| 160002 | Timeout. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { NodeController, FrameNode, typeNode } from '@kit.ArkUI';
2. import { image } from '@kit.ImageKit';
3. import { UIContext } from '@kit.ArkUI';

5. class MyNodeController extends NodeController {
6. public node: FrameNode | null = null;
7. public imageNode: FrameNode | null = null;

9. makeNode(uiContext: UIContext): FrameNode | null {
10. this.node = new FrameNode(uiContext);
11. this.node.commonAttribute.width('100%').height('100%');

13. let image = typeNode.createNode(uiContext, 'Image');
14. image.initialize($r('app.media.img')).width('100%').height('100%').autoResize(true);
15. this.imageNode = image;

17. this.node.appendChild(image);
18. return this.node;
19. }
20. }

22. @Entry
23. @Component
24. struct SnapshotExample {
25. private myNodeController: MyNodeController = new MyNodeController();
26. @State pixmap: image.PixelMap | undefined = undefined;

28. build() {
29. Column() {
30. Row() {
31. Image(this.pixmap).width(200).height(200).border({ color: Color.Black, width: 2 }).margin(5)
32. NodeContainer(this.myNodeController).width(200).height(200).margin(5)
33. }

35. Button("UniqueId getSync snapshot")
36. .onClick(() => {
37. try {
38. this.pixmap = this.getUIContext()
39. .getComponentSnapshot()
40. .getSyncWithUniqueId(this.myNodeController.imageNode?.getUniqueId(),
41. { scale: 2, waitUntilRenderFinished: true });
42. } catch (error) {
43. console.error('UniqueId getSync snapshot Error: ${JSON.stringify(error)}');
44. }
45. }).margin(10)
46. }
47. .width('100%')
48. .height('100%')
49. .alignItems(HorizontalAlign.Center)
50. }
51. }
```

## createFromComponent18+

支持设备PhonePC/2in1TabletTVWearable

createFromComponent<T extends Object>(content: ComponentContent<T>, delay?: number, checkImageStatus?: boolean, options?: componentSnapshot.SnapshotOptions): Promise<image.PixelMap>

将传入的content对象进行截图。使用Promise异步回调。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| content | [ComponentContent<T>](js-apis-arkui-componentcontent.md) | 是 | 当前UIContext显示的组件内容。 |
| delay | number | 否 | 指定触发截图指令的延迟时间。当布局中使用了图片组件时，需要指定延迟时间，以便系统解码图片资源。资源越大，解码需要的时间越长，建议尽量使用不需要解码的PixelMap资源。  当使用PixelMap资源或对Image组件设置syncload为true时，可以配置delay为0，强制不等待触发截图。该延迟时间并非指接口从调用到返回的时间，由于系统需要对传入的builder进行临时离屏构建，因此返回的时间通常要比该延迟时间长。  **说明：** 截图接口传入的builder中，不应使用状态变量控制子组件的构建，如果必须要使用，在调用截图接口时，也不应再有变化，以避免出现截图不符合预期的情况。  取值范围：[0,+∞) ，小于0时按默认值处理。  默认值：300  单位：毫秒 |
| checkImageStatus | boolean | 否 | 指定是否允许在截图之前，校验图片解码状态。如果为true，则会在截图之前检查所有Image组件是否已经解码完成，如果没有完成检查，则会放弃截图并返回异常。  默认值：false |
| options | [componentSnapshot.SnapshotOptions](js-apis-arkui-componentsnapshot.md#snapshotoptions12) | 否 | 截图相关的自定义参数。可以指定截图时图形侧绘制pixelmap的缩放比例与是否强制等待系统执行截图指令前所有绘制指令都执行完成之后再截图。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<image.[PixelMap](arkts-apis-image-pixelmap.md)> | Promise对象，返回组件截图对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[截图错误码](errorcode-snapshot.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2.Incorrect parameters types; 3. Parameter verification failed. |
| 100001 | The builder is not a valid build function. |
| 160001 | An image component in builder is not ready for taking a snapshot. The check for the ready state is required when the checkImageStatus option is enabled. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { image } from '@kit.ImageKit';
2. import { ComponentContent } from '@kit.ArkUI';

4. class Params {
5. text: string | undefined | null = "";

7. constructor(text: string | undefined | null) {
8. this.text = text;
9. }
10. }

12. @Builder
13. function buildText(params: Params) {
14. ReusableChildComponent({ text: params.text })
15. }

17. @Component
18. struct ReusableChildComponent {
19. @Prop text: string | undefined | null = "";

21. aboutToReuse(params: Record<string, object>) {
22. console.info(`ReusableChildComponent Reusable ${JSON.stringify(params)}`);
23. }

25. aboutToRecycle(): void {
26. console.info("ReusableChildComponent aboutToRecycle " + this.text);
27. }

29. build() {
30. Column() {
31. Text(this.text)
32. .fontSize(90)
33. .fontWeight(FontWeight.Bold)
34. .margin({ bottom: 36 })
35. .width('100%')
36. .height('100%')
37. }.backgroundColor('#FFF0F0F0')
38. }
39. }

41. @Entry
42. @Component
43. struct Index {
44. @State pixmap: image.PixelMap | undefined = undefined;
45. @State message: string | undefined | null = "hello";
46. uiContext: UIContext = this.getUIContext();

48. build() {
49. Row() {
50. Column() {
51. Button("点击生成组件截图")
52. .onClick(() => {
53. let uiContext = this.getUIContext();
54. let contentNode = new ComponentContent(uiContext, wrapBuilder(buildText), new Params(this.message));
55. this.uiContext.getComponentSnapshot()
56. .createFromComponent(contentNode
57. , 320, true, { scale: 2, waitUntilRenderFinished: true })
58. .then((pixmap: image.PixelMap) => {
59. this.pixmap = pixmap;
60. })
61. .catch((err: Error) => {
62. console.error("error: " + err);
63. })
64. })
65. Image(this.pixmap)
66. .margin(10)
67. .height(200)
68. .width(200)
69. .border({ color: Color.Black, width: 2 })
70. }.width('100%').margin({ left: 10, top: 5, bottom: 5 }).height(300)
71. }
72. .width('100%')
73. .height('100%')
74. }
75. }
```
