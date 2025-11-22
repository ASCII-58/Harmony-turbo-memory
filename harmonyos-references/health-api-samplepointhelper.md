---
title: samplePointHelper(采样数据类型常量)-运动健康数据类型常量及模型定义-ArkTS API-Health Service Kit（运动健康服务）-应用服务
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/health-api-samplepointhelper
generated: '2025-10-18 17:45:43'
---

本模块提供采样数据类型常量及数据模型。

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

此模块为healthStore子模块，需通过healthStore.samplePointHelper方式使用。

## bloodOxygenSaturation

支持设备PhoneTabletWearable

血氧数据类型常量及数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

### 常量

支持设备PhoneTabletWearable

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| DATA_TYPE | [healthStore.DataType](health-api-healthstore.md#section136147472298) | 血氧数据类型。 |

### Model

支持设备PhoneTabletWearable

type Model = healthModels.BloodOxygenSaturation

血氧采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.BloodOxygenSaturation](health-api-healthmodels.md#section4460144920180) | 血氧采样数据模型。 |

### Fields

支持设备PhoneTabletWearable

type Fields = healthFields.BloodOxygenSaturation

血氧采样数据字段列表。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthFields.BloodOxygenSaturation](health-api-healthfields.md#section445762631310) | 血氧采样数据字段列表。 |

### AggregateResult

支持设备PhoneTabletWearable

type AggregateResult = healthModels.BloodOxygenSaturationAggregateResult

血氧采样数据聚合统计结果模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.BloodOxygenSaturationAggregateResult](health-api-healthmodels.md#section597231954018) | 血氧采样数据聚合统计结果模型 |

### AggregateRequest

支持设备PhoneTabletWearable

type AggregateRequest = healthModels.BloodOxygenSaturationAggregateRequest

血氧采样数据聚合统计请求模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.BloodOxygenSaturationAggregateRequest](health-api-healthmodels.md#section362414246403) | 血氧采样数据聚合统计请求模型 |

### AggregateFields

支持设备PhoneTabletWearable

type AggregateFields = healthFields.BloodOxygenSaturationAggregation

血氧采样数据支持的聚合统计字段列表。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthFields.BloodOxygenSaturationAggregation](health-api-healthfields.md#section1669661225716) | 血氧采样数据支持的聚合统计字段列表。 |

## bloodPressure

支持设备PhoneTabletWearable

血压数据类型常量及数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

### 常量

支持设备PhoneTabletWearable

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| DATA_TYPE | [healthStore.DataType](health-api-healthstore.md#section136147472298) | 血压数据类型。 |

### Model

支持设备PhoneTabletWearable

type Model = healthModels.BloodPressure

血压采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.BloodPressure](health-api-healthmodels.md#section3682114103016) | 血压采样数据模型。 |

### Fields

支持设备PhoneTabletWearable

type Fields = healthFields.BloodPressure

血压采样数据字段列表。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthFields.BloodPressure](health-api-healthfields.md#section757514113583) | 血压采样数据字段列表。 |

## bodyTemperature

支持设备PhoneTabletWearable

体温数据类型常量及数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

### 常量

支持设备PhoneTabletWearable

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| DATA_TYPE | [healthStore.DataType](health-api-healthstore.md#section136147472298) | 体温数据类型。 |

### Model

支持设备PhoneTabletWearable

type Model = healthModels.BodyTemperature

体温采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.BodyTemperature](health-api-healthmodels.md#section163973109173) | 体温采样数据模型。 |

### Fields

支持设备PhoneTabletWearable

type Fields = healthFields.BodyTemperature

体温采样数据字段列表。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthFields.BodyTemperature](health-api-healthfields.md#section169357517159) | 体温采样数据字段列表。 |

### AggregateResult

支持设备PhoneTabletWearable

type AggregateResult = healthModels.BodyTemperatureAggregateResult

体温采样数据聚合统计结果模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.BodyTemperatureAggregateResult](health-api-healthmodels.md#section6662725124415) | 体温采样数据聚合统计结果模型。 |

### AggregateRequest

支持设备PhoneTabletWearable

type AggregateRequest = healthModels.BodyTemperatureAggregateRequest

体温采样数据聚合统计请求模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.BodyTemperatureAggregateRequest](health-api-healthmodels.md#section3663325204419) | 体温采样数据聚合统计请求模型。 |

### AggregateFields

支持设备PhoneTabletWearable

type AggregateFields = healthFields.BodyTemperatureAggregation

体温采样数据支持的聚合统计字段列表。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthFields.BodyTemperatureAggregation](health-api-healthfields.md#section0126118114915) | 体温采样数据支持的聚合统计字段列表。 |

## dailyActivities

支持设备PhoneTabletWearable

日常活动数据类型常量及数据模型。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

### 常量

支持设备PhoneTabletWearable

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| DATA_TYPE | [healthStore.DataType](health-api-healthstore.md#section136147472298) | 日常活动数据类型。 |

### Model

支持设备PhoneTabletWearable

type Model = healthModels.DailyActivities

日常活动采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.DailyActivities](health-api-healthmodels.md#section1950102725213) | 日常活动采样数据模型。 |

### Fields

支持设备PhoneTabletWearable

type Fields = healthFields.DailyActivities

日常活动采样数据字段列表。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthFields.DailyActivities](health-api-healthfields.md#section19505904120) | 日常活动采样数据字段列表。 |

### AggregateResult

支持设备PhoneTabletWearable

type AggregateResult = healthModels.DailyActivitiesAggregateResult

日常活动采样数据聚合统计结果模型。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.DailyActivitiesAggregateResult](health-api-healthmodels.md#section197361850135310) | 日常活动采样数据聚合结果模型。 |

### AggregateRequest

支持设备PhoneTabletWearable

type AggregateRequest = healthModels.DailyActivitiesAggregateRequest

日常活动采样数据聚合统计请求模型。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.DailyActivitiesAggregateRequest](health-api-healthmodels.md#section96562416465) | 日常活动采样数据聚合请求模型。 |

### AggregateFields

支持设备PhoneTabletWearable

type AggregateFields = healthFields.DailyActivitiesAggregation

日常活动采样数据支持的聚合统计字段列表。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthFields.DailyActivitiesAggregation](health-api-healthfields.md#section21520371218) | 日常活动采样数据支持的聚合统计字段列表。 |

## emotion

支持设备PhoneTabletWearable

情绪数据类型常量及数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.1.0(18)

### 常量

支持设备PhoneTabletWearable

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.1.0(18)

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| DATA_TYPE | [healthStore.DataType](health-api-healthstore.md#section136147472298) | 情绪数据类型。 |

### Model

支持设备PhoneTabletWearable

type Model = healthModels.Emotion

情绪采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.1.0(18)

| 类型 | **说明** |
| --- | --- |
| [healthModels.Emotion](health-api-healthmodels.md#section1360442913818) | 情绪采样数据模型。 |

### Fields

支持设备PhoneTabletWearable

type Fields = healthFields.Emotion

情绪采样数据字段列表。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.1.0(18)

| 类型 | **说明** |
| --- | --- |
| [healthFields.Emotion](health-api-healthfields.md#section19971754101817) | 情绪采样数据字段列表。 |

## heartRate

支持设备PhoneTabletWearable

动态心率数据类型常量及数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

### 常量

支持设备PhoneTabletWearable

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| DATA_TYPE | [healthStore.DataType](health-api-healthstore.md#section136147472298) | 动态心率数据类型。 |

### Model

支持设备PhoneTabletWearable

type Model = healthModels.HeartRate

动态心率采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.HeartRate](health-api-healthmodels.md#section158575417544) | 动态心率采样数据模型。 |

### Fields

支持设备PhoneTabletWearable

type Fields = healthFields.HeartRate

动态心率采样数据字段列表。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthFields.HeartRate](health-api-healthfields.md#section370919372088) | 动态心率采样数据字段列表。 |

### AggregateResult

支持设备PhoneTabletWearable

type AggregateResult = healthModels.HeartRateAggregateResult

动态心率采样数据聚合统计结果模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.HeartRateAggregateResult](health-api-healthmodels.md#section1618986154718) | 动态心率采样数据聚合统计结果模型。 |

### AggregateRequest

支持设备PhoneTabletWearable

type AggregateRequest = healthModels.HeartRateAggregateRequest

动态心率采样数据聚合统计请求模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.HeartRateAggregateRequest](health-api-healthmodels.md#section419015624713) | 动态心率采样数据聚合统计请求模型。 |

### AggregateFields

支持设备PhoneTabletWearable

type AggregateFields = healthFields.HeartRateAggregation

动态心率采样数据支持的聚合统计字段列表。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthFields.HeartRateAggregation](health-api-healthfields.md#section16703114311507) | 动态心率采样数据支持的聚合统计字段列表。 |

## heartRateVariability

支持设备PhoneTabletWearable

心率变异性数据类型常量及数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.1.0(18)

### 常量

支持设备PhoneTabletWearable

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.1.0(18)

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| DATA_TYPE | [healthStore.DataType](health-api-healthstore.md#section136147472298) | 心率变异性数据类型。 |

### Model

支持设备PhoneTabletWearable

type Model = healthModels.HeartRateVariability

心率变异性采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.1.0(18)

| 类型 | **说明** |
| --- | --- |
| [healthModels.HeartRateVariability](health-api-healthmodels.md#section476295519419) | 心率变异性采样数据模型。 |

### Fields

支持设备PhoneTabletWearable

type Fields = healthFields.HeartRateVariability

心率变异性采样数据字段列表。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.1.0(18)

| 类型 | **说明** |
| --- | --- |
| [healthFields.HeartRateVariability](health-api-healthfields.md#section19727135714284) | 心率变异性采样数据字段列表。 |

## height

支持设备PhoneTabletWearable

身高数据类型常量及数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

### 常量

支持设备PhoneTabletWearable

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| DATA_TYPE | [healthStore.DataType](health-api-healthstore.md#section136147472298) | 身高数据类型。 |

### Model

支持设备PhoneTabletWearable

type Model = healthModels.Height

身高采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.Height](health-api-healthmodels.md#section53612024115018) | 身高采样数据模型。 |

### Fields

支持设备PhoneTabletWearable

type Fields = healthFields.Height

身高采样数据字段列表。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthFields.Height](health-api-healthfields.md#section8653722114617) | 身高采样数据字段列表。 |

## restingHeartRate

支持设备PhoneTabletWearable

静息心率数据类型常量及数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

### 常量

支持设备PhoneTabletWearable

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| DATA_TYPE | [healthStore.DataType](health-api-healthstore.md#section136147472298) | 静息心率数据类型。 |

### Model

支持设备PhoneTabletWearable

type Model = healthModels.RestingHeartRate

静息心率采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.RestingHeartRate](health-api-healthmodels.md#section15611411402) | 静息心率采样数据模型。 |

### Fields

支持设备PhoneTabletWearable

type Fields = healthFields.RestingHeartRate

静息心率采样数据字段列表。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthFields.RestingHeartRate](health-api-healthfields.md#section126714462018) | 静息心率采样数据字段列表。 |

### AggregateResult

支持设备PhoneTabletWearable

type AggregateResult = healthModels.RestingHeartRateAggregateResult

静息心率采样数据聚合统计结果模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.RestingHeartRateAggregateResult](health-api-healthmodels.md#section179020215478) | 静息心率采样数据聚合统计结果模型。 |

### AggregateRequest

支持设备PhoneTabletWearable

type AggregateRequest = healthModels.RestingHeartRateAggregateRequest

静息心率采样数据聚合统计请求模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.RestingHeartRateAggregateRequest](health-api-healthmodels.md#section690314211475) | 静息心率采样数据聚合统计请求模型。 |

### AggregateFields

支持设备PhoneTabletWearable

type AggregateFields = healthFields.RestingHeartRateAggregation

静息心率采样数据支持的聚合统计字段列表。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthFields.RestingHeartRateAggregation](health-api-healthfields.md#section11821829192414) | 静息心率采样数据支持的聚合统计字段列表。 |

## skinTemperature

支持设备PhoneTabletWearable

皮肤体温数据类型常量及数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

### 常量

支持设备PhoneTabletWearable

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| DATA_TYPE | [healthStore.DataType](health-api-healthstore.md#section136147472298) | 皮肤体温数据类型。 |

### Model

支持设备PhoneTabletWearable

type Model = healthModels.SkinTemperature

皮肤体温采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.SkinTemperature](health-api-healthmodels.md#section20161955257) | 皮肤体温采样数据模型。 |

### Fields

支持设备PhoneTabletWearable

type Fields = healthFields.SkinTemperature

皮肤体温采样数据字段列表。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthFields.SkinTemperature](health-api-healthfields.md#section1987717196217) | 皮肤体温采样数据字段列表。 |

### AggregateResult

支持设备PhoneTabletWearable

type AggregateResult = healthModels.SkinTemperatureAggregateResult

皮肤体温采样数据聚合统计结果模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.SkinTemperatureAggregateResult](health-api-healthmodels.md#section196931933174713) | 皮肤体温采样数据聚合统计结果模型。 |

### AggregateRequest

支持设备PhoneTabletWearable

type AggregateRequest = healthModels.SkinTemperatureAggregateRequest

皮肤体温采样数据聚合统计请求模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.SkinTemperatureAggregateRequest](health-api-healthmodels.md#section17694123374713) | 皮肤体温采样数据聚合统计请求模型。 |

### AggregateFields

支持设备PhoneTabletWearable

type AggregateFields = healthFields.SkinTemperatureAggregation

皮肤体温采样数据支持的聚合统计字段列表。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthFields.SkinTemperatureAggregation](health-api-healthfields.md#section140143554319) | 皮肤体温采样数据支持的聚合统计字段列表。 |

## stress

支持设备PhoneTabletWearable

压力数据类型常量及数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

### 常量

支持设备PhoneTabletWearable

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| DATA_TYPE | [healthStore.DataType](health-api-healthstore.md#section136147472298) | 压力数据类型。 |

### Model

支持设备PhoneTabletWearable

type Model = healthModels.Stress

压力采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.Stress](health-api-healthmodels.md#section91515324419) | 压力采样数据模型。 |

### Fields

支持设备PhoneTabletWearable

type Fields = healthFields.Stress

压力采样数据字段列表。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthFields.Stress](health-api-healthfields.md#section1199164115227) | 压力采样数据字段列表。 |

### AggregateResult

支持设备PhoneTabletWearable

type AggregateResult = healthModels.StressAggregateResult

压力采样数据聚合统计结果模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.StressAggregateResult](health-api-healthmodels.md#section9313947104710) | 压力采样数据聚合统计结果模型。 |

### AggregateRequest

支持设备PhoneTabletWearable

type AggregateRequest = healthModels.StressAggregateRequest

压力采样数据聚合统计请求模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.StressAggregateRequest](health-api-healthmodels.md#section2031411477477) | 压力采样数据聚合统计请求模型。 |

### AggregateFields

支持设备PhoneTabletWearable

type AggregateFields = healthFields.StressAggregation

压力采样数据支持的聚合统计字段列表。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthFields.StressAggregation](health-api-healthfields.md#section58707765616) | 压力采样数据支持的聚合统计字段列表。 |

## weight

支持设备PhoneTabletWearable

体重数据类型常量及数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

### 常量

支持设备PhoneTabletWearable

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| DATA_TYPE | [healthStore.DataType](health-api-healthstore.md#section136147472298) | 体重数据类型。 |

### Model

支持设备PhoneTabletWearable

type Model = healthModels.Weight

体重采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthModels.Weight](health-api-healthmodels.md#section82991615171110) | 体重采样数据模型。 |

### Fields

支持设备PhoneTabletWearable

type Fields = healthFields.Weight

体重采样数据字段列表。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthFields.Weight](health-api-healthfields.md#section1534182411503) | 体重采样数据字段列表。 |
