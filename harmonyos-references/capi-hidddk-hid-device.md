---
title: Hid_Device-结构体-C API-Driver Development Kit（驱动开发服务）-硬件-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-hidddk-hid-device
generated: '2025-10-18 12:20:44'
---

## 概述

支持设备PC/2in1

设备基本信息。

**起始版本：** 11

**相关模块：** [HidDdk](capi-hidddk.md)

**所在头文件：** [hid_ddk_types.h](capi-hid-ddk-types-h.md)

## 汇总

支持设备PC/2in1

### 成员变量

支持设备PC/2in1

| 名称 | 描述 |
| --- | --- |
| const char\* deviceName | 设备名称 |
| uint16_t vendorId | 厂商ID |
| uint16_t productId | 产品ID |
| uint16_t version | 版本号 |
| uint16_t bustype | 总线类型 |
| Hid_DeviceProp\* properties | 设备特性 |
| uint16_t propLength | 设备特性数量 |
