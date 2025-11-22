---
title: OpenGTX_NetworkInfo-结构体-头文件和结构体-C API-Graphics Accelerate Kit（图形加速服务）-图形 -
  华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_open_g_t_x___network_info
generated: '2025-10-18 16:18:39'
---

## 概述

支持设备PhoneTablet

此结构体描述当前设备网络信息，游戏应用获取到网络信息后传递此参数。

**起始版本：** 5.0.0(12)

**相关模块：** [GraphicsAccelerate](_graphics_accelerate.md)

## 汇总

支持设备PhoneTablet

### 成员变量

支持设备PhoneTablet

| 名称 | 描述 |
| --- | --- |
| [OpenGTX_NetworkLatency](_open_g_t_x___network_latency.md) [networkLatency](_open_g_t_x___network_info.md#a7630cf3cc694ba3d8ce1c7565d3c8860) | 游戏中的网络延迟。 如果没有上下行时延，则设置为total（总时延）的值。将游戏总时延以0ms、50ms、100ms、150ms、200ms分为5个档位，当档位发生变化时，游戏应用通知OpenGTX。 |
| char\* [networkServerIP](_open_g_t_x___network_info.md#a8a901843481e827a3799eb116744cf35) | 游戏服务器的IP地址，字符长度范围[1,256]。 |

## 结构体成员变量说明

支持设备PhoneTablet

### networkLatency

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. OpenGTX_NetworkLatency OpenGTX_NetworkInfo::networkLatency
```

**描述**

游戏中的网络延迟。 如果没有上下行时延，则设置为total（总时延）的值。将游戏总时延以0ms、50ms、100ms、150ms、200ms分为5个档位，当档位发生变化时，游戏应用通知OpenGTX。

### networkServerIP

支持设备PhoneTablet

收起

自动换行

深色代码主题

复制

```cpp
1. char* OpenGTX_NetworkInfo::networkServerIP
```

**描述**

游戏服务器的IP地址，字符长度范围[1,256]。
