---
title: AbilityResult-ability-接口依赖的元素及定义-ArkTS API-Ability Kit（程序框架服务）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inner-ability-abilityresult
generated: '2025-10-18 00:50:57'
---

定义UIAbility被拉起并退出后返回给调用方的结果码和数据。

说明

本模块首批接口从API version 7开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

[Stage模型](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ability-terminology#stage模型)下：

收起

自动换行

深色代码主题

复制

```typescript
1. import { common }
from '@kit.AbilityKit';
```

[FA模型](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ability-terminology#fa模型)下：

收起

自动换行

深色代码主题

复制

```typescript
1. import ability from '@ohos.ability.ability';
```

## 使用说明

支持设备PhonePC/2in1TabletTVWearable

Stage模型下：可以通过[startAbilityForResult](js-apis-inner-application-uiabilitycontext.md#startabilityforresult)获取被拉起的UIAbility退出后返回的AbilityResult对象，被startAbilityForResult拉起的UIAbility对象可以通过[terminateSelfWithResult](js-apis-inner-application-uiabilitycontext.md#terminateselfwithresult)返回AbilityResult对象。

FA模型下：可以通过[startAbilityForResult](js-apis-ability-featureability.md#featureabilitystartabilityforresult7)获取被拉起的UIAbility退出后返回的AbilityResult对象，被startAbilityForResult拉起的UIAbility对象可以通过[terminateSelfWithResult](js-apis-ability-featureability.md#featureabilityterminateselfwithresult7)返回AbilityResult对象。

## 属性

支持设备PhonePC/2in1TabletTVWearable

**元服务API**：从API version 11开始，该接口支持在元服务中使用。

**系统能力**：SystemCapability.Ability.AbilityBase

| 名称 | 类型 | 只读 | 可选 | 说明 |
| --- | --- | --- | --- | --- |
| resultCode | number | 否 | 否 | 目标方的UIAbility被拉起并退出后，目标方返回给拉起方的结果码。  - 正常情况下，返回目标方传递的结果码。  - 异常情况下，返回-1。 |
| want | [Want](js-apis-app-ability-want.md) | 否 | 是 | 表示UIAbility被拉起并退出后返回的数据。 |
