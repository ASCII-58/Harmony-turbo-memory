---
title: Rcp_Request-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___request
generated: '2025-10-18 11:48:36'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

网络请求。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| char [id](_rcp___request.md#a63dfa45000ae0a04ad62077593507ae8) [[RCP_MAX_REQUEST_ID_LEN](remote-communication-overview.md#ga34b7468983f894581c9e908295c6d92e)] | 每个请求的唯一ID。由系统生成。 |
| char \* [url](_rcp___request.md#a39a1cc0a1ad666d8d9ad40eec4b52de7) | 请求URL。 |
| const char \* [method](_rcp___request.md#a7ed7d494ed73e3a6ee9ebc03703424ad) | 请求方法。默认值为GET。 |
| [Rcp_Headers](remote-communication-overview.md#gac4f343ec02dec34268e93ce746e6c982) \* [headers](_rcp___request.md#a4ebc6011dc454a18c04eca049f8e95cd) | 请求标头。 |
| [Rcp_RequestContent](_rcp___request_content.md) \* [content](_rcp___request.md#ae1768fc61b69a42fcc051cc75e5b1267) | 请求体。 |
| [Rcp_Configuration](_rcp___configuration.md) \* [configuration](_rcp___request.md#ac932aa050c8e51b76783f27a07273b05) | 请求配置。请参见[Rcp_Configuration](_rcp___configuration.md)。 |
| [Rcp_TransferRange](_rcp___transfer_range.md) \* [transferRange](_rcp___request.md#a165e2b6e37dc667cd91cb7393544d91b) | HTTP传输范围。该设置将转换为HTTP Range标头。 |
| [Rcp_RequestCookies](remote-communication-overview.md#ga44f2b679fefd37e78c43dbcba59d6d50) \* [cookies](_rcp___request.md#a4233d0d064ac2209accfb25a701047c9) | 请求Cookie。该设置将转换为HTTP Cookie标头。 |
| void \* [requestPrivate](_rcp___request.md#a1685876d0e7dc370afbded8c9bc028b3) | 可扩展字段。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### configuration

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_Configuration* Rcp_Request::configuration
```

**描述**

请求配置。请参见[Rcp_Configuration](_rcp___configuration.md)。

### content

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_RequestContent* Rcp_Request::content
```

**描述**

请求体。

### cookies

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_RequestCookies* Rcp_Request::cookies
```

**描述**

请求Cookie。该设置将转换为HTTP Cookie标头。

### headers

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_Headers* Rcp_Request::headers
```

**描述**

请求标头。

### id

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cangjie
1. char Rcp_Request::id[RCP_MAX_REQUEST_ID_LEN]
```

**描述**

每个请求的唯一ID。由系统生成。

### method

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. const char* Rcp_Request::method
```

**描述**

请求方法。默认值为GET。

### requestPrivate

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. void* Rcp_Request::requestPrivate
```

**描述**

可扩展字段。

### transferRange

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_TransferRange* Rcp_Request::transferRange
```

**描述**

HTTP传输范围。该设置将转换为HTTP Range标头。

### url

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. char* Rcp_Request::url
```

**描述**

请求URL。
