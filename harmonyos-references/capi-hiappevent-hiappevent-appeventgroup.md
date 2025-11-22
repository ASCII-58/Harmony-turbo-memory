---
title: HiAppEvent_AppEventGroup-结构体-C API-Performance Analysis Kit（性能分析服务）-调测调优-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-hiappevent-hiappevent-appeventgroup
generated: '2025-10-18 12:35:50'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

一组事件信息，包含事件组的名称，按名称分组的单个事件信息数组，事件数组的长度。

**起始版本：** 12

**相关模块：** [HiAppEvent](capi-hiappevent.md)

**所在头文件：** [hiappevent.h](capi-hiappevent-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| const char\* name | 事件数组中相同的事件名称。 |
| const struct [HiAppEvent_AppEventInfo](capi-hiappevent-hiappevent-appeventinfo.md)\* appEventInfos | 具有相同事件名称的事件数组。 |
| uint32_t infoLen | 具有相同事件名称的事件数组的长度。 |
