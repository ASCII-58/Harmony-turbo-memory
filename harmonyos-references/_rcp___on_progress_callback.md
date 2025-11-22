---
title: Rcp_OnProgressCallback-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___on_progress_callback
generated: '2025-10-18 11:48:06'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

收发时回调配置，在[Rcp_EventsHandler](_rcp___events_handler.md)中配置。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Rcp_OnProgressCallbackFunc](remote-communication-overview.md#gaaf74ce6d5578d28829955208318d3fbe) [callback](_rcp___on_progress_callback.md#a899177e3d91f73c817ccdb2edafbcd8f) | 收发过程中的回调函数。 |
| void \* [usrObject](_rcp___on_progress_callback.md#a4ad524ee058227acd02fdc1beebde386) | 用户定义的对象，在回调函数中使用。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### callback

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_OnProgressCallbackFunc Rcp_OnProgressCallback::callback
```

**描述**

收发过程中的回调函数。

### usrObject

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. void* Rcp_OnProgressCallback::usrObject
```

**描述**

用户定义的对象，在回调函数中使用。
