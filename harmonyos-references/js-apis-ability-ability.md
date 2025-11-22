---
title: '@ohos.ability.ability (Ability模块)-FA模型能力的接口-ArkTS API-Ability Kit（程序框架服务）-应用框架
  - 华为HarmonyOS开发者'
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-ability-ability
generated: '2025-10-18 00:31:50'
---

Ability模块将二级模块API组织在一起方便开发者进行导出。

说明

本模块首批接口从API version 9开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { ability }
from '@kit.AbilityKit';
```

## DataAbilityHelper

支持设备PhonePC/2in1TabletTVWearable

type DataAbilityHelper = _DataAbilityHelper

DataAbilityHelper二级模块。

**系统能力**：SystemCapability.Ability.AbilityRuntime.FAModel

**模型约束**：此接口仅可在FA模型下使用。

| 类型 | 说明 |
| --- | --- |
| [_DataAbilityHelper](js-apis-inner-ability-dataabilityhelper.md) | DataAbilityHelper二级模块。 |

## PacMap

支持设备PhonePC/2in1TabletTVWearable

type PacMap = _PacMap

PacMap二级模块。

**系统能力**：SystemCapability.Ability.AbilityRuntime.FAModel

| 类型 | 说明 |
| --- | --- |
| [_PacMap](js-apis-inner-ability-dataabilityhelper.md#pacmap) | DataAbilityHelper二级模块。 |

## DataAbilityOperation

支持设备PhonePC/2in1TabletTVWearable

type DataAbilityOperation = _DataAbilityOperation

DataAbilityOperation二级模块。

**系统能力**：SystemCapability.Ability.AbilityRuntime.FAModel

**模型约束**：此接口仅可在FA模型下使用。

| 类型 | 说明 |
| --- | --- |
| [_DataAbilityOperation](js-apis-inner-ability-dataabilityoperation.md) | DataAbilityOperation二级模块。 |

## DataAbilityResult

支持设备PhonePC/2in1TabletTVWearable

type DataAbilityResult = _DataAbilityResult

DataAbilityResult二级模块。

**系统能力**：SystemCapability.Ability.AbilityRuntime.FAModel

**模型约束**：此接口仅可在FA模型下使用。

| 类型 | 说明 |
| --- | --- |
| [_DataAbilityResult](js-apis-inner-ability-dataabilityresult.md) | DataAbilityResult二级模块。 |

## AbilityResult

支持设备PhonePC/2in1TabletTVWearable

type AbilityResult = _AbilityResult

AbilityResult二级模块。

**系统能力**：SystemCapability.Ability.AbilityBase

**模型约束**：此接口仅可在FA模型下使用。

| 类型 | 说明 |
| --- | --- |
| [_AbilityResult](js-apis-inner-ability-abilityresult.md) | AbilityResult二级模块。 |

## ConnectOptions

支持设备PhonePC/2in1TabletTVWearable

type ConnectOptions = _ConnectOptions

ConnectOptions二级模块。

**系统能力**：SystemCapability.Ability.AbilityRuntime.Core

**模型约束**：此接口仅可在FA模型下使用。

| 类型 | 说明 |
| --- | --- |
| [_ConnectOptions](js-apis-inner-ability-connectoptions.md) | ConnectOptions二级模块。 |

## StartAbilityParameter

支持设备PhonePC/2in1TabletTVWearable

type StartAbilityParameter = _StartAbilityParameter

StartAbilityParameter二级模块。

**系统能力**：SystemCapability.Ability.AbilityRuntime.FAModel

**模型约束**：此接口仅可在FA模型下使用。

| 类型 | 说明 |
| --- | --- |
| [_StartAbilityParameter](js-apis-inner-ability-startabilityparameter.md) | StartAbilityParameter二级模块。 |

**示例：**

收起

自动换行

深色代码主题

复制

```typescript
1. import { ability } from '@kit.AbilityKit';

3. let dataAbilityHelper: ability.DataAbilityHelper;
4. let pacMap: ability.PacMap;
5. let dataAbilityOperation: ability.DataAbilityOperation;
6. let dataAbilityResult: ability.DataAbilityResult;
7. let abilityResult: ability.AbilityResult;
8. let connectOptions: ability.ConnectOptions;
9. let startAbilityParameter: ability.StartAbilityParameter;
```
