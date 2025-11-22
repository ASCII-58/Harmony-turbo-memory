---
title: fileManagerService-ArkTS API-File Manager Service Kit（文件管理服务）-应用服务 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/filemanagerservice-arkts-filemanagerservice
generated: '2025-10-18 17:29:26'
---

fileManagerService模块提供删除文件到回收站及获取文件图标的能力。

**起始版本：**5.0.5(17)

## 导入模块

支持设备PhonePC/2in1Tablet

收起

自动换行

深色代码主题

复制

```javascript
1. import { fileManagerService }
from '@kit.FileManagerServiceKit';
```

## fileManagerService.deleteToTrash

支持设备PhonePC/2in1Tablet

deleteToTrash(uri: string): Promise<string>

以异步方法删除文件到回收站，返回删除后路径。使用Promise异步回调。

**注意**：此接口参数uri的具体使用方式参见用户文件uri介绍中的[文档类URI的使用方式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/user-file-uri-intro#文档类uri)。

**系统能力**：SystemCapability.FileManagement.FileManagerService.Core

**起始版本：**5.0.5(17)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| uri | string | 是 | 待删除文件的uri |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<string> | 文件删除到回收站后的uri。使用Promise异步回调。 |

**错误码**：

以下错误码的详细介绍请参见[ArkTS API错误码](filemanagerservice-arkts-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. |
| 1014000001 | Operation not permitted. |
| 1014000002 | No such file or directory. |
| 1014000003 | No space left on device. |
| 1014000004 | System inner fail. |

**示例代码：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { fileManagerService } from '@kit.FileManagerServiceKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. async function deleteFile() {
5. // 以内置存储目录为例
6. // 示例代码targetUri表示Download目录下文件
7. // 开发者应根据自己实际获取的uri进行开发，并确保对该文件有读写权限
8. let targetUri: string = "file://docs/storage/Users/currentUser/Download/1.txt";
9. try {
10. let trashUri: string = await fileManagerService.deleteToTrash(targetUri);
11. console.info("trashUri: " + trashUri);
12. } catch (err) {
13. let error: BusinessError = err as BusinessError;
14. console.error("delete failed, errCode:" + error.code + ", errMessage:" + error.message);
15. }
16. }
```

## fileManagerService.getFileIconSync

支持设备PhonePC/2in1Tablet

getFileIconSync(fileType: string): string | Resource

根据文件类型获取文件图标。

**需要权限**：ohos.permission.GET_FILE_ICON

**系统能力**：SystemCapability.FileManagement.FileManagerService.Core

**起始版本：**5.0.5(17)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fileType | string | 是 | 文件类型对应的UTD-ID，详见[图标格式说明](filemanagerservice-iconformat.md) |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | [Resource](ts-types.md#resource) | 文件图标的Base64编码或资源对象 |

**错误码**：

以下错误码的详细介绍请参见[ArkTS API错误码](filemanagerservice-arkts-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. 3.Parameter verification failed. |
| 1014000004 | System inner fail. |

**示例代码：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { fileManagerService } from '@kit.FileManagerServiceKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { uniformTypeDescriptor } from '@kit.ArkData';

5. @Entry
6. @Component
7. struct Index {
8. @State fileIcon: string | Resource = '';

10. private getFileIconByFileExtension(filenameExtension: string): void {
11. try {
12. let typeId: string = uniformTypeDescriptor.getUniformDataTypeByFilenameExtension(filenameExtension);
13. this.fileIcon = fileManagerService.getFileIconSync(typeId);
14. } catch (error) {
15. let err: BusinessError = error as BusinessError;
16. console.error('getFileIconByFileExtension failed with err: ' + JSON.stringify(err));
17. }
18. }

20. build() {
21. RelativeContainer() {
22. Column() {
23. Image(this.fileIcon)
24. .height(88)
25. .border({ width: 1, radius: 6 })
26. Button('Update FileIcon')
27. .onClick(() => {
28. // 以txt格式为例
29. this.getFileIconByFileExtension('.txt');
30. })
31. }
32. }
33. .height('100%')
34. .width('100%')
35. }
36. }
```

## fileManagerService.getFileIcon

支持设备PhonePC/2in1Tablet

getFileIcon(fileType: string): Promise<string | Resource>

根据文件类型获取文件图标。使用Promise异步回调。

**需要权限**：ohos.permission.GET_FILE_ICON

**系统能力**：SystemCapability.FileManagement.FileManagerService.Core

**起始版本：**5.0.5(17)

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fileType | string | 是 | 文件类型对应的UTD-ID，详见[图标格式说明](filemanagerservice-iconformat.md) |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<string | [Resource](ts-types.md#resource)> | 文件图标的Base64编码或资源对象。使用Promise异步回调。 |

**错误码**：

以下错误码的详细介绍请参见[ArkTS API错误码](filemanagerservice-arkts-errorcode.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission denied. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified. 2.Incorrect parameter types. 3.Parameter verification failed. |
| 1014000004 | System inner fail. |

**示例代码：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { fileManagerService } from '@kit.FileManagerServiceKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { uniformTypeDescriptor } from '@kit.ArkData';

5. @Entry
6. @Component
7. struct Index {
8. @State fileIcon: string | Resource = '';

10. private getFileIconByFileExtension(filenameExtension: string): void {
11. try {
12. console.error('getFileIconByFileExtension');
13. let typeId: string = uniformTypeDescriptor.getUniformDataTypeByFilenameExtension(filenameExtension);
14. fileManagerService.getFileIcon(typeId).then((retIcon: string | Resource) => {
15. this.fileIcon = retIcon;
16. });
17. } catch (error) {
18. let err: BusinessError = error as BusinessError;
19. console.error('getFileIconByFileExtension failed with err: ' + JSON.stringify(err));
20. }
21. }

23. build() {
24. RelativeContainer() {
25. Column() {
26. Image(this.fileIcon)
27. .height(88)
28. .border({ width: 1, radius: 6 })
29. Button('Update FileIcon')
30. .onClick(() => {
31. // 以txt格式为例
32. this.getFileIconByFileExtension('.txt');
33. })
34. }
35. }
36. .height('100%')
37. .width('100%')
38. }
39. }
```
