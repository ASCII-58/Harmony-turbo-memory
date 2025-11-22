---
title: HiDebug_MemoryLimit-结构体-C API-Performance Analysis Kit（性能分析服务）-调测调优-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-hidebug-hidebug-memorylimit
generated: '2025-10-18 12:36:59'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

应用程序进程内存限制结构类型定义。

**起始版本：** 12

**相关模块：** [HiDebug](capi-hidebug.md)

**所在头文件：** [hidebug_type.h](capi-hidebug-type-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| uint64_t rssLimit | 应用程序进程驻留集的限制，以KB为单位。 |
| uint64_t vssLimit | 应用程序进程的虚拟内存限制，以KB为单位。 |
