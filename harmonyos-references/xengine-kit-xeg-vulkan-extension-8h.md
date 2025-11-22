---
title: xeg_vulkan_extension.h-头文件-头文件和结构体-C API-XEngine Kit（GPU加速引擎服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/xengine-kit-xeg-vulkan-extension-8h
generated: '2025-10-18 16:27:17'
---

## 概述

支持设备PhonePC/2in1TabletTV

XEngine扩展特性查询接口（Vulkan）。

**库：** libxengine.so

**系统能力：** SystemCapability.Graphic.XEngine

**起始版本：** 5.0.0(12)

**相关模块：** [XEngine](xengine-kit-xengine.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 结构体

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| struct [XEG_ExtensionProperties](xengine-kit-xeg-extensionproperties.md) | 此结构体描述通过[HMS_XEG_EnumerateDeviceExtensionProperties](xengine-kit-xengine.md#ga686e40e383c8e946b36c11b4073e77c3)接口查询到的XEngine扩展特性集合。 |

### 宏定义

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| [XEG_MAX_EXTENSION_NAME_SIZE](xengine-kit-xengine.md#gabc896838b26b1004aa4b3d929cdcee0d) 256 | XEngine扩展特性名称支持的最大长度。 |

### 类型定义

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| typedef struct [XEG_ExtensionProperties](xengine-kit-xeg-extensionproperties.md) [XEG_ExtensionProperties](xengine-kit-xengine.md#ga87c97f55e1d47f775f94effa08150382) | 此结构体描述通过[HMS_XEG_EnumerateDeviceExtensionProperties](xengine-kit-xengine.md#ga686e40e383c8e946b36c11b4073e77c3)接口查询到的XEngine扩展特性集合。 |
| typedef VkResult(VKAPI_PTR \* [PFN_HMS_XEG_EnumerateDeviceExtensionProperties](xengine-kit-xengine.md#gaa7a2093bddb0610ae0fef0380e1f8528)) (VkPhysicalDevice physicalDevice, uint32_t \*pPropertyCount, [XEG_ExtensionProperties](xengine-kit-xeg-extensionproperties.md) \*pProperties) | XEngine Vulkan扩展特性查询接口函数指针定义。 |

### 函数

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| VKAPI_ATTR VkResult VKAPI_CALL [HMS_XEG_EnumerateDeviceExtensionProperties](xengine-kit-xengine.md#ga686e40e383c8e946b36c11b4073e77c3) (VkPhysicalDevice physicalDevice, uint32_t \*pPropertyCount, [XEG_ExtensionProperties](xengine-kit-xeg-extensionproperties.md) \*pProperties) | XEngine Vulkan扩展特性查询接口。 |
