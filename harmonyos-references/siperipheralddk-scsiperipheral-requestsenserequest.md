---
title: ScsiPeripheral_RequestSenseRequest-结构体-C API-Driver Development Kit（驱动开发服务）-硬件-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/siperipheralddk-scsiperipheral-requestsenserequest
generated: '2025-10-18 12:22:43'
---

## 概述

支持设备PC/2in1

SCSI命令（request sense）的请求结构体。

**起始版本：** 18

**相关模块：** [SCSIPeripheralDDK](capi-scsiperipheralddk.md)

**所在头文件：** [scsi_peripheral_types.h](capi-scsi-peripheral-types-h.md)

## 汇总

支持设备PC/2in1

### 成员变量

支持设备PC/2in1

| 名称 | 描述 |
| --- | --- |
| uint8_t allocationLength | Allocation length字段，指定了请求方向发起者（通常是主机）为响应数据准备的缓冲区大小。 |
| uint8_t control | Control字段，用于指定一些控制信息。 |
| uint8_t byte1 | CDB的第一个字节。 |
| uint32_t timeout | 超时时间(单位: 毫秒)。 |
