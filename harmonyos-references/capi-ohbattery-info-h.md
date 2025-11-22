---
title: ohbattery_info.h-头文件-C API-Basic Services Kit（基础服务）-基础功能-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-ohbattery-info-h
generated: '2025-10-18 12:01:58'
---

## 概述

支持设备PhonePC/2in1TabletWearable

声明电池API以获取当前电池容量和电源类型的信息，定义电池相应常见事件。

**库：** libohbattery_info.so

**系统能力：** SystemCapability.PowerManager.BatteryManager.Core

**起始版本：** 13

**相关模块：** [OH_BatteryInfo](capi-oh-batteryinfo.md)

## 汇总

支持设备PhonePC/2in1TabletWearable

### 枚举

支持设备PhonePC/2in1TabletWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [BatteryInfo_BatteryPluggedType](capi-ohbattery-info-h.md#batteryinfo_batterypluggedtype) | BatteryInfo_BatteryPluggedType | 定义插入类型。 |

### 函数

支持设备PhonePC/2in1TabletWearable

| 名称 | 描述 |
| --- | --- |
| [int32_t OH_BatteryInfo_GetCapacity()](capi-ohbattery-info-h.md#oh_batteryinfo_getcapacity) | 返回当前电池容量。 |
| [BatteryInfo_BatteryPluggedType OH_BatteryInfo_GetPluggedType()](capi-ohbattery-info-h.md#oh_batteryinfo_getpluggedtype) | 返回当前插入的类型。 |

### 变量

支持设备PhonePC/2in1TabletWearable

| 名称 | 描述 |
| --- | --- |
| static const char \* COMMON_EVENT_KEY_CAPACITY = "soc" | 标识电池容量变化后发送的常见事件。  **起始版本：** 13  **系统能力：** SystemCapability.PowerManager.BatteryManager.Core |
| static const char \* COMMON_EVENT_KEY_CHARGE_STATE = "chargeState" | 标识充电状态更改后发送的常见事件。  **起始版本：** 13 |
| static const char \* COMMON_EVENT_KEY_PLUGGED_TYPE = "pluggedType" | 标识插入类型更改后发送的常见事件。  **起始版本：** 13 |

## 枚举类型说明

支持设备PhonePC/2in1TabletWearable

### BatteryInfo_BatteryPluggedType

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum BatteryInfo_BatteryPluggedType
```

**描述**

定义插入类型。

**起始版本：** 13

| 枚举项 | 描述 |
| --- | --- |
| PLUGGED_TYPE_NONE = 0 | 电源已拔下。 |
| PLUGGED_TYPE_AC = 1 | 电源是交流充电。 |
| PLUGGED_TYPE_USB = 2 | 电源是USB DC充电。 |
| PLUGGED_TYPE_WIRELESS = 3 | 电源为无线充电。 |
| PLUGGED_TYPE_BUTT = 4 | 预留枚举 |

## 函数说明

支持设备PhonePC/2in1TabletWearable

### OH_BatteryInfo_GetCapacity()

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```scss
1. int32_t OH_BatteryInfo_GetCapacity()
```

**描述**

返回当前电池容量。

**系统能力：** SystemCapability.PowerManager.BatteryManager.Core

**起始版本：** 13

**返回：**

| 类型 | 说明 |
| --- | --- |
| int32_t | 返回介于0和100之间的数字。 |

### OH_BatteryInfo_GetPluggedType()

支持设备PhonePC/2in1TabletWearable

收起

自动换行

深色代码主题

复制

```scss
1. BatteryInfo_BatteryPluggedType OH_BatteryInfo_GetPluggedType()
```

**描述**

返回当前插入的类型。

**系统能力：** SystemCapability.PowerManager.BatteryManager.Core

**起始版本：** 13

**返回：**

| 类型 | 说明 |
| --- | --- |
| [BatteryInfo_BatteryPluggedType](capi-ohbattery-info-h.md#batteryinfo_batterypluggedtype) | {@link BatteryInfo_BatteryPluggedType#PLUGGED_TYPE_NONE} 如果电源被拔下。  [PLUGGED_TYPE_AC](capi-ohbattery-info-h.md#batteryinfo_batterypluggedtype) 如果电源是AC充电。  [PLUGGED_TYPE_USB](capi-ohbattery-info-h.md#batteryinfo_batterypluggedtype) 如果电源是USB DC充电。  [PLUGGED_TYPE_WIRELESS](capi-ohbattery-info-h.md#batteryinfo_batterypluggedtype) 如果电源是无线充电。  [PLUGGED_TYPE_BUTT](capi-ohbattery-info-h.md#batteryinfo_batterypluggedtype) 如果类型未知。 |
