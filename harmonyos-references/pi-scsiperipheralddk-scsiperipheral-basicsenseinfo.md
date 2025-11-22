---
title: ScsiPeripheral_BasicSenseInfo-结构体-C API-Driver Development Kit（驱动开发服务）-硬件-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/pi-scsiperipheralddk-scsiperipheral-basicsenseinfo
generated: '2025-10-18 12:22:58'
---

## 概述

支持设备PC/2in1

sense data的基本信息。

**起始版本：** 18

**相关模块：** [SCSIPeripheralDDK](capi-scsiperipheralddk.md)

**所在头文件：** [scsi_peripheral_types.h](capi-scsi-peripheral-types-h.md)

## 汇总

支持设备PC/2in1

### 成员变量

支持设备PC/2in1

| 名称 | 描述 |
| --- | --- |
| uint8_t responseCode | 响应码。 |
| bool valid | 信息有效标志位。 |
| uint64_t information | Information字段。 |
| uint64_t commandSpecific | Command-specific information字段。 |
| bool sksv | Sense key specific字段的标志位。 |
| uint32_t senseKeySpecific | Sense key specific字段。 |
