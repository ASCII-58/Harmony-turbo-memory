---
title: UsbDdkConfigDescriptor-结构体-C API-Driver Development Kit（驱动开发服务）-硬件-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-usbddk-usbddkconfigdescriptor
generated: '2025-10-18 12:24:07'
---

## 概述

支持设备PC/2in1

配置描述符。

**起始版本：** 10

**相关模块：** [UsbDDK](capi-usbddk.md)

**所在头文件：** [usb_ddk_types.h](capi-usb-ddk-types-h.md)

## 汇总

支持设备PC/2in1

### 成员变量

支持设备PC/2in1

| 名称 | 描述 |
| --- | --- |
| struct UsbConfigDescriptor configDescriptor | 标准配置描述符。 |
| struct UsbDdkInterface\* interface | 该配置所包含的接口。 |
| uint8_t\* extra | 未做解析的描述符，包含特定于类或供应商的描述符。 |
| uint32_t extraLength | 未做解析的描述符长度。 |
