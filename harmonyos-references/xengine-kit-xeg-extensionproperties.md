---
title: XEG_ExtensionProperties-结构体-头文件和结构体-C API-XEngine Kit（GPU加速引擎服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/xengine-kit-xeg-extensionproperties
generated: '2025-10-18 16:30:32'
---

## 概述

支持设备PhonePC/2in1TabletTV

此结构体描述通过[HMS_XEG_EnumerateDeviceExtensionProperties](xengine-kit-xengine.md#ga686e40e383c8e946b36c11b4073e77c3)接口查询到的XEngine扩展特性集合。

**起始版本：** 5.0.0(12)

**相关模块：** [XEngine](xengine-kit-xengine.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 成员变量

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| char [extensionName](xengine-kit-xeg-extensionproperties.md#a59e6324e6921c770344ce7356ea85560) [[XEG_MAX_EXTENSION_NAME_SIZE](xengine-kit-xengine.md#gabc896838b26b1004aa4b3d929cdcee0d)] | XEngine支持的扩展特性名称。 |
| uint32_t [version](xengine-kit-xeg-extensionproperties.md#aa6fa15bbfd1e81ad88519b8aa37fa15b) | XEngine支持的扩展特性版本号。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTV

### extensionName

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. char XEG_ExtensionProperties::extensionName[XEG_MAX_EXTENSION_NAME_SIZE]
```

**描述**

XEngine支持的扩展特性名称。

### version

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. uint32_t XEG_ExtensionProperties::version
```

**描述**

XEngine支持的扩展特性版本号。
