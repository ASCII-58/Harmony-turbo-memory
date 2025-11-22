---
title: Rcp_WebProxy-结构体-头文件和结构体-C API-Remote Communication Kit（远场通信服务）-网络-系统 - 华为HarmonyOS开发者
source: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_rcp___web_proxy
generated: '2025-10-18 11:50:48'
---

## 概述

支持设备PhonePC/2in1TabletTVWearable

自定义代理配置。

**起始版本：** 5.0.0(12)

**相关模块：** [RemoteCommunication](remote-communication-overview.md)

## 汇总

支持设备PhonePC/2in1TabletTVWearable

### 成员变量

支持设备PhonePC/2in1TabletTVWearable

| 名称 | 描述 |
| --- | --- |
| const char \* [url](_rcp___web_proxy.md#a16daba15d11690d1213ab06b6d037865) | 代理服务器的URL。如果您没有明确设置端口，则端口将为1080。 |
| [Rcp_ProxyTunnelMode](remote-communication-overview.md#ga7ae11929cb19cd85be3dd97e712e2ac6) [createTunnel](_rcp___web_proxy.md#acacb9b6bb4c814b12b1aac1df60a873f) | 用于控制何时创建代理隧道。 |
| [Rcp_Exclusions](_rcp___exclusions.md) [exclusions](_rcp___web_proxy.md#a11817f43fef6b3e1afc3c9539f5b7808) | 如果[Rcp_Request.url](_rcp___request.md#a39a1cc0a1ad666d8d9ad40eec4b52de7)匹配[Rcp_Exclusions](_rcp___exclusions.md)规则，则[Rcp_Request](_rcp___request.md)将不使用代理。 |
| [Rcp_SecurityConfiguration](_rcp___security_configuration.md) [securityConfiguration](_rcp___web_proxy.md#acc58f45a01e990be428e5eb7d660d417) | 代理中的[Rcp_SecurityConfiguration](_rcp___security_configuration.md)。 |

## 结构体成员变量说明

支持设备PhonePC/2in1TabletTVWearable

### createTunnel

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_ProxyTunnelMode Rcp_WebProxy::createTunnel
```

**描述**

用于控制何时创建代理隧道。

### exclusions

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_Exclusions Rcp_WebProxy::exclusions
```

**描述**

如果[Rcp_Request.url](_rcp___request.md#a39a1cc0a1ad666d8d9ad40eec4b52de7)匹配[Rcp_Exclusions](_rcp___exclusions.md)规则，则[Rcp_Request](_rcp___request.md)将不使用代理。

### securityConfiguration

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. Rcp_SecurityConfiguration Rcp_WebProxy::securityConfiguration
```

**描述**

代理中的[Rcp_SecurityConfiguration](_rcp___security_configuration.md)。

### url

支持设备PhonePC/2in1TabletTVWearable

收起

自动换行

深色代码主题

复制

```cpp
1. const char* Rcp_WebProxy::url
```

**描述**

代理服务器的URL。如果您没有明确设置端口，则端口将为1080。
