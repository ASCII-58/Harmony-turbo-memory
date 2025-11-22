---
title: UsbInterfaceDescriptor-结构体-C API-Driver Development Kit（驱动开发服务）-硬件-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-usbddk-usbinterfacedescriptor
generated: '2025-10-18 12:23:33'
---

## 概述

支持设备PC/2in1

标准接口描述符，对应USB协议中Standard Interface Descriptor。

**起始版本：** 10

**相关模块：** [UsbDDK](capi-usbddk.md)

**所在头文件：** [usb_ddk_types.h](capi-usb-ddk-types-h.md)

## 汇总

支持设备PC/2in1

### 成员变量

支持设备PC/2in1

| 名称 | 描述 |
| --- | --- |
| uint8_t bLength | 该描述符的大小，单位为字节。 |
| uint8_t bDescriptorType | 描述符类型。 |
| uint8_t bInterfaceNumber | 接口编号。 |
| uint8_t bAlternateSetting | 用来选择该接口的备用配置的值。 |
| uint8_t bNumEndpoints | 该接口所使用的端点数量（不包括端点零）。 |
| uint8_t bInterfaceClass | 由USB标准化组织（USB-IF）分配的设备类代码。 |
| uint8_t bInterfaceSubClass | 由USB标准化组织（USB-IF）分配的子类代码，其值由{@link bInterfaceClass}的值限定。 |
| uint8_t bInterfaceProtocol | 由USB标准化组织（USB-IF）分配的协议代码，其值由{@link bInterfaceClass}和{@link bInterfaceSubClass}的值限定。 |
| uint8_t iInterface | 描述该接口的字符串描述符的索引。 |
