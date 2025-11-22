---
title: '@ohos.fileshare (文件分享)-ArkTS API-Core File Kit（文件基础服务）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-fileshare
generated: '2025-10-18 10:40:19'
---

该模块提供文件分享能力，提供系统应用将公共目录文件统一资源标志符（Uniform Resource Identifier，URI）以读写权限授权给其他应用的接口，授权后应用可通过[@ohos.file.fs](js-apis-file-fs.md)的相关接口进行相关open、read、write等操作，实现文件分享。

说明

本模块首批接口从API version 9开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```typescript
1. import { fileShare }
from '@kit.CoreFileKit';
```

## OperationMode11+

支持设备PhonePC/2in1TabletTV

枚举，授予或使能权限的URI访问模式。

**系统能力：** SystemCapability.FileManagement.AppFileService.FolderAuthorization

| 名称 | 值 | 说明 |
| --- | --- | --- |
| READ_MODE | 0b1 | 读权限。 |
| WRITE_MODE | 0b10 | 写权限。 |
| CREATE_MODE20+ | 0b100 | 创建文件/文件夹权限。 |
| DELETE_MODE20+ | 0b1000 | 删除文件/文件夹权限。 |
| RENAME_MODE20+ | 0b10000 | 重命名文件/文件夹权限。 |

## PolicyErrorCode11+

支持设备PhonePC/2in1TabletTV

枚举，授予或使能权限策略失败的URI对应的错误码。

**系统能力：** SystemCapability.FileManagement.AppFileService.FolderAuthorization

| 名称 | 值 | 说明 |
| --- | --- | --- |
| PERSISTENCE_FORBIDDEN | 1 | URI禁止被持久化。 |
| INVALID_MODE | 2 | 无效的模式。 |
| INVALID_PATH | 3 | 无效的路径。 |
| PERMISSION_NOT_PERSISTED12+ | 4 | 权限没有被持久化。 |

## PolicyErrorResult11+

支持设备PhonePC/2in1TabletTV

授予或使能权限失败的URI策略结果。支持persistPermission、revokePermission、activatePermission、deactivatePermission接口抛出错误时使用。

type PolicyErrorResult = { uri: string; code: PolicyErrorCode; message: string; }

**系统能力：** SystemCapability.FileManagement.AppFileService.FolderAuthorization

| 名称 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| uri | string | 是 | 授予或使能权限失败的URI。 |
| code | [PolicyErrorCode](js-apis-fileshare.md#policyerrorcode11) | 是 | 授权策略失败的URI对应的错误码。 |
| message | string | 是 | 授权策略失败的URI对应的原因。 |

## PolicyInfo11+

支持设备PhonePC/2in1TabletTV

需要授予或使能权限URI的策略信息。

**系统能力：** SystemCapability.FileManagement.AppFileService.FolderAuthorization

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| uri | string | 否 | 否 | 需要授予或使能权限的URI。 |
| operationMode | number | 否 | 否 | 授予或使能权限的URI访问模式，参考[OperationMode](js-apis-fileshare.md#operationmode11)。 |

## PathPolicyInfo15+

支持设备PhonePC/2in1TabletTV

需要查询的文件或目录的信息。

**系统能力：** SystemCapability.FileManagement.AppFileService.FolderAuthorization

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| path | string | 否 | 否 | 需要查询的path。 |
| operationMode | OperationMode | 否 | 否 | 需要查询的path的访问模式，参考[OperationMode](js-apis-fileshare.md#operationmode11)。 |

## PolicyType15+

支持设备PhonePC/2in1TabletTV

枚举，所查询策略信息对应的授权模式。

**系统能力：** SystemCapability.FileManagement.AppFileService.FolderAuthorization

| 名称 | 值 | 说明 |
| --- | --- | --- |
| TEMPORARY_TYPE | 0 | 临时授权。 |
| PERSISTENT_TYPE | 1 | 持久化授权。 |

## fileShare.persistPermission11+

支持设备PhonePC/2in1TabletTV

persistPermission(policies: Array<PolicyInfo>): Promise<void>

异步方法对所选择的多个文件或目录URI持久化授权，以promise形式返回结果。该接口仅对具有该系统能力的设备开放（此接口不支持媒体类URI及远端URI的持久化）。

**需要权限：** ohos.permission.FILE_ACCESS_PERSIST

**系统能力：** SystemCapability.FileManagement.AppFileService.FolderAuthorization

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| policies | Array<[PolicyInfo](js-apis-fileshare.md#policyinfo11)> | 是 | 需要授权URI的策略信息，policies数组大小上限为500。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[文件管理子系统错误码](errorcode-filemanagement.md)和[通用错误码](errorcode-universal.md)。

如果存在URI授权失败，则抛出13900001错误码，且失败URI信息将抛出异常data属性中以Array<[PolicyErrorResult](js-apis-fileshare.md#policyerrorresult11)>形式提供错误信息。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed, usually the result returned by VerifyAccessToken. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 801 | Capability not supported. |
| 13900001 | Operation not permitted. |
| 13900042 | Out of memory. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { picker } from '@kit.CoreFileKit';

4. async function persistPermissionExample() {
5. try {
6. let DocumentSelectOptions = new picker.DocumentSelectOptions();
7. let documentPicker = new picker.DocumentViewPicker();
8. let uris = await documentPicker.select(DocumentSelectOptions);
9. let policyInfo: fileShare.PolicyInfo = {
10. uri: uris[0],
11. // 读写授权可使用 fileShare.OperationMode.READ_MODE | fileShare.OperationMode.WRITE_MODE
12. operationMode: fileShare.OperationMode.READ_MODE
13. };
14. let policies: Array<fileShare.PolicyInfo> = [policyInfo];
15. fileShare.persistPermission(policies).then(() => {
16. console.info("persistPermission successfully");
17. }).catch((err: BusinessError<Array<fileShare.PolicyErrorResult>>) => {
18. console.error("persistPermission failed with error message: " + err.message + ", error code: " + err.code);
19. if (err.code == 13900001 && err.data) {
20. for (let i = 0; i < err.data.length; i++) {
21. console.error("error code : " + JSON.stringify(err.data[i].code));
22. console.error("error uri : " + JSON.stringify(err.data[i].uri));
23. console.error("error reason : " + JSON.stringify(err.data[i].message));
24. }
25. }
26. });
27. } catch (error) {
28. let err: BusinessError = error as BusinessError;
29. console.error('persistPermission failed with err: ' + JSON.stringify(err));
30. }
31. }
```

## fileShare.revokePermission11+

支持设备PhonePC/2in1TabletTV

revokePermission(policies: Array<PolicyInfo>): Promise<void>

异步方法对所选择的多个文件或目录uri取消持久化授权，以promise形式返回结果。该接口仅对具有该系统能力的设备开放（此接口不支持媒体类URI及远端URI的持久化）。

**需要权限：** ohos.permission.FILE_ACCESS_PERSIST

**系统能力：** SystemCapability.FileManagement.AppFileService.FolderAuthorization

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| policies | Array<[PolicyInfo](js-apis-fileshare.md#policyinfo11)> | 是 | 需要授权URI的策略信息，policies数组大小上限为500。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[文件管理子系统错误码](errorcode-filemanagement.md)和[通用错误码](errorcode-universal.md)。

如果存在URI取消授权失败，则抛出13900001错误码，且失败URI信息将抛出异常data属性中以Array<[PolicyErrorResult](js-apis-fileshare.md#policyerrorresult11)>形式提供错误信息。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed, usually the result returned by VerifyAccessToken. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 801 | Capability not supported. |
| 13900001 | Operation not permitted. |
| 13900042 | Out of memory. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { picker } from '@kit.CoreFileKit';

4. async function revokePermissionExample() {
5. try {
6. let DocumentSelectOptions = new picker.DocumentSelectOptions();
7. let documentPicker = new picker.DocumentViewPicker();
8. let uris = await documentPicker.select(DocumentSelectOptions);
9. let policyInfo: fileShare.PolicyInfo = {
10. uri: uris[0],
11. operationMode: fileShare.OperationMode.READ_MODE,
12. };
13. let policies: Array<fileShare.PolicyInfo> = [policyInfo];
14. fileShare.revokePermission(policies).then(() => {
15. console.info("revokePermission successfully");
16. }).catch((err: BusinessError<Array<fileShare.PolicyErrorResult>>) => {
17. console.error("revokePermission failed with error message: " + err.message + ", error code: " + err.code);
18. if (err.code == 13900001 && err.data) {
19. for (let i = 0; i < err.data.length; i++) {
20. console.error("error code : " + JSON.stringify(err.data[i].code));
21. console.error("error uri : " + JSON.stringify(err.data[i].uri));
22. console.error("error reason : " + JSON.stringify(err.data[i].message));
23. }
24. }
25. });
26. } catch (error) {
27. let err: BusinessError = error as BusinessError;
28. console.error('revokePermission failed with err: ' + JSON.stringify(err));
29. }
30. }
```

## fileShare.activatePermission11+

支持设备PhonePC/2in1TabletTV

activatePermission(policies: Array<PolicyInfo>): Promise<void>

异步方法使能多个已经永久授权过的文件或目录，以promise形式返回结果。该接口仅对具有该系统能力的设备开放（此接口不支持媒体类URI及远端URI的持久化）。

**需要权限：** ohos.permission.FILE_ACCESS_PERSIST

**系统能力：** SystemCapability.FileManagement.AppFileService.FolderAuthorization

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| policies | Array<[PolicyInfo](js-apis-fileshare.md#policyinfo11)> | 是 | 需要授权URI的策略信息，policies数组大小上限为500。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[文件管理子系统错误码](errorcode-filemanagement.md)和[通用错误码](errorcode-universal.md)。

如果存在URI使能权限失败，则抛出13900001错误码，且失败URI信息将抛出异常data属性中以Array<[PolicyErrorResult](js-apis-fileshare.md#policyerrorresult11)>形式提供错误信息。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed, usually the result returned by VerifyAccessToken. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 801 | Capability not supported. |
| 13900001 | Operation not permitted. |
| 13900042 | Out of memory. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { picker } from '@kit.CoreFileKit';

4. async function activatePermissionExample() {
5. try {
6. let uri = "file://docs/storage/Users/username/tmp.txt";
7. let policyInfo: fileShare.PolicyInfo = {
8. uri: uri,
9. operationMode: fileShare.OperationMode.READ_MODE,
10. };
11. let policies: Array<fileShare.PolicyInfo> = [policyInfo];
12. fileShare.activatePermission(policies).then(() => {
13. console.info("activatePermission successfully");
14. }).catch(async (err: BusinessError<Array<fileShare.PolicyErrorResult>>) => {
15. console.error("activatePermission failed with error message: " + err.message + ", error code: " + err.code);
16. if (err.code == 13900001 && err.data) {
17. for (let i = 0; i < err.data.length; i++) {
18. console.error("error code : " + JSON.stringify(err.data[i].code));
19. console.error("error uri : " + JSON.stringify(err.data[i].uri));
20. console.error("error reason : " + JSON.stringify(err.data[i].message));
21. if(err.data[i].code == fileShare.PolicyErrorCode.PERMISSION_NOT_PERSISTED){
22. await fileShare.persistPermission(policies);
23. }
24. }
25. }
26. });
27. } catch (error) {
28. let err: BusinessError = error as BusinessError;
29. console.error('activatePermission failed with err: ' + JSON.stringify(err));
30. }
31. }
```

## fileShare.deactivatePermission11+

支持设备PhonePC/2in1TabletTV

deactivatePermission(policies: Array<PolicyInfo>): Promise<void>

异步方法取消使能授权过的多个文件或目录，以promise形式返回结果。该接口仅对具有该系统能力的设备开放（此接口不支持媒体类URI及远端URI的持久化）。

**需要权限：** ohos.permission.FILE_ACCESS_PERSIST

**系统能力：** SystemCapability.FileManagement.AppFileService.FolderAuthorization

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| policies | Array<[PolicyInfo](js-apis-fileshare.md#policyinfo11)> | 是 | 需要授权URI的策略信息，policies数组大小上限为500。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | 无返回结果的Promise对象。 |

**错误码：**

以下错误码的详细介绍请参见[文件管理子系统错误码](errorcode-filemanagement.md)和[通用错误码](errorcode-universal.md)。

如果存在URI取消使能权限失败，则抛出13900001错误码，且失败URI信息将抛出异常data属性中以Array<[PolicyErrorResult](js-apis-fileshare.md#policyerrorresult11)>形式提供错误信息。

| 错误码ID | 错误信息 |
| --- | --- |
| 201 | Permission verification failed, usually the result returned by VerifyAccessToken. |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 801 | Capability not supported. |
| 13900001 | Operation not permitted. |
| 13900042 | Out of memory. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { picker } from '@kit.CoreFileKit';

4. async function deactivatePermissionExample() {
5. try {
6. let uri = "file://docs/storage/Users/username/tmp.txt";
7. let policyInfo: fileShare.PolicyInfo = {
8. uri: uri,
9. operationMode: fileShare.OperationMode.READ_MODE,
10. };
11. let policies: Array<fileShare.PolicyInfo> = [policyInfo];
12. fileShare.deactivatePermission(policies).then(() => {
13. console.info("deactivatePermission successfully");
14. }).catch((err: BusinessError<Array<fileShare.PolicyErrorResult>>) => {
15. console.error("deactivatePermission failed with error message: " + err.message + ", error code: " + err.code);
16. if (err.code == 13900001 && err.data) {
17. for (let i = 0; i < err.data.length; i++) {
18. console.error("error code : " + JSON.stringify(err.data[i].code));
19. console.error("error uri : " + JSON.stringify(err.data[i].uri));
20. console.error("error reason : " + JSON.stringify(err.data[i].message));
21. }
22. }
23. });
24. } catch (error) {
25. let err: BusinessError = error as BusinessError;
26. console.error('deactivatePermission failed with err: ' + JSON.stringify(err));
27. }
28. }
```

## fileShare.checkPersistentPermission12+

支持设备PhonePC/2in1TabletTV

checkPersistentPermission(policies: Array<PolicyInfo>): Promise<Array<boolean>>

异步方法校验所选择的多个文件或目录URI持久化授权，以promise形式返回结果。

**系统能力：** SystemCapability.FileManagement.AppFileService.FolderAuthorization

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| policies | Array<[PolicyInfo](js-apis-fileshare.md#policyinfo11)> | 是 | 需要授权URI的策略信息，policies数组大小上限为500。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<Array<boolean>> | Promise对象。返回true表示有持久化授权；false表示不具有持久化授权。 |

**错误码：**

以下错误码的详细介绍请参见[文件管理子系统错误码](errorcode-filemanagement.md)和[通用错误码](errorcode-universal.md)。

| 错误码ID | 错误信息 |
| --- | --- |
| 401 | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified. 2. Incorrect parameter types. |
| 801 | Capability not supported. |
| 13900042 | Out of memory. |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. import { picker } from '@kit.CoreFileKit';

4. async function checkPersistentPermissionExample() {
5. try {
6. let documentSelectOptions = new picker.DocumentSelectOptions();
7. let documentPicker = new picker.DocumentViewPicker();
8. let uris = await documentPicker.select(documentSelectOptions);
9. let policyInfo: fileShare.PolicyInfo = {
10. uri: uris[0],
11. operationMode: fileShare.OperationMode.READ_MODE,
12. };
13. let policies: Array<fileShare.PolicyInfo> = [policyInfo];
14. fileShare.checkPersistentPermission(policies).then(async (data) => {
15. let result: Array<boolean> = data;
16. for (let i = 0; i < result.length; i++) {
17. console.info("checkPersistentPermission result: " + JSON.stringify(result[i]));
18. if(!result[i]){
19. let info: fileShare.PolicyInfo = {
20. uri: policies[i].uri,
21. operationMode: policies[i].operationMode,
22. };
23. let policy : Array<fileShare.PolicyInfo> = [info];
24. await fileShare.persistPermission(policy);
25. }
26. }
27. }).catch((err: BusinessError<Array<fileShare.PolicyErrorResult>>) => {
28. console.error("checkPersistentPermission failed with error message: " + err.message + ", error code: " + err.code);
29. });
30. } catch (error) {
31. let err: BusinessError = error as BusinessError;
32. console.error('checkPersistentPermission failed with err: ' + JSON.stringify(err));
33. }
34. }
```
