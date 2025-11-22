---
title: BaseContext-application-接口依赖的元素及定义-ArkTS API-Ability Kit（程序框架服务）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inner-application-basecontext
generated: '2025-10-18 00:58:36'
---

BaseContext抽象类用于表示继承的子类Context是Stage模型还是FA模型，是所有Context类型的父类。

说明

本模块首批接口从API version 8 开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { common }
from '@kit.AbilityKit';
```

## 属性

支持设备PhonePC/2in1TabletTVWearable

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| stageMode | boolean | 否 | 否 | 表示是否Stage模型。  true：[Stage模型](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ability-terminology#stage模型)。  false：[FA模型](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ability-terminology#fa模型)。 |

**示例：**

以Stage模型为例，用户可通过UIAbilityContext访问stageMode字段。

收起

自动换行

深色代码主题

复制

```typescript
1. import { UIAbility, AbilityConstant, Want } from '@kit.AbilityKit';

3. class EntryAbility extends UIAbility {
4. onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
5. // EntryAbility onCreate, isStageMode: true
6. console.info(`EntryAbility onCreate, isStageMode: ${this.context.stageMode}`);
7. }
8. }
```
