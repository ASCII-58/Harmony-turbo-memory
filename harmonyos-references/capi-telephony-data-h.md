---
title: telephony_data.h-头文件-C API-Telephony Kit（蜂窝通信服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-telephony-data-h
generated: '2025-10-18 11:54:16'
---

## 概述

支持设备PhoneTabletWearable

为电话蜂窝数据定义C接口。

**引用文件：** <telephony/core_service/telephony_radio.h>

**库：** libtelephony_data.so

**系统能力：** SystemCapability.Telephony.CellularData

**起始版本：** 13

**相关模块：** [Telephony](capi-telephony.md)

## 汇总

支持设备PhoneTabletWearable

### 函数

支持设备PhoneTabletWearable

| 名称 | 描述 |
| --- | --- |
| [int32_t OH_Telephony_GetDefaultCellularDataSlotId(void)](capi-telephony-data-h.md#oh_telephony_getdefaultcellulardataslotid) | 获取默认移动数据的SIM卡接口。 |

## 函数说明

支持设备PhoneTabletWearable

### OH_Telephony_GetDefaultCellularDataSlotId()

支持设备PhoneTabletWearable

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OH_Telephony_GetDefaultCellularDataSlotId(void)
```

**描述**

获取默认移动数据的SIM卡接口。

**系统能力：** SystemCapability.Telephony.CellularData

**起始版本：** 13

**返回：**

| 类型 | 说明 |
| --- | --- |
| int32_t | 默认移动数据的SIM卡接口 (0 表示卡槽1, 1 表示卡槽2)。 |
