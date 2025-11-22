---
title: VkSurfaceCreateInfoOHOS-Vulkan扩展能力-Vulkan-标准库 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-vulkan-vksurfacecreateinfoohos
generated: '2025-10-18 19:12:28'
---

## 概述

包含创建Vulkan Surface时必要的参数。

**起始版本：** 10

**相关模块：** [Vulkan](capi-vulkan.md)

**所在头文件：** [vulkan_ohos.h](capi-vulkan-ohos-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| --- | --- |
| VkStructureType sType | 结构体类型。 |
| const void\* pNext | 下一级结构体指针。 |
| VkSurfaceCreateFlagsOHOS flags | 预留的标志类型参数。 |
| [OHNativeWindow](capi-vulkan-nativewindow.md)\* window | OHNativeWindow指针。 |
