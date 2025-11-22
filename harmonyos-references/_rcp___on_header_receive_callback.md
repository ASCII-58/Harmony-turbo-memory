---
title: Rcp_OnHeaderReceiveCallback-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___on_header_receive_callback
generated: '2025-10-18 11:48:06'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

[Rcp_EventsHandler](_rcp___events_handler.md)中配置的接收到的header的回调配置。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Rcp_OnHeaderReceiveCallbackFunc](remote-communication-overview.md#gae90a801a6c386c246e5005eadfe7da0a) [callback](_rcp___on_header_receive_callback.md#ad76e89185d94287ec3ed93d862748b41) | 接收到的headers的回调函数。 |
| void \* [usrObject](_rcp___on_header_receive_callback.md#a0255dccff52be488b78cba31fb43bd30) | 用户定义的对象，在回调函数中使用。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### callback

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_OnHeaderReceiveCallbackFunc Rcp_OnHeaderReceiveCallback::callback
```

**描述**

接收到的headers的回调函数。

### usrObject

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. void* Rcp_OnHeaderReceiveCallback::usrObject
```

**描述**

用户定义的对象，在回调函数中使用。
