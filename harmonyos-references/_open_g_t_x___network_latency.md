---
title: OpenGTX_NetworkLatency-结构体-头文件和结构体-C API-Graphics Accelerate Kit（图形加速服务）-图形
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_open_g_t_x___network_latency
generated: '2025-10-18 16:19:11'
---

## 概述

支持设备PhoneTablet

此结构体描述当前设备网络延迟信息，游戏应用获取到网络延迟后传递此参数。

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

## 汇总

支持设备PhoneTablet

### 成员变量

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| int32_t [total](_open_g_t_x___network_latency.md#afea715723d4661c5273bcfe34636cf38) | 游戏的总延迟，以ms为单位，取值范围[0,200]。 |
| int32_t [up](_open_g_t_x___network_latency.md#ae67db898729d9184a7502097387d7903) | 游戏上行时延，以ms为单位，取值范围[0,200]。 |
| int32_t [down](_open_g_t_x___network_latency.md#a583d7d2a0449ffca70f17e378637cd42) | 游戏下行时延，以ms为单位，取值范围[0,200]。 |

## 结构体成员变量说明

支持设备PhoneTablet

### down

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OpenGTX_NetworkLatency::down
```

**描述**

游戏下行时延，以ms为单位，取值范围[0,200]。

### total

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OpenGTX_NetworkLatency::total
```

**描述**

游戏的总延迟，以ms为单位，取值范围[0,200]。

### up

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. int32_t OpenGTX_NetworkLatency::up
```

**描述**

游戏上行时延，以ms为单位，取值范围[0,200]。
