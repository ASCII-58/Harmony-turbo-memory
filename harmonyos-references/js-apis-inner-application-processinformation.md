---
title: ProcessInformation-application-接口依赖的元素及定义-ArkTS API-Ability Kit（程序框架服务）-应用框架
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inner-application-processinformation
generated: '2025-10-18 01:02:58'
---

运行进程信息，可以通过appManager的[getRunningProcessInformation](js-apis-app-ability-appmanager.md#appmanagergetrunningprocessinformation)来获取运行进程信息。

说明

本模块首批接口从API version 9开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { appManager }
from '@kit.AbilityKit';
```

## 属性

支持设备PhonePC/2in1TabletTVWearable

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| pid | number | 否 | 否 | 进程ID。  **元服务API**：从API version 11开始，该接口支持在元服务中使用。 |
| uid | number | 否 | 否 | 应用程序的UID。  **元服务API**：从API version 11开始，该接口支持在元服务中使用。 |
| processName | string | 否 | 否 | 进程名称。  **元服务API**：从API version 11开始，该接口支持在元服务中使用。 |
| bundleNames | Array<string> | 否 | 否 | 进程中所有运行的Bundle名称。  **元服务API**：从API version 11开始，该接口支持在元服务中使用。 |
| state10+ | [appManager.ProcessState](js-apis-app-ability-appmanager.md#processstate10) | 否 | 否 | 当前进程运行状态。  **元服务API**：从API version 11开始，该接口支持在元服务中使用。 |
| bundleType12+ | [bundleManager.BundleType](js-apis-bundlemanager.md#bundletype) | 否 | 否 | 当前进程运行的包类型。  **元服务API**：从API version 12开始，该接口支持在元服务中使用。 |
| appCloneIndex12+ | number | 否 | 是 | 分身应用索引。  **元服务API**：从API version 12开始，该接口支持在元服务中使用。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { appManager } from '@kit.AbilityKit';

3. appManager.getRunningProcessInformation((error, data) => {
4. if (error) {
5. console.error(`getRunningProcessInformation fail, error: ${JSON.stringify(error)}`);
6. } else {
7. console.info(`getRunningProcessInformation success, data: ${JSON.stringify(data)}`);
8. }
9. });
```
