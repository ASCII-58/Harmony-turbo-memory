---
title: OH_OnFrameAvailableListener-结构体-C API-ArkGraphics 2D（方舟2D图形服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-oh-nativeimage-oh-onframeavailablelistener
generated: '2025-10-18 15:15:57'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

一个OH_NativeImage的监听者，通过[OH_NativeImage_SetOnFrameAvailableListener](capi-native-image-h.md#oh_nativeimage_setonframeavailablelistener)接口注册该监听结构体，当有buffer可获取时，将触发回调给用户。

**起始版本：** 11

**相关模块：** [OH_NativeImage](capi-oh-nativeimage.md)

**所在头文件：** [native_image.h](capi-native-image-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| void\* context | 用户自定义的上下文信息，会在回调触发时返回给用户。 |
| [OH_OnFrameAvailable](capi-native-image-h.md#oh_onframeavailable) onFrameAvailable | 有buffer可获取时触发的回调函数。 |

### 成员函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [typedef void (\*OH_OnFrameAvailable)(void \*context)](capi-oh-nativeimage-oh-onframeavailablelistener.md#oh_onframeavailable) | OH_OnFrameAvailable() | 有buffer可获取时触发的回调函数。  **起始版本：** 11  **系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage |

## 成员函数说明

支持设备PhonePC/2in1TabletTVWearable

### OH_OnFrameAvailable()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```objectivec
1. typedef void (*OH_OnFrameAvailable)(void *context)
```

**描述**

有buffer可获取时触发的回调函数。

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeImage

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| --- | --- |
| void \*context | 用户自定义的上下文信息，会在回调触发时返回给用户。 |
