---
title: preview_output.h-头文件-C API-Camera Kit（相机服务）-媒体 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-preview-output-h
generated: '2025-10-18 13:01:36'
---

## 概述

支持设备PhonePC/2in1TabletTV

声明预览输出概念。

**引用文件：** <ohcamera/preview_output.h>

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
| [PreviewOutput_Callbacks](capi-oh-camera-previewoutput-callbacks.md) | PreviewOutput_Callbacks | 用于预览输出的回调。 |
| [Camera_PreviewOutput](capi-oh-camera-camera-previewoutput.md) | Camera_PreviewOutput | 预览输出对象。  可以使用[OH_CameraManager_CreatePreviewOutput](capi-camera-manager-h.md#oh_cameramanager_createpreviewoutput)方法创建指针。 |

### 函数

支持设备PhonePC/2in1TabletTV

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [typedef void (\*OH_PreviewOutput_OnFrameStart)(Camera_PreviewOutput\* previewOutput)](capi-preview-output-h.md#oh_previewoutput_onframestart) | OH_PreviewOutput_OnFrameStart | 在[PreviewOutput_Callbacks](capi-oh-camera-previewoutput-callbacks.md)中被调用的预览输出帧开始回调。 |
| [typedef void (\*OH_PreviewOutput_OnFrameEnd)(Camera_PreviewOutput\* previewOutput, int32_t frameCount)](capi-preview-output-h.md#oh_previewoutput_onframeend) | OH_PreviewOutput_OnFrameEnd | 在[PreviewOutput_Callbacks](capi-oh-camera-previewoutput-callbacks.md)中被调用的预览输出帧结束回调。 |
| [typedef void (\*OH_PreviewOutput_OnError)(Camera_PreviewOutput\* previewOutput, Camera_ErrorCode errorCode)](capi-preview-output-h.md#oh_previewoutput_onerror) | OH_PreviewOutput_OnError | 在[PreviewOutput_Callbacks](capi-oh-camera-previewoutput-callbacks.md)中被调用的预览输出帧错误回调。 |
| [Camera_ErrorCode OH_PreviewOutput_RegisterCallback(Camera_PreviewOutput\* previewOutput, PreviewOutput_Callbacks\* callback)](capi-preview-output-h.md#oh_previewoutput_registercallback) | - | 注册预览输出更改事件回调。 |
| [Camera_ErrorCode OH_PreviewOutput_UnregisterCallback(Camera_PreviewOutput\* previewOutput, PreviewOutput_Callbacks\* callback)](capi-preview-output-h.md#oh_previewoutput_unregistercallback) | - | 注销预览输出更改事件回调。 |
| [Camera_ErrorCode OH_PreviewOutput_Start(Camera_PreviewOutput\* previewOutput)](capi-preview-output-h.md#oh_previewoutput_start) | - | 开始预览输出。 |
| [Camera_ErrorCode OH_PreviewOutput_Stop(Camera_PreviewOutput\* previewOutput)](capi-preview-output-h.md#oh_previewoutput_stop) | - | 停止预览输出。 |
| [Camera_ErrorCode OH_PreviewOutput_Release(Camera_PreviewOutput\* previewOutput)](capi-preview-output-h.md#oh_previewoutput_release) | - | 释放预览输出实例。 |
| [Camera_ErrorCode OH_PreviewOutput_GetActiveProfile(Camera_PreviewOutput\* previewOutput, Camera_Profile\*\* profile)](capi-preview-output-h.md#oh_previewoutput_getactiveprofile) | - | 获取当前预览输出配置文件。 |
| [Camera_ErrorCode OH_PreviewOutput_DeleteProfile(Camera_Profile\* profile)](capi-preview-output-h.md#oh_previewoutput_deleteprofile) | - | 删除预览配置文件实例。 |
| [Camera_ErrorCode OH_PreviewOutput_GetPreviewRotation(Camera_PreviewOutput\* previewOutput, int displayRotation, Camera_ImageRotation\* imageRotation)](capi-preview-output-h.md#oh_previewoutput_getpreviewrotation) | - | 获取相机预览旋转角度。 |
| [Camera_ErrorCode OH_PreviewOutput_SetPreviewRotation(Camera_PreviewOutput\* previewOutput, Camera_ImageRotation previewRotation, bool isDisplayLocked)](capi-preview-output-h.md#oh_previewoutput_setpreviewrotation) | - | 设置相机预览旋转角度。 |
| [Camera_ErrorCode OH_PreviewOutput_GetSupportedFrameRates(Camera_PreviewOutput\* previewOutput, Camera_FrameRateRange\*\* frameRateRange, uint32_t\* size)](capi-preview-output-h.md#oh_previewoutput_getsupportedframerates) | - | 获取支持的预览输出帧率列表。 |
| [Camera_ErrorCode OH_PreviewOutput_DeleteFrameRates(Camera_PreviewOutput\* previewOutput, Camera_FrameRateRange\* frameRateRange)](capi-preview-output-h.md#oh_previewoutput_deleteframerates) | - | 删除帧率列表。 |
| [Camera_ErrorCode OH_PreviewOutput_SetFrameRate(Camera_PreviewOutput\* previewOutput, int32_t minFps, int32_t maxFps)](capi-preview-output-h.md#oh_previewoutput_setframerate) | - | 设置预览输出帧率。 |
| [Camera_ErrorCode OH_PreviewOutput_GetActiveFrameRate(Camera_PreviewOutput\* previewOutput, Camera_FrameRateRange\* frameRateRange)](capi-preview-output-h.md#oh_previewoutput_getactiveframerate) | - | 获取当前预览输出帧率。 |

## 函数说明

支持设备PhonePC/2in1TabletTV

### OH_PreviewOutput_OnFrameStart()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```objectivec
1. typedef void (*OH_PreviewOutput_OnFrameStart)(Camera_PreviewOutput* previewOutput)
```

**描述**

在[PreviewOutput_Callbacks](capi-oh-camera-previewoutput-callbacks.md)中被调用的预览输出帧开始回调。

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Camera_PreviewOutput](capi-oh-camera-camera-previewoutput.md)\* previewOutput | 传递回调的预览输出实例。 |

### OH_PreviewOutput_OnFrameEnd()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. typedef void (*OH_PreviewOutput_OnFrameEnd)(Camera_PreviewOutput* previewOutput, int32_t frameCount)
```

**描述**

在[PreviewOutput_Callbacks](capi-oh-camera-previewoutput-callbacks.md)中被调用的预览输出帧结束回调。

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Camera_PreviewOutput](capi-oh-camera-camera-previewoutput.md)\* previewOutput | 传递回调的预览输出实例。 |
| int32_t frameCount | 回调传递的帧计数。 |

### OH_PreviewOutput_OnError()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```objectivec
1. typedef void (*OH_PreviewOutput_OnError)(Camera_PreviewOutput* previewOutput, Camera_ErrorCode errorCode)
```

**描述**

在[PreviewOutput_Callbacks](capi-oh-camera-previewoutput-callbacks.md)中被调用的预览输出帧错误回调。

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Camera_PreviewOutput](capi-oh-camera-camera-previewoutput.md)\* previewOutput | 传递回调的预览输出实例。 |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) errorCode | 预览输出的错误码。 |

**参考：**

[CAMERA_SERVICE_FATAL_ERROR](capi-camera-h.md#camera_errorcode)

### OH_PreviewOutput_RegisterCallback()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. Camera_ErrorCode OH_PreviewOutput_RegisterCallback(Camera_PreviewOutput* previewOutput,PreviewOutput_Callbacks* callback)
```

**描述**

注册预览输出更改事件回调。

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Camera_PreviewOutput](capi-oh-camera-camera-previewoutput.md)\* previewOutput | 预览输出实例。 |
| [PreviewOutput_Callbacks](capi-oh-camera-previewoutput-callbacks.md)\* callback | 要注册的预览输出更改事件回调。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。  CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_PreviewOutput_UnregisterCallback()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. Camera_ErrorCode OH_PreviewOutput_UnregisterCallback(Camera_PreviewOutput* previewOutput,PreviewOutput_Callbacks* callback)
```

**描述**

注销预览输出更改事件回调。

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Camera_PreviewOutput](capi-oh-camera-camera-previewoutput.md)\* previewOutput | 预览输出实例。 |
| [PreviewOutput_Callbacks](capi-oh-camera-previewoutput-callbacks.md)\* callback | 要注销的预览输出更改事件回调。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。  CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_PreviewOutput_Start()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. Camera_ErrorCode OH_PreviewOutput_Start(Camera_PreviewOutput* previewOutput)
```

**描述**

开始预览输出。

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Camera_PreviewOutput](capi-oh-camera-camera-previewoutput.md)\* previewOutput | 要启动的预览输出实例。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。  CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。  CAMERA_SESSION_NOT_CONFIG：捕获会话未配置。  CAMERA_SERVICE_FATAL_ERROR：相机服务出现致命错误。 |

### OH_PreviewOutput_Stop()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. Camera_ErrorCode OH_PreviewOutput_Stop(Camera_PreviewOutput* previewOutput)
```

**描述**

停止预览输出。

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Camera_PreviewOutput](capi-oh-camera-camera-previewoutput.md)\* previewOutput | 要停止的预览输出实例。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。  CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。  CAMERA_SERVICE_FATAL_ERROR：相机服务出现致命错误。 |

### OH_PreviewOutput_Release()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. Camera_ErrorCode OH_PreviewOutput_Release(Camera_PreviewOutput* previewOutput)
```

**描述**

释放预览输出实例。

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Camera_PreviewOutput](capi-oh-camera-camera-previewoutput.md)\* previewOutput | 要释放的预览输出实例。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。  CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。  CAMERA_SERVICE_FATAL_ERROR：相机服务出现致命错误。 |

### OH_PreviewOutput_GetActiveProfile()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. Camera_ErrorCode OH_PreviewOutput_GetActiveProfile(Camera_PreviewOutput* previewOutput, Camera_Profile** profile)
```

**描述**

获取当前预览输出配置文件。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Camera_PreviewOutput](capi-oh-camera-camera-previewoutput.md)\* previewOutput | 提供当前预览输出配置文件的预览输出实例。 |
| [Camera_Profile](capi-oh-camera-camera-profile.md)\*\* profile | 如果方法调用成功，将记录当前的预览输出配置文件。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。  CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。  CAMERA_SERVICE_FATAL_ERROR：相机服务出现致命错误。 |

### OH_PreviewOutput_DeleteProfile()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. Camera_ErrorCode OH_PreviewOutput_DeleteProfile(Camera_Profile* profile)
```

**描述**

删除预览配置文件实例。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Camera_Profile](capi-oh-camera-camera-profile.md)\* profile | 要被删除的预览配置文件实例。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。  CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_PreviewOutput_GetPreviewRotation()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```java
1. Camera_ErrorCode OH_PreviewOutput_GetPreviewRotation(Camera_PreviewOutput* previewOutput, int displayRotation,Camera_ImageRotation* imageRotation)
```

**描述**

获取相机预览旋转角度。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Camera_PreviewOutput](capi-oh-camera-camera-previewoutput.md)\* previewOutput | 用于获取预览旋转角度的预览输出实例。 |
| int displayRotation | 当前显示的旋转角度。 |
| [Camera_ImageRotation](capi-camera-h.md#camera_imagerotation)\* imageRotation | 预览旋转角度结果。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。  CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。  CAMERA_SERVICE_FATAL_ERROR：相机服务出现致命错误。 |

### OH_PreviewOutput_SetPreviewRotation()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. Camera_ErrorCode OH_PreviewOutput_SetPreviewRotation(Camera_PreviewOutput* previewOutput,Camera_ImageRotation previewRotation, bool isDisplayLocked)
```

**描述**

设置相机预览旋转角度。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Camera_PreviewOutput](capi-oh-camera-camera-previewoutput.md)\* previewOutput | 用于设置预览旋转角度的预览输出实例。 |
| [Camera_ImageRotation](capi-camera-h.md#camera_imagerotation) previewRotation | 预览的显示旋转角度。 |
| bool isDisplayLocked | Surface在屏幕旋转时是否锁定方向，未设置时默认取值为false，即不锁定方向。true表示锁定方向，false表示不锁定方向。详情请参考[SurfaceRotationOptions](ts-basic-components-xcomponent.md#surfacerotationoptions12对象说明)。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。  CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。  CAMERA_SERVICE_FATAL_ERROR：相机服务出现致命错误。 |

### OH_PreviewOutput_GetSupportedFrameRates()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. Camera_ErrorCode OH_PreviewOutput_GetSupportedFrameRates(Camera_PreviewOutput* previewOutput,Camera_FrameRateRange** frameRateRange, uint32_t* size)
```

**描述**

获取支持的预览输出帧率列表。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Camera_PreviewOutput](capi-oh-camera-camera-previewoutput.md)\* previewOutput | 传递支持的帧率列表的预览输出实例。 |
| [Camera_FrameRateRange](capi-oh-camera-camera-frameraterange.md)\*\* frameRateRange | 如果方法调用成功，将记录支持的预览输出帧率列表。 |
| uint32_t\* size | 如果方法调用成功，将记录支持的预览输出帧率列表大小。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。  CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。  CAMERA_SERVICE_FATAL_ERROR：相机服务出现致命错误。 |

### OH_PreviewOutput_DeleteFrameRates()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. Camera_ErrorCode OH_PreviewOutput_DeleteFrameRates(Camera_PreviewOutput* previewOutput,Camera_FrameRateRange* frameRateRange)
```

**描述**

删除帧率列表。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Camera_PreviewOutput](capi-oh-camera-camera-previewoutput.md)\* previewOutput | 预览输出实例。 |
| [Camera_FrameRateRange](capi-oh-camera-camera-frameraterange.md)\* frameRateRange | 要删除的帧率列表。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。  CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_PreviewOutput_SetFrameRate()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```cpp
1. Camera_ErrorCode OH_PreviewOutput_SetFrameRate(Camera_PreviewOutput* previewOutput,int32_t minFps, int32_t maxFps)
```

**描述**

设置预览输出帧率。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Camera_PreviewOutput](capi-oh-camera-camera-previewoutput.md)\* previewOutput | 要设置帧率的预览输出实例。 |
| int32_t minFps | 要设置的最小值。 |
| int32_t maxFps | 要设置的最大值。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。  CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。 |

### OH_PreviewOutput_GetActiveFrameRate()

支持设备PhonePC/2in1TabletTV

收起

自动换行

深色代码主题

复制

```scss
1. Camera_ErrorCode OH_PreviewOutput_GetActiveFrameRate(Camera_PreviewOutput* previewOutput,Camera_FrameRateRange* frameRateRange)
```

**描述**

获取当前预览输出帧率。

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| --- | --- |
| [Camera_PreviewOutput](capi-oh-camera-camera-previewoutput.md)\* previewOutput | 传递当前预览输出帧率的预览输出实例。 |
| [Camera_FrameRateRange](capi-oh-camera-camera-frameraterange.md)\* frameRateRange | 如果方法调用成功，则将记录当前的[Camera_FrameRateRange](capi-oh-camera-camera-frameraterange.md)。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| [Camera_ErrorCode](capi-camera-h.md#camera_errorcode) | CAMERA_OK：方法调用成功。  CAMERA_INVALID_ARGUMENT：参数丢失或参数类型不正确。  CAMERA_SERVICE_FATAL_ERROR：相机服务出现致命错误。 |
