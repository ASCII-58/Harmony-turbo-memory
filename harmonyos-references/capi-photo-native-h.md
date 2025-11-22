---
title: photo_native.h-头文件-C API-Camera Kit（相机服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-photo-native-h
generated: '2025-10-18 13:01:16'
---

## 概述

支持设备PhonePC/2in1TabletTV

声明相机照片的概念。

**引用文件：** <ohcamera/photo_native.h>

**库：** libohcamera.so

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 12

**相关模块：** [OH_Camera](capi-oh-camera.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 结构体

支持设备PhonePC/2in1TabletTV

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [OH_PhotoNative](capi-oh-camera-oh-photonative.md) | OH_PhotoNative | 相机照片对象。  全质量图对象。 |

### 函数

支持设备PhonePC/2in1TabletTV

| 名称 | 描述 |
| --- | --- |
| [Camera_ErrorCode OH_PhotoNative_GetMainImage(OH_PhotoNative\* photo, OH_ImageNative\*\* mainImage)](capi-photo-native-h.md#oh_photonative_getmainimage) | 获取全质量图。 |
| [Camera_ErrorCode OH_PhotoNative_Release(OH_PhotoNative\* photo)](capi-photo-native-h.md#oh_photonative_release) | 释放全质量图实例。 |

## 函数说明

支持设备PhonePC/2in1TabletTV

### OH_PhotoNative_GetMainImage()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. Camera_ErrorCode OH_PhotoNative_GetMainImage(OH_PhotoNative* photo, OH_ImageNative** mainImage)
```

**描述**

获取全质量图。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_PhotoNative](capi-oh-camera-oh-photonative.md)\* photo | OH_PhotoNative实例。 |
| [OH_ImageNative](capi-image-imagenative-.md)\*\* mainImage | 用于获取全质量图的OH_ImageNative。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。  CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_PhotoNative_Release()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. Camera_ErrorCode OH_PhotoNative_Release(OH_PhotoNative* photo)
```

**描述**

释放全质量图实例。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [OH_PhotoNative](capi-oh-camera-oh-photonative.md)\* photo | 要被释放的OH_PhotoNative实例。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。  CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |
