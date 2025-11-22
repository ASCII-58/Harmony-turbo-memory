---
title: AREngine_ClipPlaneDistance-结构体-头文件和结构体-C API-AR Engine（AR引擎服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arengine-struct-clipplanedistance
generated: '2025-10-18 14:01:31'
---

## 概述

支持设备PhoneTablet

裁剪平面距离数据。

作为[HMS_AREngine_ARCamera_GetProjectionMatrix](arengine-capi-arengine.md#ga01feacf9cd393a0598e2ac5cf7b61693)接口输入。

**起始版本：** 5.0.0(12)

**相关模块：** [AR Engine](arengine-capi-arengine.md)

## 汇总

支持设备PhoneTablet

### 成员变量

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| float [near](arengine-struct-clipplanedistance.md#a60bbc989bbfdd3ea9f45d9eafe7e8e35) | OpenGL近裁剪平面距离，以m为单位。 |
| float [far](arengine-struct-clipplanedistance.md#a8fd160424c15bc17d2860f26b1f67d3f) | OpenGL远裁剪平面距离，以m为单位。 |

## 结构体成员变量说明

支持设备PhoneTablet

### far

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. float AREngine_ClipPlaneDistance::far
```

**描述**

OpenGL远裁剪平面距离，以m为单位。

### near

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. float AREngine_ClipPlaneDistance::near
```

**描述**

OpenGL近裁剪平面距离，以m为单位。
