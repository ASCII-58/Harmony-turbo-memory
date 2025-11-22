---
title: FG_ImageFormat_VK-结构体-头文件和结构体-C API-Graphics Accelerate Kit（图形加速服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_g___image_format___v_k
generated: '2025-10-18 16:12:42'
---

## 概述

支持设备PhoneTablet

此结构体描述超帧输入输出图像的格式信息，该接口仅适配Vulkan图形API平台。

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

## 汇总

支持设备PhoneTablet

### 成员变量

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| VkFormat [inputColorFormat](_f_g___image_format___v_k.md#a09363220ef43f5006a2954d6906538f9) | 真实渲染帧颜色缓冲区图像格式。 |
| VkFormat [inputDepthStencilFormat](_f_g___image_format___v_k.md#a1e1bfcba3b16941fd78ed5ed93af7a49) | 深度模板缓冲区图像格式。 |
| VkFormat [outputColorFormat](_f_g___image_format___v_k.md#adc87ed6f09c0fd7d07d1b85af3d715bb) | 预测帧缓冲区图像格式。 |

## 结构体成员变量说明

支持设备PhoneTablet

### inputColorFormat

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. VkFormat FG_ImageFormat_VK::inputColorFormat
```

**描述**

真实渲染帧颜色缓冲区图像格式。

### inputDepthStencilFormat

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. VkFormat FG_ImageFormat_VK::inputDepthStencilFormat
```

**描述**

深度模板缓冲区图像格式。

### outputColorFormat

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. VkFormat FG_ImageFormat_VK::outputColorFormat
```

**描述**

预测帧缓冲区图像格式。
