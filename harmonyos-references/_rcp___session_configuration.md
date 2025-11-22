---
title: Rcp_SessionConfiguration-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统
  - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___session_configuration
generated: '2025-10-18 11:49:18'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

会话配置。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| [Rcp_SessionType](remote-communication-overview.md#ga4fa3aa6821b16425c260d837deace956) [type](_rcp___session_configuration.md#aa8a73daba70f67827cac073d5d159de2) | 会话类型。 |
| [Rcp_InterceptorArray](_rcp___interceptor_array.md) [interceptors](_rcp___session_configuration.md#a1f3ed29c8781479e514020921933fa77) | 用户自定义的异步拦截器数组。 |
| [Rcp_SyncInterceptorArray](_rcp___sync_interceptor_array.md) [syncInterceptors](_rcp___session_configuration.md#a2ae808955d10d5fdf3bf91950ff8a2c9) | 用户定义的同步拦截器数组。 |
| const char \* [baseUrl](_rcp___session_configuration.md#a8cb997b4f5fdcdf28aad95f975ed2a0c) | 基本URL。 |
| [Rcp_Headers](remote-communication-overview.md#gac4f343ec02dec34268e93ce746e6c982) \* [headers](_rcp___session_configuration.md#a83eabab4e8f469be1d4fe9afa5a885e8) | 请求标头。 |
| [Rcp_RequestCookies](remote-communication-overview.md#ga44f2b679fefd37e78c43dbcba59d6d50) \* [cookies](_rcp___session_configuration.md#a16b3f819c4b51898edb1da8cf6341752) | 请求的Cookie。 |
| [Rcp_SessionListener](_rcp___session_listener.md) [sessionListener](_rcp___session_configuration.md#a76757231607687f3c609d4563dfdd401) | 回调函数，供session监听close()或cancel()事件。 |
| [Rcp_Configuration](_rcp___configuration.md) \* [requestConfiguration](_rcp___session_configuration.md#acdfb8368e9de0b0383286a082f90d973) | 默认请求配置。这些选项可以通过**[Request.configuration](_rcp___request.md#ac932aa050c8e51b76783f27a07273b05)**来覆盖。 |
| [Rcp_ConnectionConfiguration](_rcp___connection_configuration.md) [connectionConfiguration](_rcp___session_configuration.md#a5867f7ed6493d37300c5146bf07b8e4a) | 连接配置。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### baseUrl

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. const char* Rcp_SessionConfiguration::baseUrl
```

**描述**

基本URL。

举例， 如果请求的url为 '?name=value', 基本url是 'https://example.com'，那么最后当请求被送往服务端时的最终url为 'https://example.com?name=value'。

### connectionConfiguration

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_ConnectionConfiguration Rcp_SessionConfiguration::connectionConfiguration
```

**描述**

连接配置。

它用于指定此会话中允许的最大同时连接总数以及允许连接到单个主机的最大同时连接数。

### cookies

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_RequestCookies* Rcp_SessionConfiguration::cookies
```

**描述**

请求的Cookie。

如果调用了[HMS_Rcp_Fetch](remote-communication-overview.md#ga7ea546b69b9ea60ea4716ee64e8b04cb)或者[HMS_Rcp_FetchSync](remote-communication-overview.md#ga48a83535a4658e9872ded4b0dd8c812f)，在参数中的[Rcp_Request](_rcp___request.md)中没有[Rcp_RequestCookies](remote-communication-overview.md#ga44f2b679fefd37e78c43dbcba59d6d50)，则[Rcp_SessionConfiguration.cookies](_rcp___session_configuration.md#a16b3f819c4b51898edb1da8cf6341752)将是[Rcp_Request.cookies](_rcp___request.md#a4233d0d064ac2209accfb25a701047c9)，如果两者都存在，则将它们合并。

### headers

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_Headers* Rcp_SessionConfiguration::headers
```

**描述**

请求标头。

如果调用了[HMS_Rcp_Fetch](remote-communication-overview.md#ga7ea546b69b9ea60ea4716ee64e8b04cb)或[HMS_Rcp_FetchSync](remote-communication-overview.md#ga48a83535a4658e9872ded4b0dd8c812f)，并且[Rcp_Request](_rcp___request.md)中没有[Rcp_Headers](remote-communication-overview.md#gac4f343ec02dec34268e93ce746e6c982)，[Rcp_SessionConfiguration.headers](_rcp___session_configuration.md#a83eabab4e8f469be1d4fe9afa5a885e8)将是[Rcp_Request.headers](_rcp___request.md#a4ebc6011dc454a18c04eca049f8e95cd)，如果两者都存在，则将它们合并。

### interceptors

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_InterceptorArray Rcp_SessionConfiguration::interceptors
```

**描述**

用户自定义的异步拦截器数组。

异步拦截器将被制成拦截器链。

输入: [A, B, C, D]， 处理逻辑将为 A->B->C->D->defaultHandler。

### requestConfiguration

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_Configuration* Rcp_SessionConfiguration::requestConfiguration
```

**描述**

默认请求配置。这些选项可以通过**Request.configuration**来覆盖。

### sessionListener

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_SessionListener Rcp_SessionConfiguration::sessionListener
```

**描述**

回调函数，供session监听close()或cancel()事件。

### syncInterceptors

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_SyncInterceptorArray Rcp_SessionConfiguration::syncInterceptors
```

**描述**

用户定义的同步拦截器数组。

同步拦截器会被做成拦截器链。

输入: [A, B, C, D], 处理逻辑将为 A->B->C->D->defaultHandler。

### type

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```rust
1. Rcp_SessionType Rcp_SessionConfiguration::type
```

**描述**

会话类型。
