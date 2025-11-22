---
title: FG_AlgorithmModeInfo-结构体-头文件和结构体-C API-Graphics Accelerate Kit（图形加速服务）-图形 -
  华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_g___algorithm_mode_info
generated: '2025-10-18 16:10:01'
---

## 概述

支持设备PhoneTablet

此结构体描述超帧算法模式信息。

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

## 汇总

支持设备PhoneTablet

### 成员变量

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| [FG_PredictionMode](_graphics_accelerate.md#gaea2169cd5ae4bf9e8a17dc58f33e8766) [predictionMode](_f_g___algorithm_mode_info.md#a7be414f9af27d0eba30f65b02fdb085d) | 超帧预测算法模式，支持内插模式和外插模式。 |
| [FG_MeMode](_graphics_accelerate.md#ga8bd44b6bea12774dd2ee6014d696e7d1) [meMode](_f_g___algorithm_mode_info.md#a9849821d626bc06881e5ee9430c96b83) | 超帧运动估计算法模式，支持基础模式和增强模式。 |

## 结构体成员变量说明

支持设备PhoneTablet

### meMode

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. FG_MeMode FG_AlgorithmModeInfo::meMode
```

**描述**

超帧运动估计算法模式，支持基础模式和增强模式。

### predictionMode

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. FG_PredictionMode FG_AlgorithmModeInfo::predictionMode
```

**描述**

超帧预测算法模式，支持内插模式和外插模式。
