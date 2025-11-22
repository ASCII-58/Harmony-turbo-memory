---
title: Class (DragController)-@ohos.arkui.UIContext (UIContext)-UI界面-ArkTS API-ArkUI（方舟UI框架）-应用框架
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-uicontext-dragcontroller
generated: '2025-10-18 03:44:23'
---

提供发起主动拖拽的能力，当应用接收到触摸或长按等事件时可以主动发起拖拽的动作，并在其中携带拖拽信息。

说明

- 本模块首批接口从API version 10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 本Class首批接口从API version 11开始支持。
- 以下API需先使用UIContext中的[getDragController()](arkts-apis-uicontext-uicontext.md#getdragcontroller11)方法获取DragController实例，再通过此实例调用对应方法。

## executeDrag11+

支持设备PhonePC/2in1TabletTVWearable

executeDrag(custom: CustomBuilder | DragItemInfo, dragInfo: dragController.DragInfo, callback: AsyncCallback<dragController.DragEventParam>): void

主动发起拖拽能力，传入拖拽发起后跟手效果所拖拽的对象以及携带拖拽信息。通过回调返回拖拽事件结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| custom | [CustomBuilder](ts-types.md#custombuilder8) | [DragItemInfo](ts-universal-events-drag-drop.md#dragiteminfo) | 是 | 拖拽发起后跟手效果所拖拽的对象。  **说明：**  不支持全局builder。如果builder中使用了[Image](ts-basic-components-image.md)组件，应尽量开启同步加载，即配置Image的[syncLoad](ts-basic-components-image.md#syncload8)为true。该builder只用于生成当次拖拽中显示的图片。builder的根组件宽高为0时，无法生成拖拽显示的图片导致拖拽失败。builder的修改不会同步到当前正在拖拽的图片，对builder的修改需要在下一次拖拽时生效。 |
| dragInfo | [dragController.DragInfo](js-apis-arkui-dragcontroller.md#draginfo) | 是 | 拖拽信息。 |
| callback | [AsyncCallback](js-apis-base.md#asynccallback)<[dragController.DragEventParam](js-apis-arkui-dragcontroller.md#drageventparam12)> | 是 | 拖拽结束返回结果的回调  - event：拖拽事件信息，仅包括拖拽结果。  - extraParams：拖拽事件额外信息。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2.Incorrect parameters types; 3. Parameter verification failed. |
| 100001 | Internal handling failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dragController } from '@kit.ArkUI';
2. import { unifiedDataChannel } from '@kit.ArkData';

4. class DragInfo {
5. event: DragEvent | undefined = undefined;
6. extraParams: string = '';
7. }

9. @Entry
10. @Component
11. struct DragControllerPage {
12. @Builder DraggingBuilder() {
13. Column() {
14. Text("DraggingBuilder")
15. }
16. .width(100)
17. .height(100)
18. .backgroundColor(Color.Blue)
19. }

21. build() {
22. Column() {
23. Button('touch to execute drag')
24. .onTouch((event?: TouchEvent) => {
25. if (event) {
26. if (event.type == TouchType.Down) {
27. let text = new unifiedDataChannel.Text();
28. let unifiedData = new unifiedDataChannel.UnifiedData(text);

30. let dragInfo: dragController.DragInfo = {
31. pointerId: 0,
32. data: unifiedData,
33. extraParams: ''
34. };
35. let eve: DragInfo = new DragInfo();
36. this.getUIContext().getDragController().executeDrag(() => { this.DraggingBuilder() }, dragInfo, (err, eve) => {
37. if (eve.event) {
38. if (eve.event.getResult() == DragResult.DRAG_SUCCESSFUL) {
39. // ...
40. } else if (eve.event.getResult() == DragResult.DRAG_FAILED) {
41. // ...
42. }
43. }
44. })
45. }
46. }
47. })
48. }
49. }
50. }
```

## executeDrag11+

支持设备PhonePC/2in1TabletTVWearable

executeDrag(custom: CustomBuilder | DragItemInfo, dragInfo: dragController.DragInfo): Promise<dragController.DragEventParam>

主动发起拖拽能力，传入拖拽发起后跟手效果所拖拽的对象以及携带拖拽信息。通过Promise返回拖拽事件结果。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| custom | [CustomBuilder](ts-types.md#custombuilder8) | [DragItemInfo](ts-universal-events-drag-drop.md#dragiteminfo) | 是 | 拖拽发起后跟手效果所拖拽的对象。 |
| dragInfo | [dragController.DragInfo](js-apis-arkui-dragcontroller.md#draginfo) | 是 | 拖拽信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[dragController.DragEventParam](js-apis-arkui-dragcontroller.md#drageventparam12)> | 拖拽结束返回结果的回调  - event：拖拽事件信息，仅包括拖拽结果。  - extraParams：拖拽事件额外信息。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2.Incorrect parameters types; 3. Parameter verification failed. |
| 100001 | Internal handling failed. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dragController } from '@kit.ArkUI';
2. import { image } from '@kit.ImageKit';
3. import { unifiedDataChannel } from '@kit.ArkData';

5. class DragInfo {
6. event: DragEvent | undefined = undefined;
7. extraParams: string = '';
8. }

10. @Entry
11. @Component
12. struct DragControllerPage {
13. @State pixmap: image.PixelMap | null = null;

15. @Builder DraggingBuilder() {
16. Column() {
17. Text("DraggingBuilder")
18. }
19. .width(100)
20. .height(100)
21. .backgroundColor(Color.Blue)
22. }

24. @Builder PixmapBuilder() {
25. Column() {
26. Text("PixmapBuilder")
27. }
28. .width(100)
29. .height(100)
30. .backgroundColor(Color.Blue)
31. }

33. build() {
34. Column() {
35. Button('touch to execute drag')
36. .onTouch((event?: TouchEvent) => {
37. if (event) {
38. if (event.type == TouchType.Down) {
39. let text = new unifiedDataChannel.Text();
40. let unifiedData = new unifiedDataChannel.UnifiedData(text);

42. let dragInfo: dragController.DragInfo = {
43. pointerId: 0,
44. data: unifiedData,
45. extraParams: ''
46. };
47. let pb: CustomBuilder = (): void => { this.PixmapBuilder() };
48. this.getUIContext().getComponentSnapshot().createFromBuilder(pb).then((pix: image.PixelMap) => {
49. this.pixmap = pix;
50. let dragItemInfo: DragItemInfo = {
51. pixelMap: this.pixmap,
52. builder: () => { this.DraggingBuilder() },
53. extraInfo: "DragItemInfoTest"
54. };
55. let eve: DragInfo = new DragInfo();
56. this.getUIContext().getDragController().executeDrag(dragItemInfo, dragInfo)
57. .then((eve) => {
58. if (eve.event.getResult() == DragResult.DRAG_SUCCESSFUL) {
59. // ...
60. } else if (eve.event.getResult() == DragResult.DRAG_FAILED) {
61. // ...
62. }
63. })
64. .catch((err: Error) => {
65. })
66. })
67. }
68. }
69. })
70. }
71. .width('100%')
72. .height('100%')
73. }
74. }
```

## createDragAction11+

支持设备PhonePC/2in1TabletTVWearable

createDragAction(customArray: Array<CustomBuilder | DragItemInfo>, dragInfo: dragController.DragInfo): dragController.DragAction

创建拖拽的Action对象，需要显式指定拖拽背板图（可多个），以及拖拽的数据，跟手点等信息；当通过一个已创建的Action对象发起的拖拽未结束时，无法再次创建新的Action对象，接口会抛出异常；当Action对象的生命周期结束后，注册在该对象上的回调函数会失效，因此需要在一个尽量长的作用域下持有该对象，并在每次发起拖拽前通过createDragAction返回新的对象覆盖旧值。

**说明：** 建议控制传递的拖拽背板数量，传递过多容易导致拖起的效率问题。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| customArray | Array<[CustomBuilder](ts-types.md#custombuilder8) | [DragItemInfo](ts-universal-events-drag-drop.md#dragiteminfo)> | 是 | 拖拽发起后跟手效果所拖拽的对象。 |
| dragInfo | [dragController.DragInfo](js-apis-arkui-dragcontroller.md#draginfo) | 是 | 拖拽信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [dragController.DragAction](js-apis-arkui-dragcontroller.md#dragaction11) | 创建拖拽Action对象，主要用于后面实现注册监听拖拽状态改变事件和启动拖拽服务。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2.Incorrect parameters types; 3. Parameter verification failed. |
| 100001 | Internal handling failed. |

**示例：**

1.在EntryAbility.ets中获取UI上下文并保存至LocalStorage中。

收起

自动换行

深色代码主题

复制

```typescript
1. import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
2. import { hilog } from '@kit.PerformanceAnalysisKit';
3. import { window, UIContext } from '@kit.ArkUI';

5. let uiContext: UIContext;
6. let localStorage: LocalStorage = new LocalStorage('uiContext');

8. export default class EntryAbility extends UIAbility {
9. storage: LocalStorage = localStorage;
10. onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
11. hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onCreate');
12. }

14. onDestroy(): void {
15. hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onDestroy');
16. }

18. onWindowStageCreate(windowStage: window.WindowStage): void {
19. // Main window is created, set main page for this ability
20. hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onWindowStageCreate');

22. windowStage.loadContent('pages/Index', this.storage, (err, data) => {
23. if (err.code) {
24. hilog.error(0x0000, 'testTag', 'Failed to load the content. Cause: %{public}s', JSON.stringify(err) ?? '');
25. return;
26. }
27. hilog.info(0x0000, 'testTag', 'Succeeded in loading the content. Data: %{public}s', JSON.stringify(data) ?? '');
28. windowStage.getMainWindow((err, data) =>
29. {
30. if (err.code) {
31. console.error('Failed to obtain the main window. Cause:' + err.message);
32. return;
33. }
34. let windowClass: window.Window = data;
35. uiContext = windowClass.getUIContext();
36. this.storage.setOrCreate<UIContext>('uiContext', uiContext);
37. // 获取UIContext实例
38. });
39. });
40. }

42. onWindowStageDestroy(): void {
43. // Main window is destroyed, release UI related resources
44. hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onWindowStageDestroy');
45. }

47. onForeground(): void {
48. // Ability has brought to foreground
49. hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onForeground');
50. }

52. onBackground(): void {
53. // Ability has back to background
54. hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onBackground');
55. }
56. }
```

2.通过this.getUIContext().getSharedLocalStorage()获取上下文，进而获取DragController对象实施后续操作。

收起

自动换行

深色代码主题

复制

```typescript
1. import { dragController, componentSnapshot, UIContext, DragController } from '@kit.ArkUI';
2. import { image } from '@kit.ImageKit';
3. import { unifiedDataChannel } from '@kit.ArkData';

5. @Entry()
6. @Component
7. struct DragControllerPage {
8. @State pixmap: image.PixelMap | null = null;
9. private dragAction: dragController.DragAction | null = null;
10. customBuilders: Array<CustomBuilder | DragItemInfo> = new Array<CustomBuilder | DragItemInfo>();
11. storages = this.getUIContext().getSharedLocalStorage();

13. @Builder DraggingBuilder() {
14. Column() {
15. Text("DraggingBuilder")
16. }
17. .width(100)
18. .height(100)
19. .backgroundColor(Color.Blue)
20. }

22. build() {
23. Column() {

25. Column() {
26. Text("测试")
27. }
28. .width(100)
29. .height(100)
30. .backgroundColor(Color.Red)

32. Button('多对象dragAction customBuilder拖拽').onTouch((event?: TouchEvent) => {
33. if (event) {
34. if (event.type == TouchType.Down) {
35. console.info("muti drag Down by listener");
36. this.customBuilders.push(() => { this.DraggingBuilder() });
37. this.customBuilders.push(() => { this.DraggingBuilder() });
38. this.customBuilders.push(() => { this.DraggingBuilder() });
39. let text = new unifiedDataChannel.Text();
40. let unifiedData = new unifiedDataChannel.UnifiedData(text);
41. let dragInfo: dragController.DragInfo = {
42. pointerId: 0,
43. data: unifiedData,
44. extraParams: ''
45. };
46. try{
47. let uiContext: UIContext = this.storages?.get<UIContext>('uiContext') as UIContext;
48. this.dragAction = uiContext.getDragController().createDragAction(this.customBuilders, dragInfo);
49. if (!this.dragAction) {
50. console.info("listener dragAction is null");
51. return;
52. }
53. this.dragAction.on('statusChange', (dragAndDropInfo) => {
54. if (dragAndDropInfo.status == dragController.DragStatus.STARTED) {
55. console.info("drag has start");
56. } else if (dragAndDropInfo.status == dragController.DragStatus.ENDED) {
57. console.info("drag has end");
58. if (!this.dragAction) {
59. return;
60. }
61. this.customBuilders.splice(0, this.customBuilders.length);
62. this.dragAction.off('statusChange');
63. }
64. })
65. this.dragAction.startDrag().then(() => {}).catch((err: Error) => {
66. console.error("start drag Error:" + err.message);
67. })
68. } catch(err) {
69. console.error("create dragAction Error:" + err.message);
70. }
71. }
72. }
73. }).margin({ top: 20 })
74. }
75. }
76. }
```

## getDragPreview11+

支持设备PhonePC/2in1TabletTVWearable

getDragPreview(): dragController.DragPreview

返回一个代表拖拽背板的对象。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [dragController.DragPreview](js-apis-arkui-dragcontroller.md#dragpreview11) | 一个代表拖拽背板的对象，提供背板样式设置的接口，在OnDrop和OnDragEnd回调中使用不生效。 |

**错误码：** 通用错误码请参考[通用错误码说明文档](errorcode-universal.md)。

**示例：**

请参考[animate](js-apis-arkui-dragcontroller.md#animate11)示例。

## setDragEventStrictReportingEnabled12+

支持设备PhonePC/2in1TabletTVWearable

setDragEventStrictReportingEnabled(enable: boolean): void

当目标从父组件拖拽到子组件时，通过该方法设置是否会触发父组件的onDragLeave的回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enable | boolean | 是 | 将目标从父组件拖拽到子组件时，是否会触发父组件的onDragLeave的回调。true表示触发父组件的onDragLeave的回调，false表示不触发。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { UIAbility } from '@kit.AbilityKit';
2. import { window, UIContext } from '@kit.ArkUI';

4. export default class EntryAbility extends UIAbility {
5. onWindowStageCreate(windowStage: window.WindowStage): void {
6. windowStage.loadContent('pages/Index', (err, data) => {
7. if (err.code) {
8. return;
9. }
10. windowStage.getMainWindow((err, data) => {
11. if (err.code) {
12. return;
13. }
14. let windowClass: window.Window = data;
15. let uiContext: UIContext = windowClass.getUIContext();
16. uiContext.getDragController().setDragEventStrictReportingEnabled(true);
17. });
18. });
19. }
20. }
```

## cancelDataLoading15+

支持设备PhonePC/2in1TabletTVWearable

cancelDataLoading(key: string): void

当使用[startDataLoading](ts-universal-events-drag-drop.md#dragevent7)获取拖拽数据时，可调用该接口取消数据传输。仅可在拖拽释放后调用。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| key | string | 是 | 拖拽数据的标识，用于区分每次拖拽。key可通过startDataLoading接口获取。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[拖拽事件错误码](errorcode-drag-event.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 190004 | Operation failed. |

## notifyDragStartRequest18+

支持设备PhonePC/2in1TabletTVWearable

notifyDragStartRequest(requestStatus: dragController.DragStartRequestStatus): void

控制应用是否可以发起拖拽。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| requestStatus | [dragController.DragStartRequestStatus](js-apis-arkui-dragcontroller.md#dragstartrequeststatus18) | 是 | 定义应用是否可以发起拖拽。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { unifiedDataChannel } from '@kit.ArkData';
3. import { image } from '@kit.ImageKit';
4. import { dragController } from '@kit.ArkUI';

6. @Entry
7. @Component
8. struct NormalEts {
9. @State finished: boolean = false;
10. @State timeout1: number = 1;
11. @State pixmap: image.PixelMap | undefined = undefined;
12. @State unifiedData1: unifiedDataChannel.UnifiedData | undefined = undefined;
13. @State previewData: DragItemInfo | undefined = undefined;

15. loadData() {
16. let timeout = setTimeout(() => {
17. this.getUIContext().getComponentSnapshot().get("image1", (error: Error, pixmap: image.PixelMap) => {
18. this.pixmap = pixmap;
19. this.previewData = {
20. pixelMap: this.pixmap
21. };
22. });

24. let data: unifiedDataChannel.Image = new unifiedDataChannel.Image();
25. data.imageUri = "app.media.startIcon";
26. let unifiedData = new unifiedDataChannel.UnifiedData(data);
27. this.unifiedData1 = unifiedData;

29. this.getUIContext().getDragController().notifyDragStartRequest(dragController.DragStartRequestStatus.READY);
30. }, 4000);
31. this.timeout1 = timeout;
32. }

35. build() {
36. Column({space: 20}) {
37. Image($r("app.media.startIcon"))
38. .width(300)
39. .height(200)
40. .id("image1")
41. .draggable(true)
42. .dragPreview(this.previewData)
43. .onPreDrag((status: PreDragStatus) => {
44. if (status == PreDragStatus.PREPARING_FOR_DRAG_DETECTION) {
45. this.loadData();
46. } else {
47. clearTimeout(this.timeout1);
48. }
49. })
50. .onDragStart((event: DragEvent) => {
51. if (this.finished == false) {
52. this.getUIContext().getDragController().notifyDragStartRequest(dragController.DragStartRequestStatus.WAITING);
53. } else {
54. event.setData(this.unifiedData1);
55. }
56. })
57. .onDragEnd(() => {
58. this.finished = false;
59. })
60. }
61. .height(400)
62. .backgroundColor(Color.Pink)
63. }
64. }
```

## enableDropDisallowedBadge20+

支持设备PhonePC/2in1TabletTVWearable

enableDropDisallowedBadge(enabled: boolean): void

当组件的类型与配置的[allowDrop](ts-universal-attributes-drag-drop.md#allowdrop)无交集时可显示禁用角标。通常，当组件可以接收或处理拖拽数据，或当它返回DragBehavior.COPY向系统声明数据以复制方式处理时，拖拽对象会显示加号及数据编号的角标。如果返回DragBehavior.MOVE以向系统声明数据以剪切方式处理，拖拽对象将只显示数据编号的角标。当目标进行拖拽时，若系统决定或组件显式声明无法处理拖拽数据，可通过该方法检查是否应显示拖拽禁止角标。该接口暂不支持[UIExtension](js-apis-arkui-uiextension.md)。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enabled | boolean | 是 | 当组件的类型与配置的[allowDrop](ts-universal-attributes-drag-drop.md#allowdrop)无交集时可显示禁用角标，当目标进行拖拽时，通过enableDropDisallowedBadge方法检查是否显示拖拽禁止角标。true表示显示拖拽禁止角标，false表示不显示拖拽禁止角标。默认值为false。 |

**示例：**

该示例通过enableDropDisallowedBadge接口实现了对目标进行拖拽时显示拖拽禁止角标的功能。

收起

自动换行

深色代码主题

复制

```typescript
1. import { UIAbility } from '@kit.AbilityKit';
2. import { window, UIContext } from '@kit.ArkUI';

4. export default class EntryAbility extends UIAbility {
5. onWindowStageCreate(windowStage: window.WindowStage): void {
6. windowStage.loadContent('pages/Index', (err, data) => {
7. if (err.code) {
8. return;
9. }
10. windowStage.getMainWindow((err, data) => {
11. if (err.code) {
12. return;
13. }
14. let windowClass: window.Window = data;
15. let uiContext: UIContext = windowClass.getUIContext();
16. uiContext.getDragController().enableDropDisallowedBadge(true);
17. });
18. });
19. }
20. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163904.97365839069799778898592360409824:50001231000000:2800:79AF0849B16D7FE507234277ACA768970A3DE96275343442C78616BF5D605AC4.png)
