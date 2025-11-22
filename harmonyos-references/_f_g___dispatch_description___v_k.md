---
title: FG_DispatchDescription_VK-结构体-头文件和结构体-C API-Graphics Accelerate Kit（图形加速服务）-图形
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_g___dispatch_description___v_k
generated: '2025-10-18 16:12:10'
---

## 概述

支持设备PhoneTablet

此结构体描述下发帧生成命令[HMS_FG_Dispatch_VK](_graphics_accelerate.md#ga21f86a194e72e99dd54fd39080385a37)需要的参数信息，每一帧都需要进行更新。该接口仅适配Vulkan图形API平台。

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

## 汇总

支持设备PhoneTablet

### 成员变量

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| [FG_ImageInfo_VK](_f_g___image_info___v_k.md) [inputColorInfo](_f_g___dispatch_description___v_k.md#a7578dc22d86211692bc10f03d3e6bd80) | 真实渲染帧颜色缓冲区图像实例，该图像实例由[HMS_FG_CreateImage_VK](_graphics_accelerate.md#ga7733f097ea5f4ae4d2aa53d11d7e60ff)创建，由[HMS_FG_DestroyImage_VK](_graphics_accelerate.md#gac850c7cd41a1aebaf9bcf943ebff372a)销毁。 |
| [FG_ImageInfo_VK](_f_g___image_info___v_k.md) [inputDepthStencilInfo](_f_g___dispatch_description___v_k.md#a8d769ac5e41a27c668d32e0819895de5) | 真实渲染帧深度模板缓冲区图像实例，该图像实例由[HMS_FG_CreateImage_VK](_graphics_accelerate.md#ga7733f097ea5f4ae4d2aa53d11d7e60ff)创建，由[HMS_FG_DestroyImage_VK](_graphics_accelerate.md#gac850c7cd41a1aebaf9bcf943ebff372a)销毁。 |
| [FG_ImageInfo_VK](_f_g___image_info___v_k.md) [outputColorInfo](_f_g___dispatch_description___v_k.md#a50597ac7da9fc3292f0ebc1a9e36157c) | 预测帧缓冲区图像实例 ，该图像实例由[HMS_FG_CreateImage_VK](_graphics_accelerate.md#ga7733f097ea5f4ae4d2aa53d11d7e60ff)创建，由[HMS_FG_DestroyImage_VK](_graphics_accelerate.md#gac850c7cd41a1aebaf9bcf943ebff372a)销毁。 |
| [FG_Mat4x4](_f_g___mat4x4.md) [viewProj](_f_g___dispatch_description___v_k.md#abfad453e18fe901b2e7539b96e45a02a) | 真实渲染帧视图投影矩阵，即世界空间到相机裁剪空间坐标系转换矩阵，矩阵必须是4x4列主序的矩阵。 |
| [FG_Mat4x4](_f_g___mat4x4.md) [invViewProj](_f_g___dispatch_description___v_k.md#a2edcff364646e5bd4506e96a6e6fd863) | 真实渲染帧视图投影逆矩阵，即相机裁剪空间到世界空间坐标系转换矩阵，矩阵必须是4x4列主序的矩阵。 |
| VkCommandBuffer [vkCommandBuffer](_f_g___dispatch_description___v_k.md#a4c42121e915c5293c142f0737ff242d3) | 用于录入超帧绘制指令的命令缓冲区。 |
| uint8_t [frameIdx](_f_g___dispatch_description___v_k.md#acffef3d1baef878cd923ec2e1709c80b) | 当前帧序号，序号计数从0开始。该值必须小于[FG_ContextDescription_VK](_f_g___context_description___v_k.md)中的framesInFlight。 |

## 结构体成员变量说明

支持设备PhoneTablet

### frameIdx

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. uint8_t FG_DispatchDescription_VK::frameIdx
```

**描述**

当前帧序号，序号计数从0开始。该值必须小于[FG_ContextDescription_VK](_f_g___context_description___v_k.md)中的framesInFlight。

### inputColorInfo

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. FG_ImageInfo_VK FG_DispatchDescription_VK::inputColorInfo
```

**描述**

真实渲染帧颜色缓冲图像实例，该图像实例由[HMS_FG_CreateImage_VK](_graphics_accelerate.md#ga7733f097ea5f4ae4d2aa53d11d7e60ff)创建，由[HMS_FG_DestroyImage_VK](_graphics_accelerate.md#gac850c7cd41a1aebaf9bcf943ebff372a)销毁。

### inputDepthStencilInfo

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. FG_ImageInfo_VK FG_DispatchDescription_VK::inputDepthStencilInfo
```

**描述**

真实渲染帧深度模板缓冲区图像实例，该图像实例由[HMS_FG_CreateImage_VK](_graphics_accelerate.md#ga7733f097ea5f4ae4d2aa53d11d7e60ff)创建，由[HMS_FG_DestroyImage_VK](_graphics_accelerate.md#gac850c7cd41a1aebaf9bcf943ebff372a)销毁。

### invViewProj

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. FG_Mat4x4 FG_DispatchDescription_VK::invViewProj
```

**描述**

真实渲染帧视图投影逆矩阵，即相机裁剪空间到世界空间坐标系转换矩阵，矩阵必须是4x4列主序的矩阵。

### outputColorInfo

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. FG_ImageInfo_VK FG_DispatchDescription_VK::outputColorInfo
```

**描述**

预测帧缓冲区图像实例，该图像实例由[HMS_FG_CreateImage_VK](_graphics_accelerate.md#ga7733f097ea5f4ae4d2aa53d11d7e60ff)创建，由[HMS_FG_DestroyImage_VK](_graphics_accelerate.md#gac850c7cd41a1aebaf9bcf943ebff372a)销毁。

### viewProj

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. FG_Mat4x4 FG_DispatchDescription_VK::viewProj
```

**描述**

真实渲染帧视图投影矩阵，即世界空间到相机裁剪空间坐标系转换矩阵，矩阵必须是4x4列主序的矩阵。

### vkCommandBuffer

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. VkCommandBuffer FG_DispatchDescription_VK::vkCommandBuffer
```

**描述**

用于录入超帧绘制指令的命令缓冲区。
