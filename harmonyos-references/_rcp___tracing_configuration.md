---
title: Rcp_TracingConfiguration-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___tracing_configuration
generated: '2025-10-18 11:50:19'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

请求追踪配置。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| bool [verbose](_rcp___tracing_configuration.md#aa239b1c1f3cf8618d07c2a8582224fc8) | 请求运行时是否记录详细日志。默认值为false。如果设置了infoToCollect中的选项，则自动启用。 |
| [Rcp_InfoToCollect](_rcp___info_to_collect.md) [infoToCollect](_rcp___tracing_configuration.md#a5495e16d1ce7b0d75c25150c0ac0f711) | 指定要收集的请求处理事件。可以通过响应对象检查收集的事件。 |
| bool [collectTimeInfo](_rcp___tracing_configuration.md#aded07a3d27e7524e18362082264b9b94) | 是否收集请求计时信息。默认值为false。 |
| [Rcp_EventsHandler](_rcp___events_handler.md) [httpEventsHandler](_rcp___tracing_configuration.md#ac7621467d197c2df3c4da27f69e8a2fd) | 监听不同HTTP事件的回调函数。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### collectTimeInfo

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. bool Rcp_TracingConfiguration::collectTimeInfo
```

**描述**

是否收集请求计时信息。默认值为false。

### httpEventsHandler

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_EventsHandler Rcp_TracingConfiguration::httpEventsHandler
```

**描述**

监听不同HTTP事件的回调函数。

### infoToCollect

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_InfoToCollect Rcp_TracingConfiguration::infoToCollect
```

**描述**

指定要收集的请求处理事件。可以通过响应对象检查收集的事件。

### verbose

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. bool Rcp_TracingConfiguration::verbose
```

**描述**

请求运行时是否记录详细日志。默认值为false。如果设置了infoToCollect中的选项，则自动启用。
