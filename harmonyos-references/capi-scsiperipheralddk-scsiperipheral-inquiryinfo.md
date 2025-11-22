---
title: ScsiPeripheral_InquiryInfo-结构体-C API-Driver Development Kit（驱动开发服务）-硬件-系统 -
  华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-scsiperipheralddk-scsiperipheral-inquiryinfo
generated: '2025-10-18 12:22:26'
---

## 概述

支持设备PC/2in1

SCSI inquiry 数据。

**起始版本：** 18

**相关模块：** [SCSIPeripheralDDK](capi-scsiperipheralddk.md)

**所在头文件：** [scsi_peripheral_types.h](capi-scsi-peripheral-types-h.md)

## 汇总

支持设备PC/2in1

### 成员变量

支持设备PC/2in1

| 名称 | 描述 |
| --- | --- |
| uint8_t deviceType | 设备类型。 |
| char idVendor | 制造商 id。 |
| char idProduct | 生产商 id。 |
| char revProduct | 产品版本。 |
| ScsiPeripheral_DeviceMemMap\* data | 所有的查询数据。 |
