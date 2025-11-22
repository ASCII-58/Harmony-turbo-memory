---
title: subjectSegmentation（主体分割）-ArkTS API-Core Vision Kit（基础视觉服务）-AI - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/core-vision-subjectsegmentation-api
generated: '2025-10-18 19:03:08'
---

Core Vision Kit根据配置参数（如最多检测多少个物体、是否输出每个物体的详细信息等）可将一张普通的图片进行分割，分割后的信息包括图片整体的分割结果和每个显著物体的详细信息。

**起始版本：**5.0.0(12)

## 导入模块

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```typescript
1. import { subjectSegmentation }
from '@kit.CoreVisionKit';
```

## VisionInfo

支持设备PhonePC/2in1Tablet

待识别的视觉信息，目前仅支持颜色数据格式为RGBA_8888的PixelMap类型的视觉信息。

**系统能力：**SystemCapability.AI.Vision.SubjectSegmentation

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| pixelMap | [image.PixelMap](arkts-apis-image-pixelmap.md) | 否 | 否 | 待识别的图片。  具体规格请参考[约束与限制](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/core-vision-introduction#section625292610522)。 |

## SegmentationConfig

支持设备PhonePC/2in1Tablet

显著性分割的可选配置项，包括最多输出的主体个数、是否输出每个主体的详细分割信息，以及是否输出前景图的配置项。

**系统能力：**SystemCapability.AI.Vision.SubjectSegmentation

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| maxCount | number | 否 | 是 | 最多输出主体个数。取值范围为[1,20]，以主体在原图中的面积占比降序排序，默认为6。 |
| enableSubjectDetails | boolean | 否 | 是 | 是否输出每个主体的前景信息（subjectDetails），默认为false，true代表输出每个主体的前景信息。 |
| enableSubjectForegroundImage | boolean | 否 | 是 | 是否输出前景图，默认为false，true代表输出前景图。 |

## Rectangle

支持设备PhonePC/2in1Tablet

显著性主体分割后的边界框。

**系统能力：**SystemCapability.AI.Vision.SubjectSegmentation

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| left | number | 否 | 否 | 边界框左上角的x坐标。 |
| top | number | 否 | 否 | 边界框左上角的y坐标。 |
| height | number | 否 | 否 | 边界框高度，单位为像素。 |
| width | number | 否 | 否 | 边界框宽度，单位为像素。 |

## SubjectResult

支持设备PhonePC/2in1Tablet

分割后的详细结果。

**系统能力：**SystemCapability.AI.Vision.SubjectSegmentation

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| foregroundImage | [image.PixelMap](arkts-apis-image-pixelmap.md) | 否 | 否 | 显著性主体前景图。 |
| mattingList | Int32Array | 否 | 否 | 基于原图大小的一维数组，表示主体掩码。0-255取值范围。0代表背景，255代表主体，中间值代表是否是显著性主体的概率。 |
| subjectRectangle | [Rectangle](core-vision-subjectsegmentation-api.md#section789716171126) | 否 | 否 | 主体的内切框。 |

## SegmentationResult

支持设备PhonePC/2in1Tablet

分割后的总输出结果，包括主体个数、整张图中所有主体的分割信息和每个主体的详细信息。

**系统能力：**SystemCapability.AI.Vision.SubjectSegmentation

**起始版本：**5.0.0(12)

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| subjectCount | number | 否 | 否 | 表示主体个数，取决于[SegmentationConfig](core-vision-subjectsegmentation-api.md#section1268211401742)中maxCount参数的限制。 |
| fullSubject | [SubjectResult](core-vision-subjectsegmentation-api.md#section19644831362) | 否 | 否 | 默认输出的整张图的所有显著性主体信息。 |
| subjectDetails | Array<[SubjectResult](core-vision-subjectsegmentation-api.md#section19644831362)> | 否 | 是 | 每个主体的显著性主体信息。 |

## subjectSegmentation.init

支持设备PhonePC/2in1Tablet

init(): Promise<boolean>

初始化主体分割服务。使用Promise方式异步返回结果。

**系统能力：**SystemCapability.AI.Vision.SubjectSegmentation

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象，返回初始化是否成功。  true：初始化成功；false：初始化失败。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { subjectSegmentation } from '@kit.CoreVisionKit';
2. import { hilog } from '@kit.PerformanceAnalysisKit';

4. async function initAndReleaseSubjectSegmentation() {
5. // 初始化主体分割服务
6. const initResult = await subjectSegmentation.init();
7. hilog.info(0x0000, 'subjectSegmentationSample', `Subject segmentation initialization result:${initResult}`);

9. if (initResult) {
10. hilog.info(0x0000, 'subjectSegmentationSample', 'Subject segmentation initialized successfully');

12. // 这里可以添加使用主体分割服务的代码

14. // 使用完毕后，释放主体分割服务
15. await subjectSegmentation.release();
16. hilog.info(0x0000, 'subjectSegmentationSample', 'Subject segmentation released successfully');
17. } else {
18. hilog.error(0x0000, 'subjectSegmentationSample', 'Failed to initialize subject segmentation');
19. }
20. }

22. @Entry
23. @Component
24. struct Page {

26. build() {
27. Column(){
28. Button('initAndReleaseSubjectSegmentation').onClick(() => {
29. // 调用函数
30. initAndReleaseSubjectSegmentation();
31. })
32. }
33. }
34. }
```

## subjectSegmentation.release

支持设备PhonePC/2in1Tablet

release(): Promise<void>

释放主体分割服务。返回一个空的Promise对象。

**系统能力：**SystemCapability.AI.Vision.SubjectSegmentation

**起始版本：**5.0.0(12)

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，释放接口无返回值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { subjectSegmentation } from '@kit.CoreVisionKit';
2. import { hilog } from '@kit.PerformanceAnalysisKit';

4. async function initAndReleaseSubjectSegmentation() {
5. // 初始化主体分割服务
6. const initResult = await subjectSegmentation.init();
7. hilog.info(0x0000, 'subjectSegmentationSample', `Subject segmentation initialization result:${initResult}`);

9. if (initResult) {
10. hilog.info(0x0000, 'subjectSegmentationSample', 'Subject segmentation initialized successfully');

12. // 这里可以添加使用主体分割服务的代码

14. // 使用完毕后，释放主体分割服务
15. await subjectSegmentation.release();
16. hilog.info(0x0000, 'subjectSegmentationSample', 'Subject segmentation released successfully');
17. } else {
18. hilog.error(0x0000, 'subjectSegmentationSample', 'Failed to initialize subject segmentation');
19. }
20. }

22. @Entry
23. @Component
24. struct Page {

26. build() {
27. Column(){
28. Button('initAndReleaseSubjectSegmentation').onClick(() => {
29. // 调用函数
30. initAndReleaseSubjectSegmentation();
31. })
32. }
33. }
34. }
```

## subjectSegmentation.doSegmentation

支持设备PhonePC/2in1Tablet

doSegmentation(visionInfo: VisionInfo, config?: SegmentationConfig): Promise<SegmentationResult>

创建显著性分割实例，并初始化引擎。使用Promise方式异步返回结果。

**系统能力：**SystemCapability.AI.Vision.SubjectSegmentation

**起始版本：**5.0.0(12)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| visionInfo | [VisionInfo](core-vision-subjectsegmentation-api.md#section674171818172) | 是 | 图片实例。 |
| config | [SegmentationConfig](core-vision-subjectsegmentation-api.md#section1268211401742) | 否 | 显著性分割的可选配置项，包括最大主体个数和是否输出每个主体的详细信息。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[SegmentationResult](core-vision-subjectsegmentation-api.md#section747541297)> | 返回显著性主体的结果。 |

**错误码：**

以下错误码的详细介绍请参见[Core Vision Kit错误码](core-vision-error-code.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 200 | Run timed out, please try again later. |
| 401 | The parameter check failed. |
| 1011000001 | Failed to run, please try again. |
| 1011000002 | The service is abnormal. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { subjectSegmentation } from '@kit.CoreVisionKit';
2. import { image } from '@kit.ImageKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';
4. import { BusinessError } from '@kit.BasicServicesKit';
5. import { fileIo } from '@kit.CoreFileKit';
6. import { photoAccessHelper } from '@kit.MediaLibraryKit';

8. const TAG: string = 'ImageSegmentationSample';

10. async function subjectSegmentationTest() {
11. let chooseImage: image.PixelMap | undefined = undefined;
12. let maxNum: string = '20';

14. // Select an image from the gallery
15. let PhotoSelectOptions = new photoAccessHelper.PhotoSelectOptions();
16. PhotoSelectOptions.MIMEType = photoAccessHelper.PhotoViewMIMETypes.IMAGE_TYPE;
17. PhotoSelectOptions.maxSelectNumber = 1;
18. let photoPicker: photoAccessHelper.PhotoViewPicker = new photoAccessHelper.PhotoViewPicker();
19. let PhotoSelectResult = await photoPicker.select(PhotoSelectOptions);
20. let uris = PhotoSelectResult.photoUris;

22. if (uris.length !== 1) {
23. hilog.info(0x0000, TAG, 'Selected uris length is not 1');
24. return;
25. }

27. // Convert the selected image to PixelMap
28. let fileSource = await fileIo.open(uris[0], fileIo.OpenMode.READ_ONLY);
29. let imageSource = image.createImageSource(fileSource.fd);
30. chooseImage = await imageSource.createPixelMap();

32. if (!chooseImage) {
33. hilog.info(0x0000, TAG, 'chooseImage is undefined');
34. return;
35. }
36. if (fileSource) {
37. try {
38. await fileIo.close(fileSource);
39. } catch (err) {
40. hilog.error(0x0000, TAG, `Failed to close fileSource. Code: ${err.code}，message: ${err.message}`);
41. }
42. }

44. // Call the image segmentation interface
45. let visionInfo: subjectSegmentation.VisionInfo = {
46. pixelMap: chooseImage
47. };
48. let config: subjectSegmentation.SegmentationConfig = {
49. maxCount: parseInt(maxNum),
50. enableSubjectDetails: true,
51. enableSubjectForegroundImage: true
52. };
53. let data: subjectSegmentation.SegmentationResult = await subjectSegmentation.doSegmentation(visionInfo, config);
54. let outputString = `Subject count: ${data.subjectCount}\n`;
55. outputString += `Max subject count: ${config.maxCount}\n`;
56. outputString += `Enable subject details: ${config.enableSubjectDetails ? 'Yes' : 'No'}\n\n`;
57. let segBox : subjectSegmentation.Rectangle = data.fullSubject.subjectRectangle;
58. let segBoxString = `Full subject box:\nLeft: ${segBox.left}, Top: ${segBox.top}, Width: ${segBox.width}, Height: ${segBox.height}\n\n`;
59. outputString += segBoxString;

61. if (config.enableSubjectDetails) {
62. outputString += 'Individual subject boxes:\n';
63. if (data.subjectDetails) {
64. for (let i = 0; i < data.subjectDetails.length; i++) {
65. let detailSegBox: subjectSegmentation.Rectangle = data.subjectDetails[i].subjectRectangle;
66. outputString += `Subject ${i + 1}:\nLeft: ${detailSegBox.left}, Top: ${detailSegBox.top}, Width: ${detailSegBox.width}, Height: ${detailSegBox.height}\n\n`;
67. }
68. }
69. }

71. hilog.info(0x0000, TAG, 'Segmentation result: ' + outputString);
72. }

76. @Entry
77. @Component
78. struct Page {

80. build() {
81. Column(){
82. Button('subjectSegmentationTest').onClick(() => {
83. subjectSegmentationTest().catch((err: BusinessError) => {
84. hilog.error(0x0000, TAG, `Failed to segment a photo. code：${err.code}，message: ${err.message}`);
85. });
86. })
87. }
88. }
89. }
```
