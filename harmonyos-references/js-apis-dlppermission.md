---
title: '@ohos.dlpPermission (数据防泄漏)-ArkTS API-Data Protection Kit（数据保护服务）-安全-系统 -
  华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-dlppermission
generated: '2025-10-18 11:08:47'
---

数据防泄漏（DLP）是系统提供的系统级的数据防泄漏解决方案，提供跨设备的文件的权限管理、加密存储、授权访问等能力。

说明

- 本模块首批接口从API version 10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- @ohos.dlpPermission归属的Kit已由'DataLossPreventionKit'变更为'DataProtectionKit'，建议开发者使用新模块名'@kit.DataProtectionKit'完成模块导入。如果使用'@kit.DataLossPreventionKit'导入，仅能调用改名前的接口，无法使用新增接口。

## 导入模块

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission }
from '@kit.DataProtectionKit';
```

## dlpPermission.isDLPFile

支持设备PhonePC/2in1TabletTV

isDLPFile(fd: number): Promise<boolean>

根据文件的fd，查询该文件是否是DLP文件。使用Promise方式异步返回结果。

**系统能力：** SystemCapability.Security.DataLossPrevention

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fd | number | 是 | 待查询文件的fd（文件描述符）。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象。返回true表示是DLP文件，返回false表示非DLP文件。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 19100001 | Invalid parameter value. |
| 19100011 | The system ability works abnormally. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { fileIo } from '@kit.CoreFileKit';
3. import { BusinessError } from '@kit.BasicServicesKit';

5. let uri = "file://docs/storage/Users/currentUser/Desktop/test.txt.dlp";
6. let file: number | undefined = undefined;
7. try {
8. file = fileIo.openSync(uri).fd;
9. let res = dlpPermission.isDLPFile(file); // 是否加密DLP文件。
10. console.info('res', res);
11. } catch (err) {
12. console.error('error', (err as BusinessError).code, (err as BusinessError).message); // 失败报错。
13. } finally {
14. if (file !== undefined) {
15. fileIo.closeSync(file);
16. }
17. }
```

## dlpPermission.isDLPFile

支持设备PhonePC/2in1TabletTV

isDLPFile(fd: number, callback: AsyncCallback<boolean>): void

根据文件的fd，查询该文件是否是DLP文件。使用callback方式异步返回结果。

**系统能力：** SystemCapability.Security.DataLossPrevention

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fd | number | 是 | 待查询文件的fd（文件描述符）。 |
| callback | AsyncCallback<boolean> | 是 | 回调函数。返回true表示是DLP文件，返回false表示非DLP文件。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 19100001 | Invalid parameter value. |
| 19100011 | The system ability works abnormally. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { fileIo } from '@kit.CoreFileKit';
3. import { BusinessError } from '@kit.BasicServicesKit';

5. let uri = "file://docs/storage/Users/currentUser/Desktop/test.txt.dlp";
6. let file: number | undefined = undefined;
7. try {
8. file = fileIo.openSync(uri).fd;
9. dlpPermission.isDLPFile(file, (err, res) => {
10. if (err != undefined) {
11. console.error('isDLPFile error,', err.code, err.message);
12. } else {
13. console.info('res', res);
14. }
15. fileIo.closeSync(file);
16. });
17. } catch (err) {
18. console.error('isDLPFile error,', (err as BusinessError).code, (err as BusinessError).message);
19. if (file !== undefined) {
20. fileIo.closeSync(file);
21. }
22. }
```

## dlpPermission.getDLPPermissionInfo

支持设备PhonePC/2in1TabletTV

getDLPPermissionInfo(): Promise<DLPPermissionInfo>

查询当前DLP沙箱的权限信息。使用Promise方式异步返回结果。

**系统能力：** SystemCapability.Security.DataLossPrevention

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[DLPPermissionInfo](js-apis-dlppermission.md#dlppermissioninfo)> | Promise对象。返回查询的DLP文件的权限信息，无异常则表明查询成功。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19100001 | Invalid parameter value. |
| 19100006 | No permission to call this API, which is available only for DLP sandbox applications. |
| 19100011 | The system ability works abnormally. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. async function ExampleFunction() {
5. try {
6. dlpPermission.isInSandbox().then(async (inSandbox) => { // 是否在沙箱内。
7. if (inSandbox) {
8. let res: dlpPermission.DLPPermissionInfo = await dlpPermission.getDLPPermissionInfo(); // 获取当前权限信息。
9. console.info('res', JSON.stringify(res));
10. }
11. });
12. } catch (err) {
13. console.error('error', (err as BusinessError).code, (err as BusinessError).message); // 失败报错。
14. }
15. }
```

## dlpPermission.getDLPPermissionInfo

支持设备PhonePC/2in1TabletTV

getDLPPermissionInfo(callback: AsyncCallback<DLPPermissionInfo>): void

查询当前DLP沙箱的权限信息。使用callback方式异步返回结果。

**系统能力：** SystemCapability.Security.DataLossPrevention

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<[DLPPermissionInfo](js-apis-dlppermission.md#dlppermissioninfo)> | 是 | 回调函数。err为undefined时表示查询成功；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Incorrect parameter types. |
| 19100001 | Invalid parameter value. |
| 19100006 | No permission to call this API, which is available only for DLP sandbox applications. |
| 19100011 | The system ability works abnormally. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { fileIo } from '@kit.CoreFileKit';
3. import { BusinessError } from '@kit.BasicServicesKit';

5. try {
6. dlpPermission.isInSandbox().then((inSandbox) => { // 是否在沙箱内。
7. if (inSandbox) {
8. dlpPermission.getDLPPermissionInfo((err, res) => {
9. if (err != undefined) {
10. console.error('getDLPPermissionInfo error,', err.code, err.message);
11. } else {
12. console.info('res', JSON.stringify(res));
13. }
14. }); // 获取当前权限信息。
15. }
16. });
17. } catch (err) {
18. console.error('getDLPPermissionInfo error,', (err as BusinessError).code, (err as BusinessError).message);
19. }
```

## dlpPermission.getOriginalFileName

支持设备PhonePC/2in1TabletTV

getOriginalFileName(fileName: string): string

获取指定DLP文件名的原始文件名。接口为同步接口。

**系统能力：** SystemCapability.Security.DataLossPrevention

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| fileName | string | 是 | 指定要查询的文件名。不超过255字节。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 返回DLP文件的原始文件名。例如：DLP文件名为test.txt.dlp，则返回的原始文件名为test.txt。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19100001 | Invalid parameter value. |
| 19100011 | The system ability works abnormally. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. let res = dlpPermission.getOriginalFileName('test.txt.dlp'); // 获取原始文件名。
6. console.info('res', res);
7. } catch (err) {
8. console.error('error', (err as BusinessError).code, (err as BusinessError).message); // 失败报错。
9. }
```

## dlpPermission.getDLPSuffix

支持设备PhonePC/2in1TabletTV

getDLPSuffix(): string

获取DLP文件扩展名。接口为同步接口。

**系统能力：** SystemCapability.Security.DataLossPrevention

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 返回DLP文件扩展名。例如：原文件"text.txt"，加密后的DLP文件名为"test.txt.dlp"，返回拓展名为".dlp"。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19100011 | The system ability works abnormally. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. let res = dlpPermission.getDLPSuffix(); // 获取DLP拓展名。
6. console.info('res', res);
7. } catch (err) {
8. console.error('error', (err as BusinessError).code, (err as BusinessError).message); // 失败报错。
9. }
```

## dlpPermission.on('openDLPFile')

支持设备PhonePC/2in1TabletTV

on(type: 'openDLPFile', listener: Callback<AccessedDLPFileInfo>): void

监听打开DLP文件。在当前应用的沙箱应用打开DLP文件时，通知当前应用。

**系统能力：** SystemCapability.Security.DataLossPrevention

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | 'openDLPFile' | 是 | 监听事件类型。固定值为'openDLPFile'：打开DLP文件事件。 |
| listener | Callback<[AccessedDLPFileInfo](js-apis-dlppermission.md#accesseddlpfileinfo)> | 是 | DLP文件打开事件的回调。在当前应用的沙箱应用打开DLP文件时，通知当前应用。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 19100001 | Invalid parameter value. |
| 19100007 | No permission to call this API, which is available only for non-DLP sandbox applications. |
| 19100011 | The system ability works abnormally. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. dlpPermission.on('openDLPFile', (info: dlpPermission.AccessedDLPFileInfo) => {
6. console.info('openDlpFile event', info.uri, info.lastOpenTime)
7. }); // 订阅。
8. } catch (err) {
9. console.error('error', (err as BusinessError).code, (err as BusinessError).message); // 失败报错。
10. }
```

## dlpPermission.off('openDLPFile')

支持设备PhonePC/2in1TabletTV

off(type: 'openDLPFile', listener?: Callback<AccessedDLPFileInfo>): void

取消监听打开DLP文件。在当前应用的沙箱应用打开DLP文件时，取消通知当前应用。

**系统能力：** SystemCapability.Security.DataLossPrevention

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| type | 'openDLPFile' | 是 | 监听事件类型。固定值为'openDLPFile'：打开DLP文件事件。 |
| listener | Callback<[AccessedDLPFileInfo](js-apis-dlppermission.md#accesseddlpfileinfo)> | 否 | DLP文件被打开的事件的回调。在当前应用的沙箱应用打开DLP文件时，取消通知当前应用。默认为空，表示取消该类型事件的所有回调。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. 3. Parameter verification failed. |
| 19100001 | Invalid parameter value. |
| 19100007 | No permission to call this API, which is available only for non-DLP sandbox applications. |
| 19100011 | The system ability works abnormally. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. dlpPermission.off('openDLPFile', (info: dlpPermission.AccessedDLPFileInfo) => {
6. console.info('openDlpFile event', info.uri, info.lastOpenTime)
7. }); // 取消订阅。
8. } catch (err) {
9. console.error('error', (err as BusinessError).code, (err as BusinessError).message); // 失败报错。
10. }
```

## dlpPermission.isInSandbox

支持设备PhonePC/2in1TabletTV

isInSandbox(): Promise<boolean>

查询当前应用是否运行在DLP沙箱环境。使用Promise方式异步返回结果。

**系统能力：** SystemCapability.Security.DataLossPrevention

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象。返回true表示当前应用运行在沙箱中，返回false表示当前应用不是运行在沙箱中。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19100001 | Invalid parameter value. |
| 19100011 | The system ability works abnormally. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. let inSandbox = dlpPermission.isInSandbox(); // 是否在沙箱内。
6. console.info('res', inSandbox);
7. } catch (err) {
8. console.error('error', (err as BusinessError).code, (err as BusinessError).message); // 失败报错。
9. }
```

## dlpPermission.isInSandbox

支持设备PhonePC/2in1TabletTV

isInSandbox(callback: AsyncCallback<boolean>): void

查询当前应用是否运行在DLP沙箱环境。使用callback方式异步返回结果。

**系统能力：** SystemCapability.Security.DataLossPrevention

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<boolean> | 是 | 回调函数。err为undefined时表示查询成功；否则为错误对象。返回true表示当前应用运行在沙箱中，返回false表示当前应用不是运行在沙箱中。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Incorrect parameter types. |
| 19100001 | Invalid parameter value. |
| 19100011 | The system ability works abnormally. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. dlpPermission.isInSandbox((err, data) => {
6. if (err) {
7. console.error('isInSandbox error,', err.code, err.message);
8. } else {
9. console.info('isInSandbox, data', JSON.stringify(data));
10. }
11. }); // 是否在沙箱内。
12. } catch (err) {
13. console.error('isInSandbox error,', (err as BusinessError).code, (err as BusinessError).message);
14. }
```

## dlpPermission.getDLPSupportedFileTypes

支持设备PhonePC/2in1TabletTV

getDLPSupportedFileTypes(): Promise<Array<string>>

查询当前可支持权限设置和校验的文件扩展名类型列表。使用Promise方式异步返回结果。

**系统能力：** SystemCapability.Security.DataLossPrevention

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Array<string>> | Promise对象。返回当前可支持权限设置和校验的文件扩展名类型列表。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19100001 | Invalid parameter value. |
| 19100011 | The system ability works abnormally. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. let res = dlpPermission.getDLPSupportedFileTypes(); // 获取支持DLP的文件类型。
6. console.info('res', JSON.stringify(res));
7. } catch (err) {
8. console.error('error', (err as BusinessError).code, (err as BusinessError).message); // 失败报错。
9. }
```

## dlpPermission.getDLPSupportedFileTypes

支持设备PhonePC/2in1TabletTV

getDLPSupportedFileTypes(callback: AsyncCallback<Array<string>>): void

查询当前可支持权限设置和校验的文件扩展名类型列表。使用callback方式异步返回结果。

**系统能力：** SystemCapability.Security.DataLossPrevention

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<Array<string>> | 是 | 回调函数。err为undefined时表示查询成功；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Incorrect parameter types. |
| 19100001 | Invalid parameter value. |
| 19100011 | The system ability works abnormally. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. dlpPermission.getDLPSupportedFileTypes((err, res) => {
6. if (err != undefined) {
7. console.error('getDLPSupportedFileTypes error,', err.code, err.message);
8. } else {
9. console.info('res', JSON.stringify(res));
10. }
11. }); // 获取支持DLP的文件类型。
12. } catch (err) {
13. console.error('getDLPSupportedFileTypes error,', (err as BusinessError).code, (err as BusinessError).message);
14. }
```

## dlpPermission.setRetentionState

支持设备PhonePC/2in1TabletTV

setRetentionState(docUris: Array<string>): Promise<void>

打开DLP文件时自动安装沙箱，关闭DLP文件时自动卸载沙箱。设置沙箱保留状态时DLP文件关闭时自动卸载暂时失效。使用Promise方式异步返回结果。

**系统能力：** SystemCapability.Security.DataLossPrevention

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| docUris | Array<string> | 是 | 表示需要设置保留状态的文件uri列表。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 19100001 | Invalid parameter value. |
| 19100006 | No permission to call this API, which is available only for DLP sandbox applications. |
| 19100011 | The system ability works abnormally. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. async function ExampleFunction() {
5. let uri = "file://docs/storage/Users/currentUser/Desktop/test.txt.dlp";
6. try {
7. let inSandbox = await dlpPermission.isInSandbox(); // 是否在沙箱内。
8. if (inSandbox) {
9. dlpPermission.setRetentionState([uri]); // 设置沙箱保留。
10. }
11. } catch (err) {
12. console.error('error', (err as BusinessError).code, (err as BusinessError).message); // 失败报错。
13. }
14. }
```

## dlpPermission.setRetentionState

支持设备PhonePC/2in1TabletTV

setRetentionState(docUris: Array<string>, callback: AsyncCallback<void>): void

打开DLP文件时自动安装沙箱，关闭DLP文件时自动卸载沙箱。设置沙箱保留状态时DLP文件关闭时自动卸载暂时失效。使用callback方式异步返回结果。

**系统能力：** SystemCapability.Security.DataLossPrevention

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| docUris | Array<string> | 是 | 表示需要设置保留状态的文件uri列表。Array不限长度，每个string不超过4095字节。 |
| callback | AsyncCallback<void> | 是 | 回调函数。err为undefined时表示设置成功；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 19100001 | Invalid parameter value. |
| 19100006 | No permission to call this API, which is available only for DLP sandbox applications. |
| 19100011 | The system ability works abnormally. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let uri = "file://docs/storage/Users/currentUser/Desktop/test.txt.dlp";
5. try {
6. dlpPermission.setRetentionState([uri], (err, res) => {
7. if (err != undefined) {
8. console.error('setRetentionState error,', err.code, err.message);
9. } else {
10. console.info('setRetentionState success');
11. console.info('res', JSON.stringify(res));
12. }
13. }); // 设置沙箱保留。
14. } catch (err) {
15. console.error('setRetentionState error,', (err as BusinessError).code, (err as BusinessError).message);
16. }
```

## dlpPermission.cancelRetentionState

支持设备PhonePC/2in1TabletTV

cancelRetentionState(docUris: Array<string>): Promise<void>

取消沙箱保留状态即恢复DLP文件关闭时自动卸载沙箱策略。使用Promise方式异步返回结果。

**系统能力：** SystemCapability.Security.DataLossPrevention

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| docUris | Array<string> | 是 | 表示需要设置保留状态的文件uri列表。Array不限长度，每个string不超过4095字节。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 19100001 | Invalid parameter value. |
| 19100011 | The system ability works abnormally. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let uri = "file://docs/storage/Users/currentUser/Desktop/test.txt.dlp";
5. try {
6. dlpPermission.cancelRetentionState([uri]); // 取消沙箱保留。
7. } catch (err) {
8. console.error('error', (err as BusinessError).code, (err as BusinessError).message); // 失败报错。
9. }
```

## dlpPermission.cancelRetentionState

支持设备PhonePC/2in1TabletTV

cancelRetentionState(docUris: Array<string>, callback: AsyncCallback<void>): void

取消沙箱保留状态即恢复DLP文件关闭时自动卸载沙箱策略。使用callback方式异步返回结果。

**系统能力：** SystemCapability.Security.DataLossPrevention

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| docUris | Array<string> | 是 | 表示需要设置保留状态的文件uri列表。Array不限长度，每个string不超过4095字节。 |
| callback | AsyncCallback<void> | 是 | 回调函数。err为undefined时表示设置成功；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 19100001 | Invalid parameter value. |
| 19100011 | The system ability works abnormally. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let uri = "file://docs/storage/Users/currentUser/Desktop/test.txt.dlp";
5. try {
6. dlpPermission.cancelRetentionState([uri], (err, res) => {
7. if (err != undefined) {
8. console.error('cancelRetentionState error,', err.code, err.message);
9. } else {
10. console.info('cancelRetentionState success');
11. }
12. }); // 取消沙箱保留。
13. } catch (err) {
14. console.error('cancelRetentionState error,', (err as BusinessError).code, (err as BusinessError).message);
15. }
```

## dlpPermission.getRetentionSandboxList

支持设备PhonePC/2in1TabletTV

getRetentionSandboxList(bundleName?: string): Promise<Array<RetentionSandboxInfo>>

查询指定应用的保留沙箱信息列表。使用Promise方式异步返回结果。

**系统能力：** SystemCapability.Security.DataLossPrevention

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| bundleName | string | 否 | 指定应用包名。默认为空，查询当前应用的保留沙箱信息列表。最小7字节，最大128字节。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Array<[RetentionSandboxInfo](js-apis-dlppermission.md#retentionsandboxinfo)>> | Promise对象。返回查询的沙箱信息列表。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Incorrect parameter types. |
| 19100001 | Invalid parameter value. |
| 19100007 | No permission to call this API, which is available only for non-DLP sandbox applications. |
| 19100011 | The system ability works abnormally. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. async function ExampleFunction() {
5. try {
6. let res: Array<dlpPermission.RetentionSandboxInfo> = await dlpPermission.getRetentionSandboxList(); // 获取沙箱保留列表。
7. console.info('res', JSON.stringify(res))
8. } catch (err) {
9. console.error('error', (err as BusinessError).code, (err as BusinessError).message); // 失败报错。
10. }
11. }
```

## dlpPermission.getRetentionSandboxList

支持设备PhonePC/2in1TabletTV

getRetentionSandboxList(bundleName: string, callback: AsyncCallback<Array<RetentionSandboxInfo>>): void

查询指定应用的保留沙箱信息列表。使用callback方式异步返回结果。

**系统能力：** SystemCapability.Security.DataLossPrevention

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| bundleName | string | 是 | 指定应用包名。最小7字节，最大128字节。 |
| callback | AsyncCallback<Array<[RetentionSandboxInfo](js-apis-dlppermission.md#retentionsandboxinfo)>> | 是 | 回调函数。err为undefined时表示查询成功；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Incorrect parameter types. |
| 19100001 | Invalid parameter value. |
| 19100007 | No permission to call this API, which is available only for non-DLP sandbox applications. |
| 19100011 | The system ability works abnormally. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. dlpPermission.getRetentionSandboxList("bundleName", (err, res) => {
6. if (err != undefined) {
7. console.error('getRetentionSandboxList error,', err.code, err.message);
8. } else {
9. console.info('res', JSON.stringify(res));
10. }
11. }); // 获取沙箱保留列表。
12. } catch (err) {
13. console.error('getRetentionSandboxList error,', (err as BusinessError).code, (err as BusinessError).message);
14. }
```

## dlpPermission.getRetentionSandboxList

支持设备PhonePC/2in1TabletTV

getRetentionSandboxList(callback: AsyncCallback<Array<RetentionSandboxInfo>>): void

查询指定应用的保留沙箱信息列表。使用callback方式异步返回结果。

**系统能力：** SystemCapability.Security.DataLossPrevention

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<Array<[RetentionSandboxInfo](js-apis-dlppermission.md#retentionsandboxinfo)>> | 是 | 回调函数。err为undefined时表示查询成功；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Incorrect parameter types. |
| 19100001 | Invalid parameter value. |
| 19100007 | No permission to call this API, which is available only for non-DLP sandbox applications. |
| 19100011 | The system ability works abnormally. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. dlpPermission.getRetentionSandboxList((err, res) => {
6. if (err != undefined) {
7. console.error('getRetentionSandboxList error,', err.code, err.message);
8. } else {
9. console.info('res', JSON.stringify(res));
10. }
11. }); // 获取沙箱保留列表。
12. } catch (err) {
13. console.error('getRetentionSandboxList error,', (err as BusinessError).code, (err as BusinessError).message);
14. }
```

## dlpPermission.getDLPFileAccessRecords

支持设备PhonePC/2in1TabletTV

getDLPFileAccessRecords(): Promise<Array<AccessedDLPFileInfo>>

查询最近访问的DLP文件列表。使用Promise方式异步返回结果。

**系统能力：** SystemCapability.Security.DataLossPrevention

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Array<[AccessedDLPFileInfo](js-apis-dlppermission.md#accesseddlpfileinfo)>> | Promise对象。返回最近访问的DLP文件列表。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19100001 | Invalid parameter value. |
| 19100007 | No permission to call this API, which is available only for non-DLP sandbox applications. |
| 19100011 | The system ability works abnormally. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. async function ExampleFunction() {
5. try {
6. let res: Array<dlpPermission.AccessedDLPFileInfo> = await dlpPermission.getDLPFileAccessRecords(); // 获取DLP访问列表。
7. console.info('res', JSON.stringify(res))
8. } catch (err) {
9. console.error('error', (err as BusinessError).code, (err as BusinessError).message); // 失败报错。
10. }
11. }
```

## dlpPermission.getDLPFileAccessRecords

支持设备PhonePC/2in1TabletTV

getDLPFileAccessRecords(callback: AsyncCallback<Array<AccessedDLPFileInfo>>): void

查询最近访问的DLP文件列表。使用callback方式异步返回结果。

**系统能力：** SystemCapability.Security.DataLossPrevention

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | AsyncCallback<Array<[AccessedDLPFileInfo](js-apis-dlppermission.md#accesseddlpfileinfo)>> | 是 | 回调函数。err为undefined时表示查询成功；否则为错误对象。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Incorrect parameter types. |
| 19100001 | Invalid parameter value. |
| 19100007 | No permission to call this API, which is available only for non-DLP sandbox applications. |
| 19100011 | The system ability works abnormally. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. dlpPermission.getDLPFileAccessRecords((err, res) => {
6. if (err != undefined) {
7. console.error('getDLPFileAccessRecords error,', err.code, err.message);
8. } else {
9. console.info('res', JSON.stringify(res));
10. }
11. }); // 获取DLP访问列表。
12. } catch (err) {
13. console.error('getDLPFileAccessRecords error,', (err as BusinessError).code, (err as BusinessError).message);
14. }
```

## dlpPermission.startDLPManagerForResult11+

支持设备PhonePC/2in1TabletTV

startDLPManagerForResult(context: common.UIAbilityContext, want: Want): Promise<DLPManagerResult>

在当前UIAbility界面以无边框形式打开DLP权限管理应用。使用Promise方式异步返回结果。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Security.DataLossPrevention

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| context | [common.UIAbilityContext](js-apis-inner-application-uiabilitycontext.md) | 是 | 当前窗口UIAbility上下文。 |
| want | [Want](js-apis-app-ability-want.md) | 是 | 请求对象。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<[DLPManagerResult](js-apis-dlppermission.md#dlpmanagerresult11)> | Promise对象。打开DLP权限管理应用并退出后的结果。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 19100001 | Invalid parameter value. |
| 19100011 | The system ability works abnormally. |
| 19100016 | The uri field is missing in the want parameter. |
| 19100017 | The displayName field is missing in the want parameter. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { common, Want } from '@kit.AbilityKit';
3. import { UIContext } from '@kit.ArkUI';

5. try {
6. let context = new UIContext().getHostContext() as common.UIAbilityContext; // 获取当前UIAbilityContext。
7. let want: Want = {
8. "uri": "file://docs/storage/Users/currentUser/Desktop/1.txt",
9. "parameters": {
10. "displayName": "1.txt"
11. }
12. }; // 请求参数。
13. dlpPermission.startDLPManagerForResult(context, want).then((res) => {
14. console.info('res.resultCode', res.resultCode);
15. console.info('res.want', JSON.stringify(res.want));
16. }); // 打开DLP权限管理应用。
17. } catch (err) {
18. console.error('error', err.code, err.message); // 失败报错。
19. }
```

## dlpPermission.setSandboxAppConfig11+

支持设备PhonePC/2in1TabletTV

setSandboxAppConfig(configInfo: string): Promise<void>

设置沙箱应用配置信息，使用Promise方式异步返回结果。

**系统能力：** SystemCapability.Security.DataLossPrevention

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| configInfo | string | 是 | 沙箱应用配置信息。长度小于4MB。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 19100001 | Invalid parameter value. |
| 19100007 | No permission to call this API, which is available only for non-DLP sandbox applications. |
| 19100011 | The system ability works abnormally. |
| 19100018 | The application is not authorized. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. dlpPermission.setSandboxAppConfig('configInfo'); // 设置沙箱应用配置信息。
6. } catch (err) {
7. console.error('error', (err as BusinessError).code, (err as BusinessError).message); // 失败报错。
8. }
```

## dlpPermission.cleanSandboxAppConfig11+

支持设备PhonePC/2in1TabletTV

cleanSandboxAppConfig(): Promise<void>

清理沙箱应用配置信息，使用Promise方式异步返回结果。

**系统能力：** SystemCapability.Security.DataLossPrevention

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise对象。无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19100001 | Invalid parameter value. |
| 19100007 | No permission to call this API, which is available only for non-DLP sandbox applications. |
| 19100011 | The system ability works abnormally. |
| 19100018 | The application is not authorized. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. dlpPermission.cleanSandboxAppConfig(); // 清理沙箱应用配置信息。
6. } catch (err) {
7. console.error('error', (err as BusinessError).code, (err as BusinessError).message); // 失败报错。
8. }
```

## dlpPermission.getSandboxAppConfig11+

支持设备PhonePC/2in1TabletTV

getSandboxAppConfig(): Promise<string>

获取沙箱应用配置信息，使用Promise方式异步返回结果。

**系统能力：** SystemCapability.Security.DataLossPrevention

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<string> | Promise对象。返回沙箱应用配置信息。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19100001 | Invalid parameter value. |
| 19100011 | The system ability works abnormally. |
| 19100018 | The application is not authorized. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. async function ExampleFunction() {
5. try {
6. let res = await dlpPermission.getSandboxAppConfig() // 获取沙箱应用配置信息。
7. console.info('res', JSON.stringify(res));
8. } catch (err) {
9. console.error('error', (err as BusinessError).code, (err as BusinessError).message); // 失败报错。
10. }
11. }
```

## dlpPermission.isDLPFeatureProvided12+

支持设备PhonePC/2in1TabletTV

isDLPFeatureProvided(): Promise<boolean>

查询当前系统是否提供DLP特性，使用Promise方式异步返回结果。

**系统能力：** SystemCapability.Security.DataLossPrevention

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<boolean> | Promise对象。返回true表示当前系统提供DLP特性，返回false表示不提供DLP特性。 |

**错误码：**

以下错误码的详细介绍请参见[DLP服务错误码](errorcode-dlp.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 19100011 | The system ability works abnormally. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { dlpPermission } from '@kit.DataProtectionKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. dlpPermission.isDLPFeatureProvided().then((res) => {
5. console.info('res', JSON.stringify(res));
6. }).catch((err: BusinessError) => {
7. console.error('error', (err as BusinessError).code, (err as BusinessError).message); // 失败报错。
8. });
```

## ActionFlagType

支持设备PhonePC/2in1TabletTV

可以对DLP文件进行的操作类型枚举。例如：DLP沙箱应用可以根据是否具有操作权限，对其按钮进行置灰。

**系统能力：** SystemCapability.Security.DataLossPrevention

| 名称 | 值 | 说明 |
| --- | --- | --- |
| ACTION_VIEW | 0x00000001 | 表示文件的查看权限。 |
| ACTION_SAVE | 0x00000002 | 表示文件的保存权限。 |
| ACTION_SAVE_AS | 0x00000004 | 表示文件的另存为权限。 |
| ACTION_EDIT | 0x00000008 | 表示文件的编辑权限。 |
| ACTION_SCREEN_CAPTURE | 0x00000010 | 表示文件的截屏权限。 |
| ACTION_SCREEN_SHARE | 0x00000020 | 表示文件的共享屏幕权限。 |
| ACTION_SCREEN_RECORD | 0x00000040 | 表示文件的录屏权限。 |
| ACTION_COPY | 0x00000080 | 表示文件的复制权限。 |
| ACTION_PRINT | 0x00000100 | 表示文件的打印权限。 |
| ACTION_EXPORT | 0x00000200 | 表示文件的导出权限。 |
| ACTION_PERMISSION_CHANGE | 0x00000400 | 表示文件的修改文件权限。 |

## DLPFileAccess

支持设备PhonePC/2in1TabletTV

DLP文件授权类型的枚举。

**系统能力：** SystemCapability.Security.DataLossPrevention

| 名称 | 值 | 说明 |
| --- | --- | --- |
| NO_PERMISSION | 0 | 表示无文件权限。 |
| READ_ONLY | 1 | 表示文件的只读权限。 |
| CONTENT_EDIT | 2 | 表示文件的编辑权限。 |
| FULL_CONTROL | 3 | 表示文件的完全控制权限。 |

## DLPPermissionInfo

支持设备PhonePC/2in1TabletTV

表示DLP文件的权限信息。

**系统能力：** SystemCapability.Security.DataLossPrevention

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| dlpFileAccess | [DLPFileAccess](js-apis-dlppermission.md#dlpfileaccess) | 否 | 否 | 表示DLP文件针对用户的授权类型，例如：只读。 |
| flags | number | 否 | 否 | 表示DLP文件的详细操作权限，是不同[ActionFlagType](js-apis-dlppermission.md#actionflagtype)的组合。 |

## AccessedDLPFileInfo

支持设备PhonePC/2in1TabletTV

表示被打开的DLP文件的信息。

**系统能力：** SystemCapability.Security.DataLossPrevention

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| uri | string | 否 | 否 | 表示DLP文件的uri。不超过4095字节。 |
| lastOpenTime | number | 否 | 否 | 表示DLP文件最近打开时间。 |

## DLPManagerResult11+

支持设备PhonePC/2in1TabletTV

表示打开DLP权限管理应用的结果。

**模型约束：** 此接口仅可在Stage模型下使用。

**系统能力：** SystemCapability.Security.DataLossPrevention

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| resultCode | number | 否 | 否 | 表示打开DLP权限管理应用并退出后返回的结果码。 |
| want | [Want](js-apis-app-ability-want.md) | 否 | 否 | 表示打开DLP权限管理应用并退出后返回的数据。 |

## RetentionSandboxInfo

支持设备PhonePC/2in1TabletTV

保留沙箱的沙箱信息。

**系统能力：** SystemCapability.Security.DataLossPrevention

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| appIndex | number | 否 | 否 | 表示DLP沙箱应用索引。 |
| bundleName | string | 否 | 否 | 表示应用包名。最小7字节，最大128字节。 |
| docUris | Array<string> | 否 | 否 | 表示DLP文件的URI列表。Array不限长度，每个string不超过4095字节。 |
