---
title: Interface (Album)-@ohos.file.photoAccessHelper (相册管理模块)-ArkTS API-Media Library
  Kit（媒体文件管理服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-photoaccesshelper-album
generated: '2025-10-18 13:32:59'
---

说明

本模块首批接口从API version 10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

Album extends [AbsAlbum](arkts-apis-photoaccesshelper-absalbum.md)

实体相册。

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

## 属性

支持设备PhonePC/2in1TabletTV

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| imageCount11+ | number | 是 | 是 | 相册中图片数量。 |
| videoCount11+ | number | 是 | 是 | 相册中视频数量。 |

## commitModify

支持设备PhonePC/2in1TabletTV

commitModify(callback: AsyncCallback<void>): void

更新相册属性修改到数据库中。该方法使用callback形式来返回结果。

**需要权限**：ohos.permission.WRITE_IMAGEVIDEO

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<void> | 是 | callback返回void。 |

**错误码：**

接口抛出错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[文件管理错误码](errorcode-filemanagement.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 201 | Permission denied. |
| 13900020 | Invalid argument. |
| 14000011 | System inner fail. |

**示例：**

phAccessHelper的创建请参考[photoAccessHelper.getPhotoAccessHelper](arkts-apis-photoaccesshelper-f.md#photoaccesshelpergetphotoaccesshelper)的示例使用。

收起

自动换行

深色代码主题

复制

```typescript
1. import { dataSharePredicates }
from '@kit.ArkData';
3. async function example(phAccessHelper: photoAccessHelper.PhotoAccessHelper) {

4. console.info('albumCommitModifyDemo');
5. let predicates: dataSharePredicates.DataSharePredicates = new dataSharePredicates.DataSharePredicates();
6. let albumFetchOptions: photoAccessHelper.FetchOptions = {
7. fetchColumns: [],
8. predicates: predicates
9. }
;
10. let albumList: photoAccessHelper.FetchResult<photoAccessHelper.Album> = await phAccessHelper.getAlbums(photoAccessHelper.AlbumType.USER, photoAccessHelper.AlbumSubtype.USER_GENERIC, albumFetchOptions);
11. let album: photoAccessHelper.Album = await albumList.getFirstObject();
12. album.albumName = 'hello';
13. album.commitModify((err) => {
14. if (err !== undefined) {

15. console.error(`commitModify failed with error: ${err.code}
, ${err.message}
`);
16. }
else {
17. console.info('commitModify successfully');
18. }
19. }
);
20. }
```

## commitModify

支持设备PhonePC/2in1TabletTV

commitModify(): Promise<void>

更新相册属性修改到数据库中。该方法使用Promise来返回结果。

**需要权限**：ohos.permission.WRITE_IMAGEVIDEO

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，返回void。 |

**错误码：**

接口抛出错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[文件管理错误码](errorcode-filemanagement.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types. |
| 201 | Permission denied. |
| 13900020 | Invalid argument. |
| 14000011 | System inner fail. |

**示例：**

phAccessHelper的创建请参考[photoAccessHelper.getPhotoAccessHelper](arkts-apis-photoaccesshelper-f.md#photoaccesshelpergetphotoaccesshelper)的示例使用。

收起

自动换行

深色代码主题

复制

```typescript
1. import { dataSharePredicates }
from '@kit.ArkData';
2. import { BusinessError }
from '@kit.BasicServicesKit';
4. async function example(phAccessHelper: photoAccessHelper.PhotoAccessHelper) {

5. console.info('albumCommitModifyDemo');
6. let predicates: dataSharePredicates.DataSharePredicates = new dataSharePredicates.DataSharePredicates();
7. let albumFetchOptions: photoAccessHelper.FetchOptions = {
8. fetchColumns: [],
9. predicates: predicates
10. }
;
11. let albumList: photoAccessHelper.FetchResult<photoAccessHelper.Album> = await phAccessHelper.getAlbums(photoAccessHelper.AlbumType.USER, photoAccessHelper.AlbumSubtype.USER_GENERIC, albumFetchOptions);
12. let album: photoAccessHelper.Album = await albumList.getFirstObject();
13. album.albumName = 'hello';
14. album.commitModify().then(() => {
15. console.info('commitModify successfully');
16. }
).catch((err: BusinessError) => {
17. console.error(`commitModify failed with error: ${err.code}
, ${err.message}
`);
18. }
);
19. }
```

## addAssets(deprecated)

支持设备PhonePC/2in1TabletTV

addAssets(assets: Array<PhotoAsset>, callback: AsyncCallback<void>): void

向用户相册中添加图片或视频前，需预置相册和文件资源。此方法通过callback方式返回结果。

说明

从API version 10开始支持，从API version 11开始废弃。建议使用[MediaAlbumChangeRequest.addAssets](kts-apis-photoaccesshelper-mediaalbumchangerequest.md#addassets11)替代。

**需要权限**：ohos.permission.WRITE_IMAGEVIDEO

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| assets | Array<[PhotoAsset](arkts-apis-photoaccesshelper-photoasset.md)> | 是 | 待添加到相册中的图片或视频数组。 |
| callback | AsyncCallback<void> | 是 | callback返回void。 |

**错误码：**

接口抛出错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[文件管理错误码](errorcode-filemanagement.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 201 | Permission denied. |
| 13900020 | Invalid argument. |
| 14000011 | System inner fail. |

**示例：**

phAccessHelper的创建请参考[photoAccessHelper.getPhotoAccessHelper](arkts-apis-photoaccesshelper-f.md#photoaccesshelpergetphotoaccesshelper)的示例使用。

收起

自动换行

深色代码主题

复制

```typescript
1. import { dataSharePredicates }
from '@kit.ArkData';
3. async function example(phAccessHelper: photoAccessHelper.PhotoAccessHelper) {

4. try {
5. console.info('addAssetsDemoCallback');
6. let predicates: dataSharePredicates.DataSharePredicates = new dataSharePredicates.DataSharePredicates();
7. let fetchOption: photoAccessHelper.FetchOptions = {
8. fetchColumns: [],
9. predicates: predicates
10. }
;
11. let albumFetchResult: photoAccessHelper.FetchResult<photoAccessHelper.Album> = await phAccessHelper.getAlbums(photoAccessHelper.AlbumType.USER, photoAccessHelper.AlbumSubtype.USER_GENERIC);
12. let album: photoAccessHelper.Album = await albumFetchResult.getFirstObject();
13. let fetchResult: photoAccessHelper.FetchResult<photoAccessHelper.PhotoAsset> = await phAccessHelper.getAssets(fetchOption);
14. let asset: photoAccessHelper.PhotoAsset = await fetchResult.getFirstObject();
15. album.addAssets([asset], (err) => {
16. if (err === undefined) {

17. console.info('album addAssets successfully');
18. }
else {
19. console.error(`album addAssets failed with error: ${err.code}
, ${err.message}
`);
20. }
21. }
);
22. }
catch (err) {

23. console.error(`addAssetsDemoCallback failed with error: ${err.code}
, ${err.message}
`);
24. }
25. }
```

## addAssets(deprecated)

支持设备PhonePC/2in1TabletTV

addAssets(assets: Array<PhotoAsset>): Promise<void>

向用户相册添加图片或视频前，需预置相册和文件资源。此方法通过Promise返回结果。

说明

从API version 10开始支持，从API version 11开始废弃。建议使用[MediaAlbumChangeRequest.addAssets](kts-apis-photoaccesshelper-mediaalbumchangerequest.md#addassets11)替代。

**需要权限**：ohos.permission.WRITE_IMAGEVIDEO

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| assets | Array<[PhotoAsset](arkts-apis-photoaccesshelper-photoasset.md)> | 是 | 待添加到相册中的图片或视频数组。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，返回void。 |

**错误码：**

接口抛出错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[文件管理错误码](errorcode-filemanagement.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 201 | Permission denied. |
| 13900020 | Invalid argument. |
| 14000011 | System inner fail. |

**示例：**

phAccessHelper的创建请参考[photoAccessHelper.getPhotoAccessHelper](arkts-apis-photoaccesshelper-f.md#photoaccesshelpergetphotoaccesshelper)的示例使用。

收起

自动换行

深色代码主题

复制

```typescript
1. import { dataSharePredicates }
from '@kit.ArkData';
2. import { BusinessError }
from '@kit.BasicServicesKit';
4. async function example(phAccessHelper: photoAccessHelper.PhotoAccessHelper) {

5. try {
6. console.info('addAssetsDemoPromise');
7. let predicates: dataSharePredicates.DataSharePredicates = new dataSharePredicates.DataSharePredicates();
8. let fetchOption: photoAccessHelper.FetchOptions = {
9. fetchColumns: [],
10. predicates: predicates
11. }
;
12. let albumFetchResult: photoAccessHelper.FetchResult<photoAccessHelper.Album> = await phAccessHelper.getAlbums(photoAccessHelper.AlbumType.USER, photoAccessHelper.AlbumSubtype.USER_GENERIC);
13. let album: photoAccessHelper.Album = await albumFetchResult.getFirstObject();
14. let fetchResult: photoAccessHelper.FetchResult<photoAccessHelper.PhotoAsset> = await phAccessHelper.getAssets(fetchOption);
15. let asset: photoAccessHelper.PhotoAsset = await fetchResult.getFirstObject();
16. album.addAssets([asset]).then(() => {
17. console.info('album addAssets successfully');
18. }
).catch((err: BusinessError) => {
19. console.error(`album addAssets failed with error: ${err.code}
, ${err.message}
`);
20. }
);
21. }
catch (err) {

22. console.error(`addAssetsDemoPromise failed with error: ${err.code}
, ${err.message}
`);
23. }
24. }
```

## removeAssets(deprecated)

支持设备PhonePC/2in1TabletTV

removeAssets(assets: Array<PhotoAsset>, callback: AsyncCallback<void>): void

从用户相册移除图片或视频前，需预置相册和文件资源。该方法以callback形式返回结果。

说明

从API version 10开始支持，从API version 11开始废弃。建议使用[MediaAlbumChangeRequest.removeAssets](kts-apis-photoaccesshelper-mediaalbumchangerequest.md#removeassets11)替代。

**需要权限**：ohos.permission.WRITE_IMAGEVIDEO

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| assets | Array<[PhotoAsset](arkts-apis-photoaccesshelper-photoasset.md)> | 是 | 相册中待移除的图片或视频数组。 |
| callback | AsyncCallback<void> | 是 | callback返回void。 |

**错误码：**

接口抛出错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[文件管理错误码](errorcode-filemanagement.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 201 | Permission denied. |
| 13900020 | Invalid argument. |
| 14000011 | System inner fail. |

**示例：**

phAccessHelper的创建请参考[photoAccessHelper.getPhotoAccessHelper](arkts-apis-photoaccesshelper-f.md#photoaccesshelpergetphotoaccesshelper)的示例使用。

收起

自动换行

深色代码主题

复制

```typescript
1. import { dataSharePredicates }
from '@kit.ArkData';
3. async function example(phAccessHelper: photoAccessHelper.PhotoAccessHelper) {

4. try {
5. console.info('removeAssetsDemoCallback');
6. let predicates: dataSharePredicates.DataSharePredicates = new dataSharePredicates.DataSharePredicates();
7. let fetchOption: photoAccessHelper.FetchOptions = {
8. fetchColumns: [],
9. predicates: predicates
10. }
;
11. let albumFetchResult: photoAccessHelper.FetchResult<photoAccessHelper.Album> = await phAccessHelper.getAlbums(photoAccessHelper.AlbumType.USER, photoAccessHelper.AlbumSubtype.USER_GENERIC);
12. let album: photoAccessHelper.Album = await albumFetchResult.getFirstObject();
13. let fetchResult: photoAccessHelper.FetchResult<photoAccessHelper.PhotoAsset> = await album.getAssets(fetchOption);
14. let asset: photoAccessHelper.PhotoAsset = await fetchResult.getFirstObject();
15. album.removeAssets([asset], (err) => {
16. if (err === undefined) {

17. console.info('album removeAssets successfully');
18. }
else {
19. console.error(`album removeAssets failed with error: ${err.code}
, ${err.message}
`);
20. }
21. }
);
22. }
catch (err) {

23. console.error(`removeAssetsDemoCallback failed with error: ${err.code}
, ${err.message}
`);
24. }
25. }
```

## removeAssets(deprecated)

支持设备PhonePC/2in1TabletTV

removeAssets(assets: Array<PhotoAsset>): Promise<void>

从用户相册中移除图片或视频前，需预置相册和文件资源。此方法通过Promise返回结果。

说明

从API version 10开始支持，从API version 11开始废弃。建议使用[MediaAlbumChangeRequest.removeAssets](kts-apis-photoaccesshelper-mediaalbumchangerequest.md#removeassets11)替代。

**需要权限**：ohos.permission.WRITE_IMAGEVIDEO

**系统能力**：SystemCapability.FileManagement.PhotoAccessHelper.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| assets | Array<[PhotoAsset](arkts-apis-photoaccesshelper-photoasset.md)> | 是 | 相册中待移除的图片或视频数组。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象，返回void。 |

**错误码：**

接口抛出错误码的详细介绍请参见[通用错误码](errorcode-universal.md)和[文件管理错误码](errorcode-filemanagement.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 201 | Permission denied. |
| 13900020 | Invalid argument. |
| 14000011 | System inner fail. |

**示例：**

phAccessHelper的创建请参考[photoAccessHelper.getPhotoAccessHelper](arkts-apis-photoaccesshelper-f.md#photoaccesshelpergetphotoaccesshelper)的示例使用。

收起

自动换行

深色代码主题

复制

```typescript
1. import { dataSharePredicates }
from '@kit.ArkData';
2. import { BusinessError }
from '@kit.BasicServicesKit';
4. async function example(phAccessHelper: photoAccessHelper.PhotoAccessHelper) {

5. try {
6. console.info('removeAssetsDemoPromise');
7. let predicates: dataSharePredicates.DataSharePredicates = new dataSharePredicates.DataSharePredicates();
8. let fetchOption: photoAccessHelper.FetchOptions = {
9. fetchColumns: [],
10. predicates: predicates
11. }
;
12. let albumFetchResult: photoAccessHelper.FetchResult<photoAccessHelper.Album> = await phAccessHelper.getAlbums(photoAccessHelper.AlbumType.USER, photoAccessHelper.AlbumSubtype.USER_GENERIC);
13. let album: photoAccessHelper.Album = await albumFetchResult.getFirstObject();
14. let fetchResult: photoAccessHelper.FetchResult<photoAccessHelper.PhotoAsset> = await album.getAssets(fetchOption);
15. let asset: photoAccessHelper.PhotoAsset = await fetchResult.getFirstObject();
16. album.removeAssets([asset]).then(() => {
17. console.info('album removeAssets successfully');
18. }
).catch((err: BusinessError) => {
19. console.error(`album removeAssets failed with error: ${err.code}
, ${err.message}
`);
20. }
);
21. }
catch (err) {

22. console.error(`removeAssetsDemoPromise failed with error: ${err.code}
, ${err.message}
`);
23. }
24. }
```
