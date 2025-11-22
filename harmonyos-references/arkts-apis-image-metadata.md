---
title: Interface (Metadata)-@ohos.multimedia.image (图片处理)-ArkTS API-Image Kit（图片处理服务）-媒体
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-image-metadata
generated: '2025-10-18 13:11:26'
---

说明

- 本模块首批接口从API version 6开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 本Interface首批接口从API version 13开始支持。

图像元数据类，用于存储图像的元数据。目前支持的元数据类型可参考[MetadataType](arkts-apis-image-e.md#metadatatype13)。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { image }
from '@kit.ImageKit';
```

## getProperties13+

支持设备PhonePC/2in1TabletTVWearable

getProperties(key: Array<string>): Promise<Record<string, string | null>>

获取图像中属性的值。使用Promise异步回调。

如要查询属性值信息请参考[PropertyKey](arkts-apis-image-e.md#propertykey7)、[FragmentMapPropertyKey](arkts-apis-image-e.md#fragmentmappropertykey13)和[GifPropertyKey](arkts-apis-image-e.md#gifpropertykey20)。

**系统能力：** SystemCapability.Multimedia.Image.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| key | Array<string> | 是 | 要获取其值的属性的名称。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Record<string, string | null>> | Promise对象，返回元数据要获取的属性的值，如获取失败则返回错误码。 |

**错误码：**

以下错误码的详细介绍请参见[Image错误码](errorcode-image.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error.Possible causes:1.Mandatory parameters are left unspecified;2.Incorrect parameter types;3.Parameter verification failed; |
| 7600202 | Unsupported metadata. Possible causes: 1. Unsupported metadata type. 2. The metadata type does not match the auxiliary picture type. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. async function GetProperties(context: Context) {
4. const resourceMgr = context.resourceManager;
5. const rawFile = await resourceMgr.getRawFileContent("exif.jpg"); // 图片包含exif metadata。
6. let ops: image.SourceOptions = {
7. sourceDensity: 98,
8. }
9. let imageSource: image.ImageSource = image.createImageSource(rawFile.buffer as ArrayBuffer, ops);
10. let commodityPixelMap: image.PixelMap = await imageSource.createPixelMap();
11. let pictureObj: image.Picture = image.createPicture(commodityPixelMap);
12. let metadataType: image.MetadataType = image.MetadataType.EXIF_METADATA;
13. let metaData: image.Metadata | null = await pictureObj.getMetadata(metadataType);
14. if (metaData != null) {
15. await metaData.getProperties(["ImageWidth", "ImageLength"]).then((data2) => {
16. console.info('Get properties ',JSON.stringify(data2));
17. }).catch((error: BusinessError) => {
18. console.error(`Get properties failed error.code is ${error.code}, error.message is ${error.message}`);
19. });
20. } else {
21. console.error('Metadata is null.');
22. }
23. }
```

## setProperties13+

支持设备PhonePC/2in1TabletTVWearable

setProperties(records: Record<string, string | null>): Promise<void>

批量设置图片元数据中的指定属性的值。使用Promise异步回调。

如要查询属性值信息请参考[PropertyKey](arkts-apis-image-e.md#propertykey7)、[FragmentMapPropertyKey](arkts-apis-image-e.md#fragmentmappropertykey13)和[GifPropertyKey](arkts-apis-image-e.md#gifpropertykey20)。

**系统能力：** SystemCapability.Multimedia.Image.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| records | Record<string, string | null> | 是 | 要修改的属性和值的数组。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，如获取失败则返回错误码。 |

**错误码：**

以下错误码的详细介绍请参见[Image错误码](errorcode-image.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error.Possible causes:1.Mandatory parameters are left unspecified;2.Incorrect parameter types;3.Parameter verification failed; |
| 7600202 | Unsupported metadata. Possible causes: 1. Unsupported metadata type. 2. The metadata type does not match the auxiliary picture type. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. async function SetProperties(context: Context) {
4. const resourceMgr = context.resourceManager;
5. const rawFile = await resourceMgr.getRawFileContent("exif.jpg"); // 图片包含exif metadata。
6. let ops: image.SourceOptions = {
7. sourceDensity: 98,
8. }
9. let imageSource: image.ImageSource = image.createImageSource(rawFile.buffer as ArrayBuffer, ops);
10. let commodityPixelMap: image.PixelMap = await imageSource.createPixelMap();
11. let pictureObj: image.Picture = image.createPicture(commodityPixelMap);
12. let metadataType: image.MetadataType = image.MetadataType.EXIF_METADATA;
13. let metaData: image.Metadata | null = await pictureObj.getMetadata(metadataType);
14. if (metaData != null) {
15. let setkey: Record<string, string | null> = {
16. "ImageWidth": "200",
17. "ImageLength": "300"
18. };
19. await metaData.setProperties(setkey).then(async () => {
20. console.info('Set AuxPictureObj properties success.');
21. }).catch((error: BusinessError) => {
22. console.error(`Failed to set metadata Properties. code is ${error.code}, message is ${error.message}`);
23. })
24. } else {
25. console.error('AuxPictureObj metadata is null. ');
26. }
27. }
```

## getAllProperties13+

支持设备PhonePC/2in1TabletTVWearable

getAllProperties(): Promise<Record<string, string | null>>

获取图片中所有元数据的属性和值。使用Promise异步回调。

如要查询属性值信息请参考[PropertyKey](arkts-apis-image-e.md#propertykey7)、[FragmentMapPropertyKey](arkts-apis-image-e.md#fragmentmappropertykey13)和[GifPropertyKey](arkts-apis-image-e.md#gifpropertykey20)。

**系统能力：** SystemCapability.Multimedia.Image.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Record<string, string | null>> | Promise对象，返回元数据拥有的所有属性的值。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. async function GetAllProperties(context: Context) {
4. const resourceMgr = context.resourceManager;
5. const rawFile = await resourceMgr.getRawFileContent("exif.jpg"); // 图片包含exif metadata。
6. let ops: image.SourceOptions = {
7. sourceDensity: 98,
8. }
9. let imageSource: image.ImageSource = image.createImageSource(rawFile.buffer as ArrayBuffer, ops);
10. let commodityPixelMap: image.PixelMap = await imageSource.createPixelMap();
11. let pictureObj: image.Picture = image.createPicture(commodityPixelMap);
12. let metadataType: image.MetadataType = image.MetadataType.EXIF_METADATA;
13. let metaData: image.Metadata | null = await pictureObj.getMetadata(metadataType);
14. if (metaData != null) {
15. await metaData.getAllProperties().then((data2) => {
16. const count = Object.keys(data2).length;
17. console.info('Metadata have ', count, ' properties');
18. console.info(`Get metadata all properties: ${data2}`);
19. }).catch((error: BusinessError) => {
20. console.error(`Get metadata all properties failed error.code is ${error.code}, error.message is ${error.message}`);
21. });
22. } else {
23. console.error('Metadata is null.');
24. }
25. }
```

## clone13+

支持设备PhonePC/2in1TabletTVWearable

clone(): Promise<Metadata>

对元数据进行克隆。使用Promise异步回调。

**系统能力：** SystemCapability.Multimedia.Image.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[Metadata](arkts-apis-image-metadata.md)> | Promise对象，成功返回元数据实例。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. async function Clone(context: Context) {
4. const resourceMgr = context.resourceManager;
5. const rawFile = await resourceMgr.getRawFileContent("exif.jpg"); // 图片包含exif metadata。
6. let ops: image.SourceOptions = {
7. sourceDensity: 98,
8. }
9. let imageSource: image.ImageSource = image.createImageSource(rawFile.buffer as ArrayBuffer, ops);
10. let commodityPixelMap: image.PixelMap = await imageSource.createPixelMap();
11. let pictureObj: image.Picture = image.createPicture(commodityPixelMap);
12. let metadataType: image.MetadataType = image.MetadataType.EXIF_METADATA;
13. let metaData: image.Metadata | null = await pictureObj.getMetadata(metadataType);
14. if (metaData != null) {
15. let new_metadata: image.Metadata = await metaData.clone();
16. new_metadata.getProperties(["ImageWidth"]).then((data1) => {
17. console.info(`Clone new_metadata and get Properties: ${data1}`);
18. }).catch((err: BusinessError) => {
19. console.error(`Clone new_metadata failed, error : ${err}`);
20. });
21. } else {
22. console.error('Metadata is null.');
23. }
24. }
```
