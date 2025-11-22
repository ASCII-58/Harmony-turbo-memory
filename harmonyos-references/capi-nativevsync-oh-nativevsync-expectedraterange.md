---
title: OH_NativeVSync_ExpectedRateRange-结构体-C API-ArkGraphics 2D（方舟2D图形服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-nativevsync-oh-nativevsync-expectedraterange
generated: '2025-10-18 15:16:29'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

期望帧率范围结构体。

**起始版本：** 20

**相关模块：** [NativeVsync](capi-nativevsync.md)

**所在头文件：** [native_vsync.h](capi-native-vsync-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| int32_t min | 帧率范围的最小帧率。 |
| int32_t max | 帧率范围的最大帧率。 |
| int32_t expected | 帧率范围的期望帧率。 |

### 成员函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [typedef void (\*OH_NativeVSync_FrameCallback)(long long timestamp, void \*data)](capi-nativevsync-oh-nativevsync-expectedraterange.md#oh_nativevsync_framecallback) | OH_NativeVSync_FrameCallback() | VSync回调函数类型。  **起始版本：** 9  **系统能力：** SystemCapability.Graphic.Graphic2D.NativeVsync |

## 成员函数说明

支持设备PhonePC/2in1TabletTVWearable

### OH_NativeVSync_FrameCallback()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```objectivec
1. typedef void (*OH_NativeVSync_FrameCallback)(long long timestamp, void *data)
```

**描述**

VSync回调函数类型。

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeVsync

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| --- | --- |
| long long timestamp | VSync使用CLOCK_MONOTONIC获取的系统时间戳, 单位为纳秒。 |
| void \*data | 用户自定义数据。 |
