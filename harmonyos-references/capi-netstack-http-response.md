---
title: Http_Response-结构体-C API-Network Kit（网络服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/capi-netstack-http-response
generated: '2025-10-18 11:38:47'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

定义HTTP响应的结构体。

**起始版本：** 20

**相关模块：** [netstack](capi-netstack.md)

**所在头文件：** [net_http_type.h](capi-net-http-type-h.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Http_Buffer](capi-netstack-http-buffer.md) body | HTTP请求响应的数据，参考[Http_Buffer](capi-netstack-http-buffer.md)。 |
| [Http_ResponseCode](capi-net-http-type-h.md#http_responsecode) responseCode | HTTP请求响应码，参考[Http_ResponseCode](capi-net-http-type-h.md#http_responsecode)。 |
| [Http_Headers](capi-netstack-http-headers.md) \*headers | HTTP响应的头，指向Http_Headers的指针，参考[Http_Headers](capi-netstack-http-headers.md)。 |
| char \*cookies | HTTP响应Cookies。 |
| [Http_PerformanceTiming](capi-netstack-http-performancetiming.md) \*performanceTiming | HTTP响应时间信息，指向Http_PerformanceTiming的指针，参考[Http_PerformanceTiming](capi-netstack-http-performancetiming.md)。 |

### 成员函数

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [void (\*destroyResponse)(struct Http_Response \*\*response)](capi-netstack-http-response.md#destroyresponse) | 销毁HTTP响应的回调函数 |

## 成员函数说明

支持设备PhonePC/2in1TabletTVWearable

### destroyResponse()

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```csharp
1. void (*destroyResponse)(struct Http_Response **response)
```

**描述**

销毁HTTP响应的回调函数

**起始版本：** 20

**参数：**

| 参数项 | 描述 |
| --- | --- |
| struct [Http_Response](capi-netstack-http-response.md) \*\*response | 要销毁的HTTP响应，指向Http_Response的指针，参考[Http_Response](capi-netstack-http-response.md)。 |
