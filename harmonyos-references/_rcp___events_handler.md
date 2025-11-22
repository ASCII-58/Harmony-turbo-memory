---
title: Rcp_EventsHandler-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___events_handler
generated: '2025-10-18 11:46:33'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

监听不同HTTP事件的回调函数。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Rcp_OnDataReceiveCallback](_rcp___on_data_receive_callback.md) [onDataReceive](_rcp___events_handler.md#adbe4eae15e9325332c4723041c956ca1) | 收到响应体时的回调函数。 |
| [Rcp_OnProgressCallback](_rcp___on_progress_callback.md) [onUploadProgress](_rcp___events_handler.md#a2ed016a986b6813c6983ffbeac55827f) | 上传时调用的回调函数。 |
| [Rcp_OnProgressCallback](_rcp___on_progress_callback.md) [onDownloadProgress](_rcp___events_handler.md#a9f8a879701150c07720137a61945fcb5) | 下载时调用的回调函数。 |
| [Rcp_OnHeaderReceiveCallback](_rcp___on_header_receive_callback.md) [onHeaderReceive](_rcp___events_handler.md#a8431cdb73925f4df6213ec6385b2f0f9) | 收到header时的回调函数。 |
| [Rcp_OnVoidCallback](_rcp___on_void_callback.md) [onDataEnd](_rcp___events_handler.md#a7dfa76b63d826eddafc885b79813d226) | 传输结束时的回调函数。 |
| [Rcp_OnVoidCallback](_rcp___on_void_callback.md) [onCanceled](_rcp___events_handler.md#aff228ac71317d81091f0ded4a2164624) | 请求或会话被取消时的回调函数。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### onCanceled

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_OnVoidCallback Rcp_EventsHandler::onCanceled
```

**描述**

请求或会话被取消时的回调函数。

### onDataEnd

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_OnVoidCallback Rcp_EventsHandler::onDataEnd
```

**描述**

传输结束时的回调函数。

### onDataReceive

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_OnDataReceiveCallback Rcp_EventsHandler::onDataReceive
```

**描述**

收到响应体时的回调函数。

### onDownloadProgress

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_OnProgressCallback Rcp_EventsHandler::onDownloadProgress
```

**描述**

下载时调用的回调函数。

### onHeaderReceive

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_OnHeaderReceiveCallback Rcp_EventsHandler::onHeaderReceive
```

**描述**

收到header时的回调函数。

### onUploadProgress

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_OnProgressCallback Rcp_EventsHandler::onUploadProgress
```

**描述**

上传时调用的回调函数。
