---
title: HiAppEvent_AppEventInfo-结构体-C API-Performance Analysis Kit（性能分析服务）-调测调优-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-hiappevent-hiappevent-appeventinfo
generated: '2025-10-18 12:35:45'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

单个事件信息，包含事件领域、事件名称、事件类型和事件携带的用json格式字符串表示的自定义参数列表。

**起始版本：** 12

**相关模块：** [HiAppEvent](capi-hiappevent.md)

**所在头文件：** [hiappevent.h](capi-hiappevent-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| const char\* domain | 事件领域。 |
| const char\* name | 事件名称。 |
| enum [EventType](capi-hiappevent-h.md#eventtype) type | 事件类型。 |
| const char\* params | Json格式字符串类型的事件参数列表。 |
