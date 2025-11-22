---
title: opengtx_base.h-头文件-头文件和结构体-C API-Graphics Accelerate Kit（图形加速服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/opengtx__base_8h
generated: '2025-10-18 16:07:51'
---

## 概述

支持设备PhoneTablet

声明不区分OpenGL ES和Vulkan图形API平台的OpenGTX接口。

**库：** libopengtx.so

**系统能力：** SystemCapability.GraphicsGame.RenderAccelerate

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

## 汇总

支持设备PhoneTablet

### 结构体

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| struct [OpenGTX_ConfigDescription](_open_g_t_x___config_description.md) | 此结构体描述OpenGTX属性配置。 |
| struct [OpenGTX_GameSceneInfo](_open_g_t_x___game_scene_info.md) | 此结构体描述游戏场景信息，游戏应用获取到场景后传递此参数。 |
| struct [OpenGTX_FrameRenderInfo](_open_g_t_x___frame_render_info.md) | 此结构体描述帧渲染信息，游戏应用获取到帧属性后传递此参数。 |
| struct [OpenGTX_NetworkInfo](_open_g_t_x___network_info.md) | 此结构体描述当前设备网络信息，游戏应用获取到网络信息后传递此参数。 |
| struct [OpenGTX_ResolutionValue](_open_g_t_x___resolution_value.md) | 此结构体描述游戏应用的分辨率值。 |
| struct [OpenGTX_Vector3](_open_g_t_x___vector3.md) | 此结构体描述OpenGTX三维向量。 |
| struct [OpenGTX_NetworkLatency](_open_g_t_x___network_latency.md) | 此结构体描述当前设备网络延迟信息，游戏应用获取到网络延迟后传递此参数。 |

### 类型定义

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| typedef enum [OpenGTX_ErrorCode](_graphics_accelerate.md#ga97deebd9adf3e19947ec5b4615fa1d9c) [OpenGTX_ErrorCode](_graphics_accelerate.md#gaa2c657ed21a175b099bea0ed2491cc34) | 此枚举描述OpenGTX接口调用错误码。 |
| typedef enum [OpenGTX_LTPO_Mode](_graphics_accelerate.md#gad531d05ca502b93f4153e4b1f749ed0c) [OpenGTX_LTPO_Mode](_graphics_accelerate.md#gace5aaeeb51bae6d9cfa77ff009787fac) | 此枚举描述OpenGTX_LTPO模式类型，以控制游戏中的帧率。 |
| typedef enum [OpenGTX_EngineType](_graphics_accelerate.md#gadd5a5e0b3b4aa3ea8b0974cba13c0389) [OpenGTX_EngineType](_graphics_accelerate.md#ga1f7722a3c293500468662b4ab531a6cf) | 此枚举描述游戏应用的底层游戏引擎类型。 |
| typedef enum [OpenGTX_GameType](_graphics_accelerate.md#ga34d898acfaacb3750db454a9ed2038a5) [OpenGTX_GameType](_graphics_accelerate.md#ga25a7691e1e839f1a242927d70633d816) | 此枚举描述游戏应用的类型。 |
| typedef enum [OpenGTX_SceneID](_graphics_accelerate.md#gad7e5d2d235183dc0c6549331d6bc2932) [OpenGTX_SceneID](_graphics_accelerate.md#gaef86d901a97a6e16dfff3f3d68bf123c) | 此枚举描述OpenGTX算法的游戏场景类型。 |
| typedef enum [OpenGTX_PictureQualityMaxLevel](_graphics_accelerate.md#gacd5c090213b3593e7c9ab6c93118ff8e) [OpenGTX_PictureQualityMaxLevel](_graphics_accelerate.md#gae9ef047f7f1e854186af0d62dacff68d) | 此枚举描述游戏应用的图像质量。 |
| typedef enum [OpenGTX_TempLevel](_graphics_accelerate.md#gaeff4735d18eb3086603ab6d04e7ad133) [OpenGTX_TempLevel](_graphics_accelerate.md#ga4571f1a424d551ba387ab3ea4fd6d8b8) | 此枚举描述设备的温度级别。 |
| typedef struct [OpenGTX_Context](_graphics_accelerate.md#ga3ef8c7447a236d882b625ec8434385ed) [OpenGTX_Context](_graphics_accelerate.md#ga3ef8c7447a236d882b625ec8434385ed) | 此结构体描述OpenGTX上下文。 |
| typedef struct [OpenGTX_ConfigDescription](_open_g_t_x___config_description.md) [OpenGTX_ConfigDescription](_graphics_accelerate.md#ga2536aca243f80e8fee0a4f3b6a9c2b63) | 此结构体描述OpenGTX属性配置。 |
| typedef struct [OpenGTX_GameSceneInfo](_open_g_t_x___game_scene_info.md) [OpenGTX_GameSceneInfo](_graphics_accelerate.md#gae72bdc657dfd31dae48df5e069eaddda) | 此结构体描述游戏场景信息，游戏应用获取到场景后传递此参数。 |
| typedef struct [OpenGTX_FrameRenderInfo](_open_g_t_x___frame_render_info.md) [OpenGTX_FrameRenderInfo](_graphics_accelerate.md#gab7cf8edc160e7a0c9050e39443df34b1) | 此结构体描述帧渲染信息，游戏应用获取到帧属性后传递此参数。 |
| typedef struct [OpenGTX_NetworkInfo](_open_g_t_x___network_info.md) [OpenGTX_NetworkInfo](_graphics_accelerate.md#ga8f8b321e53382f5f07e850c79478204b) | 此结构体描述当前设备网络信息，游戏应用获取到网络信息后传递此参数。 |
| typedef struct [OpenGTX_ResolutionValue](_open_g_t_x___resolution_value.md) [OpenGTX_ResolutionValue](_graphics_accelerate.md#ga36078da348203d9ce874cb4b4d953d40) | 此结构体描述游戏应用的分辨率值。 |
| typedef struct [OpenGTX_Vector3](_open_g_t_x___vector3.md) [OpenGTX_Vector3](_graphics_accelerate.md#gaba0a76029883a1c315a61c28719b9839) | 此结构体描述OpenGTX三维向量。 |
| typedef struct [OpenGTX_NetworkLatency](_open_g_t_x___network_latency.md) [OpenGTX_NetworkLatency](_graphics_accelerate.md#ga75435c59fdcf1b9d651d2a00f154be7b) | 此结构体描述当前设备网络延迟信息，游戏应用获取到网络延迟后传递此参数。 |
| typedef void(\* [OpenGTX_DeviceInfoCallback](_graphics_accelerate.md#ga1d66cec4aa0e01696d878c330f012d7a)) ([OpenGTX_TempLevel](_graphics_accelerate.md#gaeff4735d18eb3086603ab6d04e7ad133)) | 设备的温度信息回调。 |

### 枚举

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| [OpenGTX_ErrorCode](_graphics_accelerate.md#ga97deebd9adf3e19947ec5b4615fa1d9c) {  OPENGTX_SUCCESS = 0,  OPENGTX_INVALID_PARAMETER = 401,  OPENGTX_CONTEXT_NOT_CONFIG = 1009502001,  OPENGTX_CONTEXT_NOT_ACTIVE = 1009502002  } | 此枚举描述OpenGTX接口调用错误码。 |
| [OpenGTX_LTPO_Mode](_graphics_accelerate.md#gad531d05ca502b93f4153e4b1f749ed0c) {  SCENE_MODE = 0x0001,  TOUCH_MODE = 0x0010,  ADAPTIVE_MODE = 0x0100  } | 此枚举描述OpenGTX_LTPO模式类型，以控制游戏中的帧率。 |
| [OpenGTX_EngineType](_graphics_accelerate.md#gadd5a5e0b3b4aa3ea8b0974cba13c0389) {  UNITY = 1,  UNREAL = 2,  MESSIAH = 3,  COCOS = 4,  OTHERS_ENGINE = 100  } | 此枚举描述游戏应用的底层游戏引擎类型。 |
| [OpenGTX_GameType](_graphics_accelerate.md#ga34d898acfaacb3750db454a9ed2038a5) {  MOBA = 1,  RPG = 2,  FPS = 3,  RAC = 4,  OTHERS_TYPE = 100  } | 此枚举描述游戏应用的类型。 |
| [OpenGTX_SceneID](_graphics_accelerate.md#gad7e5d2d235183dc0c6549331d6bc2932) {  LOGIN = 1,  GAME_INTERFACE = 2,  LOADING = 3,  PLAYING = 4,  SPECTATOR = 5,  DEATH = 6,  HEAVY_LOAD = 7,  OTHERS_SCENE = 100  } | 此枚举描述OpenGTX算法的游戏场景类型。 |
| [OpenGTX_PictureQualityMaxLevel](_graphics_accelerate.md#gacd5c090213b3593e7c9ab6c93118ff8e) {  SD = 1,  HD = 2,  FHD = 3,  QHD = 4,  UHD = 5  } | 此枚举描述游戏应用的图像质量。 |
| [OpenGTX_TempLevel](_graphics_accelerate.md#gaeff4735d18eb3086603ab6d04e7ad133) {  TEMP_LEVEL1 = 1,  TEMP_LEVEL2 = 2,  TEMP_LEVEL3 = 3,  TEMP_LEVEL4 = 4,  TEMP_LEVEL5 = 5,  TEMP_LEVEL6 = 6  } | 此枚举描述设备的温度级别。 |

### 函数

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| [OpenGTX_Context](_graphics_accelerate.md#ga3ef8c7447a236d882b625ec8434385ed)\* [HMS_OpenGTX_CreateContext](_graphics_accelerate.md#ga94aadbb64ffb5382a4661790c040f1c3)([OpenGTX_DeviceInfoCallback](_graphics_accelerate.md#ga1d66cec4aa0e01696d878c330f012d7a) deviceInfoCallback) | 创建OpenGTX上下文实例，每次调用会新建[OpenGTX_Context](_graphics_accelerate.md#ga3ef8c7447a236d882b625ec8434385ed)对象，并返回指向[OpenGTX_Context](_graphics_accelerate.md#ga3ef8c7447a236d882b625ec8434385ed)对象的指针。 |
| [OpenGTX_ErrorCode](_graphics_accelerate.md#ga97deebd9adf3e19947ec5b4615fa1d9c) [HMS_OpenGTX_Activate](_graphics_accelerate.md#ga67e6cc5b491539c5e219f9e9ef15abca)([OpenGTX_Context](_graphics_accelerate.md#ga3ef8c7447a236d882b625ec8434385ed)\* context) | 激活OpenGTX上下文实例。使用OpenGTX上下文实例前需要激活实例。 |
| [OpenGTX_ErrorCode](_graphics_accelerate.md#ga97deebd9adf3e19947ec5b4615fa1d9c) [HMS_OpenGTX_Deactivate](_graphics_accelerate.md#gaa741745687d067180d27d3be30db7422)([OpenGTX_Context](_graphics_accelerate.md#ga3ef8c7447a236d882b625ec8434385ed)\* context) | 去激活OpenGTX上下文实例，可通过[HMS_OpenGTX_Activate](_graphics_accelerate.md#ga67e6cc5b491539c5e219f9e9ef15abca)重新激活。 |
| [OpenGTX_ErrorCode](_graphics_accelerate.md#ga97deebd9adf3e19947ec5b4615fa1d9c) [HMS_OpenGTX_SetConfiguration](_graphics_accelerate.md#gaaa09a16f113a0a9e0014b495ff961b6e)([OpenGTX_Context](_graphics_accelerate.md#ga3ef8c7447a236d882b625ec8434385ed)\* context, const [OpenGTX_ConfigDescription](_open_g_t_x___config_description.md)\* config) | 初始化OpenGTX上下文实例，配置OpenGTX实例属性。 |
| [OpenGTX_ErrorCode](_graphics_accelerate.md#ga97deebd9adf3e19947ec5b4615fa1d9c) [HMS_OpenGTX_DispatchFrameRenderInfo](_graphics_accelerate.md#ga0c0b0034e4a6337e509888b2a9611489)([OpenGTX_Context](_graphics_accelerate.md#ga3ef8c7447a236d882b625ec8434385ed)\* context, const [OpenGTX_FrameRenderInfo](_open_g_t_x___frame_render_info.md)\* frameRenderInfo) | 设置OpenGTX运行所需的场景渲染关键信息，每帧变化均需要更新。 |
| [OpenGTX_ErrorCode](_graphics_accelerate.md#ga97deebd9adf3e19947ec5b4615fa1d9c) [HMS_OpenGTX_DispatchGameSceneInfo](_graphics_accelerate.md#gafd01b1b2726f10b10968cdcd73da632f)([OpenGTX_Context](_graphics_accelerate.md#ga3ef8c7447a236d882b625ec8434385ed)\* context, const [OpenGTX_GameSceneInfo](_open_g_t_x___game_scene_info.md)\* gameSceneInfo) | 设置OpenGTX运行所需的游戏场景信息。 |
| [OpenGTX_ErrorCode](_graphics_accelerate.md#ga97deebd9adf3e19947ec5b4615fa1d9c) [HMS_OpenGTX_DispatchNetworkInfo](_graphics_accelerate.md#gad7a6544a832f28ef068df580ac8a1b78)([OpenGTX_Context](_graphics_accelerate.md#ga3ef8c7447a236d882b625ec8434385ed)\* context, const [OpenGTX_NetworkInfo](_open_g_t_x___network_info.md)\* networkInfo) | 设置OpenGTX运行所需的网络延迟信息。 |
| [OpenGTX_ErrorCode](_graphics_accelerate.md#ga97deebd9adf3e19947ec5b4615fa1d9c) [HMS_OpenGTX_DestroyContext](_graphics_accelerate.md#ga0b757b487acf42e92b06178e159b03ac)([OpenGTX_Context](_graphics_accelerate.md#ga3ef8c7447a236d882b625ec8434385ed)\*\* context) | 销毁OpenGTX上下文实例并释放内存资源。 |
