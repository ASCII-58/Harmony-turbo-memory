---
title: TransientTask_TransientTaskInfo-结构体-C API-Background Tasks Kit（后台任务开发服务）-应用框架
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-transienttask-transienttask-transienttaskinfo
generated: '2025-10-18 10:38:09'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

定义所有短时任务信息结构体。

**起始版本：** 20

**相关模块：** [TransientTask](capi-transienttask.md)

**所在头文件：** [transient_task_type.h](capi-transient-task-type-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| int32_t remainingQuota | 当日剩余总配额。单位：毫秒。 |
| [TransientTask_DelaySuspendInfo](capi-transienttask-transienttask-delaysuspendinfo.md) transientTasks[[TRANSIENT_TASK_MAX_NUM](capi-transienttask-transienttask-transienttaskinfo.md#transient_task_max_num)] | 已申请的所有短时任务信息。包括短时任务请求ID、剩余时间（单位：毫秒）。 |

## 宏定义说明

支持设备PhonePC/2in1TabletTVWearable

### TRANSIENT_TASK_MAX_NUM

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. #define TRANSIENT_TASK_MAX_NUM 3
```

**描述**

同一时刻最大短时任务数量。

**起始版本：** 20
