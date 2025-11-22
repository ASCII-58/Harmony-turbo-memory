---
title: AbilityRunningInfo-application-接口依赖的元素及定义-ArkTS API-Ability Kit（程序框架服务）-应用框架
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inner-application-abilityrunninginfo
generated: '2025-10-18 00:53:41'
---

AbilityRunningInfo是记录Ability运行信息和状态的数据结构，通过[getAbilityRunningInfos](js-apis-app-ability-abilitymanager.md#abilitymanagergetabilityrunninginfos14)方法获取。

说明

本模块首批接口从API version 14开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { abilityManager }
from '@kit.AbilityKit';
```

## AbilityRunningInfo

支持设备PhonePC/2in1TabletTVWearable

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| ability | [ElementName](js-apis-bundlemanager-elementname.md) | 否 | 否 | Ability的ElementName信息。 |
| pid | number | 否 | 否 | 进程ID。 |
| uid | number | 否 | 否 | 所属应用程序的UID。 |
| processName | string | 否 | 否 | 进程的名称。 |
| startTime | number | 否 | 否 | Ability的启动时间。 |
| abilityState | [abilityManager.AbilityState](js-apis-app-ability-abilitymanager.md#abilitystate14) | 否 | 否 | Ability的状态。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { abilityManager } from '@kit.AbilityKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. try {
5. abilityManager.getAbilityRunningInfos()
6. .then((data: abilityManager.AbilityRunningInfo[]) => {
7. for (let i = 0; i < data.length; i++) {
8. let abilityInfo = data[i];
9. console.info(`getAbilityRunningInfos success, data: ${JSON.stringify(abilityInfo)}`);
10. }
11. })
12. .catch((error: BusinessError) => {
13. console.error(`getAbilityRunningInfos fail, error code: ${JSON.stringify(error.code)}, error msg: ${JSON.stringify(error.message)}`);
14. })
15. } catch (e) {
16. let code = (e as BusinessError).code;
17. let msg = (e as BusinessError).message;
18. console.error(`getAbilityRunningInfos fail, error code: ${JSON.stringify(code)}, error msg: ${JSON.stringify(msg)}`);
19. }
```
