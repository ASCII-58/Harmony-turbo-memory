---
title: metadata_output.h-头文件-C API-Camera Kit（相机服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-metadata-output-h
generated: '2025-10-18 13:01:16'
---

## 概述

支持设备PhonePC/2in1TabletTV

声明元数据输出概念。

**引用文件：** <ohcamera/metadata_output.h>

**库：** libohcamera.so

**系统能力：** SystemCapability.Multimedia.Camera.Core

**起始版本：** 11

**相关模块：** [OH_Camera](capi-oh-camera.md)

## 汇总

支持设备PhonePC/2in1TabletTV

### 结构体

支持设备PhonePC/2in1TabletTV

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [MetadataOutput_Callbacks](capi-oh-camera-metadataoutput-callbacks.md) | MetadataOutput_Callbacks | 元数据输出的回调。 |
| [Camera_MetadataOutput](capi-oh-camera-camera-metadataoutput.md) | Camera_MetadataOutput | 元数据输出对象。  可以使用[OH_CameraManager_CreateMetadataOutput](capi-camera-manager-h.md#oh_cameramanager_createmetadataoutput)方法创建指针。 |

### 函数

支持设备PhonePC/2in1TabletTV

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [typedef void (\*OH_MetadataOutput_OnMetadataObjectAvailable)(Camera_MetadataOutput\* metadataOutput,Camera_MetadataObject\* metadataObject, uint32_t size)](capi-metadata-output-h.md#oh_metadataoutput_onmetadataobjectavailable) | OH_MetadataOutput_OnMetadataObjectAvailable | 在[MetadataOutput_Callbacks](capi-oh-camera-metadataoutput-callbacks.md)中被调用的元数据输出元数据对象可用回调。 |
| [typedef void (\*OH_MetadataOutput_OnError)(Camera_MetadataOutput\* metadataOutput, Camera_ErrorCode errorCode)](capi-metadata-output-h.md#oh_metadataoutput_onerror) | OH_MetadataOutput_OnError | 在[MetadataOutput_Callbacks](capi-oh-camera-metadataoutput-callbacks.md)中被调用的元数据输出错误回调。 |
| [Camera_ErrorCode OH_MetadataOutput_RegisterCallback(Camera_MetadataOutput\* metadataOutput, MetadataOutput_Callbacks\* callback)](capi-metadata-output-h.md#oh_metadataoutput_registercallback) | - | 注册元数据输出更改事件回调。 |
| [Camera_ErrorCode OH_MetadataOutput_UnregisterCallback(Camera_MetadataOutput\* metadataOutput, MetadataOutput_Callbacks\* callback)](capi-metadata-output-h.md#oh_metadataoutput_unregistercallback) | - | 注销元数据输出更改事件回调。 |
| [Camera_ErrorCode OH_MetadataOutput_Start(Camera_MetadataOutput\* metadataOutput)](capi-metadata-output-h.md#oh_metadataoutput_start) | - | 启动元数据输出。 |
| [Camera_ErrorCode OH_MetadataOutput_Stop(Camera_MetadataOutput\* metadataOutput)](capi-metadata-output-h.md#oh_metadataoutput_stop) | - | 停止元数据输出。 |
| [Camera_ErrorCode OH_MetadataOutput_Release(Camera_MetadataOutput\* metadataOutput)](capi-metadata-output-h.md#oh_metadataoutput_release) | - | 释放元数据输出实例。 |

## 函数说明

支持设备PhonePC/2in1TabletTV

### OH_MetadataOutput_OnMetadataObjectAvailable()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef void (*OH_MetadataOutput_OnMetadataObjectAvailable)(Camera_MetadataOutput* metadataOutput,Camera_MetadataObject* metadataObject, uint32_t size)
```

**描述**

在[MetadataOutput_Callbacks](capi-oh-camera-metadataoutput-callbacks.md)中被调用的元数据输出元数据对象可用回调。

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Camera_MetadataOutput](capi-oh-camera-camera-metadataoutput.md)\* metadataOutput | 传递回调的元数据输出实例。 |
| [Camera_MetadataObject](capi-oh-camera-camera-metadataobject.md)\* metadataObject | 回调传递的元数据实例信息。 |
| uint32_t size | 元数据对象的大小。 |

### OH_MetadataOutput_OnError()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```objectivec
1. typedef void (*OH_MetadataOutput_OnError)(Camera_MetadataOutput* metadataOutput, Camera_ErrorCode errorCode)
```

**描述**

在[MetadataOutput_Callbacks](capi-oh-camera-metadataoutput-callbacks.md)中被调用的元数据输出错误回调。

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Camera_MetadataOutput](capi-oh-camera-camera-metadataoutput.md)\* metadataOutput | 传递回调的元数据输出实例。 |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) errorCode | 元数据输出的错误码。 |

**参考：**

[CAMERA_SERVICE_FATAL_ERROR](capi-camera-h.md#camera_errorcode)

### OH_MetadataOutput_RegisterCallback()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. Camera_ErrorCode OH_MetadataOutput_RegisterCallback(Camera_MetadataOutput* metadataOutput,MetadataOutput_Callbacks* callback)
```

**描述**

注册元数据输出更改事件回调。

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Camera_MetadataOutput](capi-oh-camera-camera-metadataoutput.md)\* metadataOutput | 元数据输出实例。 |
| [MetadataOutput_Callbacks](capi-oh-camera-metadataoutput-callbacks.md)\* callback | 要注册的元数据输出回调。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。  CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_MetadataOutput_UnregisterCallback()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. Camera_ErrorCode OH_MetadataOutput_UnregisterCallback(Camera_MetadataOutput* metadataOutput,MetadataOutput_Callbacks* callback)
```

**描述**

注销元数据输出更改事件回调。

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Camera_MetadataOutput](capi-oh-camera-camera-metadataoutput.md)\* metadataOutput | 元数据输出实例。 |
| [MetadataOutput_Callbacks](capi-oh-camera-metadataoutput-callbacks.md)\* callback | 要注销的元数据输出回调。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。  CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_MetadataOutput_Start()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. Camera_ErrorCode OH_MetadataOutput_Start(Camera_MetadataOutput* metadataOutput)
```

**描述**

启动元数据输出。

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Camera_MetadataOutput](capi-oh-camera-camera-metadataoutput.md)\* metadataOutput | 要启动的元数据输出实例。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。  CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。  CAMERA_SESSION_NOT_CONFIG：捕获会话未配置。  CAMERA_SERVICE_FATAL_ERROR：相机服务出现致命错误。 |

### OH_MetadataOutput_Stop()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. Camera_ErrorCode OH_MetadataOutput_Stop(Camera_MetadataOutput* metadataOutput)
```

**描述**

停止元数据输出。

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Camera_MetadataOutput](capi-oh-camera-camera-metadataoutput.md)\* metadataOutput | 要停止的元数据输出实例。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。  CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。  CAMERA_SERVICE_FATAL_ERROR：相机服务出现致命错误。 |

### OH_MetadataOutput_Release()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. Camera_ErrorCode OH_MetadataOutput_Release(Camera_MetadataOutput* metadataOutput)
```

**描述**

释放元数据输出实例。

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Camera_MetadataOutput](capi-oh-camera-camera-metadataoutput.md)\* metadataOutput | 要释放的元数据输出实例。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。  CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。  CAMERA_SERVICE_FATAL_ERROR：相机服务出现致命错误。 |
