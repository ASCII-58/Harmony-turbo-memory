---
title: ShellCmdResult-接口依赖的元素及定义-ArkTS API-Test Kit（应用测试服务）-调测调优-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inner-application-shellcmdresult
generated: '2025-10-18 12:39:49'
---

本模块提供Shell命令执行结果的能力。

说明

本模块首批接口从API version 8开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

本模块接口仅可在[自动化测试框架arkxtest](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkxtest-guidelines)中使用。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { abilityDelegatorRegistry }
from '@kit.TestKit';
```

## ShellCmdResult

支持设备PhonePC/2in1TabletTVWearable

**元服务API：** 从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| stdResult | string | 否 | 否 | Shell命令的标准输出内容。 |
| exitCode | number | 否 | 否 | Shell命令的结果码。 |

## 使用说明

支持设备PhonePC/2in1TabletTVWearable

通过abilityDelegator中的[executeShellCommand](js-apis-inner-application-abilitydelegator.md#executeshellcommand)方法来获取。

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { abilityDelegatorRegistry } from '@kit.TestKit';
2. import { BusinessError } from '@kit.BasicServicesKit';

4. let abilityDelegator: abilityDelegatorRegistry.AbilityDelegator;
5. let cmd = 'cmd';

7. abilityDelegator = abilityDelegatorRegistry.getAbilityDelegator();
8. abilityDelegator.executeShellCommand(cmd, (error: BusinessError, data) => {
9. if (error) {
10. console.error(`executeShellCommand fail, error: ${JSON.stringify(error)}`);
11. } else {
12. console.info(`executeShellCommand success, data: ${JSON.stringify(data)}`);
13. }
14. });
```
