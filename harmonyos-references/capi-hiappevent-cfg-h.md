---
title: hiappevent_cfg.h-头文件-C API-Performance Analysis Kit（性能分析服务）-调测调优-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-hiappevent-cfg-h
generated: '2025-10-18 12:34:44'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

定义事件打点配置函数的所有配置项名称。如果开发者想要对应用事件打点功能进行配置，开发者可以直接使用配置项常量。

**引用文件：** <hiappevent/hiappevent_cfg.h>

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
| [DISABLE](capi-hiappevent-cfg-h.md#disable) "disable" | 事件打点开关。默认值为false。true：关闭打点功能，false：不关闭打点功能。  **起始版本：** 8 |
| [MAX_STORAGE](capi-hiappevent-cfg-h.md#max_storage) "max_storage" | 事件文件目录存储配额大小。默认值为“10M”。  **起始版本：** 8 |

## 宏定义说明

支持设备PhonePC/2in1TabletTVWearable

### DISABLE

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define DISABLE "disable"
```

**描述**

事件打点开关。默认值为false。true：关闭打点功能，false：不关闭打点功能。

**起始版本：** 8

### MAX_STORAGE

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define MAX_STORAGE "max_storage"
```

**描述**

事件文件目录存储配额大小。默认值为“10M”。

**起始版本：** 8
