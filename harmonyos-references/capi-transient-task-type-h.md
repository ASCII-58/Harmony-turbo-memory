---
title: transient_task_type.h-头文件-C API-Background Tasks Kit（后台任务开发服务）-应用框架 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-transient-task-type-h
generated: '2025-10-18 10:37:36'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

定义短时任务的错误码和结构体。

**引用文件：** <transient_task/transient_task_type.h>

**库：** libtransient_task.so

**系统能力：** SystemCapability.ResourceSchedule.BackgroundTaskManager.TransientTask

**起始版本：** 13

**相关模块：** [TransientTask](capi-transienttask.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 结构体

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [TransientTask_DelaySuspendInfo](capi-transienttask-transienttask-delaysuspendinfo.md) | TransientTask_DelaySuspendInfo | 定义短时任务返回信息结构体。 |
| [TransientTask_TransientTaskInfo](capi-transienttask-transienttask-transienttaskinfo.md) | TransientTask_TransientTaskInfo | 定义所有短时任务信息结构体。 |

### 枚举

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [TransientTask_ErrorCode](capi-transient-task-type-h.md#transienttask_errorcode) | TransientTask_ErrorCode | 定义短时任务错误码。 |

### 函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | typedef关键字 | 描述 |
| --- | --- | --- |
| [typedef void (\*TransientTask_Callback)(void)](capi-transient-task-type-h.md#transienttask_callback) | TransientTask_Callback | 定义短时任务超时回调类型。 |

## 枚举类型说明

支持设备PhonePC/2in1TabletTVWearable

### TransientTask_ErrorCode

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. enum TransientTask_ErrorCode
```

**描述**

定义短时任务错误码。

**起始版本：** 13

| 枚举项 | 描述 |
| --- | --- |
| ERR_TRANSIENT_TASK_OK = 0 | 成功。 |
| ERR_TRANSIENT_TASK_INVALID_PARAM = 401 | 参数检查失败。可能原因：1.必选参数没有传入。2.参数类型错误。 |
| ERR_TRANSIENT_TASK_PARCEL_FAILED = 9800002 | Parcel读写操作失败。 |
| ERR_TRANSIENT_TASK_TRANSACTION_FAILED = 9800003 | IPC通信失败。 |
| ERR_TRANSIENT_TASK_SYS_NOT_READY = 9800004 | 系统服务失败。 |
| ERR_TRANSIENT_TASK_CLIENT_INFO_VERIFICATION_FAILED = 9900001 | 短时任务客户端信息校验失败。 |
| ERR_TRANSIENT_TASK_SERVICE_VERIFICATION_FAILED = 9900002 | 短时任务服务端校验失败。 |
| ERR_TRANSIENT_TASK_PARCELABLE_FAILED = 9900003 | 短时任务Parcel读写操作失败。可能原因：1.参数非法。2.申请内存失败。 |
| ERR_TRANSIENT_TASK_SERVICE_NOT_READY = 9900004 | 短时任务系统服务失败。 |

## 函数说明

支持设备PhonePC/2in1TabletTVWearable

### TransientTask_Callback()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```objectivec
1. typedef void (*TransientTask_Callback)(void)
```

**描述**

定义短时任务超时回调类型。

**起始版本：** 13
