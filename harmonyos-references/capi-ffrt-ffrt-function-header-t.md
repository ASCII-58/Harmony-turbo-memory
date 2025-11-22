---
title: ffrt_function_header_t-结构体-C API-Function Flow Runtime Kit（任务并发调度服务）-基础功能-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-ffrt-ffrt-function-header-t
generated: '2025-10-18 12:08:34'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

任务执行体。

**起始版本：** 10

**相关模块：** [FFRT](capi-ffrt.md)

**所在头文件：** [type_def.h](capi-type-def-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [ffrt_function_t](capi-type-def-h.md#ffrt_function_t) exec | 任务执行函数 |
| [ffrt_function_t](capi-type-def-h.md#ffrt_function_t) destroy | 任务销毁函数 |
| uint64_t reserve[2] | 保留位需要设置为0 |
