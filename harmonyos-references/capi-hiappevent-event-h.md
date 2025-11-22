---
title: hiappevent_event.h-头文件-C API-Performance Analysis Kit（性能分析服务）-调测调优-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-hiappevent-event-h
generated: '2025-10-18 12:34:46'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

定义所有预定义事件的事件名称。除了与特定应用关联的自定义事件之外，开发者还可以使用预定义事件进行打点。

**引用文件：** <hiappevent/hiappevent_event.h>

**库：** libhiappevent_ndk.z.so

**系统能力：** SystemCapability.HiviewDFX.HiAppEvent

**起始版本：** 8

**相关模块：** [HiAppEvent](capi-hiappevent.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 宏定义

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [EVENT_USER_LOGIN](capi-hiappevent-event-h.md#event_user_login) "hiappevent.user_login" | 用户登录事件。  **起始版本：** 8 |
| [EVENT_USER_LOGOUT](capi-hiappevent-event-h.md#event_user_logout) "hiappevent.user_logout" | 用户登出事件。  **起始版本：** 8 |
| [EVENT_DISTRIBUTED_SERVICE_START](capi-hiappevent-event-h.md#event_distributed_service_start) "hiappevent.distributed_service_start" | 分布式服务事件。  **起始版本：** 8 |
| [EVENT_APP_CRASH](capi-hiappevent-event-h.md#event_app_crash) "APP_CRASH" | 崩溃事件。  **起始版本：** 12 |
| [EVENT_APP_FREEZE](capi-hiappevent-event-h.md#event_app_freeze) "APP_FREEZE" | 应用冻屏事件。  **起始版本：** 12 |
| [EVENT_APP_LAUNCH](capi-hiappevent-event-h.md#event_app_launch) "APP_LAUNCH" | 启动耗时事件。  **起始版本：** 12 |
| [EVENT_SCROLL_JANK](capi-hiappevent-event-h.md#event_scroll_jank) "SCROLL_JANK" | 滑动丢帧事件。  **起始版本：** 12 |
| [EVENT_CPU_USAGE_HIGH](capi-hiappevent-event-h.md#event_cpu_usage_high) "CPU_USAGE_HIGH" | CPU高负载事件。  **起始版本：** 12 |
| [EVENT_BATTERY_USAGE](capi-hiappevent-event-h.md#event_battery_usage) "BATTERY_USAGE" | 24h功耗器件分解统计事件。  **起始版本：** 12 |
| [EVENT_RESOURCE_OVERLIMIT](capi-hiappevent-event-h.md#event_resource_overlimit) "RESOURCE_OVERLIMIT" | 资源泄漏事件。  **起始版本：** 12 |
| [EVENT_ADDRESS_SANITIZER](capi-hiappevent-event-h.md#event_address_sanitizer) "ADDRESS_SANITIZER" | 地址越界事件。  **起始版本：** 12 |
| [EVENT_MAIN_THREAD_JANK](capi-hiappevent-event-h.md#event_main_thread_jank) "MAIN_THREAD_JANK" | 主线程超时事件。  **起始版本：** 12 |
| [EVENT_APP_HICOLLIE](capi-hiappevent-event-h.md#event_app_hicollie) "APP_HICOLLIE" | 任务执行超时事件。  **起始版本：** 18 |
| [EVENT_APP_KILLED](capi-hiappevent-event-h.md#event_app_killed) "APP_KILLED" | 应用终止事件。  **起始版本：** 20 |
| [DOMAIN_OS](capi-hiappevent-event-h.md#domain_os) "OS" | OS作用域。  **起始版本：** 12 |

## 宏定义说明

支持设备PhonePC/2in1TabletTVWearable

### EVENT_USER_LOGIN

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define EVENT_USER_LOGIN "hiappevent.user_login"
```

**描述**

用户登录事件。

**起始版本：** 8

### EVENT_USER_LOGOUT

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define EVENT_USER_LOGOUT "hiappevent.user_logout"
```

**描述**

用户登出事件。

**起始版本：** 8

### EVENT_DISTRIBUTED_SERVICE_START

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define EVENT_DISTRIBUTED_SERVICE_START "hiappevent.distributed_service_start"
```

**描述**

分布式服务事件。

**起始版本：** 8

### EVENT_APP_CRASH

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define EVENT_APP_CRASH "APP_CRASH"
```

**描述**

崩溃事件。

**起始版本：** 12

### EVENT_APP_FREEZE

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define EVENT_APP_FREEZE "APP_FREEZE"
```

**描述**

应用冻屏事件。

**起始版本：** 12

### EVENT_APP_LAUNCH

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define EVENT_APP_LAUNCH "APP_LAUNCH"
```

**描述**

启动耗时事件。

**起始版本：** 12

### EVENT_SCROLL_JANK

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define EVENT_SCROLL_JANK "SCROLL_JANK"
```

**描述**

滑动丢帧事件。

**起始版本：** 12

### EVENT_CPU_USAGE_HIGH

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define EVENT_CPU_USAGE_HIGH "CPU_USAGE_HIGH"
```

**描述**

CPU高负载事件。

**起始版本：** 12

### EVENT_BATTERY_USAGE

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define EVENT_BATTERY_USAGE "BATTERY_USAGE"
```

**描述**

24h功耗器件分解统计事件。

**起始版本：** 12

### EVENT_RESOURCE_OVERLIMIT

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define EVENT_RESOURCE_OVERLIMIT "RESOURCE_OVERLIMIT"
```

**描述**

资源泄漏事件。

**起始版本：** 12

### EVENT_ADDRESS_SANITIZER

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define EVENT_ADDRESS_SANITIZER "ADDRESS_SANITIZER"
```

**描述**

地址越界事件。

**起始版本：** 12

### EVENT_MAIN_THREAD_JANK

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define EVENT_MAIN_THREAD_JANK "MAIN_THREAD_JANK"
```

**描述**

主线程超时事件。

**起始版本：** 12

### EVENT_APP_HICOLLIE

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define EVENT_APP_HICOLLIE "APP_HICOLLIE"
```

**描述**

任务执行超时事件。

**起始版本：** 18

### EVENT_APP_KILLED

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define EVENT_APP_KILLED "APP_KILLED"
```

**描述**

应用终止事件。

**起始版本：** 20

### DOMAIN_OS

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define DOMAIN_OS "OS"
```

**描述**

OS作用域。

**起始版本：** 12
