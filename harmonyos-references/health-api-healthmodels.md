---
title: healthModels(运动健康数据模型)-运动健康数据类型常量及模型定义-ArkTS API-Health Service Kit（运动健康服务）-应用服务
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/health-api-healthmodels
generated: '2025-10-18 17:45:10'
---

本模块提供运动健康数据模型。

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

此模块为healthStore子模块，需通过healthStore.healthModels方式使用。

## Adventures

支持设备PhoneTabletWearable

type Adventures = healthStore.ExerciseSequence<healthFields.AdventuresSummary, healthFields.AdventuresDetail>

户外探险锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.AdventuresSummary](health-api-healthfields.md#section1679513731311), [healthFields.AdventuresDetail](health-api-healthfields.md#section16124059161013)> | 户外探险锻炼记录数据模型。 |

## Basketball

支持设备PhoneTabletWearable

type Basketball = healthStore.ExerciseSequence<healthFields.BasketballSummary, healthFields.BasketballDetail>

篮球锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.BasketballSummary](health-api-healthfields.md#section10673222193111), [healthFields.BasketballDetail](health-api-healthfields.md#section1351703362917)> | 篮球锻炼记录数据模型。 |

## Biathlon

支持设备PhoneTabletWearable

type Biathlon = healthStore.ExerciseSequence<healthFields.BiathlonSummary, healthFields.BiathlonDetail>

冬季两项锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.BiathlonSummary](health-api-healthfields.md#section17960123155119), [healthFields.BiathlonDetail](health-api-healthfields.md#section16793944164419)> | 冬季两项锻炼记录数据模型。 |

## BloodOxygenSaturation

支持设备PhoneTabletWearable

type BloodOxygenSaturation = healthStore.SamplePoint<healthFields.BloodOxygenSaturation>

血氧采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.SamplePoint](health-api-healthstore.md#section341712418323)<[healthFields.BloodOxygenSaturation](health-api-healthfields.md#section445762631310)> | 血氧采样数据模型。 |

## BloodOxygenSaturationAggregateRequest

支持设备PhoneTabletWearable

type BloodOxygenSaturationAggregateRequest = healthStore.AggregateRequest<healthFields.BloodOxygenSaturationAggregation>

血氧采样数据聚合统计请求模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.AggregateRequest](health-api-healthstore.md#section599483722019)<[healthFields.BloodOxygenSaturationAggregation](health-api-healthfields.md#section1669661225716)> | 血氧采样数据聚合统计请求模型。 |

## BloodOxygenSaturationAggregateResult

支持设备PhoneTabletWearable

type BloodOxygenSaturationAggregateResult = healthStore.AggregateResult<healthFields.BloodOxygenSaturationAggregation>

血氧聚合结果数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.AggregateResult](health-api-healthstore.md#section19656142151412)<[healthFields.BloodOxygenSaturationAggregation](health-api-healthfields.md#section1669661225716)> | 血氧聚合结果数据模型。 |

## BloodPressure

支持设备PhoneTabletWearable

type BloodPressure = healthStore.SamplePoint<healthFields.BloodPressure>

血压采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.SamplePoint](health-api-healthstore.md#section341712418323)<[healthFields.BloodPressure](health-api-healthfields.md#section757514113583)> | 血压采样数据模型。 |

## Bmx

支持设备PhoneTabletWearable

type Bmx = healthStore.ExerciseSequence<healthFields.CyclingSummary, healthFields.CyclingDetail>

BMX自行车锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.CyclingSummary](health-api-healthfields.md#section18131342132411), [healthFields.CyclingDetail](health-api-healthfields.md#section1292902313238)> | BMX自行车锻炼记录数据模型。 |

## BodyTemperature

支持设备PhoneTabletWearable

type BodyTemperature = healthStore.SamplePoint<healthFields.BodyTemperature>

体温采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.SamplePoint](health-api-healthstore.md#section341712418323)<[healthFields.BodyTemperature](health-api-healthfields.md#section169357517159)> | 体温采样数据模型。 |

## BodyTemperatureAggregateRequest

支持设备PhoneTabletWearable

type BodyTemperatureAggregateRequest = healthStore.AggregateRequest<healthFields.BodyTemperatureAggregation>

体温采样数据聚合统计请求模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.AggregateRequest](health-api-healthstore.md#section599483722019)<[healthFields.BodyTemperatureAggregation](health-api-healthfields.md#section0126118114915)> | 体温采样数据聚合统计请求模型。 |

## BodyTemperatureAggregateResult

支持设备PhoneTabletWearable

type BodyTemperatureAggregateResult = healthStore.AggregateResult<healthFields.BodyTemperatureAggregation>

体温聚合结果数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.AggregateResult](health-api-healthstore.md#section19656142151412)<[healthFields.BodyTemperatureAggregation](health-api-healthfields.md#section0126118114915)> | 体温聚合结果数据模型。 |

## BreathHoldingTest

支持设备PhoneTabletWearable

type BreathHoldingTest = healthStore.ExerciseSequence<healthFields.BreathHoldingTestSummary, healthFields.BreathHoldingTestDetail>

闭气测试锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.BreathHoldingTestSummary](health-api-healthfields.md#section12738114515162), [healthFields.BreathHoldingTestDetail](health-api-healthfields.md#section187211129175913)> | 闭气测试锻炼记录数据模型。 |

## BreathHoldingTrain

支持设备PhoneTabletWearable

type BreathHoldingTrain = healthStore.ExerciseSequence<healthFields.BreathHoldingTrainSummary, healthFields.BreathHoldingTrainDetail>

闭气训练锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.BreathHoldingTrainSummary](health-api-healthfields.md#section12107151151615), [healthFields.BreathHoldingTrainDetail](health-api-healthfields.md#section1169317427910)> | 闭气训练锻炼记录数据模型。 |

## Cycling

支持设备PhoneTabletWearable

type Cycling = healthStore.ExerciseSequence<healthFields.CyclingSummary, healthFields.CyclingDetail>

户外骑行锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.CyclingSummary](health-api-healthfields.md#section18131342132411), [healthFields.CyclingDetail](health-api-healthfields.md#section1292902313238)> | 户外骑行锻炼记录数据模型。 |

## DailyActivities

支持设备PhoneTabletWearable

type DailyActivities = healthStore.SamplePoint<healthFields.DailyActivities>

日常活动采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.SamplePoint](health-api-healthstore.md#section341712418323)<[healthFields.DailyActivities](health-api-healthfields.md#section19505904120)> | 日常活动采样数据模型。 |

## DailyActivitiesAggregateRequest

支持设备PhoneTabletWearable

type DailyActivitiesAggregateRequest = healthStore.AggregateRequest<healthFields.DailyActivitiesAggregation>

日常活动采样数据聚合统计请求模型。

**元服务API**：从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.AggregateRequest](health-api-healthstore.md#section599483722019)<[healthFields.DailyActivitiesAggregation](health-api-healthfields.md#section21520371218)> | 日常活动采样数据聚合统计请求模型。 |

## DailyActivitiesAggregateResult

支持设备PhoneTabletWearable

type DailyActivitiesAggregateResult = healthStore.AggregateResult<healthFields.DailyActivitiesAggregation>

日常活动聚合结果数据模型。

**元服务API：**从版本5.0.0(12)开始，该接口支持在元服务中使用。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.AggregateResult](health-api-healthstore.md#section19656142151412)<[healthFields.DailyActivitiesAggregation](health-api-healthfields.md#section21520371218)> | 日常活动聚合结果数据模型。 |

## Diving

支持设备PhoneTabletWearable

type Diving = healthStore.ExerciseSequence<healthFields.DivingSummary, healthFields.DivingDetail>

自由潜水锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.DivingSummary](health-api-healthfields.md#section9861815141011), [healthFields.DivingDetail](health-api-healthfields.md#section3831317111117)> | 自由潜水锻炼记录数据模型。 |

## Elliptical

支持设备PhoneTabletWearable

type Elliptical = healthStore.ExerciseSequence<healthFields.EllipticalSummary, healthFields.EllipticalDetail>

椭圆机锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.EllipticalSummary](health-api-healthfields.md#section161641514131415), [healthFields.EllipticalDetail](health-api-healthfields.md#section593118391380)> | 椭圆机锻炼记录数据模型。 |

## Emotion

支持设备PhoneTabletWearable

type Emotion = healthStore.SamplePoint<healthFields.Emotion>

情绪采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.1.0(18)

| 类型 | **说明** |
| --- | --- |
| [healthStore.SamplePoint](health-api-healthstore.md#section341712418323)<[healthFields.Emotion](health-api-healthfields.md#section19971754101817)> | 情绪采样数据模型。 |

## GolfCourseModel

支持设备PhoneTabletWearable

type GolfCourseModel = healthStore.ExerciseSequence<healthFields.GolfCourseModelSummary, healthFields.GolfCourseModelDetail>

高尔夫场地模式锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.GolfCourseModelSummary](health-api-healthfields.md#section639182623118), [healthFields.GolfCourseModelDetail](health-api-healthfields.md#section2652134511912)> | 高尔夫场地模式锻炼记录数据模型。 |

## GolfPractice

支持设备PhoneTabletWearable

type GolfPractice = healthStore.ExerciseSequence<healthFields.GolfPracticeSummary, healthFields.GolfPracticeDetail>

高尔夫练习场模式锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.GolfPracticeSummary](health-api-healthfields.md#section10209195013439), [healthFields.GolfPracticeDetail](health-api-healthfields.md#section16417153619382)> | 高尔夫练习场模式锻炼记录数据模型。 |

## HeartRate

支持设备PhoneTabletWearable

type HeartRate = healthStore.SamplePoint<healthFields.HeartRate>

动态心率采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.SamplePoint](health-api-healthstore.md#section341712418323)<[healthFields.HeartRate](health-api-healthfields.md#section370919372088)> | 动态心率采样数据模型。 |

## HeartRateAggregateRequest

支持设备PhoneTabletWearable

type HeartRateAggregateRequest = healthStore.AggregateRequest<healthFields.HeartRateAggregation>

动态心率采样数据聚合统计请求模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.AggregateRequest](health-api-healthstore.md#section599483722019)<[healthFields.HeartRateAggregation](health-api-healthfields.md#section16703114311507)> | 动态心率采样数据聚合统计请求模型。 |

## HeartRateAggregateResult

支持设备PhoneTabletWearable

type HeartRateAggregateResult = healthStore.AggregateResult<healthFields.HeartRateAggregation>

动态心率聚合结果数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.AggregateResult](health-api-healthstore.md#section19656142151412)<[healthFields.HeartRateAggregation](health-api-healthfields.md#section16703114311507)> | 动态心率聚合结果数据模型。 |

## HeartRateVariability

支持设备PhoneTabletWearable

type HeartRateVariability = healthStore.SamplePoint<healthFields.HeartRateVariability>

心率变异性采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.1.0(18)

| 类型 | **说明** |
| --- | --- |
| [healthStore.SamplePoint](health-api-healthstore.md#section341712418323)<[healthFields.HeartRateVariability](health-api-healthfields.md#section19727135714284)> | 心率变异性采样数据模型。 |

## Height

支持设备PhoneTabletWearable

type Height = healthStore.SamplePoint<healthFields.Height>

身高采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.SamplePoint](health-api-healthstore.md#section341712418323)<[healthFields.Height](health-api-healthfields.md#section8653722114617)> | 身高采样数据模型。 |

## Hiking

支持设备PhoneTabletWearable

type Hiking = healthStore.ExerciseSequence<healthFields.WalkingSummary, healthFields.WalkingDetail>

徒步锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.WalkingSummary](health-api-healthfields.md#section1532671232411), [healthFields.WalkingDetail](health-api-healthfields.md#section57131952192319)> | 徒步锻炼记录数据模型。 |

## IndoorCycling

支持设备PhoneTabletWearable

type IndoorCycling = healthStore.ExerciseSequence<healthFields.CyclingSummary, healthFields.CyclingDetail>

室内单车锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.CyclingSummary](health-api-healthfields.md#section18131342132411), [healthFields.CyclingDetail](health-api-healthfields.md#section1292902313238)> | 室内单车锻炼记录数据模型。 |

## IndoorRunning

支持设备PhoneTabletWearable

type IndoorRunning = healthStore.ExerciseSequence<healthFields.RunningSummary, healthFields.RunningDetail>

室内跑步锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.RunningSummary](health-api-healthfields.md#section13878173115011), [healthFields.RunningDetail](health-api-healthfields.md#section8876931155019)> | 室内跑步锻炼记录数据模型。 |

## IndoorWalking

支持设备PhoneTabletWearable

type IndoorWalking = healthStore.ExerciseSequence<healthFields.WalkingSummary, healthFields.WalkingDetail>

室内步行锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.WalkingSummary](health-api-healthfields.md#section1532671232411), [healthFields.WalkingDetail](health-api-healthfields.md#section57131952192319)> | 室内步行锻炼记录数据模型。 |

## JumpingRope

支持设备PhoneTabletWearable

type JumpingRope = healthStore.ExerciseSequence<healthFields.JumpingRopeSummary, healthFields.JumpingRopeDetail>

跳绳锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.JumpingRopeSummary](health-api-healthfields.md#section1247995013914), [healthFields.JumpingRopeDetail](health-api-healthfields.md#section54772508914)> | 跳绳锻炼记录数据模型。 |

## MountainHike

支持设备PhoneTabletWearable

type MountainHike = healthStore.ExerciseSequence<healthFields.MountainHikeSummary, healthFields.MountainHikeDetail>

登山锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.MountainHikeSummary](health-api-healthfields.md#section173151241607), [healthFields.MountainHikeDetail](health-api-healthfields.md#section74201810185820)> | 登山锻炼记录数据模型。 |

## OpenWaterSwim

支持设备PhoneTabletWearable

type OpenWaterSwim = healthStore.ExerciseSequence<healthFields.OpenWaterSwimSummary, healthFields.OpenWaterSwimDetail>

开放水域游泳锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.OpenWaterSwimSummary](health-api-healthfields.md#section6757113111619), [healthFields.OpenWaterSwimDetail](health-api-healthfields.md#section1658118501949)> | 开放水域游泳锻炼记录数据模型。 |

## PoolSwim

支持设备PhoneTabletWearable

type PoolSwim = healthStore.ExerciseSequence<healthFields.PoolSwimSummary, healthFields.PoolSwimDetail>

泳池游泳锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.PoolSwimSummary](health-api-healthfields.md#section542225431315), [healthFields.PoolSwimDetail](health-api-healthfields.md#section11261159108)> | 泳池游泳锻炼记录数据模型。 |

## RestingHeartRate

支持设备PhoneTabletWearable

type RestingHeartRate = healthStore.SamplePoint<healthFields.RestingHeartRate>

静息心率采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.SamplePoint](health-api-healthstore.md#section341712418323)<[healthFields.RestingHeartRate](health-api-healthfields.md#section126714462018)> | 静息心率采样数据模型。 |

## RestingHeartRateAggregateRequest

支持设备PhoneTabletWearable

type RestingHeartRateAggregateRequest = healthStore.AggregateRequest<healthFields.RestingHeartRateAggregation>

静息心率采样数据聚合统计请求模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.AggregateRequest](health-api-healthstore.md#section599483722019)<[healthFields.RestingHeartRateAggregation](health-api-healthfields.md#section11821829192414)> | 静息心率采样数据聚合统计请求模型。 |

## RestingHeartRateAggregateResult

支持设备PhoneTabletWearable

type RestingHeartRateAggregateResult = healthStore.AggregateResult<healthFields.RestingHeartRateAggregation>

静息心率聚合结果数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.AggregateResult](health-api-healthstore.md#section19656142151412)<[healthFields.RestingHeartRateAggregation](health-api-healthfields.md#section11821829192414)> | 静息心率聚合结果数据模型。 |

## Rower

支持设备PhoneTabletWearable

type Rower = healthStore.ExerciseSequence<healthFields.RowerSummary, healthFields.RowerDetail>

划船机锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.RowerSummary](health-api-healthfields.md#section1604202162518), [healthFields.RowerDetail](health-api-healthfields.md#section958022142216)> | 划船机锻炼记录数据模型。 |

## Rowing

支持设备PhoneTabletWearable

type Rowing = healthStore.ExerciseSequence<healthFields.RowingSummary, healthFields.RowingDetail>

赛艇锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.RowingSummary](health-api-healthfields.md#section653019515312), [healthFields.RowingDetail](health-api-healthfields.md#section4348954172819)> | 赛艇锻炼记录数据模型。 |

## Running

支持设备PhoneTabletWearable

type Running = healthStore.ExerciseSequence<healthFields.RunningSummary, healthFields.RunningDetail>

户外跑步锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.RunningSummary](health-api-healthfields.md#section13878173115011), [healthFields.RunningDetail](health-api-healthfields.md#section8876931155019)> | 户外跑步锻炼记录数据模型。 |

## ScubaDiving

支持设备PhoneTabletWearable

type ScubaDiving = healthStore.ExerciseSequence<healthFields.ScubaDivingSummary, healthFields.ScubaDivingDetail>

水肺潜水锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.ScubaDivingSummary](health-api-healthfields.md#section318411033320), [healthFields.ScubaDivingDetail](health-api-healthfields.md#section989110199238)> | 水肺潜水锻炼记录数据模型。 |

## Skiing

支持设备PhoneTabletWearable

type Skiing = healthStore.ExerciseSequence<healthFields.SkiingSummary, healthFields.SkiingDetail>

滑雪锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.SkiingSummary](health-api-healthfields.md#section37524095920), [healthFields.SkiingDetail](health-api-healthfields.md#section1119141665514)> | 滑雪锻炼记录数据模型。 |

## SkinTemperature

支持设备PhoneTabletWearable

type SkinTemperature = healthStore.SamplePoint<healthFields.SkinTemperature>

皮肤体温采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.SamplePoint](health-api-healthstore.md#section341712418323)<[healthFields.SkinTemperature](health-api-healthfields.md#section1987717196217)> | 皮肤体温采样数据模型。 |

## SkinTemperatureAggregateRequest

支持设备PhoneTabletWearable

type SkinTemperatureAggregateRequest = healthStore.AggregateRequest<healthFields.SkinTemperatureAggregation>

皮肤体温采样数据聚合统计请求模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.AggregateRequest](health-api-healthstore.md#section599483722019)<[healthFields.SkinTemperatureAggregation](health-api-healthfields.md#section140143554319)> | 皮肤体温采样数据聚合统计请求模型。 |

## SkinTemperatureAggregateResult

支持设备PhoneTabletWearable

type SkinTemperatureAggregateResult = healthStore.AggregateResult<healthFields.SkinTemperatureAggregation>

皮肤体温聚合结果数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.AggregateResult](health-api-healthstore.md#section19656142151412)<[healthFields.SkinTemperatureAggregation](health-api-healthfields.md#section140143554319)> | 皮肤体温聚合结果数据模型。 |

## Sled

支持设备PhoneTabletWearable

type Sled = healthStore.ExerciseSequence<healthFields.SledSummary, healthFields.SledDetail>

滑雪橇锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.SledSummary](health-api-healthfields.md#section1652592714511), [healthFields.SledDetail](health-api-healthfields.md#section14520143010413)> | 滑雪橇锻炼记录数据模型。 |

## SleepNapRecord

支持设备PhoneTabletWearable

type SleepNapRecord = healthStore.HealthSequence<healthFields.SleepNap, healthFields.SleepDetail>

零星小睡健康记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.HealthSequence](health-api-healthstore.md#section1038711561532)<[healthFields.SleepNap](health-api-healthfields.md#section149051398168), [healthFields.SleepDetail](health-api-healthfields.md#section16105838111514)> | 零星小睡健康记录数据模型。 |

## SleepRecord

支持设备PhoneTabletWearable

type SleepRecord = healthStore.HealthSequence<healthFields.Sleep, healthFields.SleepDetail>

夜间睡眠健康记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.HealthSequence](health-api-healthstore.md#section1038711561532)<[healthFields.Sleep](health-api-healthfields.md#section11560114121214), [healthFields.SleepDetail](health-api-healthfields.md#section16105838111514)> | 夜间睡眠健康记录数据模型。 |

## Snowboarding

支持设备PhoneTabletWearable

type Snowboarding = healthStore.ExerciseSequence<healthFields.SnowboardingSummary, healthFields.SnowboardingDetail>

单板滑雪锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.SnowboardingSummary](health-api-healthfields.md#section41271158985), [healthFields.SnowboardingDetail](health-api-healthfields.md#section1593115514711)> | 单板滑雪锻炼记录数据模型。 |

## Spinning

支持设备PhoneTabletWearable

type Spinning = healthStore.ExerciseSequence<healthFields.CyclingSummary, healthFields.CyclingDetail>

动感单车锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.CyclingSummary](health-api-healthfields.md#section18131342132411), [healthFields.CyclingDetail](health-api-healthfields.md#section1292902313238)> | 动感单车锻炼记录数据模型。 |

## Sports

支持设备PhoneTabletWearable

type Sports = healthStore.ExerciseSequence<healthFields.SportsSummary, healthFields.SportsDetail>

通用锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.SportsSummary](health-api-healthfields.md#section15586141212712), [healthFields.SportsDetail](health-api-healthfields.md#section758116127273)> | 通用锻炼记录数据模型。 |

## Stress

支持设备PhoneTabletWearable

type Stress = healthStore.SamplePoint<healthFields.Stress>

压力采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.SamplePoint](health-api-healthstore.md#section341712418323)<[healthFields.Stress](health-api-healthfields.md#section1199164115227)> | 压力采样数据模型。 |

## StressAggregateRequest

支持设备PhoneTabletWearable

type StressAggregateRequest = healthStore.AggregateRequest<healthFields.StressAggregation>

压力采样数据聚合统计请求模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.AggregateRequest](health-api-healthstore.md#section599483722019)<[healthFields.StressAggregation](health-api-healthfields.md#section58707765616)> | 压力采样数据聚合统计请求模型。 |

## StressAggregateResult

支持设备PhoneTabletWearable

type StressAggregateResult = healthStore.AggregateResult<healthFields.StressAggregation>

压力聚合结果数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.AggregateResult](health-api-healthstore.md#section19656142151412)<[healthFields.StressAggregation](health-api-healthfields.md#section58707765616)> | 压力聚合结果数据模型。 |

## TrailRunning

支持设备PhoneTabletWearable

type TrailRunning = healthStore.ExerciseSequence<healthFields.RunningSummary, healthFields.RunningDetail>

越野跑锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.RunningSummary](health-api-healthfields.md#section13878173115011), [healthFields.RunningDetail](health-api-healthfields.md#section8876931155019)> | 越野跑锻炼记录数据模型。 |

## Walking

支持设备PhoneTabletWearable

type Walking = healthStore.ExerciseSequence<healthFields.WalkingSummary, healthFields.WalkingDetail>

户外步行锻炼记录数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.ExerciseSequence](health-api-healthstore.md#section17704373316)<[healthFields.WalkingSummary](health-api-healthfields.md#section1532671232411), [healthFields.WalkingDetail](health-api-healthfields.md#section57131952192319)> | 户外步行锻炼数据模型记录。 |

## Weight

支持设备PhoneTabletWearable

type Weight = healthStore.SamplePoint<healthFields.Weight>

体重采样数据模型。

**系统能力：**SystemCapability.Health.HealthStore

**起始版本：**5.0.0(12)

| 类型 | **说明** |
| --- | --- |
| [healthStore.SamplePoint](health-api-healthstore.md#section341712418323)<[healthFields.Weight](health-api-healthfields.md#section1534182411503)> | 体重采样数据模型。 |
