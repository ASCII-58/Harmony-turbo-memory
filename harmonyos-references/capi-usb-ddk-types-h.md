---
title: usb_ddk_types.h-头文件-C API-Driver Development Kit（驱动开发服务）-硬件-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-usb-ddk-types-h
generated: '2025-10-18 12:20:05'
---

## 概述

支持设备PC/2in1

提供USB DDK中的枚举变量、结构体定义与宏定义。

**引用文件：** <usb/usb_ddk_types.h>

**库：** libusb_ndk.z.so

**系统能力：** SystemCapability.Driver.USB.Extension

**起始版本：** 10

**相关模块：** [UsbDDK](capi-usbddk.md)

## 汇总

支持设备PC/2in1

### 结构体

支持设备PC/2in1

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [UsbControlRequestSetup](capi-usbddk-usbcontrolrequestsetup.md) | **attribute**((aligned(8))) UsbControlRequestSetup | 控制传输setup包，对应USB协议中的Setup Data。 |
| [UsbDeviceDescriptor](capi-usbddk-usbdevicedescriptor.md) | **attribute**((aligned(8))) UsbDeviceDescriptor | 标准设备描述符，对应USB协议中Standard Device Descriptor。 |
| [UsbConfigDescriptor](capi-usbddk-usbconfigdescriptor.md) | **attribute**((packed)) UsbConfigDescriptor | 标准配置描述符，对应USB协议中Standard Configuration Descriptor。 |
| [UsbInterfaceDescriptor](capi-usbddk-usbinterfacedescriptor.md) | **attribute**((packed)) UsbInterfaceDescriptor | 标准接口描述符，对应USB协议中Standard Interface Descriptor。 |
| [UsbEndpointDescriptor](capi-usbddk-usbendpointdescriptor.md) | **attribute**((packed)) UsbEndpointDescriptor | 标准端点描述符，对应USB协议中Standard Endpoint Descriptor。 |
| [UsbDdkEndpointDescriptor](capi-usbddk-usbddkendpointdescriptor.md) | UsbDdkEndpointDescriptor | 端点描述符。 |
| [UsbDdkInterfaceDescriptor](capi-usbddk-usbddkinterfacedescriptor.md) | UsbDdkInterfaceDescriptor | 接口描述符。 |
| [UsbDdkInterface](capi-usbddk-usbddkinterface.md) | UsbDdkInterface | USB接口，是特定接口下备用设置的集合。 |
| [UsbDdkConfigDescriptor](capi-usbddk-usbddkconfigdescriptor.md) | UsbDdkConfigDescriptor | 配置描述符。 |
| [UsbRequestPipe](capi-usbddk-usbrequestpipe.md) | **attribute**((aligned(8))) UsbRequestPipe | 请求管道。 |
| [UsbDeviceMemMap](capi-usbddk-usbdevicememmap.md) | UsbDeviceMemMap | 设备内存映射，通过OH_Usb_CreateDeviceMemMap创建设备内存映射，使用内存映射后的缓冲区，获得更好的性能。 |
| [Usb_DeviceArray](capi-usbddk-usb-devicearray.md) | Usb_DeviceArray | 设备ID清单，用于存放OH_Usb_GetDevices接口获取到的设备ID列表和设备数量。 |

### 枚举

支持设备PC/2in1

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [UsbDdkErrCode](capi-usb-ddk-types-h.md#usbddkerrcode) | UsbDdkErrCode | USB DDK 错误码定义。 |

## 枚举类型说明

支持设备PC/2in1

### UsbDdkErrCode

支持设备PC/2in1

收起

自动换行

深色代码主题

复制

```cpp
1. enum UsbDdkErrCode
```

**描述**

USB DDK 错误码定义。

**起始版本：** 10

| 枚举项 | 描述 |
| --- | --- |
| USB_DDK_SUCCESS = 0 | 操作成功。 |
| USB_DDK_FAILED = -1 | 操作失败。 |
| USB_DDK_INVALID_PARAMETER = -2 | 非法参数. |
| USB_DDK_MEMORY_ERROR = -3 | 内存相关的错误，包括：内存不足、内存数据拷贝失败、内存申请失败等。 |
| USB_DDK_INVALID_OPERATION = -4 | 非法操作。 |
| USB_DDK_NULL_PTR = -5 | 空指针异常。 |
| USB_DDK_DEVICE_BUSY = -6 | 设备忙。 |
| USB_DDK_TIMEOUT = -7 | 传输超时。 |
