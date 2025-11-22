---
title: Usb_DeviceArray-结构体-C API-Driver Development Kit（驱动开发服务）-硬件-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-usbddk-usb-devicearray
generated: '2025-10-18 12:24:24'
---

## 概述

支持设备PC/2in1

设备ID清单，用于存放OH_Usb_GetDevices接口获取到的设备ID列表和设备数量。

**起始版本：** 18

**相关模块：** [UsbDDK](capi-usbddk.md)

**所在头文件：** [usb_ddk_types.h](capi-usb-ddk-types-h.md)

## 汇总

支持设备PC/2in1

### 成员变量

支持设备PC/2in1

| 名称 | 描述 |
| --- | --- |
| uint64_t\* deviceIds | 开发者申请好的设备数组首地址，申请的大小不超过128个设备ID。 |
| uint32_t num | 实际返回的设备数量，根据数量遍历deviceIds获得设备ID。当该值为0时，表示不存在USB设备。 |
