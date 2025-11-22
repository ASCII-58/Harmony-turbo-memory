---
title: abr_base.h-头文件-头文件和结构体-C API-Graphics Accelerate Kit（图形加速服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/abr__base_8h
generated: '2025-10-18 16:05:09'
---

## 概述

支持设备PhoneTablet

声明不区分图形API平台的ABR（自适应稳态渲染）接口。

**库：** libabr.so

**系统能力：** SystemCapability.GraphicsGame.RenderAccelerate

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

## 汇总

支持设备PhoneTablet

### 结构体

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| struct [ABR_Vector3](_a_b_r___vector3.md) | 此结构体描述ABR三维向量。 |
| struct [ABR_CameraData](_a_b_r___camera_data.md) | 此结构体描述游戏应用每帧的相机运动数据，ABR会结合相机运动数据自适应调整FrameBuffer（帧缓冲，下文简称Buffer）分辨率因子。 |

### 类型定义

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| typedef struct [ABR_Context](_graphics_accelerate.md#ga52e8dba39ee979b70826401b3d36574e) [ABR_Context](_graphics_accelerate.md#ga52e8dba39ee979b70826401b3d36574e) | 此结构体描述ABR上下文。 |
| typedef enum [ABR_RenderAPI_Type](_graphics_accelerate.md#ga9359d16ecefa21f0e6e5f29732cbf6f4) [ABR_RenderAPI_Type](_graphics_accelerate.md#ga3a6ead3a3c0f19a6434e97fda13f42f2) | 此枚举描述ABR支持的图形API类型。 |
| typedef struct [ABR_Vector3](_a_b_r___vector3.md) [ABR_Vector3](_graphics_accelerate.md#ga71a845f23f7ec4c0935db8e9f00ab8b9) | 此结构体描述ABR三维向量。 |
| typedef struct [ABR_CameraData](_a_b_r___camera_data.md) [ABR_CameraData](_graphics_accelerate.md#gada21a47272d5db8e28e2a9bb4fd033d4) | 此结构体描述游戏应用每帧的相机运动数据，ABR会结合相机运动数据自适应调整FrameBuffer（帧缓冲，下文简称Buffer）分辨率因子。 |
| typedef enum [ABR_ErrorCode](_graphics_accelerate.md#ga72df702d70a8326b5b46c118be6ad1d7) [ABR_ErrorCode](_graphics_accelerate.md#ga86d5860f91dc4f1de6b381cd65389b9d) | 此枚举描述ABR接口调用错误码。 |

### 枚举

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| [ABR_RenderAPI_Type](_graphics_accelerate.md#ga9359d16ecefa21f0e6e5f29732cbf6f4) {  RENDER_API_GLES = 0  } | 此枚举描述ABR支持的图形API类型。 |
| [ABR_ErrorCode](_graphics_accelerate.md#ga72df702d70a8326b5b46c118be6ad1d7) {  ABR_SUCCESS = 0,  ABR_INVALID_PARAMETER = 401,  ABR_CONTEXT_CONFIG_AFTER_ACTIVE = 1009501001,  ABR_CONTEXT_NOT_CONFIG = 1009501002,  ABR_CONTEXT_NOT_ACTIVE = 1009501003,  ABR_METADATA_INVALID = 1009501004,  ABR_FRAMEBUFFER_INVALID = 1009501005  } | 此枚举描述ABR接口调用错误码。 |

### 函数

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| [ABR_Context](_graphics_accelerate.md#ga52e8dba39ee979b70826401b3d36574e)\* [HMS_ABR_CreateContext](_graphics_accelerate.md#ga8f785903a5382ff31baef78a3968f66a)([ABR_RenderAPI_Type](_graphics_accelerate.md#ga9359d16ecefa21f0e6e5f29732cbf6f4) type) | 创建ABR上下文实例，每次调用会新建[ABR_Context](_graphics_accelerate.md#ga52e8dba39ee979b70826401b3d36574e)对象，并返回指向[ABR_Context](_graphics_accelerate.md#ga52e8dba39ee979b70826401b3d36574e)对象的指针。 |
| [ABR_ErrorCode](_graphics_accelerate.md#ga72df702d70a8326b5b46c118be6ad1d7) [HMS_ABR_SetTargetFps](_graphics_accelerate.md#ga6c613e02088d559b9dc1450fde15bc2a)([ABR_Context](_graphics_accelerate.md#ga52e8dba39ee979b70826401b3d36574e)\* context, const uint32_t targetFps) | 配置ABR上下文实例的目标帧率属性。 |
| [ABR_ErrorCode](_graphics_accelerate.md#ga72df702d70a8326b5b46c118be6ad1d7) [HMS_ABR_SetScaleRange](_graphics_accelerate.md#ga1001c6a7739d8ce57bf851986f121bf5)([ABR_Context](_graphics_accelerate.md#ga52e8dba39ee979b70826401b3d36574e)\* context, const float minValue, const float maxValue) | 配置ABR上下文实例的Buffer分辨率因子范围属性。 |
| [ABR_ErrorCode](_graphics_accelerate.md#ga72df702d70a8326b5b46c118be6ad1d7) [HMS_ABR_Activate](_graphics_accelerate.md#ga463d8d5396bfd5f6ed800ddab616479a)([ABR_Context](_graphics_accelerate.md#ga52e8dba39ee979b70826401b3d36574e)\* context) | 激活ABR上下文实例。激活ABR上下文实例前需调用[HMS_ABR_SetTargetFps](_graphics_accelerate.md#ga6c613e02088d559b9dc1450fde15bc2a)和[HMS_ABR_SetScaleRange](_graphics_accelerate.md#ga1001c6a7739d8ce57bf851986f121bf5)接口进行实例属性的配置。 |
| [ABR_ErrorCode](_graphics_accelerate.md#ga72df702d70a8326b5b46c118be6ad1d7) [HMS_ABR_IsActive](_graphics_accelerate.md#ga791519fde19801e6da60094cf077b00f)([ABR_Context](_graphics_accelerate.md#ga52e8dba39ee979b70826401b3d36574e)\* context, bool\* isActive) | 查询ABR上下文实例是否处于激活状态。 |
| [ABR_ErrorCode](_graphics_accelerate.md#ga72df702d70a8326b5b46c118be6ad1d7) [HMS_ABR_Deactivate](_graphics_accelerate.md#ga4abb4b37392e77c15fbedfa8ceba3da4)([ABR_Context](_graphics_accelerate.md#ga52e8dba39ee979b70826401b3d36574e)\* context) | 去激活ABR上下文实例，可通过[HMS_ABR_Activate](_graphics_accelerate.md#ga463d8d5396bfd5f6ed800ddab616479a)重新激活。 |
| [ABR_ErrorCode](_graphics_accelerate.md#ga72df702d70a8326b5b46c118be6ad1d7) [HMS_ABR_UpdateCameraData](_graphics_accelerate.md#ga5b895e36d31e46f71d04aba78c8f3716)([ABR_Context](_graphics_accelerate.md#ga52e8dba39ee979b70826401b3d36574e)\* context, [ABR_CameraData](_a_b_r___camera_data.md)\* data) | 更新每帧相机运动数据，ABR更新相机运动数据前需调用[HMS_ABR_Activate](_graphics_accelerate.md#ga463d8d5396bfd5f6ed800ddab616479a)接口激活ABR上下文实例。 |
| [ABR_ErrorCode](_graphics_accelerate.md#ga72df702d70a8326b5b46c118be6ad1d7) [HMS_ABR_GetScale](_graphics_accelerate.md#ga936129328fea3a5f77b2aae4935f67c6)([ABR_Context](_graphics_accelerate.md#ga52e8dba39ee979b70826401b3d36574e)\* context, float\* scale) | 获取ABR Buffer分辨率因子。 |
| [ABR_ErrorCode](_graphics_accelerate.md#ga72df702d70a8326b5b46c118be6ad1d7) [HMS_ABR_GetNextScale](_graphics_accelerate.md#section157311245143415)([ABR_Context](_graphics_accelerate.md#ga52e8dba39ee979b70826401b3d36574e)\* context, float\* scale) | 获取下一帧的ABR Buffer分辨率因子。 |
| [ABR_ErrorCode](_graphics_accelerate.md#ga72df702d70a8326b5b46c118be6ad1d7) [HMS_ABR_DestroyContext](_graphics_accelerate.md#gaf3c03179b9bcf1b8475230cbbb0d877c)([ABR_Context](_graphics_accelerate.md#ga52e8dba39ee979b70826401b3d36574e)\*\* context) | 销毁ABR上下文实例并释放内存资源。 |
