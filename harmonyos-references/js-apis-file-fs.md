---
title: '@ohos.file.fs (文件管理)-ArkTS API-Core File Kit（文件基础服务）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-file-fs
generated: '2025-10-18 10:39:39'
---

该模块为基础文件操作API，提供基础文件操作能力，包括文件基本管理、文件目录管理、文件信息统计、文件流式读写等常用功能。

说明

本模块首批接口从API version 9开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { fileIo as fs }
from '@kit.CoreFileKit';
```

## 使用说明

支持设备PhonePC/2in1TabletTVWearable

使用该功能模块对文件/目录进行操作前，需要先获取其应用沙箱路径，获取方式及其接口用法请参考：

收起

自动换行

深色代码主题

复制

```typescript
1. import { UIAbility } from '@kit.AbilityKit';
2. import { window } from '@kit.ArkUI';

4. export default class EntryAbility extends UIAbility {
5. onWindowStageCreate(windowStage: window.WindowStage) {
6. let context = this.context;
7. let pathDir = context.filesDir;
8. }
9. }
```

获取沙箱路径的方式及其接口用法也可参考：[应用上下文Context-获取应用文件路径](../harmonyos-guides/application-context-stage.md#获取应用文件路径)。

将指向资源的字符串称为URI。对于只支持沙箱路径作为入参的接口，可以使用构造fileUri对象并获取其沙箱路径的属性的方式将URI转换为沙箱路径，然后使用文件接口。URI定义解及其转换方式请参考：[文件URI](js-apis-file-fileuri.md)。

## fs.stat

支持设备PhonePC/2in1TabletTVWearable

stat(file: string | number): Promise<Stat>

获取文件或目录详细属性信息，使用promise异步回调。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| file | string | number | 是 | 文件或目录应用沙箱路径path或已打开的文件描述符fd。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[Stat](js-apis-file-fs.md#stat)> | Promise对象。返回文件或目录的具体信息。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. fs.stat(filePath).then((stat: fs.Stat) => {
4. console.info("get file info succeed, the size of file is " + stat.size);
5. }).catch((err: BusinessError) => {
6. console.error("get file info failed with error message: " + err.message + ", error code: " + err.code);
7. });
```

## fs.stat

支持设备PhonePC/2in1TabletTVWearable

stat(file: string | number, callback: AsyncCallback<Stat>): void

获取文件或目录的详细属性信息，使用callback异步回调。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| file | string | number | 是 | 文件或目录的应用沙箱路径path或已打开的文件描述符fd。 |
| callback | AsyncCallback<[Stat](js-apis-file-fs.md#stat)> | 是 | 异步获取文件或目录的信息之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. fs.stat(pathDir, (err: BusinessError, stat: fs.Stat) => {
3. if (err) {
4. console.error("get file info failed with error message: " + err.message + ", error code: " + err.code);
5. } else {
6. console.info("get file info succeed, the size of file is " + stat.size);
7. }
8. });
```

## fs.statSync

支持设备PhonePC/2in1TabletTVWearable

statSync(file: string | number): Stat

以同步方法获取文件或目录详细属性信息。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| file | string | number | 是 | 文件或目录应用沙箱路径path或已打开的文件描述符fd。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Stat](js-apis-file-fs.md#stat) | 表示文件或目录的具体信息。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let stat = fs.statSync(pathDir);
2. console.info("get file info succeed, the size of file is " + stat.size);
```

## fs.access

支持设备PhonePC/2in1TabletTVWearable

access(path: string, mode?: AccessModeType): Promise<boolean>

检查文件或目录是否存在，或校验操作权限，使用promise异步回调。

校验读、写或读写权限不通过会抛出13900012（Permission denied）错误码。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件或目录应用沙箱路径。 |
| mode12+ | [AccessModeType](js-apis-file-fs.md#accessmodetype12) | 否 | 文件或目录校验的权限。不填该参数则默认校验文件是否存在。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象。返回布尔值。返回true，表示文件存在；返回false，表示文件不存在。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. fs.access(filePath).then((res: boolean) => {
4. if (res) {
5. console.info("file exists");
6. } else {
7. console.info("file not exists");
8. }
9. }).catch((err: BusinessError) => {
10. console.error("access failed with error message: " + err.message + ", error code: " + err.code);
11. });
```

## fs.access12+

支持设备PhonePC/2in1TabletTVWearable

access(path: string, mode: AccessModeType, flag: AccessFlagType): Promise<boolean>

检查文件或目录是否在本地，或校验操作权限，使用promise异步回调。

校验读、写或读写权限不通过会抛出13900012（Permission denied）错误码。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件或目录应用沙箱路径。 |
| mode12+ | [AccessModeType](js-apis-file-fs.md#accessmodetype12) | 是 | 文件或目录校验的权限。 |
| flag12+ | [AccessFlagType](js-apis-file-fs.md#accessflagtype12) | 是 | 文件或目录校验的位置。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象。返回布尔值。返回true，表示文件或目录在本地且校验权限存在；返回false，表示文件或目录不存在或者文件或目录在云端或其他分布式设备上。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. fs.access(filePath, fs.AccessModeType.EXIST, fs.AccessFlagType.LOCAL).then((res: boolean) => {
4. if (res) {
5. console.info("file exists");
6. } else {
7. console.info("file not exists");
8. }
9. }).catch((err: BusinessError) => {
10. console.error("access failed with error message: " + err.message + ", error code: " + err.code);
11. });
```

## fs.access

支持设备PhonePC/2in1TabletTVWearable

access(path: string, callback: AsyncCallback<boolean>): void

检查文件或目录是否存在，使用callback异步回调。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件或目录应用沙箱路径。 |
| callback | AsyncCallback<boolean> | 是 | 异步检查文件或目录是否存在的回调。如果存在，回调返回true；否则返回false。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. fs.access(filePath, (err: BusinessError, res: boolean) => {
4. if (err) {
5. console.error("access failed with error message: " + err.message + ", error code: " + err.code);
6. } else {
7. if (res) {
8. console.info("file exists");
9. } else {
10. console.info("file not exists");
11. }
12. }
13. });
```

## fs.accessSync

支持设备PhonePC/2in1TabletTVWearable

accessSync(path: string, mode?: AccessModeType): boolean

以同步方法检查文件或目录是否存在，或校验操作权限。

校验读、写或读写权限不通过会抛出13900012（Permission denied）错误码。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件或目录应用沙箱路径。 |
| mode12+ | [AccessModeType](js-apis-file-fs.md#accessmodetype12) | 否 | 文件或目录校验的权限。不填该参数则默认校验文件或目录是否存在。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回true，表示文件存在；返回false，表示文件不存在。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. try {
4. let res = fs.accessSync(filePath);
5. if (res) {
6. console.info("file exists");
7. } else {
8. console.info("file not exists");
9. }
10. } catch(error) {
11. let err: BusinessError = error as BusinessError;
12. console.error("accessSync failed with error message: " + err.message + ", error code: " + err.code);
13. }
```

## fs.accessSync12+

支持设备PhonePC/2in1TabletTVWearable

accessSync(path: string, mode: AccessModeType, flag: AccessFlagType): boolean

以同步方法检查文件或目录是否在本地，或校验操作权限。

校验读、写或读写权限不通过会抛出13900012（Permission denied）错误码。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件应用沙箱路径。 |
| mode12+ | [AccessModeType](js-apis-file-fs.md#accessmodetype12) | 是 | 文件或目录校验的权限。 |
| flag12+ | [AccessFlagType](js-apis-file-fs.md#accessflagtype12) | 是 | 文件或目录校验的位置。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 返回true，表示文件在本地且校验权限存在；返回false，表示文件不存在或者文件在云端或其他分布式设备上。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. try {
4. let res = fs.accessSync(filePath, fs.AccessModeType.EXIST, fs.AccessFlagType.LOCAL);
5. if (res) {
6. console.info("file exists");
7. } else {
8. console.info("file not exists");
9. }
10. } catch(error) {
11. let err: BusinessError = error as BusinessError;
12. console.error("accessSync failed with error message: " + err.message + ", error code: " + err.code);
13. }
```

## fs.close

支持设备PhonePC/2in1TabletTVWearable

close(file: number | File): Promise<void>

关闭文件或目录，使用promise异步回调。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| file | number | [File](js-apis-file-fs.md#file) | 是 | 已打开的File对象或已打开的文件描述符fd。关闭后file对象或文件描述符fd不再具备实际意义，不可再用于进行读写等操作。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回值。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. let file = fs.openSync(filePath);
4. fs.close(file).then(() => {
5. console.info("close file succeed");
6. }).catch((err: BusinessError) => {
7. console.error("close file failed with error message: " + err.message + ", error code: " + err.code);
8. });
```

## fs.close

支持设备PhonePC/2in1TabletTVWearable

close(file: number | File, callback: AsyncCallback<void>): void

关闭文件或目录，使用callback异步回调。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| file | number | [File](js-apis-file-fs.md#file) | 是 | 已打开的File对象或已打开的文件描述符fd。关闭后file对象或文件描述符fd不再具备实际意义，不可再用于进行读写等操作。 |
| callback | AsyncCallback<void> | 是 | 异步关闭文件或目录之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. let file = fs.openSync(filePath);
4. fs.close(file, (err: BusinessError) => {
5. if (err) {
6. console.error("close file failed with error message: " + err.message + ", error code: " + err.code);
7. } else {
8. console.info("close file succeed");
9. }
10. });
```

## fs.closeSync

支持设备PhonePC/2in1TabletTVWearable

closeSync(file: number | File): void

以同步方法关闭文件或目录。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| file | number | [File](js-apis-file-fs.md#file) | 是 | 已打开的File对象或已打开的文件描述符fd。关闭后file对象或文件描述符fd不再具备实际意义，不可再用于进行读写等操作。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let file = fs.openSync(filePath);
3. fs.closeSync(file);
```

## fs.copy11+

支持设备PhonePC/2in1TabletTVWearable

copy(srcUri: string, destUri: string, options?: CopyOptions): Promise<void>

拷贝文件或目录，使用promise异步回调。

支持跨设备拷贝。强制覆盖拷贝。入参支持文件或目录URI。

跨端拷贝时，最多同时存在10个拷贝任务；单次拷贝的文件数量不得超过500个。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| srcUri | string | 是 | 待复制文件或目录的URI。 |
| destUri | string | 是 | 目标文件或目录的URI。 |
| options | [CopyOptions](js-apis-file-fs.md#copyoptions11) | 否 | options中提供拷贝进度回调。不填该参数则无拷贝进度回调。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回值。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { fileIo as fs } from '@kit.CoreFileKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { fileUri } from '@kit.CoreFileKit';

5. let srcDirPathLocal: string = pathDir + "/src";
6. let dstDirPathLocal: string = pathDir + "/dest";

8. let srcDirUriLocal: string = fileUri.getUriFromPath(srcDirPathLocal);
9. let dstDirUriLocal: string = fileUri.getUriFromPath(dstDirPathLocal);

11. let progressListener: fs.ProgressListener = (progress: fs.Progress) => {
12. console.info(`progressSize: ${progress.processedSize}, totalSize: ${progress.totalSize}`);
13. };
14. let copyOption: fs.CopyOptions = {
15. "progressListener" : progressListener
16. }
17. try {
18. fs.copy(srcDirUriLocal, dstDirUriLocal, copyOption).then(()=>{
19. console.info("Succeeded in copying.");
20. }).catch((err: BusinessError)=>{
21. console.error(`Failed to copy. Code: ${err.code}, message: ${err.message}`);
22. })
23. } catch(err) {
24. console.error(`Failed to copy.Code: ${err.code}, message: ${err.message}`);
25. }
```

## fs.copy11+

支持设备PhonePC/2in1TabletTVWearable

copy(srcUri: string, destUri: string, callback: AsyncCallback<void>): void

拷贝文件或者目录，使用callback异步回调。

支持跨设备拷贝。强制覆盖拷贝。入参支持文件或目录URI。

跨端拷贝时，最多同时存在10个拷贝任务；单次拷贝的文件数量不得超过500个。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| srcUri | string | 是 | 待复制文件或目录的URI。 |
| destUri | string | 是 | 目标文件或目录的URI。 |
| callback | AsyncCallback<void> | 是 | 异步拷贝之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { fileUri } from '@kit.CoreFileKit';

4. let srcDirPathLocal: string = pathDir + "/src";
5. let dstDirPathLocal: string = pathDir + "/dest";

7. let srcDirUriLocal: string = fileUri.getUriFromPath(srcDirPathLocal);
8. let dstDirUriLocal: string = fileUri.getUriFromPath(dstDirPathLocal);

10. try {
11. fs.copy(srcDirUriLocal, dstDirUriLocal, (err: BusinessError) => {
12. if (err) {
13. console.error(`Failed to copy. Code: ${err.code}, message: ${err.message}`);
14. return;
15. }
16. console.info("Succeeded in copying.");
17. })
18. } catch(err) {
19. console.error(`Failed to copy. Code: ${err.code}, message: ${err.message}`);
20. }
```

## fs.copy11+

支持设备PhonePC/2in1TabletTVWearable

copy(srcUri: string, destUri: string, options: CopyOptions, callback: AsyncCallback<void>): void

拷贝文件或者目录，使用callback异步回调。

支持跨设备拷贝。强制覆盖拷贝。入参支持文件或目录URI。

跨端拷贝时，最多同时存在10个拷贝任务；单次拷贝的文件数量不得超过500个。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| srcUri | string | 是 | 待复制文件或目录的URI。 |
| destUri | string | 是 | 目标文件或目录的URI。 |
| options | [CopyOptions](js-apis-file-fs.md#copyoptions11) | 是 | 拷贝进度回调。 |
| callback | AsyncCallback<void> | 是 | 异步拷贝之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { fileIo as fs } from '@kit.CoreFileKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { fileUri } from '@kit.CoreFileKit';

5. let srcDirPathLocal: string = pathDir + "/src";
6. let dstDirPathLocal: string = pathDir + "/dest";

8. let srcDirUriLocal: string = fileUri.getUriFromPath(srcDirPathLocal);
9. let dstDirUriLocal: string = fileUri.getUriFromPath(dstDirPathLocal);

11. try {
12. let progressListener: fs.ProgressListener = (progress: fs.Progress) => {
13. console.info(`progressSize: ${progress.processedSize}, totalSize: ${progress.totalSize}`);
14. };
15. let copyOption: fs.CopyOptions = {
16. "progressListener" : progressListener
17. }
18. fs.copy(srcDirUriLocal, dstDirUriLocal, copyOption, (err: BusinessError) => {
19. if (err) {
20. console.error(`Failed to copy. Code: ${err.code}, message: ${err.message}`);
21. return;
22. }
23. console.info("Succeeded in copying.");
24. })
25. } catch(err) {
26. console.error(`Failed to copy. Code: ${err.code}, message: ${err.message}`);
27. }
```

## fs.copyFile

支持设备PhonePC/2in1TabletTVWearable

copyFile(src: string | number, dest: string | number, mode?: number): Promise<void>

复制文件，使用promise异步回调。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| src | string | number | 是 | 待复制文件的路径或待复制文件的文件描述符。 |
| dest | string | number | 是 | 目标文件路径或目标文件的文件描述符。 |
| mode | number | 否 | mode提供覆盖文件的选项，当前仅支持0，且默认为0。  0：完全覆盖目标文件，未覆盖部分将被裁切掉。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回值。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let srcPath = pathDir + "/srcDir/test.txt";
3. let dstPath = pathDir + "/dstDir/test.txt";
4. fs.copyFile(srcPath, dstPath, 0).then(() => {
5. console.info("copy file succeed");
6. }).catch((err: BusinessError) => {
7. console.error("copy file failed with error message: " + err.message + ", error code: " + err.code);
8. });
```

## fs.copyFile

支持设备PhonePC/2in1TabletTVWearable

copyFile(src: string | number, dest: string | number, mode: number, callback: AsyncCallback<void>): void

复制文件，可设置覆盖文件的方式，使用callback异步回调。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| src | string | number | 是 | 待复制文件的路径或待复制文件的文件描述符。 |
| dest | string | number | 是 | 目标文件路径或目标文件的文件描述符。 |
| mode | number | 是 | mode提供覆盖文件的选项，当前仅支持0，且默认为0。  0：完全覆盖目标文件，未覆盖部分将被裁切掉。 |
| callback | AsyncCallback<void> | 是 | 异步复制文件之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let srcPath = pathDir + "/srcDir/test.txt";
3. let dstPath = pathDir + "/dstDir/test.txt";
4. fs.copyFile(srcPath, dstPath, 0, (err: BusinessError) => {
5. if (err) {
6. console.error("copy file failed with error message: " + err.message + ", error code: " + err.code);
7. } else {
8. console.info("copy file succeed");
9. }
10. });
```

## fs.copyFile

支持设备PhonePC/2in1TabletTVWearable

copyFile(src: string | number, dest: string | number, callback: AsyncCallback<void>): void

复制文件，覆盖方式为完全覆盖目标文件，未覆盖部分将被裁切。使用callback异步回调。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| src | string | number | 是 | 待复制文件的路径或待复制文件的文件描述符。 |
| dest | string | number | 是 | 目标文件路径或目标文件的文件描述符。 |
| callback | AsyncCallback<void> | 是 | 异步复制文件之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let srcPath = pathDir + "/srcDir/test.txt";
3. let dstPath = pathDir + "/dstDir/test.txt";
4. fs.copyFile(srcPath, dstPath, (err: BusinessError) => {
5. if (err) {
6. console.error("copy file failed with error message: " + err.message + ", error code: " + err.code);
7. } else {
8. console.info("copy file succeed");
9. }
10. });
```

## fs.copyFileSync

支持设备PhonePC/2in1TabletTVWearable

copyFileSync(src: string | number, dest: string | number, mode?: number): void

以同步方法复制文件。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| src | string | number | 是 | 待复制文件的路径或待复制文件的文件描述符。 |
| dest | string | number | 是 | 目标文件路径或目标文件的文件描述符。 |
| mode | number | 否 | mode提供覆盖文件的选项，当前仅支持0，且默认为0。  0：完全覆盖目标文件，未覆盖部分将被裁切掉。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let srcPath = pathDir + "/srcDir/test.txt";
2. let dstPath = pathDir + "/dstDir/test.txt";
3. fs.copyFileSync(srcPath, dstPath);
```

## fs.copyDir10+

支持设备PhonePC/2in1TabletTVWearable

copyDir(src: string, dest: string, mode?: number): Promise<void>

复制源目录至目标路径下，使用promise异步回调。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| src | string | 是 | 源目录的应用沙箱路径。 |
| dest | string | 是 | 目标目录的应用沙箱路径。 |
| mode | number | 否 | 复制模式，默认值为0。  - mode为0，文件级别抛异常。目标目录下存在与源目录名冲突的目录，若冲突目录下存在同名文件，则抛出异常。源目录下未冲突的文件全部移动至目标目录下，目标目录下未冲突文件将继续保留，且冲突文件信息将在抛出异常的data属性中以Array<[ConflictFiles](js-apis-file-fs.md#conflictfiles10)>形式提供。  - mode为1，文件级别强制覆盖。目标目录下存在与源目录名冲突的目录，若冲突目录下存在同名文件，则强制覆盖冲突目录下所有同名文件，未冲突文件将继续保留。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回值。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. // copy directory from srcPath to destPath
3. let srcPath = pathDir + "/srcDir/";
4. let destPath = pathDir + "/destDir/";
5. fs.copyDir(srcPath, destPath, 0).then(() => {
6. console.info("copy directory succeed");
7. }).catch((err: BusinessError) => {
8. console.error("copy directory failed with error message: " + err.message + ", error code: " + err.code);
9. });
```

## fs.copyDir10+

支持设备PhonePC/2in1TabletTVWearable

copyDir(src: string, dest: string, mode: number, callback: AsyncCallback<void, Array<ConflictFiles>>): void

复制源目录至目标路径下，可设置复制模式。使用callback异步回调。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| src | string | 是 | 源目录的应用沙箱路径。 |
| dest | string | 是 | 目标目录的应用沙箱路径。 |
| mode | number | 是 | 复制模式，默认值为0。  - mode为0，文件级别抛异常。目标目录下存在与源目录名冲突的目录，若冲突目录下存在同名文件，则抛出异常。源目录下未冲突的文件全部移动至目标目录下，目标目录下未冲突文件将继续保留，且冲突文件信息将在抛出异常的data属性中以Array<[ConflictFiles](js-apis-file-fs.md#conflictfiles10)>形式提供。  - mode为1，文件级别强制覆盖。目标目录下存在与源目录名冲突的目录，若冲突目录下存在同名文件，则强制覆盖冲突目录下所有同名文件，未冲突文件将继续保留。 |
| callback | AsyncCallback<void, Array<[ConflictFiles](js-apis-file-fs.md#conflictfiles10)>> | 是 | 异步复制目录之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { fileIo as fs, ConflictFiles } from '@kit.CoreFileKit';
3. // copy directory from srcPath to destPath
4. let srcPath = pathDir + "/srcDir/";
5. let destPath = pathDir + "/destDir/";
6. fs.copyDir(srcPath, destPath, 0, (err: BusinessError<Array<ConflictFiles>>) => {
7. if (err && err.code == 13900015 && err.data?.length !== undefined) {
8. for (let i = 0; i < err.data.length; i++) {
9. console.error("copy directory failed with conflicting files: " + err.data[i].srcFile + " " + err.data[i].destFile);
10. }
11. } else if (err) {
12. console.error("copy directory failed with error message: " + err.message + ", error code: " + err.code);
13. } else {
14. console.info("copy directory succeed");
15. }
16. });
```

## fs.copyDir10+

支持设备PhonePC/2in1TabletTVWearable

copyDir(src: string, dest: string, callback: AsyncCallback<void, Array<ConflictFiles>>): void

复制源目录至目标路径下，使用callback异步回调。

如果目标目录下有与源目录名冲突的目录，且冲突目录下有同名文件，则抛出异常。源目录下未冲突的文件全部移动至目标目录下，目标目录下未冲突文件将继续保留，且冲突文件信息将在抛出异常的data属性中以Array<[ConflictFiles](js-apis-file-fs.md#conflictfiles10)>形式提供。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| src | string | 是 | 源目录的应用沙箱路径。 |
| dest | string | 是 | 目标目录的应用沙箱路径。 |
| callback | AsyncCallback<void, Array<[ConflictFiles](js-apis-file-fs.md#conflictfiles10)>> | 是 | 异步复制目录之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { fileIo as fs, ConflictFiles } from '@kit.CoreFileKit';
3. // copy directory from srcPath to destPath
4. let srcPath = pathDir + "/srcDir/";
5. let destPath = pathDir + "/destDir/";
6. fs.copyDir(srcPath, destPath, (err: BusinessError<Array<ConflictFiles>>) => {
7. if (err && err.code == 13900015 && err.data?.length !== undefined) {
8. for (let i = 0; i < err.data.length; i++) {
9. console.error("copy directory failed with conflicting files: " + err.data[i].srcFile + " " + err.data[i].destFile);
10. }
11. } else if (err) {
12. console.error("copy directory failed with error message: " + err.message + ", error code: " + err.code);
13. } else {
14. console.info("copy directory succeed");
15. }
16. });
```

## fs.copyDirSync10+

支持设备PhonePC/2in1TabletTVWearable

copyDirSync(src: string, dest: string, mode?: number): void

以同步方法复制源目录至目标路径下。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| src | string | 是 | 源目录的应用沙箱路径。 |
| dest | string | 是 | 目标目录的应用沙箱路径。 |
| mode | number | 否 | 复制模式，默认值为0。  - mode为0，文件级别抛异常。目标目录下存在与源目录名冲突的目录，若冲突目录下存在同名文件，则抛出异常。源目录下未冲突的文件全部移动至目标目录下，目标目录下未冲突文件将继续保留，且冲突文件信息将在抛出异常的data属性中以Array<[ConflictFiles](js-apis-file-fs.md#conflictfiles10)>形式提供。  - mode为1，文件级别强制覆盖。目标目录下存在与源目录名冲突的目录，若冲突目录下存在同名文件，则强制覆盖冲突目录下所有同名文件，未冲突文件将继续保留。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. // copy directory from srcPath to destPath
3. let srcPath = pathDir + "/srcDir/";
4. let destPath = pathDir + "/destDir/";
5. try {
6. fs.copyDirSync(srcPath, destPath, 0);
7. console.info("copy directory succeed");
8. } catch (error) {
9. let err: BusinessError = error as BusinessError;
10. console.error("copy directory failed with error message: " + err.message + ", error code: " + err.code);
11. }
```

## fs.dup10+

支持设备PhonePC/2in1TabletTVWearable

dup(fd: number): File

复制文件描述符，并返回对应的File对象。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fd | number | 是 | 文件描述符。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [File](js-apis-file-fs.md#file) | 打开的File对象。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let file1 = fs.openSync(filePath, fs.OpenMode.READ_WRITE);
3. let fd: number = file1.fd;
4. let file2 = fs.dup(fd);
5. console.info("The name of the file2 is " + file2.name);
6. fs.closeSync(file1);
7. fs.closeSync(file2);
```

## fs.connectDfs12+

支持设备PhonePC/2in1TabletTVWearable

connectDfs(networkId: string, listeners: DfsListeners): Promise<void>

业务调用connectDfs接口，触发建链。如果对端设备出现异常，业务执行回调DfsListeners内[onStatus](js-apis-file-fs.md#onstatus12)通知应用。

**需要权限**：ohos.permission.DISTRIBUTED_DATASYNC

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| networkId | string | 是 | 设备的网络Id。通过[distributedDeviceManager](js-apis-distributeddevicemanager.md)接口调用[deviceBasicInfo](js-apis-distributeddevicemanager.md#devicebasicinfo)获得。 |
| listeners | [DfsListeners](js-apis-file-fs.md#fsdfslisteners12) | 是 | 分布式文件系统状态监听器。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回值。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { fileIo as fs } from '@kit.CoreFileKit';
3. import { distributedDeviceManager } from '@kit.DistributedServiceKit';
4. let dmInstance = distributedDeviceManager.createDeviceManager("com.example.filesync");
5. let deviceInfoList: Array<distributedDeviceManager.DeviceBasicInfo> = dmInstance.getAvailableDeviceListSync();
6. if (deviceInfoList && deviceInfoList.length > 0) {
7. console.info(`Success to get available device list`);
8. let networkId = deviceInfoList[0].networkId;
9. let listeners: fs.DfsListeners = {
10. onStatus(networkId, status) {
11. console.info('onStatus');
12. }
13. };
14. fs.connectDfs(networkId, listeners).then(() => {
15. console.info("Success to connectDfs");
16. }).catch((err: BusinessError) => {
17. console.error(`Failed to connectDfs. Code: ${err.code}, message: ${err.message}`);
18. });
19. }
```

## fs.disconnectDfs12+

支持设备PhonePC/2in1TabletTVWearable

disconnectDfs(networkId: string): Promise<void>

业务调用disconnectDfs接口，传入networkId参数，触发断链。

**需要权限**：ohos.permission.DISTRIBUTED_DATASYNC

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| networkId | string | 是 | 设备的网络Id。通过[distributedDeviceManager](js-apis-distributeddevicemanager.md)接口调用[deviceBasicInfo](js-apis-distributeddevicemanager.md#devicebasicinfo)获得。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回值。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { fileIo as fs } from '@kit.CoreFileKit';
3. import { distributedDeviceManager } from '@kit.DistributedServiceKit';
4. let dmInstance = distributedDeviceManager.createDeviceManager("com.example.filesync");
5. let deviceInfoList: Array<distributedDeviceManager.DeviceBasicInfo> = dmInstance.getAvailableDeviceListSync();
6. if (deviceInfoList && deviceInfoList.length > 0) {
7. console.info(`Success to get available device list`);
8. let networkId = deviceInfoList[0].networkId;
9. fs.disconnectDfs(networkId).then(() => {
10. console.info("Success to disconnect dfs");
11. }).catch((err: BusinessError) => {
12. console.error(`Failed to disconnect dfs. Code: ${err.code}, message: ${err.message}`);
13. })
14. }
```

## fs.setxattr12+

支持设备PhonePC/2in1TabletTVWearable

setxattr(path: string, key: string, value: string): Promise<void>

设置文件或目录的扩展属性。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件或目录的应用沙箱路径。 |
| key | string | 是 | 扩展属性的key。仅支持前缀为“user.”的字符串，且长度需小于256字节。 |
| value | string | 是 | 扩展属性的value。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回值。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let filePath = pathDir + "/test.txt";
4. let attrKey = "user.comment";
5. let attrValue = "Test file.";

7. fs.setxattr(filePath, attrKey, attrValue).then(() => {
8. console.info("Set extended attribute successfully.");
9. }).catch((err: BusinessError) => {
10. console.error("Failed to set extended attribute with error message: " + err.message + ", error code: " + err.code);
11. });
```

## fs.setxattrSync12+

支持设备PhonePC/2in1TabletTVWearable

setxattrSync(path: string, key: string, value: string): void

设置文件或目录的扩展属性。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件或目录的应用沙箱路径。 |
| key | string | 是 | 扩展属性的key。仅支持前缀为“user.”的字符串，且长度需小于256字节。 |
| value | string | 是 | 扩展属性的value。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let filePath = pathDir + "/test.txt";
4. let attrKey = "user.comment";
5. let attrValue = "Test file.";

7. try {
8. fs.setxattrSync(filePath, attrKey, attrValue);
9. console.info("Set extended attribute successfully.");
10. } catch (err) {
11. console.error("Failed to set extended attribute with error message: " + err.message + ", error code: " + err.code);
12. }
```

## fs.getxattr12+

支持设备PhonePC/2in1TabletTVWearable

getxattr(path: string, key: string): Promise<string>

获取文件或目录的扩展属性。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件或目录的应用沙箱路径。 |
| key | string | 是 | 扩展属性的key。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<string> | Promise对象。返回扩展属性的value。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let filePath = pathDir + "/test.txt";
4. let attrKey = "user.comment";

6. fs.getxattr(filePath, attrKey).then((attrValue: string) => {
7. console.info("Get extended attribute succeed, the value is: " + attrValue);
8. }).catch((err: BusinessError) => {
9. console.error("Failed to get extended attribute with error message: " + err.message + ", error code: " + err.code);
10. });
```

## fs.getxattrSync12+

支持设备PhonePC/2in1TabletTVWearable

getxattrSync(path: string, key: string): string

使用同步接口获取文件或目录的扩展属性。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件或目录的应用沙箱路径。 |
| key | string | 是 | 扩展属性的key。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 返回扩展属性的value。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';

3. let filePath = pathDir + "/test.txt";
4. let attrKey = "user.comment";

6. try {
7. let attrValue = fs.getxattrSync(filePath, attrKey);
8. console.info("Get extended attribute succeed, the value is: " + attrValue);
9. } catch (err) {
10. console.error("Failed to get extended attribute with error message: " + err.message + ", error code: " + err.code);
11. }
```

## fs.mkdir

支持设备PhonePC/2in1TabletTVWearable

mkdir(path: string): Promise<void>

创建目录，使用promise异步回调。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 目录的应用沙箱路径。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回值。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let dirPath = pathDir + "/testDir";
3. fs.mkdir(dirPath).then(() => {
4. console.info("mkdir succeed");
5. }).catch((err: BusinessError) => {
6. console.error("mkdir failed with error message: " + err.message + ", error code: " + err.code);
7. });
```

## fs.mkdir11+

支持设备PhonePC/2in1TabletTVWearable

mkdir(path: string, recursion: boolean): Promise<void>

创建目录，使用promise异步回调。当recursion指定为true时，可递归创建目录。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 目录的应用沙箱路径。 |
| recursion | boolean | 是 | 是否递归创建目录。recursion指定为true时，可递归创建目录。recursion指定为false时，仅可创建单层目录。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回值。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let dirPath = pathDir + "/testDir1/testDir2/testDir3";
3. fs.mkdir(dirPath, true).then(() => {
4. console.info("mkdir succeed");
5. }).catch((err: BusinessError) => {
6. console.error("mkdir failed with error message: " + err.message + ", error code: " + err.code);
7. });
```

## fs.mkdir

支持设备PhonePC/2in1TabletTVWearable

mkdir(path: string, callback: AsyncCallback<void>): void

创建目录，使用callback异步回调。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 目录的应用沙箱路径。 |
| callback | AsyncCallback<void> | 是 | 异步创建目录操作完成之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let dirPath = pathDir + "/testDir";
3. fs.mkdir(dirPath, (err: BusinessError) => {
4. if (err) {
5. console.error("mkdir failed with error message: " + err.message + ", error code: " + err.code);
6. } else {
7. console.info("mkdir succeed");
8. }
9. });
```

## fs.mkdir11+

支持设备PhonePC/2in1TabletTVWearable

mkdir(path: string, recursion: boolean, callback: AsyncCallback<void>): void

创建目录，使用callback异步回调。当recursion指定为true，可递归创建目录。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 目录的应用沙箱路径。 |
| recursion | boolean | 是 | 是否递归创建目录。recursion指定为true时，可递归创建目录。recursion指定为false时，仅可创建单层目录。 |
| callback | AsyncCallback<void> | 是 | 异步创建目录操作完成之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let dirPath = pathDir + "/testDir1/testDir2/testDir3";
3. fs.mkdir(dirPath, true, (err: BusinessError) => {
4. if (err) {
5. console.error("mkdir failed with error message: " + err.message + ", error code: " + err.code);
6. } else {
7. console.info("mkdir succeed");
8. }
9. });
```

## fs.mkdirSync

支持设备PhonePC/2in1TabletTVWearable

mkdirSync(path: string): void

以同步方法创建目录。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 目录的应用沙箱路径。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let dirPath = pathDir + "/testDir";
2. fs.mkdirSync(dirPath);
```

## fs.mkdirSync11+

支持设备PhonePC/2in1TabletTVWearable

mkdirSync(path: string, recursion: boolean): void

以同步方法创建目录。当recursion指定为true，可递归创建目录。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 目录的应用沙箱路径。 |
| recursion | boolean | 是 | 是否递归创建目录。recursion指定为true时，可递归创建目录。recursion指定为false时，仅可创建单层目录。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let dirPath = pathDir + "/testDir1/testDir2/testDir3";
2. fs.mkdirSync(dirPath, true);
```

## fs.open

支持设备PhonePC/2in1TabletTVWearable

open(path: string, mode?: number): Promise<File>

打开文件或目录，使用promise异步回调。支持使用URI打开文件。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件或目录的应用沙箱路径或文件URI。 |
| mode | number | 否 | 打开文件或目录的[选项](js-apis-file-fs.md#openmode)，必须指定如下选项中的一个，默认以只读方式打开：  - OpenMode.READ_ONLY(0o0)：只读打开。  - OpenMode.WRITE_ONLY(0o1)：只写打开。  - OpenMode.READ_WRITE(0o2)：读写打开。  可以追加以下功能选项，以按位或的方式组合，默认情况下不追加任何额外选项。  - OpenMode.CREATE(0o100)：如果文件不存在，则创建文件。  - OpenMode.TRUNC(0o1000)：如果文件存在且文件具有写权限，则将其长度裁剪为零。  - OpenMode.APPEND(0o2000)：以追加方式打开，后续写将追加到文件末尾。  - OpenMode.NONBLOCK(0o4000)：如果path指向FIFO、块特殊文件或字符特殊文件，则本次打开及后续 IO 进行非阻塞操作。  - OpenMode.DIR(0o200000)：如果path不指向目录，则出错。不允许附加写权限。  - OpenMode.NOFOLLOW(0o400000)：如果path指向符号链接，则出错。  - OpenMode.SYNC(0o4010000)：以同步IO方式打开文件。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[File](js-apis-file-fs.md#file)> | Promise对象。返回File对象。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. fs.open(filePath, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE).then((file: fs.File) => {
4. console.info("file fd: " + file.fd);
5. fs.closeSync(file);
6. }).catch((err: BusinessError) => {
7. console.error("open file failed with error message: " + err.message + ", error code: " + err.code);
8. });
```

## fs.open

支持设备PhonePC/2in1TabletTVWearable

open(path: string, mode: number, callback: AsyncCallback<File>): void

打开文件或目录，可设置打开文件的选项。使用callback异步回调。

支持使用URI打开文件。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件或目录的应用沙箱路径或URI。 |
| mode | number | 是 | 打开文件或目录的[选项](js-apis-file-fs.md#openmode)，必须指定如下选项中的一个，默认以只读方式打开：  - OpenMode.READ_ONLY(0o0)：只读打开。  - OpenMode.WRITE_ONLY(0o1)：只写打开。  - OpenMode.READ_WRITE(0o2)：读写打开。  给定如下功能选项，以按位或的方式追加，默认不给定任何额外选项：  - OpenMode.CREATE(0o100)：若文件不存在，则创建文件。  - OpenMode.TRUNC(0o1000)：如果文件存在且文件具有写权限，则将其长度裁剪为零。  - OpenMode.APPEND(0o2000)：以追加方式打开，后续写将追加到文件末尾。  - OpenMode.NONBLOCK(0o4000)：如果path指向FIFO、块特殊文件或字符特殊文件，则本次打开及后续 IO 进行非阻塞操作。  - OpenMode.DIR(0o200000)：如果path不指向目录，则出错。不允许附加写权限。  - OpenMode.NOFOLLOW(0o400000)：如果path指向符号链接，则出错。  - OpenMode.SYNC(0o4010000)：以同步IO的方式打开文件。 |
| callback | AsyncCallback<[File](js-apis-file-fs.md#file)> | 是 | 异步打开文件之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. fs.open(filePath, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE, (err: BusinessError, file: fs.File) => {
4. if (err) {
5. console.error("open failed with error message: " + err.message + ", error code: " + err.code);
6. } else {
7. console.info("file fd: " + file.fd);
8. fs.closeSync(file);
9. }
10. });
```

## fs.open

支持设备PhonePC/2in1TabletTVWearable

open(path: string, callback: AsyncCallback<File>): void

打开文件或目录，使用callback异步回调。支持使用URI打开文件。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件或目录的应用沙箱路径或URI。 |
| callback | AsyncCallback<[File](js-apis-file-fs.md#file)> | 是 | 异步打开文件之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. fs.open(filePath, (err: BusinessError, file: fs.File) => {
4. if (err) {
5. console.error("open failed with error message: " + err.message + ", error code: " + err.code);
6. } else {
7. console.info("file fd: " + file.fd);
8. fs.closeSync(file);
9. }
10. });
```

## fs.openSync

支持设备PhonePC/2in1TabletTVWearable

openSync(path: string, mode?: number): File

以同步方法打开文件或目录。支持使用URI打开文件。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 打开文件或目录的应用沙箱路径或URI。 |
| mode | number | 否 | 打开文件或目录的[选项](js-apis-file-fs.md#openmode)，必须指定如下选项中的一个，默认以只读方式打开：  - OpenMode.READ_ONLY(0o0)：只读打开。  - OpenMode.WRITE_ONLY(0o1)：只写打开。  - OpenMode.READ_WRITE(0o2)：读写打开。  给定如下功能选项，以按位或的方式追加，默认不给定任何额外选项：  - OpenMode.CREATE(0o100)：若文件不存在，则创建文件。  - OpenMode.TRUNC(0o1000)：如果文件存在且文件具有写权限，则将其长度裁剪为零。  - OpenMode.APPEND(0o2000)：以追加方式打开，后续写将追加到文件末尾。  - OpenMode.NONBLOCK(0o4000)：如果path指向FIFO、块特殊文件或字符特殊文件，则本次打开及后续 IO 进行非阻塞操作。  - OpenMode.DIR(0o200000)：如果path不指向目录，则出错。不允许附加写权限。  - OpenMode.NOFOLLOW(0o400000)：如果path指向符号链接，则出错。  - OpenMode.SYNC(0o4010000)：以同步IO的方式打开文件。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [File](js-apis-file-fs.md#file) | 打开的File对象。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let file = fs.openSync(filePath, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE);
3. console.info("file fd: " + file.fd);
4. fs.closeSync(file);
```

## fs.read

支持设备PhonePC/2in1TabletTVWearable

read(fd: number, buffer: ArrayBuffer, options?: ReadOptions): Promise<number>

读取文件数据，使用promise异步回调。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fd | number | 是 | 已打开的文件描述符。 |
| buffer | ArrayBuffer | 是 | 用于保存读取到的文件数据的缓冲区。 |
| options | [ReadOptions](js-apis-file-fs.md#readoptions11) | 否 | 支持如下选项：  - offset，number类型，表示期望读取文件的位置。可选，默认从当前位置开始读。  - length，number类型，表示期望读取数据的长度。可选，默认缓冲区长度。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | Promise对象。返回实际读取的数据长度（单位：字节）。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { buffer } from '@kit.ArkTS';
3. let filePath = pathDir + "/test.txt";
4. let file = fs.openSync(filePath, fs.OpenMode.READ_WRITE);
5. let arrayBuffer = new ArrayBuffer(4096);
6. fs.read(file.fd, arrayBuffer).then((readLen: number) => {
7. console.info("read file data succeed");
8. let buf = buffer.from(arrayBuffer, 0, readLen);
9. console.info(`The content of file: ${buf.toString()}`);
10. }).catch((err: BusinessError) => {
11. console.error("read file data failed with error message: " + err.message + ", error code: " + err.code);
12. }).finally(() => {
13. fs.closeSync(file);
14. });
```

## fs.read

支持设备PhonePC/2in1TabletTVWearable

read(fd: number, buffer: ArrayBuffer, options?: ReadOptions, callback: AsyncCallback<number>): void

从文件读取数据，使用callback异步回调。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fd | number | 是 | 已打开的文件描述符。 |
| buffer | ArrayBuffer | 是 | 用于保存读取到的文件数据的缓冲区。 |
| options | [ReadOptions](js-apis-file-fs.md#readoptions11) | 否 | 支持如下选项：  - offset，number类型，表示期望读取文件的位置。可选，默认从当前位置开始读。  - length，number类型，表示期望读取数据的长度。可选，默认缓冲区长度。 |
| callback | AsyncCallback<number> | 是 | 异步读取数据之后的回调。返回实际读取的数据长度，单位字节。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { buffer } from '@kit.ArkTS';
3. let filePath = pathDir + "/test.txt";
4. let file = fs.openSync(filePath, fs.OpenMode.READ_WRITE);
5. let arrayBuffer = new ArrayBuffer(4096);
6. fs.read(file.fd, arrayBuffer, (err: BusinessError, readLen: number) => {
7. if (err) {
8. console.error("read failed with error message: " + err.message + ", error code: " + err.code);
9. } else {
10. console.info("read file data succeed");
11. let buf = buffer.from(arrayBuffer, 0, readLen);
12. console.info(`The content of file: ${buf.toString()}`);
13. }
14. fs.closeSync(file);
15. });
```

## fs.readSync

支持设备PhonePC/2in1TabletTVWearable

readSync(fd: number, buffer: ArrayBuffer, options?: ReadOptions): number

以同步方法从文件读取数据。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fd | number | 是 | 已打开的文件描述符。 |
| buffer | ArrayBuffer | 是 | 用于保存读取到的文件数据的缓冲区。 |
| options | [ReadOptions](js-apis-file-fs.md#readoptions11) | 否 | 支持如下选项：  - offset，number类型，表示期望读取文件的位置。可选，默认从当前位置开始读。  - length，number类型，表示期望读取数据的长度。可选，默认缓冲区长度。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 返回实际读取的数据长度（单位：字节）。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let file = fs.openSync(filePath, fs.OpenMode.READ_WRITE);
3. let buf = new ArrayBuffer(4096);
4. fs.readSync(file.fd, buf);
5. fs.closeSync(file);
```

## fs.rmdir

支持设备PhonePC/2in1TabletTVWearable

rmdir(path: string): Promise<void>

删除目录及其所有子目录和文件，使用promise异步回调。

说明

该接口支持删除单个文件，但不推荐使用此方法删除单个文件，推荐使用unlink接口删除单个文件。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 目录的应用沙箱路径。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回值。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let dirPath = pathDir + "/testDir";
3. fs.rmdir(dirPath).then(() => {
4. console.info("rmdir succeed");
5. }).catch((err: BusinessError) => {
6. console.error("rmdir failed with error message: " + err.message + ", error code: " + err.code);
7. });
```

## fs.rmdir

支持设备PhonePC/2in1TabletTVWearable

rmdir(path: string, callback: AsyncCallback<void>): void

删除目录及其所有子目录和文件，使用callback异步回调。

说明

该接口支持删除单个文件，但不推荐使用此方法删除单个文件，推荐使用unlink接口删除单个文件。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 目录的应用沙箱路径。 |
| callback | AsyncCallback<void> | 是 | 异步删除目录之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let dirPath = pathDir + "/testDir";
3. fs.rmdir(dirPath, (err: BusinessError) => {
4. if (err) {
5. console.error("rmdir failed with error message: " + err.message + ", error code: " + err.code);
6. } else {
7. console.info("rmdir succeed");
8. }
9. });
```

## fs.rmdirSync

支持设备PhonePC/2in1TabletTVWearable

rmdirSync(path: string): void

以同步方法删除目录及其所有子目录和文件。

说明

该接口支持删除单个文件，但不推荐使用此方法删除单个文件，推荐使用unlinkSync接口删除单个文件。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 目录的应用沙箱路径。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let dirPath = pathDir + "/testDir";
2. fs.rmdirSync(dirPath);
```

## fs.unlink

支持设备PhonePC/2in1TabletTVWearable

unlink(path: string): Promise<void>

删除单个文件，使用promise异步回调。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件的应用沙箱路径。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回值。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. fs.unlink(filePath).then(() => {
4. console.info("remove file succeed");
5. }).catch((err: BusinessError) => {
6. console.error("remove file failed with error message: " + err.message + ", error code: " + err.code);
7. });
```

## fs.unlink

支持设备PhonePC/2in1TabletTVWearable

unlink(path: string, callback: AsyncCallback<void>): void

删除文件，使用callback异步回调。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件的应用沙箱路径。 |
| callback | AsyncCallback<void> | 是 | 异步删除文件之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. fs.unlink(filePath, (err: BusinessError) => {
4. if (err) {
5. console.error("remove file failed with error message: " + err.message + ", error code: " + err.code);
6. } else {
7. console.info("remove file succeed");
8. }
9. });
```

## fs.unlinkSync

支持设备PhonePC/2in1TabletTVWearable

unlinkSync(path: string): void

以同步方法删除文件。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件的应用沙箱路径。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. fs.unlinkSync(filePath);
```

## fs.write

支持设备PhonePC/2in1TabletTVWearable

write(fd: number, buffer: ArrayBuffer | string, options?: WriteOptions): Promise<number>

将数据写入文件，使用promise异步回调。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fd | number | 是 | 已打开的文件描述符。 |
| buffer | ArrayBuffer | string | 是 | 待写入文件的数据，可来自缓冲区或字符串。 |
| options | [WriteOptions](js-apis-file-fs.md#writeoptions11) | 否 | 支持如下选项：  - offset，number类型，表示期望写入文件的位置。可选，默认从当前位置开始写入。  - length，number类型，表示期望写入数据的长度。可选，默认缓冲区长度。  - encoding，string类型，当数据是string类型时有效，表示数据的编码方式，默认 'utf-8'。当前仅支持 'utf-8'。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | Promise对象。返回实际写入的数据长度（单位：字节）。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. let file = fs.openSync(filePath, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE);
4. let str: string = "hello, world";
5. fs.write(file.fd, str).then((writeLen: number) => {
6. console.info("write data to file succeed and size is:" + writeLen);
7. }).catch((err: BusinessError) => {
8. console.error("write data to file failed with error message: " + err.message + ", error code: " + err.code);
9. }).finally(() => {
10. fs.closeSync(file);
11. });
```

## fs.write

支持设备PhonePC/2in1TabletTVWearable

write(fd: number, buffer: ArrayBuffer | string, options?: WriteOptions, callback: AsyncCallback<number>): void

将数据写入文件，使用callback异步回调。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fd | number | 是 | 已打开的文件描述符。 |
| buffer | ArrayBuffer | string | 是 | 待写入文件的数据，可来自缓冲区或字符串。 |
| options | [WriteOptions](js-apis-file-fs.md#writeoptions11) | 否 | 支持如下选项：  - offset，number类型，表示期望写入文件的位置。可选，默认从当前位置开始写。  - length，number类型，表示期望写入数据的长度。可选，默认缓冲区长度。  - encoding，string类型，当数据是string类型时有效，表示数据的编码方式，默认 'utf-8'。当前仅支持 'utf-8'。 |
| callback | AsyncCallback<number> | 是 | 异步将数据写入完成后执行的回调函数。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. let file = fs.openSync(filePath, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE);
4. let str: string = "hello, world";
5. fs.write(file.fd, str, (err: BusinessError, writeLen: number) => {
6. if (err) {
7. console.error("write data to file failed with error message:" + err.message + ", error code: " + err.code);
8. } else {
9. console.info("write data to file succeed and size is:" + writeLen);
10. }
11. fs.closeSync(file);
12. });
```

## fs.writeSync

支持设备PhonePC/2in1TabletTVWearable

writeSync(fd: number, buffer: ArrayBuffer | string, options?: WriteOptions): number

以同步方法将数据写入文件。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fd | number | 是 | 已打开的文件描述符。 |
| buffer | ArrayBuffer | string | 是 | 待写入文件的数据，可来自缓冲区或字符串。 |
| options | [WriteOptions](js-apis-file-fs.md#writeoptions11) | 否 | 支持如下选项：  - offset，number类型，表示期望写入文件的位置。可选，默认从当前位置开始写。  - length，number类型，表示期望写入数据的长度。可选，默认缓冲区长度。  - encoding，string类型，当数据是string类型时有效，表示数据的编码方式，默认 'utf-8'。当前仅支持 'utf-8'。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 返回实际写入的数据长度（单位：字节）。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let file = fs.openSync(filePath, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE);
3. let str: string = "hello, world";
4. let writeLen = fs.writeSync(file.fd, str);
5. console.info("write data to file succeed and size is:" + writeLen);
6. fs.closeSync(file);
```

## fs.truncate

支持设备PhonePC/2in1TabletTVWearable

truncate(file: string | number, len?: number): Promise<void>

截断文件，使用promise异步回调。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| file | string | number | 是 | 文件的应用沙箱路径或已打开的文件描述符fd。 |
| len | number | 否 | 文件截断后的长度（单位：字节）。默认为0。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回值。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. let len: number = 5;
4. fs.truncate(filePath, len).then(() => {
5. console.info("truncate file succeed");
6. }).catch((err: BusinessError) => {
7. console.error("truncate file failed with error message: " + err.message + ", error code: " + err.code);
8. });
```

## fs.truncate

支持设备PhonePC/2in1TabletTVWearable

truncate(file: string | number, len?: number, callback: AsyncCallback<void>): void

截断文件，使用callback异步回调。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| file | string | number | 是 | 文件的应用沙箱路径或已打开的文件描述符fd。 |
| len | number | 否 | 文件截断后的长度，以字节为单位。默认为0。 |
| callback | AsyncCallback<void> | 是 | 回调函数，本调用无返回值。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. let len: number = 5;
4. fs.truncate(filePath, len, (err: BusinessError) => {
5. if (err) {
6. console.error("truncate failed with error message: " + err.message + ", error code: " + err.code);
7. } else {
8. console.info("truncate succeed");
9. }
10. });
```

## fs.truncateSync

支持设备PhonePC/2in1TabletTVWearable

truncateSync(file: string | number, len?: number): void

以同步方法截断文件内容。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| file | string | number | 是 | 文件的应用沙箱路径或已打开的文件描述符fd。 |
| len | number | 否 | 文件截断后的长度（单位：字节）。默认为0。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let len: number = 5;
3. fs.truncateSync(filePath, len);
```

## fs.readLines11+

支持设备PhonePC/2in1TabletTVWearable

readLines(filePath: string, options?: Options): Promise<ReaderIterator>

逐行读取文件文本内容，使用promise异步回调。只支持读取utf-8格式文件。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| filePath | string | 是 | 文件的应用沙箱路径。 |
| options | [Options](js-apis-file-fs.md#options11) | 否 | 可选项。支持以下选项：  - encoding，string类型，当数据是 string 类型时有效，表示数据的编码方式，默认 'utf-8'，仅支持 'utf-8'。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[ReaderIterator](js-apis-file-fs.md#readeriterator11)> | Promise对象。返回文件读取迭代器。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { fileIo as fs, Options } from '@kit.CoreFileKit';
3. let filePath = pathDir + "/test.txt";
4. let options: Options = {
5. encoding: 'utf-8'
6. };
7. fs.readLines(filePath, options).then((readerIterator: fs.ReaderIterator) => {
8. for (let it = readerIterator.next(); !it.done; it = readerIterator.next()) {
9. console.info("content: " + it.value);
10. }
11. }).catch((err: BusinessError) => {
12. console.error("readLines failed with error message: " + err.message + ", error code: " + err.code);
13. });
```

## fs.readLines11+

支持设备PhonePC/2in1TabletTVWearable

readLines(filePath: string, options?: Options, callback: AsyncCallback<ReaderIterator>): void

逐行读取文件文本内容，使用callback异步回调，只支持读取utf-8格式文件。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| filePath | string | 是 | 文件的应用沙箱路径。 |
| options | [Options](js-apis-file-fs.md#options11) | 否 | 可选项。支持以下选项：  - encoding，string类型，当数据是 string 类型时有效，表示数据的编码方式，默认 'utf-8'，仅支持 'utf-8'。 |
| callback | AsyncCallback<[ReaderIterator](js-apis-file-fs.md#readeriterator11)> | 是 | 逐行读取文件文本内容回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { fileIo as fs, Options } from '@kit.CoreFileKit';
3. let filePath = pathDir + "/test.txt";
4. let options: Options = {
5. encoding: 'utf-8'
6. };
7. fs.readLines(filePath, options, (err: BusinessError, readerIterator: fs.ReaderIterator) => {
8. if (err) {
9. console.error("readLines failed with error message: " + err.message + ", error code: " + err.code);
10. } else {
11. for (let it = readerIterator.next(); !it.done; it = readerIterator.next()) {
12. console.info("content: " + it.value);
13. }
14. }
15. });
```

## fs.readLinesSync11+

支持设备PhonePC/2in1TabletTVWearable

readLinesSync(filePath: string, options?: Options): ReaderIterator

以同步方式逐行读取文件的文本内容。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| filePath | string | 是 | 文件的应用沙箱路径。 |
| options | [Options](js-apis-file-fs.md#options11) | 否 | 可选项。支持以下选项：  - encoding，string类型，当数据是 string 类型时有效，表示数据的编码方式，默认 'utf-8'，仅支持 'utf-8'。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [ReaderIterator](js-apis-file-fs.md#readeriterator11) | 返回文件读取迭代器。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { fileIo as fs, Options } from '@kit.CoreFileKit';
2. let filePath = pathDir + "/test.txt";
3. let options: Options = {
4. encoding: 'utf-8'
5. };
6. let readerIterator = fs.readLinesSync(filePath, options);
7. for (let it = readerIterator.next(); !it.done; it = readerIterator.next()) {
8. console.info("content: " + it.value);
9. }
```

## ReaderIterator11+

支持设备PhonePC/2in1TabletTVWearable

文件读取迭代器。在调用ReaderIterator的方法前，需要先通过readLines方法（同步或异步）来构建一个ReaderIterator实例。

### next11+

支持设备PhonePC/2in1TabletTVWearable

next(): ReaderIteratorResult

获取迭代器下一项内容。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [ReaderIteratorResult](js-apis-file-fs.md#readeriteratorresult11) | 文件读取迭代器返回结果。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

说明

如果ReaderIterator读取的当前行的编码方式不是'utf-8'，接口返回错误码13900037。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { fileIo as fs, Options } from '@kit.CoreFileKit';
3. let filePath = pathDir + "/test.txt";
4. let options: Options = {
5. encoding: 'utf-8'
6. };
7. fs.readLines(filePath, options).then((readerIterator: fs.ReaderIterator) => {
8. for (let it = readerIterator.next(); !it.done; it = readerIterator.next()) {
9. console.info("content: " + it.value);
10. }
11. }).catch((err: BusinessError) => {
12. console.error("readLines failed with error message: " + err.message + ", error code: " + err.code);
13. });
```

## ReaderIteratorResult11+

支持设备PhonePC/2in1TabletTVWearable

文件读取迭代器返回结果，支持ReaderIterator接口使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| done | boolean | 迭代器是否已完成迭代。true：已完成迭代；false：未完成迭代。 |
| value | string | 逐行读取的文件文本内容。 |

## fs.readText

支持设备PhonePC/2in1TabletTVWearable

readText(filePath: string, options?: ReadTextOptions): Promise<string>

基于文本方式读取文件（即直接读取文件的文本内容），使用promise异步回调。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| filePath | string | 是 | 文件的应用沙箱路径。 |
| options | [ReadTextOptions](js-apis-file-fs.md#readtextoptions11) | 否 | 支持如下选项：  - offset，number类型，表示期望读取文件的位置。可选，默认从当前位置开始读取。  - length，number类型，表示期望读取数据的长度。可选，默认文件长度。  - encoding，string类型，当数据是 string 类型时有效，表示数据的编码方式，默认 'utf-8'，仅支持 'utf-8'。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<string> | Promise对象。返回读取文件的内容。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. fs.readText(filePath).then((str: string) => {
4. console.info("readText succeed:" + str);
5. }).catch((err: BusinessError) => {
6. console.error("readText failed with error message: " + err.message + ", error code: " + err.code);
7. });
```

## fs.readText

支持设备PhonePC/2in1TabletTVWearable

readText(filePath: string, options?: ReadTextOptions, callback: AsyncCallback<string>): void

基于文本方式读取文件内容，使用callback异步回调。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| filePath | string | 是 | 文件的应用沙箱路径。 |
| options | [ReadTextOptions](js-apis-file-fs.md#readtextoptions11) | 否 | 支持如下选项：  - offset，number类型，表示期望读取文件的位置。可选，默认从当前位置开始读取。  - length，number类型，表示期望读取数据的长度。可选，默认文件长度。  - encoding，string类型，表示数据的编码方式，默认 'utf-8'，仅支持 'utf-8'。 |
| callback | AsyncCallback<string> | 是 | 回调函数，返回读取文件的内容。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { fileIo as fs, ReadTextOptions } from '@kit.CoreFileKit';
3. let filePath = pathDir + "/test.txt";
4. let stat = fs.statSync(filePath);
5. let readTextOption: ReadTextOptions = {
6. offset: 1,
7. length: stat.size,
8. encoding: 'utf-8'
9. };
10. fs.readText(filePath, readTextOption, (err: BusinessError, str: string) => {
11. if (err) {
12. console.error("readText failed with error message: " + err.message + ", error code: " + err.code);
13. } else {
14. console.info("readText succeed:" + str);
15. }
16. });
```

## fs.readTextSync

支持设备PhonePC/2in1TabletTVWearable

readTextSync(filePath: string, options?: ReadTextOptions): string

以同步方法基于文本方式读取文件（即直接读取文件的文本内容）。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| filePath | string | 是 | 文件的应用沙箱路径。 |
| options | [ReadTextOptions](js-apis-file-fs.md#readtextoptions11) | 否 | 支持如下选项：  - offset，number类型，表示期望读取文件的位置。可选，默认从当前位置开始读取。  - length，number类型，表示期望读取数据的长度。可选，默认文件长度。  - encoding，string类型，当数据是 string 类型时有效，表示数据的编码方式，默认 'utf-8'，仅支持 'utf-8'。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 返回读取文件的内容。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { fileIo as fs, ReadTextOptions } from '@kit.CoreFileKit';
2. let filePath = pathDir + "/test.txt";
3. let readTextOptions: ReadTextOptions = {
4. offset: 1,
5. length: 0,
6. encoding: 'utf-8'
7. };
8. let stat = fs.statSync(filePath);
9. readTextOptions.length = stat.size;
10. let str = fs.readTextSync(filePath, readTextOptions);
11. console.info("readText succeed:" + str);
```

## fs.lstat

支持设备PhonePC/2in1TabletTVWearable

lstat(path: string): Promise<Stat>

获取链接文件信息，使用promise异步回调。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件的应用沙箱路径。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[Stat](js-apis-file-fs.md#stat)> | Promise对象。返回Stat对象，表示文件的具体信息，详情见Stat。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/linkToFile";
3. fs.lstat(filePath).then((stat: fs.Stat) => {
4. console.info("lstat succeed, the size of file is " + stat.size);
5. }).catch((err: BusinessError) => {
6. console.error("lstat failed with error message: " + err.message + ", error code: " + err.code);
7. });
```

## fs.lstat

支持设备PhonePC/2in1TabletTVWearable

lstat(path: string, callback: AsyncCallback<Stat>): void

获取链接文件信息，使用callback异步回调。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件的应用沙箱路径。 |
| callback | AsyncCallback<[Stat](js-apis-file-fs.md#stat)> | 是 | 异步获取文件具体信息之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/linkToFile";
3. fs.lstat(filePath, (err: BusinessError, stat: fs.Stat) => {
4. if (err) {
5. console.error("lstat failed with error message: " + err.message + ", error code: " + err.code);
6. } else {
7. console.info("lstat succeed, the size of file is " + stat.size);
8. }
9. });
```

## fs.lstatSync

支持设备PhonePC/2in1TabletTVWearable

lstatSync(path: string): Stat

以同步方法获取链接文件信息。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件的应用沙箱路径。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Stat](js-apis-file-fs.md#stat) | 表示文件的具体信息。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/linkToFile";
2. let fileStat = fs.lstatSync(filePath);
3. console.info("lstat succeed, the size of file is " + fileStat.size);
```

## fs.rename

支持设备PhonePC/2in1TabletTVWearable

rename(oldPath: string, newPath: string): Promise<void>

重命名文件或目录，使用promise异步回调。

说明

该接口不支持在分布式文件路径下操作。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| oldPath | string | 是 | 文件的应用沙箱原路径。 |
| newPath | string | 是 | 文件的应用沙箱新路径。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回值。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let srcFile = pathDir + "/test.txt";
3. let dstFile = pathDir + "/new.txt";
4. fs.rename(srcFile, dstFile).then(() => {
5. console.info("rename succeed");
6. }).catch((err: BusinessError) => {
7. console.error("rename failed with error message: " + err.message + ", error code: " + err.code);
8. });
```

## fs.rename

支持设备PhonePC/2in1TabletTVWearable

rename(oldPath: string, newPath: string, callback: AsyncCallback<void>): void

重命名文件或目录，使用callback异步回调。

说明

该接口不支持在分布式文件路径下操作。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| oldPath | string | 是 | 文件的应用沙箱原路径。 |
| newPath | string | 是 | 文件的应用沙箱新路径。 |
| callback | AsyncCallback<void> | 是 | 异步重命名文件之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let srcFile = pathDir + "/test.txt";
3. let dstFile = pathDir + "/new.txt";
4. fs.rename(srcFile, dstFile, (err: BusinessError) => {
5. if (err) {
6. console.error("rename failed with error message: " + err.message + ", error code: " + err.code);
7. } else {
8. console.info("rename succeed");
9. }
10. });
```

## fs.renameSync

支持设备PhonePC/2in1TabletTVWearable

renameSync(oldPath: string, newPath: string): void

以同步方法重命名文件或目录。

说明

该接口不支持在分布式文件路径下操作。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| oldPath | string | 是 | 文件的应用沙箱原路径。 |
| newPath | string | 是 | 文件的应用沙箱新路径。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let srcFile = pathDir + "/test.txt";
2. let dstFile = pathDir + "/new.txt";
3. fs.renameSync(srcFile, dstFile);
```

## fs.fsync

支持设备PhonePC/2in1TabletTVWearable

fsync(fd: number): Promise<void>

将文件系统缓存数据写入磁盘，使用promise异步回调。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fd | number | 是 | 已打开的文件描述符。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回值。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. let file = fs.openSync(filePath);
4. fs.fsync(file.fd).then(() => {
5. console.info("sync data succeed");
6. }).catch((err: BusinessError) => {
7. console.error("sync data failed with error message: " + err.message + ", error code: " + err.code);
8. }).finally(() => {
9. fs.closeSync(file);
10. });
```

## fs.fsync

支持设备PhonePC/2in1TabletTVWearable

fsync(fd: number, callback: AsyncCallback<void>): void

将文件系统缓存数据写入磁盘，使用callback异步回调。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fd | number | 是 | 已打开的文件描述符。 |
| callback | AsyncCallback<void> | 是 | 异步将文件数据同步之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. let file = fs.openSync(filePath);
4. fs.fsync(file.fd, (err: BusinessError) => {
5. if (err) {
6. console.error("fsync failed with error message: " + err.message + ", error code: " + err.code);
7. } else {
8. console.info("fsync succeed");
9. }
10. fs.closeSync(file);
11. });
```

## fs.fsyncSync

支持设备PhonePC/2in1TabletTVWearable

fsyncSync(fd: number): void

以同步方法将文件系统缓存数据写入磁盘。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fd | number | 是 | 已打开的文件描述符。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let file = fs.openSync(filePath);
3. fs.fsyncSync(file.fd);
4. fs.closeSync(file);
```

## fs.fdatasync

支持设备PhonePC/2in1TabletTVWearable

fdatasync(fd: number): Promise<void>

实现文件内容数据同步，使用promise异步回调。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fd | number | 是 | 已打开的文件描述符。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回值。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. let file = fs.openSync(filePath);
4. fs.fdatasync(file.fd).then(() => {
5. console.info("sync data succeed");
6. }).catch((err: BusinessError) => {
7. console.error("sync data failed with error message: " + err.message + ", error code: " + err.code);
8. }).finally(() => {
9. fs.closeSync(file);
10. });
```

## fs.fdatasync

支持设备PhonePC/2in1TabletTVWearable

fdatasync(fd: number, callback: AsyncCallback<void>): void

实现文件内容数据同步，使用callback异步回调。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fd | number | 是 | 已打开的文件描述符。 |
| callback | AsyncCallback<void> | 是 | 异步将文件内容数据同步之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. let file = fs.openSync(filePath);
4. fs.fdatasync(file.fd, (err: BusinessError) => {
5. if (err) {
6. console.error("fdatasync failed with error message: " + err.message + ", error code: " + err.code);
7. } else {
8. console.info("fdatasync succeed");
9. }
10. fs.closeSync(file);
11. });
```

## fs.fdatasyncSync

支持设备PhonePC/2in1TabletTVWearable

fdatasyncSync(fd: number): void

以同步方法实现文件内容的数据同步。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fd | number | 是 | 已打开的文件描述符。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let file = fs.openSync(filePath);
3. fs.fdatasyncSync(file.fd);
4. fs.closeSync(file);
```

## fs.symlink

支持设备PhonePC/2in1TabletTVWearable

symlink(target: string, srcPath: string): Promise<void>

基于文件路径创建符号链接，使用promise异步回调。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| target | string | 是 | 要链接的目标文件的应用沙箱路径。 |
| srcPath | string | 是 | 符号链接文件的应用沙箱路径。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回值。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let srcFile = pathDir + "/test.txt";
3. let dstFile = pathDir + "/test";
4. fs.symlink(srcFile, dstFile).then(() => {
5. console.info("symlink succeed");
6. }).catch((err: BusinessError) => {
7. console.error("symlink failed with error message: " + err.message + ", error code: " + err.code);
8. });
```

## fs.symlink

支持设备PhonePC/2in1TabletTVWearable

symlink(target: string, srcPath: string, callback: AsyncCallback<void>): void

基于文件路径创建符号链接，使用callback异步回调。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| target | string | 是 | 要链接的目标文件的应用沙箱路径。 |
| srcPath | string | 是 | 符号链接文件的应用沙箱路径。 |
| callback | AsyncCallback<void> | 是 | 异步创建符号链接信息之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let srcFile = pathDir + "/test.txt";
3. let dstFile = pathDir + "/test";
4. fs.symlink(srcFile, dstFile, (err: BusinessError) => {
5. if (err) {
6. console.error("symlink failed with error message: " + err.message + ", error code: " + err.code);
7. } else {
8. console.info("symlink succeed");
9. }
10. });
```

## fs.symlinkSync

支持设备PhonePC/2in1TabletTVWearable

symlinkSync(target: string, srcPath: string): void

以同步的方法基于文件路径创建符号链接。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| target | string | 是 | 要链接的目标文件的应用沙箱路径。 |
| srcPath | string | 是 | 符号链接文件的应用沙箱路径。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let srcFile = pathDir + "/test.txt";
2. let dstFile = pathDir + "/test";
3. fs.symlinkSync(srcFile, dstFile);
```

## fs.listFile

支持设备PhonePC/2in1TabletTVWearable

listFile(path: string, options?: ListFileOptions): Promise<string[]>

默认列出当前目录下所有文件名和目录名。支持过滤。使用promise异步回调。

可通过配置options中recursion参数实现递归列出所有文件的相对路径，相对路径以“/”开头。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 目录的应用沙箱路径。 |
| options | [ListFileOptions](js-apis-file-fs.md#listfileoptions11) | 否 | 文件过滤选项。默认不进行过滤。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<string[]> | Promise对象。返回文件名数组。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { fileIo as fs, Filter, ListFileOptions } from '@kit.CoreFileKit';
3. let listFileOption: ListFileOptions = {
4. recursion: false,
5. listNum: 0,
6. filter: {
7. suffix: [".png", ".jpg", ".jpeg"],
8. displayName: ["*abc", "efg*"],
9. fileSizeOver: 1024
10. }
11. }
12. fs.listFile(pathDir, listFileOption).then((filenames: Array<string>) => {
13. console.info("listFile succeed");
14. for (let i = 0; i < filenames.length; i++) {
15. console.info("fileName: %s", filenames[i]);
16. }
17. }).catch((err: BusinessError) => {
18. console.error("list file failed with error message: " + err.message + ", error code: " + err.code);
19. });
```

## fs.listFile

支持设备PhonePC/2in1TabletTVWearable

listFile(path: string, options?: ListFileOptions, callback: AsyncCallback<string[]>): void

默认列出当前目录下所有文件名和目录名。支持过滤。使用callback异步回调。

可通过配置options中recursion参数实现递归列出所有文件的相对路径，相对路径以“/”开头。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 目录的应用沙箱路径。 |
| options | [ListFileOptions](js-apis-file-fs.md#listfileoptions11) | 否 | 文件过滤选项。默认不进行过滤。 |
| callback | AsyncCallback<string[]> | 是 | 异步列出文件名数组之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { fileIo as fs, Filter, ListFileOptions } from '@kit.CoreFileKit';
3. let listFileOption: ListFileOptions = {
4. recursion: false,
5. listNum: 0,
6. filter: {
7. suffix: [".png", ".jpg", ".jpeg"],
8. displayName: ["*abc", "efg*"],
9. fileSizeOver: 1024
10. }
11. };
12. fs.listFile(pathDir, listFileOption, (err: BusinessError, filenames: Array<string>) => {
13. if (err) {
14. console.error("list file failed with error message: " + err.message + ", error code: " + err.code);
15. } else {
16. console.info("listFile succeed");
17. for (let i = 0; i < filenames.length; i++) {
18. console.info("filename: %s", filenames[i]);
19. }
20. }
21. });
```

## fs.listFileSync

支持设备PhonePC/2in1TabletTVWearable

listFileSync(path: string, options?: ListFileOptions): string[]

默认以同步方式列出当前目录下所有文件名和目录名。支持过滤。

可通过配置options中recursion参数实现递归列出所有文件的相对路径，相对路径以“/”开头。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 目录的应用沙箱路径。 |
| options | [ListFileOptions](js-apis-file-fs.md#listfileoptions11) | 否 | 文件过滤选项。默认不进行过滤。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string[] | 返回文件名数组。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { fileIo as fs, Filter, ListFileOptions} from '@kit.CoreFileKit';
2. let listFileOption: ListFileOptions = {
3. recursion: false,
4. listNum: 0,
5. filter: {
6. suffix: [".png", ".jpg", ".jpeg"],
7. displayName: ["*abc", "efg*"],
8. fileSizeOver: 1024
9. }
10. };
11. let filenames = fs.listFileSync(pathDir, listFileOption);
12. console.info("listFile succeed");
13. for (let i = 0; i < filenames.length; i++) {
14. console.info("filename: %s", filenames[i]);
15. }
```

## fs.lseek11+

支持设备PhonePC/2in1TabletTVWearable

lseek(fd: number, offset: number, whence?: WhenceType): number

调整文件偏移指针位置。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fd | number | 是 | 文件描述符。 |
| offset | number | 是 | 相对偏移位置，单位为字节。 |
| whence | [WhenceType](js-apis-file-fs.md#whencetype11) | 否 | 偏移指针相对位置类型。不指定则默认为文件起始位置处。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 当前文件偏移指针位置（相对于文件头的偏移量，单位为字节）。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let file = fs.openSync(filePath, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE);
3. console.info('The current offset is at ' + fs.lseek(file.fd, 5, fs.WhenceType.SEEK_SET));
4. fs.closeSync(file);
```

## fs.moveDir10+

支持设备PhonePC/2in1TabletTVWearable

moveDir(src: string, dest: string, mode?: number): Promise<void>

移动源目录至目标路径下，使用promise异步回调。

说明

该接口不支持在分布式文件路径下操作。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| src | string | 是 | 源目录的应用沙箱路径。 |
| dest | string | 是 | 目标目录的应用沙箱路径。 |
| mode | number | 否 | 移动模式，默认值为0。  - mode为0，目录级别抛异常。若目标目录下存在与源目录名冲突的非空目录，则抛出异常。  - mode为1，文件级别抛异常。目标目录下存在与源目录名冲突的目录，若冲突目录下存在同名文件，则抛出异常。源目录下未冲突的文件全部移动至目标目录下，目标目录下未冲突文件将继续保留，且冲突文件信息将在抛出异常的data属性中以Array<[ConflictFiles](js-apis-file-fs.md#conflictfiles10)>形式提供。  - mode为2，文件级别强制覆盖。目标目录下存在与源目录名冲突的目录，若冲突目录下存在同名文件，则强制覆盖冲突目录下所有同名文件，未冲突文件将继续保留。  - mode为3，目录级别强制覆盖。移动源目录至目标目录下，目标目录下移动的目录内容与源目录完全一致。若目标目录下存在与源目录名冲突的目录，该目录下的所有原始文件将被删除。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回值。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let srcPath = pathDir + "/srcDir";
3. let destPath = pathDir + "/destDir";
4. fs.moveDir(srcPath, destPath, 1).then(() => {
5. console.info("move directory succeed");
6. }).catch((err: BusinessError) => {
7. console.error("move directory failed with error message: " + err.message + ", error code: " + err.code);
8. });
```

## fs.moveDir10+

支持设备PhonePC/2in1TabletTVWearable

moveDir(src: string, dest: string, mode: number, callback: AsyncCallback<void, Array<ConflictFiles>>): void

移动源目录至目标路径下，支持设置移动模式。使用callback异步回调。

说明

该接口不支持在分布式文件路径下操作。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| src | string | 是 | 源目录的应用沙箱路径。 |
| dest | string | 是 | 目标目录的应用沙箱路径。 |
| mode | number | 是 | 移动模式，默认值为0。  - mode为0，目录级别抛异常。若目标目录下存在与源目录名冲突的目录，则抛出异常。  - mode为1，文件级别抛异常。目标目录下存在与源目录名冲突的目录，若冲突目录下存在同名文件，则抛出异常。源目录下未冲突的文件全部移动至目标目录下，目标目录下未冲突文件将继续保留，且冲突文件信息将在抛出异常的data属性中以Array<[ConflictFiles](js-apis-file-fs.md#conflictfiles10)>形式提供。  - mode为2，文件级别强制覆盖。目标目录下存在与源目录名冲突的目录，若冲突目录下存在同名文件，则强制覆盖冲突目录下所有同名文件，未冲突文件将继续保留。  - mode为3，目录级别强制覆盖。移动源目录至目标目录下，目标目录下移动的目录内容与源目录完全一致。若目标目录下存在与源目录名冲突的目录，该目录下所有原始文件将被删除。 |
| callback | AsyncCallback<void, Array<[ConflictFiles](js-apis-file-fs.md#conflictfiles10)>> | 是 | 异步移动目录之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { fileIo as fs, ConflictFiles } from '@kit.CoreFileKit';
3. let srcPath = pathDir + "/srcDir";
4. let destPath = pathDir + "/destDir";
5. fs.moveDir(srcPath, destPath, 1, (err: BusinessError<Array<ConflictFiles>>) => {
6. if (err && err.code == 13900015 && err.data?.length !== undefined) {
7. for (let i = 0; i < err.data.length; i++) {
8. console.error("move directory failed with conflicting files: " + err.data[i].srcFile + " " + err.data[i].destFile);
9. }
10. } else if (err) {
11. console.error("move directory failed with error message: " + err.message + ", error code: " + err.code);
12. } else {
13. console.info("move directory succeed");
14. }
15. });
```

## fs.moveDir10+

支持设备PhonePC/2in1TabletTVWearable

moveDir(src: string, dest: string, callback: AsyncCallback<void, Array<ConflictFiles>>): void

移动源目录至目标路径下。使用callback异步回调。

移动模式为目录级别抛异常。当目标目录下存在与源目录名冲突的目录，则抛出异常。

说明

该接口不支持在分布式文件路径下操作。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| src | string | 是 | 源目录的应用沙箱路径。 |
| dest | string | 是 | 目标目录的应用沙箱路径。 |
| callback | AsyncCallback<void, Array<[ConflictFiles](js-apis-file-fs.md#conflictfiles10)>> | 是 | 异步移动目录之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { fileIo as fs, ConflictFiles } from '@kit.CoreFileKit';
3. let srcPath = pathDir + "/srcDir";
4. let destPath = pathDir + "/destDir";
5. fs.moveDir(srcPath, destPath, (err: BusinessError<Array<ConflictFiles>>) => {
6. if (err && err.code == 13900015 && err.data?.length !== undefined) {
7. for (let i = 0; i < err.data.length; i++) {
8. console.error("move directory failed with conflicting files: " + err.data[i].srcFile + " " + err.data[i].destFile);
9. }
10. } else if (err) {
11. console.error("move directory failed with error message: " + err.message + ", error code: " + err.code);
12. } else {
13. console.info("move directory succeed");
14. }
15. });
```

## fs.moveDirSync10+

支持设备PhonePC/2in1TabletTVWearable

moveDirSync(src: string, dest: string, mode?: number): void

以同步方法移动源目录至目标路径下。

说明

该接口不支持在分布式文件路径下操作。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| src | string | 是 | 源目录的应用沙箱路径。 |
| dest | string | 是 | 目标目录的应用沙箱路径。 |
| mode | number | 否 | 移动模式，默认值为0。  - mode为0，目录级别抛异常。若目标目录下存在与源目录名冲突的目录，则抛出异常。  - mode为1，文件级别抛异常。目标目录下存在与源目录名冲突的目录，若冲突目录下存在同名文件，则抛出异常。源目录下未冲突的文件全部移动至目标目录下，目标目录下未冲突文件将继续保留，且冲突文件信息将在抛出异常的data属性中以Array<[ConflictFiles](js-apis-file-fs.md#conflictfiles10)>形式提供。  - mode为2，文件级别强制覆盖。目标目录下存在与源目录名冲突的目录，若冲突目录下存在同名文件，则强制覆盖冲突目录下所有同名文件，未冲突文件将继续保留。  - mode为3，目录级别强制覆盖。移动源目录至目标目录下，目标目录下移动的目录内容与源目录完全一致。若目标目录下存在与源目录名冲突的目录，该目录下所有原始文件将被删除。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { fileIo as fs, ConflictFiles } from '@kit.CoreFileKit';
3. let srcPath = pathDir + "/srcDir";
4. let destPath = pathDir + "/destDir";
5. try {
6. fs.moveDirSync(srcPath, destPath, 1);
7. console.info("move directory succeed");
8. } catch (error) {
9. let err: BusinessError<Array<ConflictFiles>> = error as BusinessError<Array<ConflictFiles>>;
10. if (err.code == 13900015 && err.data?.length !== undefined) {
11. for (let i = 0; i < err.data.length; i++) {
12. console.error("move directory failed with conflicting files: " + err.data[i].srcFile + " " + err.data[i].destFile);
13. }
14. } else {
15. console.error("move directory failed with error message: " + err.message + ", error code: " + err.code);
16. }
17. }
```

## fs.moveFile

支持设备PhonePC/2in1TabletTVWearable

moveFile(src: string, dest: string, mode?: number): Promise<void>

移动文件，使用promise异步回调。

说明

该接口不支持在分布式文件路径下操作。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| src | string | 是 | 源文件的应用沙箱路径。 |
| dest | string | 是 | 目标文件的应用沙箱路径。 |
| mode | number | 否 | 移动模式。若mode为0，移动位置存在同名文件时，强制移动覆盖。若mode为1，移动位置存在同名文件时，抛出异常。默认为0。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回值。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let srcPath = pathDir + "/source.txt";
3. let destPath = pathDir + "/dest.txt";
4. fs.moveFile(srcPath, destPath, 0).then(() => {
5. console.info("move file succeed");
6. }).catch((err: BusinessError) => {
7. console.error("move file failed with error message: " + err.message + ", error code: " + err.code);
8. });
```

## fs.moveFile

支持设备PhonePC/2in1TabletTVWearable

moveFile(src: string, dest: string, mode: number, callback: AsyncCallback<void>): void

移动文件，支持设置移动模式。使用callback异步回调。

说明

该接口不支持在分布式文件路径下操作。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| src | string | 是 | 源文件的应用沙箱路径。 |
| dest | string | 是 | 目标文件的应用沙箱路径。 |
| mode | number | 是 | 移动模式。若mode为0，移动位置存在同名文件时，强制移动覆盖。若mode为1，移动位置存在同名文件时，抛出异常。默认为0。 |
| callback | AsyncCallback<void> | 是 | 异步移动文件之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let srcPath = pathDir + "/source.txt";
3. let destPath = pathDir + "/dest.txt";
4. fs.moveFile(srcPath, destPath, 0, (err: BusinessError) => {
5. if (err) {
6. console.error("move file failed with error message: " + err.message + ", error code: " + err.code);
7. } else {
8. console.info("move file succeed");
9. }
10. });
```

## fs.moveFile

支持设备PhonePC/2in1TabletTVWearable

moveFile(src: string, dest: string, callback: AsyncCallback<void>): void

移动文件。如果移动位置存在同名文件，将强制覆盖。使用callback异步回调。

说明

该接口不支持在分布式文件路径下操作。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| src | string | 是 | 源文件的应用沙箱路径。 |
| dest | string | 是 | 目标文件的应用沙箱路径。 |
| callback | AsyncCallback<void> | 是 | 异步移动文件之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let srcPath = pathDir + "/source.txt";
3. let destPath = pathDir + "/dest.txt";
4. fs.moveFile(srcPath, destPath, (err: BusinessError) => {
5. if (err) {
6. console.error("move file failed with error message: " + err.message + ", error code: " + err.code);
7. } else {
8. console.info("move file succeed");
9. }
10. });
```

## fs.moveFileSync

支持设备PhonePC/2in1TabletTVWearable

moveFileSync(src: string, dest: string, mode?: number): void

以同步方式移动文件。

说明

该接口不支持在分布式文件路径下操作。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| src | string | 是 | 源文件的应用沙箱路径。 |
| dest | string | 是 | 目标文件的应用沙箱路径。 |
| mode | number | 否 | 移动模式。若mode为0，移动位置存在同名文件时，强制移动覆盖。若mode为1，移动位置存在同名文件时，抛出异常。默认为0。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let srcPath = pathDir + "/source.txt";
2. let destPath = pathDir + "/dest.txt";
3. fs.moveFileSync(srcPath, destPath, 0);
4. console.info("move file succeed");
```

## fs.mkdtemp

支持设备PhonePC/2in1TabletTVWearable

mkdtemp(prefix: string): Promise<string>

创建临时目录，使用promise异步回调。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| prefix | string | 是 | 指定目录路径，命名时需要以"XXXXXX"作为结尾。路径末尾的"XXXXXX"字符串将被替换为随机字符，以创建唯一的目录名。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<string> | Promise对象。返回生成的唯一目录路径。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. fs.mkdtemp(pathDir + "/XXXXXX").then((dir: string) => {
3. console.info("mkdtemp succeed:" + dir);
4. }).catch((err: BusinessError) => {
5. console.error("mkdtemp failed with error message: " + err.message + ", error code: " + err.code);
6. });
```

## fs.mkdtemp

支持设备PhonePC/2in1TabletTVWearable

mkdtemp(prefix: string, callback: AsyncCallback<string>): void

创建临时目录，使用callback异步回调。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| prefix | string | 是 | 指定目录路径，命名时需要以"XXXXXX"作为结尾。路径末尾的"XXXXXX"字符串将被替换为随机字符，以创建唯一的目录名。 |
| callback | AsyncCallback<string> | 是 | 异步创建临时目录之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. fs.mkdtemp(pathDir + "/XXXXXX", (err: BusinessError, res: string) => {
3. if (err) {
4. console.error("mkdtemp failed with error message: " + err.message + ", error code: " + err.code);
5. } else {
6. console.info("mkdtemp succeed");
7. }
8. });
```

## fs.mkdtempSync

支持设备PhonePC/2in1TabletTVWearable

mkdtempSync(prefix: string): string

以同步的方法创建临时目录。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| prefix | string | 是 | 指定目录路径，命名时需要以"XXXXXX"作为结尾。路径末尾的"XXXXXX"字符串将被替换为随机字符，以创建唯一的目录名。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 产生的唯一目录路径。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let res = fs.mkdtempSync(pathDir + "/XXXXXX");
```

## fs.utimes11+

支持设备PhonePC/2in1TabletTVWearable

utimes(path: string, mtime: number): void

更改文件上次修改该文件的时间。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件的应用沙箱路径。 |
| mtime | number | 是 | 待更新的时间戳。自1970年1月1日起至目标时间的毫秒数。仅支持更改上次修改该文件的时间属性。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let file = fs.openSync(filePath, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE);
3. fs.writeSync(file.fd, 'test data');
4. fs.closeSync(file);
5. fs.utimes(filePath, new Date().getTime());
```

## fs.createRandomAccessFile10+

支持设备PhonePC/2in1TabletTVWearable

createRandomAccessFile(file: string | File, mode?: number): Promise<RandomAccessFile>

基于文件路径或文件对象创建RandomAccessFile对象，使用promise异步回调。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| file | string | [File](js-apis-file-fs.md#file) | 是 | 文件的应用沙箱路径或已打开的File对象。 |
| mode | number | 否 | 创建文件RandomAccessFile对象的[选项](js-apis-file-fs.md#openmode)，仅当传入文件沙箱路径时生效，必须指定如下选项中的一个，默认以只读方式创建：  - OpenMode.READ_ONLY(0o0)：只读创建。  - OpenMode.WRITE_ONLY(0o1)：只写创建。  - OpenMode.READ_WRITE(0o2)：读写创建。  给定如下功能选项，以按位或的方式追加，默认不给定任何额外选项：  - OpenMode.CREATE(0o100)：若文件不存在，则创建文件。  - OpenMode.TRUNC(0o1000)：如果RandomAccessFile对象存在且对应文件具有写权限，则将其长度裁剪为零。  - OpenMode.APPEND(0o2000)：以追加方式打开，后续写将追加到RandomAccessFile对象末尾。  - OpenMode.NONBLOCK(0o4000)：如果path指向FIFO、块特殊文件或字符特殊文件，则本次打开及后续 IO 进行非阻塞操作。  - OpenMode.DIR(0o200000)：如果path未指向目录，则出错。不允许附加写权限。  - OpenMode.NOFOLLOW(0o400000)：如果path指向符号链接，则出错。  - OpenMode.SYNC(0o4010000)：以同步IO的方式创建RandomAccessFile对象。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[RandomAccessFile](js-apis-file-fs.md#randomaccessfile10)> | Promise对象。返回RandomAccessFile对象的结果。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. let file = fs.openSync(filePath, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE);
4. fs.createRandomAccessFile(file).then((randomAccessFile: fs.RandomAccessFile) => {
5. console.info("randomAccessFile fd: " + randomAccessFile.fd);
6. randomAccessFile.close();
7. }).catch((err: BusinessError) => {
8. console.error("create randomAccessFile failed with error message: " + err.message + ", error code: " + err.code);
9. }).finally(() => {
10. fs.closeSync(file);
11. });
```

## fs.createRandomAccessFile10+

支持设备PhonePC/2in1TabletTVWearable

createRandomAccessFile(file: string | File, callback: AsyncCallback<RandomAccessFile>): void

基于文件路径或文件对象，以只读方式创建RandomAccessFile对象，使用callback异步回调。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| file | string | [File](js-apis-file-fs.md#file) | 是 | 文件的应用沙箱路径或已打开的File对象。 |
| callback | AsyncCallback<[RandomAccessFile](js-apis-file-fs.md#randomaccessfile10)> | 是 | 异步创建RandomAccessFile对象之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. let file = fs.openSync(filePath, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE);
4. fs.createRandomAccessFile(file, (err: BusinessError, randomAccessFile: fs.RandomAccessFile) => {
5. if (err) {
6. console.error("create randomAccessFile failed with error message: " + err.message + ", error code: " + err.code);
7. } else {
8. console.info("randomAccessFile fd: " + randomAccessFile.fd);
9. randomAccessFile.close();
10. }
11. fs.closeSync(file);
12. });
```

## fs.createRandomAccessFile10+

支持设备PhonePC/2in1TabletTVWearable

createRandomAccessFile(file: string | File, mode: number, callback: AsyncCallback<RandomAccessFile>): void

基于文件路径或文件对象创建RandomAccessFile对象，使用callback异步回调。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| file | string | [File](js-apis-file-fs.md#file) | 是 | 文件的应用沙箱路径或已打开的File对象。 |
| mode | number | 是 | 创建文件RandomAccessFile对象的[选项](js-apis-file-fs.md#openmode)，仅当传入文件沙箱路径时生效，必须指定如下选项中的一个，默认以只读方式创建：  - OpenMode.READ_ONLY(0o0)：只读创建。  - OpenMode.WRITE_ONLY(0o1)：只写创建。  - OpenMode.READ_WRITE(0o2)：读写创建。  给定如下功能选项，以按位或的方式追加，默认不给定任何额外选项：  - OpenMode.CREATE(0o100)：若文件不存在，则创建文件。  - OpenMode.TRUNC(0o1000)：如果RandomAccessFile对象存在且对应文件具有写权限，则将其长度裁剪为零。  - OpenMode.APPEND(0o2000)：以追加方式打开，后续写将追加到RandomAccessFile对象末尾。  - OpenMode.NONBLOCK(0o4000)：如果path指向FIFO、块特殊文件或字符特殊文件，则本次打开及后续 IO 进行非阻塞操作。  - OpenMode.DIR(0o200000)：如果path不指向目录，则出错。不允许附加写权限。  - OpenMode.NOFOLLOW(0o400000)：如果path指向符号链接，则出错。  - OpenMode.SYNC(0o4010000)：以同步IO的方式创建RandomAccessFile对象。 |
| callback | AsyncCallback<[RandomAccessFile](js-apis-file-fs.md#randomaccessfile10)> | 是 | 异步创建RandomAccessFile对象之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. let file = fs.openSync(filePath, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE);
4. fs.createRandomAccessFile(file, fs.OpenMode.READ_ONLY, (err: BusinessError, randomAccessFile: fs.RandomAccessFile) => {
5. if (err) {
6. console.error("create randomAccessFile failed with error message: " + err.message + ", error code: " + err.code);
7. } else {
8. console.info("randomAccessFile fd: " + randomAccessFile.fd);
9. randomAccessFile.close();
10. }
11. fs.closeSync(file);
12. });
```

## fs.createRandomAccessFile12+

支持设备PhonePC/2in1TabletTVWearable

createRandomAccessFile(file: string | File, mode?: number, options?: RandomAccessFileOptions): Promise<RandomAccessFile>

基于文件路径或文件对象创建RandomAccessFile对象，使用promise异步回调。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| file | string | [File](js-apis-file-fs.md#file) | 是 | 文件的应用沙箱路径或已打开的File对象。 |
| mode | number | 否 | 创建文件RandomAccessFile对象的[选项](js-apis-file-fs.md#openmode)，仅当传入文件沙箱路径时生效，必须指定如下选项中的一个，默认以只读方式创建：  - OpenMode.READ_ONLY(0o0)：只读创建。  - OpenMode.WRITE_ONLY(0o1)：只写创建。  - OpenMode.READ_WRITE(0o2)：读写创建。  给定如下功能选项，以按位或的方式追加，默认不给定任何额外选项：  - OpenMode.CREATE(0o100)：若文件不存在，则创建文件。  - OpenMode.TRUNC(0o1000)：如果RandomAccessFile对象存在且对应文件具有写权限，则将其长度裁剪为零。  - OpenMode.APPEND(0o2000)：以追加方式打开，后续写将追加到RandomAccessFile对象末尾。  - OpenMode.NONBLOCK(0o4000)：如果path指向FIFO、块特殊文件或字符特殊文件，则本次打开及后续 IO 进行非阻塞操作。  - OpenMode.DIR(0o200000)：如果path不指向目录，则出错。不允许附加写权限。  - OpenMode.NOFOLLOW(0o400000)：如果path指向符号链接，则出错。  - OpenMode.SYNC(0o4010000)：以同步IO的方式创建RandomAccessFile对象。 |
| options | [RandomAccessFileOptions](js-apis-file-fs.md#randomaccessfileoptions12) | 否 | 支持如下选项：  - start，number类型，表示期望读取文件的位置。可选，默认从当前位置开始读。  - end，number类型，表示期望读取结束的位置。可选，默认文件末尾。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[RandomAccessFile](js-apis-file-fs.md#randomaccessfile10)> | Promise对象。返回RandomAccessFile对象的结果。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. fs.createRandomAccessFile(filePath, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE, { start: 10, end: 100 })
4. .then((randomAccessFile: fs.RandomAccessFile) => {
5. console.info("randomAccessFile fd: " + randomAccessFile.fd);
6. randomAccessFile.close();
7. })
8. .catch((err: BusinessError) => {
9. console.error("create randomAccessFile failed with error message: " + err.message + ", error code: " + err.code);
10. });
```

## fs.createRandomAccessFileSync10+

支持设备PhonePC/2in1TabletTVWearable

createRandomAccessFileSync(file: string | File, mode?: number): RandomAccessFile

基于文件路径或文件对象创建RandomAccessFile对象。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| file | string | [File](js-apis-file-fs.md#file) | 是 | 文件的应用沙箱路径或已打开的File对象。 |
| mode | number | 否 | 创建文件RandomAccessFile对象的[选项](js-apis-file-fs.md#openmode)，仅当传入文件沙箱路径时生效，必须指定如下选项中的一个，默认以只读方式创建：  - OpenMode.READ_ONLY(0o0)：只读创建。  - OpenMode.WRITE_ONLY(0o1)：只写创建。  - OpenMode.READ_WRITE(0o2)：读写创建。  给定如下功能选项，以按位或的方式追加，默认不给定任何额外选项：  - OpenMode.CREATE(0o100)：若文件不存在，则创建文件。  - OpenMode.TRUNC(0o1000)：如果RandomAccessFile对象存在且对应文件具有写权限，则将其长度裁剪为零。  - OpenMode.APPEND(0o2000)：以追加方式打开，后续写将追加到RandomAccessFile对象末尾。  - OpenMode.NONBLOCK(0o4000)：如果path指向FIFO、块特殊文件或字符特殊文件，则本次打开及后续 IO 进行非阻塞操作。  - OpenMode.DIR(0o200000)：如果path不指向目录，则出错。不允许附加写权限。  - OpenMode.NOFOLLOW(0o400000)：如果path指向符号链接，则出错。  - OpenMode.SYNC(0o4010000)：以同步IO的方式创建RandomAccessFile对象。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [RandomAccessFile](js-apis-file-fs.md#randomaccessfile10) | 返回RandomAccessFile对象。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let file = fs.openSync(filePath, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE);
3. let randomAccessFile = fs.createRandomAccessFileSync(file);
4. randomAccessFile.close();
```

## fs.createRandomAccessFileSync12+

支持设备PhonePC/2in1TabletTVWearable

createRandomAccessFileSync(file: string | File, mode?: number,

options?: RandomAccessFileOptions): RandomAccessFile

基于文件路径或文件对象创建RandomAccessFile对象。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| file | string | [File](js-apis-file-fs.md#file) | 是 | 文件的应用沙箱路径或已打开的File对象。 |
| mode | number | 否 | 创建文件RandomAccessFile对象的[选项](js-apis-file-fs.md#openmode)，仅当传入文件沙箱路径时生效，必须指定如下选项中的一个，默认以只读方式创建：  - OpenMode.READ_ONLY(0o0)：只读创建。  - OpenMode.WRITE_ONLY(0o1)：只写创建。  - OpenMode.READ_WRITE(0o2)：读写创建。  给定如下功能选项，以按位或的方式追加，默认不给定任何额外选项：  - OpenMode.CREATE(0o100)：若文件不存在，则创建文件。  - OpenMode.TRUNC(0o1000)：如果RandomAccessFile对象存在且对应文件具有写权限，则将其长度裁剪为零。  - OpenMode.APPEND(0o2000)：以追加方式打开，后续写将追加到RandomAccessFile对象末尾。  - OpenMode.NONBLOCK(0o4000)：如果path指向FIFO、块特殊文件或字符特殊文件，则本次打开及后续 IO 进行非阻塞操作。  - OpenMode.DIR(0o200000)：如果path不指向目录，则出错。不允许附加写权限。  - OpenMode.NOFOLLOW(0o400000)：如果path指向符号链接，则出错。  - OpenMode.SYNC(0o4010000)：以同步IO的方式创建RandomAccessFile对象。 |
| options | [RandomAccessFileOptions](js-apis-file-fs.md#randomaccessfileoptions12) | 否 | 支持如下选项：  - start，number类型，表示期望读取文件的位置。可选，默认从当前位置开始读。  - end，number类型，表示期望读取结束的位置。可选，默认文件末尾。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [RandomAccessFile](js-apis-file-fs.md#randomaccessfile10) | 返回RandomAccessFile对象。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let randomAccessFile = fs.createRandomAccessFileSync(filePath, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE,
3. { start: 10, end: 100 });
4. randomAccessFile.close();
```

## fs.createStream

支持设备PhonePC/2in1TabletTVWearable

createStream(path: string, mode: string): Promise<Stream>

基于文件路径创建文件流，使用promise异步回调。需要配合[Stream](js-apis-file-fs.md#stream)中的close()函数关闭文件流。

**元服务API**：从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件的应用沙箱路径。 |
| mode | string | 是 | - r：打开只读文件，该文件必须存在。  - r+：打开可读写的文件，该文件必须存在。  - w：打开只写文件，若文件存在则文件长度清0，即该文件内容会消失。若文件不存在则建立该文件。  - w+：打开可读写文件，若文件存在则文件长度清0，即该文件内容会消失。若文件不存在则建立该文件。  - a：以附加的方式打开只写文件。若文件不存在，则会建立该文件，如果文件存在，写入的数据会被加到文件尾，即文件原先的内容会被保留。  - a+：以附加方式打开可读写的文件。若文件不存在，则会建立该文件，如果文件存在，写入的数据会被加到文件尾后，即文件原先的内容会被保留。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[Stream](js-apis-file-fs.md#stream)> | Promise对象。返回文件流的结果。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. fs.createStream(filePath, "a+").then((stream: fs.Stream) => {
4. stream.closeSync();
5. console.info("createStream succeed");
6. }).catch((err: BusinessError) => {
7. console.error("createStream failed with error message: " + err.message + ", error code: " + err.code);
8. });
```

## fs.createStream

支持设备PhonePC/2in1TabletTVWearable

createStream(path: string, mode: string, callback: AsyncCallback<Stream>): void

基于文件路径创建文件流，使用callback异步回调。需要配合[Stream](js-apis-file-fs.md#stream)中的close()函数关闭文件流。

**元服务API**：从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件的应用沙箱路径。 |
| mode | string | 是 | - r：打开只读文件，该文件必须存在。  - r+：打开可读写的文件，该文件必须存在。  - w：打开只写文件，若文件存在则文件长度清0，即该文件内容会消失。若文件不存在则建立该文件。  - w+：打开可读写文件，若文件存在则文件长度清0，即该文件内容会消失。若文件不存在则建立该文件。  - a：以附加的方式打开只写文件。若文件不存在，则会建立该文件，如果文件存在，写入的数据会被加到文件尾，即文件原先的内容会被保留。  - a+：以附加方式打开可读写的文件。若文件不存在，则会建立该文件，如果文件存在，写入的数据会被加到文件尾后，即文件原先的内容会被保留。 |
| callback | AsyncCallback<[Stream](js-apis-file-fs.md#stream)> | 是 | 异步打开文件流之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. fs.createStream(filePath, "r+", (err: BusinessError, stream: fs.Stream) => {
4. if (err) {
5. console.error("create stream failed with error message: " + err.message + ", error code: " + err.code);
6. } else {
7. stream.closeSync();
8. console.info("createStream succeed");
9. }
10. })
```

## fs.createStreamSync

支持设备PhonePC/2in1TabletTVWearable

createStreamSync(path: string, mode: string): Stream

以同步方法基于文件路径创建文件流。需要配合[Stream](js-apis-file-fs.md#stream)中的close()函数关闭文件流。

**元服务API**：从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件的应用沙箱路径。 |
| mode | string | 是 | - r：打开只读文件，该文件必须存在。  - r+：打开可读写的文件，该文件必须存在。  - w：打开只写文件，若文件存在则文件长度清0，即该文件内容会消失。若文件不存在则建立该文件。  - w+：打开可读写文件，若文件存在则文件长度清0，即该文件内容会消失。若文件不存在则建立该文件。  - a：以附加的方式打开只写文件。若文件不存在，则会建立该文件，如果文件存在，写入的数据会被加到文件尾，即文件原先的内容会被保留。  - a+：以附加方式打开可读写的文件。若文件不存在，则会建立该文件，如果文件存在，写入的数据会被加到文件尾后，即文件原先的内容会被保留。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Stream](js-apis-file-fs.md#stream) | 返回文件流的结果。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let stream = fs.createStreamSync(filePath, "r+");
3. console.info("createStream succeed");
4. stream.closeSync();
```

## fs.fdopenStream

支持设备PhonePC/2in1TabletTVWearable

fdopenStream(fd: number, mode: string): Promise<Stream>

基于文件描述符打开文件流，使用promise异步回调。需要配合[Stream](js-apis-file-fs.md#stream)中的close()函数关闭文件流。

**元服务API**：从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fd | number | 是 | 已打开的文件描述符。 |
| mode | string | 是 | - r：打开只读文件，该文件必须存在。  - r+：打开可读写的文件，该文件必须存在。  - w：打开只写文件，若文件存在则文件长度清0，即该文件内容会消失。若文件不存在则建立该文件。  - w+：打开可读写文件，若文件存在则文件长度清0，即该文件内容会消失。若文件不存在则建立该文件。  - a：以附加的方式打开只写文件。若文件不存在，则会建立该文件，如果文件存在，写入的数据会被加到文件尾，即文件原先的内容会被保留。  - a+：以附加方式打开可读写的文件。若文件不存在，则会建立该文件，如果文件存在，写入的数据会被加到文件尾后，即文件原先的内容会被保留。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[Stream](js-apis-file-fs.md#stream)> | Promise对象。返回文件流的结果。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. let file = fs.openSync(filePath);
4. fs.fdopenStream(file.fd, "r+").then((stream: fs.Stream) => {
5. console.info("openStream succeed");
6. stream.closeSync();
7. }).catch((err: BusinessError) => {
8. console.error("openStream failed with error message: " + err.message + ", error code: " + err.code);
9. // 文件流打开失败后，文件描述符需要手动关闭
10. fs.closeSync(file);
11. });
```

注意

使用文件描述符创建的文件流时，文件描述符的生命周期将由文件流对象管理。调用文件流的close()函数后，初始的文件描述符也会被关闭。

## fs.fdopenStream

支持设备PhonePC/2in1TabletTVWearable

fdopenStream(fd: number, mode: string, callback: AsyncCallback<Stream>): void

基于文件描述符打开文件流，使用callback异步回调。需要配合[Stream](js-apis-file-fs.md#stream)中的close()函数关闭文件流。

**元服务API**：从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fd | number | 是 | 已打开的文件描述符。 |
| mode | string | 是 | - r：打开只读文件，该文件必须存在。  - r+：打开可读写的文件，该文件必须存在。  - w：打开只写文件，若文件存在则文件长度清0，即该文件内容会消失。若文件不存在则建立该文件。  - w+：打开可读写文件，若文件存在则文件长度清0，即该文件内容会消失。若文件不存在则建立该文件。  - a：以附加的方式打开只写文件。若文件不存在，则会建立该文件，如果文件存在，写入的数据会被加到文件尾，即文件原先的内容会被保留。  - a+：以附加方式打开可读写的文件。若文件不存在，则会建立该文件，如果文件存在，写入的数据会被加到文件尾后，即文件原先的内容会被保留。 |
| callback | AsyncCallback<[Stream](js-apis-file-fs.md#stream)> | 是 | 异步打开文件流之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. let file = fs.openSync(filePath, fs.OpenMode.READ_ONLY);
4. fs.fdopenStream(file.fd, "r+", (err: BusinessError, stream: fs.Stream) => {
5. if (err) {
6. console.error("fdopen stream failed with error message: " + err.message + ", error code: " + err.code);
7. // 文件流打开失败后，文件描述符需要手动关闭
8. fs.closeSync(file);
9. } else {
10. console.info("fdopen stream succeed");
11. stream.closeSync();
12. }
13. });
```

注意

使用文件描述符创建的文件流，文件描述符的生命周期也交由文件流对象，在调用文件流的close()函数后，初始的文件描述符也会被关闭。

## fs.fdopenStreamSync

支持设备PhonePC/2in1TabletTVWearable

fdopenStreamSync(fd: number, mode: string): Stream

以同步方法基于文件描述符打开文件流。需要配合[Stream](js-apis-file-fs.md#stream)中的close()函数关闭文件流。

**元服务API**：从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fd | number | 是 | 已打开的文件描述符。 |
| mode | string | 是 | - r：打开只读文件，该文件必须存在。  - r+：打开可读写的文件，该文件必须存在。  - w：打开只写文件，若文件存在则文件长度清0，即该文件内容会消失。若文件不存在则建立该文件。  - w+：打开可读写文件，若文件存在则文件长度清0，即该文件内容会消失。若文件不存在则建立该文件。  - a：以附加的方式打开只写文件。若文件不存在，则会建立该文件，如果文件存在，写入的数据会被加到文件尾，即文件原先的内容会被保留。  - a+：以附加方式打开可读写的文件。若文件不存在，则会建立该文件，如果文件存在，写入的数据会被加到文件尾后，即文件原先的内容会被保留。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Stream](js-apis-file-fs.md#stream) | 返回文件流的结果。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let file = fs.openSync(filePath, fs.OpenMode.READ_ONLY | fs.OpenMode.CREATE);
3. let stream = fs.fdopenStreamSync(file.fd, "r+");
4. stream.closeSync();
```

注意

使用文件描述符创建的文件流，文件描述符的生命周期也交由文件流对象，在调用文件流的close()函数后，初始的文件描述符也会被关闭。

## fs.createReadStream12+

支持设备PhonePC/2in1TabletTVWearable

createReadStream(path: string, options?: ReadStreamOptions ): ReadStream

以同步方法打开文件可读流。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件路径。 |
| options | [ReadStreamOptions](js-apis-file-fs.md#readstreamoptions12) | 否 | 支持如下选项：  - start，number类型，表示期望读取文件的位置。可选，默认从当前位置开始读。  - end，number类型，表示期望读取结束的位置。可选，默认文件末尾。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [ReadStream](js-apis-file-fs.md#readstream12) | 文件可读流。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 创建文件可读流
2. const rs = fs.createReadStream(`${pathDir}/read.txt`);
3. // 创建文件可写流
4. const ws = fs.createWriteStream(`${pathDir}/write.txt`);
5. // 暂停模式拷贝文件
6. rs.on('readable', () => {
7. const data = rs.read();
8. if (!data) {
9. return;
10. }
11. ws.write(data);
12. });
```

## fs.createWriteStream12+

支持设备PhonePC/2in1TabletTVWearable

createWriteStream(path: string, options?: WriteStreamOptions): WriteStream

以同步方法打开文件可写流。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件路径。 |
| options | [WriteStreamOptions](js-apis-file-fs.md#writestreamoptions12) | 否 | 支持如下选项：  - start，number类型，表示期望写入文件的位置。可选，默认从当前位置开始写。  - mode，number 类型，创建文件可写流的[选项](js-apis-file-fs.md#openmode)，可选，默认以只写方式创建。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [WriteStream](js-apis-file-fs.md#writestream12) | 文件可写流。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. // 创建文件可读流
2. const rs = fs.createReadStream(`${pathDir}/read.txt`);
3. // 创建文件可写流
4. const ws = fs.createWriteStream(`${pathDir}/write.txt`);
5. // 暂停模式拷贝文件
6. rs.on('readable', () => {
7. const data = rs.read();
8. if (!data) {
9. return;
10. }
11. ws.write(data);
12. });
```

## AtomicFile15+

支持设备PhonePC/2in1TabletTVWearable

AtomicFile是一个用于对文件进行原子读写操作的类。

在写操作时，通过写入临时文件，并在写入成功后将其重命名到原始文件位置来确保写入文件的完整性；而在写入失败时删除临时文件，不修改原始文件内容。

使用者可以自行调用finishWrite或failWrite来完成文件内容的写入或回滚。

**系统能力**：SystemCapability.FileManagement.File.FileIO

### constructor15+

支持设备PhonePC/2in1TabletTVWearable

constructor(path: string)

对于给定路径的文件创建一个AtomicFile类。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件的沙箱路径。 |

### getBaseFile15+

支持设备PhonePC/2in1TabletTVWearable

getBaseFile(): File

通过AtomicFile对象获取文件对象。

文件描述符fd需要由用户调用close方法关闭。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [File](js-apis-file-fs.md#file) | 打开的File对象。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)和[通用错误码](errorcode-universal.md)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { common } from '@kit.AbilityKit';
2. import { fileIo as fs} from '@kit.CoreFileKit';

4. // 请在组件内获取context，确保this.getUIContext().getHostContext()返回结果为UIAbilityContext
5. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
6. let pathDir = context.filesDir;

8. try {
9. let atomicFile = new fs.AtomicFile(`${pathDir}/write.txt`);
10. let writeStream = atomicFile.startWrite();
11. writeStream.write("hello, world", "utf-8", ()=> {
12. atomicFile.finishWrite();
13. let File = atomicFile.getBaseFile();
14. console.info('AtomicFile getBaseFile File.fd is: ' + File.fd + ' path: ' + File.path + ' name: ' + File.name);
15. })
16. } catch (err) {
17. console.error(`Failed to get baseFile. Code: ${err.code}, message: ${err.message}`);
18. }
```

### openRead15+

支持设备PhonePC/2in1TabletTVWearable

openRead(): ReadStream

创建一个读文件流。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [ReadStream](js-apis-file-fs.md#readstream12) | 文件可读流。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)和[通用错误码](errorcode-universal.md)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { common } from '@kit.AbilityKit';
2. import { fileIo as fs} from '@kit.CoreFileKit';

4. // 请在组件内获取context，确保this.getUIContext().getHostContext()返回结果为UIAbilityContext
5. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
6. let pathDir = context.filesDir;

8. try {
9. let file = new fs.AtomicFile(`${pathDir}/read.txt`);
10. let writeStream = file.startWrite();
11. writeStream.write("hello, world", "utf-8", ()=> {
12. file.finishWrite();
13. setTimeout(()=>{
14. let readStream = file.openRead();
15. readStream.on('readable', () => {
16. const data = readStream.read();
17. if (!data) {
18. console.error('AtomicFile read data is null.');
19. return;
20. }
21. console.info('AtomicFile read data is: ' + data);
22. });
23. },1000);
24. })
25. } catch (err) {
26. console.error(`Failed to AtomicFile. Code: ${err.code}, message: ${err.message}`);
27. }
```

### readFully15+

支持设备PhonePC/2in1TabletTVWearable

readFully(): ArrayBuffer

读取文件全部内容。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**返回值：**

| 类型 | 说明 |
| --- | --- |
| ArrayBuffer | 文件的全部内容。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)和[通用错误码](errorcode-universal.md)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { common } from '@kit.AbilityKit';
2. import { fileIo as fs} from '@kit.CoreFileKit';
3. import { util, buffer } from '@kit.ArkTS';

5. // 请在组件内获取context，确保this.getUIContext().getHostContext()返回结果为UIAbilityContext
6. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
7. let pathDir = context.filesDir;

9. try {
10. let file = new fs.AtomicFile(`${pathDir}/read.txt`);
11. let writeStream = file.startWrite();
12. writeStream.write("hello, world", "utf-8", ()=> {
13. file.finishWrite();
14. setTimeout(()=>{
15. let data = file.readFully();
16. let decoder = util.TextDecoder.create('utf-8');
17. let str = decoder.decodeToString(new Uint8Array(data));
18. console.info('AtomicFile readFully str is: ' + str);
19. },1000);
20. })
21. } catch (err) {
22. console.error(`Failed to AtomicFile. Code: ${err.code}, message: ${err.message}`);
23. }
```

### startWrite15+

支持设备PhonePC/2in1TabletTVWearable

startWrite(): WriteStream

对文件开始新的写入操作。将返回一个WriteStream，用于在其中写入新的文件数据。

当文件不存在时新建文件。

在写入文件完成后，写入成功需要调用finishWrite()，写入失败需要调用failWrite()。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [WriteStream](js-apis-file-fs.md#writestream12) | 文件可写流。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)和[通用错误码](errorcode-universal.md)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { common } from '@kit.AbilityKit';
2. import { fileIo as fs} from '@kit.CoreFileKit';

4. // 请在组件内获取context，确保this.getUIContext().getHostContext()返回结果为UIAbilityContext
5. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
6. let pathDir = context.filesDir;

8. try {
9. let file = new fs.AtomicFile(`${pathDir}/write.txt`);
10. let writeStream = file.startWrite();
11. writeStream.write("hello, world", "utf-8", ()=> {
12. console.info('AtomicFile write finished!');
13. })
14. } catch (err) {
15. console.error(`Failed to AtomicFile. Code: ${err.code}, message: ${err.message}`);
16. }
```

### finishWrite15+

支持设备PhonePC/2in1TabletTVWearable

finishWrite(): void

在完成对startWrite返回流的写入操作时调用，表示文件写入成功。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)和[通用错误码](errorcode-universal.md)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { common } from '@kit.AbilityKit';
2. import { fileIo as fs} from '@kit.CoreFileKit';

4. // 请在组件内获取context，确保this.getUIContext().getHostContext()返回结果为UIAbilityContext
5. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
6. let pathDir = context.filesDir;

8. try {
9. let file = new fs.AtomicFile(`${pathDir}/write.txt`);
10. let writeStream = file.startWrite();
11. writeStream.write("hello, world", "utf-8", ()=> {
12. file.finishWrite();
13. })
14. } catch (err) {
15. console.error(`Failed to AtomicFile. Code: ${err.code}, message: ${err.message}`);
16. }
```

### failWrite15+

支持设备PhonePC/2in1TabletTVWearable

failWrite(): void

文件写入失败后调用，将执行文件回滚操作。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)和[通用错误码](errorcode-universal.md)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { common } from '@kit.AbilityKit';
2. import { fileIo as fs} from '@kit.CoreFileKit';

4. // 请在组件内获取context，确保this.getUIContext().getHostContext()返回结果为UIAbilityContext
5. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
6. let pathDir = context.filesDir;

8. let file = new fs.AtomicFile(`${pathDir}/write.txt`);
9. try {
10. let writeStream = file.startWrite();
11. writeStream.write("hello, world", "utf-8", ()=> {
12. console.info('AtomicFile write succeed!');
13. })
14. } catch (err) {
15. file.failWrite();
16. console.error(`Failed to AtomicFile. Code: ${err.code}, message: ${err.message}`);
17. }
```

### delete15+

支持设备PhonePC/2in1TabletTVWearable

delete(): void

删除AtomicFile类，会删除原始文件和临时文件。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)和[通用错误码](errorcode-universal.md)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { common } from '@kit.AbilityKit';
2. import { fileIo as fs} from '@kit.CoreFileKit';
3. import { util } from '@kit.ArkTS';

5. // 请在组件内获取context，确保this.getUIContext().getHostContext()返回结果为UIAbilityContext
6. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
7. let pathDir = context.filesDir;

9. try {
10. let file = new fs.AtomicFile(`${pathDir}/read.txt`);
11. let writeStream = file.startWrite();
12. writeStream.write("hello, world", "utf-8", ()=> {
13. file.finishWrite();
14. setTimeout(()=>{
15. let data = file.readFully();
16. let decoder = util.TextDecoder.create('utf-8');
17. let str = decoder.decodeToString(new Uint8Array(data));
18. console.info('AtomicFile readFully str is: ' + str);
19. file.delete();
20. },1000);
21. })
22. } catch (err) {
23. console.error(`Failed to AtomicFile. Code: ${err.code}, message: ${err.message}`);
24. }
```

## fs.createWatcher10+

支持设备PhonePC/2in1TabletTVWearable

createWatcher(path: string, events: number, listener: WatchEventListener): Watcher

创建Watcher对象，监听文件或目录变动。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 监听文件或目录的沙箱路径。 |
| events | number | 是 | 监听变动的事件集，多个事件通过或(|)的方式进行集合。  - 0x1: IN_ACCESS， 文件被访问。  - 0x2: IN_MODIFY，文件内容被修改。  - 0x4: IN_ATTRIB，文件元数据被修改。  - 0x8: IN_CLOSE_WRITE，文件在打开时进行了写操作，然后被关闭。  - 0x10: IN_CLOSE_NOWRITE，文件或目录在打开时未进行写操作，然后被关闭。  - 0x20: IN_OPEN，文件或目录被打开。  - 0x40: IN_MOVED_FROM，监听目录中文件被移动走。  - 0x80: IN_MOVED_TO，监听目录中文件被移动过来。  - 0x100: IN_CREATE，监听目录中文件或子目录被创建。  - 0x200: IN_DELETE，监听目录中文件或子目录被删除。  - 0x400: IN_DELETE_SELF，监听的目录被删除，删除后监听停止。  - 0x800: IN_MOVE_SELF，监听的文件或目录被移动，移动后监听继续。  - 0xfff: IN_ALL_EVENTS，监听以上所有事件。 |
| listener | [WatchEventListener](js-apis-file-fs.md#watcheventlistener10) | 是 | 监听事件发生后的回调。监听事件每发生一次，回调一次。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [Watcher](js-apis-file-fs.md#watcher10) | 返回Watcher对象。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { common } from '@kit.AbilityKit';
2. import { fileIo as fs, WatchEvent } from '@kit.CoreFileKit';

4. // 请在组件内获取context，确保this.getUIContext().getHostContext()返回结果为UIAbilityContext
5. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
6. let pathDir = context.filesDir;
7. let filePath = pathDir + "/test.txt";
8. let file = fs.openSync(filePath, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE);
9. let watcher = fs.createWatcher(filePath, 0x2 | 0x10, (watchEvent: WatchEvent) => {
10. if (watchEvent.event == 0x2) {
11. console.info(watchEvent.fileName + 'was modified');
12. } else if (watchEvent.event == 0x10) {
13. console.info(watchEvent.fileName + 'was closed');
14. }
15. });
16. watcher.start();
17. fs.writeSync(file.fd, 'test');
18. fs.closeSync(file);
19. watcher.stop();
```

## WatchEventListener10+

支持设备PhonePC/2in1TabletTVWearable

(event: WatchEvent): void

事件监听类。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [WatchEvent](js-apis-file-fs.md#watchevent10) | 是 | 回调的事件类。 |

## WatchEvent10+

支持设备PhonePC/2in1TabletTVWearable

事件类

**系统能力**：SystemCapability.FileManagement.File.FileIO

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| fileName | string | 是 | 否 | 发生监听事件对应文件的沙箱路径，该沙箱路径包含文件名称。 |
| event | number | 是 | 否 | 监听变动的事件集，多个事件通过或(|)的方式进行集合。  - 0x1: IN_ACCESS， 文件被访问。  - 0x2: IN_MODIFY，文件内容被修改。  - 0x4: IN_ATTRIB，文件元数据被修改。  - 0x8: IN_CLOSE_WRITE，文件在打开时进行了写操作，然后被关闭。  - 0x10: IN_CLOSE_NOWRITE，文件或目录在打开时未进行写操作，然后被关闭。  - 0x20: IN_OPEN，文件或目录被打开。  - 0x40: IN_MOVED_FROM，监听目录中文件被移动走。  - 0x80: IN_MOVED_TO，监听目录中文件被移动过来。  - 0x100: IN_CREATE，监听目录中文件或子目录被创建。  - 0x200: IN_DELETE，监听目录中文件或子目录被删除。  - 0x400: IN_DELETE_SELF，监听的目录被删除，删除后监听停止。  - 0x800: IN_MOVE_SELF，监听的文件或目录被移动，移动后监听继续。  - 0xfff: IN_ALL_EVENTS，监听以上所有事件。 |
| cookie | number | 是 | 否 | 绑定相关事件的cookie。当前仅支持事件IN_MOVED_FROM与IN_MOVED_TO，同一个文件的移动事件IN_MOVED_FROM和IN_MOVED_TO具有相同的cookie值。 |

## Progress11+

支持设备PhonePC/2in1TabletTVWearable

拷贝进度回调数据

**系统能力**：SystemCapability.FileManagement.File.FileIO

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| processedSize | number | 是 | 否 | 已拷贝的数据大小。 |
| totalSize | number | 是 | 否 | 待拷贝的数据总大小。 |

## TaskSignal12+

支持设备PhonePC/2in1TabletTVWearable

拷贝中断信号。

**系统能力**：SystemCapability.FileManagement.File.FileIO

### cancel12+

支持设备PhonePC/2in1TabletTVWearable

cancel(): void

取消拷贝任务。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { fileIo as fs } from '@kit.CoreFileKit';
3. import { fileUri } from '@kit.CoreFileKit';
4. import common from '@ohos.app.ability.common';

6. // 请在组件内获取context，确保this.getUIContext().getHostContext()返回结果为UIAbilityContext
7. let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
8. let pathDir = context.filesDir;

10. let srcDirPathLocal: string = pathDir + "/src";
11. let dstDirPathLocal: string = pathDir + "/dest";
12. let srcDirUriLocal: string = fileUri.getUriFromPath(srcDirPathLocal);
13. let dstDirUriLocal: string = fileUri.getUriFromPath(dstDirPathLocal);
14. let copySignal = new fs.TaskSignal;
15. let progressListener: fs.ProgressListener = (progress: fs.Progress) => {
16. console.info(`progressSize: ${progress.processedSize}, totalSize: ${progress.totalSize}`);
17. if (progress.processedSize / progress.totalSize > 0.5) {
18. copySignal.cancel();
19. console.info("copy cancel.");
20. }
21. };
22. let options: fs.CopyOptions = {
23. "progressListener" : progressListener,
24. "copySignal" : copySignal,
25. }

27. try {
28. fs.copy(srcDirUriLocal, dstDirUriLocal, options, (err: BusinessError) => {
29. if (err) {
30. console.error("copy fail, err: ", err.message);
31. return;
32. }
33. console.info("copy success.");
34. })
35. } catch (err) {
36. console.error("copyFileWithCancel failed, err: ", err.message);
37. }
```

### onCancel12+

支持设备PhonePC/2in1TabletTVWearable

onCancel(): Promise<string>

取消拷贝事件监听。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<string> | Promise对象。最后一个拷贝的文件路径。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { fileIo as fs } from '@kit.CoreFileKit';
2. import { TaskSignal } from '@ohos.file.fs';
3. let copySignal: fs.TaskSignal = new TaskSignal();
4. copySignal.onCancel();
```

## CopyOptions11+

支持设备PhonePC/2in1TabletTVWearable

拷贝进度回调监听

**系统能力**：SystemCapability.FileManagement.File.FileIO

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| progressListener | [ProgressListener](js-apis-file-fs.md#progresslistener11) | 否 | 是 | 拷贝进度监听。 |
| copySignal | [TaskSignal](js-apis-file-fs.md#tasksignal12) | 否 | 是 | 取消拷贝信号。 |

## ProgressListener11+

支持设备PhonePC/2in1TabletTVWearable

拷贝进度监听。

**系统能力**：SystemCapability.FileManagement.File.FileIO

| 类型 | 说明 |
| --- | --- |
| (progress: [Progress](js-apis-file-fs.md#progress11)) => void | 拷贝进度监听 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { TaskSignal } from '@kit.CoreFileKit';
2. let copySignal: fs.TaskSignal = new TaskSignal();
3. let progressListener: fs.ProgressListener = (progress: fs.Progress) => {
4. console.info(`processedSize: ${progress.processedSize}, totalSize: ${progress.totalSize}`);
5. };
6. let copyOption: fs.CopyOptions = {
7. "progressListener" : progressListener,
8. "copySignal" : copySignal,
9. }
```

## Stat

支持设备PhonePC/2in1TabletTVWearable

文件具体信息，在调用Stat的方法前，需要先通过[stat()](js-apis-file-fs.md#fsstat)方法（同步或异步）构建一个Stat实例。

**系统能力**：SystemCapability.FileManagement.File.FileIO

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| ino | bigint | 是 | 否 | 标识该文件。通常同设备上的不同文件的INO不同。 |
| mode | number | 是 | 否 | 表示文件权限，各特征位的含义如下：  **说明**：以下值为八进制，取得的返回值为十进制，请换算后查看。  - 0o400：用户读。对于普通文件，所有者可读取文件；对于目录，所有者可读取目录项。  - 0o200：用户写。对于普通文件，所有者可写入文件；对于目录，所有者可创建/删除目录项。  - 0o100：用户执行。对于普通文件，所有者可执行文件；对于目录，所有者可在目录中搜索给定路径名。  - 0o040：用户组读。对于普通文件，所有用户组可读取文件；对于目录，所有用户组可读取目录项。  - 0o020：用户组写。对于普通文件，所有用户组可写入文件；对于目录，所有用户组可创建/删除目录项。  - 0o010：用户组执行。对于普通文件，所有用户组可执行文件；对于目录，所有用户组是否可在目录中搜索给定路径名。  - 0o004：其他读。对于普通文件，其余用户可读取文件；对于目录，其他用户组可读取目录项。  - 0o002：其他写。对于普通文件，其余用户可写入文件；对于目录，其他用户组可创建/删除目录项。  - 0o001：其他执行。对于普通文件，其余用户可执行文件；对于目录，其他用户组可在目录中搜索给定路径名。  **元服务API**：从API version 11开始，该接口支持在元服务中使用。 |
| uid | number | 是 | 否 | 文件所有者的ID。 |
| gid | number | 是 | 否 | 文件所有组的ID。 |
| size | number | 是 | 否 | 文件的大小，以字节为单位。仅对普通文件有效。  **元服务API**：从API version 11开始，该接口支持在元服务中使用。 |
| atime | number | 是 | 否 | 上次访问该文件的时间，表示距1970年1月1日0时0分0秒的秒数。  **注意**：目前用户数据分区默认以“noatime”方式挂载，atime更新被禁用。  **元服务API**：从API version 11开始，该接口支持在元服务中使用。 |
| mtime | number | 是 | 否 | 上次修改该文件的时间，表示距1970年1月1日0时0分0秒的秒数。  **元服务API**：从API version 11开始，该接口支持在元服务中使用。 |
| ctime | number | 是 | 否 | 最近改变文件状态的时间，表示距1970年1月1日0时0分0秒的秒数。 |
| atimeNs15+ | bigint | 是 | 是 | 上次访问该文件的时间，表示距1970年1月1日0时0分0秒的纳秒数。  **注意**：目前用户数据分区默认以“noatime”方式挂载，atime更新被禁用。 |
| mtimeNs15+ | bigint | 是 | 是 | 上次修改该文件的时间，表示距1970年1月1日0时0分0秒的纳秒数。 |
| ctimeNs15+ | bigint | 是 | 是 | 最近改变文件状态的时间，表示距1970年1月1日0时0分0秒的纳秒数。 |
| location11+ | [LocationType](js-apis-file-fs.md#locationtype11) | 是 | 否 | 文件的位置，表示该文件是本地文件或者云端文件。 |

说明

Stat中部分属性仅支持普通文件获取，开发者可通过[isFile()](js-apis-file-fs.md#isfile)接口判断文件是否为普通文件。

### isBlockDevice

支持设备PhonePC/2in1TabletTVWearable

isBlockDevice(): boolean

用于判断文件是否是块特殊文件。一个块特殊文件只能以块为粒度进行访问，且访问的时候带缓存。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 表示文件是否是块特殊设备。true：是块特殊设备；false：不是块特殊设备。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let isBLockDevice = fs.statSync(filePath).isBlockDevice();
```

### isCharacterDevice

支持设备PhonePC/2in1TabletTVWearable

isCharacterDevice(): boolean

判断文件是否为字符特殊文件。字符特殊设备支持随机访问，且访问时无缓存。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 表示文件是否是字符特殊设备。true：是字符特殊设备；false：不是字符特殊设备。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let isCharacterDevice = fs.statSync(filePath).isCharacterDevice();
```

### isDirectory

支持设备PhonePC/2in1TabletTVWearable

isDirectory(): boolean

判断文件是否为目录。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 表示文件是否是目录。true：是目录；false：不是目录。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let dirPath = pathDir + "/test";
2. let isDirectory = fs.statSync(dirPath).isDirectory();
```

### isFIFO

支持设备PhonePC/2in1TabletTVWearable

isFIFO(): boolean

用于判断文件是否是命名管道（有时也称为FIFO）。命名管道通常用于进程间通信。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 表示文件是否是 FIFO。true：是FIFO；false：不是FIFO。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let isFIFO = fs.statSync(filePath).isFIFO();
```

### isFile

支持设备PhonePC/2in1TabletTVWearable

isFile(): boolean

用于判断文件是否是普通文件。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 表示文件是否是普通文件。true：是普通文件；false：不是普通文件。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let isFile = fs.statSync(filePath).isFile();
```

### isSocket

支持设备PhonePC/2in1TabletTVWearable

isSocket(): boolean

判断文件是否是套接字。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 表示文件是否是套接字。true：是套接字；false：不是套接字。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let isSocket = fs.statSync(filePath).isSocket();
```

### isSymbolicLink

支持设备PhonePC/2in1TabletTVWearable

isSymbolicLink(): boolean

判断文件是否为符号链接。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**返回值：**

| 类型 | 说明 |
| --- | --- |
| boolean | 表示文件是否是符号链接。true：是符号链接；false：不是符号链接。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let isSymbolicLink = fs.statSync(filePath).isSymbolicLink();
```

## Stream

支持设备PhonePC/2in1TabletTVWearable

文件流，在调用Stream的方法前，需要先通过[fs.createStream](js-apis-file-fs.md#fscreatestream)方法或者[fs.fdopenStream](js-apis-file-fs.md#fsfdopenstream)（同步或异步）来构建一个Stream实例。

### close

支持设备PhonePC/2in1TabletTVWearable

close(): Promise<void>

关闭文件流，使用promise异步回调。

**元服务API**：从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回值。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. let stream = fs.createStreamSync(filePath, "r+");
4. stream.close().then(() => {
5. console.info("close fileStream succeed");
6. }).catch((err: BusinessError) => {
7. console.error("close fileStream  failed with error message: " + err.message + ", error code: " + err.code);
8. });
```

### close

支持设备PhonePC/2in1TabletTVWearable

close(callback: AsyncCallback<void>): void

异步关闭文件流，使用callback异步回调。

**元服务API**：从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<void> | 是 | 异步关闭文件流之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. let stream = fs.createStreamSync(filePath, "r+");
4. stream.close((err: BusinessError) => {
5. if (err) {
6. console.error("close stream failed with error message: " + err.message + ", error code: " + err.code);
7. } else {
8. console.info("close stream succeed");
9. }
10. });
```

### closeSync

支持设备PhonePC/2in1TabletTVWearable

closeSync(): void

同步关闭文件流。

**元服务API**：从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let stream = fs.createStreamSync(filePath, "r+");
3. stream.closeSync();
```

### flush

支持设备PhonePC/2in1TabletTVWearable

flush(): Promise<void>

刷新文件流，使用promise异步回调。

**元服务API**：从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。返回表示异步刷新文件流的结果。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. let stream = fs.createStreamSync(filePath, "r+");
4. stream.flush().then(() => {
5. console.info("flush succeed");
6. stream.close();
7. }).catch((err: BusinessError) => {
8. console.error("flush failed with error message: " + err.message + ", error code: " + err.code);
9. });
```

### flush

支持设备PhonePC/2in1TabletTVWearable

flush(callback: AsyncCallback<void>): void

异步刷新文件流，使用callback异步回调。

**元服务API**：从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<void> | 是 | 异步刷新文件流后的回调函数。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. let stream = fs.createStreamSync(filePath, "r+");
4. stream.flush((err: BusinessError) => {
5. if (err) {
6. console.error("flush stream failed with error message: " + err.message + ", error code: " + err.code);
7. } else {
8. console.info("flush succeed");
9. stream.close();
10. }
11. });
```

### flushSync

支持设备PhonePC/2in1TabletTVWearable

flushSync(): void

同步刷新文件流。

**元服务API**：从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let stream = fs.createStreamSync(filePath, "r+");
3. stream.flushSync();
4. stream.close();
```

### write

支持设备PhonePC/2in1TabletTVWearable

write(buffer: ArrayBuffer | string, options?: WriteOptions): Promise<number>

将数据写入流文件，使用promise异步回调。

**元服务API**：从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| buffer | ArrayBuffer | string | 是 | 待写入文件的数据，可来自缓冲区或字符串。 |
| options | [WriteOptions](js-apis-file-fs.md#writeoptions11) | 否 | 支持如下选项：  - length，number类型，表示期望写入数据的长度。默认缓冲区长度。  - offset，number类型，表示期望写入文件的位置。可选，默认从当前位置开始写。  - encoding，string类型，当数据是string类型时有效，表示数据的编码方式，默认 'utf-8'。仅支持 'utf-8'。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | Promise对象。返回实际写入的长度。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { fileIo as fs, WriteOptions } from '@kit.CoreFileKit';
3. let filePath = pathDir + "/test.txt";
4. let stream = fs.createStreamSync(filePath, "r+");
5. let writeOption: WriteOptions = {
6. offset: 5,
7. length: 5,
8. encoding: 'utf-8'
9. };
10. stream.write("hello, world", writeOption).then((number: number) => {
11. console.info("write succeed and size is:" + number);
12. stream.close();
13. }).catch((err: BusinessError) => {
14. console.error("write failed with error message: " + err.message + ", error code: " + err.code);
15. });
```

### write

支持设备PhonePC/2in1TabletTVWearable

write(buffer: ArrayBuffer | string, options?: WriteOptions, callback: AsyncCallback<number>): void

将数据写入流文件，使用callback异步回调。

**元服务API**：从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| buffer | ArrayBuffer | string | 是 | 待写入文件的数据，可来自缓冲区或字符串。 |
| options | [WriteOptions](js-apis-file-fs.md#writeoptions11) | 否 | 支持如下选项：  - length，number类型，表示期望写入数据的长度。可选，默认缓冲区长度。  - offset，number类型，表示期望写入文件的位置。可选，默认从当前位置开始写。  - encoding，string类型，当数据是string类型时有效，表示数据的编码方式，默认 'utf-8'。仅支持 'utf-8'。 |
| callback | AsyncCallback<number> | 是 | 异步写入完成后执行的回调函数。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { fileIo as fs, WriteOptions } from '@kit.CoreFileKit';
3. let filePath = pathDir + "/test.txt";
4. let stream = fs.createStreamSync(filePath, "r+");
5. let writeOption: WriteOptions = {
6. offset: 5,
7. length: 5,
8. encoding: 'utf-8'
9. };
10. stream.write("hello, world", writeOption, (err: BusinessError, bytesWritten: number) => {
11. if (err) {
12. console.error("write stream failed with error message: " + err.message + ", error code: " + err.code);
13. } else {
14. if (bytesWritten) {
15. console.info("write succeed and size is:" + bytesWritten);
16. }
17. }
18. stream.close();
19. });
```

### writeSync

支持设备PhonePC/2in1TabletTVWearable

writeSync(buffer: ArrayBuffer | string, options?: WriteOptions): number

以同步方法将数据写入流文件。

**元服务API**：从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| buffer | ArrayBuffer | string | 是 | 待写入文件的数据，可来自缓冲区或字符串。 |
| options | [WriteOptions](js-apis-file-fs.md#writeoptions11) | 否 | 支持如下选项：  - length，number类型，表示期望写入数据的长度。可选，默认缓冲区长度。  - offset，number类型，表示期望写入文件的位置。可选，默认从当前位置开始写。  - encoding，string类型，当数据是string类型时有效，表示数据的编码方式，默认 'utf-8'。仅支持 'utf-8'。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 实际写入的长度。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { fileIo as fs, WriteOptions } from '@kit.CoreFileKit';
2. let filePath = pathDir + "/test.txt";
3. let stream = fs.createStreamSync(filePath,"r+");
4. let writeOption: WriteOptions = {
5. offset: 5,
6. length: 5,
7. encoding: 'utf-8'
8. };
9. let num = stream.writeSync("hello, world", writeOption);
10. stream.close();
```

### read

支持设备PhonePC/2in1TabletTVWearable

read(buffer: ArrayBuffer, options?: ReadOptions): Promise<number>

从流文件读取数据，使用promise异步回调。

**元服务API**：从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| buffer | ArrayBuffer | 是 | 用于读取文件的缓冲区。 |
| options | [ReadOptions](js-apis-file-fs.md#readoptions11) | 否 | 支持如下选项：  - length，number类型，表示期望读取数据的长度。可选，默认缓冲区长度。  - offset，number类型，表示期望读取文件的位置。可选，默认从当前位置开始读。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | Promise对象。返回读取的结果。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { buffer } from '@kit.ArkTS';
3. import { fileIo as fs, ReadOptions } from '@kit.CoreFileKit';
4. let filePath = pathDir + "/test.txt";
5. let stream = fs.createStreamSync(filePath, "r+");
6. let arrayBuffer = new ArrayBuffer(4096);
7. let readOption: ReadOptions = {
8. offset: 5,
9. length: 5
10. };
11. stream.read(arrayBuffer, readOption).then((readLen: number) => {
12. console.info("read data succeed");
13. let buf = buffer.from(arrayBuffer, 0, readLen);
14. console.info(`The content of file: ${buf.toString()}`);
15. stream.close();
16. }).catch((err: BusinessError) => {
17. console.error("read data failed with error message: " + err.message + ", error code: " + err.code);
18. });
```

### read

支持设备PhonePC/2in1TabletTVWearable

read(buffer: ArrayBuffer, options?: ReadOptions, callback: AsyncCallback<number>): void

从流文件读取数据，使用callback异步回调。

**元服务API**：从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| buffer | ArrayBuffer | 是 | 用于读取文件的缓冲区。 |
| options | [ReadOptions](js-apis-file-fs.md#readoptions11) | 否 | 支持如下选项：  - length，number类型，表示期望读取数据的长度。可选，默认缓冲区长度。  - offset，number类型，表示期望读取文件的位置。可选，默认从当前位置开始读取。 |
| callback | AsyncCallback<number> | 是 | 异步读取完成后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { buffer } from '@kit.ArkTS';
3. import { fileIo as fs, ReadOptions } from '@kit.CoreFileKit';
4. let filePath = pathDir + "/test.txt";
5. let stream = fs.createStreamSync(filePath, "r+");
6. let arrayBuffer = new ArrayBuffer(4096);
7. let readOption: ReadOptions = {
8. offset: 5,
9. length: 5
10. };
11. stream.read(arrayBuffer, readOption, (err: BusinessError, readLen: number) => {
12. if (err) {
13. console.error("read stream failed with error message: " + err.message + ", error code: " + err.code);
14. } else {
15. console.info("read data succeed");
16. let buf = buffer.from(arrayBuffer, 0, readLen);
17. console.info(`The content of file: ${buf.toString()}`);
18. stream.close();
19. }
20. });
```

### readSync

支持设备PhonePC/2in1TabletTVWearable

readSync(buffer: ArrayBuffer, options?: ReadOptions): number

以同步方法从流文件读取数据。

**元服务API**：从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| buffer | ArrayBuffer | 是 | 用于读取文件的缓冲区。 |
| options | [ReadOptions](js-apis-file-fs.md#readoptions11) | 否 | 支持如下选项：  - length，number类型，表示期望读取数据的长度。可选，默认缓冲区长度。  - offset，number类型，表示期望读取文件的位置。可选，默认从当前位置开始读。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 实际读取的长度。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { fileIo as fs, ReadOptions } from '@kit.CoreFileKit';
2. let filePath = pathDir + "/test.txt";
3. let stream = fs.createStreamSync(filePath, "r+");
4. let readOption: ReadOptions = {
5. offset: 5,
6. length: 5
7. };
8. let buf = new ArrayBuffer(4096);
9. let num = stream.readSync(buf, readOption);
10. stream.close();
```

## File

支持设备PhonePC/2in1TabletTVWearable

由open接口打开的File对象。

**系统能力**：SystemCapability.FileManagement.File.FileIO

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| fd | number | 是 | 否 | 打开的文件描述符。  **元服务API**：从API version 11开始，该接口支持在元服务中使用。 |
| path10+ | string | 是 | 否 | 文件路径。 |
| name10+ | string | 是 | 否 | 文件名。 |

### getParent11+

支持设备PhonePC/2in1TabletTVWearable

getParent(): string

获取File对象对应文件父目录。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 返回父目录路径。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. let file = fs.openSync(filePath, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE);
4. console.info('The parent path is: ' + file.getParent());
5. fs.closeSync(file);
```

### lock

支持设备PhonePC/2in1TabletTVWearable

lock(exclusive?: boolean): Promise<void>

对文件阻塞式施加共享锁或独占锁，使用promise异步回调。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| exclusive | boolean | 否 | 是否施加独占锁，默认false。true：施加独占锁；false：不施加独占锁。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回值。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. let file = fs.openSync(filePath, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE);
4. file.lock(true).then(() => {
5. console.info("lock file succeed");
6. }).catch((err: BusinessError) => {
7. console.error("lock file failed with error message: " + err.message + ", error code: " + err.code);
8. }).finally(() => {
9. fs.closeSync(file);
10. });
```

### lock

支持设备PhonePC/2in1TabletTVWearable

lock(exclusive?: boolean, callback: AsyncCallback<void>): void

对文件阻塞式施加共享锁或独占锁，使Callback异步回调。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| exclusive | boolean | 否 | 是否施加独占锁，默认false。true：施加独占锁；false：不施加独占锁。 |
| callback | AsyncCallback<void> | 是 | 异步文件上锁之后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + "/test.txt";
3. let file = fs.openSync(filePath, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE);
4. file.lock(true, (err: BusinessError) => {
5. if (err) {
6. console.error("lock file failed with error message: " + err.message + ", error code: " + err.code);
7. } else {
8. console.info("lock file succeed");
9. }
10. fs.closeSync(file);
11. });
```

### tryLock

支持设备PhonePC/2in1TabletTVWearable

tryLock(exclusive?: boolean): void

文件非阻塞式施加共享锁或独占锁。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| exclusive | boolean | 否 | 是否施加独占锁，默认false。true：施加独占锁；false：不施加独占锁。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let file = fs.openSync(filePath, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE);
3. file.tryLock(true);
4. console.info("lock file succeed");
5. fs.closeSync(file);
```

### unlock

支持设备PhonePC/2in1TabletTVWearable

unlock(): void

以同步方式解锁文件。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let file = fs.openSync(filePath, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE);
3. file.tryLock(true);
4. file.unlock();
5. console.info("unlock file succeed");
6. fs.closeSync(file);
```

## fs.DfsListeners12+

支持设备PhonePC/2in1TabletTVWearable

interface DfsListeners {

onStatus(networkId: string, status: number): void

}

事件监听类。创建DFSListener对象，用于监听分布式文件系统状态。

**系统能力**：SystemCapability.FileManagement.File.FileIO

### onStatus12+

支持设备PhonePC/2in1TabletTVWearable

onStatus(networkId: string, status: number): void;

事件回调类。参数由[connectDfs](js-apis-file-fs.md#fsconnectdfs12)传入。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| networkId | string | 是 | 设备的网络Id。 |
| status | number | 是 | 分布式文件系统的状态码（以connectDfs回调onStatus的特定错误码作为入参）。触发场景为connectDfs调用过程中出现对端设备异常，对应错误码为：  - [13900046](errorcode-filemanagement.md#section13900046-软件造成连接中断)：软件造成连接中断。 |

## RandomAccessFile10+

支持设备PhonePC/2in1TabletTVWearable

随机读写文件流。在调用RandomAccessFile的方法前，需要先通过createRandomAccessFile()方法（同步或异步）来构建一个RandomAccessFile实例。

**系统能力**：SystemCapability.FileManagement.File.FileIO

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| fd | number | 是 | 否 | 打开的文件描述符。 |
| filePointer | number | 是 | 否 | RandomAccessFile对象的偏移指针。 |

### setFilePointer10+

支持设备PhonePC/2in1TabletTVWearable

setFilePointer(filePointer:number): void

设置文件偏移指针。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| filePointer | number | 是 | RandomAccessFile对象的偏移指针。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let randomAccessFile = fs.createRandomAccessFileSync(filePath, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE);
3. randomAccessFile.setFilePointer(1);
4. randomAccessFile.close();
```

### close10+

支持设备PhonePC/2in1TabletTVWearable

close(): void

以同步方式关闭RandomAccessFile对象。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let randomAccessFile = fs.createRandomAccessFileSync(filePath, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE);
3. randomAccessFile.close();
```

### write10+

支持设备PhonePC/2in1TabletTVWearable

write(buffer: ArrayBuffer | string, options?: WriteOptions): Promise<number>

将数据写入文件，使用promise异步回调。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| buffer | ArrayBuffer | string | 是 | 待写入文件的数据，可来自缓冲区或字符串。 |
| options | [WriteOptions](js-apis-file-fs.md#writeoptions11) | 否 | 支持如下选项：  - length，number类型，表示期望写入数据的长度。默认缓冲区长度。  - offset，number类型，表示期望写入文件位置（基于当前filePointer加上offset的位置）。可选，默认从偏移指针（filePointer）开始写。  - encoding，string类型，当数据是string类型时有效，表示数据的编码方式，默认 'utf-8'。仅支持 'utf-8'。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | Promise对象。返回实际写入的长度。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { fileIo as fs, WriteOptions } from '@kit.CoreFileKit';
3. let filePath = pathDir + "/test.txt";
4. let file = fs.openSync(filePath, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE);
5. let randomAccessFile = fs.createRandomAccessFileSync(file);
6. let bufferLength: number = 4096;
7. let writeOption: WriteOptions = {
8. offset: 1,
9. length: 5,
10. encoding: 'utf-8'
11. };
12. let arrayBuffer = new ArrayBuffer(bufferLength);
13. randomAccessFile.write(arrayBuffer, writeOption).then((bytesWritten: number) => {
14. console.info("randomAccessFile bytesWritten: " + bytesWritten);
15. }).catch((err: BusinessError) => {
16. console.error("create randomAccessFile failed with error message: " + err.message + ", error code: " + err.code);
17. }).finally(() => {
18. randomAccessFile.close();
19. fs.closeSync(file);
20. });
```

### write10+

支持设备PhonePC/2in1TabletTVWearable

write(buffer: ArrayBuffer | string, options?: WriteOptions, callback: AsyncCallback<number>): void

将数据写入文件，使用callback异步回调。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| buffer | ArrayBuffer | string | 是 | 待写入文件的数据，可来自缓冲区或字符串。 |
| options | [WriteOptions](js-apis-file-fs.md#writeoptions11) | 否 | 支持如下选项：  - length，number类型，表示期望写入数据的长度。可选，默认为缓冲区长度。  - offset，number类型，表示期望写入文件位置（基于当前filePointer加上offset的位置）。可选，默认从偏移指针（filePointer）开始写。  - encoding，string类型，当数据是string类型时有效，表示数据的编码方式，默认 'utf-8'。仅支持 'utf-8'。 |
| callback | AsyncCallback<number> | 是 | 异步写入完成后执行的回调函数。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { fileIo as fs, WriteOptions } from '@kit.CoreFileKit';
3. let filePath = pathDir + "/test.txt";
4. let file = fs.openSync(filePath, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE);
5. let randomAccessFile = fs.createRandomAccessFileSync(file);
6. let bufferLength: number = 4096;
7. let writeOption: WriteOptions = {
8. offset: 1,
9. length: bufferLength,
10. encoding: 'utf-8'
11. };
12. let arrayBuffer = new ArrayBuffer(bufferLength);
13. randomAccessFile.write(arrayBuffer, writeOption, (err: BusinessError, bytesWritten: number) => {
14. if (err) {
15. console.error("write failed with error message: " + err.message + ", error code: " + err.code);
16. } else {
17. if (bytesWritten) {
18. console.info("write succeed and size is:" + bytesWritten);
19. }
20. }
21. randomAccessFile.close();
22. fs.closeSync(file);
23. });
```

### writeSync10+

支持设备PhonePC/2in1TabletTVWearable

writeSync(buffer: ArrayBuffer | string, options?: WriteOptions): number

以同步方法将数据写入文件。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| buffer | ArrayBuffer | string | 是 | 待写入文件的数据，可来自缓冲区或字符串。 |
| options | [WriteOptions](js-apis-file-fs.md#writeoptions11) | 否 | 支持如下选项：  - length，number类型，表示期望写入数据的长度。可选，默认缓冲区长度。  - offset，number类型，表示期望写入文件位置（基于当前filePointer加上offset的位置）。可选，默认从偏移指针（filePointer）开始写。  - encoding，string类型，当数据是string类型时有效，表示数据的编码方式，默认 'utf-8'。仅支持 'utf-8'。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 实际写入的长度。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { fileIo as fs, WriteOptions } from '@kit.CoreFileKit';
2. let filePath = pathDir + "/test.txt";
3. let randomAccessFile = fs.createRandomAccessFileSync(filePath, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE);
4. let writeOption: WriteOptions = {
5. offset: 5,
6. length: 5,
7. encoding: 'utf-8'
8. };
9. let bytesWritten = randomAccessFile.writeSync("hello, world", writeOption);
10. randomAccessFile.close();
```

### read10+

支持设备PhonePC/2in1TabletTVWearable

read(buffer: ArrayBuffer, options?: ReadOptions): Promise<number>

从文件读取数据，使用promise异步回调。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| buffer | ArrayBuffer | 是 | 用于读取文件的缓冲区。 |
| options | [ReadOptions](js-apis-file-fs.md#readoptions11) | 否 | 支持如下选项：  - length，number类型，表示期望读取数据的长度。可选，默认为缓冲区长度。  - offset，number类型，表示期望读取文件位置（基于当前filePointer加上offset的位置）。可选，默认从偏移指针（filePointer）开始读。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<number> | Promise对象。返回读取的结果。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { fileIo as fs, ReadOptions } from '@kit.CoreFileKit';
3. let filePath = pathDir + "/test.txt";
4. let file = fs.openSync(filePath, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE);
5. let randomAccessFile = fs.createRandomAccessFileSync(file);
6. let bufferLength: number = 4096;
7. let readOption: ReadOptions = {
8. offset: 1,
9. length: 5
10. };
11. let arrayBuffer = new ArrayBuffer(bufferLength);
12. randomAccessFile.read(arrayBuffer, readOption).then((readLength: number) => {
13. console.info("randomAccessFile readLength: " + readLength);
14. }).catch((err: BusinessError) => {
15. console.error("create randomAccessFile failed with error message: " + err.message + ", error code: " + err.code);
16. }).finally(() => {
17. randomAccessFile.close();
18. fs.closeSync(file);
19. });
```

### read10+

支持设备PhonePC/2in1TabletTVWearable

read(buffer: ArrayBuffer, options?: ReadOptions, callback: AsyncCallback<number>): void

从文件读取数据，使用callback异步回调。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| buffer | ArrayBuffer | 是 | 用于读取文件的缓冲区。 |
| options | [ReadOptions](js-apis-file-fs.md#readoptions11) | 否 | 支持如下选项：  - length，number类型，表示读取数据的长度。可选，默认为缓冲区长度。  - offset，number类型，表示读取文件位置（基于当前filePointer加上offset的位置）。可选，默认从filePointer开始读。 |
| callback | AsyncCallback<number> | 是 | 异步读取完成后的回调。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { fileIo as fs, ReadOptions } from '@kit.CoreFileKit';
3. let filePath = pathDir + "/test.txt";
4. let file = fs.openSync(filePath, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE);
5. let randomAccessFile = fs.createRandomAccessFileSync(file);
6. let length: number = 20;
7. let readOption: ReadOptions = {
8. offset: 1,
9. length: 5
10. };
11. let arrayBuffer = new ArrayBuffer(length);
12. randomAccessFile.read(arrayBuffer, readOption, (err: BusinessError, readLength: number) => {
13. if (err) {
14. console.error("read failed with error message: " + err.message + ", error code: " + err.code);
15. } else {
16. if (readLength) {
17. console.info("read succeed and size is:" + readLength);
18. }
19. }
20. randomAccessFile.close();
21. fs.closeSync(file);
22. });
```

### readSync10+

支持设备PhonePC/2in1TabletTVWearable

readSync(buffer: ArrayBuffer, options?: ReadOptions): number

以同步方法从文件读取数据。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| buffer | ArrayBuffer | 是 | 用于读取文件的缓冲区。 |
| options | [ReadOptions](js-apis-file-fs.md#readoptions11) | 否 | 支持如下选项：  - length，number类型，表示期望读取数据的长度。可选，默认缓冲区长度。  - offset，number类型，表示期望读取文件位置（基于当前filePointer加上offset的位置）。可选，默认从偏移指针（filePointer）开始读。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 实际读取的长度。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let file = fs.openSync(filePath, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE);
3. let randomAccessFile = fs.createRandomAccessFileSync(file);
4. let length: number = 4096;
5. let arrayBuffer = new ArrayBuffer(length);
6. let readLength = randomAccessFile.readSync(arrayBuffer);
7. randomAccessFile.close();
8. fs.closeSync(file);
```

### getReadStream12+

支持设备PhonePC/2in1TabletTVWearable

getReadStream(): ReadStream

获取当前 RandomAccessFile 的一个 ReadStream 实例。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [ReadStream](js-apis-file-fs.md#readstream12) | 文件可读流。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. const filePath = pathDir + "/test.txt";
2. const randomAccessFile = fs.createRandomAccessFileSync(filePath, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE);
3. const rs = randomAccessFile.getReadStream();
4. rs.close();
5. randomAccessFile.close();
```

### getWriteStream12+

支持设备PhonePC/2in1TabletTVWearable

getWriteStream(): WriteStream

获取当前 RandomAccessFile 的一个 WriteStream 实例。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [WriteStream](js-apis-file-fs.md#writestream12) | 文件可写流。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. const filePath = pathDir + "/test.txt";
2. const randomAccessFile = fs.createRandomAccessFileSync(filePath, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE);
3. const ws = randomAccessFile.getWriteStream();
4. ws.close();
5. randomAccessFile.close();
```

## Watcher10+

支持设备PhonePC/2in1TabletTVWearable

文件目录变化监听对象。由createWatcher接口获得。

### start10+

支持设备PhonePC/2in1TabletTVWearable

start(): void

开启监听。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let watcher = fs.createWatcher(filePath, 0xfff, () => {});
3. watcher.start();
4. watcher.stop();
```

### stop10+

支持设备PhonePC/2in1TabletTVWearable

stop(): void

停止监听并移除Watcher对象。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + "/test.txt";
2. let watcher = fs.createWatcher(filePath, 0xfff, () => {});
3. watcher.start();
4. watcher.stop();
```

## OpenMode

支持设备PhonePC/2in1TabletTVWearable

open接口flags参数常量。文件打开标签。

**系统能力**：SystemCapability.FileManagement.File.FileIO

| 名称 | 类型 | 值 | 说明 |
| --- | --- | --- | --- |
| READ_ONLY | number | 0o0 | 只读打开。  **元服务API**：从API version 11开始，该接口支持在元服务中使用。 |
| WRITE_ONLY | number | 0o1 | 只写打开。  **元服务API**：从API version 11开始，该接口支持在元服务中使用。 |
| READ_WRITE | number | 0o2 | 读写打开。  **元服务API**：从API version 11开始，该接口支持在元服务中使用。 |
| CREATE | number | 0o100 | 若文件不存在，则创建文件。  **元服务API**：从API version 11开始，该接口支持在元服务中使用。 |
| TRUNC | number | 0o1000 | 如果文件存在且以只写或读写的方式打开，则将其长度裁剪为零。  **元服务API**：从API version 11开始，该接口支持在元服务中使用。 |
| APPEND | number | 0o2000 | 以追加方式打开，后续写将追加到文件末尾。  **元服务API**：从API version 11开始，该接口支持在元服务中使用。 |
| NONBLOCK | number | 0o4000 | 如果path指向FIFO、块特殊文件或字符特殊文件，则本次打开及后续 IO 进行非阻塞操作。 |
| DIR | number | 0o200000 | 如果path不指向目录，则出错。 |
| NOFOLLOW | number | 0o400000 | 如果path指向符号链接，则出错。 |
| SYNC | number | 0o4010000 | 以同步IO的方式打开文件。 |

## Filter10+

支持设备PhonePC/2in1TabletTVWearable

文件过滤配置项，支持listFile接口使用。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

| 名称 | 类型 | 必选 | 说明 |
| --- | --- | --- | --- |
| suffix | Array<string> | 否 | 文件后缀名完全匹配，各个关键词OR关系。 |
| displayName | Array<string> | 否 | 文件名模糊匹配，各个关键词OR关系。当前仅支持通配符\*。 |
| mimeType | Array<string> | 否 | mime类型完全匹配，各个关键词OR关系。预留字段，暂不支持使用。 |
| fileSizeOver | number | 否 | 文件大小匹配，大于指定大小的文件。 |
| lastModifiedAfter | number | 否 | 文件最近修改时间匹配，在指定时间点及之后的文件。 |
| excludeMedia | boolean | 否 | 是否排除Media中已有的文件。true：排除Media中已有的文件；false：不排除Media中已有的文件。 |

## ConflictFiles10+

支持设备PhonePC/2in1TabletTVWearable

冲突文件信息，支持copyDir及moveDir接口使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| srcFile | string | 源冲突文件路径。 |
| destFile | string | 目标冲突文件路径。 |

## Options11+

支持设备PhonePC/2in1TabletTVWearable

可选项类型，支持readLines接口使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| encoding | string | 文件编码方式。可选项。 |

## WhenceType11+

支持设备PhonePC/2in1TabletTVWearable

枚举，文件偏移指针相对偏移位置类型，支持lseek接口使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

| 名称 | 值 | 说明 |
| --- | --- | --- |
| SEEK_SET | 0 | 文件起始位置处。 |
| SEEK_CUR | 1 | 当前文件偏移指针位置处。 |
| SEEK_END | 2 | 文件末尾位置处。 |

## LocationType11+

支持设备PhonePC/2in1TabletTVWearable

枚举，文件位置，表示该文件是否在本地或者云端存在。

**系统能力**：SystemCapability.FileManagement.File.FileIO

| 名称 | 值 | 说明 |
| --- | --- | --- |
| LOCAL | 1 | 文件在本地存在。 |
| CLOUD | 2 | 文件在云端存在。 |

## AccessModeType12+

支持设备PhonePC/2in1TabletTVWearable

枚举，表示需要校验的具体权限。若不填，默认校验文件是否存在。

**元服务API**：从API version 12开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

| 名称 | 值 | 说明 |
| --- | --- | --- |
| EXIST | 0 | 文件是否存在。 |
| WRITE | 2 | 文件是否具有写入权限。 |
| READ | 4 | 文件是否具有读取权限。 |
| READ_WRITE | 6 | 文件是否具有读写权限。 |

## AccessFlagType12+

支持设备PhonePC/2in1TabletTVWearable

枚举，表示需要校验的文件位置。

**系统能力**：SystemCapability.FileManagement.File.FileIO

| 名称 | 值 | 说明 |
| --- | --- | --- |
| LOCAL | 0 | 文件是否在本地。 |

## ReadOptions11+

支持设备PhonePC/2in1TabletTVWearable

可选项类型，支持read接口使用。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

| 名称 | 类型 | 必选 | 说明 |
| --- | --- | --- | --- |
| length | number | 否 | 期望读取数据的长度，单位为字节。可选，默认缓冲区长度。 |
| offset | number | 否 | 期望读取文件位置，单位为字节（基于当前filePointer加上offset的位置）。可选，默认从偏移指针（filePointer）开始读。 |

## ReadTextOptions11+

支持设备PhonePC/2in1TabletTVWearable

可选项类型，支持readText接口使用，ReadTextOptions继承至[ReadOptions](js-apis-file-fs.md#readoptions11)。

**系统能力**：SystemCapability.FileManagement.File.FileIO

| 名称 | 类型 | 必选 | 说明 |
| --- | --- | --- | --- |
| length | number | 否 | 期望读取数据的长度，单位为字节。可选，默认文件长度。 |
| offset | number | 否 | 期望读取文件的位置，单位为字节。可选，默认从当前位置开始读取。 |
| encoding | string | 否 | 当数据是 string 类型时有效，表示数据的编码方式，默认 'utf-8'，仅支持 'utf-8'。  **元服务API**：从API version 11开始，该接口支持在元服务中使用。 |

## WriteOptions11+

支持设备PhonePC/2in1TabletTVWearable

可选项类型，支持write接口使用，WriteOptions继承至[Options](js-apis-file-fs.md#options11)。

**系统能力**：SystemCapability.FileManagement.File.FileIO

| 名称 | 类型 | 必选 | 说明 |
| --- | --- | --- | --- |
| length | number | 否 | 期望写入数据的长度，单位为字节。可选，默认缓冲区长度。  **元服务API**：从API version 11开始，该接口支持在元服务中使用。 |
| offset | number | 否 | 期望写入文件位置，单位为字节（基于当前filePointer加上offset的位置）。可选，默认从偏移指针（filePointer）开始写。  **元服务API**：从API version 11开始，该接口支持在元服务中使用。 |
| encoding | string | 否 | 当数据是string类型时有效，表示数据的编码方式。默认 'utf-8'。仅支持 'utf-8'。 |

## ListFileOptions11+

支持设备PhonePC/2in1TabletTVWearable

可选项类型，支持listFile接口使用。

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

| 名称 | 类型 | 必选 | 说明 |
| --- | --- | --- | --- |
| recursion | boolean | 否 | 是否递归子目录下文件名。可选，默认为false。当recursion为false时，返回当前目录下满足过滤要求的文件名及目录名。当recursion为true时，返回此目录下所有满足过滤要求的文件的相对路径（以/开头）。 |
| listNum | number | 否 | 列出文件名数量。可选，当设置0时，列出所有文件，默认为0。 |
| filter | [Filter](js-apis-file-fs.md#filter10) | 否 | 文件过滤配置项。 可选，设置过滤条件。 |

## ReadStream12+

支持设备PhonePC/2in1TabletTVWearable

文件可读流，需要先通过[fs.createReadStream](js-apis-file-fs.md#fscreatereadstream12)方法来构建一个ReadStream实例。ReadStream继承自数据流基类[stream](js-apis-stream.md#readable)。

**规格**：ReadStream读到的数据为解码后的字符串，其编码格式当前仅支持'utf-8'。

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| bytesRead | number | 是 | 否 | 可读流已经读取的字节数。 |
| path | string | 是 | 否 | 当前可读流对应的文件路径。 |

### Seek12+

支持设备PhonePC/2in1TabletTVWearable

seek(offset: number, whence?: WhenceType): number

调整可读流偏移指针位置。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| offset | number | 是 | 相对偏移位置，单位为字节。 |
| whence | [WhenceType](js-apis-file-fs.md#whencetype11) | 否 | 偏移指针相对位置类型。默认值：SEEK_SET，文件起始位置处。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 当前可读流偏移指针位置（相对于文件头的偏移量，单位为字节）。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. const filePath = pathDir + "/test.txt";
2. const rs = fs.createReadStream(filePath);
3. const curOff = rs.seek(5, fs.WhenceType.SEEK_SET);
4. console.info(`current offset is ${curOff}`);
5. rs.close();
```

### close12+

支持设备PhonePC/2in1TabletTVWearable

close(): void

关闭可读流。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. const filePath = pathDir + "/test.txt";
2. const rs = fs.createReadStream(filePath);
3. rs.close();
```

## WriteStream12+

支持设备PhonePC/2in1TabletTVWearable

文件可写流，需要先通过[fs.createWriteStream](js-apis-file-fs.md#fscreatewritestream12)方法来构建一个WriteStream实例。WriteStream继承自数据流基类[stream](js-apis-stream.md#writable)。

### 属性

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| bytesWritten | number | 是 | 否 | 可写流已经写入的字节数。 |
| path | string | 是 | 否 | 当前可写流对应的文件路径。 |

### Seek12+

支持设备PhonePC/2in1TabletTVWearable

seek(offset: number, whence?: WhenceType): number;

调整可写流的偏移指针位置。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| offset | number | 是 | 相对偏移位置，单位为字节。 |
| whence | [WhenceType](js-apis-file-fs.md#whencetype11) | 否 | 偏移指针相对位置类型。默认值：SEEK_SET，文件起始位置处。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 当前可写流偏移指针位置（相对于文件头的偏移量，单位为字节）。 |

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. const filePath = pathDir + "/test.txt";
2. const ws = fs.createWriteStream(filePath);
3. const curOff = ws.seek(5, fs.WhenceType.SEEK_SET);
4. console.info(`current offset is ${curOff}`);
5. ws.close();
```

### close12+

支持设备PhonePC/2in1TabletTVWearable

close(): void

关闭可写流。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**错误码：**

接口抛出错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. const filePath = pathDir + "/test.txt";
2. const ws = fs.createWriteStream(filePath);
3. ws.close();
```

## RandomAccessFileOptions12+

支持设备PhonePC/2in1TabletTVWearable

可选项类型，支持 createRandomAccessFile 接口使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

| 名称 | 类型 | 必选 | 说明 |
| --- | --- | --- | --- |
| start | number | 否 | 表示期望读取文件的位置，单位为字节。可选，默认从当前位置开始读。 |
| end | number | 否 | 表示期望读取结束的位置，单位为字节。可选，默认文件末尾。 |

## ReadStreamOptions12+

支持设备PhonePC/2in1TabletTVWearable

可选项类型，支持 createReadStream 接口使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

| 名称 | 类型 | 必选 | 说明 |
| --- | --- | --- | --- |
| start | number | 否 | 表示期望读取文件的位置，单位为字节。可选，默认从当前位置开始读。 |
| end | number | 否 | 表示期望读取结束的位置，单位为字节。可选，默认文件末尾。 |

## WriteStreamOptions12+

支持设备PhonePC/2in1TabletTVWearable

可选项类型，支持 createWriteStream 接口使用。

**系统能力**：SystemCapability.FileManagement.File.FileIO

| 名称 | 类型 | 必选 | 说明 |
| --- | --- | --- | --- |
| start | number | 否 | 表示期望写入文件的位置，单位为字节。可选，默认文件起始位置。 |
| mode | number | 否 | 创建文件可写流的[选项](js-apis-file-fs.md#openmode)，必须指定如下选项中的一个，默认只写方式创建：  - OpenMode.READ_ONLY(0o0)：只读。  - OpenMode.WRITE_ONLY(0o1)：只写。  - OpenMode.READ_WRITE(0o2)：读写。  给定如下功能选项，以按位或的方式追加，默认不给定任何额外选项：  - OpenMode.CREATE(0o100)：若文件不存在，则创建文件。  - OpenMode.TRUNC(0o1000)：如果文件存在且文件具有写权限，则将其长度裁剪为零。  - OpenMode.APPEND(0o2000)：以追加方式打开，后续写将追加到文件末尾。  - OpenMode.NONBLOCK(0o4000)：如果path指向FIFO、块特殊文件或字符特殊文件，则本次打开及后续 IO 进行非阻塞操作。  - OpenMode.DIR(0o200000)：如果path不指向目录，则出错。不允许附加写权限。  - OpenMode.NOFOLLOW(0o400000)：如果path指向符号链接，则出错。  - OpenMode.SYNC(0o4010000)：以同步IO的方式打开文件。 |
