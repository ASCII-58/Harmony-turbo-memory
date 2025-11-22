---
title: sleep.h-头文件-C API-Function Flow Runtime Kit（任务并发调度服务）-基础功能-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-sleep-h
generated: '2025-10-18 12:07:54'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

声明sleep和yield的C接口。

**引用文件：** <ffrt/sleep.h>

**库：** libffrt.z.so

**系统能力：** SystemCapability.Resourceschedule.Ffrt.Core

**起始版本：** 10

**相关模块：** [FFRT](capi-ffrt.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [FFRT_C_API int ffrt_usleep(uint64_t usec)](capi-sleep-h.md#ffrt_usleep) | 睡眠调用线程固定的时间。 |
| [FFRT_C_API void ffrt_yield(void)](capi-sleep-h.md#ffrt_yield) | 当前任务主动放权，让其他任务有机会调度执行。 |

## 函数说明

支持设备PhonePC/2in1TabletTVWearable

### ffrt_usleep()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. FFRT_C_API int ffrt_usleep(uint64_t usec)
```

**描述**

睡眠调用线程固定的时间。

**起始版本：** 10

**参数：**

| 参数项 | 描述 |
| --- | --- |
| uint64_t usec | 睡眠时间，单位是微秒。 |

**返回：**

| 类型 | 说明 |
| --- | --- |
| FFRT_C_API int | 执行成功时返回ffrt_success，  执行失败时返回ffrt_error。 |

### ffrt_yield()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```java
1. FFRT_C_API void ffrt_yield(void)
```

**描述**

当前任务主动放权，让其他任务有机会调度执行。

**起始版本：** 10
