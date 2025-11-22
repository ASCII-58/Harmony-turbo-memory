---
title: '@ohos.file.securityLabel (数据标签)-ArkTS API-Core File Kit（文件基础服务）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-file-securitylabel
generated: '2025-10-18 10:39:52'
---

该模块提供文件数据安全等级的相关功能：向应用程序提供查询、设置文件数据安全等级的JS接口。

说明

本模块首批接口从API version 9开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { securityLabel }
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

使用该功能模块对文件/目录进行操作前，需要先获取其应用沙箱路径，获取方式及其接口用法请参考：[应用上下文Context-获取应用文件路径](../harmonyos-guides/application-context-stage.md#获取应用文件路径)。

## DataLevel

支持设备PhonePC/2in1TabletTVWearable

type DataLevel = 's0' | 's1' | 's2' | 's3' | 's4'

数据安全级别。

**系统能力**：SystemCapability.FileManagement.File.FileIO

## securityLabel.setSecurityLabel

支持设备PhonePC/2in1TabletTVWearable

setSecurityLabel(path:string, type:DataLevel):Promise<void>

以异步方法设置数据标签。数据标签安全等级仅可由低向高或平级设置，以Promise形式返回结果。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件路径。 |
| type | [DataLevel](js-apis-file-securitylabel.md#datalevel) | 是 | 文件等级属性，只支持"s0","s1","s2","s3","s4"。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<void> | Promise实例，用于异步获取结果。本调用将返回空值。 |

**错误码：**

以下错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

| 错误码ID | 错误信息 |
| --- | --- |
| 13900001 | Operation not permitted |
| 13900007 | Arg list too long |
| 13900015 | File exists |
| 13900020 | Invalid argument |
| 13900025 | No space left on device |
| 13900037 | No data available |
| 13900041 | Quota exceeded |
| 13900042 | Unknown error |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + '/test.txt';
3. securityLabel.setSecurityLabel(filePath, "s0").then(() => {
4. console.info("setSecurityLabel successfully");
5. }).catch((err: BusinessError) => {
6. console.error("setSecurityLabel failed with error message: " + err.message + ", error code: " + err.code);
7. });
```

## securityLabel.setSecurityLabel

支持设备PhonePC/2in1TabletTVWearable

setSecurityLabel(path:string, type:DataLevel, callback: AsyncCallback<void>):void

以异步方法设置数据标签。数据标签安全等级仅可由低向高或平级设置，以callback形式返回结果。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件路径。 |
| type | [DataLevel](js-apis-file-securitylabel.md#datalevel) | 是 | 文件等级属性，只支持"s0","s1","s2","s3","s4"。 |
| callback | AsyncCallback<void> | 是 | 设置数据标签之后的回调。 |

**错误码：**

以下错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

| 错误码ID | 错误信息 |
| --- | --- |
| 13900001 | Operation not permitted |
| 13900007 | Arg list too long |
| 13900015 | File exists |
| 13900020 | Invalid argument |
| 13900025 | No space left on device |
| 13900037 | No data available |
| 13900041 | Quota exceeded |
| 13900042 | Unknown error |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + '/test.txt';
3. securityLabel.setSecurityLabel(filePath, "s0", (err: BusinessError) => {
4. if (err) {
5. console.error("setSecurityLabel failed with error message: " + err.message + ", error code: " + err.code);
6. } else {
7. console.info("setSecurityLabel successfully.");
8. }
9. });
```

## securityLabel.setSecurityLabelSync

支持设备PhonePC/2in1TabletTVWearable

setSecurityLabelSync(path:string, type:DataLevel):void

以同步方法设置数据标签。数据标签安全等级仅可由低向高或平级设置。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件路径。 |
| type | [DataLevel](js-apis-file-securitylabel.md#datalevel) | 是 | 文件等级属性，只支持"s0","s1","s2","s3","s4"。 |

**错误码：**

以下错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

| 错误码ID | 错误信息 |
| --- | --- |
| 13900001 | Operation not permitted |
| 13900007 | Arg list too long |
| 13900015 | File exists |
| 13900020 | Invalid argument |
| 13900025 | No space left on device |
| 13900037 | No data available |
| 13900041 | Quota exceeded |
| 13900042 | Unknown error |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + '/test.txt';
2. securityLabel.setSecurityLabelSync(filePath, "s0");
```

## securityLabel.getSecurityLabel

支持设备PhonePC/2in1TabletTVWearable

getSecurityLabel(path:string):Promise<string>

异步方法获取数据标签。若未设置过数据标签安全等级则默认返回“s3”，以Promise形式返回结果。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件路径。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise<string> | 返回数据标签。 |

**错误码：**

以下错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

| 错误码ID | 错误信息 |
| --- | --- |
| 13900001 | Operation not permitted |
| 13900007 | Arg list too long |
| 13900015 | File exists |
| 13900020 | Invalid argument |
| 13900025 | No space left on device |
| 13900037 | No data available |
| 13900041 | Quota exceeded |
| 13900042 | Unknown error |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + '/test.txt';
3. securityLabel.getSecurityLabel(filePath).then((type: string) => {
4. console.info("getSecurityLabel successfully, Label: " + type);
5. }).catch((err: BusinessError) => {
6. console.error("getSecurityLabel failed with error message: " + err.message + ", error code: " + err.code);
7. });
```

## securityLabel.getSecurityLabel

支持设备PhonePC/2in1TabletTVWearable

getSecurityLabel(path:string, callback:AsyncCallback<string>): void

异步方法获取数据标签。若未设置过数据标签安全等级则默认返回“s3”，以callback形式返回结果。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件路径。 |
| callback | AsyncCallback<string> | 是 | 异步获取数据标签之后的回调。 |

**错误码：**

以下错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

| 错误码ID | 错误信息 |
| --- | --- |
| 13900001 | Operation not permitted |
| 13900007 | Arg list too long |
| 13900015 | File exists |
| 13900020 | Invalid argument |
| 13900025 | No space left on device |
| 13900037 | No data available |
| 13900041 | Quota exceeded |
| 13900042 | Unknown error |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { BusinessError } from '@kit.BasicServicesKit';
2. let filePath = pathDir + '/test.txt';
3. securityLabel.getSecurityLabel(filePath, (err: BusinessError, type: string) => {
4. if (err) {
5. console.error("getSecurityLabel failed with error message: " + err.message + ", error code: " + err.code);
6. } else {
7. console.info("getSecurityLabel successfully, Label: " + type);
8. }
9. });
```

## securityLabel.getSecurityLabelSync

支持设备PhonePC/2in1TabletTVWearable

getSecurityLabelSync(path:string):string

以同步方法获取数据标签。若未设置过数据标签安全等级则默认返回“s3”。

**系统能力**：SystemCapability.FileManagement.File.FileIO

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| path | string | 是 | 文件路径。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| string | 返回数据标签。 |

**错误码：**

以下错误码的详细介绍请参见[基础文件IO错误码](errorcode-filemanagement.md#基础文件io错误码)。

| 错误码ID | 错误信息 |
| --- | --- |
| 13900001 | Operation not permitted |
| 13900007 | Arg list too long |
| 13900015 | File exists |
| 13900020 | Invalid argument |
| 13900025 | No space left on device |
| 13900037 | No data available |
| 13900041 | Quota exceeded |
| 13900042 | Unknown error |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. let filePath = pathDir + '/test.txt';
2. let type = securityLabel.getSecurityLabelSync(filePath);
3. console.info("getSecurityLabel successfully, Label: " + type);
```
