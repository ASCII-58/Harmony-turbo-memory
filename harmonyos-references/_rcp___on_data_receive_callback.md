---
title: Rcp_OnDataReceiveCallback-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___on_data_receive_callback
generated: '2025-10-18 11:48:02'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

接收到数据时回调。[Rcp_EventsHandler](_rcp___events_handler.md)中的配置。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Rcp_OnDataReceiveCallbackFunc](remote-communication-overview.md#gadc4e28c213ddc694e3c0ec76296ef5c0) [callback](_rcp___on_data_receive_callback.md#a3c40fdbb12e9ace486f03ca31df05ea5) | 接收数据回调函数。 |
| void \* [usrObject](_rcp___on_data_receive_callback.md#ab2e8cda5e0a617a6911360f28b31585a) | 用户定义的对象，在回调函数中使用。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### callback

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_OnDataReceiveCallbackFunc Rcp_OnDataReceiveCallback::callback
```

**描述**

接收数据回调函数。

### usrObject

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. void* Rcp_OnDataReceiveCallback::usrObject
```

**描述**

用户定义的对象，在回调函数中使用。
