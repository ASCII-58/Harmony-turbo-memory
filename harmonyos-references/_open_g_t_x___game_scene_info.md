---
title: OpenGTX_GameSceneInfo-结构体-头文件和结构体-C API-Graphics Accelerate Kit（图形加速服务）-图形
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_open_g_t_x___game_scene_info
generated: '2025-10-18 16:18:06'
---

## 概述

支持设备PhoneTablet

此结构体描述游戏场景信息，游戏应用获取到场景后传递此参数。

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

## 汇总

支持设备PhoneTablet

### 成员变量

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| [OpenGTX_SceneID](_graphics_accelerate.md#gad7e5d2d235183dc0c6549331d6bc2932) [sceneID](_open_g_t_x___game_scene_info.md#aebbf4e9b7189fe91c035c5f883c0aa17) | 游戏场景类型。 |
| char\* [description](_open_g_t_x___game_scene_info.md#ad16ededcd444a4183f46987c55a98ff4) | 对游戏场景的描述，字符长度范围[0,256]。 |
| int32_t [recommendFPS](_open_g_t_x___game_scene_info.md#a1187bcfe8f07e6e974a2c7690c78af65) | 当前场景的建议帧率。取值范围0、[30,[targetFPS](_open_g_t_x___config_description.md#a97b1fac259c0724de14f964712c85cae)]，若设置0则该值不生效。 |
| int32_t [minFPS](_open_g_t_x___game_scene_info.md#a9d6a81921f08d4a6e6e8e122f5c8ace7) | 当前场景预期的最小帧率。取值范围0、[30,[targetFPS](_open_g_t_x___config_description.md#a97b1fac259c0724de14f964712c85cae)]，若设置0则该值不生效。 |
| int32_t [maxFPS](_open_g_t_x___game_scene_info.md#a854d149c4c4e0b6953800592f96b312b) | 当前场景预期的最大帧率。取值范围0、[30,[targetFPS](_open_g_t_x___config_description.md#a97b1fac259c0724de14f964712c85cae)]，若设置0则该值不生效。 |
| [OpenGTX_ResolutionValue](_open_g_t_x___resolution_value.md) [resolutionCurValue](_open_g_t_x___game_scene_info.md#ad91afb9f2d7a372969002871e184a4ca) | 当前场景的分辨率，取值范围360p-8k。 |

## 结构体成员变量说明

支持设备PhoneTablet

### description

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. char* OpenGTX_GameSceneInfo::description
```

**描述**

对游戏场景的描述，字符长度范围[0,256]。

### maxFPS

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OpenGTX_GameSceneInfo::maxFPS
```

**描述**

当前场景预期的最大帧率。取值范围0、[30,[targetFPS](_open_g_t_x___config_description.md#a97b1fac259c0724de14f964712c85cae)]，若设置0则该值不生效。

### minFPS

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OpenGTX_GameSceneInfo::minFPS
```

**描述**

当前场景预期的最小帧率。取值范围0、[30,[targetFPS](_open_g_t_x___config_description.md#a97b1fac259c0724de14f964712c85cae)]，若设置0则该值不生效。

### recommendFPS

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OpenGTX_GameSceneInfo::recommendFPS
```

**描述**

当前场景的建议帧率。取值范围0、[30,[targetFPS](_open_g_t_x___config_description.md#a97b1fac259c0724de14f964712c85cae)]，若设置0则该值不生效。

### resolutionCurValue

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. OpenGTX_ResolutionValue OpenGTX_GameSceneInfo::resolutionCurValue
```

**描述**

当前场景的分辨率，取值范围360p-8k。

### sceneID

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. OpenGTX_SceneID OpenGTX_GameSceneInfo::sceneID
```

**描述**

游戏场景类型。
