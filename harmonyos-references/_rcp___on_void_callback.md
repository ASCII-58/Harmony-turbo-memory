---
title: Rcp_OnVoidCallback-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___on_void_callback
generated: '2025-10-18 11:48:12'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

在[Rcp_EventsHandler](_rcp___events_handler.md)中配置的数据结束或已取消事件的回调配置。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Rcp_OnVoidCallbackFunc](remote-communication-overview.md#ga3d6a448e8f0bdcc2b4e70fa6ca00d475) [callback](_rcp___on_void_callback.md#a64fba630d3ca20f3baa3f2184cd4fd99) | DataEnd或Canceled事件回调函数。 |
| void \* [usrObject](_rcp___on_void_callback.md#ab1d887e227a21e05fb80c407396c3147) | 用户定义的对象，在回调函数中使用。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### callback

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_OnVoidCallbackFunc Rcp_OnVoidCallback::callback
```

**描述**

DataEnd或Canceled事件回调函数。

### usrObject

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. void* Rcp_OnVoidCallback::usrObject
```

**描述**

用户定义的对象，在回调函数中使用。
