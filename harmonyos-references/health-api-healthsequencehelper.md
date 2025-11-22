---
title: healthSequenceHelper(健康记录类型常量)-运动健康数据类型常量及模型定义-ArkTS API-Health Service Kit（运动健康服务）-应用服务
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/health-api-healthsequencehelper
generated: '2025-10-18 17:46:15'
---

本模块提供健康记录数据类型常量及数据模型。

**起始版本：**5.0.0(12)

## 导入模块

支持设备PhoneTabletWearable

收起

自动换行

深色代码主题

复制

```typescript
1. import { healthStore }
from '@kit.HealthServiceKit';
```

说明

此模块为healthStore子模块，需通过healthStore.healthSequenceHelper方式使用。

## sleepRecord

支持设备PhoneTabletWearable

夜间睡眠数据类型常量及数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

### 常量

支持设备PhoneTabletWearable

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| DATA_TYPE | [healthStore.DataType](health-api-healthstore.md#section136147472298) | 夜间睡眠数据类型。 |

### Model

支持设备PhoneTabletWearable

type Model = healthModels.SleepRecord

夜间睡眠健康记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.SleepRecord](health-api-healthmodels.md#section84904481925) | 夜间睡眠健康记录数据模型。 |

### Fields

支持设备PhoneTabletWearable

type Fields = healthFields.Sleep

夜间睡眠健康记录数据字段列表。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthFields.Sleep](health-api-healthfields.md#section11560114121214) | 夜间睡眠健康记录数据字段列表。 |

### DetailFields

支持设备PhoneTabletWearable

type DetailFields = healthFields.SleepDetail

睡眠详情数据字段列表。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthFields.SleepDetail](health-api-healthfields.md#section16105838111514) | 睡眠详情数据字段列表。 |

## sleepNapRecord

支持设备PhoneTabletWearable

零星小睡数据类型常量及数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

### 常量

支持设备PhoneTabletWearable

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| DATA_TYPE | [healthStore.DataType](health-api-healthstore.md#section136147472298) | 零星小睡数据类型。 |

### Model

支持设备PhoneTabletWearable

type Model = healthModels.SleepNapRecord

零星小睡健康记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.SleepNapRecord](health-api-healthmodels.md#section1247085812019) | 零星小睡健康记录数据模型。 |

### Fields

支持设备PhoneTabletWearable

type Fields = healthFields.SleepNap

零星小睡健康记录数据字段列表。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthFields.SleepNap](health-api-healthfields.md#section149051398168) | 零星小睡健康记录数据字段列表。 |

### DetailFields

支持设备PhoneTabletWearable

type DetailFields = healthFields.SleepDetail

睡眠详情数据字段列表。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthFields.SleepDetail](health-api-healthfields.md#section16105838111514) | 睡眠详情数据字段列表。 |
