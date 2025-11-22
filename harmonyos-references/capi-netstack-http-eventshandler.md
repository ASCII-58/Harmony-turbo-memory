---
title: Http_EventsHandler-结构体-C API-Network Kit（网络服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-netstack-http-eventshandler
generated: '2025-10-18 11:39:07'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

监听不同HTTP事件的回调函数。

**起始版本：** 20

**相关模块：** [netstack](capi-netstack.md)

**所在头文件：** [net_http_type.h](capi-net-http-type-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Http_OnDataReceiveCallback](capi-net-http-type-h.md#http_ondatareceivecallback) onDataReceive | 收到响应体时的回调函数，参考[Http_OnDataReceiveCallback](capi-net-http-type-h.md#http_ondatareceivecallback)。 |
| [Http_OnProgressCallback](capi-net-http-type-h.md#http_onprogresscallback) onUploadProgress | 上传时调用的回调函数，参考[Http_OnProgressCallback](capi-net-http-type-h.md#http_onprogresscallback)。 |
| [Http_OnProgressCallback](capi-net-http-type-h.md#http_onprogresscallback) onDownloadProgress | 下载时调用的回调函数，参考[Http_OnProgressCallback](capi-net-http-type-h.md#http_onprogresscallback)。 |
| [Http_OnHeaderReceiveCallback](capi-net-http-type-h.md#http_onheaderreceivecallback) onHeadersReceive | 收到header时的回调函数，参考[Http_OnHeaderReceiveCallback](capi-net-http-type-h.md#http_onheaderreceivecallback)。 |
| [Http_OnVoidCallback](capi-net-http-type-h.md#http_onvoidcallback) onDataEnd | 传输结束时的回调函数，参考[Http_OnVoidCallback](capi-net-http-type-h.md#http_onvoidcallback)。 |
| [Http_OnVoidCallback](capi-net-http-type-h.md#http_onvoidcallback) onCanceled | 请求被取消时的回调函数，参考[Http_OnVoidCallback](capi-net-http-type-h.md#http_onvoidcallback)。 |
