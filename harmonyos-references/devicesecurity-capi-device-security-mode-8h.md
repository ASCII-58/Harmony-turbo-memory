---
title: device_security_mode.h-头文件-C API-Device Security Kit（设备安全服务）-安全-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/devicesecurity-capi-device-security-mode-8h
generated: '2025-10-18 11:12:33'
---

## 概述

支持设备PhonePC/2in1Tablet

文件中定义了与设备安全模式相关的函数。

**库：**libdevice_security_mode.z.so

**系统能力：**SystemCapability.Security.SafetyDetect

**起始版本：**5.0.1(13)

**相关模块：**[DeviceSecurityMode](devicesecurity-capi-devicesecuritymode.md)

## 汇总

支持设备PhonePC/2in1Tablet

### 类型定义

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| typedef enum [DSM_DeviceSecurityMode](devicesecurity-capi-devicesecuritymode.md#section1753134381213) [DSM_DeviceSecurityMode](devicesecurity-capi-devicesecuritymode.md#section17561511173514) | 设备安全模式枚举类型定义。 |

### 枚举

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [DSM_DeviceSecurityMode](devicesecurity-capi-devicesecuritymode.md#section1753134381213) {  DSM_NORMAL_MODE = 0,  DSM_SECURE_SHIELD_MODE = 1  } | 设备安全模式枚举值。 |

### 函数

支持设备PhonePC/2in1Tablet

| 名称 | 描述 |
| --- | --- |
| [DSM_DeviceSecurityMode](devicesecurity-capi-devicesecuritymode.md#section1753134381213) [HMS_DSM_GetDeviceSecurityMode()](devicesecurity-capi-devicesecuritymode.md#section556519812196) | 查询当前设备安全模式。 |
