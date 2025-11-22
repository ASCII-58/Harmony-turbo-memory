---
title: UsbDeviceMemMap-结构体-C API-Driver Development Kit（驱动开发服务）-硬件-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-usbddk-usbdevicememmap
generated: '2025-10-18 12:24:23'
---

## 概述

支持设备PC/2in1

设备内存映射，通过OH_Usb_CreateDeviceMemMap创建设备内存映射，使用内存映射后的缓冲区，获得更好的性能。

**起始版本：** 10

**相关模块：** [UsbDDK](capi-usbddk.md)

**所在头文件：** [usb_ddk_types.h](capi-usb-ddk-types-h.md)

## 汇总

支持设备PC/2in1

### 成员变量

支持设备PC/2in1

| 名称 | 描述 |
| --- | --- |
| uint8_t\* const address | 映射后的缓冲区地址。 |
| const size_t size | 缓冲区大小。 |
| uint32_t offset | 所使用的缓冲区的偏移量，默认为0，表示没有偏移，从{@link address}开始。 |
| uint32_t bufferLength | 所使用的缓冲区的长度，默认等于{@link size}，表示使用全部的缓冲区。 |
| uint32_t transferedLength | 实际传输的数据的长度。 |
