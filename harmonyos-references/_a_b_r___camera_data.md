---
title: ABR_CameraData-结构体-头文件和结构体-C API-Graphics Accelerate Kit（图形加速服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_a_b_r___camera_data
generated: '2025-10-18 16:08:56'
---

## 概述

支持设备PhoneTablet

此结构体描述游戏应用每帧的相机运动数据，ABR会结合相机运动数据自适应调整FrameBuffer（帧缓冲，下文简称Buffer）分辨率因子。

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

## 汇总

支持设备PhoneTablet

### 成员变量

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| [ABR_Vector3](_a_b_r___vector3.md) [rotation](_a_b_r___camera_data.md#aa07814f89fb693f126b7e476bed00df0) | 相机变换的世界空间旋转欧拉角。 |
| [ABR_Vector3](_a_b_r___vector3.md) [position](_a_b_r___camera_data.md#a8d9171b9daf5ed5a8f04e84b9f44a1ad) | 相机变换的世界空间位移。 |

## 结构体成员变量说明

支持设备PhoneTablet

### position

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. ABR_Vector3 ABR_CameraData::position
```

**描述**

相机变换的世界空间位移。

### rotation

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. ABR_Vector3 ABR_CameraData::rotation
```

**描述**

相机变换的世界空间旋转欧拉角。
