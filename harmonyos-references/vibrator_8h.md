---
title: vibrator.h-头文件-C API-Sensor Service Kit（传感器服务）-硬件-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/vibrator_8h
generated: '2025-10-18 12:30:18'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

为您提供标准的开放api，用于控制马达振动的启停。

**库**：libohvibrator.z.so

**系统能力**：SystemCapability.Sensors.MiscDevice

**起始版本**：11

**相关模块**：[Vibrator](_vibrator.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [OHOS::Sensors::OH_Vibrator_PlayVibration](vibrator_8h.md#oh_vibrator_playvibration)(int32_t duration, Vibrator_Attribute attribute) | 控制马达在指定时间内持续振动。 |
| [OHOS::Sensors::OH_Vibrator_PlayVibrationCustom](vibrator_8h.md#oh_vibrator_playvibrationcustom)(Vibrator_FileDescription fileDescription, Vibrator_Attribute vibrateAttribute) | 播放自定义振动序列。 |
| [OHOS::Sensors::OH_Vibrator_Cancel](vibrator_8h.md#oh_vibrator_cancel)() | 停止马达振动。 |

## 函数说明

支持设备PhonePC/2in1TabletTVWearable

### OH_Vibrator_Cancel()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OHOS::Sensors::OH_Vibrator_Cancel()
```

**描述**：

停止马达振动。

**起始版本**：11

**返回**：

如果操作成功，则返回0；否则返回非零值。请参阅 [Vibrator_ErrorCode](_vibrator.md#vibrator_errorcode)。

**Permission**:

ohos.permission.VIBRATE

### OH_Vibrator_PlayVibration()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OHOS::Sensors::OH_Vibrator_PlayVibration(int32_t duration, Vibrator_Attribute attribute)
```

**描述**：

控制马达在指定时间内持续振动。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| duration | 振动时长，单位：毫秒。取值范围是（0,1800000]区间的所有整数 |
| attribute | 振动属性，请参考 [Vibrator_Attribute](_vibrator.md#vibrator_attribute)。 |

**返回**：

如果操作成功，则返回0；否则返回非零值。请参阅 [Vibrator_ErrorCode](_vibrator.md#vibrator_errorcode)。

**Permission**:

ohos.permission.VIBRATE

### OH_Vibrator_PlayVibrationCustom()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OHOS::Sensors::OH_Vibrator_PlayVibrationCustom(Vibrator_FileDescription fileDescription, Vibrator_Attribute vibrateAttribute)
```

**描述**：

播放自定义振动序列。

**起始版本**：11

**参数**：

| 名称 | 描述 |
| --- | --- |
| fileDescription | 自定义振动效果文件描述符，请参阅 [Vibrator_FileDescription](_vibrator.md#vibrator_filedescription)。 |
| vibrateAttribute | 振动属性，请参阅 [Vibrator_Attribute](_vibrator.md#vibrator_attribute)。 |

**返回**：

如果操作成功，则返回0；否则返回非零值。请参阅 [Vibrator_ErrorCode](_vibrator.md#vibrator_errorcode)。

**Permission**:

ohos.permission.VIBRATE
