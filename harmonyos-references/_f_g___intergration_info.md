---
title: FG_IntegrationInfo-结构体-头文件和结构体-C API-Graphics Accelerate Kit（图形加速服务）-图形 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_g___intergration_info
generated: '2025-10-18 16:16:29'
---

## 概述

支持设备PhoneTablet

此结构体描述超帧集成的信息。包括显示模式，是否需要额外缓存深度和颜色纹理，以及是否需要翻转颜色纹理。仅在[FG_PredictionMode](_graphics_accelerate.md#gaea2169cd5ae4bf9e8a17dc58f33e8766)为FG_PREDICTION_MODE_INTERPOLATION时生效。

**起始版本**：5.1.0(18)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

## 汇总

支持设备PhoneTablet

### 成员变量

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| [FG_PresentMode](_graphics_accelerate.md#section11881356193212) [presentMode](_f_g___intergration_info.md#section423381092419) | 预测帧展示模式。取值为FG_PRESENT_BY_SYSTEM时，仅在[FG_PredictionMode](_graphics_accelerate.md#ga79e55783a2a38873fc6890c297885275)为FG_PREDICTION_MODE_INTERPOLATION时生效。 |
| bool [textureCachedByGame](_f_g___intergration_info.md#section0704957113217) | 深度纹理和颜色纹理是否被游戏单独缓存来用于超帧。缓存情况下算法将直接使用不再额外缓存。取值为True时，仅在[FG_PredictionMode](_graphics_accelerate.md#ga79e55783a2a38873fc6890c297885275)为FG_PREDICTION_MODE_INTERPOLATION时生效。  取值范围：[true, false]。 |
| bool [needFlipInputColor](_f_g___intergration_info.md#section035114548349) | 输入的颜色纹理是否需要翻转。需要翻转情况下，算法映射Y轴坐标读取颜色纹理。取值为True时，仅在[FG_PredictionMode](_graphics_accelerate.md#ga79e55783a2a38873fc6890c297885275)为FG_PREDICTION_MODE_INTERPOLATION时生效。  取值范围：[true, false]。 |
| bool [needFlipOutputColor](_f_g___intergration_info.md#section2628111719383) | 预测帧是否需要翻转。需要翻转情况下，算法映射Y轴坐标进行翻转输出。取值为True时，仅在[FG_PredictionMode](_graphics_accelerate.md#ga79e55783a2a38873fc6890c297885275)为FG_PREDICTION_MODE_INTERPOLATION时生效。  取值范围：[true, false]。 |

## 结构体成员变量说明

支持设备PhoneTablet

### presentMode

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. FG_PresentMode FG_IntegrationInfo::presentMode
```

**描述**

展示模式。

### textureCachedByGame

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. bool FG_IntegrationInfo::textureCachedByGame
```

**描述**

深度纹理和颜色纹理是否被游戏单独缓存来用于超帧。缓存情况下算法将直接使用不再额外缓存。取值为True时，仅在[FG_PredictionMode](_graphics_accelerate.md#gaea2169cd5ae4bf9e8a17dc58f33e8766)为FG_PREDICTION_MODE_INTERPOLATION生效。

### needFlipInputColor

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. bool FG_IntegrationInfo::needFlipInputColor
```

**描述**

输入的颜色纹理是否需要翻转。需要翻转情况下，算法映射Y轴坐标读取颜色纹理。取值为True时，仅在[FG_PredictionMode](_graphics_accelerate.md#gaea2169cd5ae4bf9e8a17dc58f33e8766)为FG_PREDICTION_MODE_INTERPOLATION生效。

### needFlipOutputColor

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. bool FG_IntegrationInfo::needFlipOutputColor
```

**描述**

预测帧是否需要翻转。需要翻转情况下，算法映射Y轴坐标进行翻转输出。取值为True时，仅在[FG_PredictionMode](_graphics_accelerate.md#gaea2169cd5ae4bf9e8a17dc58f33e8766)为FG_PREDICTION_MODE_INTERPOLATION生效。
