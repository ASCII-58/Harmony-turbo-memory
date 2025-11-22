---
title: OpenGTX_FrameRenderInfo-结构体-头文件和结构体-C API-Graphics Accelerate Kit（图形加速服务）-图形
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_open_g_t_x___frame_render_info
generated: '2025-10-18 16:17:34'
---

## 概述

支持设备PhoneTablet

此结构体描述帧渲染信息，游戏应用获取到帧属性后传递此参数。

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

## 汇总

支持设备PhoneTablet

### 成员变量

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| [OpenGTX_Vector3](_open_g_t_x___vector3.md) [mainCameraPosition](_open_g_t_x___frame_render_info.md#aa3ca65cc999276260b31db3a4a5ec477) | 主摄像头的位置。x, y, z的取值范围[-360,360]。 |
| [OpenGTX_Vector3](_open_g_t_x___vector3.md) [mainCameraRotate](_open_g_t_x___frame_render_info.md#a089fb1579868141b741bcd6ee06b8f0b) | 主摄像头的转动，包括偏航、俯仰、侧滚。 x, y, z的取值范围[-360,360]。 |

## 结构体成员变量说明

支持设备PhoneTablet

### mainCameraPosition

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. OpenGTX_Vector3 OpenGTX_FrameRenderInfo::mainCameraPosition
```

**描述**

主摄像头的位置。

### mainCameraRotate

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. OpenGTX_Vector3 OpenGTX_FrameRenderInfo::mainCameraRotate
```

**描述**

主摄像头的转动，包括偏航、俯仰、侧滚。 x, y, z的取值范围[-360,360]。
