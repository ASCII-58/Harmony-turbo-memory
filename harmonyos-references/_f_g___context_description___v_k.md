---
title: FG_ContextDescription_VK-结构体-头文件和结构体-C API-Graphics Accelerate Kit（图形加速服务）-图形
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_g___context_description___v_k
generated: '2025-10-18 16:10:33'
---

## 概述

支持设备PhoneTablet

此结构体描述创建超帧上下文实例[FG_Context_VK](_graphics_accelerate.md#ga4022ab63c2296d63dcf2c2df178508b7)所需的属性信息。

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

## 汇总

支持设备PhoneTablet

### 成员变量

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| VkInstance [vkInstance](_f_g___context_description___v_k.md#a8743dce62193ecfaffb7eff178f2a877) | Vulkan实例，需在[FG_Context_VK](_graphics_accelerate.md#ga4022ab63c2296d63dcf2c2df178508b7)的整个生命周期内有效。 |
| VkPhysicalDevice [vkPhysicalDevice](_f_g___context_description___v_k.md#a4237948c43a0da8fbb0bc2278b0027f9) | Vulkan物理设备句柄, 需在[FG_Context_VK](_graphics_accelerate.md#ga4022ab63c2296d63dcf2c2df178508b7)的整个生命周期内有效。 |
| VkDevice [vkDevice](_f_g___context_description___v_k.md#a484ba219df54c20302d07f0aa27129ed) | Vulkan逻辑设备句柄，需在[FG_Context_VK](_graphics_accelerate.md#ga4022ab63c2296d63dcf2c2df178508b7)的整个生命周期内有效。 |
| uint8_t [framesInFlight](_f_g___context_description___v_k.md#a31b5b649ec9ac22013ad2f24b136cc3a) | 设置并行渲染图像数。例如，如果下一帧图像需要等待上一帧图像送显后再进行渲染，则framesInFlight应设置为1；如果上一帧图像送显的同时，下一帧图像已经在进行渲染，则framesInFlight应设置为2。注意：framesInFlight不允许设置成0。  取值范围：[1, 2]。 |
| PFN_vkGetInstanceProcAddr [fnVulkanLoaderFunction](_f_g___context_description___v_k.md#a83cf228e483f5a26ff0022a3dea788f3) | 指向Vulkan的vkGetInstanceProcAddr的函数指针，不允许设置为空。 |

## 结构体成员变量说明

支持设备PhoneTablet

### fnVulkanLoaderFunction

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. PFN_vkGetInstanceProcAddr FG_ContextDescription_VK::fnVulkanLoaderFunction
```

**描述**

指向Vulkan的vkGetInstanceProcAddr的函数指针，不允许设置为空。

### framesInFlight

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint8_t FG_ContextDescription_VK::framesInFlight
```

**描述**

设置并行渲染图像数。 例如，如果下一帧图像需要等待上一帧图像送显后再进行渲染，则framesInFlight应设置为1； 如果上一帧图像送显的同时，下一帧图像已经在进行渲染，则framesInFlight应设置为2。注意：framesInFlight不允许设置成0。

### vkDevice

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. VkDevice FG_ContextDescription_VK::vkDevice
```

**描述**

Vulkan逻辑设备句柄，需在[FG_Context_VK](_graphics_accelerate.md#ga4022ab63c2296d63dcf2c2df178508b7)的整个生命周期内有效。

### vkInstance

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. VkInstance FG_ContextDescription_VK::vkInstance
```

**描述**

Vulkan实例, 需在[FG_Context_VK](_graphics_accelerate.md#ga4022ab63c2296d63dcf2c2df178508b7)的整个生命周期内有效。

### vkPhysicalDevice

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. VkPhysicalDevice FG_ContextDescription_VK::vkPhysicalDevice
```

**描述**

Vulkan物理设备句柄, 需在[FG_Context_VK](_graphics_accelerate.md#ga4022ab63c2296d63dcf2c2df178508b7)的整个生命周期内有效。
