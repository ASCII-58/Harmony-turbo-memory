---
title: FG_ResolutionInfo-结构体-头文件和结构体-C API-Graphics Accelerate Kit（图形加速服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_g___resolution_info
generated: '2025-10-18 16:14:52'
---

## 概述

支持设备PhoneTablet

此结构体描述超帧输入输出图像的分辨率。

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

## 汇总

支持设备PhoneTablet

### 成员变量

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| [FG_Dimension2D](_f_g___dimension2_d.md) [inputColorResolution](_f_g___resolution_info.md#af99a47a1f71f8c13d8f5dff8ac02d137) | 真实渲染帧颜色缓冲区分辨率。 |
| [FG_Dimension2D](_f_g___dimension2_d.md) [inputDepthStencilResolution](_f_g___resolution_info.md#a0938887b43f2d9353d836a95c1ce0c81) | 真实渲染帧深度模板缓冲区分辨率。当设置成0时, 系统中会默认使用[inputColorResolution](_f_g___resolution_info.md#af99a47a1f71f8c13d8f5dff8ac02d137)作为真实帧深度模板缓冲区分辨率。 |
| [FG_Dimension2D](_f_g___dimension2_d.md) [outputColorResolution](_f_g___resolution_info.md#a69fd8491d75c622c2a21bc0278278965) | 预测帧缓冲区分辨率。当设置成0时, 系统中会默认使用[inputColorResolution](_f_g___resolution_info.md#af99a47a1f71f8c13d8f5dff8ac02d137)作为预测帧缓冲区分辨率。 |

## 结构体成员变量说明

支持设备PhoneTablet

### inputColorResolution

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. FG_Dimension2D FG_ResolutionInfo::inputColorResolution
```

**描述**

真实渲染帧颜色缓冲区分辨率。

### inputDepthStencilResolution

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. FG_Dimension2D FG_ResolutionInfo::inputDepthStencilResolution
```

**描述**

真实渲染帧深度模板缓冲区分辨率。当设置成0时, 系统中会默认使用[inputColorResolution](_f_g___resolution_info.md#af99a47a1f71f8c13d8f5dff8ac02d137)作为真实帧深度模板缓冲区分辨率。

### outputColorResolution

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. FG_Dimension2D FG_ResolutionInfo::outputColorResolution
```

**描述**

预测帧缓冲区分辨率。当设置成0时, 系统中会默认使用[inputColorResolution](_f_g___resolution_info.md#af99a47a1f71f8c13d8f5dff8ac02d137)作为预测帧缓冲区分辨率。
