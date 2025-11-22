---
title: '@ohos.PiPWindow (画中画窗口)-窗口管理-ArkTS API-ArkUI（方舟UI框架）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-pipwindow
generated: '2025-10-18 04:08:29'
---

该模块提供画中画基础功能，包括判断当前系统是否支持画中画功能，以及创建画中画控制器用于启动或停止画中画等。适用于视频播放、视频通话或视频会议场景下，以小窗（画中画）模式呈现内容。

说明

- 本模块首批接口从API version 11开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 在API version 20之前，支持在Phone、Tablet设备使用画中画功能，其他设备不可用；从API version 20开始，支持在Phone、PC/2in1、Tablet设备使用画中画功能，其他设备不可用。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { PiPWindow }
from '@kit.ArkUI';
```

## PiPWindow.isPiPEnabled

支持设备PhonePC/2in1TabletTVWearable

isPiPEnabled(): boolean

判断当前系统是否支持画中画功能。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 当前系统是否支持画中画功能。true表示支持，false则表示不支持。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let enable: boolean = PiPWindow.isPiPEnabled();
2. console.info('isPipEnabled:' + enable);
```

## PiPWindow.create

支持设备PhonePC/2in1TabletTVWearable

create(config: PiPConfiguration): Promise<PiPController>

创建画中画控制器，使用Promise异步回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| config | [PiPConfiguration](js-apis-pipwindow.md#pipconfiguration) | 是 | 创建画中画控制器的参数。该参数不能为空，并且构造该参数的context和componentController不能为空。构造该参数时，如果指定了templateType，需保证templateType是[PiPTemplateType](js-apis-pipwindow.md#piptemplatetype)类型；如果指定了controlGroups，需保证controlGroups与templateType匹配，详见[PiPControlGroup](js-apis-pipwindow.md#pipcontrolgroup12)。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[PiPController](js-apis-pipwindow.md#pipcontroller)> | Promise对象。返回当前创建的画中画控制器。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Params error. Possible causes: 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. 3.Parameter verification failed. |
| 801 | Capability not supported.Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError }
from '@kit.BasicServicesKit';
2. import { BuilderNode, FrameNode, NodeController, UIContext }
from '@kit.ArkUI';
3. import { common }
from '@kit.AbilityKit';
5. class Params {
6. text: string = '';
7. constructor(text: string) {

8. this.text = text;
9. }
10. }
12. // 开发者可以通过@Builder装饰器实现布局构建
13. @Builder
14. function buildText(params: Params) {

15. Column() {

16. Text(params.text)
17. .fontSize(20)
18. .fontColor(Color.Red)
19. }
20. .width('100%') // 宽度方向充满画中画窗口
21. .height('100%') // 高度方向充满画中画窗口
22. }
24. // 开发者可通过继承NodeController实现自定义UI控制器
25. class TextNodeController extends NodeController {
26. private message: string;
27. private textNode: BuilderNode<[Params]> | null = null;
28. constructor(message: string) {

29. super();
30. this.message = message;
31. }
33. // 通过BuilderNode加载自定义布局
34. makeNode(context: UIContext): FrameNode | null {
35. this.textNode = new BuilderNode(context);
36. this.textNode.build(wrapBuilder<[Params]>(buildText), new Params(this.message));
37. return this.textNode.getFrameNode();
38. }
40. // 开发者可自定义该方法实现布局更新
41. update(message: string) {

42. console.log(`update message: ${message}
`);
43. if (this.textNode !== null) {

44. this.textNode.update(new Params(message));
45. }
46. }
47. }
49. @Entry
50. @Component
51. struct Index {
52. private message: string = 'createPiP';
53. private pipController: PiPWindow.PiPController | undefined = undefined;
54. private mXComponentController: XComponentController = new XComponentController();
// 开发者应使用该mXComponentController初始化XComponent: XComponent( {id: 'video', type: 'surface', controller: mXComponentController}
)，保证XComponent的内容可以被迁移到画中画窗口。
55. private nodeController: TextNodeController = new TextNodeController('this is custom UI');
56. private navId: string = "page_1";
// 假设当前页面的导航id为page_1，详见PiPConfiguration定义，具体导航名称由开发者自行定义。
57. private contentWidth: number = 800;
// 假设当前内容宽度800px。
58. private contentHeight: number = 600;
// 假设当前内容高度600px。
59. private para: Record<string, number> = { 'PropA': 47 }
;
60. private localStorage: LocalStorage = new LocalStorage(this.para);
61. private res: boolean = this.localStorage.setOrCreate('PropB', 121);
62. private defaultWindowSizeType: number = 1;
// 指定画中画第一次拉起窗口为小窗口。
63. private config: PiPWindow.PiPConfiguration = {
64. context: this.getUIContext().getHostContext() as Context,
65. componentController: this.mXComponentController,
66. navigationId: this.navId,
67. templateType: PiPWindow.PiPTemplateType.VIDEO_PLAY,
68. contentWidth: this.contentWidth,
69. contentHeight: this.contentHeight,
70. controlGroups: [PiPWindow.VideoPlayControlGroup.VIDEO_PREVIOUS_NEXT],
71. customUIController: this.nodeController, // 可选，如果需要在画中画显示内容上方展示自定义UI，可设置该参数。
72. localStorage: this.localStorage, // 可选，如果需要跟踪主窗实例，可设置此参数。
73. defaultWindowSizeType: this.defaultWindowSizeType, // 可选，如果需要配置默认启动窗口档位，可设置此参数。
74. }
;
76. createPiP() {

77. let promise: Promise<PiPWindow.PiPController> = PiPWindow.create(this.config);
78. promise.then((data: PiPWindow.PiPController) => {
79. this.pipController = data;
80. console.info(`Succeeded in creating pip controller. Data:${data}
`);
81. }
).catch((err: BusinessError) => {
82. console.error(`Failed to create pip controller. Cause:${err.code}
, message:${err.message}
`);
83. }
);
84. }
86. //仅用于功能测试，实际开发过程中开发者按功能需求设计组件
87. build() {

88. RelativeContainer() {

89. Button(this.message)
90. .onClick(() => {
91. this.createPiP();
92. }
)
93. }
94. }
95. }
```

## PiPWindow.create12+

支持设备PhonePC/2in1TabletTVWearable

create(config: PiPConfiguration, contentNode: typeNode.XComponent): Promise<PiPController>

通过typeNode创建画中画控制器，使用Promise异步回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| config | [PiPConfiguration](js-apis-pipwindow.md#pipconfiguration) | 是 | 创建画中画控制器的参数。该参数不能为空，并且构造该参数的context不能为空。构造该参数时，如果指定了templateType，需保证templateType是[PiPTemplateType](js-apis-pipwindow.md#piptemplatetype)类型；如果指定了controlGroups，需保证controlGroups与templateType匹配，详见[PiPControlGroup](js-apis-pipwindow.md#pipcontrolgroup12)。 |
| contentNode | [typeNode.XComponent](js-apis-arkui-framenode.md#xcomponent12) | 是 | 用于渲染画中画窗口中的内容。该参数不能为空。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[PiPController](js-apis-pipwindow.md#pipcontroller)> | Promise对象。返回当前创建的画中画控制器。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Params error. Possible causes: 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. 3.Parameter verification failed. |
| 801 | Capability not supported.Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { PiPWindow, typeNode, UIContext } from '@kit.ArkUI';
3. import { common } from '@kit.AbilityKit';

5. @Entry
6. @Component
7. struct Index {
8. private message = 'createPiP'
9. private pipController: PiPWindow.PiPController | undefined = undefined;
10. private xComponentController: XComponentController = new XComponentController();
11. private context: UIContext | undefined = this.getUIContext(); // 可传入UIContext或在布局中通过this.getUIContext()为context赋有效值
12. private contentWidth: number = 800; // 假设当前内容宽度800px。
13. private contentHeight: number = 600; // 假设当前内容高度600px。
14. private config: PiPWindow.PiPConfiguration = {
15. context: this.getUIContext().getHostContext() as Context,
16. componentController: this.xComponentController,
17. templateType: PiPWindow.PiPTemplateType.VIDEO_PLAY,
18. contentWidth: this.contentWidth,
19. contentHeight: this.contentHeight,
20. };
21. private options: XComponentOptions = {
22. type: XComponentType.SURFACE,
23. controller: this.xComponentController
24. }
25. private xComponent = typeNode.createNode(this.context, 'XComponent', this.options);

27. createPiP() {
28. let promise: Promise<PiPWindow.PiPController> = PiPWindow.create(this.config, this.xComponent);
29. promise.then((data: PiPWindow.PiPController) => {
30. this.pipController = data;
31. console.info(`Succeeded in creating pip controller. Data:${data}`);
32. }).catch((err: BusinessError) => {
33. console.error(`Failed to create pip controller. Cause:${err.code}, message:${err.message}`);
34. });
35. }

37. //仅用于功能测试，实际开发过程中开发者按功能需求设计组件
38. build() {
39. RelativeContainer() {
40. Button(this.message)
41. .onClick(() => {
42. this.createPiP();
43. })
44. }
45. }
46. }
```

## PiPConfiguration

支持设备PhonePC/2in1TabletTVWearable

创建画中画控制器时的参数。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| context | [BaseContext](js-apis-inner-application-basecontext.md) | 否 | 否 | 表示上下文环境。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| componentController | [XComponentController](ts-basic-components-xcomponent.md#xcomponentcontroller) | 否 | 否 | 表示原始[XComponent](ts-basic-components-xcomponent.md)控制器。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| navigationId | string | 否 | 是 | 当前page导航id，不传值则默认不需要缓存页面。  1、UIAbility使用[Navigation](ts-basic-components-navigation.md)管理页面，需要设置Navigation控件的id属性，并将该id设置给画中画控制器，确保还原场景下能够从画中画窗口恢复到原页面。  2、UIAbility使用[Router](js-apis-router.md)管理页面时，无需设置navigationId。  3、UIAbility只有单页面时，无需设置navigationId，还原场景下也能够从画中画窗口恢复到原页面。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| templateType | [PiPTemplateType](js-apis-pipwindow.md#piptemplatetype) | 否 | 是 | 模板类型，用以区分视频播放、视频通话或视频会议，不传值则默认为视频播放模板。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| contentWidth | number | 否 | 是 | 原始内容宽度，单位为px。用于确定画中画窗口比例。当[使用typeNode的方式](js-apis-pipwindow.md#pipwindowcreate12)创建PiPController时，不传值则默认为1920。当[不使用typeNode的方式](js-apis-pipwindow.md#pipwindowcreate)创建PiPController时，不传值则默认为[XComponent](ts-basic-components-xcomponent.md)组件的宽度。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| contentHeight | number | 否 | 是 | 原始内容高度，单位为px。用于确定画中画窗口比例。当[使用typeNode的方式](js-apis-pipwindow.md#pipwindowcreate12)创建PiPController时，不传值则默认为1080。当[不使用typeNode的方式](js-apis-pipwindow.md#pipwindowcreate)创建PiPController时，不传值则默认为[XComponent](ts-basic-components-xcomponent.md)组件的高度。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| controlGroups12+ | Array<[PiPControlGroup](js-apis-pipwindow.md#pipcontrolgroup12)> | 否 | 是 | 画中画控制面板的可选控件组列表，应用可以对此进行配置以决定是否显示。应用未配置时，面板显示基础控件（如视频播放控件组的播放/暂停控件）；应用选择配置时，则最多可以选择三个控件。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| customUIController12+ | [NodeController](js-apis-arkui-nodecontroller.md) | 否 | 是 | 用于实现在画中画界面内容上方展示自定义UI功能，不传值则默认不使用自定义UI功能。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| localStorage17+ | [LocalStorage](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-localstorage) | 否 | 是 | 页面级别的UI状态存储单元。多实例下可用来跟踪主窗实例的UI状态存储对象，不传值则无法通过画中画窗口获取主窗的UI状态存储对象。  **元服务API：** 从API version 17开始，该接口支持在元服务中使用。 |
| defaultWindowSizeType19+ | number | 否 | 是 | 应用第一次拉起画中画的窗口大小。  0：代表不设置大小。按照上次画中画关闭前的大小启动；  1：代表小窗；  2：代表大窗；  不传值则为默认值0。  **元服务API：** 从API version 19开始，该接口支持在元服务中使用。 |

## PiPWindowSize15+

支持设备PhonePC/2in1TabletTVWearable

画中画窗口大小。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| width | number | 是 | 否 | 窗口宽度，单位为px，该参数应为正整数，不大于屏幕宽。 |
| height | number | 是 | 否 | 窗口高度，单位为px，该参数应为正整数，不大于屏幕高。 |
| scale | number | 是 | 否 | 窗口缩放比，显示大小相对于width和height的缩放比，该参数为浮点数，取值范围大于0.0，小于等于1.0。等于1表示与width和height一样大。 |

## PiPWindowInfo15+

支持设备PhonePC/2in1TabletTVWearable

画中画窗口信息。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| windowId | number | 是 | 否 | 画中画窗口ID。 |
| size | [PiPWindowSize](js-apis-pipwindow.md#pipwindowsize15) | 是 | 否 | 画中画窗口大小。 |

## PiPTemplateType

支持设备PhonePC/2in1TabletTVWearable

画中画媒体类型枚举。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 值 | 说明 |
| --- | --- | --- |
| VIDEO_PLAY | 0 | 表示将要切换为画中画播放的媒体类型是视频，系统依此加载视频播放模板。 |
| VIDEO_CALL | 1 | 表示将要切换为画中画播放的媒体类型是视频通话，系统依此加载视频通话模板。 |
| VIDEO_MEETING | 2 | 表示将要切换为画中画播放的媒体类型是视频会议，系统依此加载视频会议模板。 |
| VIDEO_LIVE | 3 | 表示将要切换为画中画播放的媒体类型是直播，系统依此加载直播模板。 |

## PiPState

支持设备PhonePC/2in1TabletTVWearable

画中画生命周期状态枚举。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 值 | 说明 |
| --- | --- | --- |
| ABOUT_TO_START | 1 | 表示画中画将要启动。 |
| STARTED | 2 | 表示画中画已经启动。 |
| ABOUT_TO_STOP | 3 | 表示画中画将要停止。 |
| STOPPED | 4 | 表示画中画已经停止。 |
| ABOUT_TO_RESTORE | 5 | 表示画中画将从小窗播放恢复到原始播放界面。 |
| ERROR | 6 | 表示画中画生命周期执行过程出现了异常。 |

## PiPControlGroup12+

支持设备PhonePC/2in1TabletTVWearable

type PiPControlGroup = VideoPlayControlGroup | VideoCallControlGroup | VideoMeetingControlGroup | VideoLiveControlGroup

画中画控制面板的可选控件组列表，应用可以配置是否显示可选控件。默认情况下控制面板只显示基础控件（如视频播放控件组的播放/暂停控件）。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 类型 | 说明 |
| --- | --- |
| [VideoPlayControlGroup](js-apis-pipwindow.md#videoplaycontrolgroup12) | 视频播放控件组。 |
| [VideoCallControlGroup](js-apis-pipwindow.md#videocallcontrolgroup12) | 视频通话控件组。 |
| [VideoMeetingControlGroup](js-apis-pipwindow.md#videomeetingcontrolgroup12) | 视频会议控件组。 |
| [VideoLiveControlGroup](js-apis-pipwindow.md#videolivecontrolgroup12) | 视频直播控件组。 |

## VideoPlayControlGroup12+

支持设备PhonePC/2in1TabletTVWearable

视频播放控件组枚举。仅当[PiPTemplateType](js-apis-pipwindow.md#piptemplatetype)为VIDEO_PLAY时使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 值 | 说明 |
| --- | --- | --- |
| VIDEO_PREVIOUS_NEXT | 101 | 视频上一个/下一个控件组。  与视频快进/后退控件组为互斥控件组。如添加视频快进/后退控件组，则不可添加该控件组。 |
| FAST_FORWARD_BACKWARD | 102 | 视频快进/后退控件组。  与视频上一个/下一个控件组为互斥控件组。如添加视频上一个/下一个控件组，则不可添加该控件组。 |

## VideoCallControlGroup12+

支持设备PhonePC/2in1TabletTVWearable

视频通话控件组枚举。仅当[PiPTemplateType](js-apis-pipwindow.md#piptemplatetype) 为VIDEO_CALL时使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 值 | 说明 |
| --- | --- | --- |
| MICROPHONE_SWITCH | 201 | 打开/关闭麦克风控件组。 |
| HANG_UP_BUTTON | 202 | 挂断控件组。 |
| CAMERA_SWITCH | 203 | 打开/关闭摄像头控件组。 |
| MUTE_SWITCH | 204 | 静音控件组。 |

## VideoMeetingControlGroup12+

支持设备PhonePC/2in1TabletTVWearable

视频会议控件组枚举。仅当[PiPTemplateType](js-apis-pipwindow.md#piptemplatetype) 为VIDEO_MEETING时使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 值 | 说明 |
| --- | --- | --- |
| HANG_UP_BUTTON | 301 | 挂断控件组。 |
| CAMERA_SWITCH | 302 | 打开/关闭摄像头控件组。 |
| MUTE_SWITCH | 303 | 静音控件组。 |
| MICROPHONE_SWITCH | 304 | 打开/关闭麦克风控件组。 |

## VideoLiveControlGroup12+

支持设备PhonePC/2in1TabletTVWearable

视频直播控件组枚举。仅当[PiPTemplateType](js-apis-pipwindow.md#piptemplatetype) 为VIDEO_LIVE时使用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 值 | 说明 |
| --- | --- | --- |
| VIDEO_PLAY_PAUSE | 401 | 播放/暂停直播控件组。 |
| MUTE_SWITCH | 402 | 静音控件组。 |

## PiPActionEventType

支持设备PhonePC/2in1TabletTVWearable

type PiPActionEventType = PiPVideoActionEvent | PiPCallActionEvent | PiPMeetingActionEvent | PiPLiveActionEvent

画中画控制面板控件动作事件类型，支持以下四种。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 类型 | 说明 |
| --- | --- |
| [PiPVideoActionEvent](js-apis-pipwindow.md#pipvideoactionevent) | 视频播放控制面板控件事件类型。 |
| [PiPCallActionEvent](js-apis-pipwindow.md#pipcallactionevent) | 视频通话控制面板控件事件类型。 |
| [PiPMeetingActionEvent](js-apis-pipwindow.md#pipmeetingactionevent) | 视频会议控制面板控件事件类型。 |
| [PiPLiveActionEvent](js-apis-pipwindow.md#pipliveactionevent) | 直播控制面板控件事件类型。 |

## PiPVideoActionEvent

支持设备PhonePC/2in1TabletTVWearable

type PiPVideoActionEvent = 'playbackStateChanged' | 'nextVideo' | 'previousVideo' | 'fastForward' | 'fastBackward'

视频播放控制事件类型。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 类型 | 说明 |
| --- | --- |
| 'playbackStateChanged' | 播放状态发生了变化。 |
| 'nextVideo' | 播放下一个视频。 |
| 'previousVideo' | 播放上一个视频。 |
| 'fastForward'12+ | 视频进度快进。从API version 12 开始支持。 |
| 'fastBackward'12+ | 视频进度后退。从API version 12 开始支持。 |

## PiPCallActionEvent

支持设备PhonePC/2in1TabletTVWearable

type PiPCallActionEvent = 'hangUp' | 'micStateChanged' | 'videoStateChanged' | 'voiceStateChanged'

视频通话控制事件类型。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 类型 | 说明 |
| --- | --- |
| 'hangUp' | 挂断视频通话。 |
| 'micStateChanged' | 打开或关闭麦克风。 |
| 'videoStateChanged' | 打开或关闭摄像头。 |
| 'voiceStateChanged'12+ | 静音或解除静音。 |

## PiPMeetingActionEvent

支持设备PhonePC/2in1TabletTVWearable

type PiPMeetingActionEvent = 'hangUp' | 'voiceStateChanged' | 'videoStateChanged' | 'micStateChanged'

视频会议控制事件类型。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 类型 | 说明 |
| --- | --- |
| 'hangUp' | 挂断视频会议。 |
| 'voiceStateChanged' | 静音或解除静音。 |
| 'videoStateChanged' | 打开或关闭摄像头。 |
| 'micStateChanged'12+ | 打开或关闭麦克风。 |

## PiPLiveActionEvent

支持设备PhonePC/2in1TabletTVWearable

type PiPLiveActionEvent = 'playbackStateChanged' | 'voiceStateChanged'

直播控制事件类型。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 类型 | 说明 |
| --- | --- |
| 'playbackStateChanged' | 播放或暂停直播。 |
| 'voiceStateChanged'12+ | 静音或解除静音。 |

## PiPControlStatus12+

支持设备PhonePC/2in1TabletTVWearable

控制面板控件状态枚举。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 值 | 说明 |
| --- | --- | --- |
| PLAY | 1 | 播放。 |
| PAUSE | 0 | 暂停。 |
| OPEN | 1 | 打开。 |
| CLOSE | 0 | 关闭。 |

## PiPControlType12+

支持设备PhonePC/2in1TabletTVWearable

控制面板控件类型枚举。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 值 | 说明 |
| --- | --- | --- |
| VIDEO_PLAY_PAUSE | 0 | 播放/暂停控件。 |
| VIDEO_PREVIOUS | 1 | 视频上一个控件。 |
| VIDEO_NEXT | 2 | 视频下一个控件。 |
| FAST_FORWARD | 3 | 视频快进控件 |
| FAST_BACKWARD | 4 | 视频快退控件。 |
| HANG_UP_BUTTON | 5 | 挂断控件。 |
| MICROPHONE_SWITCH | 6 | 打开/关闭麦克风控件。 |
| CAMERA_SWITCH | 7 | 打开/关闭摄像头控件。 |
| MUTE_SWITCH | 8 | 打开/关闭静音控件。 |

## ControlPanelActionEventCallback12+

支持设备PhonePC/2in1TabletTVWearable

type ControlPanelActionEventCallback = (event: PiPActionEventType, status?: number) => void

描述画中画控制面板控件动作事件回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [PiPActionEventType](js-apis-pipwindow.md#pipactioneventtype) | 是 | 回调画中画控制面板控件动作事件类型。  应用依据控件动作事件做相应处理，如触发'playbackStateChanged'事件时，需要开始或停止视频。 |
| status | number | 否 | 表示可切换状态的控件当前的状态，如具备打开和关闭两种状态的麦克风控件组、摄像头控件组和静音控件组，打开为1，关闭为0。其余控件该参数返回默认值-1。 |

## ControlEventParam12+

支持设备PhonePC/2in1TabletTVWearable

画中画控制面板控件动作回调的参数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| controlType | [PiPControlType](js-apis-pipwindow.md#pipcontroltype12) | 否 | 否 | 回调画中画控制面板控件动作事件类型。应用依据控件类型做相应处理，如视频模板中暂停/播放控件被点击时，需要开始或停止视频。 |
| status | [PiPControlStatus](js-apis-pipwindow.md#pipcontrolstatus12) | 否 | 是 | 表示可切换状态的控件当前的状态，如具备打开和关闭两种状态的麦克风控件组、摄像头控件组和静音控件组，打开为PiPControlStatus.PLAY，关闭为PiPControlStatus.PAUSE。如不具备开/关和播放/暂停状态的挂断控件默认返回值为-1。 |

## PiPController

支持设备PhonePC/2in1TabletTVWearable

画中画控制器实例。用于启动、停止画中画以及更新回调注册等。

下列API示例中都需先使用[PiPWindow.create()](js-apis-pipwindow.md#pipwindowcreate)方法获取到PiPController实例，再通过此实例调用对应方法。

**系统能力：** SystemCapability.Window.SessionManager

### startPiP

支持设备PhonePC/2in1TabletTVWearable

startPiP(): Promise<void>

启动画中画，使用Promise异步回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[窗口错误码](errorcode-window.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 1300012 | The PiP window state is abnormal. |
| 1300013 | Failed to create the PiP window. |
| 1300014 | PiP internal error. |
| 1300015 | Repeated PiP operation. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. //开发者可根据pipController的定义方式自行实现pipController的调用
2. let promise : Promise<void> = this.pipController.startPiP();
3. promise.then(() => {
4. console.info(`Succeeded in starting pip.`);
5. }).catch((err: BusinessError) => {
6. console.error(`Failed to start pip. Cause:${err.code}, message:${err.message}`);
7. });
```

### stopPiP

支持设备PhonePC/2in1TabletTVWearable

stopPiP(): Promise<void>

停止画中画，使用Promise异步回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[窗口错误码](errorcode-window.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 1300011 | Failed to destroy the PiP window. |
| 1300012 | The PiP window state is abnormal. |
| 1300015 | Repeated PiP operation. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let promise : Promise<void> = this.pipController.stopPiP();
2. promise.then(() => {
3. console.info(`Succeeded in stopping pip.`);
4. }).catch((err: BusinessError) => {
5. console.error(`Failed to stop pip. Cause:${err.code}, message:${err.message}`);
6. });
```

### setAutoStartEnabled

支持设备PhonePC/2in1TabletTVWearable

setAutoStartEnabled(enable: boolean): void

设置是否在返回桌面时自动启动画中画，默认不自动拉起。

在使用xComponent方案实现画中画功能并结合Navigation进行路由管理时，首次调用setAutoStartEnabled(true)方法，系统会缓存当前应用传入的NavigationId的栈顶信息。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enable | boolean | 是 | 如返回桌面时需自动启动画中画，则该参数配置为true，否则为false。若设置中自动启动画中画开关为关闭状态，就算该参数配置为true，应用返回桌面时也不会自动启动画中画窗口。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let enable: boolean = true;
2. this.pipController.setAutoStartEnabled(enable);
```

### updateContentSize

支持设备PhonePC/2in1TabletTVWearable

updateContentSize(width: number, height: number): void

当媒体源切换时，向画中画控制器更新媒体源尺寸信息。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| width | number | 是 | 表示媒体内容宽度，必须为大于0的数字，单位为px。用于更新画中画窗口比例。 |
| height | number | 是 | 表示媒体内容高度，必须为大于0的数字，单位为px。用于更新画中画窗口比例。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Params error. Possible causes: 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let width: number = 540; // 假设当前内容宽度变为540px。
2. let height: number = 960; // 假设当前内容高度变为960px。
3. this.pipController.updateContentSize(width, height);
```

### updatePiPControlStatus12+

支持设备PhonePC/2in1TabletTVWearable

updatePiPControlStatus(controlType: PiPControlType, status: PiPControlStatus): void

更新画中画控制面板控件功能状态。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| controlType | [PiPControlType](js-apis-pipwindow.md#pipcontroltype12) | 是 | 表示画中画控制面板控件类型。目前仅支持VIDEO_PLAY_PAUSE、MICROPHONE_SWITCH、CAMERA_SWITCH和MUTE_SWITCH这几种控件类型，传入其他控件类型无效。 |
| status | [PiPControlStatus](js-apis-pipwindow.md#pipcontrolstatus12) | 是 | 表示画中画控制面板控件状态。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Params error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let controlType: PiPWindow.PiPControlType = PiPWindow.PiPControlType.VIDEO_PLAY_PAUSE; // 视频播放控制面板中播放/暂停控件。
2. let status: PiPWindow.PiPControlStatus = PiPWindow.PiPControlStatus.PLAY; // 视频播放控制面板中播放/暂停控件为播放状态。
3. this.pipController.updatePiPControlStatus(controlType, status);
```

### updateContentNode18+

支持设备PhonePC/2in1TabletTVWearable

updateContentNode(contentNode: typeNode.XComponent): Promise<void>

更新画中画节点内容。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| contentNode | [typeNode.XComponent](js-apis-arkui-framenode.md#xcomponent12) | 是 | 用于渲染画中画窗口中的内容。该参数不能为空。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Params error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed |
| 801 | Capability not supported.Failed to call the API due to limited device capabilities. |
| 1300014 | PiP internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { typeNode, UIContext } from '@kit.ArkUI';

3. let context: UIContext | undefined = undefined; // 可传入UIContext或在布局中通过this.getUIContext()为context赋有效值

5. try {
6. let contentNode = typeNode.createNode(context, "XComponent");
7. this.pipController.updateContentNode(contentNode);
8. } catch (exception) {
9. console.error(`Failed to update content node. Cause: ${exception.code}, message: ${exception.message}`);
10. }
```

### setPiPControlEnabled12+

支持设备PhonePC/2in1TabletTVWearable

setPiPControlEnabled(controlType: PiPControlType, enabled: boolean): void

更新控制面板控件使能状态。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| controlType | [PiPControlType](js-apis-pipwindow.md#pipcontroltype12) | 是 | 表示画中画控制面板控件类型。 |
| enabled | boolean | 是 | 表示画中画控制面板控件使能状态。true表示控件为可使用状态，false则为禁用状态。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Params error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let controlType: PiPWindow.PiPControlType = PiPWindow.PiPControlType.VIDEO_PLAY_PAUSE; // 视频播放控制面板中播放/暂停控件。
2. let enabled: boolean = false; // 视频播放控制面板中播放/暂停控件为禁用状态。
3. this.pipController.setPiPControlEnabled(controlType, enabled);
```

### getPiPWindowInfo15+

支持设备PhonePC/2in1TabletTVWearable

getPiPWindowInfo(): Promise<[PiPWindowInfo](js-apis-pipwindow.md#pipwindowinfo15)>

获取画中画窗口信息。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[PiPWindowInfo](js-apis-pipwindow.md#pipwindowinfo15)> | Promise对象，返回当前画中画窗口信息。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[窗口错误码](errorcode-window.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 801 | Capability not supported. Failed to call the API due to limited device capabilities. |
| 1300014 | PiP internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let pipWindowInfo: PiPWindow.PiPWindowInfo | undefined = undefined;
2. try {
3. let promise : Promise<PiPWindow.PiPWindowInfo> = this.pipController.getPiPWindowInfo();
4. promise.then((data) => {
5. pipWindowInfo = data;
6. console.info('Success in get pip window info. Info: ' + JSON.stringify(data));
7. }).catch((err: BusinessError) => {
8. console.error(`Failed to get pip window info. Cause code: ${err.code}, message: ${err.message}`);
9. });
10. } catch (exception) {
11. console.error(`Failed to get pip window info. Cause code: ${exception.code}, message: ${exception.message}`);
12. }
```

### getPiPSettingSwitch20+

支持设备PhonePC/2in1TabletTVWearable

getPiPSettingSwitch(): Promise<boolean>

获取设置中自动启动画中画开关的状态。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

**设备行为差异：** 该接口在Phone设备、Tablet设备中可正常调用，在其他设备中返回801错误码。

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象，返回当前自动启动画中画开关状态，true表示开启，false表示关闭。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[窗口错误码](errorcode-window.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 801 | Capability not supported. Failed to call the API due to limited device capabilities. |
| 1300014 | PiP internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let pipSwitchStatus: boolean | undefined = undefined;
2. try {
3. let promise : Promise<boolean> = this.pipController.getPiPSettingSwitch();
4. promise.then((data) => {
5. pipSwitchStatus = data;
6. console.info('Succeeded in getting pip switch status. switchStatus: ' + JSON.stringify(data));
7. }).catch((err: BusinessError) => {
8. console.error(`Failed to get pip switch status. Cause code: ${err.code}, message: ${err.message}`);
9. });
10. } catch (exception) {
11. console.error(`Failed to get pip switch status. Cause code: ${exception.code}, message: ${exception.message}`);
12. }
```

### on('stateChange')

支持设备PhonePC/2in1TabletTVWearable

on(type: 'stateChange', callback: (state: PiPState, reason: string) => void): void

开启画中画生命周期状态的监听，建议在不需要使用时关闭监听，否则可能存在内存泄漏。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 监听事件，固定为'stateChange'，即画中画生命周期状态变化事件。 |
| callback | function | 是 | 回调生命周期状态变化事件以及原因。  state：[PiPState](js-apis-pipwindow.md#pipstate)，表示当前画中画生命周期状态。  reason：string，表示当前生命周期的切换原因。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.pipController.on('stateChange', (state: PiPWindow.PiPState, reason: string) => {
2. let curState: string = '';
3. switch (state) {
4. case PiPWindow.PiPState.ABOUT_TO_START:
5. curState = 'ABOUT_TO_START';
6. break;
7. case PiPWindow.PiPState.STARTED:
8. curState = 'STARTED';
9. break;
10. case PiPWindow.PiPState.ABOUT_TO_STOP:
11. curState = 'ABOUT_TO_STOP';
12. break;
13. case PiPWindow.PiPState.STOPPED:
14. curState = 'STOPPED';
15. break;
16. case PiPWindow.PiPState.ABOUT_TO_RESTORE:
17. curState = 'ABOUT_TO_RESTORE';
18. break;
19. case PiPWindow.PiPState.ERROR:
20. curState = 'ERROR';
21. break;
22. default:
23. break;
24. }
25. console.info('stateChange:' + curState + ' reason:' + reason);
26. });
```

### off('stateChange')

支持设备PhonePC/2in1TabletTVWearable

off(type: 'stateChange'): void

关闭画中画生命周期状态的监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 监听事件，固定为'stateChange'，即画中画生命周期状态变化事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.pipController.off('stateChange');
```

### on('controlPanelActionEvent')

支持设备PhonePC/2in1TabletTVWearable

on(type: 'controlPanelActionEvent', callback: ControlPanelActionEventCallback): void

开启画中画控制面板控件动作事件的监听，建议在不需要使用时关闭监听，否则可能存在内存泄漏。推荐使用[on('controlEvent')](js-apis-pipwindow.md#oncontrolevent12)来开启画中画控制面板控件动作事件的监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 监听事件，固定为'controlPanelActionEvent'，即画中画控制面板控件动作事件。 |
| callback | [ControlPanelActionEventCallback](js-apis-pipwindow.md#controlpanelactioneventcallback12) | 是 | 描述画中画控制面板控件动作事件回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.pipController.on('controlPanelActionEvent', (event: PiPWindow.PiPActionEventType, status?: number) => {
2. switch (event) {
3. case 'playbackStateChanged':
4. if (status === 0) {
5. //停止视频
6. } else if (status === 1) {
7. //播放视频
8. }
9. break;
10. case 'nextVideo':
11. // 切换到下一个视频
12. break;
13. case 'previousVideo':
14. // 切换到上一个视频
15. break;
16. case 'fastForward':
17. // 视频进度快进
18. break;
19. case 'fastBackward':
20. // 视频进度后退
21. break;
22. default:
23. break;
24. }
25. console.info('registerActionEventCallback, event:' + event);
26. });
```

### on('controlEvent')12+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'controlEvent', callback: Callback<ControlEventParam>): void

开启画中画控制面板控件动作事件的监听，建议在不需要使用时关闭监听，否则可能存在内存泄漏。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 监听事件，固定为'controlEvent'，即画中画控制面板控件动作事件。 |
| callback | Callback<[ControlEventParam](js-apis-pipwindow.md#controleventparam12)> | 是 | 描述画中画控制面板控件动作事件回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.pipController.on('controlEvent', (control) => {
2. switch (control.controlType) {
3. case PiPWindow.PiPControlType.VIDEO_PLAY_PAUSE:
4. if (control.status === PiPWindow.PiPControlStatus.PAUSE) {
5. //停止视频
6. } else if (control.status === PiPWindow.PiPControlStatus.PLAY) {
7. //播放视频
8. }
9. break;
10. case PiPWindow.PiPControlType.VIDEO_NEXT:
11. // 切换到下一个视频
12. break;
13. case PiPWindow.PiPControlType.VIDEO_PREVIOUS:
14. // 切换到上一个视频
15. break;
16. case PiPWindow.PiPControlType.FAST_FORWARD:
17. // 视频进度快进
18. break;
19. case PiPWindow.PiPControlType.FAST_BACKWARD:
20. // 视频进度后退
21. break;
22. default:
23. break;
24. }
25. console.info('registerControlEventCallback, controlType:' + control.controlType + ', status' + control.status);
26. });
```

### off('controlPanelActionEvent')

支持设备PhonePC/2in1TabletTVWearable

off(type: 'controlPanelActionEvent'): void

关闭画中画控制面板控件动作事件的监听。推荐使用[off('controlEvent')](js-apis-pipwindow.md#offcontrolevent12)来关闭画中画控制面板控件动作事件的监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 监听事件，固定为'controlPanelActionEvent'，即画中画控制面板控件动作事件。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.pipController.off('controlPanelActionEvent');
```

### off('controlEvent')12+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'controlEvent', callback?: Callback<ControlEventParam>): void

关闭画中画控制面板控件动作事件的监听。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 监听事件，固定为'controlEvent'，即画中画控制面板控件动作事件。 |
| callback | Callback<[ControlEventParam](js-apis-pipwindow.md#controleventparam12)> | 否 | 描述画中画控制面板控件动作事件回调。如果不传该参数时，解除type为'controlEvent'的所有回调。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. this.pipController.off('controlEvent', () => {}
);
```

### on('pipWindowSizeChange')15+

支持设备PhonePC/2in1TabletTVWearable

on(type: 'pipWindowSizeChange', callback: Callback<PiPWindowSize>): void

开启画中画窗口尺寸变化事件的监听，建议在不需要使用时关闭监听，否则可能存在内存泄漏。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 监听事件，固定为'pipWindowSizeChange'，即画中画窗口尺寸变化事件。 |
| callback | Callback<[PiPWindowSize](js-apis-pipwindow.md#pipwindowsize15)> | 是 | 回调函数。返回当前画中画窗口的尺寸。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[窗口错误码](errorcode-window.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Params error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | Capability not supported.Failed to call the API due to limited device capabilities. |
| 1300014 | PiP internal error. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. try {
2. this.pipController.on('pipWindowSizeChange', (size: PiPWindow.PiPWindowSize) => {
3. console.info('Succeeded in enabling the listener for pip window size changes. size: ' + JSON.stringify(size));
4. });
5. } catch (exception) {
6. console.error(`Failed to enable the listener for pip window size changes. Cause code: ${exception.code}, message: ${exception.message}`);
7. }
```

### off('pipWindowSizeChange')15+

支持设备PhonePC/2in1TabletTVWearable

off(type: 'pipWindowSizeChange', callback?: Callback<PiPWindowSize>): void

关闭画中画窗口尺寸变化事件的监听。

**元服务API：** 从API version 15开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.Window.SessionManager

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | string | 是 | 监听事件，固定为'pipWindowSizeChange'，即画中画窗口尺寸变化事件。 |
| callback | Callback<[PiPWindowSize](js-apis-pipwindow.md#pipwindowsize15)> | 否 | 回调函数。返回当前画中画窗口的尺寸。如果传入参数，则关闭该监听。如果未传入参数，解除type为'pipWindowSizeChange'的所有回调。 |

**错误码：**

以下错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[窗口错误码](errorcode-window.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Params error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 801 | Capability not supported.Failed to call the API due to limited device capabilities. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. const callback = (size: PiPWindow.PiPWindowSize) => {
2. // ...
3. }
4. try {
5. // 通过on接口开启监听
6. this.pipController.on('pipWindowSizeChange', callback);
7. } catch (exception) {
8. console.error(`Failed to enable the listener for pip window size changes. Cause code: ${exception.code}, message: ${exception.message}`);
9. }

11. try {
12. // 关闭指定callback的监听
13. this.pipController.off('pipWindowSizeChange', callback);
14. // 如果通过on开启多个callback进行监听，同时关闭所有监听：
15. this.pipController.off('pipWindowSizeChange');
16. } catch (exception) {
17. console.error(`Failed to disable the listener for pip window size changes. Cause code: ${exception.code}, message: ${exception.message}`);
18. }
```
