---
title: frame_generation_base.h-头文件-头文件和结构体-C API-Graphics Accelerate Kit（图形加速服务）-图形
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/frame__generation__base_8h
generated: '2025-10-18 16:06:14'
---

## 概述

支持设备PhoneTablet

声明不区分图形API平台的超帧接口。

**库：** libframegeneration.so

**系统能力：** SystemCapability.GraphicsGame.RenderAccelerate

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

## 汇总

支持设备PhoneTablet

### 结构体

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| struct [FG_Mat4x4](_f_g___mat4x4.md) | 此结构体描述列主序4x4矩阵。 |
| struct [FG_AlgorithmModeInfo](_f_g___algorithm_mode_info.md) | 此结构体描述超帧算法模式信息。 |
| struct [FG_Dimension2D](_f_g___dimension2_d.md) | 此结构体描述2D图像分辨率，以像素为单位。 |
| struct [FG_ResolutionInfo](_f_g___resolution_info.md) | 此结构体描述超帧输入输出图像的分辨率。 |
| struct [FG_Vec3D](_f_g___vec3_d.md) | 此结构体描述超帧三维向量。 |
| struct [FG_PerFrameExtendedCameraInfo](_f_g___per_frame_extended_camera_info.md) | 此结构体描述相机扩展信息。当视图投影矩阵的平移分量非常大时，可以提供更加详细的相机信息以获得更加准确的超帧预测效果。 |
| struct [FG_IntegrationInfo](_f_g___intergration_info.md) | 此结构体描述超帧集成的信息。包括显示模式，是否需要额外缓存深度和颜色纹理，以及是否需要翻转颜色纹理。 |

### 类型定义

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| typedef struct [FG_Mat4x4](_f_g___mat4x4.md) [FG_Mat4x4](_graphics_accelerate.md#gabbf87d3423630e0b50f19da2cbda3e90) | 此结构体描述列主序4x4矩阵。 |
| typedef enum [FG_PredictionMode](_graphics_accelerate.md#gaea2169cd5ae4bf9e8a17dc58f33e8766) [FG_PredictionMode](_graphics_accelerate.md#ga79e55783a2a38873fc6890c297885275) | 此枚举描述超帧预测算法模式。 |
| typedef enum [FG_MeMode](_graphics_accelerate.md#ga8bd44b6bea12774dd2ee6014d696e7d1) [FG_MeMode](_graphics_accelerate.md#ga81cbe226af620e6ef19cd8ec5e9b5256) | 此枚举描述超帧运动估计算法模式，支持基础模式和增强模式。 |
| typedef struct [FG_AlgorithmModeInfo](_f_g___algorithm_mode_info.md) [FG_AlgorithmModeInfo](_graphics_accelerate.md#ga1750087784d7cbf19957243db12a7ba3) | 此结构体描述超帧算法模式信息。 |
| typedef enum [FG_ErrorCode](_graphics_accelerate.md#ga68efbf5ff41faeb835f5587654c1e669) [FG_ErrorCode](_graphics_accelerate.md#ga394c554fc5d056d702180ee031ccee2c) | 此枚举描述超帧接口调用错误码。 |
| typedef enum [FG_CvvZSemantic](_graphics_accelerate.md#ga530448309918d6d703e28c61a848a267) [FG_CvvZSemantic](_graphics_accelerate.md#gabac7987ddc62b712f36d95b185e47bb2) | 此枚举描述经过相机投影变换后，齐次裁剪空间Z/W范围及深度测试模式。 |
| typedef enum [FG_PresentMode](_graphics_accelerate.md#section11881356193212) [FG_PresentMode](_graphics_accelerate.md#section11881356193212) | 定义预测帧呈现模式，该模式包括两种：游戏端预测帧呈现和系统端预测帧呈现。 |
| typedef struct [FG_Dimension2D](_f_g___dimension2_d.md) [FG_Dimension2D](_graphics_accelerate.md#ga545268ccc070666954981580f5764d20) | 此结构体描述2D图像分辨率，以像素为单位。 |
| typedef struct [FG_ResolutionInfo](_f_g___resolution_info.md) [FG_ResolutionInfo](_graphics_accelerate.md#gacbc0d894e11f18711fd4558d45c7cd39) | 此结构体描述超帧输入输出图像的分辨率。 |
| typedef struct [FG_Vec3D](_f_g___vec3_d.md) [FG_Vec3D](_f_g___vec3_d.md) | 此结构体描述超帧三维向量。 |
| typedef struct [FG_PerFrameExtendedCameraInfo](_f_g___per_frame_extended_camera_info.md) [FG_PerFrameExtendedCameraInfo](_f_g___per_frame_extended_camera_info.md) | 此结构体描述相机扩展信息。当视图投影矩阵的平移分量非常大时，可以提供更加详细的相机信息以获得更加准确的超帧预测效果。 |
| typedef struct [FG_IntegrationInfo](_f_g___intergration_info.md) | 此结构体描述超帧集成的信息。包括显示模式，是否需要额外缓存深度和颜色纹理，以及是否需要翻转颜色纹理。 |

### 枚举

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| [FG_PredictionMode](_graphics_accelerate.md#gaea2169cd5ae4bf9e8a17dc58f33e8766) {  FG_PREDICTION_MODE_INTERPOLATION = 0,  FG_PREDICTION_MODE_EXTRAPOLATION = 1  } | 此枚举描述超帧预测算法模式。 |
| [FG_MeMode](_graphics_accelerate.md#ga8bd44b6bea12774dd2ee6014d696e7d1) {  FG_ME_MODE_BASIC = 0,  FG_ME_MODE_ENHANCED = 1  } | 此枚举描述超帧运动估计算法模式，支持基础模式和增强模式。 |
| [FG_ErrorCode](_graphics_accelerate.md#ga68efbf5ff41faeb835f5587654c1e669) {  FG_SUCCESS = 0,  FG_INVALID_PARAMETER = 401,  FG_CONTEXT_NOT_CONFIG = 1009500001,  FG_CONTEXT_NOT_ACTIVE = 1009500002,  FG_COLLECTING_PREVIOUS_FRAMES = 1009500003  } | 此枚举描述超帧接口调用错误码。 |
| [FG_CvvZSemantic](_graphics_accelerate.md#ga530448309918d6d703e28c61a848a267) {  FG_CVV_Z_SEMANTIC_MINUS_ONE_TO_ONE_FORWARD_Z = 0,  FG_CVV_Z_SEMANTIC_ZERO_TO_ONE_REVERSE_Z = 1,  FG_CVV_Z_SEMANTIC_MINUS_ONE_TO_ONE_REVERSE_Z = 2,  FG_CVV_Z_SEMANTIC_ZERO_TO_ONE_FORWARD_Z = 3  } | 此枚举描述经过相机投影变换后，齐次裁剪空间Z/W范围及深度测试模式。 |
| [FG_PresentMode](_graphics_accelerate.md#section11881356193212) {  FG_PRESENT_BY_GAME = 0,  FG_PRESENT_BY_SYSTEM = 1  } | 定义预测帧呈现模式，该模式包括两种：游戏端预测帧呈现和系统端预测帧呈现。 |
