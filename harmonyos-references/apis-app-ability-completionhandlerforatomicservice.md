---
title: '@ohos.app.ability.CompletionHandlerForAtomicService (打开元服务结果的操作类)-Stage模型能力的接口-ArkTS
  API-Ability Kit（程序框架服务）-应用框架 - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/apis-app-ability-completionhandlerforatomicservice
generated: '2025-10-18 00:18:01'
---

CompletionHandlerForAtomicService作为[AtomicServiceOptions](js-apis-app-ability-atomicserviceoptions.md)的可选参数，用于接收打开元服务请求的结果。

说明

- 本模块首批接口从API version 20 开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
- 本模块接口仅可在Stage模型下使用。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { CompletionHandlerForAtomicService }
from '@kit.AbilityKit';
```

## FailureCode

支持设备PhonePC/2in1TabletTVWearable

打开元服务失败的特定错误码。

**元服务API**：从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

| 名称 | 值 | 说明 |
| --- | --- | --- |
| FAILURE_CODE_SYSTEM_MALFUNCTION | 0 | 表示由于系统错误（如跳转弹框崩溃）而无法打开元服务。 |
| FAILURE_CODE_USER_CANCEL | 1 | 用户取消。 |
| FAILURE_CODE_USER_REFUSE | 2 | 用户拒绝。 |

## CompletionHandlerForAtomicService

支持设备PhonePC/2in1TabletTVWearable

CompletionHandlerForAtomicService提供了[onAtomicServiceRequestSuccess](apis-app-ability-completionhandlerforatomicservice.md#onatomicservicerequestsuccess)和[onAtomicServiceRequestFailure](apis-app-ability-completionhandlerforatomicservice.md#onatomicservicerequestfailure)两个回调函数，分别在打开元服务成功和失败时回调。

### onAtomicServiceRequestSuccess

支持设备PhonePC/2in1TabletTVWearable

onAtomicServiceRequestSuccess(appId: string): void

打开元服务成功时的回调函数。

**元服务API**：从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| appId | string | 是 | 被拉起元服务的appId。 |

**示例：**

参见[CompletionHandlerForAtomicService示例](apis-app-ability-completionhandlerforatomicservice.md#completionhandlerforatomicservice示例)。

### onAtomicServiceRequestFailure

支持设备PhonePC/2in1TabletTVWearable

onAtomicServiceRequestFailure(appId: string, failureCode: FailureCode, failureMessage: string): void

打开元服务失败时的回调函数。

**元服务API**：从API version 20开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| appId | string | 是 | 被拉起元服务的appId。 |
| failureCode | [FailureCode](apis-app-ability-completionhandlerforatomicservice.md#failurecode) | 是 | 失败原因的错误码。 |
| failureMessage | string | 是 | 失败原因的描述。 |

**示例：**

参见[CompletionHandlerForAtomicService示例](apis-app-ability-completionhandlerforatomicservice.md#completionhandlerforatomicservice示例)。

### CompletionHandlerForAtomicService示例

收起

自动换行

深色代码主题

复制

```typescript
1. import { AbilityConstant, AtomicServiceOptions, common, UIAbility, Want, CompletionHandlerForAtomicService } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';
3. import { hilog } from '@kit.PerformanceAnalysisKit';
4. import { FailureCode } from '@ohos.app.ability.CompletionHandlerForAtomicService';

6. export default class EntryAbility extends UIAbility {
7. onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
8. let completionHandler: CompletionHandlerForAtomicService = {
9. onAtomicServiceRequestSuccess(appId: string) {
10. hilog.info(0x0000, 'testTag', `appId:${appId}`);
11. },
12. onAtomicServiceRequestFailure(appId: string, failureCode: FailureCode, failureMessage: string) {
13. hilog.info(0x0000, 'testTag', `appId:${appId}, failureCode:${failureCode}, failureMessage:${failureMessage}`);
14. }
15. };
16. let options: AtomicServiceOptions = {
17. completionHandlerForAtomicService: completionHandler
18. };
19. let appId: string = '5765880207853275489'; // 根据实际appId修改此值
20. this.context.openAtomicService(appId, options).then((result: common.AbilityResult) => {
21. hilog.info(0x0000, 'testTag', `openAtomicService succeed:${JSON.stringify(result)}`);
22. }).catch((err: BusinessError) => {
23. hilog.error(0x0000, 'testTag', `openAtomicService failed:${JSON.stringify(err)}`);
24. });
25. }
26. }
```
