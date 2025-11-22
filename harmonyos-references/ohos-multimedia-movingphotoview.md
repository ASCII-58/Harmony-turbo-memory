---
title: '@ohos.multimedia.movingphotoview (动态照片)-ArkTS组件-Media Library Kit（媒体文件管理服务）-媒体
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ohos-multimedia-movingphotoview
generated: '2025-10-18 13:34:18'
---

用于播放动态照片文件并控制其播放状态的组件。

说明

该组件从API Version 12开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

当前不支持在预览器中使用MovingPhotoView组件。

## 导入模块

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```javascript
1. import { MovingPhotoView, MovingPhotoViewController, MovingPhotoViewAttribute }
from '@kit.MediaLibraryKit';
```

## MovingPhotoView

支持设备PhonePC/2in1TabletTV

说明

- 当前不支持动态属性设置。
- 当前不支持ArkUI通用属性ComponentOptions中expandSafeArea属性设置。
- 该组件长按触发播放时组件区域放大为1.1倍。
- 该组件使用[AVPlayer](arkts-apis-media-avplayer.md)进行播放，同时开启的AVPlayer个数不建议超过3个，超过3个可能会出现视频播放卡顿现象。

MovingPhotoView(options: MovingPhotoViewOptions)

**参数：**

| 参数名 | 参数类型 | 必填 | 参数描述 |
| --- | --- | --- | --- |
| options | [MovingPhotoViewOptions](ohos-multimedia-movingphotoview.md#movingphotoviewoptions) | 是 | 动态照片信息。 |

## MovingPhotoViewOptions

支持设备PhonePC/2in1TabletTV

| 参数名 | 参数类型 | 必填 | 参数描述 |
| --- | --- | --- | --- |
| movingPhoto | [MovingPhoto](arkts-apis-photoaccesshelper-movingphoto.md) | 是 | 支持媒体库MovingPhoto数据源，具体信息详见[MovingPhoto说明](arkts-apis-photoaccesshelper-movingphoto.md)。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| controller | [MovingPhotoViewController](ohos-multimedia-movingphotoview.md#movingphotoviewcontroller) | 否 | 设置动态照片控制器，可以控制动态照片的播放状态。  **元服务API：** 从API version 12开始，该接口支持在元服务中使用。 |
| imageAIOptions18+ | [ImageAIOptions](ts-image-common.md#imageaioptions12) | 否 | 设置动态照片AI分析选项，可配置分析类型或绑定一个分析控制器。  **元服务API：** 从API version 18开始，该接口支持在元服务中使用。 |

## 属性

支持设备PhonePC/2in1TabletTV

除支持[通用属性](ts-component-general-attributes.md)外，还支持以下属性：

### muted

支持设备PhonePC/2in1TabletTV

muted(isMuted: boolean)

设置是否静音。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isMuted | boolean | 是 | 是否静音。  默认值：false。  false：非静音。  true：静音。 |

### objectFit

支持设备PhonePC/2in1TabletTV

objectFit(value: ImageFit)

设置动态照片显示模式。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ImageFit](ts-appendix-enums.md#imagefit) | 是 | 视频显示模式。  默认值：Cover。 |

### autoPlayPeriod13+

支持设备PhonePC/2in1TabletTV

autoPlayPeriod(startTime: number, endTime: number)

设置自动播放区间，附属于autoPlay的子配置项。

在调用此方法前，需将[autoPlay](ohos-multimedia-movingphotoview.md#autoplay13)设置为true，设置自动播放，否则指定的视频区间(startTime, endTime)无法生效。

**元服务API：** 从API version 13开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| startTime | number | 是 | 区间播放开始时间，单位：ms。  取值范围：大于等于0。 |
| endTime | number | 是 | 区间播放结束时间，单位：ms。  取值范围：大于startTime。 |

### autoPlay13+

支持设备PhonePC/2in1TabletTV

autoPlay(isAutoPlay: boolean)

设置自动播放，自动播放一遍视频。

动态照片加载完成后，准备播放时可以调用，播放完成后显示静态图。

**元服务API：** 从API version 13开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isAutoPlay | boolean | 是 | 是否自动播放。  false：不自动播放。  true：自动播放。  默认值：false。 |

### repeatPlay13+

支持设备PhonePC/2in1TabletTV

repeatPlay(isRepeatPlay: boolean)

设置循环播放，重复播放视频。 repeatPlay与autoPlay及长按播放互斥，repeatPlay设置时，autoPlay和长按播放均不生效。

**元服务API：** 从API version 13开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| isRepeatPlay | boolean | 是 | 是否循环播放。  false：不循环播放。  true：循环播放。  默认值：false。 |

### enableAnalyzer18+

支持设备PhonePC/2in1TabletTV

enableAnalyzer(enabled: boolean)

设置该图片是否支持AI分析，当前支持主体识别、文字识别和对象查找等功能。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| enabled | boolean | 是 | 是否开启AI分析。  false：不开启AI分析。  true：开启AI分析。  默认值：true。 |

## 事件

支持设备PhonePC/2in1TabletTV

除支持[通用事件](ts-component-general-events.md)外，还支持以下事件：

### onComplete13+

支持设备PhonePC/2in1TabletTV

onComplete(callback: MovingPhotoViewEventCallback)

动态照片加载完成图片时触发该事件。

**元服务API：** 从API version 13开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [MovingPhotoViewEventCallback](ohos-multimedia-movingphotoview.md#movingphotovieweventcallback) | 是 | 动态照片加载完成图片的回调。 |

### onStart

支持设备PhonePC/2in1TabletTV

onStart(callback: MovingPhotoViewEventCallback)

播放时触发该事件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [MovingPhotoViewEventCallback](ohos-multimedia-movingphotoview.md#movingphotovieweventcallback) | 是 | 动态照片开始播放时触发的回调。 |

### onPause

支持设备PhonePC/2in1TabletTV

onPause(callback: MovingPhotoViewEventCallback)

播放暂停时触发该事件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [MovingPhotoViewEventCallback](ohos-multimedia-movingphotoview.md#movingphotovieweventcallback) | 是 | 动态照片播放暂停时触发的回调。 |

### onFinish

支持设备PhonePC/2in1TabletTV

onFinish(callback: MovingPhotoViewEventCallback)

播放结束时触发该事件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [MovingPhotoViewEventCallback](ohos-multimedia-movingphotoview.md#movingphotovieweventcallback) | 是 | 动态照片播放结束时触发的回调。 |

### onError

支持设备PhonePC/2in1TabletTV

onError(callback: MovingPhotoViewEventCallback)

播放失败时触发该事件。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [MovingPhotoViewEventCallback](ohos-multimedia-movingphotoview.md#movingphotovieweventcallback) | 是 | 动态照片播放失败时触发的回调。 |

### onStop

支持设备PhonePC/2in1TabletTV

onStop(callback: MovingPhotoViewEventCallback)

播放停止时触发该事件(当stop()方法被调用后触发)。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [MovingPhotoViewEventCallback](ohos-multimedia-movingphotoview.md#movingphotovieweventcallback) | 是 | 动态照片停止播放时触发的回调。 |

### onPrepared20+

支持设备PhonePC/2in1TabletTV

onPrepared(callback: MovingPhotoViewEventCallback)

动态照片准备播放时触发该事件。

**元服务API：** 从API version 20开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [MovingPhotoViewEventCallback](ohos-multimedia-movingphotoview.md#movingphotovieweventcallback) | 是 | 动态照片准备播放时的回调。 |

## MovingPhotoViewEventCallback

支持设备PhonePC/2in1TabletTV

declare type MovingPhotoViewEventCallback = () => void

动态照片播放状态发生变化时触发的回调。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

## MovingPhotoViewController

支持设备PhonePC/2in1TabletTV

一个MovingPhotoViewController对象可以控制一个MovingPhotoView，可用视频播放实例请参考[@ohos.multimedia.media](arkts-apis-media.md)。

### constructor

支持设备PhonePC/2in1TabletTV

constructor()

MovingPhotoViewController的构造函数。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

### startPlayback

支持设备PhonePC/2in1TabletTV

startPlayback()

开始播放，动态照片加载完成后，在播放准备，暂停，完成时调用。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

### stopPlayback

支持设备PhonePC/2in1TabletTV

stopPlayback()

停止播放，再次播放时从头开始播放。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

### refreshMovingPhoto18+

支持设备PhonePC/2in1TabletTV

refreshMovingPhoto()

强制刷新动态照片组件加载的视频和图片资源，会打断组件当前的行为，使用时要谨慎。

**元服务API：** 从API version 18开始，该接口支持在元服务中使用。

**系统能力：** SystemCapability.FileManagement.PhotoAccessHelper.Core

## 示例1：多种形式播放动态照片

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { photoAccessHelper } from '@kit.MediaLibraryKit';
3. import { emitter } from '@kit.BasicServicesKit';
4. import { dataSharePredicates } from '@kit.ArkData';
5. import { MovingPhotoView, MovingPhotoViewController, MovingPhotoViewAttribute } from '@kit.MediaLibraryKit';

7. const PHOTO_SELECT_EVENT_ID: number = 80001

9. @Entry
10. @Component
11. struct MovingPhotoViewDemo {
12. @State src: photoAccessHelper.MovingPhoto | undefined = undefined
13. @State isMuted: boolean = false
14. controller: MovingPhotoViewController = new MovingPhotoViewController()
15. private uiContext: UIContext = this.getUIContext()

17. aboutToAppear(): void {
18. emitter.on({
19. eventId: PHOTO_SELECT_EVENT_ID,
20. priority: emitter.EventPriority.IMMEDIATE,
21. }, (eventData: emitter.EventData) => {
22. this.src = AppStorage.get<photoAccessHelper.MovingPhoto>('mv_data') as photoAccessHelper.MovingPhoto
23. })
24. }

26. aboutToDisappear(): void {
27. emitter.off(PHOTO_SELECT_EVENT_ID)
28. }

30. build() {
31. Column() {
32. Row() {
33. Button('PICK')
34. .margin(5)
35. .onClick(async () => {
36. try {
37. let uris: Array<string> = []
38. const photoSelectOptions = new photoAccessHelper.PhotoSelectOptions()
39. photoSelectOptions.MIMEType = photoAccessHelper.PhotoViewMIMETypes.IMAGE_VIDEO_TYPE
40. photoSelectOptions.maxSelectNumber = 2
41. const photoViewPicker = new photoAccessHelper.PhotoViewPicker()
42. let photoSelectResult: photoAccessHelper.PhotoSelectResult = await photoViewPicker.select(photoSelectOptions)
43. uris = photoSelectResult.photoUris
44. if (uris[0]) {
45. this.handlePickerResult(this.uiContext.getHostContext()!, uris[0], new MediaDataHandlerMovingPhoto())
46. }
47. } catch (e) {
48. console.error(`pick file failed`)
49. }
50. })
51. }
52. .alignItems(VerticalAlign.Center)
53. .justifyContent(FlexAlign.Center)
54. .height('15%')

56. Row() {
57. Column() {
58. MovingPhotoView({
59. movingPhoto: this.src,
60. controller: this.controller
61. })
62. .width('100%')
63. .height('100%')
64. .muted(this.isMuted)
65. .autoPlay(true)
66. .repeatPlay(false)
67. .autoPlayPeriod(0, 600)
68. .objectFit(ImageFit.Cover)
69. .onComplete(() => {
70. console.info('Completed');
71. })
72. .onStart(() => {
73. console.info('onStart')
74. })
75. .onFinish(() => {
76. console.info('onFinish')
77. })
78. .onStop(() => {
79. console.info('onStop')
80. })
81. .onError(() => {
82. console.error('onError')
83. })
84. }
85. }
86. .height('70%')

88. Row() {
89. Button('start')
90. .onClick(() => {
91. this.controller.startPlayback()
92. })
93. .margin(5)
94. Button('stop')
95. .onClick(() => {
96. this.controller.stopPlayback()
97. })
98. .margin(5)
99. Button('mute')
100. .onClick(() => {
101. this.isMuted = !this.isMuted
102. })
103. .margin(5)
104. }
105. .alignItems(VerticalAlign.Center)
106. .justifyContent(FlexAlign.Center)
107. .height('15%')
108. }
109. }

111. async handlePickerResult(context: Context, uri: string, handler: photoAccessHelper.MediaAssetDataHandler<photoAccessHelper.MovingPhoto>): Promise<void> {
112. let uriPredicates: dataSharePredicates.DataSharePredicates = new dataSharePredicates.DataSharePredicates();
113. uriPredicates.equalTo('uri', uri)
114. let fetchOptions: photoAccessHelper.FetchOptions = {
115. fetchColumns: [],
116. predicates: uriPredicates
117. };
118. let phAccessHelper = photoAccessHelper.getPhotoAccessHelper(context)
119. let assetResult = await phAccessHelper.getAssets(fetchOptions)
120. let asset = await assetResult.getFirstObject()
121. let requestOptions: photoAccessHelper.RequestOptions = {
122. deliveryMode: photoAccessHelper.DeliveryMode.FAST_MODE,
123. }
124. try {
125. photoAccessHelper.MediaAssetManager.requestMovingPhoto(context, asset, requestOptions, handler)
126. } catch (err) {
127. console.error("request error: ", err)
128. }
129. }
130. }

132. class MediaDataHandlerMovingPhoto implements photoAccessHelper.MediaAssetDataHandler<photoAccessHelper.MovingPhoto> {
133. async onDataPrepared(movingPhoto: photoAccessHelper.MovingPhoto) {
134. AppStorage.setOrCreate('mv_data', movingPhoto)
135. emitter.emit({
136. eventId: PHOTO_SELECT_EVENT_ID,
137. priority: emitter.EventPriority.IMMEDIATE,
138. }, {
139. })
140. }
141. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163140.26241610324449910195167596459680:50001231000000:2800:2B7C08BC42D2E94146D06BAA3512D6D042A6CA8735CFFEC6CD976D8E84CB66E4.gif)

## 示例2：在元服务中使用动态照片

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { photoAccessHelper, MovingPhotoView, MovingPhotoViewController, MovingPhotoViewAttribute } from '@kit.MediaLibraryKit';

4. let data: photoAccessHelper.MovingPhoto
5. async function loading(context: Context) {
6. try {
7. // 需要确保imageFileUri和videoFileUri对应的资源在应用沙箱存在。
8. let imageFileUri = 'file://{bundleName}/data/storage/el2/base/haps/entry/files/xxx.jpg';
9. let videoFileUri = 'file://{bundleName}/data/storage/el2/base/haps/entry/files/xxx.mp4';
10. data = await photoAccessHelper.MediaAssetManager.loadMovingPhoto(context, imageFileUri, videoFileUri);
11. console.info('load moving photo successfully');
12. } catch (err) {
13. console.error(`load moving photo failed with error: ${err.code}, ${err.message}`);
14. }
15. }
16. @Entry
17. @Component
18. struct Index {
19. controller: MovingPhotoViewController = new MovingPhotoViewController()
20. private uiContext: UIContext = this.getUIContext()
21. @State ImageFit: ImageFit | undefined | null = ImageFit.Contain;
22. @State flag: boolean = true;
23. @State autoPlayFlag: boolean = true;
24. @State repeatPlayFlag: boolean = false;
25. @State autoPlayPeriodStart: number = 0;
26. @State autoPlayPeriodEnd: number = 500;
27. aboutToAppear(): void {
28. loading(this.uiContext.getHostContext()!)
29. }

31. build() {
32. NavDestination() {
33. Column() {
34. Stack({ alignContent: Alignment.BottomStart }) {
35. MovingPhotoView({
36. movingPhoto: data,
37. controller: this.controller
38. })
39. .width(300)
40. .height(400)
41. .muted(this.flag)
42. .objectFit(this.ImageFit)
43. .autoPlay(this.autoPlayFlag)
44. .autoPlayPeriod(this.autoPlayPeriodStart, this.autoPlayPeriodEnd)
45. .repeatPlay(this.repeatPlayFlag)
46. .onComplete(() => {
47. console.info('onComplete')
48. })
49. .onStart(() => {
50. console.info('onStart')
51. })
52. .onStop(() => {
53. console.info('onStop')
54. })
55. .onPause(() => {
56. console.info('onPause')
57. })
58. .onFinish(() => {
59. console.info('onFinish')
60. })
61. .onError(() => {
62. console.info('onError')
63. })
64. }

66. Row() {
67. Button('Play')
68. .onClick(() => {
69. this.controller.startPlayback()
70. })
71. Button('StopPlay')
72. .onClick(() => {
73. this.controller.stopPlayback()
74. })
75. Button('refreshMovingPhoto')
76. .onClick(() => {
77. this.controller.refreshMovingPhoto()
78. })
79. Button('mute').id('MovingPhotoView_true')
80. .onClick(() => {
81. this.flag = false
82. })
83. }
84. }
85. }
86. }
87. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163141.67624631216474985189659905820849:50001231000000:2800:2A202C4ECEFA2CF59FE02B50C98BCCE65A011E7CCB7C3A538F4CD05D0681172C.gif)

## 示例3：图像分析功能使用

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```typescript
1. // xxx.ets
2. import { photoAccessHelper } from '@kit.MediaLibraryKit';
3. import { emitter } from '@kit.BasicServicesKit';
4. import { dataSharePredicates } from '@kit.ArkData';
5. import { MovingPhotoView, MovingPhotoViewController, MovingPhotoViewAttribute } from '@kit.MediaLibraryKit';
6. import { visionImageAnalyzer } from '@kit.VisionKit';
7. const PHOTO_SELECT_EVENT_ID: number = 80001

9. @Entry
10. @Component
11. struct MovingPhotoViewDemo {
12. @State src: photoAccessHelper.MovingPhoto | undefined = undefined
13. @State isMuted: boolean = false
14. controller: MovingPhotoViewController = new MovingPhotoViewController()
15. private aiController: visionImageAnalyzer.VisionImageAnalyzerController =
16. new visionImageAnalyzer.VisionImageAnalyzerController()
17. private options: ImageAIOptions = {
18. types: [ImageAnalyzerType.SUBJECT, ImageAnalyzerType.TEXT, ImageAnalyzerType.OBJECT_LOOKUP],
19. aiController: this.aiController
20. }
21. private uiContext: UIContext = this.getUIContext()

23. aboutToAppear(): void {
24. emitter.on({
25. eventId: PHOTO_SELECT_EVENT_ID,
26. priority: emitter.EventPriority.IMMEDIATE,
27. }, (eventData: emitter.EventData) => {
28. this.src = AppStorage.get<photoAccessHelper.MovingPhoto>('mv_data') as photoAccessHelper.MovingPhoto
29. })
30. }

32. aboutToDisappear(): void {
33. emitter.off(PHOTO_SELECT_EVENT_ID)
34. }

36. build() {
37. Column() {
38. Row() {
39. Button('PICK')
40. .margin(5)
41. .onClick(async () => {
42. try {
43. let uris: Array<string> = []
44. const photoSelectOptions = new photoAccessHelper.PhotoSelectOptions()
45. photoSelectOptions.MIMEType = photoAccessHelper.PhotoViewMIMETypes.IMAGE_VIDEO_TYPE
46. photoSelectOptions.maxSelectNumber = 2
47. const photoViewPicker = new photoAccessHelper.PhotoViewPicker()
48. let photoSelectResult: photoAccessHelper.PhotoSelectResult = await photoViewPicker.select(photoSelectOptions)
49. uris = photoSelectResult.photoUris
50. if (uris[0]) {
51. this.handlePickerResult(this.uiContext.getHostContext()!, uris[0], new MediaDataHandlerMovingPhoto())
52. }
53. } catch (e) {
54. console.error(`pick file failed`)
55. }
56. })
57. }
58. .alignItems(VerticalAlign.Center)
59. .justifyContent(FlexAlign.Center)
60. .height('15%')

62. Row() {
63. Column() {
64. MovingPhotoView({
65. movingPhoto: this.src,
66. controller: this.controller,
67. imageAIOptions: this.options
68. })
69. .width('100%')
70. .height('100%')
71. .muted(this.isMuted)
72. .autoPlay(true)
73. .repeatPlay(false)
74. .autoPlayPeriod(0, 600)
75. .objectFit(ImageFit.Cover)
76. .enableAnalyzer(true)
77. .onComplete(() => {
78. console.log('Completed');
79. })
80. .onStart(() => {
81. console.log('onStart')
82. })
83. .onFinish(() => {
84. console.log('onFinish')
85. })
86. .onStop(() => {
87. console.log('onStop')
88. })
89. .onError(() => {
90. console.log('onError')
91. })
92. }
93. }
94. .height('70%')

96. Row() {
97. Button('start')
98. .onClick(() => {
99. this.controller.startPlayback()
100. })
101. .margin(5)
102. Button('stop')
103. .onClick(() => {
104. this.controller.stopPlayback()
105. })
106. .margin(5)
107. Button('mute')
108. .onClick(() => {
109. this.isMuted = !this.isMuted
110. })
111. .margin(5)
112. }
113. .alignItems(VerticalAlign.Center)
114. .justifyContent(FlexAlign.Center)
115. .height('15%')
116. }
117. }

119. async handlePickerResult(context: Context, uri: string, handler: photoAccessHelper.MediaAssetDataHandler<photoAccessHelper.MovingPhoto>): Promise<void> {
120. let uriPredicates: dataSharePredicates.DataSharePredicates = new dataSharePredicates.DataSharePredicates();
121. uriPredicates.equalTo('uri', uri)
122. let fetchOptions: photoAccessHelper.FetchOptions = {
123. fetchColumns: [],
124. predicates: uriPredicates
125. };
126. let phAccessHelper = photoAccessHelper.getPhotoAccessHelper(context)
127. let assetResult = await phAccessHelper.getAssets(fetchOptions)
128. let asset = await assetResult.getFirstObject()
129. let requestOptions: photoAccessHelper.RequestOptions = {
130. deliveryMode: photoAccessHelper.DeliveryMode.FAST_MODE,
131. }
132. try {
133. photoAccessHelper.MediaAssetManager.requestMovingPhoto(context, asset, requestOptions, handler)
134. } catch (err) {
135. console.error("request error: ", err)
136. }
137. }
138. }

140. class MediaDataHandlerMovingPhoto implements photoAccessHelper.MediaAssetDataHandler<photoAccessHelper.MovingPhoto> {
141. async onDataPrepared(movingPhoto: photoAccessHelper.MovingPhoto) {
142. AppStorage.setOrCreate('mv_data', movingPhoto)
143. emitter.emit({
144. eventId: PHOTO_SELECT_EVENT_ID,
145. priority: emitter.EventPriority.IMMEDIATE,
146. }, {
147. })
148. }
149. }
```

![](https://alliance-communityfile-drcn.dbankcdn.com/FileServer/getFile/cmtyPub/011/111/111/0000000000011111111.20251017163141.54580658392865347490136764933321:50001231000000:2800:307482A51564CF125B240C77EDEF12792E509FF11D1E70975D68E016B4A915D8.gif)
