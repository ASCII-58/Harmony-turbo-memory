---
title: Rcp_Response-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___response
generated: '2025-10-18 11:48:45'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

网络请求的响应。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| const [Rcp_Request](_rcp___request.md) \* [request](_rcp___response.md#ac840978bf352227f8dc889dd74b9ba18) | 表示生成响应的请求。 |
| char \* [effectiveUrl](_rcp___response.md#a70b36ed43793ef7b2316e6651e70bb02) | 上次使用的有效URL。 |
| [Rcp_StatusCode](remote-communication-overview.md#ga97929a5349f04300f50318f50393b93e) [statusCode](_rcp___response.md#a49900c34bb1ce245916a9afa53d1cf29) | 响应状态码。 |
| [Rcp_Headers](remote-communication-overview.md#gac4f343ec02dec34268e93ce746e6c982) \* [headers](_rcp___response.md#a270f2855aa008069d5ae45284f00a7eb) | 响应标头。 |
| [Rcp_Buffer](_rcp___buffer.md) [body](_rcp___response.md#a2ef03d4c3fbd3eb2b39063cdad784c9f) | 响应消息体。 |
| [Rcp_DebugInfo](_rcp___debug_info.md) \* [debugInfo](_rcp___response.md#ab42553d48543d390dc3e168daa6679fc) | 请求/响应处理调试信息。 |
| [Rcp_TimeInfo](_rcp___time_info.md) \* [timeInfo](_rcp___response.md#a57d437be63e686ada47b96b3126067d8) | 响应时间信息。 |
| [Rcp_ResponseCookies](_rcp___response_cookies.md) \* [cookies](_rcp___response.md#a8faaf3b941ee3ea71ea9a5f29f0cba0d) | 响应Cookies。 |
| const [Rcp_ResponseCallbackObject](_rcp___response_callback_object.md) \* [responseCallback](_rcp___response.md#a3280f7e39349795a5545663ce573798f) | 使用的响应回调。 |
| void(\* [destroyResponse](_rcp___response.md#a1fed4fc16ee61a226a4a3cc52d9775bb) )(struct [Rcp_Response](_rcp___response.md) \*response) | 用于销毁响应的方法。 |
| void \* [responsePrivate](_rcp___response.md#a0fc41a839e5d0646410fc11d46f7fd40) | 可扩展字段。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### body

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_Buffer Rcp_Response::body
```

**描述**

响应消息体。

### cookies

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_ResponseCookies* Rcp_Response::cookies
```

**描述**

响应Cookies。

### debugInfo

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_DebugInfo* Rcp_Response::debugInfo
```

**描述**

请求/响应处理调试信息。

收集的事件取决于[Rcp_TracingConfiguration](_rcp___tracing_configuration.md)配置信息。

### destroyResponse

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```scss
1. void(* Rcp_Response::destroyResponse) (struct Rcp_Response *response)
```

**描述**

用于销毁响应的方法。

**起始版本：** 5.0.0(12)

**参数:**

| 名称 | 描述 |
| --- | --- |
| response | 指示要销毁的响应。它是一个指向[Rcp_Response](_rcp___response.md)的指针。 |

### effectiveUrl

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. char* Rcp_Response::effectiveUrl
```

**描述**

上次使用的有效URL。

如果重定向，或设置了[Rcp_SessionConfiguration.baseUrl](_rcp___session_configuration.md#a8cb997b4f5fdcdf28aad95f975ed2a0c)，则有效URL可能不等于[Rcp_Request.url](_rcp___request.md#a39a1cc0a1ad666d8d9ad40eec4b52de7)。

### headers

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_Headers* Rcp_Response::headers
```

**描述**

响应标头。

### request

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. const Rcp_Request* Rcp_Response::request
```

**描述**

表示生成响应的请求。

### responseCallback

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. const Rcp_ResponseCallbackObject* Rcp_Response::responseCallback
```

**描述**

使用的响应回调。

### responsePrivate

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. void* Rcp_Response::responsePrivate
```

**描述**

可扩展字段。

### statusCode

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_StatusCode Rcp_Response::statusCode
```

**描述**

响应状态码。

### timeInfo

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_TimeInfo* Rcp_Response::timeInfo
```

**描述**

响应时间信息。

是否收集该信息取决于[Rcp_TracingConfiguration.collectTimeInfo](_rcp___tracing_configuration.md#aded07a3d27e7524e18362082264b9b94)文件中的配置信息。
