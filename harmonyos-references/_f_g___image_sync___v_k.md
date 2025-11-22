---
title: FG_ImageSync_VK-结构体-头文件和结构体-C API-Graphics Accelerate Kit（图形加速服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_g___image_sync___v_k
generated: '2025-10-18 16:13:47'
---

## 概述

支持设备PhoneTablet

此结构体描述超帧输入输出图像同步状态信息，用于创建超帧图像内存屏障。

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

## 汇总

支持设备PhoneTablet

### 成员变量

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| VkAccessFlagBits [accessMask](_f_g___image_sync___v_k.md#a196de1506cbe6e3d50af409137f0c2ba) | 内存访问类型的位掩码。 |
| VkImageLayout [layout](_f_g___image_sync___v_k.md#a57ec08087e997e91c937dc30e0a26602) | 图像和图像子资源的内存布局。 |
| VkPipelineStageFlagBits [stages](_f_g___image_sync___v_k.md#af1041077c16e8d64f809d5fb42a615e0) | 管线阶段的位掩码。 |

## 结构体成员变量说明

支持设备PhoneTablet

### accessMask

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. VkAccessFlagBits FG_ImageSync_VK::accessMask
```

**描述**

内存访问类型的位掩码。

### layout

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. VkImageLayout FG_ImageSync_VK::layout
```

**描述**

图像和图像子资源的内存布局。

### stages

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. VkPipelineStageFlagBits FG_ImageSync_VK::stages
```

**描述**

管线阶段的位掩码。
