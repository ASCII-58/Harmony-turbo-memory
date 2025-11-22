---
title: FG_PerFrameExtendedCameraInfo-结构体-头文件和结构体-C API-Graphics Accelerate Kit（图形加速服务）-图形
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_g___per_frame_extended_camera_info
generated: '2025-10-18 16:15:57'
---

## 概述

支持设备PhoneTablet

此结构体描述相机扩展信息。当视图投影矩阵的平移分量非常大时，可以提供更加详细的相机信息以获得更加准确的超帧预测效果。

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

## 汇总

支持设备PhoneTablet

### 成员变量

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| [FG_Mat4x4](_f_g___mat4x4.md) proj | 相机投影矩阵，即从视图空间到裁剪空间坐标系的转换矩阵。 |
| [FG_Mat4x4](_f_g___mat4x4.md) translatedInvViewProj | 平移视图投影矩阵的逆矩阵，即从裁剪空间到以相机为中心的世界空间坐标系的转换矩阵。 |
| [FG_Mat4x4](_f_g___mat4x4.md) translatedView | 平移视图矩阵，即从以相机为中心的世界空间到视图空间坐标系的转换矩阵。 |
| [FG_Mat4x4](_f_g___mat4x4.md) translatedViewProj | 平移视图投影矩阵，即从以相机为中心的世界空间到裁剪空间坐标系的转换矩阵。 |
| [FG_Vec3D](_f_g___vec3_d.md) worldPosition | 相机世界空间坐标。 |

## 结构体成员变量说明

支持设备PhoneTablet

### proj

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. FG_Mat4x4 FG_PerFrameExtendedCameraInfo::proj
```

**描述**

相机投影矩阵，即从视图空间到裁剪空间坐标系的转换矩阵。

### translatedInvViewProj

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. FG_Mat4x4 FG_PerFrameExtendedCameraInfo::translatedInvViewProj
```

**描述**

平移视图投影矩阵的逆矩阵，即从裁剪空间到以相机为中心的世界空间坐标系的转换矩阵。

### translatedView

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. FG_Mat4x4 FG_PerFrameExtendedCameraInfo::translatedView
```

**描述**

平移视图矩阵，即从以相机为中心的世界空间到视图空间坐标系的转换矩阵。

### translatedViewProj

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. FG_Mat4x4 FG_PerFrameExtendedCameraInfo::translatedViewProj
```

**描述**

平移视图投影矩阵，即从以相机为中心的世界空间到裁剪空间坐标系的转换矩阵。

### worldPosition

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. FG_Vec3D FG_PerFrameExtendedCameraInfo::worldPosition
```

**描述**

相机世界空间坐标。
