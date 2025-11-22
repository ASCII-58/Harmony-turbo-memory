---
title: OpenGTX_ConfigDescription-结构体-头文件和结构体-C API-Graphics Accelerate Kit（图形加速服务）-图形
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_open_g_t_x___config_description
generated: '2025-10-18 16:17:01'
---

## 概述

支持设备PhoneTablet

此结构体描述OpenGTX属性配置。

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

## 汇总

支持设备PhoneTablet

### 成员变量

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| [OpenGTX_LTPO_Mode](_graphics_accelerate.md#gad531d05ca502b93f4153e4b1f749ed0c) [mode](_open_g_t_x___config_description.md#ac2431cda0fb7b43a7e4adbaefcbce01d) | LTPO方案模式，支持场景模式、触控模式、自适应模式。 |
| int32_t [targetFPS](_open_g_t_x___config_description.md#a97b1fac259c0724de14f964712c85cae) | 游戏应用目标帧率，取值范围[30,144]。 |
| char\* [packageName](_open_g_t_x___config_description.md#a44b999153a4f1e122d87503b323bfa3d) | 游戏包名，字符长度范围[1,256]。 |
| char\* [appVersion](_open_g_t_x___config_description.md#a88573b5b4d5bf3d031adf01c4b70f09e) | 游戏应用版本号，字符长度范围[1,256]。 |
| [OpenGTX_EngineType](_graphics_accelerate.md#gadd5a5e0b3b4aa3ea8b0974cba13c0389) [engineType](_open_g_t_x___config_description.md#a61392b5ab91e08d90223b3c0d14b5f50) | 游戏引擎类型。 |
| char\* [engineVersion](_open_g_t_x___config_description.md#a523c7df207cd9e0ff65ce91792686b46) | 游戏引擎版本号，字符长度范围[0,256]。 |
| [OpenGTX_GameType](_graphics_accelerate.md#ga34d898acfaacb3750db454a9ed2038a5) [gameType](_open_g_t_x___config_description.md#ae966ba7827b4c860c32696e2aff929df) | 游戏类型。 |
| [OpenGTX_PictureQualityMaxLevel](_graphics_accelerate.md#gacd5c090213b3593e7c9ab6c93118ff8e) [pictureQualityMaxLevel](_open_g_t_x___config_description.md#a715706d392c4953b9593e7ff6b663602) | 图像质量。 |
| [OpenGTX_ResolutionValue](_open_g_t_x___resolution_value.md) [resolutionMaxValue](_open_g_t_x___config_description.md#a461418a95fa10f0b28db6e4222bea507) | 游戏应用支持的最高分辨率，取值范围360p-8k。 |
| int32_t [gameMainThreadId](_open_g_t_x___config_description.md#a2dfd147c0ebf5f2aed883f9bcdde3027) | 游戏应用的逻辑线程ID，取值范围[0,∞)。 |
| int32_t [gameRenderThreadId](_open_g_t_x___config_description.md#a77910cdc99dddd0e701e655026df85e9) | 游戏应用的渲染线程ID，取值范围[0,∞)。 |
| int32_t [gameKeyThreadIds](_open_g_t_x___config_description.md#af341958c7e20141209ddc2b89badc368) [5] | 游戏应用的关键线程ID列表，取值范围[0,∞)。 |
| bool [vulkanSupport](_open_g_t_x___config_description.md#a59a8786658db75e046a1502f0ebaadaa) | 是否支持Vulkan。  取值范围：[true, false]。 |

## 结构体成员变量说明

支持设备PhoneTablet

### appVersion

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. char* OpenGTX_ConfigDescription::appVersion
```

**描述**

游戏应用版本号，字符长度范围[1,256]。

### engineType

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. OpenGTX_EngineType OpenGTX_ConfigDescription::engineType
```

**描述**

游戏引擎类型。

### engineVersion

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. char* OpenGTX_ConfigDescription::engineVersion
```

**描述**

游戏引擎版本号，字符长度范围[0,256]。

### gameKeyThreadIds[5]

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OpenGTX_ConfigDescription::gameKeyThreadIds[5]
```

**描述**

游戏应用的关键线程ID列表，取值范围[0,∞)。

### gameMainThreadId

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OpenGTX_ConfigDescription::gameMainThreadId
```

**描述**

游戏应用的逻辑线程ID，取值范围[0,∞)。

### gameRenderThreadId

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OpenGTX_ConfigDescription::gameRenderThreadId
```

**描述**

游戏应用的渲染线程ID，取值范围[0,∞)。

### gameType

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. OpenGTX_GameType OpenGTX_ConfigDescription::gameType
```

**描述**

游戏类型。

### mode

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. OpenGTX_LTPO_Mode OpenGTX_ConfigDescription::mode
```

**描述**

LTPO方案模式，支持场景模式、触控模式、自适应模式。

### packageName

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. char* OpenGTX_ConfigDescription::packageName
```

**描述**

游戏包名，字符长度范围[1,256]。

### pictureQualityMaxLevel

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. OpenGTX_PictureQualityMaxLevel OpenGTX_ConfigDescription::pictureQualityMaxLevel
```

**描述**

图像质量。

### resolutionMaxValue

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. OpenGTX_ResolutionValue OpenGTX_ConfigDescription::resolutionMaxValue
```

**描述**

游戏应用支持的最高分辨率，取值范围360p-8k。

### targetFPS

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OpenGTX_ConfigDescription::targetFPS
```

**描述**

游戏应用目标帧率，取值范围[30,144]。

### vulkanSupport

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. bool OpenGTX_ConfigDescription::vulkanSupport
```

**描述**

是否支持Vulkan。
