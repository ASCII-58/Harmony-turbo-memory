---
title: Interface (MovingPhoto)-@ohos.file.photoAccessHelper (相册管理模块)-ArkTS API-Media
  Library Kit（媒体文件管理服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-photoaccesshelper-movingphoto
generated: '2025-10-18 13:33:18'
---

说明

- 本模块首批接口从API version 10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 本Interface首批接口从API version 12开始支持。

动态照片对象。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

## 导入模块

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```typescript
1. import { photoAccessHelper }
from '@kit.MediaLibraryKit';
```

## getUri12+

支持设备PhonePC/2in1TabletTV

getUri(): string

获取动态照片的uri。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 动态照片的uri。 |

**错误码：**

接口抛出错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[文件管理错误码](errorcode-filemanagement.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 14000011 | System inner fail. |

**示例：**

phAccessHelper的创建请参考[photoAccessHelper.getPhotoAccessHelper](arkts-apis-photoaccesshelper-f.md#photoaccesshelpergetphotoaccesshelper)的示例使用。

收起

自动换行

深色代码主题

复制

```typescript
1. import { dataSharePredicates } from '@kit.ArkData';

3. class MovingPhotoHandler implements photoAccessHelper.MediaAssetDataHandler<photoAccessHelper.MovingPhoto> {
4. async onDataPrepared(movingPhoto: photoAccessHelper.MovingPhoto) {
5. if (movingPhoto === undefined) {
6. console.error('Error occurred when preparing data');
7. return;
8. }
9. console.info("moving photo acquired successfully, uri: " + movingPhoto.getUri());
10. }
11. }

13. async function example(phAccessHelper: photoAccessHelper.PhotoAccessHelper, context: Context) {
14. let predicates: dataSharePredicates.DataSharePredicates = new dataSharePredicates.DataSharePredicates();
15. predicates.equalTo(photoAccessHelper.PhotoKeys.PHOTO_SUBTYPE, photoAccessHelper.PhotoSubtype.MOVING_PHOTO);
16. let fetchOptions: photoAccessHelper.FetchOptions = {
17. fetchColumns: [],
18. predicates: predicates
19. };
20. // 请确保图库内存在动态照片。
21. let assetResult: photoAccessHelper.FetchResult<photoAccessHelper.PhotoAsset> = await phAccessHelper.getAssets(fetchOptions);
22. let asset: photoAccessHelper.PhotoAsset = await assetResult.getFirstObject();
23. let requestOptions: photoAccessHelper.RequestOptions = {
24. deliveryMode: photoAccessHelper.DeliveryMode.FAST_MODE,
25. }
26. const handler = new MovingPhotoHandler();
27. try {
28. let requestId: string = await photoAccessHelper.MediaAssetManager.requestMovingPhoto(context, asset, requestOptions, handler);
29. console.info("moving photo requested successfully, requestId: " + requestId);
30. } catch (err) {
31. console.error(`failed to request moving photo, error code is ${err.code}, message is ${err.message}`);
32. }
33. }
```

## requestContent12+

支持设备PhonePC/2in1TabletTV

requestContent(imageFileUri: string, videoFileUri: string): Promise<void>

同时请求动态照片的图片内容和视频内容，并写入参数指定的对应的uri中。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

**需要权限**：ohos.permission.READ_IMAGEVIDEO

- 通过picker的方式调用该接口来请求动态照片对象并读取内容，不需要申请'ohos.permission.READ_IMAGEVIDEO'权限，详情请参考[开发指南](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/photoaccesshelper-movingphoto)。
- 对于本应用保存到媒体库的动态照片资源，应用无需额外申请'ohos.permission.READ_IMAGEVIDEO'权限即可访问。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| imageFileUri | string | 是 | 待写入动态照片图片内容的uri。示例imageFileUri为："file://com.example.temptest/data/storage/el2/base/haps/ImageFile.jpg"。 |
| videoFileUri | string | 是 | 待写入动态照片视频内容的uri。示例videoFileUri为："file://com.example.temptest/data/storage/el2/base/haps/VideoFile.mp4"。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，返回void。 |

**错误码：**

接口抛出错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[文件管理错误码](errorcode-filemanagement.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 14000011 | System inner fail. |

**示例：**

phAccessHelper的创建请参考[photoAccessHelper.getPhotoAccessHelper](arkts-apis-photoaccesshelper-f.md#photoaccesshelpergetphotoaccesshelper)的示例使用。

收起

自动换行

深色代码主题

复制

```typescript
1. import { dataSharePredicates } from '@kit.ArkData';

3. class MovingPhotoHandler implements photoAccessHelper.MediaAssetDataHandler<photoAccessHelper.MovingPhoto> {
4. async onDataPrepared(movingPhoto: photoAccessHelper.MovingPhoto) {
5. if (movingPhoto === undefined) {
6. console.error('Error occurred when preparing data');
7. return;
8. }
9. // 应用需要确保待写入的uri是有效的。
10. let imageFileUri: string = "file://com.example.temptest/data/storage/el2/base/haps/ImageFile.jpg";
11. let videoFileUri: string = "file://com.example.temptest/data/storage/el2/base/haps/VideoFile.mp4";
12. try {
13. await movingPhoto.requestContent(imageFileUri, videoFileUri);
14. console.info("moving photo contents retrieved successfully");
15. } catch (err) {
16. console.error(`failed to retrieve contents of moving photo, error code is ${err.code}, message is ${err.message}`);
17. }
18. }
19. }

21. async function example(phAccessHelper: photoAccessHelper.PhotoAccessHelper, context: Context) {
22. let predicates: dataSharePredicates.DataSharePredicates = new dataSharePredicates.DataSharePredicates();
23. predicates.equalTo(photoAccessHelper.PhotoKeys.PHOTO_SUBTYPE, photoAccessHelper.PhotoSubtype.MOVING_PHOTO);
24. let fetchOptions: photoAccessHelper.FetchOptions = {
25. fetchColumns: [],
26. predicates: predicates
27. };
28. // 请确保图库内存在动态照片。
29. let assetResult: photoAccessHelper.FetchResult<photoAccessHelper.PhotoAsset> = await phAccessHelper.getAssets(fetchOptions);
30. let asset: photoAccessHelper.PhotoAsset = await assetResult.getFirstObject();
31. let requestOptions: photoAccessHelper.RequestOptions = {
32. deliveryMode: photoAccessHelper.DeliveryMode.FAST_MODE,
33. }
34. const handler = new MovingPhotoHandler();
35. try {
36. let requestId: string = await photoAccessHelper.MediaAssetManager.requestMovingPhoto(context, asset, requestOptions, handler);
37. console.info("moving photo requested successfully, requestId: " + requestId);
38. } catch (err) {
39. console.error(`failed to request moving photo, error code is ${err.code}, message is ${err.message}`);
40. }
41. }
```

## requestContent12+

支持设备PhonePC/2in1TabletTV

requestContent(resourceType: ResourceType, fileUri: string): Promise<void>

请求指定资源类型的动态照片内容，并写入参数指定的uri中。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

**需要权限**：ohos.permission.READ_IMAGEVIDEO

- 通过picker调用接口请求动态照片对象并读取内容，不需要申请'ohos.permission.READ_IMAGEVIDEO'权限，详情请参考[开发指南](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/photoaccesshelper-movingphoto)。
- 对于本应用保存到媒体库的动态照片资源，应用无需额外申请'ohos.permission.READ_IMAGEVIDEO'权限即可访问。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| resourceType | [ResourceType](arkts-apis-photoaccesshelper-e.md#resourcetype11) | 是 | 所请求动态照片内容的资源类型。 |
| fileUri | string | 是 | 待写入动态照片内容的uri。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，返回void。 |

**错误码：**

接口抛出错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[文件管理错误码](errorcode-filemanagement.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 14000011 | System inner fail. |

**示例：**

phAccessHelper的创建请参考[photoAccessHelper.getPhotoAccessHelper](arkts-apis-photoaccesshelper-f.md#photoaccesshelpergetphotoaccesshelper)的示例使用。

收起

自动换行

深色代码主题

复制

```typescript
1. import { dataSharePredicates } from '@kit.ArkData';

3. class MovingPhotoHandler implements photoAccessHelper.MediaAssetDataHandler<photoAccessHelper.MovingPhoto> {
4. async onDataPrepared(movingPhoto: photoAccessHelper.MovingPhoto) {
5. if (movingPhoto === undefined) {
6. console.error('Error occurred when preparing data');
7. return;
8. }
9. // 应用需要确保待写入的uri是有效的。
10. let imageFileUri: string = "file://com.example.temptest/data/storage/el2/base/haps/ImageFile.jpg";
11. try {
12. await movingPhoto.requestContent(photoAccessHelper.ResourceType.IMAGE_RESOURCE, imageFileUri);
13. console.info("moving photo image content retrieved successfully");
14. } catch (err) {
15. console.error(`failed to retrieve image content of moving photo, error code is ${err.code}, message is ${err.message}`);
16. }
17. }
18. }

20. async function example(phAccessHelper: photoAccessHelper.PhotoAccessHelper, context: Context) {
21. let predicates: dataSharePredicates.DataSharePredicates = new dataSharePredicates.DataSharePredicates();
22. predicates.equalTo(photoAccessHelper.PhotoKeys.PHOTO_SUBTYPE, photoAccessHelper.PhotoSubtype.MOVING_PHOTO);
23. let fetchOptions: photoAccessHelper.FetchOptions = {
24. fetchColumns: [],
25. predicates: predicates
26. };
27. // 请确保图库内存在动态照片。
28. let assetResult: photoAccessHelper.FetchResult<photoAccessHelper.PhotoAsset> = await phAccessHelper.getAssets(fetchOptions);
29. let asset: photoAccessHelper.PhotoAsset = await assetResult.getFirstObject();
30. let requestOptions: photoAccessHelper.RequestOptions = {
31. deliveryMode: photoAccessHelper.DeliveryMode.FAST_MODE,
32. }
33. const handler = new MovingPhotoHandler();
34. try {
35. let requestId: string = await photoAccessHelper.MediaAssetManager.requestMovingPhoto(context, asset, requestOptions, handler);
36. console.info("moving photo requested successfully, requestId: " + requestId);
37. } catch (err) {
38. console.error(`failed to request moving photo, error code is ${err.code}, message is ${err.message}`);
39. }
40. }
```

## requestContent12+

支持设备PhonePC/2in1TabletTV

requestContent(resourceType: ResourceType): Promise<ArrayBuffer>

请求指定资源类型的动态照片内容，以ArrayBuffer的形式返回。

**元服务API：** 从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

**需要权限**：ohos.permission.READ_IMAGEVIDEO

- 使用picker调用该接口请求动态照片对象并读取内容时，不需要申请'ohos.permission.READ_IMAGEVIDEO'权限，详情请参考[开发指南](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/photoaccesshelper-movingphoto)。
- 对于本应用保存到媒体库的动态照片资源，应用无需额外申请'ohos.permission.READ_IMAGEVIDEO'权限即可访问。

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| resourceType | [ResourceType](arkts-apis-photoaccesshelper-e.md#resourcetype11) | 是 | 所请求动态照片内容的资源类型。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<ArrayBuffer> | Promise对象，返回包含所请求文件内容的ArrayBuffer。 |

**错误码：**

接口抛出错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[文件管理错误码](errorcode-filemanagement.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 14000011 | System inner fail. |

**示例：**

phAccessHelper的创建请参考[photoAccessHelper.getPhotoAccessHelper](arkts-apis-photoaccesshelper-f.md#photoaccesshelpergetphotoaccesshelper)的示例使用。

收起

自动换行

深色代码主题

复制

```typescript
1. import { dataSharePredicates } from '@kit.ArkData';

3. class MovingPhotoHandler implements photoAccessHelper.MediaAssetDataHandler<photoAccessHelper.MovingPhoto> {
4. async onDataPrepared(movingPhoto: photoAccessHelper.MovingPhoto) {
5. if (movingPhoto === undefined) {
6. console.error('Error occurred when preparing data');
7. return;
8. }
9. try {
10. let buffer: ArrayBuffer = await movingPhoto.requestContent(photoAccessHelper.ResourceType.IMAGE_RESOURCE);
11. console.info("moving photo image content retrieved successfully, buffer length: " + buffer.byteLength);
12. } catch (err) {
13. console.error(`failed to retrieve image content of moving photo, error code is ${err.code}, message is ${err.message}`);
14. }
15. }
16. }

18. async function example(phAccessHelper: photoAccessHelper.PhotoAccessHelper, context: Context) {
19. let predicates: dataSharePredicates.DataSharePredicates = new dataSharePredicates.DataSharePredicates();
20. predicates.equalTo(photoAccessHelper.PhotoKeys.PHOTO_SUBTYPE, photoAccessHelper.PhotoSubtype.MOVING_PHOTO);
21. let fetchOptions: photoAccessHelper.FetchOptions = {
22. fetchColumns: [],
23. predicates: predicates
24. };
25. // 请确保图库内存在动态照片。
26. let assetResult: photoAccessHelper.FetchResult<photoAccessHelper.PhotoAsset> = await phAccessHelper.getAssets(fetchOptions);
27. let asset: photoAccessHelper.PhotoAsset = await assetResult.getFirstObject();
28. let requestOptions: photoAccessHelper.RequestOptions = {
29. deliveryMode: photoAccessHelper.DeliveryMode.FAST_MODE,
30. }
31. const handler = new MovingPhotoHandler();
32. try {
33. let requestId: string = await photoAccessHelper.MediaAssetManager.requestMovingPhoto(context, asset, requestOptions, handler);
34. console.info("moving photo requested successfully, requestId: " + requestId);
35. } catch (err) {
36. console.error(`failed to request moving photo, error code is ${err.code}, message is ${err.message}`);
37. }
38. }
```
