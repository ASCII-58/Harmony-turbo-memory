---
title: vibrator_type.h-头文件-C API-Sensor Service Kit（传感器服务）-硬件-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/vibrator_type_8h
generated: '2025-10-18 12:30:21'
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

### 结构体

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Vibrator_Attribute](_vibrator_attribute.md) | 马达属性。 |
| [Vibrator_FileDescription](_vibrator_file_description.md) | 振动文件描述。 |

### 类型定义

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Vibrator_ErrorCode](_vibrator.md#vibrator_errorcode) | 为用户定义错误码。 |
| [Vibrator_Usage](_vibrator.md#vibrator_usage) | 振动优先级。 |
| [Vibrator_Attribute](_vibrator.md#vibrator_attribute) | 马达属性。 |
| [Vibrator_FileDescription](_vibrator.md#vibrator_filedescription) | 振动文件描述。 |

### 枚举

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Vibrator_ErrorCode](_vibrator.md#vibrator_errorcode) : int32_t {  PERMISSION_DENIED = 201  PARAMETER_ERROR = 401,  [UNSUPPORTED] = 801,  [DEVICE_OPERATION_FAILED = 14600101  } | 为用户定义错误码。 |
| [Vibrator_Usage](_vibrator.md#vibrator_usage) {  USAGE_UNKNOWN = 0,  USAGE_ALARM = 1,  USAGE_RING = 2,  USAGE_NOTIFICATION = 3,  USAGE_COMMUNICATION = 4,  USAGE_TOUCH = 5,  USAGE_MEDIA = 6,  USAGE_PHYSICAL_FEEDBACK = 7,  USAGE_SIMULATE_REALITY = 8,  USAGE_MAX = 9  } | 振动优先级。 |
